---
name: Task / Spec / Bug
about: Standard 3-part Issue template for Track 1 (OPEN-SOURCE), Track 2 (PURE-ARCHITECTURE), and Track 3 (DOCUMENTS-STRUCTURE)
title: "[docs/fix/feat] "
labels: []
assignees: []
---

## Description
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE (DEV -> CLEAN)` | `[ ] Track 2: CLEAN (DEV -> CLEAN)` | `[ ] Track 2: ARCH (CLEAN release -> ARCH)` | `[ ] Track 3: DOCUMENTS-STRUCTURE (DEV -> CLEAN)`
- Observed bug, feature need, or architecture specification change:
- Root cause / design context:
- Affected scope (docs / modules / contracts):
- For Track 2 `ARCH`, the picked `CLEAN` release:

## Expected Outcome
- Desired behavior or finalized specification after completion:

## Verification Checklist
- [ ] **Shared**: Nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Shared**: Zero-Secret compliance (no tokens, keys, real IDs, internal IPs, or real domains; public source links are allowed in Track 3)
- [ ] **Shared**: An independent Reviewer approved the commit before the branch was pushed or the PR was opened, or before the merge on the GitHub review route
- [ ] **Shared**: Delivered via dedicated branch + Pull Request (no direct push to `main`), merged only with the user's approval
- [ ] **If Track 1 or Track 2 `CLEAN`**: Implemented and tested in `<DEV_DIR>`, secret-scanned (`0 hits`), exported cleanly to a `<CLEAN_DIR>` branch, and re-tested
- [ ] **If Track 2 `ARCH`**: Written from the stable `CLEAN` release picked by the user, which the root `README.md` names
- [ ] **If Track 2 `ARCH`**: Passes the **3-NO** gate (`0` code/script/binary files, `0` hidden execution surfaces, `0` operational runbooks or secrets)
- [ ] **If Track 3**: Backed up before any large change, cross-checked against real sources, free of copied works and `DEV` material, and `0` private material about real people that the user has not approved
- [ ] Updated the corresponding `03-audit-log-and-roadmap.md` (if significant)
