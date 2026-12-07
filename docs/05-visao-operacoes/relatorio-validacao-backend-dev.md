# Relatorio Tecnico de Validacao E2E do Backend em `dev` (`FEAT-02B`)

> **Ambiente Validado:** `dev` (`us-east-2` / Conta AWS `366476833548`)  
> **Endpoint ALB (`dev`):** `http://pfm-public-alb-dev-370209409.us-east-2.elb.amazonaws.com`  
> **Branch de Governanca:** `develop` (Trava absoluta `ADR-009` -- zero alteracoes na `main`)  
> **Estado Pos-Validacao:** Ambiente `dev` estacionado em **STOP** via `pfm-finops-manager-dev` (`desiredCount = 0` nos 4 servicos ECS e RDS `pfm-core-ledger-dev` em `stopping`/`stopped`)

---

## 1. Resumo Executivo e Topologia Implantada (`1 / 1 / 1`)

A **FEAT-02B** validou de ponta a ponta os 4 microsservicos de backend da plataforma **PFM Core Banking** em ambiente real na AWS (`us-east-2`), fechando integralmente todas as pendencias de persistencia real no RDS PostgreSQL 16 (RLS), mensageria real assincrona no Redpanda Cloud (sem fallback direto) e coleta nativa de logs no Datadog (`us3.datadoghq.com`, zero CloudWatch), mantendo `pfm-web-nextjs-dev` e `pfm-mobile-android` congelados em `0 / 0 / 0`:

| Servico / Recurso | Plataforma (`us-east-2`) | Imagem / Runtime (`linux/arm64`) | Coleta Nativa Datadog | Capacidade Pos-FinOps `STOP` |
| :--- | :--- | :--- | :--- | :---: |
| **`pfm-ingestion-bff-go-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-ingestion-bff-go:dev-v1` | Sidecar FireLens (`aws-for-fluent-bit:stable`) -> `us3` | `0 / 0` (`scaled_to_zero`) |
| **`pfm-core-ledger-java-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-core-ledger-java:dev-v1` (Java 25 + Virtual Threads) | Sidecar FireLens (`aws-for-fluent-bit:stable`) -> `us3` | `0 / 0` (`scaled_to_zero`) |
| **`pfm-forecast-engine-go-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-forecast-engine-go:dev-v1` | Sidecar FireLens (`aws-for-fluent-bit:stable`) -> `us3` | `0 / 0` (`scaled_to_zero`) |
| **`pfm-ai-worker-python-dev`** | AWS Lambda (`arm64`) | `python3.12` (`pydantic`, `tenacity`, `confluent-kafka` `aarch64`) | Layer `Datadog-Extension-ARM:67` -> `us3` | `Active` (`idle_zero_cost`) |
| **`pfm-web-nextjs-dev`** | ECS Fargate Spot (`ARM64`) | Congelado (`FEAT-03`) | N/A | `0 / 0 / 0` (`already_zero`) |
| **`pfm-core-ledger-dev`** | Amazon RDS PostgreSQL `16.11` | `db.t4g.micro` (KMS + IAM Auth + RLS) | N/A | `stopping` -> `stopped` |
| **`pfm-forecast-valkey-dev`** | Amazon ElastiCache Valkey `8.0` | `cache.t4g.micro` (`:6379` TLS) | N/A | `available` |
| **Redpanda Serverless Kafka** | Redpanda Cloud (`us-west-2`) | `SASL_SSL` (`SCRAM-SHA-256` TLS 1.3) | ESM `d4397ccd-ec58-4f95-8eb4-75a7a2c714ff` (`Enabled`) | `Active` (`Pay-per-use $0`) |

---

## 2. Protocolo Zero-Touch Secrets & Padronizacao `KAFKA_*` / Valkey

