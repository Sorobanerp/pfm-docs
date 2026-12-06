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


---

## 6. Ativacao Full-Stack Datadog APM OTLP, Sidecar Arm64 & Observability as Code (`dev` e `prod`)

- **Instrumentacao OTLP Real (`http://127.0.0.1:4318`):**
  - `pfm-ingestion-bff-go` e `pfm-forecast-engine-go`: inicializam `sdktrace.NewTracerProvider` com exportador `otlptracehttp`, propagacao W3C `TraceContext`/`Baggage`, spans HTTP/gRPC e amostragem `ParentBased(TraceIDRatioBased)`.
  - `pfm-core-ledger-java`: Micrometer OTel Bridge configurado para `http://127.0.0.1:4318/v1/traces` com `OTEL_SERVICE_NAME=pfm-core-ledger-java`, `OTEL_TRACES_SAMPLER=parentbased_traceidratio` e `OTEL_RESOURCE_ATTRIBUTES=env=${DD_ENV},version=${DD_VERSION}`.
  - `pfm-ai-worker-python`: Lambda Arm64 com layer `Datadog-Extension-ARM:67` (`DD_SERVERLESS_LOGS_ENABLED=true`, `DD_SITE=us3.datadoghq.com`) propagando `traceparent` de `statement.raw.extracted` para `tx.categorized`.
- **Sidecar `datadog-agent` Arm64 nas Tasks ECS (`512 CPU / 1024 MiB`):**
  - Imagem oficial `public.ecr.aws/datadog/agent:latest` (`essential = false`, `cpu = 128`, `memoryReservation = 256`, `DD_ECS_FARGATE = "true"`, `DD_APM_ENABLED = "true"`, `DD_OTLP_CONFIG_RECEIVER_PROTOCOLS_GRPC_ENDPOINT = "0.0.0.0:4317"`, `DD_OTLP_CONFIG_RECEIVER_PROTOCOLS_HTTP_ENDPOINT = "0.0.0.0:4318"`, `DD_PROCESS_AGENT_ENABLED = "false"`).
  - Amostragem parametrizada: **`1.0` (`100%`) em `dev`** e **`0.20` (`20%`) em `prod`**, mantendo `enable_cloudwatch_logs = false` (`0` CloudWatch Log Groups).
- **Observability as Code (`pfm-shared-infra/observability/datadog/`):**
  - Dashboard Executivo (`dashboard-pfm-pulse-executive.json`) e 4 Monitores SLO (`monitors-slo.json`) versionados como codigo com modulo opcional `terraform/modules/datadog-observability` (ativacao via `gh secret set DD_APP_KEY --org Sorobanerp`).
- **Validacao ao Vivo (`dev`):**
  - Executadas **15 requisicoes distribuidas** (`Health`, `Cartao`, `RN01 10x`, `RN01 Fatura`, `RN03 Estorno`, `RN04 NFC-e Inflacao`, `SAC/Price Valkey`, `Upload PDF -> Redpanda -> Worker IA -> Core Ledger RDS`, `Dashboard` e `Transacoes`) com `15/15` respostas `200/201` e todos os sidecars `datadog-agent` + `log_router` em estado `RUNNING` apos 90s de ingestao no `us3.datadoghq.com`, seguido de desligamento FinOps (`STOP`).

---

## 7. Auditoria First-Security, Privatizacao de Repositorios & Janela Ao Vivo de 30 Minutos (`dev`)

- **Privatizacao de Repositorios (`Sorobanerp`):** 11 repositorios internos convertidos para `private` (`pfm-contracts`, `pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ingestion-bff-go`, `pfm-ai-worker-python`, `pfm-shared-infra`, `pfm-core-ledger-infra`, `pfm-forecast-engine-infra`, `pfm-ingestion-bff-infra`, `pfm-ai-worker-infra`, `pfm-finops-manager-infra`); `pfm-docs` mantido publico para o portal GitHub Pages.
- **Hardening OTLP & APM Completo:**
  - `pfm-ingestion-bff-go` e `pfm-forecast-engine-go`: exportador `otlptracehttp` corrigido para `WithEndpoint("127.0.0.1:4318")` + `WithInsecure()`;
  - Sidecars `datadog-agent` nos 3 modulos ECS endurecidos para escuta estritamente local em `127.0.0.1:4317` e `127.0.0.1:4318`;
  - Lambda `pfm-ai-worker-python-dev`: ativado `AWS_LAMBDA_EXEC_WRAPPER=/opt/datadog_wrapper`, `DD_TRACE_ENABLED=true`, layer `Datadog-Python312-ARM:115` + `Datadog-Extension-ARM:67`.
