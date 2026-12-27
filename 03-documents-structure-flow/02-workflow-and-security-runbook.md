# 02. Mandatory 7-Step Workflow (`DOCUMENTS-STRUCTURE`)

```mermaid
flowchart LR
    A["Step 1: GitHub Issue"] --> B["Step 2: Backup + Write in DEV"]
    B --> C["Step 3: Cross-Check"]
    C --> D["Step 4: Safety Scan (0 hits)"]
    D --> E["Step 5: CLEAN Branch + Local Commit"]
    E --> R{"Independent Review"}
    R -->|Changes requested| B
    R -->|Approved| P["Push + PR"]
    P --> F["Step 6: User Approval & Merge"]
    F --> G["Step 7: Edition b(N) (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). The diagram shows the default local review route.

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

   Record only the number of hits and where they are, never the private text. If the block list is missing or out of date while private material exists, update it and scan again. For a hit that the user has not decided on, ask as described in [Private Material Stays in `DEV` by Default](./01-architecture-and-structure.md#private-material-stays-in-dev-by-default).
5. **`CLEAN` Branch + Review + PR**: branch off `main` (`docs/...`), copy only the finished pages, check links and images, and commit locally. Repeat the whole step 4 scan on every commit to be pushed, its message, the branch name, and the PR text, and have the diff reviewed against the criteria below. On the default local route, push and open a PR (`Closes #<issue>`) only after `APPROVED`; on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Recommend the local route for a project that holds private material, because the GitHub route publishes the branch before anyone has reviewed it. Never push directly to `main`.
6. **User Approval & Merge**: confirm that the PR head is the approved commit, then merge only when the user approves. Update `main` and remove the merged branch.
7. **Edition `b<N>` (Optional)**: when the user wants a fixed version to share or cite, bump `+1/+2/+3` by how much changed, tag it, package `CLEAN` `HEAD`, scan the package (`0 hits`), and record its SHA-256.

If a published page turns out to be wrong, open an Issue and correct it openly. If it exposes a secret, or a real person without the user's approval, stop all other work and tell the user immediately. A later commit does not hide it: propose making the repository private at once, then removing the content from the history, and act only on the user's decision.

---

## Mandatory Review Criteria

The Reviewer returns `APPROVED` only if every applicable item holds.

**Facts**
1. **Sources**: important statements have a real source or are marked as common belief or practice or as the author's view. The Reviewer checks a sample and says which ones. A source it cannot open is reported as not checked, never as confirmed.
2. **Zero-Secret and privacy**: `0` secrets and `0` private material without the user's approval in the diff, in every commit to be pushed, and in the PR text. The Coordinator's block-list result is included as a number only. The Reviewer also reads every changed page for anything that looks like a real person or a real person's story. If something looks private, it asks whether the user approved it, by location and without repeating the text. The finding blocks only until the Coordinator confirms the recorded decision.
3. **Rights**: nothing is copied from published works, such as books, articles, scans, or images, beyond a short, credited quote, unless the license or author allows it. Personal material, such as letters and interviews, follows the user's recorded publishing decision instead.
4. **Clean export**: no unapproved private material, drafts, backups, comparison notes, source files, or runnable code. Links and images work.
5. **Scope**: the changes match the Issue, and anything removed is stated.

**Quality**
1. **Honesty**: a reader can tell source, common belief, and personal view apart, and disagreements are visible.
2. **Clarity**: someone from the intended audience can follow the page and knows where to go next.
3. **Consistency**: terms, spelling, and claims agree with the other pages.
4. **Care**: pages that touch health, law, money, or safety say what they cannot replace and do not push readers into risky decisions.
5. **Voice**: it reads as if written by someone who knows and cares about the subject, not like a generated catalogue.

**What a Reviewer may see from `DEV`**: normally nothing. In this track a Reviewer working locally may also open the exact files in `<DEV_DIR>/sources/` that the changed pages cite, if the user agrees and those files hold nothing private. `<DEV_DIR>/private/`, including the block list, is not shown to a Reviewer unless the user asks for it. Do not upload them for a remote Reviewer; give it the citation and the relevant notes instead.