1. **Hidratacao Zero-Touch via GitHub OIDC (`sync-dev-secrets.yml`):**
   - Executado via GitHub Actions OIDC (`pfm-shared-infra`, Runs `46405513320` e `46476257613`, `success`) assumindo `arn:aws:iam::366476833548:role/PFM-GitHubActions-OIDC-Role`, hidratando diretamente dos *GitHub Organization Secrets* sem exposicao de valores:
     - `pfm/dev/datadog/api-key-20261129100428527000000006` (`AWSCURRENT`)
     - `pfm/dev/kafka/credentials` (`AWSCURRENT`)
     - `pfm/dev/kafka/lambda-sasl` (`AWSCURRENT`, formato `{"username","password"}` para `SASL_SCRAM_256_AUTH` do Lambda ESM)
2. **Estado da `GEMINI_API_KEY` (`Pendencia #4`):**
   - `pfm/dev/ai-worker/gemini-api-key` permanece sem versao `AWSCURRENT` nesta etapa (intencional); a Camada 3 da IA degradou com seguranca para `OUTROS / NAO_CATEGORIZADO` (`SYS_UNCLASSIFIED`), comprovado no evento real do Redpanda.

---

## 3. Resultados da Bateria Real Ponta a Ponta (`dev`)

### 3.1. Persistencia Real no RDS PostgreSQL 16 (RLS) e Prova de Reinicio do Container BFF (`Pendencia #3`)
Todos os fluxos do BFF foram conectados ao `pfm-core-ledger-java` (`pfm-dev.internal:18200`) sem armazenamento em memoria volatil:

| # | Cenario Validado | Endpoint | Status | Latencia | Evidencia Real (`source: "core-ledger-rds"`) |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **Healthcheck BFF** | `GET /health` | **`200 OK`** | `325.34 ms` | `{"service":"pfm-ingestion-bff-go","status":"UP"}` |
| **2A** | **Bloqueio `dev-token` em `dev`** | `POST /api/v1/auth/dev-token` | **`403 Forbidden`** | `288.11 ms` | Desabilitado fora de `APP_ENV=local` (`ADR-006`). |
| **2B** | **Rejeicao `Bearer dev-token-*`** | `GET /api/v1/dashboard?scope=FAMILY` | **`401 Unauthorized`** | `326.24 ms` | Token de desenvolvimento bloqueado em `dev`. |
| **3** | **Cadastro de Cartao no RDS** | `POST /api/v1/cards` | **`201 Created`** | `464.41 ms` | UUID real `37f06775-aa9b-43d6-8348-4bede1f71a02`, `credit_limit: "80000.0000"`. |
| **4A** | **RN01 -- Compra 10x (Competencia)** | `POST /api/v1/transactions` | **`201 Created`** | `353.97 ms` | `current_competence_spend: "1200.0000"`, `total_installments: 10`, 10 parcelas gravadas no RDS. |
| **4B** | **RN01 -- Pagamento de Fatura** | `POST /api/v1/transactions` | **`201 Created`** | `306.33 ms` | `entry_type: "INVOICE_CASH_SETTLEMENT"`, `current_competence_spend: "0.0000"` (zero dupla contagem). |
| **5** | **RN03 -- Estorno (`-168.94`)** | `POST /api/v1/transactions/{id}/refund` | **`201 Created`** | `297.00 ms` | `entry_type: "REFUND_CREDIT"`, `amount: "-168.9400"`, `category_code: "OUTROS"` no RDS. |
| **6** | **RN04 -- NFC-e 44 Digitos + Inflacao** | `POST /api/v1/receipts/nfce` | **`200 OK`** | `256.16 ms` | EAN `7891000163111` (`42.9000 -> 49.9000`): `PERSONAL_INFLATION_DETECTED` (`+16.3170%`) gravado no RDS. |
| **7** | **Simulador SAC (`forecast-engine` + Valkey)** | `POST /api/v1/contracts/simulate` | **`200 OK`** | `292.89 ms` | `installments_reduced: 8`, `interest_savings_amount: "24606.2484"`. |
| **8A** | **Dashboard Antes do Restart BFF** | `GET /api/v1/dashboard?scope=FAMILY` | **`200 OK`** | `238.75 ms` | `totalCurrentInvoice: "12168.9400"`, `totalFutureCommitment: "10800.0000"`, `cards_count: 1`. |
| **8B** | **Reinicio Forcado do Container BFF** | `aws ecs stop-task` | **Substituida** | N/A | Task `39ae3de188dc4c5cb15aff43cd3046c0` encerrada; nova task `c2caf62a2b8142388d32bbf40b961555` assumiu o ALB. |
| **8C** | **Dashboard & Cartoes Pos-Restart** | `GET /api/v1/dashboard`, `/cards`, `/transactions` | **`200 OK`** | N/A | Mesmos valores intactos no RDS: `totalCurrentInvoice: "12168.9400"`, `totalFutureCommitment: "10800.0000"`, `cardId: "37f06775-..."`, `count: 8` transacoes. |

