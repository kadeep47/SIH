# TODO

## Basic information

This file tracks what this project still needs: features to build and
implementation work to do. Every entry, in either section, must say:

- **Why** — why this is needed at all.
- **When** — when it is needed (the trigger, milestone or date that makes it due).
- **Timeline** — the expected timeline to do it once it is due.

Add new entries under the right section, keep the checkboxes honest, and move
finished entries to the bottom with the date they were done. Record the work in
the commits and in `CHANGELOG.md` where this repo has one.

## Features

Feature work: new capabilities this project should gain. One entry per feature.

<!--
### <Feature name>

- [ ] <What to build, in one or two lines.>
  - **Why:** <why this feature is needed>
  - **When:** <when it is needed — trigger, milestone or date>
  - **Timeline:** <expected timeline once due>
-->

_No feature entries yet._

## Implementation

Implementation work: building, fixing, cleaning up and improving what exists.
One entry per piece of work, each with why, when and timeline as above.

_No open implementation entries._

## Completed

- [x] **Codebase cleanup, tech-debt removal and optimisation** (done: 2026-12-29) — clean up this
  codebase end to end: remove dead code, duplication and accumulated technical
  debt from past iterations; check that everything still works and is aligned
  (build, tests, lint, docs vs behaviour); optimise for better and faster
  running where it is safe to do so. Record what was changed and verified in
  this file and `CHANGELOG.md`, tick this box, and only then merge the pull
  request that introduced this task. Do not merge it before the cleanup is done.
  - **Why:** every idea here has gone through multiple iterations and changes
    without a dedicated cleanup pass, so debt and misalignment accumulate.
  - **When:** before the next feature iteration on this repo, or whenever an
    agent next picks this repo up — whichever comes first.
  - **Timeline:** one focused pass; small repos in a single sitting, larger
    ones split into reviewed commits on the same branch.
  - **What was changed & verified (2026-12-29):**
    - Audited all tracked files (`AGENTS.md`, `CHANGELOG.md`, `README.md`, `TODO.md`) and git history. Verified the repo is documentation-only (no application code, dependencies, build, lint, or test suite); the 2023-10-17 `test connection remix` commits are empty and left untouched.
    - Added `.gitignore`, `CLAUDE.md`, `GEMINI.md`, `docs/decisions.md`, `docs/prompts/README.md`, and `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`. Omitted `.env.example` because no runtime code or env vars exist.
    - Tightened `README.md` (removed private source note `Gmail LinkedIn thread`, updated date to `2026-12-29`), updated `AGENTS.md` (noted docs-only status and tracking paths), and updated `CHANGELOG.md`.
    - Verified `check-branch-name.sh`, `check-large-files.sh`, and `check-tracking.sh origin/main` all pass.
