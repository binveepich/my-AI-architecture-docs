---
name: open-source-dev-clean-flow
description: Track 1 (OPEN-SOURCE) Zero-Secret DEV -> CLEAN -> GitHub Issue/PR -> Release -> Host Sync workflow skill.
---

# Skill: Track 1 — `OPEN-SOURCE` (`DEV → CLEAN`)

Use this track for projects that **publish clean, runnable source code** to GitHub (public or private) so users and contributors can run, fork, and submit Issues/PRs.

## Bootstrap Procedure (New Project Initialization)
1. Inspect `<DEV_DIR>` read-only (never read or print secret values from `.env` or non-example `config/*` files).
2. Populate `01-architecture-and-structure.md`, `02-workflow-and-security-runbook.md`, and `03-audit-log-and-roadmap.md` for the actual project.
3. Place `AGENTS.md` and `CLAUDE.md` at the workspace root and copy `.github/` into the root of `<CLEAN_DIR>`.
4. Verify `0` secret hits before pushing anything to `<CLEAN_DIR>`.

## Mandatory 7-Step Contract
1. **DEV + Test**: Implement changes and run tests inside `<DEV_DIR>`.
2. **Secret Scan (`0 hits`)**: Scan every modified/added file; block tokens, keys, real IDs, internal IPs, and real domains.
3. **GitHub Issue**: Create a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`).
4. **CLEAN Branch + Test + PR**: Branch off `main` (`fix/...`, `feat/...`), copy sanitized files from `DEV` (apply placeholder `TRANSFORMS`), re-run full tests, commit using Conventional Commits, push, and open a PR (`Closes #<issue>`). **Never push directly to `main`.**
5. **PR Diff Scan & Merge**: Verify `0` secret hits on the full PR diff before merging; sync `main` and delete the temporary branch afterward.
6. **Release `b<N>`**: Bump build number (`+1/+2/+3`) by complexity/scope, export a clean `.zip` from `CLEAN` `HEAD`, scan inside the `.zip` (`0 hits`), compute SHA-256, and publish a GitHub Release when requested.
7. **Host Sync (Optional)**: Execute only when explicitly requested; copy exact source files from `DEV` (never overwrite `config/` or `data/`) and restart gracefully.
