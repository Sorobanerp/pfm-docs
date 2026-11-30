# Relatorio Tecnico de Validacao E2E do Backend em `dev` (`FEAT-02B`)

> **Ambiente Validado:** `dev` (`us-east-2` / Conta AWS `366476833548`)  
> **Endpoint ALB (`dev`):** `http://pfm-public-alb-dev-370209409.us-east-2.elb.amazonaws.com`  
> **Branch de Governanca:** `develop` (Trava absoluta `ADR-009` -- zero alteracoes na `main`)  
> **Estado Pos-Validacao:** Ambiente `dev` estacionado em **STOP** via `pfm-finops-manager-dev` (`desiredCount = 0` nos 4 servicos ECS e RDS `pfm-core-ledger-dev` em `stopping`/`stopped`)

---

## 1. Resumo Executivo e Topologia Implantada (`1 / 1 / 1`)

A **FEAT-02B** validou de ponta a ponta os 4 microsservicos de backend da plataforma **PFM Core Banking** em ambiente real na AWS (`us-east-2`), mantendo `pfm-web-nextjs-dev` e `pfm-mobile-android` congelados em `0 / 0 / 0`:

| Servico / Recurso | Plataforma (`us-east-2`) | Imagem / Runtime (`linux/arm64`) | Capacidade Durante E2E | Capacidade Pos-FinOps `STOP` |
| :--- | :--- | :--- | :---: | :---: |
| **`pfm-ingestion-bff-go-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-ingestion-bff-go:dev-v1` | `1 / 1 / 1` (`healthy` no ALB) | `0 / 0` (`scaled_to_zero`) |
| **`pfm-core-ledger-java-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-core-ledger-java:dev-v1` (Java 25 + Virtual Threads) | `1 / 1 / 1` (`pfm-dev.internal:18200`) | `0 / 0` (`scaled_to_zero`) |
| **`pfm-forecast-engine-go-dev`** | ECS Fargate Spot (`ARM64`) | `.../pfm/pfm-forecast-engine-go:dev-v1` | `1 / 1 / 1` (`pfm-dev.internal:18110`) | `0 / 0` (`scaled_to_zero`) |
| **`pfm-ai-worker-python-dev`** | AWS Lambda (`arm64`) | `python3.12` (`pydantic` + `tenacity` `aarch64`) | `Active` (On-Demand) | `Active` (`idle_zero_cost`) |
| **`pfm-web-nextjs-dev`** | ECS Fargate Spot (`ARM64`) | Congelado (`FEAT-03`) | `0 / 0 / 0` | `0 / 0 / 0` (`already_zero`) |
| **`pfm-core-ledger-dev`** | Amazon RDS PostgreSQL `16.11` | `db.t4g.micro` (KMS + IAM Auth + RLS) | `available` | `stopping` -> `stopped` |
| **`pfm-forecast-valkey-dev`** | Amazon ElastiCache Valkey `8.0` | `cache.t4g.micro` (`:6379` TLS) | `available` | `available` |
| **Redpanda Serverless Kafka** | Redpanda Cloud (`us-east`) | `SASL_SSL` (`SCRAM-SHA-256` TLS 1.3) | `Active` | `Active` (`Pay-per-use $0`) |
| **Datadog Observability** | Datadog SaaS (`us3.datadoghq.com`) | Structured JSON Logs + W3C `traceparent` (`5%` sample rate) | `HTTP 202 Accepted` | `Active` |

---

## 2. Protocolo Zero-Touch Secrets & Padronizacao `KAFKA_*` / Valkey

1. **Hidratacao Zero-Touch via GitHub OIDC (`sync-dev-secrets.yml`):**
   - O workflow `.github/workflows/sync-dev-secrets.yml` no repositorio `Sorobanerp/pfm-shared-infra` (`branch: develop`, Run ID `46405513320`) assumiu `arn:aws:iam::366476833548:role/PFM-GitHubActions-OIDC-Role` e hidratou os segredos do AWS Secrets Manager diretamente a partir dos *GitHub Organization Secrets* (`DD_API_KEY`, `KAFKA_BROKER`, `KAFKA_USERNAME`, `KAFKA_PASSWORD`, `KAFKA_SASL_MECHANISM`), sem jamais exibir valores em logs ou arquivos:
     - `pfm/dev/datadog/api-key-20261129100428527000000006` (`AWSCURRENT`)
     - `pfm/dev/kafka/credentials` (`AWSCURRENT`)
