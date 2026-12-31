---
name: pure-architecture-zero-code-flow
description: Track 2 (PURE-ARCHITECTURE) DEV -> CLEAN -> stable release -> ARCH workflow skill. Runnable code stays in a private CLEAN repository; a separate ARCH repository, private by default, mirrors a user-picked CLEAN release as readable specifications with zero executable code. Both use immediate Issues, independent review before the PR, and user-approved merges.
---

# Skill: Track 2 — `PURE-ARCHITECTURE` (`DEV → CLEAN → ARCH`)

Use this track for projects whose **source code is not open**, but whose design the author wants to share with chosen people.

- **`CLEAN`** is a private repository with the real, runnable code and `0` secrets. Only people the user trusts with the code can open it.
- **`ARCH`** is a separate repository that mirrors a stable `CLEAN` release as specifications. It suits independent developers who want to understand the system or build their own version, by hand or with AI. It is private unless the user decides otherwise.
- Someone who wants the tested implementation obtains access or a license directly from the author, within the terms of the project's license.

## Bootstrap Procedure (New Project Initialization)
If the project shape in `WORK-CASES.md` has no `ARCH`, skip every `ARCH` item below and stop after Stage 1.

1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<DEV_DIR>`, `<CLEAN_DIR>`, `<ARCH_DIR>`, `releases/`, and everything else. Create all of them inside it, never beside it (Single Workspace Root rule in `AGENTS.md`).
2. Inspect `<DEV_DIR>` read-only (never read or print secret values from `.env` or non-example `config/*` files).
3. Keep this folder at the workspace root under its own name, and fill in its `00-` to `03-` documents. They guide the author and are not published into `<ARCH_DIR>`.
4. Place `AGENTS.md`, `CLAUDE.md`, and `WORK-CASES.md` at the workspace root. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track that was not copied, and keep every other rule. Then fill in the project settings in `WORK-CASES.md`, and copy `.github/` into the root of `<CLEAN_DIR>` and `<ARCH_DIR>`. For `CLEAN`, copy this blueprint's `.gitignore` there too, or add its missing lines to an existing one. Adjust any line that hides a file the project needs, without removing the lines that protect secrets and real configs. For `ARCH`, write a separate `.gitignore` with only the lines for secrets, `_tmp/`, and OS or editor files. Leave out `config/`, `data/`, `logs/`, and `releases/`, because they would hide specifications of folders with those names.
5. Ask the user before creating a repository or changing its visibility or access. Follow the Visibility and Access rules in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md#visibility-and-access), and make sure Issues are enabled in both. If the user makes `ARCH` public, pass the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) before every post from then on. A new repository needs a `main` branch before its first PR: after a secret scan and with the user's approval, create it with one initial commit that holds only a placeholder `README.md`, `.github/`, `.gitignore`, and optionally a `LICENSE`. Then bring existing code into `CLEAN` [layer by layer](../AGENTS.md#stacked-changes), never all at once.
6. Start with Stage 1. Write no specifications in `<ARCH_DIR>` until the user picks a stable `CLEAN` release.

## Mandatory Operating Contract
The full steps and review criteria are in [`02-workflow-and-security-runbook.md`](./02-workflow-and-security-runbook.md).

1. **Order**: `DEV → CLEAN → stable release → ARCH`. Never write `ARCH` from `<DEV_DIR>` or from unreleased commits.
2. **The user picks the release** that `ARCH` describes. Do not start an `ARCH` update without that decision.
3. **Same discipline in both repositories**: Issue, local commit, independent review, PR with its GitHub review, user-approved merge, one [layer](../AGENTS.md#stacked-changes) at a time (the default local review route), as defined in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).
4. **Keep the two audiences apart**: an `ARCH` reader may have no access to `CLEAN`. Never paste `CLEAN` code, private links, or confidential module names into the `ARCH` repository, its Issues, or its PRs.
5. **Mirror, then explain**: `ARCH` keeps the tree of the `CLEAN` release. Each meaningful source file has a `<unit>.spec.md`, and each folder has a `README.md` explaining how it works inside and what it connects to. Read the matching code before writing about it, and follow "Write Like the Person Who Built It" in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md#write-like-the-person-who-built-it).
6. **Project-specific `ARCH` rules** are agreed with the user and recorded in `01-architecture-and-structure.md`. They cannot relax the safety, review, or access rules.
7. Before requesting a `CLEAN` review, and again before merging, verify `SECRET_SCAN_HITS: 0` in the diff and in every commit to be pushed, and that the full test suite passes.
8. Before requesting an `ARCH` review, and again before merging, verify in the diff and in every commit to be pushed:
   - `SECRET_SCAN_HITS: 0`
   - `CODE_FILE_HITS: 0` (no code, script, or binary files)
   - `HIDDEN_EXECUTION_HITS: 0` (see [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md))
   - `OPERATIONAL_RUNBOOK_HITS: 0` (no deploy or run commands, no live endpoints)
   - `ADDED_NUMBER_PREFIX_HITS: 0`
   - The root `README.md` names the described release (and, between two layers, the parts that do not match it yet), and the Readability Check passes.
9. Keep documentation, Issues, PRs, and commits in **English**, unless the user has agreed another language for the project's `ARCH` repository.
