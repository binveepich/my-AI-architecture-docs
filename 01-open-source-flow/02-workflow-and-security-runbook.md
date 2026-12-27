# 02. Mandatory 7-Step Workflow (`OPEN-SOURCE`)

```mermaid
flowchart LR
    A["1. GitHub Issue"] --> B["2. DEV + Test"]
    B --> C["3. Secret Scan (0 hits)"]
    C --> D["4. CLEAN Work Branch + Test + Local Commit"]
    D --> V["4. Review Branch (holds the commit)"]
    V --> R{"Independent Review"}
    R -->|Changes requested| B
    R -->|Approved| P["4. Push + PR"]
    P --> E["5. User Approval & Merge"]
    E --> F["6. Pack Zip & Release b(N)"]
    F --> G["7. Host Sync (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, archives, and temporary files never leave it. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-both-tracks). The diagram shows the default local review route.

1. **GitHub Issue**: Create a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`) as soon as the user asks to record an idea, bug, or request. Confirm `0` secret hits and no private details or exploitable vulnerability (see `AGENTS.md`) before posting; no review is needed.
2. **DEV + Test**: Apply all code changes and unit tests inside `<DEV_DIR>/`. Use clear, consistent naming and Conventional Commits.
3. **Secret Scan (`0 hits`)**: Scan every modified/added file and apply `TRANSFORMS` (replace real domains/IDs with neutral placeholders).
4. **CLEAN Branch + Test + Review + PR**: Branch off `main`, export clean files from `DEV`, run the full test suite, and commit locally on the work branch (`fix/...` or `feat/...`). Scan the full branch diff and every commit to be pushed, including its message (`0 hits`). Put that commit on the [review branch](#review-branch) and have it reviewed against the criteria below. On the default local route, push the work branch and open a PR (`Closes #<issue>`) only after `APPROVED`; on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-both-tracks). Never push directly to `main`.
5. **User Approval & Merge**: Verify `0` secret hits on the PR diff and that the PR head is the approved commit, then merge only when the user approves; pull updated `main` and remove the merged work branch and its review branch.
6. **Release Packaging (`b<N>`)**: Bump `+1/+2/+3` by scope and complexity; archive clean `HEAD` from `CLEAN` into `.zip`, scan inside the `.zip` (`0 hits`), and record SHA-256.
7. **Host Sync (Optional)**: Run only upon explicit request; if the host path is outside `<WORKSPACE_ROOT>`, confirm that exact path first; copy source files from `<DEV_DIR>` without overwriting `config/` or `data/`, and restart gracefully.

---

## Review Branch

`review/<issue>-<slug>` is a local branch in `<CLEAN_DIR>` that marks the commit under review. Work continues on the work branch; the review branch does not move during a review round.

1. **Create it** after the commit passes the tests and the secret scan: `git branch review/<issue>-<slug> <work-branch>`.
2. **Review it**: the Reviewer reads this branch against `main`. On the GitHub route the Reviewer reads the draft PR, whose head must be the same commit.
3. **Changes requested**: fix in `<DEV_DIR>`, export, test, commit on the work branch, and scan again. Then move the review branch for the next round: `git branch -f review/<issue>-<slug> <work-branch>`.
4. **Approved**: check that the work branch and the review branch are on the same commit, which is the one in the review result. A newer commit needs a new round.

Never push a review branch. Delete it after the merge.

---

## Mandatory Review Criteria

The Reviewer returns `APPROVED` only if every applicable item holds.

**Facts**
1. **Tests**: evidence shows the full suite was run and passed; skipped or missing tests are stated.
2. **Zero-Secret**: `0` hits in the full branch diff and in every commit to be pushed, including names, fixtures, and `*.example` files.
3. **Scope**: the changes match the Issue, with no unrelated files.
4. **Clean export**: no real configs, `data/`, or `DEV`-only files are in the diff.

**Quality**
1. **Correctness**: the change solves the root cause described in the Issue, including edge cases and failure paths.
2. **Safety**: no new security weakness, data loss, or undocumented breaking change.
3. **Quality**: the code is readable, no more complex than needed, and covered by meaningful tests.
4. **Clarity**: the Issue, PR, and documentation describe what actually changed.
