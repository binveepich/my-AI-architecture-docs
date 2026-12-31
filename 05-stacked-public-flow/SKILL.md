---
name: stacked-public-flow
description: Track 5 (STACKED-PUBLIC) puts open-source code in a public GitHub repository layer by layer, from stack plan Issue -> one small layer -> independent review -> PR -> user-approved merge -> next layer.
---

# Skill: Track 5 — `STACKED-PUBLIC` (`PLAN → LAYER → REVIEW → MERGE → NEXT LAYER`)

Use this track to put **open-source code on GitHub in a public repository, one reviewed layer at a time**. Visitors can follow how the project grew: why each step was taken, what it changed, and how it was reviewed. If only invited people may see the work, use Track 4.

## How It Differs from Tracks 1 to 3
Tracks 1 to 3 develop in `<DEV_DIR>` and export a checked result to `CLEAN`. Here the repository itself is where the project is built, so there is no full export, and a merged outside contribution does not need to be brought back into `<DEV_DIR>`. The project never arrives in one commit or one large PR; it grows as a **stack of layers**, each on top of the ones before it.

- **`CLEAN`** is the public repository and the working copy. Layers are written, tested, and committed on local branches there.
- **`DEV`** is optional and never published. It holds real configs, experiments, and existing code that has not been brought in yet.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<CLEAN_DIR>`, `<DEV_DIR>` if there is one, and everything else (Single Workspace Root rule in `AGENTS.md`).
2. Keep this folder at the workspace root under its own name, and fill in its `01-` to `03-` documents. They are local working documents and are not published into `<CLEAN_DIR>`.
3. Place `AGENTS.md`, `CLAUDE.md`, and `WORK-CASES.md` at the workspace root. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track that was not copied, and keep every other rule. Then fill in the project settings in `WORK-CASES.md`.
4. Agree on the [stack plan](./02-workflow-and-security-runbook.md#the-stack-plan) with the user, and ask before creating the public repository.
5. Post the stack plan as the **first Issue**. It must first pass the secret scan and the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository). Then, after the same two checks on the commit, including the author name and email, and with the user's approval, create `main` with one initial commit that holds only a placeholder `README.md`, `.github/`, `.gitignore`, and optionally a `LICENSE`. Copy `.github/` and `.gitignore` from this blueprint, and adjust any ignore line that hides a file the project needs, without removing the lines that protect secrets and real configs.
6. Build layer 1 and open the **first Pull Request** for it. Nothing else reaches `main` directly.

## Mandatory Operating Contract
The full steps and review criteria are in [`02-workflow-and-security-runbook.md`](./02-workflow-and-security-runbook.md). Roles and the review process are in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).

1. **Never upload everything at once**, even if the whole project already works on the computer.
2. **One layer, one purpose**: each layer has its own Issue, branch, review, and PR, and leaves `main` working.
3. **One layer at a time by default**: merge it before starting the next. Only the user may allow two or at most three open layers.
4. **The user approves every merge.**
5. **Honest history**: never invent dates, Issues, or reviews to make the project look older or busier, and never split work only to have more PRs.

## Rules for a Public Repository
1. **Public from the first layer**: anyone can read or copy a layer as soon as it is pushed. Never push something that a later layer is meant to clean up.
2. **Write for a stranger**: the stack plan, Issues, and PRs explain the purpose of each layer without the chat or private context.
3. **Keep internal information inside**: before posting anything, not only code, pass the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository). If it is unclear whether something is internal, do not post it; ask the user.
4. **Protect `main`**: suggest a branch rule that requires a PR; the user decides. Do not require an approving GitHub review when the user has only one account, because an author cannot approve their own PR.
5. **License and credits early**: agree on the license with the user before the first layer with real content, and credit reused work in the layer that brings it in.
6. **Outside contributions** may arrive between layers. Follow [Pull Requests from Other People](../AGENTS.md#pull-requests-from-other-people), and update the stack plan if one changes it.
