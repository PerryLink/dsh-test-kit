# @perrylink/dsh-test-kit — repository instructions

Read first: this file is the contract for any agent or human editing this repository.
Stable rules only — do not add drifting counts or dated measurements here.

## Layout

Top-level directories: docs/, lib/, scripts/, src/, tests/
Key files: package.json, tsconfig.json, AGENTS.md, README.md

Source lives under src/ (or the entry declared in package.json exports); tests live under test/ or tests/.

## Commands

Run from the repository root; every command below is declared in package.json.

```
npm ci
npm run build
npm run typecheck
npm run test
npm run check
```

## Gate

`pnpm run check` is the single aggregate gate. CI runs the same command on push and pull requests. Do not merge or release on a red gate. If a check cannot run locally, say so explicitly and mark it not-run — a skip is never a pass.

## Invariants

- One source of truth: roster/catalog data is generated, never hand-edited.
- Counts in docs and installers derive from the generator; parity gates must stay green.
- Non-plugin repositories do not fake a plugin manifest.
- Shared tooling lives in one place; repositories consume it, never copy the logic.

## Family data

- This repository is infrastructure, not an end-user plugin.
- Roster/catalog data is generated; the generator and its check run in the same change.

## Language and comments

- Code, identifiers, comments, logs, commit messages and PR text: English.
- Domain rule content, Chinese-language docs and README.zh files may stay in Chinese.
- No repeating comments, no commented-out code; keep only non-obvious rationale.

## Temporary files

Write temporary files only under ./.tmp (gitignored) and delete them after use.

## Release

Update CHANGELOG.md, tag v0.1.0 matching package.json version, and publish from CI with provenance.

## Editing this file

Keep this file short and stable. Add rules only when they are verified against this checkout.
Update the Commands section when package.json scripts change.
