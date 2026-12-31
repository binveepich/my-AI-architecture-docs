## Summary
- **Applicable track**: `[ ] Track 1: OPEN-SOURCE` | `[ ] Track 2: CLEAN` | `[ ] Track 2: ARCH` | `[ ] Track 3: DOCUMENTS-STRUCTURE` | `[ ] Track 4: STACKED-PRIVATE` | `[ ] Track 5: STACKED-PUBLIC` | `[ ] No track: documentation only`
- **Layer**: `<single layer | layer N of the stack plan in #issue, on top of main or PR #number>`
- Brief description of what changed and why.
- Key design notes or boundary considerations for reviewers.

## Cleanliness & Security Boundary Check
- [ ] **Single Workspace Root**: nothing created, changed, or deleted outside `<WORKSPACE_ROOT>` without explicit approval
- [ ] **Zero-Secret**: `0` tokens, API keys, webhooks, passwords, real IDs, internal IPs, or private domains (public links are allowed)
- **Secret scan**: `<tool and version, or search command without private patterns>` on `<files, diff, commits, messages>`: `<number>` hits
- [ ] **Stacked Changes**: one purpose, small enough to review carefully (or the reason is stated above), and `main` works after the merge
- [ ] **If Track 1 or Track 2 `CLEAN`**: Secret scan passed on modified/added files and PR diff (`0 hits`)
- [ ] **If Track 2 `ARCH`**: Describes stable `CLEAN` release `<b<N>>`, picked by the user, with no `CLEAN` code or private links
- [ ] **If Track 2 `ARCH`**: `0` code files, `0` hidden execution surfaces (no `!script`, no dynamic PlantUML preprocessor, no `org-babel`/`Typst`/`MDX`, no `package.json`/emitters), `0` operational launch instructions
- [ ] **If Track 2 `ARCH`**: Tree mirrors that release (between two layers, the root `README.md` says which parts do not match it yet) with no added number prefixes, each folder `README.md` explains how the folder works, and the Readability Check passes
- [ ] **If Track 3**: Important statements have a real source or are marked as common belief or the author's view; `0` private material about real people that the user has not approved (block-list scan and full read-through); `0` works copied without the right to publish them, drafts, backups, or code files
- [ ] **If the repository is public**: The Public Information Check passed on the files, commits, author name and email, branch name, images, and this text
- [ ] **If Track 5**: Understandable without private context, and nothing depends on a later cleanup
- [ ] **If documentation only**: Correct, clear, consistent with the other documents, and all links work
- Changed files:
  - `path/to/file`

## Verification
- `<DEV_DIR>` / `<CLEAN_DIR>` / `<ARCH_DIR>`: `<verification result>`

## Independent Review
- **Coordinator**: `<AI / session>`
- **Tester (optional)**: `<not requested | AI: result>`
- **Reviewer**: `<AI or person / session>`
- **Verdict**: `<PENDING (GitHub review route only) | APPROVED | WAIVED BY USER>`
- **Reviewed commit**: `<SHA>`
- **Second review (optional)**: `<not requested | name: verdict>`
- **Findings resolved**: `<none | summary>`
- [ ] The Reviewer is not the Coordinator and started without the Coordinator's conversation
- [ ] The PR head is the reviewed commit; any later commit was reviewed again before it was pushed or, on the GitHub review route, before the merge
- [ ] The review result is submitted on this PR as a GitHub review (for example with `gh pr review --comment`), not only written here; tick after submitting, or mark `N/A` if the review was waived

## Closing Issue
Closes #<issue_number>
