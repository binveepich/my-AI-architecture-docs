# 02. Mandatory 7-Step Workflow (`OPEN-SOURCE`)

```mermaid
flowchart LR
    A["1. DEV + Test"] --> B["2. Secret Scan (0 hits)"]
    B --> C["3. GitHub Issue"]
    C --> D["4. CLEAN Branch + Test + PR"]
    D --> E["5. Scan PR Diff & Merge"]
    E --> F["6. Pack Zip & Release b<N>"]
    F --> G["7. Host Sync (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, archives, and temporary files never leave it.

1. **DEV + Test**: Apply all code changes and unit tests inside `<DEV_DIR>/`. Use clear, consistent naming and Conventional Commits.
2. **Secret Scan (`0 hits`)**: Scan every modified/added file and apply `TRANSFORMS` (replace real domains/IDs with neutral placeholders).
3. **GitHub Issue**: Create a 3-part Issue (`Description`, `Expected Outcome`, `Verification Checklist`).
4. **CLEAN Branch + Test + PR**: Branch off `main`, export clean files from `DEV`, run the full test suite, push, and open a PR (`Closes #<issue>`). Never push directly to `main`.
5. **PR Diff Scan & Merge**: Verify `0` secret hits on the PR diff before merging; pull updated `main` and remove the merged branch.
6. **Release Packaging (`b<N>`)**: Bump `+1/+2/+3` by scope and complexity; archive clean `HEAD` from `CLEAN` into `.zip`, scan inside the `.zip` (`0 hits`), and record SHA-256.
7. **Host Sync (Optional)**: Run only upon explicit request; if the host path is outside `<WORKSPACE_ROOT>`, confirm that exact path first; copy source files from `<DEV_DIR>` without overwriting `config/` or `data/`, and restart gracefully.
