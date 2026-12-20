# Contributing to ARA 2749 — Habitat Guardian · Bees

Thank you for improving this local-first, trilingual (EN/PT/ES) bee Habitat Guardian agent. Contributions should help guardians protect flower continuity, nesting substrates, water and chemical-free refuges.

## Before you change anything
- Open `index.html` and try English, Portuguese and Spanish.
- Read `docs/guide.md` and `examples/scenarios.md`: site audits, hungry gaps, nesting protection, spray-incident logging and one-change negotiation are the core workflow.
- Keep it local-first: no accounts, trackers, analytics, external fonts or network calls for core features. Site records stay on the guardian's device unless deliberately shared.

## Making a change
1. One focused change per commit/pull request.
2. **i18n parity is mandatory.** Any user-visible string changed in one language must change in all three (EN, PT-BR, ES) in the same change, including the three READMEs and shared plans.
3. Prefer plain HTML/CSS/JavaScript already used; no new dependencies or build steps.
4. Guardian honesty: label illustrative audits as examples, separate observation from suspicion in incident guidance, and never present invented counts as monitoring results.
5. Safety and ecology first: no insecticide advice for open blooms, coarse locations for vulnerable nests, native single flowers, sting-allergy caution where relevant.

## Tests
Run before submitting:

```bash
node tests/run.mjs
```

All checks must pass; they verify required files (including `docs/banner.svg`, `tests/run.mjs`), trilingual content and page structure. Extend `tests/run.mjs` in the same change if you add required files or language strings.

## Commit messages and issues
Short imperative summaries, e.g. `Add hungry-gap planting template`. For content corrections, cite the habitat evidence or plant trait involved. For bugs, give browser, language, steps, expected and actual behaviour.