- **Janela Continua de 30 Minutos (`60` ciclos x `30s`):**
  - Executadas **`305` requisicoes distribuidas** (`299` `2xx`, `98.03%` sucesso) cobrindo todos os 4 servicos (`BFF`, `Core Ledger RDS`, `Forecast Engine Valkey` e `Redpanda -> Lambda AI Worker -> Core Ledger RDS`, com `16` invocacoes ESM da Lambda e `0` erros), mantendo `0` CloudWatch Log Groups na conta;
  - Encerramento automatico via `pfm-finops-manager-dev` (`stop`) ao final dos 30 minutos (`Desired = 0` nos 4 servicos ECS e RDS `stopping`/`stopped`).

---

## 8. Migracao Full-Stack para Grafana Cloud Free Forever (OpenTelemetry OTLP -> Tempo, Loki, Prometheus)

Para eliminar custos de licenciamento comercial e reduzir em **50%** o consumo de memoria/CPU Fargate nas tasks ECS, toda a telemetria da plataforma foi migrada do Datadog para o **Grafana Cloud Free Forever** via padrao aberto **OpenTelemetry OTLP/HTTP (`http/protobuf`)**:

### 8.1 Auditoria First-Security & Restauracao dos Repositorios para `public`
- Executada varredura integral de historico Git (`gitleaks detect` + auditoria de artefatos `.tfstate`/`.env`/`.pem`/`.key`) nos 10 repositorios internos (`pfm-contracts`, `pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ingestion-bff-go`, `pfm-ai-worker-python`, `pfm-core-ledger-infra`, `pfm-forecast-engine-infra`, `pfm-ingestion-bff-infra`, `pfm-ai-worker-infra`, `pfm-finops-manager-infra`), comprovando **ZERO** credenciais reais expostas (unico alerta em `pfm-core-ledger-java` verificado como fixture de teste `ObservabilityLgpdSanitizerTest.java`).
- Todos os 12 repositorios da organizacao `Sorobanerp` foram restaurados para `public`, restabelecendo a injecao de Organization Secrets (`OTEL_EXPORTER_OTLP_*`, `KAFKA_BROKER`, `AWS_REGION`) no plano GitHub Free.

### 8.2 Arquitetura Zero-Sidecar (256 CPU / 512 MiB) & Zero CloudWatch
- **Segredo Unificado (`pfm/${var.environment}/otel/credentials`):** Hidratado via GitHub OIDC (`sync-dev-secrets.yml`, Protocolo Zero-Touch) com `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_HOST` e `OTEL_EXPORTER_OTLP_AUTH_HEADER`.
- **ECS Fargate (`pfm-ingestion-bff-infra`, `pfm-forecast-engine-infra`, `pfm-core-ledger-infra`):**
  - Sidecar `datadog-agent` removido por completo (`0` sidecars APM), restaurando o dimensionamento economico de **`256 CPU / 512 MiB`** por task;
  - Traces OTLP exportados diretamente da aplicacao via HTTPS TLS 1.2+ para o Grafana Cloud OTLP Gateway (`OTEL_TRACES_SAMPLER_ARG = "1.0"` em `dev` e `"0.20"` em `prod`, com `GET /health` filtrado no BFF para reduzir ruido);
  - Logs JSON estruturados enviados diretamente pelo FireLens (`public.ecr.aws/aws-observability/aws-for-fluent-bit:latest` v3 com plugin nativo `opentelemetry` apontando para `/otlp/v1/logs`, mantendo `enable_cloudwatch_logs = false` e `0` CloudWatch Log Groups na conta AWS).
- **AWS Lambda (`pfm-ai-worker-python` / `pfm-ai-worker-infra`):**
  - Removidas as layers proprietarias do Datadog (`layers = []`, sem `AWS_LAMBDA_EXEC_WRAPPER`);
  - Instrumentacao nativa com `opentelemetry-sdk` + `opentelemetry-exporter-otlp-proto-http` carregando `OTEL_CREDENTIAL_ARN` via boto3 no cold start, extraindo W3C `traceparent` do evento Kafka e chamando `force_flush(5000)` antes do encerramento da invocacao.
