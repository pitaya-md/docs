# Pitaya documentation

Guidance for coding agents and people who work here. `CLAUDE.md` only imports this file. Mintlify
publishes these pages. English is at the root and Portuguese in `pt`, with the same file names:
change both together. `docs.json` has the look and the order of the pages.

```bash
npx mint dev
npx mint validate
npx mint broken-links --check-anchors
```

Check what you write against the code of the app. The names of buttons and menus stay in English in both
languages, as in the app.

## Branches, Commits, and Pull Requests

- Commit subjects and pull request titles follow
  [Conventional Commits](https://www.conventionalcommits.org/), in English: `feat(sync): ...`,
  `fix: ...`, `docs: ...`, `chore(deps): ...`.
- Branches use the same types: `<type>/<short-description>`, such as `fix/empty-search-results`. Never
  name one after a thread, a session, or an agent.
- Fill in every section of `.github/pull_request_template.md`.
