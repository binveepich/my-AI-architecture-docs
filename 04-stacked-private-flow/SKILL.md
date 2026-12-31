---
name: stacked-private-flow
description: Track 4 (STACKED-PRIVATE) puts open-source code in a private GitHub repository layer by layer, from stack plan Issue -> one small layer -> independent review -> PR -> user-approved merge -> next layer.
---

# Skill: Track 4 — `STACKED-PRIVATE` (`PLAN → LAYER → REVIEW → MERGE → NEXT LAYER`)

Use this track to put **open-source code on GitHub in a private repository, one reviewed layer at a time**. Its purpose is the right process: Issue, change, review, Pull Request, merge. Only the people the user invites can see it, but its history is as complete as a public one: every step has an Issue, a review, and a Pull Request. If the repository is public, use Track 5.

## How It Differs from Tracks 1 to 3
Tracks 1 to 3 develop in `<DEV_DIR>` and export a checked result to `CLEAN`. Here the repository itself is where the project is built, so there is no full export, and a merged outside contribution does not need to be brought back into `<DEV_DIR>`. The project never arrives in one commit or one large PR; it grows as a **stack of layers**, each on top of the ones before it.

- **`CLEAN`** is the private repository and the working copy. Layers are written, tested, and committed on local branches there.
- **`DEV`** is optional and never published. It holds real configs, experiments, and existing code that has not been brought in yet.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<CLEAN_DIR>`, `<DEV_DIR>` if there is one, and everything else (Single Workspace Root rule in `AGENTS.md`).
2. Keep this folder at the workspace root under its own name, and fill in its `01-` to `03-` documents. They are local working documents and are not published into `<CLEAN_DIR>`.
3. Place `AGENTS.md`, `CLAUDE.md`, and `WORK-CASES.md` at the workspace root. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track that was not copied, and keep every other rule. Then fill in the project settings in `WORK-CASES.md`.
4. Agree on the [stack plan](./02-workflow-and-security-runbook.md#the-stack-plan) with the user, and ask before creating the private repository.
5. Post the stack plan as the **first Issue**. Then, after a secret scan and with the user's approval, create `main` with one initial commit that holds only a placeholder `README.md`, `.github/`, `.gitignore`, and optionally a `LICENSE`. Copy `.github/` and `.gitignore` from this blueprint, and adjust any ignore line that hides a file the project needs, without removing the lines that protect secrets and real configs.
6. Build layer 1 and open the **first Pull Request** for it. Nothing else reaches `main` directly.

## Mandatory Operating Contract
The full steps and review criteria are in [`02-workflow-and-security-runbook.md`](./02-workflow-and-security-runbook.md). Roles and the review process are in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).

1. **Never upload everything at once**, even if the whole project already works on the computer.
2. **One layer, one purpose**: each layer has its own Issue, branch, review, and PR, and leaves `main` working.
3. **One layer at a time by default**: merge it before starting the next. Only the user may allow two or at most three open layers.
4. **The user approves every merge.**
5. **Honest history**: never invent dates, Issues, or reviews to make the project look older or busier, and never split work only to have more PRs.

## Rules for a Private Repository
1. **Private does not mean lighter**: every layer has its Issue, review, and PR, even when the user is the only person with access.
2. **Internal details are allowed**: Issues and PRs may record internal reasons and design decisions for the people who can open the repository. Secrets, real IDs, and real configs are still forbidden.
3. **Access**: only the user invites people. Before someone new is invited, remind the user that they will see the whole history, including Issues and PRs.
4. **`main` may have no technical protection**: some GitHub plans, including Free, cannot protect a branch in a private repository. The ban on direct pushes applies all the same. If protection is available, suggest it; the user decides.
5. **It stays private**: this track has no step for making the repository public. Do not suggest or prepare one.
6. **License and credits early**: agree on the license with the user before the first layer with real content, and credit reused work in the layer that brings it in. The license decides what invited people may do with their copy.