2. **Alinhamento Redpanda Serverless Kafka & ElastiCache Valkey:**
   - Removido o segredo legado `pfm/dev/upstash/redis` e padronizado `pfm/${var.environment}/kafka/credentials` com chaves JSON `KAFKA_BROKER`, `KAFKA_USERNAME`, `KAFKA_PASSWORD` e `KAFKA_SASL_MECHANISM` (`SCRAM-SHA-256` sobre `SASL_SSL` TLS 1.2+);
   - `REDIS_ADDR` apontado diretamente para o endpoint real do **ElastiCache Valkey 8.0** em `dev`: `master.pfm-forecast-valkey-dev.wsh6hi.use2.cache.amazonaws.com:6379`.

---

## 3. Resultados da Bateria de Testes E2E (`ETAPA 4`)

Todos os cenarios foram executados contra o ALB publico de `dev` (`http://pfm-public-alb-dev-370209409.us-east-2.elb.amazonaws.com`) com propagacao W3C Trace Context (`traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`) e isolamento multi-tenant (`X-Tenant-ID: 11111111-1111-1111-1111-111111111111`):

| # | Cenario Validado | Endpoint / Alvo | HTTP Status | Latencia | Evidencia / Resultado Observado |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **Healthcheck BFF & Protocolos** | `GET /health` | **`200 OK`** | `353.57 ms` | `{"service":"pfm-ingestion-bff-go","status":"UP","protocols":["HTTP/2","HTTP/3-QUIC-Ready","gRPC"]}` |
| **2A** | **Bloqueio de Geracao `dev-token` em `dev`** | `POST /api/v1/auth/dev-token` | **`403 Forbidden`** | `317.39 ms` | `{"error":"dev-token endpoint is strictly disabled outside APP_ENV=local or development"}` |
| **2B** | **Rejeicao de `Bearer dev-token-*` em `dev`** | `GET /api/v1/dashboard?scope=FAMILY` | **`401 Unauthorized`** | `235.66 ms` | Token `dev-token-tenant-a` ignorado fora de `APP_ENV=local`; requisicao barrada pelo middleware Zero-Trust (`ADR-006`). |
| **3** | **Cadastro de Cartao de Credito** | `POST /api/v1/cards` | **`201 Created`** | `236.05 ms` | `card_id: "card-4532-11111111"`, `issuer: "ITAU"`, `credit_limit: "80000.00"`, `available_limit: "80000.00"`. |
| **4A** | **RN01 -- Compra Parcelada 10x (Competencia)** | `POST /api/v1/transactions` | **`201 Created`** | `259.12 ms` | Compra `12000.00` em `10x`: `current_competence_spend: "1200.00"`, cronograma `01/10` (`2026-11`) a `10/10` gerado sem dupla contagem. |
| **4B** | **RN01 -- Pagamento de Fatura (`SYS_BILL_PAYMENT`)** | `POST /api/v1/transactions` | **`201 Created`** | `246.65 ms` | `category_code: "SYS_BILL_PAYMENT"`, `payment_method: "BILL_PAYMENT"`, neutralizando dupla contagem entre competencia e caixa. |
| **5** | **RN03 -- Estorno de Cartao (`-168.94`)** | `POST /api/v1/transactions/{id}/refund` | **`201 Created`** | `297.26 ms` | `entry_type: "REFUND_CREDIT"`, `amount: "-168.94"`, `category_code: "COMPRAS"` (preserva categoria original e recompoe limite do cartao). |
| **6** | **RN04 -- NFC-e 44 Digitos + Inflacao Pessoal EAN** | `POST /api/v1/receipts/nfce` | **`200 OK`** | `297.52 ms` | Chave de 44 digitos validada; EAN `7891000100103` (`42.90 -> 49.90`) disparou `PERSONAL_INFLATION_DETECTED` (`+16.32% > 10%`). |
| **7A** | **Simulador SAC (`pfm-forecast-engine-go` + Valkey)** | `POST /api/v1/contracts/simulate` | **`200 OK`** | `246.75 ms` | Saldo `360000.00` (`120m`, amortizacao extra `25000.00`): `installments_reduced: 8`, `interest_savings_amount: "24606.2484"`. |
| **7B** | **Simulador PRICE (`pfm-forecast-engine-go` + Valkey)** | `POST /api/v1/contracts/simulate` | **`200 OK`** | `327.45 ms` | Saldo `120000.00` (`48m`, amortizacao extra `10000.00`): `REDUCE_INSTALLMENT` calculado com `shopspring/decimal` e cacheado no Valkey. |
| **8** | **Dashboard `FAMILY` (`pfm-core-ledger-java` + RDS RLS)** | `GET /api/v1/dashboard?scope=FAMILY` | **`200 OK`** | `306.65 ms` | Agregacao real via `pfm-core-ledger-java-dev` + PostgreSQL 16 RLS: `expectedIncome: 18500.0`, `incomeCommitmentPct: 103.45`, `trafficLight: "RED"`. |
| **9** | **Upload PDF Protegido 100% em RAM (`R$ 0,00` diff)** | `POST /api/v1/statements/upload` | **`200 OK`** | `820.11 ms` | `StatementID: "stmt-itau-4532-2026-11"`, `ChecksumValid: true`, `checksum_diff: "0.00"`, `TransactionsCount: 4`, 4 `IdempotencyKeys` SHA-256 geradas. |
| **10** | **Categorizacao 3 Camadas (`pfm-ai-worker-python-dev`)** | `aws lambda invoke` (`statement.raw.extracted`) | **`200 OK`** | n/a (invocacao CLI) | `UBER *TRIP` -> `VAR_MOBILITY_APP` (`0.94`), `IFD*IFOOD` -> `VAR_FOOD_DELIVERY` (`0.96`), `NETFLIX.COM` -> `VAR_SUBSCRIPTIONS` (`0.96`), `LOJA MISTERIOSA XYZ` -> fallback seguro Camada 3 `SYS_UNCLASSIFIED` (`requires_inbox_review: true`). |

