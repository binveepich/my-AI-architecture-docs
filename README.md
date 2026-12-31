# my-AI-architecture-docs — Five-Track Blueprint for Working with AI

A **pure-documentation** architecture and workflow blueprint (**zero executable code files**) designed to be copied into any software or knowledge project. It is intentionally split into **five dedicated tracks**:

| Folder | Track | Purpose |
|---|---|---|
| [`01-open-source-flow/`](./01-open-source-flow/) | **Track 1: `OPEN-SOURCE` (`DEV → CLEAN`)** | Develop and test locally in `DEV`, scan for secrets (`0 hits`), and publish **clean runnable source code** to GitHub (public or private) via Issues, Pull Requests, and `.zip` releases. |
| [`02-pure-architecture-flow/`](./02-pure-architecture-flow/) | **Track 2: `PURE-ARCHITECTURE` (`DEV → CLEAN → ARCH`)** | Keep the runnable code in a **private `CLEAN` repository**. Once a release is stable, describe it in a separate **`ARCH` repository (private by default; 0 code files, 0 binaries, 0 operational runbooks)** that mirrors the `CLEAN` tree and explains how each part works, so chosen readers can understand the system or build their own version, by hand or with AI. |
| [`03-documents-structure-flow/`](./03-documents-structure-flow/) | **Track 3: `DOCUMENTS-STRUCTURE` (`DEV → CLEAN`)** | For projects that share knowledge instead of software. Keep drafts, sources, comparisons, and backups in `DEV`, and publish only **checked, readable pages** to GitHub. Private material about real people stays in `DEV` unless the owner decides to publish it. |
| [`04-stacked-private-flow/`](./04-stacked-private-flow/) | **Track 4: `STACKED-PRIVATE` (`PLAN → LAYER → REVIEW → MERGE`)** | Put open-source code on GitHub in a **private repository, one small layer at a time**, following the full process. It starts with a stack plan as the first Issue, and every layer has its own Issue, review, and Pull Request. |
| [`05-stacked-public-flow/`](./05-stacked-public-flow/) | **Track 5: `STACKED-PUBLIC` (`PLAN → LAYER → REVIEW → MERGE`)** | Put open-source code on GitHub in a **public repository with the same layered process**. Everything posted, not only code, is first checked for internal and confidential information. |

## How to Use It
Copy `AGENTS.md`, `CLAUDE.md`, `WORK-CASES.md`, `.github/`, `.gitignore`, and the folder of the track you need into the project's workspace root, the folder that will hold `DEV` and `CLEAN`. Keep the track folder's name and place, because the other files link to it. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track you did not copy, and keep every other rule. Do not copy this repository's `README.md` or `LICENSE` over your own. If the project already has a `.gitignore`, add the missing lines instead of replacing it. The Bootstrap Procedure says how to place it in each repository; it must not go into an `ARCH` repository unchanged. A small documentation-only project needs no track folder and uses its own root folder (see the shapes in `WORK-CASES.md`); make sure its `.gitignore` lists `_tmp/`. Then follow the Bootstrap Procedure in the track's `SKILL.md`, if you copied one, and fill in section 1 of [`WORK-CASES.md`](./WORK-CASES.md). Adjust it as the project grows; the AI reads it instead of asking again.

The [Issues](https://github.com/binveepich/my-AI-architecture-docs/issues?q=is%3Aissue) tell the other half of the story: how these rules came about, and what changed our minds along the way.

## Shared Root Files
- [`AGENTS.md`](./AGENTS.md) — Hard rules for every AI, whichever product it is.
- [`WORK-CASES.md`](./WORK-CASES.md) — Project settings, project shapes, and what to do in common situations.
- [`CLAUDE.md`](./CLAUDE.md) — Loads the same rules into Claude Code.
- [`.github/`](./.github/) — Standardized Issue and Pull Request templates.
- [`.gitignore`](./.gitignore) — Excludes secrets, real configurations, and local runtime artifacts. Meant for `CLEAN`; adjust it for each project.

## Non-Negotiable Constraints
1. **Single Workspace Root**: Each project lives in exactly one folder. Subfolders are free to branch inside it; nothing is created, changed, or deleted outside it without explicit approval. See [`AGENTS.md`](./AGENTS.md#single-workspace-root-all-tracks).
2. **Zero-Secret**: Never read, print, or commit tokens, API keys, webhooks, passwords, private keys, real IDs, internal IPs, or private domains. Public links, such as documentation and licenses, are fine. Every scan result says how the scan was done. In a public repository, everything posted also passes the [Public Information Check](./AGENTS.md#public-information-check-every-public-repository). See [`AGENTS.md`](./AGENTS.md#secret-scan-all-tracks).
3. **Zero-Executable-Code**: This repository itself, the `ARCH` repository of any project following Track 2, and the `CLEAN` repository of any project following Track 3 contain **no runnable source code, scripts, binaries, or system-launch instructions**.
4. **English-Only System Docs**: All files, templates, commits, and architecture specifications in this repository are maintained in English.
5. **Issue First, Review Before PR**: In every track, ideas are posted as Issues right away after a secret check. A Reviewer other than the Coordinator must approve the commit before a branch is pushed or a PR is opened, or before the merge when the user chooses to review on GitHub or the PR comes from someone outside the project. Any AI may hold either role, and only the user approves a merge. Every review result is visible on its PR as a GitHub review. See [`AGENTS.md`](./AGENTS.md#issue-review-and-merge-all-tracks).
6. **Private by Default in Track 2**: `CLEAN` and `ARCH` are separate repositories with separate access. Only the user decides who may open each one and whether `ARCH` ever becomes public. See [Visibility and Access](./02-pure-architecture-flow/01-architecture-and-structure.md#visibility-and-access).
7. **Small Layers**: In every track, a large change reaches GitHub one small, working layer at a time, each with its own Issue, review, and PR. The split follows the real change, never the number of contributions. See [`AGENTS.md`](./AGENTS.md#stacked-changes).

## License
This repository is licensed under [**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**](./LICENSE).

- **Free for non-commercial use**: You may read, use, copy, and adapt this blueprint for personal, educational, and non-commercial projects with attribution.
- **No commercial use or reselling**: Selling, monetizing, or redistributing this material (or modified versions of it) for profit is **strictly prohibited** without a separate written commercial license from the copyright holder.
- **ShareAlike**: Any shared adaptation must remain under **CC BY-NC-SA 4.0**.
- **Template exception**: The files in `.github/` and the `.gitignore` file are meant to be published inside your own project. You may use, change, and publish them there under any license, also commercially, without attribution. Everything else in this repository stays under the terms above. The exact text is in [`LICENSE`](./LICENSE).
