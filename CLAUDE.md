# CLAUDE.md — Mandatory Two-Track Rules

This file is automatically loaded by Claude Code when opening the repository.

Follow [`AGENTS.md`](./AGENTS.md) and load the track matching the project goal:
- **Track 1 (`OPEN-SOURCE`)**: [`01-open-source-flow/SKILL.md`](./01-open-source-flow/SKILL.md)
- **Track 2 (`PURE-ARCHITECTURE`)**: [`02-pure-architecture-flow/SKILL.md`](./02-pure-architecture-flow/SKILL.md) + [`02-pure-architecture-flow/00-allowed-formats-and-guardrails.md`](./02-pure-architecture-flow/00-allowed-formats-and-guardrails.md)

**Single Workspace Root (always applies)**: create, modify, and delete files only inside the one project folder the user opened. Never create a project, clone, worktree, backup, or temporary folder beside it, at the drive root, or anywhere else on the machine. If a step needs an outside path, stop and ask first. Full rule: [`AGENTS.md`](./AGENTS.md#single-workspace-root-both-tracks).

**Independent Review (always applies)**: Claude is the **Worker**; ChatGPT is the **Checker** and **Reviewer** unless the user reassigns them. Do not create an Issue before Gate 1 passes, and do not push or open a PR before Gate 2 passes. Never approve your own work or invent a review result. Full rule: [`AGENTS.md`](./AGENTS.md#independent-review-both-tracks).