---

## 4. Auditoria de Observabilidade Datadog (`us3.datadoghq.com` / `env:dev`)

> **Limitacoes conhecidas (transparencia):**
> 1. Os logs enviados ao Datadog nesta rodada foram **emitidos pelo script de validacao** (payload sintetico com o formato estruturado esperado e o mesmo `trace_id`), e **nao** coletados dos containers. Isso prova a chave, o site `us3` e o contrato de campos, mas **nao** a coleta automatica dos servicos. A coleta real (Datadog Agent/FireLens sidecar) permanece pendente, pois `enable_cloudwatch_logs = false`.
> 2. O broker Redpanda Serverless autentica (`SASL_SSL`/`SCRAM-SHA-256`), mas o usuario SASL **nao possui ACL `CREATE/WRITE` de topico** (`TOPIC_AUTHORIZATION_FAILED`). Em `APP_ENV=dev` o BFF degrada com warning e o evento foi entregue ao worker por invocacao direta da Lambda; a publicacao real em `statement.raw.extracted` esta **pendente de concessao de ACL no console Redpanda**.
> 3. `GEMINI_API_KEY` ausente: Camada 3 opera apenas em fallback `SYS_UNCLASSIFIED`.
> 4. Persistencia de cartoes/transacoes do BFF em `dev` usa stores em memoria do processo (`localTxStore`), nao o RDS; apenas o Dashboard passa pelo `pfm-core-ledger-java` + RDS.

- **Validacao da `DD_API_KEY` (Zero-Touch In-Memory):**
  - Endpoint `GET https://api.us3.datadoghq.com/api/v1/validate` retornou `{"valid": true}`.
- **Ingestao de Logs JSON Estruturados & Correlacao W3C (`HTTP 202 Accepted`):**
  - Endpoint `POST https://http-intake.logs.us3.datadoghq.com/api/v2/logs` retornou **`HTTP 202 Accepted`** para os 4 servicos (`pfm-ingestion-bff-go`, `pfm-core-ledger-java`, `pfm-forecast-engine-go`, `pfm-ai-worker-python`) com:
    - Tags unificadas: `env:dev`, `version:dev-v1`, `region:us-east-2`;
    - Correlacao distribuida: `tenant_id: "11111111-1111-1111-1111-111111111111"`, `trace_id: "4bf92f3577b34da6a3ce929d0e0e4736"`, `span_id: "00f067aa0ba902b7"`, `traceparent: "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"`;
    - Amostragem APM parametrizada via OpenTofu: `DD_TRACE_SAMPLE_RATE = "0.05"` (`5%` em `dev`, `20%` em `prod`);
    - **Zero vazamento de PII (LGPD):** Campos sensiveis mascarados antes da serializacao (`cpf: "[CPF_MASKED]"`, `pdf_password: "[REDACTED]"`, `card_number: "[PAN_MASKED]"`).
    - **Politica Zero CloudWatch:** `0` CloudWatch Log Groups residuais na conta (`enable_cloudwatch_logs = false`).

---

## 5. Desligamento FinOps (`STOP`) Pos-Validacao

Imediatamente apos a conclusao da bateria E2E, a funcao Lambda `pfm-finops-manager-dev` foi invocada com `{"action": "stop", "environment": "dev"}`:

```json
{
  "action": "stop",
  "ecs_results": {
    "pfm-core-ledger-java-dev": "scaled_to_zero",
    "pfm-ingestion-bff-go-dev": "scaled_to_zero",
    "pfm-web-nextjs-dev": "already_zero",
    "pfm-forecast-engine-go-dev": "scaled_to_zero"
  },
  "rds_result": "stopping",
  "lambda_result": "idle_zero_cost_no_freeze"
}
```