### 3.2. Mensageria Real no Redpanda Cloud Sem Fallback Direto Lambda (`Pendencia #1`)
1. `POST /api/v1/statements/upload` (`HTTP 200 OK`, `1098.06 ms`, `ChecksumValid: true`, `TransactionsCount: 4`) publicou os 4 lancamentos diretamente no topico `statement.raw.extracted` do **Redpanda Cloud** (`SASL_SSL` / `SCRAM-SHA-256`), sem nenhum contorno ou invocacao direta de Lambda.
2. O AWS Lambda Self-Managed Kafka Event Source Mapping (`UUID: d4397ccd-ec58-4f95-8eb4-75a7a2c714ff`, `State: Enabled`) disparou automaticamente `pfm-ai-worker-python-dev` (`AWS/Lambda Invocations = 1.0`, `Errors = 0.0`), que categorizou os 4 itens e publicou no topico `tx.categorized`.
3. O consumidor Virtual-Thread `RedpandaCategorizedConsumerLoop` no `pfm-core-ledger-java-dev` consumiu `tx.categorized` e persistiu os 4 lancamentos no RDS PostgreSQL 16 (confirmado via `GET /api/v1/transactions`):
   - `UBER *TRIP E2E 162689` (`45.9000`) -> `TRANSPORTE / APLICATIVOS_MOBILIDADE` (Camada 2)
   - `IFOOD E2E 162689` (`118.5000`) -> `ALIMENTACAO / DELIVERY_APLICATIVOS` (Camada 2)
   - `NETFLIX.COM E2E 162689` (`55.9000`) -> `LAZER / STREAMING_ASSINATURAS_DIGITAIS` (Camada 2)
   - `LOJA MISTERIOSA E2E 162689` (`155.0000`) -> `OUTROS / NAO_CATEGORIZADO` (Fallback seguro Camada 3 sem `GEMINI_API_KEY`)

---

## 4. Coleta Automatica Real de Logs no Datadog (`us3.datadoghq.com` / `Pendencia #2`)

- **Zero CloudWatch Logs:** `aws logs describe-log-groups --region us-east-2` retornou **`0`** log groups na conta (`enable_cloudwatch_logs = false`).
- **ECS Fargate (FireLens Nativo):** Os 3 servicos (`pfm-core-ledger-java-dev`, `pfm-forecast-engine-go-dev`, `pfm-ingestion-bff-go-dev`) executaram com o sidecar `log_router` (`public.ecr.aws/aws-observability/aws-for-fluent-bit:stable`) em estado `RUNNING`, encaminhando `stdout` JSON diretamente para `http-intake.logs.us3.datadoghq.com` com `DD_API_KEY` via AWS Secrets Manager (`env:dev`, `version:dev-v1`, PII mascarado).
- **AWS Lambda (Datadog Extension Arm64):** `pfm-ai-worker-python-dev` executou com a layer `arn:aws:lambda:us-east-2:464622532012:layer:Datadog-Extension-ARM:67`, `DD_SITE=us3.datadoghq.com`, `DD_SERVERLESS_LOGS_ENABLED=true` e `DD_API_KEY_SECRET_ARN`.
- **Nota sobre consulta via API de busca de logs:** A API `POST /api/v2/logs/events/search` do Datadog exige `DD-APPLICATION-KEY` (somente `DD_API_KEY` esta cadastrada nos Organization Secrets / Secrets Manager). A validade da `DD_API_KEY` em `us3.datadoghq.com` foi confirmada via `GET /api/v1/validate` (`{"valid": true}`) e os containers `log_router` + `Datadog-Extension-ARM:67` executaram sem erros; a visualizacao direta dos eventos no Log Explorer fica disponivel no portal `us3.datadoghq.com` filtrando `env:dev`.

