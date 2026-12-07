# Relatorio Tecnico Consolidado - SAST, SCA, IaC & SonarCloud (2026-12)

Coleta programatica zero-touch via **SonarCloud API** (`organization=sorobanerp`) e **Aikido Security Public REST API** (`/api/public/v1/open-issue-groups`).

## 1. Resumo Executivo (Baseline Pre-Remediacao)

- **Aikido Security Open Issue Groups:** `54` grupos abertos (`{'critical': 8, 'high': 10, 'medium': 27, 'low': 9}`)
- **Distribuicao por Categoria Aikido:** `{'sast': 6, 'open_source': 20, 'ai_pentest': 19, 'eol': 3, 'iac': 4, 'scm_security': 1, 'leaked_secret': 1}`
- **SonarCloud Open Issues (`BLOCKER`/`CRITICAL`/`MAJOR`):** `11` achados abertos

## 2. Achados Critical & High - Aikido Security

| Severidade | Tipo | Titulo | Repositorios (Aikido ID) | CVEs / Referencias |
| :--- | :--- | :--- | :--- | :--- |
| `CRITICAL` | `sast` | Template Injection in GitHub Workflows Action | pfm-shared-infra (4030793) | - |
| `CRITICAL` | `open_source` | Spring Framework | pfm-core-ledger-java (4030794) | CVE-2026-47884, AIKIDO-2026-111917, CVE-2026-59398 |
| `CRITICAL` | `open_source` | Apache Tomcat | pfm-core-ledger-java (4030794) | CVE-2026-41293, CVE-2026-43512, CVE-2026-43515, CVE-2026-24880, AIKIDO-2026-143672, CVE-2026-25854, CVE-2026-55956, CVE-2026-76183 |
| `CRITICAL` | `ai_pentest` | Improper Verification of Cryptographic Signature (e.g., JWT) | pfm-ingestion-bff-go (4030796) | - |
| `CRITICAL` | `eol` | Spring Framework version no longer receiving security updates | pfm-core-ledger-java (4030794) | - |
| `CRITICAL` | `eol` | Spring boot version no longer receiving security updates | pfm-core-ledger-java (4030794) | - |
| `CRITICAL` | `eol` | hibernate-core version no longer receiving security updates | pfm-core-ledger-java (4030794) | - |
| `CRITICAL` | `ai_pentest` | Cross-Tenant Isolation Bypass | pfm-ingestion-bff-go (4030796), pfm-core-ledger-java (4030794), pfm-ai-worker-python (4030800) | - |
| `HIGH` | `ai_pentest` | Improper Access Control | pfm-core-ledger-java (4030794), pfm-shared-infra (4030793), pfm-ingestion-bff-go (4030796) | - |
| `HIGH` | `open_source` | org.xerial.snappy:snappy-java | pfm-core-ledger-java (4030794) | GHSA-c73m-r934-8qvg, GHSA-6gp7-6wmv-gxqw |
| `HIGH` | `ai_pentest` | Missing Authentication for Critical Function | pfm-core-ledger-java (4030794), pfm-shared-infra (4030793) | - |
| `HIGH` | `iac` | Azure Storage blobs do not restrict public access for nested items | pfm-ingestion-bff-infra (4030797) | - |
| `HIGH` | `ai_pentest` | Insecure CI/CD Pipeline | pfm-ingestion-bff-go (4030796), pfm-core-ledger-java (4030794), pfm-forecast-engine-go (4030798), pfm-ai-worker-python (4030800), pfm-shared-infra (4030793) | - |
| `HIGH` | `open_source` | FasterXML jackson-databind | pfm-core-ledger-java (4030794) | CVE-2026-54512, CVE-2026-54513, CVE-2026-54515 |
| `HIGH` | `open_source` | go | pfm-forecast-engine-go (4030798), pfm-ingestion-bff-go (4030796) | AIKIDO-2026-934590, CVE-2026-111943 |
| `HIGH` | `open_source` | com.github.luben:zstd-jni | pfm-core-ledger-java (4030794) | GHSA-h5m7-4hv9-cvp3, GHSA-cxw8-j6xv-42hc, GHSA-5p5w-hg9r-gx2p, GHSA-8w96-r9r5-4j3r, GHSA-825q-6m8w-vrfg, GHSA-8hfr-vm4w-9gfg, GHSA-vmf7-8r55-92mq |
| `HIGH` | `ai_pentest` | Multi-Factor Authentication Bypass | pfm-core-ledger-java (4030794) | - |
| `HIGH` | `sast` | 3rd party Github Actions should be pinned | pfm-shared-infra (4030793), pfm-ai-worker-infra (4030801), pfm-core-ledger-infra (4030795), pfm-forecast-engine-infra (4030799), pfm-ingestion-bff-infra (4030797), pfm-web-infra (4030803) | - |

## 3. Achados Abertos - SonarCloud (`BLOCKER`, `CRITICAL`, `MAJOR`)