- **Observability as Code (`pfm-shared-infra/observability/grafana/`):**
  - Dashboard Executivo (`dashboard-pfm-pulse-executive.json`) e regras de alerta SLO (`alerts-slo.yaml`) versionados na branch `develop`.

### 8.3 Guia Rapido de Consulta no Grafana Cloud
1. **Service Map (Grafana Tempo):** Acesse **Explore -> Tempo -> Service Graph** (ou **Drilldown -> Traces -> Service Map**) filtrando por `deployment.environment = "dev"` para visualizar a topologia `pfm-ingestion-bff-go -> pfm-core-ledger-java / pfm-forecast-engine-go` e o consumo assincrono `pfm-ai-worker-python`.
2. **Traces Distribuidos (Tempo):** Em **Explore -> Tempo -> Search**, filtre por `service.name` (`pfm-ingestion-bff-go`, `pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ai-worker-python`) ou busque diretamente por um `Trace ID` (32 hex) para inspecionar spans HTTP, gRPC, JDBC/PostgreSQL, Valkey e Kafka.
3. **Logs Estruturados (Grafana Loki):** Em **Explore -> Loki**, execute `{service_name=~"pfm-.*"} | json` (ou filtre por `trace_id`) para cruzar os logs JSON estruturados sem PII diretamente com os spans do Tempo.

---

## 9. Otimizacao de Memoria JVM Java 25 (AOT + AppCDS), Runtime Go (`sync.Pool`) & Medicao Comparativa Real (`dev`)

Apos a migracao para Grafana Cloud OTLP (`256 CPU / 512 MiB`), foram aplicadas otimizacoes de runtime e infraestrutura em `dev` (com paridade `prod`) sem alterar nenhuma regra de negocio (`RN01`-`RN04`, RLS, `shopspring/decimal`, parsing PDF em RAM ou mascaramento LGPD):

- **Infraestrutura ECS (`pfm-core-ledger-infra`, `pfm-forecast-engine-infra`, `pfm-ingestion-bff-infra`, `pfm-shared-infra`):**
  - Limites explicitos de container dentro da task `512 MiB`: Java `320/384 MiB`, Go `256/384 MiB` e sidecar `log_router` (`aws-for-fluent-bit:3`) em `64/128 MiB` com filtro `grep` (`Exclude log GET /health`) e autenticacao `http_user`/`http_passwd` (status `RUNNING` confirmado nos 3 servicos, `0` erros);
  - `JAVA_TOOL_OPTIONS` Java 25 LTS Arm64 com `-XX:+UseCompactObjectHeaders`, `-XX:MaxRAMPercentage=65.0`, `-XX:MaxMetaspaceSize=96m`, `-XX:ReservedCodeCacheSize=48m` e G1GC periodico (`15s`);
  - `GOMEMLIMIT=180MiB` e `GOGC=75` nas tasks Go; `lifecycle { ignore_changes = [desired_count] }` nos servicos ECS para convivio harmonico com o FinOps Manager.
- **Core Ledger Java 25 (`pfm-core-ledger-java` PR `#33`):**
  - Profile Maven `native-aot` (`spring-boot:process-aot`), treinamento AppCDS Arm64 (`/app/app.jsa`) no `Dockerfile` multi-stage Distroless, HikariCP (`2..10`, `idle-timeout: 60s`, `keepalive: 30s`), `spring.jpa.open-in-view: false`, buffers Kafka (`1 MB` / `256 KB`) e logs `WARN` para Hibernate/Kafka/OTel (`59/59` testes verdes com Testcontainers PostgreSQL 16).
- **Servicos Go (`pfm-ingestion-bff-go` e `pfm-forecast-engine-go` PR `#34`):**
  - `debug.SetMemoryLimit(180 MiB)` + `debug.SetGCPercent(75)` no `main.go`, `sync.Pool` com `clear()` explicito de RAM no upload PDF e streaming JSON (`json.NewEncoder`), filas OTLP enxutas (`512/128/5s`) e clientes HTTP internos com `MaxIdleConnsPerHost=4` / `IdleConnTimeout=30s` (`go vet` e `go test -race` 100% verdes).

### 9.1 Tabela Comparativa Real (`AWS/ECS` CloudWatch Metrics - Task `256 CPU / 512 MiB`)

