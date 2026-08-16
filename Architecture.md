# Arquitetura observada / Observed Architecture

## Português (Brasil)

Componentes altos níveis observados

- Frontend React SPA
  - Localização: `src/` (vários componentes: `App.jsx`, `main.jsx`, componentes em `src/components/`).
  - Empacotamento: Vite (`vite.config.js`).
  - Dependências reportadas: `react` (versão declarada ^19.2.7), `react-dom`, `lucide-react` (ícones).

- Backend Node.js / Express
  - Localização: `server/index.js` e serviços em `server/services/`.
  - Principais módulos: `express`, `cors`, `dotenv` (chamado em `server/index.js`).
  - Endpoints REST observados (implementação parcial mostrada em `server/index.js`): `/api/status`, `/api/timecapsule/*`, `/api/cloud/files`, `/api/jobs`, `/api/rules` — ver detalhes no ARCHITECTURE.md e em `server/index.js`.

- Serviços identificados
  - `server/services/timeCapsuleService.js` — gerência do sistema de arquivos do Time Capsule (presença indicada; conteúdo completo não listado no resumo).
  - `server/services/cloudSyncService.js` — mecanismo de sincronização / offload para provedores de nuvem; contém dados de provedores simulados/estáticos no snapshot (por exemplo `providers.gdrive`, `providers.onedrive` e `mockCloudFiles`).

- Utilitários Python
  - `app_gerenciador.py`: utilitário de System Tray / orquestração local (cria ícone com pystray, define `BACKEND_PORT` e `FRONTEND_PORT` dentro do arquivo).
  - `app_montador_tc.py`: utilitário para montar a Time Capsule e gerenciar Dual‑Boot / NTFS no Linux; define `DEFAULT_CONFIG` (contém campos como `ip`, `shareName`, `username`, `password`, `winMountPath`).

- Assets estáticos
  - `public/` (favicon.svg, icons.svg) e `src/assets/` (imagens usadas pelo frontend).

Fluxo de dados e execução (observado nos documentos)

- Modelo aqui descrito no ARCHITECTURE.md e parcialmente implementado em `server/index.js`:
  - Cliente (browser / React SPA) comunica com API Express via HTTP/JSON.
  - API Express delega operações para `timeCapsuleService` (opera no compartilhamento/SMB/local FS) e `cloudSyncService` (inicia jobs, lista arquivos em provedores).
  - `cloudSyncService` aponta para provedores (no snapshot: Google Drive, OneDrive) — no arquivo há estruturas com informações de conta e arquivos simulados.

Pontos de integração observados

- Dependências Node declaradas (em `package.json` / `package-lock.json`): `express`, `cors`, `dotenv`, `ws` (WebSocket cliente/servidor bibliotecado), `lucide-react`, React e Vite. A presença dessas dependências indica pontos de integração possíveis:
  - HTTP REST entre frontend e backend (`server/index.js` endpoints).
  - Potencial WebSocket (biblioteca `ws` está presente) — porém o uso ativo de WebSocket no código listado não foi verificado no snapshot: Não verificado no snapshot / Not verified in the snapshot.
  - `dotenv` é carregado em `server/index.js`, portanto o servidor pode depender de variáveis de ambiente (chaves, portas) — valores e chave‑nome não confirmados: Não verificado no snapshot / Not verified in the snapshot.

Observações técnicas e limitações do que foi visto

- `cloudSyncService.js` contém dados de provedores e listas de arquivos que parecem mockadas/estáticas no snapshot — não é possível confirmar se as integrações com APIs de provedores são implementadas como chamadas reais em runtime ou são simulações: Não verificado no snapshot / Not verified in the snapshot.
- O snapshot inclui `package.json` com scripts padrão (`dev`, `server`, `start`, `build`, `preview`, `lint`) e `package-lock.json` com versões de dependências. A compatibilidade de runtime (por exemplo Node.js v18+) é mencionada no README, mas não verificada em execução: Não verificado no snapshot / Not verified in the snapshot.
- Arquitetura indicada no ARCHITECTURE.md menciona portas: cliente React em `5173` e API em `3001`. `server/index.js` usa `process.env.PORT || 3001`. Entretanto `app_gerenciador.py` define `FRONTEND_PORT = 5174` e `BACKEND_PORT = 5000`. A correspondência entre esses valores e o modo de execução real não foi verificada: Não verificado no snapshot / Not verified in the snapshot.

