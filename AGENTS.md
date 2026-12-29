# AGENTS.md — SIH

Inherits global rules from `kadeep47/agents-workflow`.

- **Visibility:** Public repository. Never commit private phone numbers, personal emails, or private notes about teammates/mentors (keep those in private `kadeep47/family` or `kadeep47/circle-profiles`).
- **Status:** Currently documentation-only (no application source code, package manifest, build, lint, or test suite).
- **Workflow:** Cut branches from `dev` (`<type>/<YYYY-MM-DD>_dev/<short-description>`), write detailed conventional commit messages with thought process & approach, and open PRs into `dev` for review before pushing/merging public people updates.
- **Memory & tracking:** Log prompts in `docs/prompts/`, decisions in `docs/decisions.md`, and changes in `CHANGELOG.md`. Shared rules live only in `AGENTS.md`; `CLAUDE.md` and `GEMINI.md` import it.

## TODO

`TODO.md` tracks this repo's feature and implementation work. Check it before starting work, and keep it current: every entry says why it is needed, when it is needed, and its timeline.
