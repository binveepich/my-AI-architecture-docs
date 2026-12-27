---
name: open-source-dev-clean-flow
description: Track 1 (OPEN-SOURCE) Zero-Secret GitHub Issue -> DEV -> CLEAN -> independent review -> PR -> user-approved merge -> Release -> Host Sync workflow skill.
---

# Skill: Track 1 — `OPEN-SOURCE` (`DEV → CLEAN`)

Use this track for projects that **publish clean, runnable source code** to GitHub (public or private) so users and contributors can run, fork, and submit Issues/PRs.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<DEV_DIR>`, `<CLEAN_DIR>`, `releases/`, and everything else. Create all of them inside it, never beside it (Single Workspace Root rule in `AGENTS.md`).
2. Inspect `<DEV_DIR>` read-only (never read or print secret values from `.env` or non-example `config/*` files).
3. Keep this folder at the workspace root under its own name, and populate its `01-architecture-and-structure.md`, `02-workflow-and-security-runbook.md`, and `03-audit-log-and-roadmap.md` for the actual project. They are local working documents and are not published into `<CLEAN_DIR>`.
4. Place `AGENTS.md`, `CLAUDE.md`, and `WORK-CASES.md` at the workspace root. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track that was not copied, and keep every other rule. Then fill in the project settings in `WORK-CASES.md`, and copy `.github/` into the root of `<CLEAN_DIR>`. Also copy this blueprint's `.gitignore` there, or add its missing lines to an existing one. Adjust any line that hides a file the project needs, without removing the lines that protect secrets and real configs.
5. Ask the user before creating the repository or choosing its visibility. A new repository needs a `main` branch before its first PR: after a secret scan and with the user's approval, create it with one initial commit that holds only a placeholder `README.md`, `.github/`, `.gitignore`, and optionally a `LICENSE`.
6. Verify `0` secret hits before pushing anything from `<CLEAN_DIR>`.

## Mandatory 7-Step Contract
Roles, review rules, and the review result format are defined in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). The review is mandatory.

1. **GitHub Issue**: When the user asks to record an idea, bug, or request, write a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`), confirm `0` secret hits and no private details or exploitable vulnerability (see `AGENTS.md`), and post it right away. No review is needed at this step. Then settle the [agreed plan](./02-workflow-and-security-runbook.md#agreed-plan-and-two-views).
2. **DEV + Test**: Implement changes and run tests inside `<DEV_DIR>`.
3. **Secret Scan (`0 hits`)**: Scan every modified/added file; block tokens, keys, real IDs, internal IPs, and private domains. Report the result as [`AGENTS.md`](../AGENTS.md#secret-scan-all-tracks) requires.
4. **CLEAN Branch + Test + Review + PR**: First make sure `<DEV_DIR>` already contains everything merged into the updated `main`, including [pull requests from other people](../AGENTS.md#pull-requests-from-other-people), so the export does not undo it. Create the work branch off `main` (`fix/...`, `feat/...`), copy sanitized files from `DEV` (apply placeholder `TRANSFORMS`), run `git status --ignored` to make sure `.gitignore` hides no file the project needs, re-run full tests, and commit locally using Conventional Commits. Scan the full branch diff and every commit to be pushed, including its message (`0 hits`). Put that commit on a local [`review/<issue>-<slug>` branch](./02-workflow-and-security-runbook.md#review-branch), which stays still during the round, and submit it to the independent Reviewer (another AI or a person). Review the diff yourself as well, with your own judgment; that is not an approval. On the default local route, push the work branch and open a PR (`Closes #<issue>`) only after `APPROVED`; on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). **Never push directly to `main`.**
5. **User Approval & Merge**: Verify `0` secret hits on the full PR diff and that the PR head is the approved commit, then merge only when the user approves; sync `main` and delete the work branch and its review branch afterward.
6. **Release `b<N>`**: Bump build number (`+1/+2/+3`) by complexity/scope, export a clean `.zip` from `CLEAN` `HEAD`, scan inside the `.zip` (`0 hits`), compute SHA-256, and publish a GitHub Release when requested.
7. **Host Sync (Optional)**: Run only upon explicit request, and only from a release `b<N>` that the user picked, never from `<DEV_DIR>`. Confirm the exact host path and the backup location first if either is outside `<WORKSPACE_ROOT>`. Back up the current version with its `config/` and `data/`, and never put that backup in a repository. Copy the release files without overwriting `config/` or `data/`, restart gracefully, check that it runs, and if it does not, put the previous program files back. Ask the user before restoring `config/` or `data/`, because that can discard newer data. Real values that the release replaced with placeholders belong in the host's `config/`.
