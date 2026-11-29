# Observabilidade Datadog, W3C Trace Context, Sanitizacao LGPD e Monitores SLO (US-OBS-01 / ADR-010)

> **Escopo:** `pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ingestion-bff-go`, `pfm-ai-worker-python`, `pfm-finops-manager-infra` e `pfm-shared-infra` (`us-east-2` / Datadog Site `us3.datadoghq.com`).
> **Politica FinOps & Ambientes (`ADR-009` / `ADR-010`):** `enable_cloudwatch_logs = false` (`CLOUDWATCH_LOGS_ENABLED = "false"`) em `dev` e `prod`, com amostragem de traces `DD_TRACE_SAMPLE_RATE = 0.05` em `dev` e `DD_TRACE_SAMPLE_RATE = 0.20` em `prod` (`1.0` em ambiente `local`).

---

## 1. Padronizacao de Logs JSON Estruturados & Unified Service Tagging

Todos os 4 servicos de backend emitem exclusivamente **logs JSON estruturados em `stdout`** contendo os campos canonicamente correlacionados entre aplicacao, tenant e distribuicao de traces W3C:

| Campo JSON | Descricao | Fonte / Regra |
| :--- | :--- | :--- |
| `timestamp` / `@timestamp` | Carimbo de tempo UTC em formato ISO-8601 (`RFC3339Nano`) | Gerado na borda do logger de cada runtime |
| `level` | Severidade do evento (`INFO`, `WARN`, `ERROR`, `DEBUG`) | Parametrizado via `LOG_LEVEL` (default `INFO`) |
| `service` / `dd.service` | Nome canonico do microsservico (`pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ingestion-bff-go`, `pfm-ai-worker-python`) | `DD_SERVICE` |
| `env` / `dd.env` | Ambiente de execucao (`dev`, `prod`, `local`) | `DD_ENV` (fallback `APP_ENV`) |
| `version` / `dd.version` | Versao / tag imutavel do artefato OCI | `DD_VERSION` (`var.image_tag`) |
| `tenant_id` | UUID do tenant autenticado (isolamento RLS / JWT) | Extraido do contexto (`ScopedValue` Java 25, `context.Context` Go, `contextvars` Python) |
| `trace_id` / `dd.trace_id` | Identificador de 32 caracteres hexadecimais (128-bit W3C Trace ID) | Extraido ou gerado a partir do header `traceparent` |
| `span_id` / `dd.span_id` | Identificador de 16 caracteres hexadecimais (64-bit W3C Span ID) | Extraido ou gerado a partir do header `traceparent` |
| `traceparent` | Header completo W3C Trace Context (`00-<trace_id>-<span_id>-01`) | Propagado em HTTP -> gRPC -> Kafka -> Worker |
| `message` | Mensagem de negocio ja sanitizada contra vazamento de PII/LGPD | Sanitizador regex deterministico pre-serializacao |

---

## 2. Propagacao Ponta a Ponta do W3C `traceparent`

A correlacao distribuida segue o padrao **W3C Trace Context (`traceparent`)** sem perda de contexto entre chamadas sincronas e assincronas:

1. **Borda HTTP (`pfm-ingestion-bff-go`):**
   - O middleware `observability.Middleware` intercepta toda requisicao HTTP, valida ou gera um header `traceparent` (`00-<32hex>-<16hex>-01`), ecoa o header na resposta HTTP e injeta `traceparent` e `tenant_id` (extraido do JWT) no `context.Context`.
2. **Chamadas Leste-Oeste HTTP/2 & gRPC (`pfm-ingestion-bff-go` -> `pfm-core-ledger-java` / `pfm-forecast-engine-go`):**
   - O cliente Leste-Oeste (`EastWestGrpcBridgeClient`) e o encaminhador SEFAZ (`HttpGrpcBridgeForwarder`) injetam automaticamente o header `traceparent` a partir do `ctx`.
   - No `pfm-core-ledger-java`, o `TraceContextHttpFilter` e o `TraceContextServerInterceptor` (gRPC) vinculam `trace_id`, `span_id`, `traceparent` e `tenant_id` ao SLF4J MDC (`TenantContextHolder` com Java 25 `ScopedValue`).
   - No `pfm-forecast-engine-go`, os interceptors gRPC `UnaryServerInterceptor` e `StreamServerInterceptor` extraem `traceparent` e `x-tenant-id` da metadata gRPC para o `context.Context` e devolvem `traceparent` no response header metadata.
3. **Eventos Assincronos Kafka & Transactional Outbox (`statement.raw.extracted`, `tx.categorized`, `ledger.entry.committed`):**
   - O `StatementEventProducer` (`pfm-ingestion-bff-go`) grava o header Kafka `traceparent` e os atributos `trace_id`/`traceparent` no payload de `statement.raw.extracted`.
   - O `StatementRawExtractedConsumer` (`pfm-ai-worker-python`) extrai `traceparent` e `tenant_id` dos headers/metadata do evento Kafka, vincula via `contextvars` (`bind_log_context`) e propaga o mesmo `traceparent` no header do topico `tx.categorized` (`KafkaCategorizedEventProducer`).
   - O `PostgresRlsLedgerRepositoryAdapter` e o `OutboxRelayScheduler` (`pfm-core-ledger-java`) persistem `metadata.trace_id` e `metadata.traceparent` atomicamente na tabela `outbox_events` e publicam o evento `ledger.entry.committed` com o header `traceparent`, que e consumido pelo `CommittedEntryConsumer` no `pfm-forecast-engine-go` para invalidacao rastreavel do cache Valkey.

