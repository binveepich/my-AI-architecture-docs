---
name: Task / Spec / Bug (Two-Track)
about: Standard 3-part Issue template for both Track 1 (OPEN-SOURCE) and Track 2 (PURE-ARCHITECTURE)
title: "[docs/fix/feat] "
labels: []
assignees: []
---

## Description
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE (DEV -> CLEAN)` | `[ ] Track 2: PURE-ARCHITECTURE (DEV -> ARCH-DOCS)`
- Observed bug, feature need, or architecture specification change:
- Root cause / design context:
- Affected scope (docs / modules / contracts):

## Expected Outcome
- Desired behavior or finalized specification after completion:

## Verification Checklist
- [ ] **Shared**: Nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Shared**: Zero-Secret compliance (no tokens, keys, real IDs, internal IPs, or real domains)
- [ ] **Shared**: Review Gate 1 passed on this Issue draft before it was created (Checker `<name>`: `PASS`, Reviewer `<name>`: `APPROVED`)
- [ ] **Shared**: Review Gate 2 passed on the local commit before the branch was pushed or the PR was opened
- [ ] **Shared**: Delivered via dedicated branch + Pull Request (no direct push to `main`)
- [ ] **If Track 1 (`OPEN-SOURCE`)**: Implemented and tested in `<DEV_DIR>`, secret-scanned (`0 hits`), exported cleanly to a `<CLEAN_DIR>` branch, and re-tested
- [ ] **If Track 2 (`PURE-ARCHITECTURE`)**: Passes the **3-NO** gate (`0` code/script/binary files, `0` secrets, `0` operational runbooks/launch commands)
- [ ] Updated the corresponding `03-audit-log-and-roadmap.md` (if significant)
