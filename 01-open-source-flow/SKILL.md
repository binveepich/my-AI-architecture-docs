---
name: open-source-dev-clean-flow
description: Track 1 (OPEN-SOURCE) Zero-Secret DEV -> CLEAN -> independently reviewed GitHub Issue/PR -> Release -> Host Sync workflow skill.
---

# Skill: Track 1 — `OPEN-SOURCE` (`DEV → CLEAN`)

Use this track for projects that **publish clean, runnable source code** to GitHub (public or private) so users and contributors can run, fork, and submit Issues/PRs.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<DEV_DIR>`, `<CLEAN_DIR>`, `releases/`, and everything else. Create all of them inside it, never beside it (Single Workspace Root rule in `AGENTS.md`).
2. Inspect `<DEV_DIR>` read-only (never read or print secret values from `.env` or non-example `config/*` files).
3. Populate `01-architecture-and-structure.md`, `02-workflow-and-security-runbook.md`, and `03-audit-log-and-roadmap.md` for the actual project.
4. Place `AGENTS.md` and `CLAUDE.md` at the workspace root and copy `.github/` into the root of `<CLEAN_DIR>`.
5. Verify `0` secret hits before pushing anything to `<CLEAN_DIR>`.

## Mandatory 7-Step Contract
Roles, gate rules, and the review result format are defined in [`AGENTS.md`](../AGENTS.md#independent-review-both-tracks). Both gates are mandatory.

1. **DEV + Test**: Implement changes and run tests inside `<DEV_DIR>`.
2. **Secret Scan (`0 hits`)**: Scan every modified/added file; block tokens, keys, real IDs, internal IPs, and real domains.
3. **Review Gate 1 + GitHub Issue**: Draft a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`) and submit it for independent review. Create the Issue only after `PASS` and `APPROVED`.
4. **CLEAN Branch + Test + Review Gate 2 + PR**: Branch off `main` (`fix/...`, `feat/...`), copy sanitized files from `DEV` (apply placeholder `TRANSFORMS`), re-run full tests, and commit locally using Conventional Commits. Scan the full branch diff (`0 hits`) and submit it for independent review. Only after `PASS` and `APPROVED`, push and open a PR (`Closes #<issue>`). **Never push directly to `main`.**
5. **PR Diff Scan & Merge**: Verify `0` secret hits on the full PR diff and that the PR head is the commit approved at Gate 2 before merging; sync `main` and delete the temporary branch afterward.
6. **Release `b<N>`**: Bump build number (`+1/+2/+3`) by complexity/scope, export a clean `.zip` from `CLEAN` `HEAD`, scan inside the `.zip` (`0 hits`), compute SHA-256, and publish a GitHub Release when requested.
7. **Host Sync (Optional)**: Execute only when explicitly requested; if the host path is outside `<WORKSPACE_ROOT>`, confirm that exact path first; copy exact source files from `DEV` (never overwrite `config/` or `data/`) and restart gracefully.
