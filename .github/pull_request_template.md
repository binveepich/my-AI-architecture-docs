## Summary
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE` | `[ ] Track 2: CLEAN` | `[ ] Track 2: ARCH`
- Brief description of what changed and why.
- Key design notes or boundary considerations for reviewers.

## Cleanliness & Security Boundary Check
- [ ] **Single Workspace Root**: nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Zero-Secret**: `0` tokens, API keys, webhooks, passwords, real IDs, internal IPs, or real domains
- [ ] **If Track 1 or Track 2 `CLEAN`**: Secret scan passed on modified/added files and PR diff (`0 hits`)
- [ ] **If Track 2 `ARCH`**: Describes stable `CLEAN` release `<b<N>>`, picked by the user, with no `CLEAN` code or private links
- [ ] **If Track 2 `ARCH`**: `0` code files, `0` hidden execution surfaces (no `!script`, no dynamic PlantUML preprocessor, no `org-babel`/`Typst`/`MDX`, no `package.json`/emitters), `0` operational launch instructions
- [ ] **If Track 2 `ARCH`**: Tree mirrors that release with no added number prefixes, each folder `README.md` explains how the folder works, and the Readability Check passes
- Changed files:
  - `path/to/file`

## Verification
- `<DEV_DIR>` / `<CLEAN_DIR>` / `<ARCH_DIR>`: `<verification result>`

## Independent Review
- **Coordinator**: `<AI / session>`
- **Tester (optional)**: `<not requested | AI: result>`
- **Reviewer**: `<AI or person / session>`
- **Verdict**: `<PENDING (draft PR on the GitHub route) | APPROVED | WAIVED BY USER>`
- **Reviewed commit**: `<SHA>`
- **Second review (optional)**: `<not requested | name: verdict>`
- **Findings resolved**: `<none | summary>`
- [ ] The Reviewer is not the Coordinator and started without the Coordinator's conversation
- [ ] The PR head is the reviewed commit; any later commit was reviewed again before it was pushed or, on the GitHub review route, before the merge

## Closing Issue
Closes #<issue_number>
