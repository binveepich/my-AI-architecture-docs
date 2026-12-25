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

## Single Workspace Root (Both Tracks)
`<WORKSPACE_ROOT>` is the one folder the user opened or named for the project. It may branch into as many subfolders as the project needs (`DEV`, `CLEAN` or `ARCH-DOCS`, docs, releases, backups, temporary files).

1. **Never create anything outside it**: no sibling project folder, no folder at the drive root, and nothing on the Desktop, in Downloads, in the user profile, or on another drive. This includes clones, Git worktrees, exports, archives, backups, logs, and temporary files.
2. **Never modify, move, or delete anything outside it**, and do not read or search personal files outside it.
3. **Resolve the path before writing**: check that the absolute destination is inside `<WORKSPACE_ROOT>`. Do not escape through `..`, symbolic links, or junctions.
4. **Redirect tool output inward**: when a tool writes elsewhere by default, point it to a subfolder such as `_tmp/`.
5. **Stop and ask when it is impossible**: if a step truly requires an outside path (a global install, a Host Sync target), state the exact path and reason, then wait for explicit approval. Approval covers that one action only.
6. **Do not guess the root**: if it is unclear, ask. If project folders already exist outside it, report them; do not move or delete them without approval.
7. **Never publish the root itself**: only the `CLEAN` or `ARCH-DOCS` subfolder is linked to GitHub, because the root also holds private source and real configs.
