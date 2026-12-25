# 02. Mandatory 7-Step Workflow (`OPEN-SOURCE`)

```mermaid
flowchart LR
    A["1. DEV + Test"] --> B["2. Secret Scan (0 hits)"]
    B --> G1{"Review Gate 1"}
    G1 -->|Approved| C["3. GitHub Issue"]
    G1 -->|Changes requested| A
    C --> D["4. CLEAN Branch + Test + Local Commit"]
    D --> G2{"Review Gate 2"}
    G2 -->|Approved| P["4. Push + PR"]
    G2 -->|Changes requested| A
    P --> E["5. Scan PR Diff & Merge"]
    E --> F["6. Pack Zip & Release b<N>"]
    F --> G["7. Host Sync (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, archives, and temporary files never leave it. Both review gates follow [`AGENTS.md`](../AGENTS.md#independent-review-both-tracks).

1. **DEV + Test**: Apply all code changes and unit tests inside `<DEV_DIR>/`. Use clear, consistent naming and Conventional Commits.
2. **Secret Scan (`0 hits`)**: Scan every modified/added file and apply `TRANSFORMS` (replace real domains/IDs with neutral placeholders).
3. **Review Gate 1 + GitHub Issue**: Draft a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`), have it reviewed with the change summary and test evidence, and create it only after `PASS` and `APPROVED`.
4. **CLEAN Branch + Test + Review Gate 2 + PR**: Branch off `main`, export clean files from `DEV`, run the full test suite, and commit locally. Scan the full branch diff (`0 hits`) and have it reviewed. Only after `PASS` and `APPROVED`, push and open a PR (`Closes #<issue>`). Never push directly to `main`.
5. **PR Diff Scan & Merge**: Verify `0` secret hits on the PR diff and that the PR head is the commit approved at Gate 2 before merging; pull updated `main` and remove the merged branch.
6. **Release Packaging (`b<N>`)**: Bump `+1/+2/+3` by scope and complexity; archive clean `HEAD` from `CLEAN` into `.zip`, scan inside the `.zip` (`0 hits`), and record SHA-256.
7. **Host Sync (Optional)**: Run only upon explicit request; if the host path is outside `<WORKSPACE_ROOT>`, confirm that exact path first; copy source files from `<DEV_DIR>` without overwriting `config/` or `data/`, and restart gracefully.

---

## Mandatory Review Criteria (Gates 1 and 2)

**Checker** (`PASS` only if every applicable item holds):
1. **Tests**: evidence shows the full suite was run and passed; skipped or missing tests are stated.
2. **Zero-Secret**: `0` hits in the review package, including names, fixtures, and `*.example` files.
3. **Scope**: the changes match the Issue, with no unrelated files.
4. **Clean export (Gate 2)**: no real configs, `data/`, or `DEV`-only files are in the diff.

**Reviewer** (`APPROVED` only if every applicable item holds):
1. **Correctness**: the change solves the root cause described in the Issue, including edge cases and failure paths.
2. **Safety**: no new security weakness, data loss, or undocumented breaking change.
3. **Quality**: the code is readable, no more complex than needed, and covered by meaningful tests.
4. **Clarity**: the Issue, PR, and documentation describe what actually changed.
