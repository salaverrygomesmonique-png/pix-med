# Arquitetura do Pix Payment Core

**Status:** especificação inicial para revisão  
**Linguagem:** Java 21 LTS  
**Estilo:** monólito modular, arquitetura hexagonal  
**Persistência transacional:** PostgreSQL  

Este documento consolida as decisões arquiteturais para o núcleo de pagamentos. Não substitui os manuais, leiautes, regras operacionais ou homologação vigentes do Banco Central e dos participantes do SPI. Nenhuma mensagem deve ser enviada à produção antes de validar os contratos e perfis oficiais aplicáveis.

## 1. Decisões de arquitetura

- Usar Java 21 LTS e Maven com módulos independentes.
- Começar como monólito modular. Separar serviços só quando houver necessidade operacional demonstrada; não introduzir transações distribuídas no fluxo financeiro.
- O domínio não depende de Spring, PostgreSQL, XML, JSON, filas ou APIs externas.
- O PostgreSQL é a fronteira de atomicidade para transações, lançamentos, reservas, inbox, outbox e decisões de negócio.
- Integrações externas são chamadas fora de transações longas. O trabalho assíncrono é retomável após falhas.
- Entrega de mensagens é **pelo menos uma vez**. Deduplicação persistente torna o processamento de negócio idempotente; não se promete “exactly once” entre sistemas.
- Valores monetários são inteiros em centavos de BRL. `double` e `float` são proibidos para valores financeiros.
- Regras de protocolo e regras de negócio têm versões explícitas e testes contra fixtures aprovadas.

## 2. Módulos e dependências

```text
pix-payment-core/
├── pom.xml
├── pix-domain/
│   └── src/main/java/...              # Entidades, value objects, regras e eventos
├── pix-application/
│   └── src/main/java/...              # Casos de uso e portas
├── pix-adapter-postgres/
│   └── src/main/java/...              # Ledger, inbox, outbox, auditoria e repositórios
├── pix-adapter-spi/
│   └── src/main/java/...              # Transporte SPI e mapeamento ISO 20022
├── pix-adapter-dict/
│   └── src/main/java/...              # Cliente DICT e validação de respostas
├── pix-adapter-security/
│   └── src/main/java/...              # HSM, certificados, assinatura e redação de PII
├── pix-runtime/
│   └── src/main/java/...              # Inicialização, configuração e injeção de dependências
├── pix-contract-tests/
│   └── src/test/...                   # Contratos, fixtures e testes de integração
└── docs/
    └── regulatory/                    # Referências versionadas às especificações aplicáveis
```

Direção permitida das dependências:

```text
pix-domain <- pix-application <- adapters
                               <- pix-runtime
```

`pix-domain` não importa nenhum outro módulo. `pix-application` depende apenas do domínio e declara portas. Adapters implementam portas; `pix-runtime` compõe as implementações. Testes de contrato verificam os adapters contra os contratos aprovados.

## 3. Modelo de domínio

### Value objects e entidades

- `EndToEndId`: valor imutável validado por um perfil oficial versionado.
- `PixKey`: valor tipado e normalizado; valida CPF/CNPJ, telefone, e-mail ou EVP sem expor o valor bruto em `toString`, logs ou métricas.
- `Money`: moeda e quantidade inteira em unidade mínima; rejeita moedas e escalas não suportadas.
- `PixTransaction`: identificador, direção, valores, participantes, estado financeiro, referência externa e versão da regra aplicada.
- `Account`: identidade e estado operacional; saldos de leitura não são a fonte autoritativa.
- `LedgerEntry`: lançamento imutável de débito ou crédito, com referência à transação e ao lançamento compensatório, se houver.
- `FraudCase` e `MedCase`: casos separados da transação original, com eventos, decisões e prazos governados por regras configuráveis.

Entidades não contêm tipos de framework, classes de transporte ou modelos de XML. Eventos de domínio não carregam PII desnecessária.

### Máquina de estados

Separar **estado financeiro** de **estado de transporte**. Um ACK de mensageria não significa, por si só, liquidação financeira.

Estados financeiros mínimos:

```text
OUTGOING: CREATED -> RESERVED -> SUBMITTED -> SETTLED
                                      └──────> REJECTED
                         RESERVED ───────────> EXPIRED

INCOMING: RECEIVED -> ACCEPTED -> CREDITED
                    └──────────> REJECTED

RETURN:   REQUESTED -> RESERVED -> SUBMITTED -> RETURNED
                         └────────────────────> REJECTED
```

