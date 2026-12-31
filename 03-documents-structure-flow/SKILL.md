---
name: documents-structure-dev-clean-flow
description: Track 3 (DOCUMENTS-STRUCTURE) workflow skill for projects whose product is documents, not software. Drafts, sources, comparisons, and backups stay in DEV; CLEAN holds the cross-checked, readable version on GitHub. Uses immediate Issues, independent review before the PR, and user-approved merges.
---

# Skill: Track 3 — `DOCUMENTS-STRUCTURE` (`DEV → CLEAN`)

Use this track when **the documents are the product**: a field of study, a handbook, a course, research notes, local history, or any other collection of knowledge. People come to read and learn, not to run anything.

- **`DEV`** is the workshop. It holds drafts, sources, comparisons, and backups, and it never goes to GitHub.
- **`CLEAN`** is the finished version on GitHub: checked, readable, and safe to share.

## Is This a Knowledge Project?
- **Yes**, if removing all the software would leave the project whole.
- **No**, if the documents mainly explain a program. Use Track 1 or Track 2.
- **No**, if it is only a few pages with no sources or backups to keep. Use the "Documentation only" shape in `WORK-CASES.md`.

If it is not clear, ask the user once and record the answer in `WORK-CASES.md`. From then on, these rules apply to the whole project. If it later needs real software, stop and ask the user how to handle that part.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<DEV_DIR>`, `<CLEAN_DIR>`, and everything else. Create all of them inside it, never beside it (Single Workspace Root rule in `AGENTS.md`).
2. Keep this folder at the workspace root under its own name, and fill in its `01-` to `03-` documents. They are local working documents and are not published into `<CLEAN_DIR>`.
3. Place `AGENTS.md`, `CLAUDE.md`, and `WORK-CASES.md` at the workspace root. In the track lists of `AGENTS.md` and `CLAUDE.md`, delete only the bullet of a track that was not copied, and keep every other rule. Then fill in the project settings in `WORK-CASES.md`, and copy `.github/` into the root of `<CLEAN_DIR>`. Also copy this blueprint's `.gitignore` there, or add its missing lines to an existing one. Adjust any line that hides a file the project needs, without removing the lines that protect secrets and real configs.
4. If material already exists, ask the user which parts are private and put those in `<DEV_DIR>/private/` first. Then back up the rest in `<DEV_DIR>/backup/` before sorting or rewriting anything.
5. Agree with the user on the subject and its limits, the readers, the language, the visibility of the repository, and the license. Ask before creating the repository. A new repository needs a `main` branch before its first PR: after a secret scan and with the user's approval, create it with one initial commit that holds only a placeholder `README.md`, `.github/`, `.gitignore`, and optionally a `LICENSE`. Then bring existing pages in [layer by layer](../AGENTS.md#stacked-changes), never all at once. If the repository is public, also pass the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) before every post, including the first Issue and the first commit.

## Mandatory Operating Contract
The full steps and review criteria are in [`02-workflow-and-security-runbook.md`](./02-workflow-and-security-runbook.md). Roles and the review process are in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).

1. **Order**: Issue, backup, write in `DEV`, cross-check, safety scan, `CLEAN` branch, review, PR with its GitHub review, user-approved merge, one [layer](../AGENTS.md#stacked-changes) at a time (the default local review route: nothing is pushed before `APPROVED`).
2. **Back up before a large change.** Rewriting, merging, moving, or deleting existing pages starts with a backup. Only the user may approve deleting one.
3. **Never invent knowledge.** No made-up sources, quotes, dates, names, or page numbers. What an AI remembers is a lead to check, not a source.
4. **Say what kind of statement it is**: what a source says, what people commonly believe or practice, or what the author thinks.
5. **Keep other people's work in `DEV`.** `CLEAN` explains it in its own words and credits it.
6. **Private material stays in `DEV` unless the user decides otherwise.** Never publish details of real people or their stories on your own; ask, then follow the user's decision. General knowledge is never blocked. See [Private Material Stays in `DEV` by Default](./01-architecture-and-structure.md#private-material-stays-in-dev-by-default).
7. **The review looks for leaks and broken structure first.** Style is a suggestion. A possible leak is reported privately, never in an Issue or PR. See [Mandatory Review Criteria](./02-workflow-and-security-runbook.md#mandatory-review-criteria).
8. **Write for a reader**, following "Write So People Want to Read It" in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md#write-so-people-want-to-read-it).
