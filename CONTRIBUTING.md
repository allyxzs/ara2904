# Contributing to ARA 2904 — Home Guardian · Kitchen

Thanks for helping keep kitchens safe. This project is **local-first**: no accounts, no tracking, no network calls. Every contribution must preserve that — data lives in the user's browser/device, with export/import under their control.

## Before you start
- Read `docs/guide.md` (EN/PT/ES) and `examples/scenarios.md` to match tone and safety guidance.
- Safety numbers (temperatures, storage times) must cite a public food-safety authority in the PR description; never invent thresholds.

## Run the tests
```bash
node tests/run.mjs
```
The suite checks the agent page, the three READMEs, the banner and both workflows. It must pass before and after your change; CI runs the same command on Node 20.

## i18n parity (EN / PT-BR / ES)
- Any user-facing string added in one language must land in all three in the same commit: `README.md`, `README.pt-BR.md`, `README.es.md`, and the trilingual sections of `docs/guide.md`.
- Keep numbers, temperatures and dates identical across languages; translate units only where the locale truly differs, and note it.
- Scenario summaries in PT/ES must mirror the English scenario's facts.

## Local-first rules
- No analytics, no remote fonts/CDNs, no fetch to third parties. The page must work offline from a plain file open.
- Store state locally (localStorage/IndexedDB) with a visible export (JSON) and a delete-all control.
- Never add ordering, booking or messaging features — the guardian suggests, the human decides.

## Style
- Small, focused commits with imperative messages ("Add fridge gasket check").
- Plain HTML/CSS/JS, no build step. Keep `index.html` self-contained.
- Accessibility: labels on every control, visible focus, contrast ≥ 4.5:1, works with keyboard only.

## Pull requests
Describe the kitchen risk your change reduces, list the languages touched, and paste the `node tests/run.mjs` output. Guardian checklists should say who they protect (children, elders, guests, pets) and when they run (daily, weekly, seasonal).
