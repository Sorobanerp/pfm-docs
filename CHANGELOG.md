# Changelog -- `pfm-docs`

Todas as alteracoes notaveis neste repositorio sao documentadas neste arquivo seguindo o padrao [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento semantico [SemVer 2.0.0](https://semver.org/lang/pt-BR/).

---

## [2.0.0] - 2026-12-06

### Changed (BREAKING)
- Formalizacao do modelo arquitetural **Multi-Tenant Single-Owner (PF / PJ)** em toda a documentacao de Negocio, Produto, UX/UI, Arquitetura e Operacoes (`docs/index.md`, `proposta-valor-e-mercado.md`, `backlog-e-bdd.md`, `casos-de-uso.md`, `ids-design-system.md`, `seguranca-e-lgpd.md`, `desenvolvimento-local-e-ides.md`).
- Substituicao do plano `FAMILY_PLUS` e papeis familiares (`FamilyRole`, `MEMBER`/`VIEWER`, convites e alca familiar) pelo modelo de titular unico `OWNER` (`PF` Pessoa Fisica com CPF / `PJ` Pessoa Juridica com CNPJ e Razao Social) e plano comercial `BUSINESS_PJ`.

---

## [3.2.0] - 2026-11-21

### Added
- Reestruturacao do catalogo e navegacao do portal Pulse Docs em **5 Visoes Executivas por Audiencia** (`01-visao-negocio`, `02-visao-produto`, `03-visao-usuario`, `04-visao-arquitetura`, `05-visao-operacoes`).
- Governanca estrita de segregacao monetaria na Skill Editorial (`.agent/skills/pulse-docs-editorial-standard/SKILL.md`): `BRL (R$)` exclusivo nas Visoes 1, 2 e 3; zero billing disperso na Visao 4; e Centro Unico de Custos Cloud (`USD` + `Estimativa BRL @ R$ 5,80`) em `05-visao-operacoes/finops-e-custos-cloud.md`.

---

## [3.1.0] - 2026-11-21

### Added
- Skill permanente de governanca editorial (`.agent/skills/pulse-docs-editorial-standard/SKILL.md`) e validador automatizado (`scripts/sanitize_and_lint_docs.py`) garantindo 100% de compatibilidade ASCII e integridade de tabelas Markdown.
- Documentacao oficial do Design System IDS "PFM Pulse" (`docs/design/ids-pfm-pulse.md`) e Guia Completo de Execucao e Debug Local (`docs/operations/local-development-guide.md`).

### Changed
- Reconstrucao completa da experiencia visual com Google Material Design 3 nativo (`mkdocs.yml`, `docs/stylesheets/pulse-material.css` e `docs/index.md` com `.grid.cards` e `gitGraph` Atlassian).
- Sanitizacao integral de `docs/**/*.md` para ASCII puro (0 acentos, 0 caracteres especiais quebrados e 0 `<br>` em tabelas).

---

## [0.2.0] - 2026-11-20

### Added
- Evolucao completa para Versao 3.0 com ADRs 008, 009 e 010, C4 V3, Fluxos OTel/Lambda, FinOps 3 estagios e BDD Feature 08.

### Changed
- Alinhamento com a arquitetura PFM Core Banking V3.0 (Production-Ready FinOps & Multi-Cloud).

---

## [0.1.0] - 2026-11-15

### Added
- Estrutura inicial do repositorio `pfm-docs`, pipelines GitHub Actions e integracao ao ecossistema Gitflow `Sorobanerp`.
