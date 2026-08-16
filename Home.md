# Página inicial / Home

## Português (Brasil)

Resumo

- Projeto: gerenciador_tc (Gerenciador Time Capsule)
- Objetivo observado: aplicação web full‑stack para monitoramento de armazenamento, gerenciamento de arquivos e automação de sincronização/descarregamento (offload) entre uma Apple Time Capsule e provedores de nuvem (OneDrive, Google Drive, Dropbox) — conforme descrito nos arquivos README.md e ARCHITECTURE.md presentes no snapshot.
- Estrutura observada: 32 arquivos, diretórios de topo: `public/`, `server/`, `src/`.

Estado e documentação relevante

- Há um README.md e um ARCHITECTURE.md com descrição do sistema, scripts e fluxos esperados.
- Frontend: código React em `src/`, empacotado com Vite (`vite.config.js`).
- Backend: Node.js / Express em `server/`, com serviços em `server/services/` (por exemplo `timeCapsuleService.js`, `cloudSyncService.js`).
- Utilitários Python: `app_gerenciador.py` (tray / orquestração local) e `app_montador_tc.py` (montador/mensageria para Time Capsule / Dual‑Boot). Esses arquivos existem no snapshot.

Mapa de navegação (esta Wiki)

- Architecture — Arquitetura frontend‑backend e componentes observados
- Installation-and-Usage — Instalação, comandos e execução observados
- Contributing-and-Troubleshooting — Lint, convenções, contribuições e troubleshooting documentado

Escopo e limitações (importante)

- Muitos detalhes operacionais não foram executados nem verificados: Não verificado no snapshot / Not verified in the snapshot.
- Não há comprovação de execução, integração com provedores reais, cobertura de testes, persistência ou comportamento em produção no snapshot.
- Observe discrepância de portas documentadas: README / ARCHITECTURE.md indicam cliente React na porta `5173` e API Express em `3001`, enquanto `app_gerenciador.py` define `FRONTEND_PORT = 5174` e `BACKEND_PORT = 5000`. A relação entre esses valores não foi verificada — Não verificado no snapshot / Not verified in the snapshot.

Onde encontrar os dados relevantes no repositório (amostras)

- Arquivos principais citados no snapshot: `README.md`, `ARCHITECTURE.md`, `package.json`, `package-lock.json`, `vite.config.js`, `server/index.js`, `server/services/timeCapsuleService.js`, `server/services/cloudSyncService.js`, `src/` (12 arquivos .jsx entre outros), `app_gerenciador.py`, `app_montador_tc.py`.


### Wiki navigation / Navegação da Wiki

- [Architecture](Architecture.md)
- [Installation and Usage](Installation-and-Usage.md)
- [Contributing and Troubleshooting](Contributing-and-Troubleshooting.md)

## English

Summary

- Project: gerenciador_tc (Time Capsule Manager)
- Observed purpose: full‑stack web app for storage monitoring, file management and automated synchronization/offload between an Apple Time Capsule and cloud providers (OneDrive, Google Drive, Dropbox) — as described in README.md and ARCHITECTURE.md included in the snapshot.
- Observed structure: 32 files, top-level directories: `public/`, `server/`, `src/`.

State and relevant documentation

- README.md and ARCHITECTURE.md describe the system, scripts and expected flows.
- Frontend: React source in `src/`, bundled with Vite (`vite.config.js`).
- Backend: Node.js / Express in `server/`, with services under `server/services/` (e.g. `timeCapsuleService.js`, `cloudSyncService.js`).
- Python utilities: `app_gerenciador.py` (tray / local orchestrator) and `app_montador_tc.py` (Time Capsule / Dual‑Boot mount manager) exist in the snapshot.

Navigation map (this Wiki)

- Architecture — Frontend/backend architecture and observed components
- Installation-and-Usage — Installation, commands and observed execution notes
- Contributing-and-Troubleshooting — Linting, conventions, contribution guidance and documented troubleshooting

Scope and limitations (important)

- Many operational details were not executed or validated: Not verified in the snapshot / Não verificado no snapshot.
- The snapshot does not prove runtime behavior, real provider integrations, test coverage, persistence or production readiness.
- Note a ports discrepancy: README/ARCHITECTURE.md report the React client on `5173` and Express API on `3001`, while `app_gerenciador.py` sets `FRONTEND_PORT = 5174` and `BACKEND_PORT = 5000`. The relationship between these values was not verified — Not verified in the snapshot / Não verificado no snapshot.

Where to find the relevant data (representative files)

- Key files present in the snapshot: `README.md`, `ARCHITECTURE.md`, `package.json`, `package-lock.json`, `vite.config.js`, `server/index.js`, `server/services/timeCapsuleService.js`, `server/services/cloudSyncService.js`, `src/` (multiple .jsx components), `app_gerenciador.py`, `app_montador_tc.py`.
