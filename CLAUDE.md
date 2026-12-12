# CLAUDE.md

This project is mostly written by humans.

- **Ask first** before editing application code, tests, or build config: `src/`, `public/`, `openapi/`, `package.json`, `vite.config.js`, `eslint.config.js`, CI workflows, and anything else not listed below.
- **Agents may manage** their own config without asking: `CLAUDE.md`, `docs/agents/`, `.claude/settings.json`.
- **`GLOSSARY.md` and `docs/adr/`** are project knowledge: propose changes, don't write them unprompted.

## Agent skills

### Issue tracker

GitHub Issues on aelfric/nycfl-certs-frontend, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`); categories `bug` / `enhancement`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context. See `docs/agents/domain.md`.
