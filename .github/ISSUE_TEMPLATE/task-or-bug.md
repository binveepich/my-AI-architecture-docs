---
name: Task / Spec / Bug
about: Standard 3-part Issue template for Track 1 (OPEN-SOURCE), Track 2 (PURE-ARCHITECTURE), Track 3 (DOCUMENTS-STRUCTURE), Track 4 (STACKED-PRIVATE), Track 5 (STACKED-PUBLIC), and documentation-only projects
title: "[docs/fix/feat] "
labels: []
assignees: []
---

## Description
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE (DEV -> CLEAN)` | `[ ] Track 2: CLEAN (DEV -> CLEAN)` | `[ ] Track 2: ARCH (CLEAN release -> ARCH)` | `[ ] Track 3: DOCUMENTS-STRUCTURE (DEV -> CLEAN)` | `[ ] Track 4: STACKED-PRIVATE` | `[ ] Track 5: STACKED-PUBLIC` | `[ ] No track: documentation only`
- Observed bug, feature need, or architecture specification change:
- Root cause / design context:
- Affected scope (docs / modules / contracts):
- For Track 2 `ARCH`, the picked `CLEAN` release:
- Layers: `<single layer | ordered checklist (stack plan) | link to the stack plan>`

## Expected Outcome
- Desired behavior or finalized specification after completion:

## Verification Checklist
- [ ] **Shared**: Nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Shared**: Zero-Secret compliance (no tokens, keys, real IDs, internal IPs, or private domains; public links are allowed)
- [ ] **Shared**: An independent Reviewer approved the commit before the branch was pushed or the PR was opened, or before the merge on the GitHub review route
- [ ] **Shared**: Delivered via dedicated branch + Pull Request (no direct push to `main`), merged only with the user's approval
- [ ] **Shared**: One small layer with one purpose, or a stack plan whose layers each have their own Issue and PR
- [ ] **Shared**: The review result is on the PR as a GitHub review, or the PR records `WAIVED BY USER`
- [ ] **If Track 1 or Track 2 `CLEAN`**: Implemented and tested in `<DEV_DIR>`, secret-scanned (`0 hits`), exported cleanly to a `<CLEAN_DIR>` branch, and re-tested
- [ ] **If Track 2 `ARCH`**: Written from the stable `CLEAN` release picked by the user, which the root `README.md` names
- [ ] **If Track 2 `ARCH`**: Passes the **3-NO** gate (`0` code/script/binary files, `0` hidden execution surfaces, `0` operational runbooks or secrets)
- [ ] **If Track 3**: Backed up before any large change, cross-checked against real sources, free of copied works and `DEV` material, and `0` private material about real people that the user has not approved
- [ ] **If Track 4 or 5**: Each layer is tested, and `main` works after its merge
- [ ] **If the repository is public**: This Issue and every later post pass the Public Information Check (no internal or confidential information)
- [ ] **If documentation only**: Correct, clear, consistent with the other documents, and all links work
- [ ] Updated the corresponding `03-audit-log-and-roadmap.md` (if significant, and if the project has one)