---

## 3. Mascaramento Obrigatorio de PII e Segredos (LGPD Zero-Leak)

Antes de serializar qualquer linha no `stdout`, os 4 servicos executam mascaramento deterministico sobre a mensagem, atributos estruturados e stack traces:

- **Chaves sensiveis sempre redigidas (`[REDACTED]`):**
  - `password`, `pdf_password`, `pdfPassword`, `token`, `access_token`, `refresh_token`, `authorization`, `secret`, `api_key`, `apikey`.
- **Dados pessoais e financeiros mascarados:**
  - `cpf` (formato `000.000.000-00` ou 11 digitos contiguos / par chave-valor `cpf=...`) -> `[CPF_MASKED]`;
  - `card_number` / `pan` (13 a 16 digitos de cartao) -> `[PAN_MASKED]`.

---

## 4. Parametrizacao Multi-Ambiente (`dev` vs `prod`) nos Repositorios `*-infra`

Nos 4 repositorios de infraestrutura de backend (`pfm-core-ledger-infra`, `pfm-ingestion-bff-infra`, `pfm-forecast-engine-infra`, `pfm-ai-worker-infra`), os ambientes `terraform/environments/dev` e `terraform/environments/prod` seguem a matriz abaixo:

| Parametro / Variavel | Ambiente `dev` (`develop`) | Ambiente `prod` (`main`) |
| :--- | :--- | :--- |
| `enable_cloudwatch_logs` | `false` (Zero CloudWatch) | `false` (Zero CloudWatch) |
| `DD_SERVICE` | Nome canonico do servico | Nome canonico do servico |
| `DD_ENV` | `dev` | `prod` |
| `DD_VERSION` | `var.image_tag` | `var.image_tag` |
| `DD_LOGS_INJECTION` | `"true"` | `"true"` |
| `DD_TRACE_SAMPLE_RATE` (`var.dd_trace_sample_rate`) | `"0.05"` (5% APM sampling) | `"0.20"` (20% APM sampling) |
| `DD_SITE` | `"us3.datadoghq.com"` | `"us3.datadoghq.com"` |
| `DD_API_KEY` / `DD_CREDENTIAL_ARN` | Injetado via AWS Secrets Manager (`datadog_api_key_secret_arn` de `pfm-shared-infra`) | Injetado via AWS Secrets Manager (`datadog_api_key_secret_arn` de `pfm-shared-infra`) |
| Bootstrap Scale-to-Zero (`desired / min / max`) | `0 / 0 / 0` (ate rollout controlado `FEAT-03`) | `0 / 0 / 0` (ate GMUD na `main`) |

---

## 5. Monitores de SLO Datadog (`pfm-shared-infra/terraform/modules/observability-datadog`)

Os monitores declarados como codigo no modulo `observability-datadog` cobrem os 4 SLOs criticos da plataforma:

1. **SLO de Latencia do Motor Preditivo (`pfm-forecast-engine-go`):**
   - **Indicador (SLI):** Latencia `p95` do RPC `GetRunRateForecast` e `SimulateContractAmortization`.
   - **Meta (Target):** `p95 < 25 ms` (Warning em `20 ms`, Critical em `25 ms`).
2. **SLO de Integridade Contabil & Isolamento Multitenant RLS (`pfm-core-ledger-java`):**
   - **Indicador (SLI):** Taxa de erros `5xx`/excecoes em operacoes de razao contabil e zero violacoes de `app.current_tenant_id`.
   - **Meta (Target):** `99.95%` de disponibilidade e `0` eventos de acesso sem tenant vinculado.
3. **SLO de Ingestao PDF em RAM & Resiliencia SEFAZ (`pfm-ingestion-bff-go`):**
   - **Indicador (SLI):** Taxa de sucesso no parser PDF 100% em RAM com checksum exato (`R$ 0,00` de divergencia) e estado do Circuit Breaker SEFAZ NFC-e.
   - **Meta (Target):** `p95 < 450 ms` para desbloqueio/extracao em RAM e alerta se o Circuit Breaker permanecer `OPEN` por mais de 5 minutos.
4. **SLO do Pipeline de Categorizacao IA em 3 Camadas & DLQ (`pfm-ai-worker-python`):**
   - **Indicador (SLI):** Profundidade da fila SQS `pfm-ai-worker-dlq-${env}` e taxa de fallback do Circuit Breaker da Camada 3 (Gemini Structured Outputs).
   - **Meta (Target):** `ApproximateNumberOfMessagesVisible == 0` na DLQ (Critical se `> 0` mensagens retidas).
