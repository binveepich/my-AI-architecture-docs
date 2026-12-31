# 02. Mandatory 7-Step Workflow (`OPEN-SOURCE`)

```mermaid
flowchart LR
    A["1. GitHub Issue + Agreed Plan"] --> B["2. DEV + Test"]
    B --> C["3. Secret Scan (0 hits)"]
    C --> D["4. CLEAN Work Branch + Test + Local Commit"]
    D --> V["4. Review Branch (holds the commit)"]
    V --> R{"Review by Another AI or Person"}
    R -->|Changes requested| B
    R -->|Approved| P["4. Push + PR + GitHub Review"]
    P --> E["5. User Approval & Merge"]
    E --> F["6. Pack Zip & Release b(N)"]
    F --> G["7. Host Sync (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, archives, and temporary files never leave it. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Each round of these steps carries one layer: a large change is split as [Stacked Changes](../AGENTS.md#stacked-changes) defines. The diagram shows the default local review route.

1. **GitHub Issue**: Create a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`) as soon as the user asks to record an idea, bug, or request. Confirm `0` secret hits and no private details or exploitable vulnerability (see `AGENTS.md`) before posting; no review is needed. Then settle the [agreed plan](#agreed-plan-and-two-views).
2. **DEV + Test**: Apply all code changes and unit tests inside `<DEV_DIR>/`. Use clear, consistent naming and Conventional Commits.
3. **Secret Scan (`0 hits`)**: Scan every modified/added file and apply `TRANSFORMS` (replace private domains and real IDs with neutral placeholders). Report the result as [`AGENTS.md`](../AGENTS.md#secret-scan-all-tracks) requires.
4. **CLEAN Branch + Test + Review + PR**: First make sure `<DEV_DIR>` already contains everything merged into the updated `main`, including [pull requests from other people](../AGENTS.md#pull-requests-from-other-people), so the export does not undo it. Branch off `main`, export clean files from `DEV`, run `git status --ignored` to make sure `.gitignore` hides no file the project needs, run the full test suite, and commit locally on the work branch (`fix/...` or `feat/...`). Scan the full branch diff and every commit to be pushed, including its message (`0 hits`). In a public repository, also run the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) on the same content, the branch name, and the PR text. Put that commit on the [review branch](#review-branch) and have it reviewed against the criteria below. On the default local route, push the work branch and open a PR (`Closes #<issue>`) only after `APPROVED`, then [submit the review result as a GitHub review](../AGENTS.md#submit-the-result-as-a-github-review); on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). Never push directly to `main`.
5. **User Approval & Merge**: Verify `0` secret hits on the PR diff, that the PR head is the approved commit, and that the PR lists the GitHub review of that commit (or records `WAIVED BY USER`), then merge only when the user approves; pull updated `main` and remove the merged work branch and its review branch.
6. **Release Packaging (`b<N>`)**: Bump `+1/+2/+3` by scope and complexity; archive clean `HEAD` from `CLEAN` into `.zip`, scan inside the `.zip` (`0 hits`), record its SHA-256, and tag the release. Publish it as a GitHub Release when the user asks for it.
7. **Host Sync (Optional)**: Run only upon explicit request, and only from a release `b<N>` that the user picked, never from `<DEV_DIR>`. Confirm the exact host path and the backup location first if either is outside `<WORKSPACE_ROOT>`. Back up the current version with its `config/` and `data/`, and never put that backup in a repository. Copy the release files without overwriting `config/` or `data/`, restart gracefully, check that it runs, and if it does not, put the previous program files back. Ask the user before restoring `config/` or `data/`, because that can discard newer data. Real values that the release replaced with placeholders belong in the host's `config/`.

---

## Review Branch

`review/<issue>-<slug>` is a local branch in `<CLEAN_DIR>` that marks the commit under review. Work continues on the work branch; the review branch does not move during a review round.

1. **Create it** after the commit passes the tests and the secret scan: `git branch review/<issue>-<slug> <work-branch>`.
2. **Review it**: the Reviewer reads `git diff main...review/<issue>-<slug>` (three dots, so newer changes on `main` do not appear). To run the code, use a separate copy in `_tmp/` with a detached checkout, because Git cannot move a branch that is checked out in a worktree. On the GitHub route the Reviewer reads the draft PR, whose head must be the same commit.
3. **Changes requested**: fix in `<DEV_DIR>`, export, test, commit on the work branch, and scan again. Then move the review branch for the next round: `git branch -f review/<issue>-<slug> <work-branch>`.
4. **Approved**: check that the work branch and the review branch are on the same commit, which is the one in the review result. A newer commit needs a new round.

Never push a review branch. After the merge, confirm that the PR is merged and its head was the approved commit, then delete the work branch and the review branch. After a squash or rebase merge, `git branch -d` may refuse; use `git branch -D` once that is confirmed.

---

## Agreed Plan and Two Views

1. **Agreed plan**: the Reviewer judges the change against the Issue and this plan.
   - **Clear request** ("do this", "fix this"): the posted Issue is the plan. Do not stop for another confirmation unless something is unclear.
   - **Discussed first**: when asking the user to confirm the plan, say that it will be posted to the Issue. Post it once they agree, following the *Check the Issue before posting* rule in [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). If they do not want it posted, keep it local and give it to the Reviewer with the diff.
2. **The review**: another AI or a person reviews on its own judgment, writes the final result, and that result goes on the PR. What the user tells the Reviewer about their wishes counts too; the result states any new decision.
3. **The Coordinator reviews too**: while the Reviewer works, the Coordinator re-reads the full diff and forms its own findings. When the user discusses the review with it, it gives its own judgment: it checks each finding against the files, agrees or disagrees with reasons, and does not simply repeat the Reviewer or agree with the user. Its view is not an approval and never replaces the Reviewer's.

---

## Mandatory Review Criteria

The Reviewer returns `APPROVED` only if every applicable item holds. For a layer of a stack, the Reviewer also receives the stack plan: a part planned for a later layer is not a finding, but a broken or misleading state in between is.

**Intent**: the change does what the user asked for in the Issue and the agreed plan; any difference is stated.

**Facts**
1. **Tests**: evidence shows the full suite was run and passed; skipped or missing tests are stated.
2. **Zero-Secret**: `0` hits in the full branch diff and in every commit to be pushed, including names, fixtures, and `*.example` files. In a public repository, the [Public Information Check](../AGENTS.md#public-information-check-every-public-repository) passes too; any doubt blocks approval until the user decides.
3. **Scope**: the changes match the Issue, with one purpose and no unrelated files, and the size allows a careful review or the PR says why it is larger.
4. **Clean export**: no real configs, `data/`, or `DEV`-only files are in the diff.

**Quality**
1. **Correctness**: the change solves the root cause described in the Issue, including edge cases and failure paths.
2. **Safety**: no new security weakness, data loss, or undocumented breaking change.
3. **Quality**: the code is readable, no more complex than needed, and covered by meaningful tests.
4. **Clarity**: the Issue, PR, and documentation describe what actually changed.
5. **Rights**: reused code and assets allow this use, fit the license of the project, and are credited.