Os nomes acima são estados internos, não códigos ISO 20022. Cada transição deve declarar estado de origem permitido, evento causador, validações, lançamentos e resultado de protocolo. Transições inválidas falham explicitamente e geram evidência operacional/auditável. Timeout não equivale automaticamente a rejeição: estados ambíguos devem permanecer reconciliáveis até haver resultado confiável.

O fluxo MED/devolução é correlacionado à transação original, mas não altera nem apaga seus lançamentos. Bloqueio, liberação e devolução são operações e registros próprios. Prazos, elegibilidade e limites não são constantes no domínio sem referência à regra vigente.

## 4. Casos de uso e fronteiras transacionais

### Pix de saída

1. Validar formato e regras locais sem consultar serviços externos.
2. Em uma transação PostgreSQL: registrar a chave de idempotência, criar a operação, reservar fundos sob bloqueio/controle concorrente da conta, registrar os lançamentos de reserva e inserir o evento de consulta DICT na outbox.
3. Um worker lê a outbox e consulta o DICT fora da transação de banco. Timeout/retry preserva o estado e não duplica a reserva.
4. Em nova transação: registrar a resposta validada, aplicar a transição permitida e inserir a mensagem SPI na outbox.
5. O relay envia a mensagem fora da transação. Resultado de envio e callback atualizam o estado separadamente, com correlação e deduplicação.
6. Reserva só é consumida, mantida ou liberada por uma transição explícita e confirmada. Timeout de rede isolado não autoriza liberação automática.

### Pix de entrada

1. Autenticar e validar a origem e o envelope no adapter SPI; limitar tamanho e validar o perfil de mensagem antes do processamento.
2. Em transação única: inserir mensagem na inbox, validar estado e regras da conta, registrar crédito no ledger, atualizar projeções e criar a resposta de negócio na outbox.
3. Uma duplicata com mesma origem, identificador e hash retorna o resultado previamente registrado, sem novo crédito.
4. Mesmo identificador com hash diferente é conflito operacional: não aplicar o pagamento; emitir alerta e preservar evidências.
5. ACK de transporte, resposta de negócio e crédito contabilizado são resultados distintos e rastreáveis.

### Atomicidade e ledger

Toda transição que muda posição financeira grava na mesma transação local:

- estado da transação;
- lançamentos append-only do ledger;
- atualização das projeções de saldo/reserva;
- evento de auditoria aplicável;
- item de outbox ou resultado idempotente.

Débito e crédito de uma transferência devem balancear por moeda. Restrições de banco e validações de domínio impedem lançamentos incompletos. Correções são lançamentos compensatórios com referência ao original; não se atualiza nem exclui lançamento contabilizado.

Projeções de saldo são atualizadas na mesma transação, protegidas por bloqueio de linha ou operação condicional. Elas podem ser reconstruídas a partir do ledger e devem ter processo de reconciliação. A estratégia de concorrência e isolamento deve ser testada com operações simultâneas na mesma conta.

## 5. Idempotência, inbox e outbox

Persistir `inbox`, `outbox` e chave de idempotência com índices únicos e retenção definida.

- Chave de entrada: participante/origem + identificador do protocolo + tipo de mensagem + versão do perfil.
- Chave de requisição: cliente/canal + chave de idempotência; armazenar hash do pedido e resposta final.
- Hash igual em repetição: devolver o resultado armazenado.
- Hash diferente para a mesma chave: conflito explícito, sem repetir efeito financeiro.
- Outbox: estado, tentativas, próxima tentativa, erro sanitizado, instante de criação e correlação.
- Retry com backoff e jitter; limite e fila de intervenção para falhas permanentes. Nunca descartar silenciosamente.
- Worker pode publicar novamente após falha entre envio e marcação local; consumidor deve aceitar duplicatas.
- Expurgo e retenção de inbox/outbox respeitam obrigações operacionais e legais; manter deduplicação pelo período necessário para impedir reaplicação financeira.

## 6. Perfis ISO 20022, SPI, DICT e EndToEndId

O adapter SPI contém conversões entre modelos internos e os perfis externos aprovados. O domínio não conhece `pacs.*`. Cada perfil deve ser identificado por versão e acompanhado de:

- referência oficial, versão e vigência;
- XSD e regras de validação aprovadas;
- mapeamento campo a campo e códigos de rejeição;
- fixtures válidas e inválidas, inclusive compatibilidade para versões suportadas;
- comportamento de transporte, ACK, timeout, retry e correlação;
- evidência de homologação.

Não presumir que o SPI use um MQ genérico ou que um endpoint REST seja suficiente: confirmar o canal, segurança e contrato exigidos para o participante e ambiente.

