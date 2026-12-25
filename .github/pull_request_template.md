## Summary
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE` | `[ ] Track 2: PURE-ARCHITECTURE`
- Brief description of what changed and why.
- Key design notes or boundary considerations for reviewers.

## Cleanliness & Security Boundary Check
- [ ] **Single Workspace Root**: nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Zero-Secret**: `0` tokens, API keys, webhooks, passwords, real IDs, internal IPs, or real domains
- [ ] **If Track 1 (`OPEN-SOURCE`)**: Secret scan passed on modified/added files and PR diff (`0 hits`)
- [ ] **If Track 2 (`PURE-ARCHITECTURE`)**: `0` code files, `0` hidden execution surfaces (no `!script`, no dynamic PlantUML preprocessor, no `org-babel`/`Typst`/`MDX`, no `package.json`/emitters), `0` operational launch instructions
- [ ] **If Track 2 (`PURE-ARCHITECTURE`)**: Tree mirrors the real software modules, with no numbered folders or files, and every module is reachable from the root `README.md`
- Changed files:
  - `path/to/file`

## Verification
- `<DEV_DIR>` / `<CLEAN_DIR>` / `<ARCH_DOCS_DIR>`: `<verification result>`

## Independent Review (Gate 2)
- **Worker**: `<name>`
- **Checker**: `<name>`: `<PASS>`
- **Reviewer**: `<name>`: `<APPROVED | WAIVED BY USER>`
- **Approved commit**: `<SHA>`
- **Findings resolved**: `<none | summary>`
- [ ] The Checker and Reviewer are not the Worker
- [ ] The PR head is the approved commit; any later commit was reviewed again before it was pushed

## Closing Issue
Closes #<issue_number>