| Servico (`us-east-2` / `dev`) | Idle RAM Antes | Idle RAM Depois | Peak RAM (Carga) | Idle CPU | Peak CPU (Carga) | `OOMKilled` / `log_router` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `pfm-core-ledger-java-dev` | `~70.0%` (`log_router` off) | **`64.65%`** (`log_router` on) | **`66.21%`** (`+1.56%`) | `5.53%` | `89.93%` (`34.14%` avg) | `0` / `RUNNING` |
| `pfm-forecast-engine-go-dev` | `~14-15%` (`log_router` off) | **`14.26%`** (`log_router` on) | **`14.26%`** (`+0.00%`) | `1.70%` | `1.66%` (`1.60%` avg) | `0` / `RUNNING` |
| `pfm-ingestion-bff-go-dev` | `~14-15%` (`log_router` off) | **`14.55%`** (`log_router` on) | **`15.23%`** (`+0.68%`) | `2.71%` | `4.20%` (`3.26%` avg) | `0` / `RUNNING` |

> **Nota Tecnica:** A metrica `AWS/ECS MemoryUtilization` contabiliza a task Fargate completa (aplicacao + proxy Envoy `ecs-service-connect` + sidecar FireLens `log_router` v3). Com `log_router` agora `RUNNING` (~`35-45 MiB` adicionais), a reducao liquida real da JVM Java 25 foi de aproximadamente **`65-75 MiB`**, mantendo margem segura de `~173 MiB` livres na task mesmo sob rajada (`0` `OOMKilled`).
> **Latencia na Bateria de 30 Requisicoes Distribuidas:** `p50 = 450.25 ms`, `avg = 609.31 ms`, `p95 = 1006.49 ms`, `0` erros `5xx`, seguido de desligamento obrigatorio via `pfm-finops-manager-dev` (`stop`) com `Desired = 0` nos 4 servicos ECS, RDS `stopping` e `0` CloudWatch Log Groups.

### 9.2 Prova Real de `imageDigest` (ECR == ECS) & Refinamento Final (Sem NMT, `-XX:-ShrinkHeapInSteps`, Go `140MiB`/`GOGC=60`)

- **Pipelines CI 100% Verdes (`feature/memory-tuning-and-ci-fix -> develop`):** Corrigidas 6 CVEs Trivy no `pfm-core-ledger-java` (`grpc 1.75.0`, `kafka-clients 3.9.2`, `guava 33.7.2-android`, `org.lz4:lz4-java 1.8.1`, `at.yawk.lz4:lz4-java 1.11.4`, `snappy-java 1.1.10.9`), falso positivo `gitleaks` em fixture de teste LGPD e falsos positivos `Gosec`/`Semgrep` em Go; todas as 6 PRs (`3` infra + `3` app) mergeadas apos 100% checks CI verdes.
- **Prova Real de Digest (`ECS == ECR`, `MATCH: true`, `10/10` smoke `200/201`, `0` reinicios):**
  - `pfm-core-ledger-java-dev:11` (`sha256:cd4e3a5ec7b90f1af3d70dea1c7a9d40e505f4bc7e7ad1b3713fd6355ca3c528`): Idle **`63.09%-63.28%`** (`~323 MiB`, CPU `3.73%-4.05%`) -> Pos-Smoke GC **`65.23%`** (`~334 MiB`, CPU **`3.37%`**);
  - `pfm-forecast-engine-go-dev:11` (`sha256:68896cb19bf07bbbd9a8d8a3b69a8bbccb9d045fc90cfedb4cfa25ec3f1956d5`): Idle **`14.06%`** (`~72 MiB`, CPU `1.97%`) -> Pos-Smoke GC **`14.26%`** (`~73 MiB`, CPU **`1.91%`**);
  - `pfm-ingestion-bff-go-dev:11` (`sha256:4e6232ade130b1ed01d5e7d77f75883af375ba796b2064805a60045cbd5dd165`): Idle **`14.65%`** (`~75 MiB`, CPU `2.47%`) -> Pos-Smoke GC **`14.97%`** (`~76.6 MiB`, CPU **`2.56%`**).
- Encerrado via `pfm-finops-manager-dev` (`stop`) confirmando `Desired = 0` nos 4 servicos ECS, RDS `stopping` e `0` CloudWatch Log Groups.

---

## 10. Hardening & Remediacao de CVEs (Aikido Security - Backlog de Seguranca)