`EndToEndId` não deve ser montado por concatenação de `ISPB + timestamp + sequência` baseada apenas nesta arquitetura. A geração/validação fica atrás de `EndToEndIdProvider`, implementado conforme a especificação vigente, com comprimento, alfabeto, campos, unicidade e regras temporais testados contra exemplos oficiais. Registrar a versão da regra aplicada. Até essa validação, o gerador não pode ser habilitado em produção.

O adapter DICT aplica autenticação mútua quando exigida, timeouts, limites de conexão, retries seguros e validação de resposta. Não registrar chaves Pix ou respostas integrais em logs.

## 7. Segurança, auditoria e LGPD

- Chaves privadas permanecem em HSM/KMS; nunca em configuração, imagem, log ou banco em claro.
- Assinatura XML e validação de certificados são responsabilidade do adapter de segurança, com rotação, revogação, cadeia de confiança e relógio monitorados.
- Parser XML deve desabilitar DTD e entidades externas, limitar tamanho/profundidade e validar contra esquemas aprovados e fixados; não baixar XSD em tempo de execução.
- TLS/mTLS, autorização por identidade de workload, segregação de ambientes, menor privilégio e rotação de credenciais.
- Mascarar ou tokenizar PII. Aplicar listas permitidas de campos de log; evitar payloads completos, CPF/CNPJ, telefone, e-mail e chave Pix.
- Trilha de auditoria append-only com identidade do ator, instante confiável, ação, referência da transação, versão da regra e hash de evidências quando aplicável. Controlar quem lê e grava; avaliar proteção contra adulteração e requisitos de retenção.
- “Imutável” não significa guardar PII para sempre. Definir retenção, acesso, descarte/anonimização e tratamento de solicitações conforme obrigações legais e regulatórias.
- Nunca incluir dados pessoais ou identificadores de alta cardinalidade como labels de métricas.

## 8. Observabilidade e operação

- Propagar correlation ID e referência da transação em traces; restringir acesso a traces.
- Métricas agregadas: latência por fluxo/resultado, backlog e idade da outbox, duplicatas, rejeições, retries, falhas de integração e diferenças de reconciliação.
- P95/P99 e deadlines são configurados conforme o SLA e o perfil operacional oficialmente aplicáveis; não codificar “resposta em segundos” sem especificar medição e limite.
- Alertar sobre mensagens não processadas, transações em estado ambíguo, certificados próximos do vencimento, falhas de assinatura e divergência entre ledger e projeções.
- Procedimentos operacionais documentados para replay idempotente, reconciliação, intervenção manual auditada e recuperação de desastre.

## 9. Testes e critérios de entrada em produção

1. **Domínio:** testes de transições, invariantes de saldo, valores inválidos, idempotência e operações MED/devolução.
2. **Concorrência:** débito concorrente, reserva duplicada e múltiplas mensagens para a mesma conta.
3. **Banco:** testes de integração reais com PostgreSQL para atomicidade, restrições únicas, rollback e recuperação.
4. **Falhas:** queda antes/depois de publicar, resposta externa atrasada, repetida ou conflitante, indisponibilidade DICT/SPI e worker reiniciado.
5. **Contratos:** XML contra XSD/perfis aprovados, assinaturas, certificados e fixtures versionadas; sem depender apenas de mocks.
6. **Reconciliação:** reconstruir saldo/projeções e detectar lançamento ausente, repetido ou não balanceado.
7. **Segurança:** testes de redação de PII, autorização, parser XML seguro, rotação e revogação de certificados.
8. **Operação:** provar monitoramento, limites de retry, fila de intervenção, recuperação e restauração de backup.
9. **Conformidade:** aprovação dos perfis e fluxos pela área responsável e conclusão de homologação exigida antes de habilitar tráfego real.

## 10. Pendências externas bloqueadoras

Estas decisões não podem ser determinadas apenas pela árvore de diretórios:

- versão vigente dos manuais e perfis SPI/ISO 20022 e respectivos prazos;
- padrão exato do `EndToEndId` e responsabilidade por sua geração em cada fluxo;
- canal de comunicação, certificados, assinatura e regras de homologação do participante;
- SLAs, timeouts, retry, retenção e códigos de resposta obrigatórios;
- regras vigentes de MED, bloqueio cautelar, devolução e tratamento de fraude;
- requisitos legais de auditoria, retenção, acesso e descarte de dados.

Cada pendência deve ser registrada com fonte oficial, versão, data de validação, responsável e testes correspondentes. Sem esses dados, implementar somente contratos internos e adapters de teste; manter o envio/recebimento real desabilitado.
