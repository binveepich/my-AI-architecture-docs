# 02. Mandatory 7-Step Workflow (`DOCUMENTS-STRUCTURE`)

```mermaid
flowchart LR
    A["Step 1: GitHub Issue"] --> B["Step 2: Backup + Write in DEV"]
    B --> C["Step 3: Cross-Check"]
    C --> D["Step 4: Safety Scan (0 hits)"]
    D --> E["Step 5: CLEAN Branch + Local Commit"]
    E --> R{"Independent Review"}
    R -->|Changes requested| B
    R -->|Approved| P["Push + PR + GitHub Review"]
    P --> F["Step 6: User Approval & Merge"]
    F --> G["Step 7: Edition b(N) (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Each round of these steps carries one layer: a large change is split as [Stacked Changes](../AGENTS.md#stacked-changes) defines. For documents, a layer is usually one subject or a few connected pages. The diagram shows the default local review route.

1. **GitHub Issue**: post it in the `CLEAN` repository as soon as the user asks to record an idea, mistake, or missing topic, after confirming `0` secret hits and no unapproved private material.
2. **Backup + Write in `DEV`**: before rewriting, merging, moving, or deleting existing pages, copy the affected ones to `<DEV_DIR>/backup/<YYYY-MM-DD>-<reason>/` (private material: `<DEV_DIR>/private/backup/`). A new page or a small correction needs no backup. Then write in `<DEV_DIR>/drafts/`.
3. **Cross-Check**:
   - Compare each important statement with its source. If there is none, find one, mark the statement as common belief or practice or as the author's view, or take it out.
   - Compare a rewritten page with its old version. List what disappeared, and make sure each loss is intended.
   - Keep notes in `<DEV_DIR>/compare/` when sources disagree or the choice was not obvious.
4. **Safety Scan (`0 hits`)**: check every new or changed file, including images and file metadata, for:
   - secrets, real IDs, and private links (links to public sources are fine);
   - private material the user has not approved: search for every entry in the block list, ignoring case and accents, in text, file names, and metadata; then read every page and look at every image, because a list cannot recognize a story or a face;
   - passages, scans, or images from published works, copied without the right to publish them;
   - drafts, backups, and paths from `DEV`.

   Record how the scan was done, as [`AGENTS.md`](../AGENTS.md#secret-scan-all-tracks) requires, the number of hits, and where they are, never the private text. If the block list is missing or out of date while private material exists, update it and scan again. For a hit that the user has not decided on, ask as described in [Private Material Stays in `DEV` by Default](./01-architecture-and-structure.md#private-material-stays-in-dev-by-default).
5. **`CLEAN` Branch + Review + PR**: First make sure `<DEV_DIR>` already contains everything merged into the updated `main`, including [pull requests from other people](../AGENTS.md#pull-requests-from-other-people), so the export does not undo it. Then branch off `main` (`docs/...`), copy only the finished pages, run `git status --ignored` to make sure `.gitignore` hides no file the project needs, check links and images, and commit locally. Repeat the whole step 4 scan on every commit to be pushed, its message, the branch name, and the PR text; in a public repository, also run the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) on them. Have the diff reviewed against the criteria below. On the default local route, push and open a PR (`Closes #<issue>`) only after `APPROVED`, then [submit the review result as a GitHub review](../AGENTS.md#submit-the-result-as-a-github-review); on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Use the GitHub route only when the user chose it and every page in the diff is certain to be publishable, because it uploads the branch before anyone has reviewed it. If in doubt, review locally. Never push directly to `main`.
6. **User Approval & Merge**: confirm that the PR head is the approved commit and that the PR lists the GitHub review of that commit (or records `WAIVED BY USER`), then merge only when the user approves. Update `main` and remove the merged branch.
7. **Edition `b<N>` (Optional)**: when the user wants a fixed version to share or cite, bump `+1/+2/+3` by how much changed, tag it, package `CLEAN` `HEAD`, scan the package (`0 hits`), and record its SHA-256.

