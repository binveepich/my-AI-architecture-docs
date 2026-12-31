# 02. Two-Stage Workflow (`PURE-ARCHITECTURE`)

```mermaid
flowchart TB
    subgraph S1["Stage 1: DEV to CLEAN"]
        A["Step 1: Issue in CLEAN"] --> B["Step 2: DEV + Test"]
        B --> C["Step 3: Secret Scan (0 hits)"]
        C --> D["Step 4: CLEAN Branch + Test + Local Commit"]
        D --> R1{"Independent Review"}
        R1 -->|Changes requested| B
        R1 -->|Approved| E["Push + PR + GitHub Review"]
        E --> F["Step 5: User Approval & Merge"]
        F --> G["Step 6: Release b(N)"]
    end
    G --> H{"Step 7: Release stable and picked by the user?"}
    H -->|Not yet| A
    H -->|Yes| I
    subgraph S2["Stage 2: CLEAN to ARCH"]
        I["Step 8: Issue in ARCH"] --> J["Step 9: Write Specs from the Release"]
        J --> K["Step 10: 3-NO Gate"]
        K --> L["Step 11: ARCH Branch + Local Commit"]
        L --> R2{"Independent Review"}
        R2 -->|Changes requested| J
        R2 -->|Approved| M["Push + PR + GitHub Review"]
        M --> N["Step 12: User Approval & Merge"]
    end
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, archives, and temporary files never leave it. Issues, reviews, and merges in **both** repositories follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Each round of these steps carries one layer: a large change is split as [Stacked Changes](../AGENTS.md#stacked-changes) defines. The diagram shows the default local review route.

## Stage 1: `DEV → CLEAN`

1. **Issue in the `CLEAN` repository**: post it as soon as the user asks to record an idea, bug, or request, after confirming `0` secret hits.
2. **DEV + Test**: make and test the change inside `<DEV_DIR>`.
3. **Secret Scan (`0 hits`)**: scan every modified or added file and replace private domains and real IDs with neutral placeholders. Report the result as [`AGENTS.md`](../AGENTS.md#secret-scan-all-tracks) requires. A private repository is not a reason to skip this.
4. **CLEAN Branch + Test + Review + PR**: First make sure `<DEV_DIR>` already contains everything merged into the updated `main`, including [pull requests from other people](../AGENTS.md#pull-requests-from-other-people), so the export does not undo it. Then branch off `main`, export the clean files, run `git status --ignored` to make sure `.gitignore` hides no file the project needs, run the full test suite, and commit locally. Scan the full branch diff and every commit to be pushed, and have the diff reviewed against the `CLEAN` criteria below. On the default local route, push and open a PR (`Closes #<issue>`) only after `APPROVED`, then [submit the review result as a GitHub review](../AGENTS.md#submit-the-result-as-a-github-review); on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).
5. **User Approval & Merge**: confirm `0` secret hits, that the PR head is the approved commit, and that the PR lists the GitHub review of that commit (or records `WAIVED BY USER`), then merge only when the user approves. Update `main` and delete the merged branch.
6. **Release `b<N>`**: bump `+1/+2/+3` by scope and complexity, archive clean `HEAD` from `CLEAN` into `.zip`, scan inside it (`0 hits`), record its SHA-256, and tag the release. Publish it as a GitHub Release when the user asks for it.

**Host Sync (Optional)**: Run only upon explicit request, and only from a release `b<N>` that the user picked, never from `<DEV_DIR>`. Confirm the exact host path and the backup location first if either is outside `<WORKSPACE_ROOT>`. Back up the current version with its `config/` and `data/`, and never put that backup in a repository. Copy the release files without overwriting `config/` or `data/`, restart gracefully, check that it runs, and if it does not, put the previous program files back. Ask the user before restoring `config/` or `data/`, because that can discard newer data. Real values that the release replaced with placeholders belong in the host's `config/`.

## Handoff: Pick a Stable Release

7. **The user picks the release.** Stage 2 starts only when a `CLEAN` release is tagged, has no known blocking bug, and the user says it is stable enough to describe. Not every release needs an `ARCH` update; several may be covered by one. The Coordinator may suggest a release but never starts Stage 2 alone.

`ARCH` is written from the tagged release, not from `<DEV_DIR>` or unreleased commits. This keeps unfinished ideas, real configs, and private notes out of it.

## Stage 2: `CLEAN → ARCH`

