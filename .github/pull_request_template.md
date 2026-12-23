## Summary
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE` | `[ ] Track 2: PURE-ARCHITECTURE`
- Brief description of what changed and why.
- Key design notes or boundary considerations for reviewers.

## Cleanliness & Security Boundary Check
- [ ] **Zero-Secret**: `0` tokens, API keys, webhooks, passwords, real IDs, internal IPs, or real domains
- [ ] **If Track 1 (`OPEN-SOURCE`)**: Secret scan passed on modified/added files and PR diff (`0 hits`)
- [ ] **If Track 2 (`PURE-ARCHITECTURE`)**: `0` code files, `0` hidden execution surfaces (no `!script`, no dynamic PlantUML preprocessor, no `org-babel`/`Typst`/`MDX`, no `package.json`/emitters), `0` operational launch instructions
- Changed files:
  - `path/to/file`

## Verification / Review
- `<DEV_DIR>` / `<CLEAN_DIR>` / `<ARCH_DOCS_DIR>`: `<verification result>`

## Closing Issue
Closes #<issue_number>