If a published page turns out to be wrong, open an Issue and correct it openly. If it exposes a secret, or a real person without the user's approval, stop all other work and tell the user immediately. A later commit does not hide it: propose making the repository private at once, then removing the content from the history, and act only on the user's decision.

---

## Mandatory Review Criteria

The review answers two questions: **does anything get out that should not**, and **is the structure good**? The Reviewer returns `APPROVED` only if every applicable blocking item holds. Suggestions never hold back approval. For a layer of a stack, the Reviewer also receives the stack plan: a part planned for a later layer is not a finding, but a broken or misleading state in between is.

**Blocking: nothing leaks**

For items 1, 2, and 4, never write the location or nature of a finding in an Issue, a PR, or a commit message, even though the result format asks for a location. Follow [Report a Possible Leak Privately](#report-a-possible-leak-privately).

1. **Zero-Secret**: `0` passwords, tokens, private links, or other secrets in the diff, in every commit to be pushed and its message, in the branch name, and in the PR text. There is no "minor" secret.
2. **Private material**: nothing about real people that the user has not approved, in any of the same places. The Coordinator's block-list result is included as a number only. The Reviewer also reads every changed page for anything that looks like a real person or a real person's story. The finding blocks only until the Coordinator confirms the recorded decision.
3. **Clean export**: no drafts, backups, comparison notes, source files, `DEV` paths, or runnable code.
4. **No internal information**: in a public repository, the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) passes. Any doubt blocks approval until the user decides.

**Blocking: the structure works**
1. **Layout**: pages follow "Organize by Subject" in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md#organize-by-subject), and a reader knows where to start and where to go next.
2. **Links and images** work.
3. **Consistency**: terms and claims do not contradict the other pages.
4. **Scope**: the changes match the Issue and have one purpose, the size allows a careful review or the PR says why it is larger, and anything removed is stated.

**Blocking: safe to publish**
1. **Sources**: nothing is invented, and important statements have a real source or are marked as common belief or practice or as the author's view. Where sources disagree, the page says so. The Reviewer checks a sample and says which ones. A source it cannot open is reported as not checked, never as confirmed.
2. **Rights**: nothing is copied from published works, such as books, articles, scans, or images, beyond a short, credited quote, unless the license or author allows it. Personal material, such as letters and interviews, follows the user's recorded publishing decision instead.
3. **Care**: pages that touch health, law, money, or safety say what they cannot replace and do not push readers into risky decisions.

**Suggestions (reported as minor)**: wording, tone, length, formatting, and how pleasant the page is to read.

## Report a Possible Leak Privately

A public comment that says where a secret or private text is leads readers straight to it. This section covers passwords, tokens, private links, private material about real people, and, in a public repository, internal information. On the GitHub route, the Coordinator copies it into the PR together with the review criteria, because the Reviewer may not have this file.

1. The Reviewer gives the location to the user or the Coordinator directly, without repeating the text, and never writes it in an Issue, a PR, or a commit message. In a private repository, a Reviewer that can write only on GitHub posts `CHANGES REQUESTED` with "one finding needs to be discussed privately" and says nothing more about that finding; the user then asks it for the location outside GitHub. In a public repository even that sentence is a hint: the Reviewer holds the whole result, tells the user in its own session, and the verdict stays `PENDING` until the user decides. Unless the result is held, other findings are reported as usual.
2. If the branch is already on GitHub, stop and tell the user immediately. A later commit does not hide the text.
3. The review result posted on GitHub leaves out the location and the nature of such a finding, even after it is fixed.

## What a Reviewer May See from `DEV`

Normally nothing. In this track a Reviewer working locally may also open the exact files in `<DEV_DIR>/sources/` that the changed pages cite, if the user agrees and those files hold nothing private. `<DEV_DIR>/private/`, including the block list, is not shown to a Reviewer unless the user asks for it.

Do not upload any of these files for a remote Reviewer. Give it the citation and, if needed, a short summary written for that purpose and checked like a page (step 4). Never paste raw notes from `DEV` into an Issue or PR.