8. **Issue in the `ARCH` repository**: name the release to describe and, for an update, summarize what changed since the release `ARCH` describes now. If the work needs several layers, this Issue is the stack plan. People who can read `ARCH` may not have access to `CLEAN`, so do not paste its code or link to it.
9. **Write the specifications**: compare the picked release with the one already described, then update the matching specification files, the folder `README.md` files, and any text that crosses folders. Remove the specifications of deleted units, and update the release named in the root `README.md`. If this takes several layers, describe one folder or connected group at a time. Until the last layer is merged, the root `README.md` says which parts describe the picked release and which are missing or still describe the earlier one, without naming confidential parts. Follow [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) and the formats in [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md).
10. **3-NO Gate**: `0` code files, `0` hidden execution surfaces, and `0` operational runbooks or secrets, as defined in the `ARCH` criteria below.
11. **ARCH Branch + Review + PR**: work on a dedicated branch (`docs/...`, `spec/...`), commit locally, re-run the 3-NO gate on the full branch diff and on every commit to be pushed, and have the diff reviewed against the `ARCH` criteria below. Removing `CLEAN` code or a confidential name in a later commit is not enough, because readers can open the earlier one: rebuild the unpushed branch from `main` without it. If `ARCH` is public, also run the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) on the same content, the branch name, and the PR text. On the default local route, push and open a PR (`Closes #<issue>`) only after `APPROVED`, then [submit the review result as a GitHub review](../AGENTS.md#submit-the-result-as-a-github-review); on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks).
12. **User Approval & Merge**: confirm that `Files changed` still passes the 3-NO gate, that the PR head is the approved commit, and that the PR lists the GitHub review of that commit (or records `WAIVED BY USER`), then merge only when the user approves. Update `main` and delete the merged branch. Record the described release in [`03-audit-log-and-roadmap.md`](./03-audit-log-and-roadmap.md).

If writing the specification reveals a bug in the software, open an Issue in `CLEAN` and fix it through Stage 1. Never describe behavior the release does not have.

---

## Review Criteria for `CLEAN`

The Reviewer may read the `CLEAN` repository but never `<DEV_DIR>`. `APPROVED` requires every applicable item. For a layer of a stack, the Reviewer also receives the stack plan: a part planned for a later layer is not a finding, but a broken or misleading state in between is.

1. **Tests**: evidence shows the full suite was run and passed; skipped or missing tests are stated.
2. **Zero-Secret**: `0` hits in the full branch diff and in every commit to be pushed, including names, fixtures, and `*.example` files.
3. **Scope**: the changes match the Issue, with one purpose and no unrelated files, and the size allows a careful review or the PR says why it is larger.
4. **Clean export**: no real configs, `data/`, or `DEV`-only files are in the diff.
5. **Correctness**: the change solves the root cause described in the Issue, including edge cases and failure paths.
6. **Safety**: no new security weakness, data loss, or undocumented breaking change.
7. **Quality**: the code is readable, no more complex than needed, and covered by meaningful tests.
8. **Clarity**: the Issue, PR, and documentation describe what actually changed.
9. **Rights**: reused code and assets allow this use, fit the license of the project, and are credited.

## Review Criteria for `ARCH`

The Reviewer reads the `ARCH` diff first, as a newcomer would, and only then may compare it with the picked `CLEAN` release. It never reads `<DEV_DIR>`. `APPROVED` requires every applicable item. For a layer of a stack, the Reviewer also receives the stack plan: a part planned for a later layer is not a finding, but a broken or misleading state in between is.

**`3-NO` gate**, across the full branch diff and every commit to be pushed, including its message:

1. **0 code files / programming data**: no source files, scripts, build configs, `Dockerfile`, `Makefile`, `.sql` migrations, images (including `.svg`), or other binaries, and no `CLEAN` code pasted into a document.
2. **0 hidden execution surfaces**: no Mermaid `loose`/`click`, Structurizr `!script`, PlantUML `!function`/`!procedure`/Python blocks, `org-babel`, `Typst`, `MDX`, or remote includes.
3. **0 operational runbooks & 0 secrets**: no launch/deploy commands, live service URLs/endpoints, tokens, keys, IDs, or internal IPs.

**Content**:

1. **Faithful**: the tree and described behavior match the picked release, which the root `README.md` names. Between two layers, the parts that do not match it yet are the ones the `README.md` says. If the Reviewer was not given `CLEAN`, the Coordinator states this comparison in the review material.
2. **Understandable**: the Readability Check in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md#readability-check) passes. Text that only lists folders or files, or could describe any software, is a blocking finding.
3. **Complete enough to rebuild**: a reader could rebuild the changed units without asking the author; intentional gaps are stated.
4. **Consistent**: flows, states, contracts, and data models agree with each other, including failure cases.
5. **Confidential**: nothing in the diff, the commits to be pushed, or their messages reveals a module, detail, or name that the author marked as private. The Coordinator lists intentional omissions in general terms only.
6. **No added number prefixes**: folders and files have no numbering that `CLEAN` does not have.
7. **Scope**: the changes match the Issue, with one purpose and no unrelated files, and the size allows a careful review or the PR says why it is larger.
