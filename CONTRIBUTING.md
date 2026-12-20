# Contributing to ARA 2664 — Landscape Guide · Glaciers

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Keep the landscape-guide/glaciers voice specific: moraines, trimlines, erratics, proglacial lakes, repeat photography, viewpoint safety and honest climate interpretation — never generic filler.

## Ground rules
- **Local-first:** works from `index.html`, no build, no account, no required network. No trackers.
- **i18n parity:** every string in English, Portuguese (pt-BR) and Spanish, same commit.
- **Interpretive honesty:** date every photograph and former-terminus claim, cite sources, state uncertainty, and never encourage approaching ice beyond safe, legal viewpoints.
- **Small, focused commits.**

## Run the tests
```bash
node tests/run.mjs
```
Must pass before and after; CI runs the same command on push and pull request.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` and affected docs.
3. Update the three READMEs together when user-facing text changes.
4. Run `node tests/run.mjs`; check EN, PT and ES locally.
5. Pull request with what/why/verification in three languages.

## Português (resumo)
Local-first, paridade EN/PT/ES e honestidade interpretativa (fotos datadas, fontes, segurança). Rode `node tests/run.mjs` antes e depois.

## Español (resumen)
Local-first, paridad EN/PT/ES y honestidad interpretativa (fotos fechadas, fuentes, seguridad). Ejecuta `node tests/run.mjs` antes y después.
