# AGENTS.md — Mandatory Two-Track Rules

This file is automatically loaded into Antigravity, Codex, Cursor, and Windsurf at the start of **every new session**.

## Select the Correct Track Before Acting
- **Track 1 (`OPEN-SOURCE`)**: read [`01-open-source-flow/SKILL.md`](./01-open-source-flow/SKILL.md) and the `01-`, `02-`, `03-` documents inside `01-open-source-flow/`.
- **Track 2 (`PURE-ARCHITECTURE`)**: read [`02-pure-architecture-flow/SKILL.md`](./02-pure-architecture-flow/SKILL.md), [`02-pure-architecture-flow/00-allowed-formats-and-guardrails.md`](./02-pure-architecture-flow/00-allowed-formats-and-guardrails.md), and the `01-`, `02-`, `03-` documents inside `02-pure-architecture-flow/`.

## Hard Rules
1. **Single Workspace Root**: Everything belonging to a project stays inside one folder, `<WORKSPACE_ROOT>`. See the section below.
2. **Zero-Secret**: Never read, print, or commit tokens, API keys, passwords, real IDs, internal IPs, or real domains.
3. **Zero-Executable-Code (the `ARCH` repository of Track 2, and this repository itself)**: Do not create or push any source code file, script, binary, or operational runbook there. Runnable code in Track 2 belongs in `<DEV_DIR>` and the private `CLEAN` repository.
4. **No Direct Push to `main`**: All changes to a GitHub repository, public or private, go through a dedicated branch, a GitHub Issue, and a Pull Request. The only exception is the first commit of a new, empty repository, which the user approves and which holds only a placeholder `README.md`, `.github/`, and optionally a `LICENSE`.
5. **English Only**: All repository documents, templates, specifications, commits, Issues, and PRs are written in English. The user may agree another language for one project's `ARCH` repository.
6. **Issue First, Review Before PR**: Post an Issue as soon as the user asks for it, after a secret check. Never push a branch or open a PR until an independent Reviewer approves the commit, and never merge without the user's approval. See [Issue, Review, and Merge](#issue-review-and-merge-both-tracks).
7. **The User Controls Access**: Never create a repository, change its visibility, or invite or remove anyone without the user's explicit approval. In Track 2, `CLEAN` and `ARCH` are separate repositories and both are private by default.
8. **`ARCH` Comes After `CLEAN` (Track 2)**: Write `ARCH` only from a stable `CLEAN` release that the user picked, never from `<DEV_DIR>`.

## Issue, Review, and Merge (Both Tracks)
Ideas reach GitHub quickly as Issues. Changes reach GitHub only after someone other than their author has reviewed them. In Track 2 this applies separately to the `CLEAN` and `ARCH` repositories, each with its own Issues and PRs.

| Role | Default | Responsibility |
|---|---|---|
| **User** | Project owner | Raises ideas and bugs, and decides every merge. |
| **Worker** | Claude | Posts the Issue, makes and tests the change, scans for secrets, fixes findings, and opens the PR. |
| **Reviewer** | A different Claude session | Judges the change against the track criteria. Verdict: `APPROVED` or `CHANGES REQUESTED`. |
| **Second Reviewer** (optional) | ChatGPT (chat or Codex) | Gives another view on high-risk changes when the user wants one. |

The user may reassign the Worker and Reviewer roles, but the Worker never reviews its own work.

1. **Issue immediately**: when the user asks to record an idea, bug, or request, write it as a 3-part Issue and post it without a review. If it is unclear whether the user wants it on GitHub, ask.
2. **Check the Issue before posting**: it must have `0` secret hits. Write only what everyone who can open that repository may know. Do not post private details, private source, or an exploitable vulnerability in a public repository or in an `ARCH` repository; tell the user and wait instead.
3. **Work locally**: make the change, test it, and commit it on a local branch. Do not push yet.
4. **Review with fresh eyes**: the Reviewer is a new session or subagent that starts without the Worker's conversation. It receives only the Issue, the full branch diff against `main`, the PR draft, the test or validation evidence, and the review criteria in the track's `02-` document. It may read the repository being published, but it does not edit files. It never receives anything from `<DEV_DIR>`. In Track 2, a `CLEAN` review may read the `CLEAN` repository, and an `ARCH` review may also compare the text with the picked `CLEAN` release.
5. **Fix and repeat**: the Worker resolves every blocking finding and requests a new review. After three rounds without approval, stop and ask the user. Pushing a branch publishes its whole history, so secret and confidentiality checks cover every commit to be pushed and its message, not only the final diff. If a local commit ever held something that must not be published, rebuild the unpushed branch from `main` without it and have the new commit reviewed.
6. **Open the PR after approval**: only with `APPROVED`, push the branch and open the PR with the review result. If a second review was requested, both must approve.
7. **Approval covers one commit**: any later commit, including a fix after the PR is open, needs a new approval before it is pushed. Recording the review result in the Issue or PR text does not.
8. **The user decides the merge**: merge only when the PR head is the approved commit and the user approves that merge. Then confirm that the Issue is closed.
9. **Suggest a second review for high-risk changes**: security, authentication, secret handling, data deletion or migration, and releases. Two Claude sessions can share the same blind spots. The Worker prepares the package in `<WORKSPACE_ROOT>/_tmp/review/`, confirms `0` secret hits, and the user passes it on. State clearly when the package contains private `CLEAN` code.
10. **Never invent a verdict**: without a review result, report the review as pending and wait. Only the user may waive a review, explicitly and for that one change; record it as `WAIVED BY USER`, never as `APPROVED`. A waiver replaces the approval required in steps 6 to 8 for that commit; the user must still approve the merge.

Review result format:

```text
Reviewed: <commit SHA>
Reviewer: <name / session>
Verdict: <APPROVED | CHANGES REQUESTED>
Findings: <none | [blocking or minor] location, problem, expected fix>
```

## Single Workspace Root (Both Tracks)
`<WORKSPACE_ROOT>` is the one folder the user opened or named for the project. It may branch into as many subfolders as the project needs (`DEV`, `CLEAN`, `ARCH`, docs, releases, backups, temporary files).

1. **Never create anything outside it**: no sibling project folder, no folder at the drive root, and nothing on the Desktop, in Downloads, in the user profile, or on another drive. This includes clones, Git worktrees, exports, archives, backups, logs, and temporary files.
2. **Never modify, move, or delete anything outside it**, and do not read or search personal files outside it.
3. **Resolve the path before writing**: check that the absolute destination is inside `<WORKSPACE_ROOT>`. Do not escape through `..`, symbolic links, or junctions.
4. **Redirect tool output inward**: when a tool writes elsewhere by default, point it to a subfolder such as `_tmp/`.
5. **Stop and ask when it is impossible**: if a step truly requires an outside path (a global install, a Host Sync target), state the exact path and reason, then wait for explicit approval. Approval covers that one action only.
6. **Do not guess the root**: if it is unclear, ask. If project folders already exist outside it, report them; do not move or delete them without approval.
7. **Never publish the root itself**: only the `CLEAN` and `ARCH` subfolders are linked to GitHub, each to its own repository, because the root also holds private source and real configs. The only exception is a documentation-only repository whose root folder holds no private source or real configs, including ignored files, such as the original blueprint repository. A project that follows Track 1 or Track 2 never qualifies, even if it copied this file.
