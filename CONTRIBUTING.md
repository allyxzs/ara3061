# Contributing to ARA 3061 — Storyteller · Treasures

Thank you for helping the Storyteller tell better treasure tales. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first:** no accounts, no servers, no analytics, no network calls for user text. Stories belong to the teller.
- **i18n parity:** every user-facing string must exist in English, Português and Español with the same meaning and warmth. EN-only additions are incomplete.
- **Single file:** the agent page stays in `index.html`; docs in `docs/`, examples in `examples/`, tests in `tests/`.
- **Story craft:** new prompts should plant a rule or a price early and pay it off; avoid treasure-as-mere-gold clichés unless the tale subverts them.

## Before you open a pull request
1. Run the tests:
   ```bash
   node tests/run.mjs
   ```
   All checks must pass (CI runs the same command on push and pull requests).
2. Open `index.html` locally and try all three languages; confirm switching language keeps your place and no string is untranslated.
3. If you changed prompts or scenarios, update `docs/guide.md` and `examples/scenarios.md` (EN full text, PT/ES summaries).
4. Keep commits small and descriptive (for example: "Add ES strings for campfire prompt").

## What makes a good contribution
- New treasure-story recipes with a teller, a rule and a payoff.
- Accessibility fixes: focus order, contrast, labels in all three languages.
- Tests in `tests/run.mjs` locking in i18n parity or file structure.
- Documentation fixes in any language, mirrored in the other two or flagged for translation help.

## Reporting issues
Give the language, the exact prompt or steps, expected vs actual behavior. Paraphrase private story material instead of pasting it.
