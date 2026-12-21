# Contributing to ARA 2824 — Heritage Guide · Archives

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. A corrected fact, a more inclusive tour example, an accessibility fix or a new guiding scenario are all welcome.

## Ground rules
- **Local-first, always.** `index.html` must work with no build step, account or network calls. User data stays in `localStorage`; never add analytics, trackers or remote assets.
- **i18n parity.** Every user-visible string exists in English, Português (pt-BR) and Español with the same meaning. Facts, quiz, checklist and glossary keep identical counts across languages — currently 6 facts, 3 quiz questions, 6 checklist items and 4 terms. Add new content in all three languages in the same change.
- **Interpretive accuracy and inclusion.** Ground stories in evidence, credit quoted creators, include voices older tours omitted, and treat difficult heritage with dignity. Cite a reputable source for factual changes.
- **Accessibility.** Semantic landmarks, labelled controls, visible focus and keyboard operation are requirements — in the agent and in the tours it teaches.

## Development
1. Open `index.html` in a browser — that is the whole dev environment.
2. Edit, reload, and switch through EN, PT and ES to check parity and narrow layouts.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

CI runs the same command on every push and pull request; GitHub Pages deploys `main` automatically.

## Pull requests
Keep each pull request focused, explain what changed and how you verified it (including test output), and update `CHANGELOG.md`, `docs/guide.md` and `examples/scenarios.md` when behaviour changes. Never commit personal tour notes, visitor details, credentials or generated files.

## Reporting issues
Include language, browser, steps to reproduce and expected behaviour. For factual disputes, link your source — a guide's authority rests on evidence visitors can check.