## English

High-level components observed

- Frontend React SPA
  - Location: `src/` (multiple components: `App.jsx`, `main.jsx`, UI components under `src/components/`).
  - Bundler: Vite (`vite.config.js`).
  - Declared dependencies: `react` (^19.2.7), `react-dom`, `lucide-react` (icons).

- Backend Node.js / Express
  - Location: `server/index.js` and services in `server/services/`.
  - Major modules: `express`, `cors`, `dotenv` (dotenv.config() is called in `server/index.js`).
  - REST endpoints visible (partial implementation in `server/index.js`): `/api/status`, `/api/timecapsule/*`, `/api/cloud/files`, `/api/jobs`, `/api/rules` — see ARCHITECTURE.md and `server/index.js` for details.

- Identified services
  - `server/services/timeCapsuleService.js` — manages Time Capsule filesystem/status (presence indicated; full implementation not included in the snapshot excerpts).
  - `server/services/cloudSyncService.js` — sync/offload engine for cloud providers; contains provider data and mock file listings in the snapshot (e.g. `providers.gdrive`, `providers.onedrive`, `mockCloudFiles`).

- Python utilities
  - `app_gerenciador.py`: system tray / local orchestrator (creates an icon using pystray, and sets `BACKEND_PORT` and `FRONTEND_PORT` inside the file).
  - `app_montador_tc.py`: utility to mount a Time Capsule and manage Dual‑Boot/NTFS on Linux; contains `DEFAULT_CONFIG` with fields like `ip`, `shareName`, `username`, `password`, `winMountPath`.

- Static assets
  - `public/` (favicon.svg, icons.svg) and `src/assets/` (images used by the frontend).

Data and execution flow (as observed)

- The ARCHITECTURE.md and `server/index.js` show the intended flow:
  - Browser React client calls Express API via HTTP/JSON.
  - Express API delegates file and status operations to `timeCapsuleService` and job/rule operations to `cloudSyncService`.
  - `cloudSyncService` maps to cloud providers (in the snapshot: Google Drive, OneDrive) — provider structures and file lists in the snapshot appear to be mocked/static.

Integration points observed

- Declared Node dependencies (`package.json` / `package-lock.json`) include `express`, `cors`, `dotenv`, `ws` (WebSocket library), `lucide-react`, React and Vite. These imply possible integrations:
  - HTTP REST between frontend and backend (`server/index.js` endpoints).
  - Potential WebSocket usage (library `ws` present) — actual runtime use of WebSockets was not verified in the snapshot: Not verified in the snapshot / Não verificado no snapshot.
  - `dotenv` is loaded in `server/index.js`, so environment variables may be required — exact variables/names and values were not confirmed: Not verified in the snapshot / Não verificado no snapshot.

Technical notes and observed limitations

- `cloudSyncService.js` includes provider entries and mock file lists; it is not possible from the snapshot alone to confirm if cloud providers are integrated with real APIs at runtime or if the behavior is simulated: Not verified in the snapshot / Não verificado no snapshot.
- `package.json` provides scripts (`dev`, `server`, `start`, `build`, `preview`, `lint`) and the README suggests Node.js v18+. Runtime compatibility and behavior were not executed or validated: Not verified in the snapshot / Não verificado no snapshot.
- Port mismatch: ARCHITECTURE.md / README refer to ports `5173` (frontend) and `3001` (backend). `app_gerenciador.py` contains `FRONTEND_PORT = 5174` and `BACKEND_PORT = 5000`. The actual mapping in a real run was not verified: Not verified in the snapshot / Não verificado no snapshot.