| Severidade | Tipo | Projeto | Arquivo:Linha | Regra | Descricao |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-core-ledger-java` | `src/main/java/br/com/pfm/ledger/infrastructure/ObservabilityLgpdSanitizer.java:43` | `java:S8786` | Simplify this regular expression to reduce its runtime, as it has super-linear performance due to backtracking. |
| `MAJOR` | `VULNERABILITY` | `Sorobanerp_pfm-web-nextjs` | `Dockerfile:5` | `docker:S8543` | Using dependencies without locking resolved versions is security-sensitive. |
| `MAJOR` | `VULNERABILITY` | `Sorobanerp_pfm-web-nextjs` | `Dockerfile:5` | `docker:S6505` | Omitting "--ignore-scripts" allows lifecycle scripts to run during package installation. |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-web-nextjs` | `src/app/cards/page.tsx:158` | `typescript:S6853` | A form label must be associated with a control. |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-web-nextjs` | `src/app/cards/page.tsx:176` | `typescript:S6853` | A form label must be associated with a control. |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-web-nextjs` | `src/app/contracts/page.tsx:47` | `typescript:S6853` | A form label must be associated with a control. |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-web-nextjs` | `src/app/contracts/page.tsx:75` | `typescript:S6853` | A form label must be associated with a control. |
| `MAJOR` | `BUG` | `Sorobanerp_pfm-web-nextjs` | `src/app/page.tsx:23` | `typescript:S9383` | Promises must be awaited, end with a call to .catch, end with a call to .then with a rejection handler or be explicitly marked as ignored with the `void` operator. |
| `MAJOR` | `VULNERABILITY` | `Sorobanerp_pfm-ai-worker-python` | `pyproject.toml:None` | `text:S8565` | Dependency versions are not predictable if the lock file (uv.lock, poetry.lock, pdm.lock, pylock.toml or a fully pinned requirements.txt) is missing. |
| `MAJOR` | `CODE_SMELL` | `Sorobanerp_pfm-ai-worker-python` | `src/domain/normalizer.py:29` | `python:S8786` | Simplify this regular expression to reduce its runtime, as it has super-linear performance due to backtracking. |
| `MAJOR` | `VULNERABILITY` | `Sorobanerp_pfm-core-ledger-java` | `src/main/java/br/com/pfm/ledger/infrastructure/RlsTenantJdbcInterceptor.java:30` | `java:S2077` | Make sure using a dynamically formatted SQL query is safe here. |

## 4. Plano de Remediacao Executado (Gitflow `fix/security-critical-high-remediation -> develop`)

1. **`pfm-shared-infra` (ID `4030793`):** Eliminacao de Template Injection em workflows, pinning de todas as GitHub Actions de terceiros por commit SHA completo, verificacao `sha256sum` no download do `gitleaks` e remocao do legado `gitflow-auto-release.yml`.
2. **`pfm-ingestion-bff-go` (ID `4030796`):** Validacao criptografica obrigatoria de assinatura JWT (`RS256`/`ES256`/`HS256`, `exp`, `iss`), isolamento estrito de `tenant_id` exclusivo das claims verificadas (bloqueando spoofing de `X-Tenant-ID`) e `TLS 1.2+` estrito.
3. **`pfm-core-ledger-java` (ID `4030794`):** Upgrade de dependencias Spring Boot/Tomcat/Jackson/Hibernate/snappy/zstd, hardening de `TenantContextHolder`, `UserProfileApplicationService`, `TenantAdminGrpcServerAdapter`, `RlsTenantJdbcInterceptor` (PreparedStatement `set_config`), `ObservabilityLgpdSanitizer` e `Dockerfile` non-root.
4. **`*-infra`, `pfm-forecast-engine-go`, `pfm-ai-worker-python`:** Pinning de commit SHA de actions de terceiros, remocao de workflows legados e correcao de achados IaC/SonarCloud.
---

## 5. Fechamento da Remediacao Integral `pfm-core-ledger-java` (`v1.0.2` na `main`)

Apos a promocao controlada `fix/ledger-security-and-boot4-hardening -> develop (#44)` e `release/v1.0.2 -> main (#45, tag v1.0.2)`:

| Indicador (`main`) | Baseline (`v1.0.0`) | Pos-`v1.0.2` (`main`) | Status |
| :--- | :--- | :--- | :---: |
| **SonarCloud (`pfm-core-ledger-java`)** | `OK` (`1` vuln, `1` smell, `91.1%` cov) | **`OK` (`0` bugs, `0` vulns, `0` smells, `0` hotspots, `90.5%` cov)** | **0 ISSUES** |
| **Aikido Workspace (Total / Crit / High)** | `54` (`8` Crit / `10` High) | **`46` (`6` Crit / `6` High — queda imediata em curso)** | **-8 GRUPOS** |
| **Stack Java (`pom.xml`)** | Spring Boot `3.5.7` / Tomcat `10.1.48` / Hibernate `6.x` | **Spring Boot `4.1.3` / Spring `7` / Hibernate `7` / Tomcat `11.0.29` / Jackson `3` / PG `42.7.15` / gRPC `1.86.0` / Guava `33.8.0-jre` / `zstd-jni 1.6.0-1`** | **EOL/CVEs ZERADOS** |
| **Controle de Acesso, MFA & DEK Real** | Derivacao deterministica + sem Policy Pattern | **`AuthenticatedActorContext` (`ScopedValue`), `AuthenticatedActorGrpcInterceptor`, `TenantSecurityPolicy` (RBAC/MFA), DEK aleatoria 256-bit (`tenant_encryption_keys` + destruicao irreversivel), Flyway `V4` `SET search_path = pg_catalog, public`** | **HARDENED** |
| **Testes (`./mvnw clean verify` + `-Pnative-aot`)** | Baseline | **63/63 testes (Unit + Testcontainers PostgreSQL 16) + Spring AOT PASS** | **100% GREEN** |
| **FinOps AWS (`us-east-2`)** | Custo zero | **`0` recursos `prod`, `0` NAT Gateways, `0` CloudWatch Log Groups, `dev` em `STOP`** | **CUSTO ZERO** |
