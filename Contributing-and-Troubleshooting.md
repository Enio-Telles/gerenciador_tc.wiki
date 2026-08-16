# Contribuição, lint e troubleshooting / Contributing, Lint and Troubleshooting

## Português (Brasil)

Informações sobre contribuição encontradas no snapshot

- Não existe um arquivo CONTRIBUTING.md explícito no snapshot fornecido. Portanto, não há um fluxo de contribuição formal documentado no material.
- Scripts e validação automática:
  - `npm run lint` está presente no `package.json` e usa `oxlint` (configuração observada em `.oxlintrc.json`).
  - `.oxlintrc.json` define regras React (por exemplo `react/rules-of-hooks` como `error`).

Testes e cobertura

- Não foram encontradas pastas ou arquivos de teste (por exemplo `test/`, `__tests__`, ou configuração jest/mocha) no resumo do snapshot. A existência de uma suíte de testes não está confirmada: Não verificado no snapshot / Not verified in the snapshot.

Fluxo recomendado (observação)

- Como não há CONTRIBUTING.md nem um fluxo de CI/CD presente no snapshot, sugerimos (como prática geral) usar branches, abrir Pull Requests, executar o linter localmente e incluir descrições/números de issue nas PRs. Nota: esse fluxo não está descrito no repositório fornecido — Não verificado no snapshot / Not verified in the snapshot.

Troubleshooting (problemas sustentados pelos dados)

- Portas conflitantes/discordância:
  - Documento/README/ARCHITECTURE.md: frontend em `5173` e backend em `3001`.
  - `app_gerenciador.py`: define `FRONTEND_PORT = 5174` e `BACKEND_PORT = 5000`.
  - Se iniciar via scripts npm, verifique qual porta o processo realmente abriu (mensagens do Vite e do Node). Essa discrepância está documentada no snapshot e deve ser verificada localmente: Não verificado no snapshot / Not verified in the snapshot.

- Variáveis de ambiente / .env:
  - `server/index.js` chama `dotenv.config()` e usa `process.env.PORT || 3001`. Se faltar um arquivo `.env` esperado, o servidor pode usar o fallback documentado, mas chaves sensíveis ou URLs de provedores podem ser necessárias e não estão listadas no snapshot: Não verificado no snapshot / Not verified in the snapshot.

- Lint e formatação:
  - Execute `npm run lint` conforme `package.json`. A configuração de regras está em `.oxlintrc.json`. Se o linter falhar, siga as mensagens do oxlint para corrigir regras de hooks/exports.

Segurança operacional (sem expor segredos)

- O snapshot contém arquivos que definem valores de configuração (por exemplo `DEFAULT_CONFIG` em `app_montador_tc.py`) com campos de credenciais. Esses itens devem ser tratados como sensíveis. Não inclua credenciais em commits públicos e prefira variáveis de ambiente ou mecanismos de segredo em produção.
- `dotenv` é usado no backend; não comitar arquivos `.env` com credenciais reais. Não verifique as variáveis reais no snapshot aqui: Não verificado no snapshot / Not verified in the snapshot.

Relatório de problemas e contribuição (o que fazer se encontrar bugs)

- Não há instruções formais de como reportar bugs no snapshot. Recomendações gerais (práticas, não documentadas no repositório): abrir uma issue no repositório, anexar logs relevantes (sem segredos), e descrever passos para reproduzir. Essas recomendações não estão explicitamente documentadas no snapshot: Não verificado no snapshot / Not verified in the snapshot.

## English

Contributing information found in the snapshot

- There is no explicit CONTRIBUTING.md present in the snapshot. Therefore no formal contribution workflow is documented in the provided material.
- Scripts and automated checks:
  - `npm run lint` is present in `package.json` and runs `oxlint` (configuration is present in `.oxlintrc.json`).
  - `.oxlintrc.json` contains React lint rules (e.g. `react/rules-of-hooks` set to `error`).

Tests and coverage

- No test folders or test files (e.g. `test/`, `__tests__`, or jest/mocha configs) were found in the snapshot summary. The existence of a test suite is not confirmed: Not verified in the snapshot / Não verificado no snapshot.

Recommended flow (observation)

- Because there is no CONTRIBUTING.md or CI documented in the snapshot, a general good practice is to use feature branches, open Pull Requests, run the linter locally and reference issue numbers in PR descriptions. Note: this workflow is not in the repository snapshot — Not verified in the snapshot / Não verificado no snapshot.

Troubleshooting (issues supported by the snapshot data)

- Port mismatch/conflict:
  - README/ARCHITECTURE.md indicate frontend at `5173` and backend at `3001`.
  - `app_gerenciador.py` sets `FRONTEND_PORT = 5174` and `BACKEND_PORT = 5000`.
  - When starting components, verify which port each process actually binds to by checking Vite/Node process output. This discrepancy appears in the snapshot and must be validated locally: Not verified in the snapshot / Não verificado no snapshot.

- Environment variables / .env:
  - `server/index.js` calls `dotenv.config()` and uses `process.env.PORT || 3001`. If a `.env` is expected but missing, the server falls back to defaults, but other env keys (API keys, provider tokens) are not listed in the snapshot: Not verified in the snapshot / Não verificado no snapshot.

- Lint and formatting:
  - Run `npm run lint` according to `package.json`. Lint rules live in `.oxlintrc.json`. If lint fails, address the oxlint messages (React hooks rules, export rules, etc.).

Operational security (without exposing secrets)

- The snapshot contains configuration values (for example `DEFAULT_CONFIG` in `app_montador_tc.py`) that include credential‑like fields. Treat these as sensitive. Do not commit real credentials to the repository; prefer environment variables or secret management for production.
- The backend loads `dotenv`; do not commit `.env` files containing secrets. The exact environment variable names and values required were not verifiable in the snapshot: Not verified in the snapshot / Não verificado no snapshot.

Reporting issues and contributing (what to do if you find bugs)

- The snapshot does not include explicit issue/bug reporting instructions. General recommendations: open an issue in the repository with logs (redacting secrets) and clear reproduction steps. These recommendations are general best practices and are not documented in the snapshot: Not verified in the snapshot / Não verificado no snapshot.
