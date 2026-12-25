# my-AI-architecture-docs — Two-Track AI Engineering Blueprint

A **pure-documentation** architecture and workflow blueprint (**zero executable code files**) designed to be copied into any software project. It is intentionally split into **two dedicated tracks**:

| Folder | Track | Purpose |
|---|---|---|
| [`01-open-source-flow/`](./01-open-source-flow/) | **Track 1: `OPEN-SOURCE` (`DEV → CLEAN`)** | Develop and test locally in `DEV`, scan for secrets (`0 hits`), and publish **clean runnable source code** to GitHub (public or private) via Issues, Pull Requests, and `.zip` releases. |
| [`02-pure-architecture-flow/`](./02-pure-architecture-flow/) | **Track 2: `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`)** | Keep all source code private inside `DEV`; publish **only pure architecture specifications (0 code files, 0 binaries, 0 operational runbooks)** to GitHub in a tree that mirrors the real software, so experts/AI can understand or re-implement the design, or buyers can license the full source code directly from the author. |

## Shared Root Files
- [`AGENTS.md`](./AGENTS.md) — Auto-loaded rules for Antigravity, Codex, Cursor, and Windsurf.
- [`CLAUDE.md`](./CLAUDE.md) — Auto-loaded rules for Claude Code.
- [`.github/`](./.github/) — Standardized Issue and Pull Request templates.
- [`.gitignore`](./.gitignore) — Excludes secrets, real configurations, and local runtime artifacts.

## Non-Negotiable Constraints
1. **Single Workspace Root**: Each project lives in exactly one folder. Subfolders are free to branch inside it; nothing is created, changed, or deleted outside it without explicit approval. See [`AGENTS.md`](./AGENTS.md#single-workspace-root-both-tracks).
2. **Zero-Secret**: Never read, print, or commit tokens, API keys, webhooks, passwords, private keys, real IDs, internal IPs, or real domains.
3. **Zero-Executable-Code**: This repository itself — and any public repo following Track 2 — contains **no runnable source code, scripts, binaries, or system-launch instructions**.
4. **English-Only System Docs**: All files, templates, commits, and architecture specifications in this repository are maintained in English.
5. **Issue First, Review Before PR**: In both tracks, ideas are posted as Issues right away after a secret check. A Reviewer other than the Worker must approve the commit before a branch is pushed or a PR is opened, and only the user approves a merge. See [`AGENTS.md`](./AGENTS.md#issue-review-and-merge-both-tracks).

## License
This repository is licensed under [**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**](./LICENSE).

- **Free for non-commercial use**: You may read, use, copy, and adapt this blueprint for personal, educational, and non-commercial projects with attribution.
- **No commercial use or reselling**: Selling, monetizing, or redistributing this material (or modified versions of it) for profit is **strictly prohibited** without a separate written commercial license from the copyright holder.
- **ShareAlike**: Any shared adaptation must remain under **CC BY-NC-SA 4.0**.
