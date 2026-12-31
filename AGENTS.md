# Agent instructions: speed-read-fr

A structure-aware, offline speed reader for Chrome, Firefox and VS Code. The "-fr" in the name
is part of the product name. `README.md` describes what it does and its known limits.

- `packages/core`: the reader, shared by all three. `packages/browser-extension` and
  `packages/vscode-extension` put it into each host.
- The extensions make no network request while they run. Every library, font and style is bundled.
- Change behaviour together with its test, and keep the README's settings and limits correct:
  `tests/readme.test.ts` checks parts of it.
- Before a pull request, run `npm ci`, `npm run typecheck`, `npm test`, `npm run build` and
  `npm run test:e2e`. CI runs the same and builds the packages.

## History

This repo was built with super-fr (fr) until December 2026. It no longer uses it: do not run
fr commands or skills here, even where a global rule names them. The old specs, plans and
journals are on the `fr` branch, read-only, for context: `git show origin/fr:README.md`, then
`features/<year-month>/<feature>/`. They may be out of date. Open work is in GitHub issues.
