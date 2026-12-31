# CLAUDE.md — Mandatory Rules for All Tracks

This file is automatically loaded by Claude Code when opening the repository. The next line makes it load `AGENTS.md` too; keep it on its own line, outside code formatting.

@AGENTS.md

Follow [`AGENTS.md`](./AGENTS.md), use [`WORK-CASES.md`](./WORK-CASES.md) for the project settings and common situations, and load the track matching the project goal:
- **Track 1 (`OPEN-SOURCE`)**: [`01-open-source-flow/SKILL.md`](./01-open-source-flow/SKILL.md)
- **Track 2 (`PURE-ARCHITECTURE`)**: [`02-pure-architecture-flow/SKILL.md`](./02-pure-architecture-flow/SKILL.md) + [`02-pure-architecture-flow/00-allowed-formats-and-guardrails.md`](./02-pure-architecture-flow/00-allowed-formats-and-guardrails.md). The order is `DEV → CLEAN → stable release → ARCH`; `CLEAN` and `ARCH` are separate repositories, private by default.
- **Track 3 (`DOCUMENTS-STRUCTURE`)**: [`03-documents-structure-flow/SKILL.md`](./03-documents-structure-flow/SKILL.md). For projects whose product is documents, not software. Drafts, sources, comparisons, and backups stay in `DEV`; only checked pages reach `CLEAN`. Private material about real people stays in `DEV` unless the user decides to publish it.
- **Track 4 (`STACKED-PRIVATE`)**: [`04-stacked-private-flow/SKILL.md`](./04-stacked-private-flow/SKILL.md). For open-source code in a private repository, one small reviewed layer at a time. Never upload the whole project at once.
- **Track 5 (`STACKED-PUBLIC`)**: [`05-stacked-public-flow/SKILL.md`](./05-stacked-public-flow/SKILL.md). For open-source code in a public repository, one small reviewed layer at a time. Never upload the whole project at once.

**Single Workspace Root (always applies)**: create, modify, and delete files only inside the one project folder the user opened. Never create a project, clone, worktree, backup, or temporary folder beside it, at the drive root, or anywhere else on the machine. If a step needs an outside path, stop and ask first. Full rule: [`AGENTS.md`](./AGENTS.md#single-workspace-root-all-tracks).

**Public repositories (always applies)**: before posting anything, not only code, run the [Public Information Check](./AGENTS.md#public-information-check-every-public-repository).

**Issue, Review, and Merge (always applies)**: when the user asks to record an idea or bug, post the Issue right away after a secret check. The AI that opened this project is the **Coordinator**, unless it was asked to test or review. Another AI, chosen by the user, is the **Tester** or **Reviewer**. Do not push or open a PR before the Reviewer approves the commit, unless the user chose the GitHub review route, and do not merge without both the Reviewer's and the user's approval. Bring a large change in small layers, each with its own Issue, review, and PR, never as one block. Before asking about a merge, check that the review is on the PR as a GitHub review. Never approve your own work or invent a review result. When discussion sharing is on, keep the matching Issue updated during the conversation. Full rule: [`AGENTS.md`](./AGENTS.md#issue-review-and-merge-all-tracks).