Os apontamentos preventivos do **Aikido Security** (GitHub App nativo + DAST OAuth2) foram catalogados para execucao isolada em branches dedicadas a partir de `develop`:

1. **`fix/java-deps-cves` (`pfm-core-ledger-java`):**
   - Apache Tomcat `10.1.48 -> 10.1.55` (`CVE-2026-47884`, `CVE-2026-43512`, `CVE-2026-41293`, `CVE-2026-43515`, `CVE-2026-24880`, `CVE-2026-25854`, `CVE-2026-55956`);
   - Jackson `2.19.2 -> 2.21.4` (`CVE-2026-54512`, `CVE-2026-54513`, `CVE-2026-54515`);
   - Netty / Spring Boot (`CVE-2025-55163`, `CVE-2026-42198`, `CVE-2026-49844`, `CVE-2026-45292`).
2. **`fix/ci-supply-chain-actions` (Workflows `.github/workflows/`):**
   - Atualizacao de GitHub Actions (`v5 -> v5.3.1 / v6.0.0` para `CVE-2025-58178` e `CVE-2025-59844`) e verificacao de checksum SHA-256 nos downloads binarios (`gitleaks`, `buf`).
3. **`fix/infra-hardening` (`*-infra` / `pfm-shared-infra`):**
   - Hardening de criptografia e rede em `aws_db_instance`, `aws_elasticache_replication_group`, `azurerm_storage_account` e `google_storage_bucket`.

---

## 11. Promocao Controlada v1.0.0, Janela de 20 Minutos em prod e Destruicao FinOps

A promocao controlada `develop -> release/v1.0.0 -> main` (tag `v1.0.0`) foi concluida em 3 ondas sequenciais em todos os 13 repositorios da plataforma, com provisionamento completo do ambiente `prod` (`us-east-2`), janela de observacao de 20 minutos e destruicao total FinOps (`tofu destroy`) em ordem inversa:

| Servico (`pfm-ecs-pilot-prod`) | Digest (`ECR :prod-latest == ECS`) | RAM 20m (`Avg / Max`) | CPU 20m (`Avg / Latest`) | Restarts |
| :--- | :--- | :---: | :---: | :---: |
| `pfm-core-ledger-java-prod` | `sha256:d5f5c8de...` (`MATCH`) | `65.73% / 67.97%` | `9.84% / 6.84%` | `0` |
| `pfm-forecast-engine-go-prod` | `sha256:daab56d9...` (`MATCH`) | `14.24% / 14.45%` | `1.58% / 1.49%` | `0` |
| `pfm-ingestion-bff-go-prod` | `sha256:fbd48cda...` (`MATCH`) | `14.61% / 14.84%` | `1.67% / 1.53%` | `0` |
| `pfm-web-nextjs-prod` | Congelado (`0 / 0 / 0`) | `0%` | `0%` | `0` |

- **Smoke Suite (`prod` ALB):** `15/15` respostas `200`/`201` (`Health`, `Cartao`, `RN01 10x`, `RN03` estorno, `RN04` NFC-e com `PERSONAL_INFLATION_DETECTED`, `SAC/PRICE` Valkey, `Upload PDF` com `ChecksumValid: true` via Redpanda/AI Worker/RDS, `Dashboard FAMILY` e `Transactions` RLS).
- **SonarCloud (`main`):** `pfm-core-ledger-java` **OK** (`91.1%` cov, `0` bugs), `pfm-forecast-engine-go` **OK** (`98.7%` cov, `0` bugs/vulns), `pfm-ingestion-bff-go` **OK** (`100.0%` cov, `0` bugs/vulns), `pfm-web-nextjs` **OK**; `pfm-ai-worker-python` `ERROR` (`46.3%` cov, `1` vuln) catalogado no backlog.
- **Aikido Security (OAuth2 + DAST `200`):** `50` issue groups abertos (`8` critical, `9` high, `25` medium, `8` low) mapeados para as branches de remediacao da Secao 10.
- **Destruicao FinOps (`tofu destroy`):** 100% dos 7 stacks de `prod` destruidos em ordem inversa (`0` tasks ECS, `0` ALBs/NAT/RDS/Valkey de `prod`, `0` CloudWatch Log Groups, `dev` em `STOP`), mantendo apenas S3 remote state, codigo `main`/`develop` e registros ECR.
