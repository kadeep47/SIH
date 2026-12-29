# Decisions

Append-only, newest first. Features added, changed, rejected or removed, pivots and design choices. Read this before proposing a feature. To reverse a decision, add a new entry; don't edit the old one.

## 2026-12-29: Keep SIH documentation-only; omit `.env.example` and synthetic tooling
- **Status:** changed
- **Context:** Cleanup and tech-debt pass for PR #2 (`docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`).
- **Options considered:**
  1. Copy full app template including `.env.example` (with unused Trigger.dev/PostHog/Upstash/Sentry/Resend vars) and stub scripts.
  2. Add only the minimal tracking, agent-pointer, and safety files required by `kadeep47/agents-workflow` (`CLAUDE.md`, `GEMINI.md`, `.gitignore`, `docs/decisions.md`, `docs/prompts/`).
- **Decision:** Option 2.
- **Why:** This repository currently holds only markdown documentation (no source code, package manifest, env vars, build, lint, or test suite). Adding unused `.env.example` keys or synthetic build/test tooling would create misleading tech debt rather than remove it.
- **Revisit when:** Actual SIH 2023 source code, contracts, or scripts are added to the repository.

## 2026-12-29: Leave empty 2023 Remix test commits untouched in history
- **Status:** rejected (history rewrite)
- **Context:** Initial commits `65f5d87` and `13cb243` (2023-10-17, `test connection remix`) are empty commits in git history.
- **Options considered:**
  1. Rewrite git history to drop them.
  2. Keep them intact and documented in `README.md` and `CHANGELOG.md`.
- **Decision:** Option 2.
- **Why:** They carry zero file bloat, are already on `main`, and rewriting shared history is unnecessary risk.
- **Revisit when:** Never, unless a secret is ever discovered in history.

## 2026-12-16: Document SIH 2023 teams and mentor with public links only
- **Status:** added
- **Context:** Backfilled from PR #1 (`4fea9fe`, merged via `6a3d144`).
- **Decision:** Split participants into Group 1 and Group 2, include Dr. Venkanna Udutalapally's verified public academic links, and exclude all private contact details on this public repo.
- **Why:** Public repository safety rule in `AGENTS.md`.
- **Revisit when:** Problem statements, final codebase links, or missing public LinkedIn URLs are confirmed.