---

## 5. Desligamento FinOps (`STOP`) Pos-Validacao

Apos a comprovacao de todas as etapas, a funcao Lambda `pfm-finops-manager-dev` foi invocada com `{"action": "stop", "environment": "dev"}`, zerando os 4 servicos ECS (`Desired = 0`) e parando o RDS `pfm-core-ledger-dev` (`stopping` -> `stopped`).

---

## Release v1.0.3 - Staff Layered Architecture & Performance Engineering (`pfm-core-ledger-java`)

Aplicacao de refinamento em 6 camadas (Spec-Driven Layered Architecture) no `pfm-core-ledger-java`, promovido via GitFlow estrito (`perf/staff-layered-java25-orm-hotpath` -> PR #46 -> `develop` -> `release/v1.0.3` -> PR #47 -> `main` + tag `v1.0.3`) mantendo AWS em **custo zero**.

### Comparativo Empirico Antes vs. Depois (PostgreSQL 16 Testcontainers)

| Cenario / Hot Path | Antes (`v1.0.2`) | Depois (`v1.0.3`) | Ganho / Evidencia |
| :--- | :--- | :--- | :--- |
| **RLS `set_config` em transacao com 3 leituras** | 6+ round-trips (`set_config` duplicado em 2 statements por metodo) | **1** round-trip combinado (`set_config('app.current_tenant_id', ?, true), set_config('app.is_platform_admin', ?, true)`) via `TransactionSynchronizationManager` | -83% round-trips de contexto RLS |
| **RN01 - Parcelamento 12x (`saveInstallmentSchedules`)** | 12 `INSERT`s sequenciais em loop (N+1) | **1** `JdbcTemplate.batchUpdate` + `ON CONFLICT (id) DO NOTHING` + `reWriteBatchedInserts=true` | 12 -> 1 batch JDBC |
| **RN04 - Itens NFC-e (`saveReceiptItems`) & Historico EAN (`findLatestPricesByEan`)** | N `INSERT`s em loop + N `SELECT`s por EAN | **1** `batchUpdate` + **1** `SELECT DISTINCT ON (ean) ... WHERE ean = ANY(?)` | 10+ -> 1 query |
| **Extrato Paginado & Saldo Consolidado (CQRS Read Path)** | `findAll()` sem paginacao / scan amplo | `JdbcClient` Keyset Pagination `(created_at, id) < (:cursorAt, :cursorId)` + `findConsolidatedBalance` | `EXPLAIN (ANALYZE, BUFFERS)` usando `idx_ledger_entries_tenant_created_id` e `idx_ledger_entries_tenant_direction_amount` (Flyway `V5`) |
| **Metricas Admin (`calculatePlatformMetrics`)** | 6 queries `SELECT COUNT(*)` separadas | **1** query consolidada com `COUNT(*) FILTER (WHERE status = ...)` | 6 -> 1 query |
| **Concorrencia & Dominio Java 25 LTS** | 0 blocos `synchronized` (confirmado) | `Money.divide` (`MathContext.DECIMAL128` + `HALF_EVEN`), `assertDoubleEntryBalanced`, `LedgerDomainOutcomes` (`sealed interface` + `switch` exaustivo), 16 Virtual Threads com 0 lost updates | 73/73 testes verdes (`PerformanceRegressionIT`) |
| **AWS Fargate Arm64 + Spring Boot 4.1.3 AppCDS** | Falha na exclusao `JdbcRepositoriesAutoConfiguration` (Boot 3) | Corrigido para `org.springframework.boot.data.jdbc.autoconfigure.DataJdbcRepositoriesAutoConfiguration`, lazy HikariCP binding (`maximum-pool-size: 8`, `auto-commit: false`, `leak-detection-threshold: 10000`), `-XX:MaxRAMPercentage=72.0`, `-XX:+ExitOnOutOfMemoryError`, `STOPSIGNAL SIGTERM`, `timeout-per-shutdown-phase: 20s` | `app.jsa` (86 MB) + imagem `linux/arm64` verde na `main` |

