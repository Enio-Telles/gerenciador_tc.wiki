# Instalação, comandos e execução observados / Installation, Commands and Execution (observed)

## Português (Brasil)

Pré‑requisitos (conforme documentação no snapshot)

- Node.js v18+ e npm (README.md lista "Node.js v18.0.0 ou superior" e "npm v9.0.0 ou superior").
- O snapshot contém dependência de Python (arquivos `app_gerenciador.py` e `app_montador_tc.py`) e bibliotecas Python importadas como `pystray`, `PIL`/Pillow e `tkinter` — presença destas bibliotecas sugere utilitários Python opcionais.

Passos de instalação observados (comandos encontrados no snapshot)

1. Instalar dependências Node (conforme README e `package.json`):

```bash
npm install
```

2. Comandos npm visíveis no `package.json` (copiados exatamente do snapshot):

```bash
npm run dev      # inicia Vite (frontend dev)
npm run server   # inicia o servidor Express (server/index.js)
npm start        # alias para iniciar o backend
npm run build    # build de produção do frontend (vite build)
npm run preview  # preview do build
npm run lint     # executa oxlint
```

3. Execução simultânea (descrita no README/ARCHITECTURE.md)

- Fluxo documentado: executar o backend com `npm run server` (API Express na porta `3001`) e o frontend com `npm run dev` (Vite na porta `5173`). Contudo, a execução real não foi verificada no snapshot: Não verificado no snapshot / Not verified in the snapshot.

Notas sobre utilitários Python

- `app_gerenciador.py` embutido no snapshot contém lógica para iniciar `npm run server` e aparentemente abrir o frontend, além de definir portas diferentes (`BACKEND_PORT = 5000`, `FRONTEND_PORT = 5174`) - esta relação com os scripts npm e os valores das portas nos documentos não foi verificada: Não verificado no snapshot / Not verified in the snapshot.
- `app_montador_tc.py` fornece uma UI Tkinter e um `DEFAULT_CONFIG` com campos usados para montar o Time Capsule; os efeitos de executar esse script não foram verificados: Não verificado no snapshot / Not verified in the snapshot.

Arquivos de configuração observados

- `package.json` (scripts e dependências).
- `.oxlintrc.json` (configuração de lint para Oxlint/React).
- `vite.config.js` (configuração mínima com `@vitejs/plugin-react`).
- `server/index.js` carrega `dotenv` (port/config via `process.env.PORT || 3001`) — variáveis de ambiente esperadas não listadas explicitamente no snapshot: Não verificado no snapshot / Not verified in the snapshot.

Limitações e avisos

- A execução real, compilação, lint e integração com provedores de nuvem não foram executadas pelo analisador do snapshot: Não verificado no snapshot / Not verified in the snapshot.
- Há discrepância de portas entre documentação e scripts/utilitários Python; confirme localmente qual porta cada componente usa ao iniciar a aplicação.
- O snapshot inclui exemplos de configurações (por exemplo `DEFAULT_CONFIG` em `app_montador_tc.py`) que contêm valores sensíveis no arquivo — trate esses dados como sensíveis e remova/roteirize em variáveis de ambiente antes do uso em ambientes reais.

## English

Prerequisites (as documented in the snapshot)

- Node.js v18+ and npm (README.md lists "Node.js v18.0.0 or higher" and "npm v9.0.0 or higher").
- The snapshot includes Python utilities (`app_gerenciador.py`, `app_montador_tc.py`) that import `pystray`, `PIL`/Pillow and `tkinter` — these suggest optional Python dependencies for desktop integration.

Installation steps observed (commands found in the snapshot)

1. Install Node dependencies (from README and `package.json`):

```bash
npm install
```

2. npm scripts visible in `package.json` (exact names from the snapshot):

```bash
npm run dev      # starts Vite frontend (dev)
npm run server   # starts Express server (server/index.js)
npm start        # alias to start backend
npm run build    # production build of frontend (vite build)
npm run preview  # preview the production build
npm run lint     # run oxlint
```

3. Concurrent run (documented flow)

- Documented flow: run backend with `npm run server` (Express API on port `3001`) and run frontend with `npm run dev` (Vite on port `5173`). Actual execution was not validated in the snapshot: Not verified in the snapshot / Não verificado no snapshot.

Notes about Python utilities

- `app_gerenciador.py` in the snapshot contains logic to start `npm run server` and to open the frontend; it sets different ports (`BACKEND_PORT = 5000`, `FRONTEND_PORT = 5174`) — the relation between those values and the npm scripts was not verified: Not verified in the snapshot / Não verificado no snapshot.
- `app_montador_tc.py` offers a Tkinter UI and `DEFAULT_CONFIG` for mounting the Time Capsule; running these scripts was not validated: Not verified in the snapshot / Não verificado no snapshot.

Configuration files observed

- `package.json` (scripts and deps).
- `.oxlintrc.json` (lint rules for Oxlint/React).
- `vite.config.js` (Vite configuration with `@vitejs/plugin-react`).
- `server/index.js` loads `dotenv` and uses `process.env.PORT || 3001` — exact environment variables required were not confirmed: Not verified in the snapshot / Não verificado no snapshot.

Limitations and warnings

- Build, lint, execution and cloud integrations were not run by the snapshot analyser: Not verified in the snapshot / Não verificado no snapshot.
- Documented ports differ between README/ARCHITECTURE.md and `app_gerenciador.py`; validate ports locally when launching the app.
- The snapshot contains configuration values in files (e.g. `DEFAULT_CONFIG` in `app_montador_tc.py`) that include credential‑like fields — treat such data as sensitive, and avoid committing credentials into source control.
