# AGENTS.md — Mandatory Two-Track Rules

This file is automatically loaded into Antigravity, Codex, Cursor, and Windsurf at the start of **every new session**.

## Select the Correct Track Before Acting
- **Track 1 (`OPEN-SOURCE`)**: read [`01-open-source-flow/SKILL.md`](./01-open-source-flow/SKILL.md) and the `01-`, `02-`, `03-` documents inside `01-open-source-flow/`.
- **Track 2 (`PURE-ARCHITECTURE`)**: read [`02-pure-architecture-flow/SKILL.md`](./02-pure-architecture-flow/SKILL.md), [`02-pure-architecture-flow/00-allowed-formats-and-guardrails.md`](./02-pure-architecture-flow/00-allowed-formats-and-guardrails.md), and the `01-`, `02-`, `03-` documents inside `02-pure-architecture-flow/`.

## Hard Rules
1. **Single Workspace Root**: Everything belonging to a project stays inside one folder, `<WORKSPACE_ROOT>`. See the section below.
2. **Zero-Secret**: Never read, print, or commit tokens, API keys, passwords, real IDs, internal IPs, or real domains.
3. **Zero-Executable-Code (Track 2 and this repository itself)**: Do not create or push any source code file, script, binary, or operational runbook.
4. **No Direct Push to `main`**: All public changes go through a dedicated branch, a GitHub Issue, and a Pull Request.
5. **English Only**: All repository documents, templates, specifications, commits, Issues, and PRs are written in English.
6. **Independent Review Before GitHub**: Pass Gate 1 before creating an Issue and Gate 2 before pushing a branch or opening a PR. The Worker never approves its own work. See [Independent Review](#independent-review-both-tracks).

## Independent Review (Both Tracks)
Work is reviewed **before** it reaches GitHub, by someone other than its author.

| Role | Default | Responsibility |
|---|---|---|
| **Worker** | Claude | Makes the change, tests it, scans for secrets, drafts the Issue and PR, and fixes findings. |
| **Checker** | ChatGPT (chat or Codex) | Verifies facts against the checklist: test evidence, secret scan, scope, track rules, and links. Result: `PASS` or `FAIL`. |
| **Reviewer** | ChatGPT (chat or Codex) | Judges whether the solution is correct, complete, and clear. Verdict: `APPROVED` or `CHANGES REQUESTED`. |

The user may reassign roles, but the Worker never checks or reviews its own work. ChatGPT may hold both review roles, reporting each result separately.

| Gate | When | What is reviewed | Unlocks |
|---|---|---|---|
| **Gate 1** | Before creating the Issue | Issue draft, change summary, and test or validation evidence | Creating the Issue |
| **Gate 2** | After the local commit, before the first push | Full branch diff against `main`, PR draft, and test or validation evidence | Pushing the branch and opening the PR |

1. **No approval, no GitHub**: a gate opens only with `PASS` **and** `APPROVED`. Until then, do not create the Issue, push, or open the PR.
2. **Approval covers only what was reviewed**: Gate 1 covers the exact Issue draft; Gate 2 covers one commit SHA. Any later commit, including a fix after the PR is open, needs a new Gate 2 approval before it is pushed. Recording the review result itself in the Issue or PR text needs no new review. Merge only when the PR head is the approved commit.
3. **Scan before sharing**: the review package leaves the machine, so it must pass the secret scan (`0 hits`) first. Never include real configs or secrets. In Track 2, never include private source from `<DEV_DIR>`; give the reviewer only `<ARCH_DOCS_DIR>` content.
4. **Hand-off**: the Worker prepares the package in `<WORKSPACE_ROOT>/_tmp/review/` and stops. The user passes it to ChatGPT, or opens only `<CLEAN_DIR>` or `<ARCH_DOCS_DIR>` in Codex. The Checker and Reviewer report findings and do not edit files.
5. **Fix and repeat**: the Worker resolves every blocking finding, then submits the gate again.
6. **Never invent a verdict**: if no review result has been received, report the gate as pending and wait. Only the user may waive a gate, explicitly and for that one change; record it as `WAIVED BY USER`, never as `APPROVED`.

Review result format:

```text
Gate: <1 | 2>
Reviewed: <Issue draft title | commit SHA>
Checker (<name>): <PASS | FAIL>
Reviewer (<name>): <APPROVED | CHANGES REQUESTED>
Findings: <none | [blocking or minor] location, problem, expected fix>
```

## Single Workspace Root (Both Tracks)
`<WORKSPACE_ROOT>` is the one folder the user opened or named for the project. It may branch into as many subfolders as the project needs (`DEV`, `CLEAN` or `ARCH-DOCS`, docs, releases, backups, temporary files).

1. **Never create anything outside it**: no sibling project folder, no folder at the drive root, and nothing on the Desktop, in Downloads, in the user profile, or on another drive. This includes clones, Git worktrees, exports, archives, backups, logs, and temporary files.
2. **Never modify, move, or delete anything outside it**, and do not read or search personal files outside it.
3. **Resolve the path before writing**: check that the absolute destination is inside `<WORKSPACE_ROOT>`. Do not escape through `..`, symbolic links, or junctions.
4. **Redirect tool output inward**: when a tool writes elsewhere by default, point it to a subfolder such as `_tmp/`.
5. **Stop and ask when it is impossible**: if a step truly requires an outside path (a global install, a Host Sync target), state the exact path and reason, then wait for explicit approval. Approval covers that one action only.
6. **Do not guess the root**: if it is unclear, ask. If project folders already exist outside it, report them; do not move or delete them without approval.
7. **Never publish the root itself**: only the `CLEAN` or `ARCH-DOCS` subfolder is linked to GitHub, because the root also holds private source and real configs.
