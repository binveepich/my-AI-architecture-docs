# 02. Stacked Workflow (`STACKED-PUBLIC`)

```mermaid
flowchart LR
    A["1. Stack Plan (first Issue)"] --> B["2. Layer Issue + Branch"]
    B --> C["3. Build + Test"]
    C --> D["4. Secret Scan + Local Commit"]
    D --> R{"5. Independent Review"}
    R -->|Changes requested| C
    R -->|Approved| P["6. Push + PR + GitHub Review"]
    P --> M["7. User Approval & Merge"]
    M -->|Next layer| B
    M --> G["8. Release b(N) (on request)"]
```

Every step runs inside `<WORKSPACE_ROOT>`. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). The diagram shows the default local review route.

1. **Stack Plan**: post the plan described below as an Issue, after confirming `0` secret hits and passing the [Public Information Check](#public-information-check). That check comes before every later post too. A new repository starts with it; a new system or large change in an existing repository gets its own. A change that fits in one layer goes straight to step 2.
2. **Layer Issue + Branch**: when work on a layer starts, open its 3-part Issue and link the stack plan. Branch off the updated `main` (`feat/...`, `fix/...`).
3. **Build + Test**: write only this layer in `<CLEAN_DIR>`, with its tests and documentation. Run the full test suite on exactly this state.
4. **Secret Scan + Local Commit**: use Conventional Commits; a layer may have several commits. Run `git status --ignored` to make sure `.gitignore` hides no file the project needs. Scan the full branch diff and every commit to be pushed, including its message (`0 hits`), and report it as [`AGENTS.md`](../AGENTS.md#secret-scan-all-tracks) requires. Then run the Public Information Check on the same content, the branch name, and the PR text.
5. **Independent Review**: the Reviewer judges the commit against the criteria below. Fix findings and repeat.
6. **Push + PR**: on the default local route, push and open a PR (`Closes #<issue>`) only after `APPROVED`, then [submit the review result as a GitHub review](../AGENTS.md#submit-the-result-as-a-github-review); on the GitHub route, follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-all-tracks). The PR says which layer it is and what comes next.
7. **User Approval & Merge**: confirm that the PR head is the approved commit and that the PR lists the GitHub review of that commit (or records `WAIVED BY USER`), then merge only when the user approves. Confirm that the layer's Issue is closed, tick the layer in the stack plan, update `main`, and delete the merged branch. Then return to step 2.
8. **Release `b<N>` (on request)**: release only from a merged `main` that works. Bump `+1/+2/+3` by scope and complexity, archive `CLEAN` `HEAD` into `.zip`, scan inside it (`0 hits`), and record its SHA-256.

An urgent fix does not wait for the stack: it is its own layer, branched from `main`, with the usual Issue, review, and PR.

**Host Sync (Optional)**: run only upon explicit request, and only from a release that the user picked. Confirm the exact host path and the backup location first if either is outside `<WORKSPACE_ROOT>`. Back up the current version with its `config/` and `data/`, and never put that backup in a repository. Copy the release files without overwriting `config/` or `data/`, restart gracefully, and check that it runs. If it does not, put the previous program files back, and ask the user before restoring `config/` or `data/`.

---

## The Stack Plan

One Issue with a short goal and a checklist of layers in order, one line each. Start with the smallest base that works, then the core, then one feature at a time.

- **What one layer is**: one purpose, small enough to read carefully in one sitting, and `main` works after its merge.
- **When to split**: more than about 400 changed lines, not counting generated files, is a sign to split. If a layer stays larger, the PR says why.
- **When not to split**: pieces that mean nothing alone belong together.
- **When the plan changes**: update the Issue and say why. Detail the next layers; later ones may stay rough.
- **When it is finished**: after the last layer is merged, close the stack plan Issue. A later large change gets a new plan.

## Bringing In an Existing Project

1. Keep the existing code in `<DEV_DIR>` and split it into layers that each work. Copy only the current layer into `<CLEAN_DIR>`, with private values replaced by neutral placeholders. For anything already merged, `main` is the source of truth: combine the new layer with the current `CLEAN` files, and never copy an older `DEV` file over them.
2. Say in the stack plan that the code already existed. Do not present old work as newly written.
3. If a part cannot be split without breaking, explain why and let the user decide. It still needs its Issue, review, and PR.
4. If the repository already has a history, leave it as it is and start with the next change.

## Several Open Layers

The default is one. If waiting blocks the work, the user may allow two or at most three; record the limit in `WORK-CASES.md`.

1. **Branch** from the layer below. For this layer, read `main` as "the branch of the layer below" wherever a rule names the base of a branch, diff, or PR.
2. **Push** (local route) only after this layer and every layer below it are `APPROVED`. The PR text names the PR below it.
3. **Merge from the bottom up** with a **merge commit**, each with the user's approval. Before deleting the merged branch, set the base of the next PR to `main` and check that its head commit and diff are unchanged; if so, its approval still holds. Never merge a PR into another layer's branch.
4. **If a lower layer changes**, merge it into each layer above and test again. Those layers have new commits, so each needs a new approval. A squash or rebase merge below has the same effect, because the layers above must be rebuilt.

## Public Information Check

Run it before **every** post on GitHub: an Issue, comment, commit, branch, PR, review result, release, or edit of any of them. The secret scan finds keys and passwords; this check protects what a scanner cannot recognize. Open source means that the code in the layer is public, not everything behind it.

**What stays inside**

| Kind | Examples |
|---|---|
| Secrets and access | keys, passwords, tokens, real configs, share links |
| Infrastructure | internal hosts, IPs, private domains, server layout, computer and user names, local paths |
| People | real names, email addresses, accounts, customers, and private conversations, unless that person's public credit is intended |
| Plans and business | unannounced features, prices, deals, confidential business reasons, private disagreements |
| Other work | names or details of private projects and repositories, `<DEV_DIR>` content that is not part of the reviewed layer, notes from the `03-` log |
| Weaknesses | an exploitable vulnerability that is not fixed yet |

The technical reason for a layer is not internal: it belongs in the post, so that visitors understand the step.

**Where it hides**: code comments, test data, example configs, logs and error messages, screenshots, file metadata, branch and file names, commit messages, the author name and email of a commit, and generated files.

**How to check**
1. Write the post from what a visitor needs. Do not copy it from the chat, a log, or internal notes and then remove parts.
2. Read the exact final text, images, and attachments as a stranger would. Ask what someone could learn from it, also in combination with earlier posts.
3. Keep the message true: leave an internal detail out or describe it in general terms, and never replace it with something false. If the post makes no sense without it, ask the user before posting.
4. Before the first commit, show the user the author name and email that Git would publish, and suggest GitHub's no-reply address if the email should stay private. Merges made on GitHub use the account's own setting, so also suggest turning on "Keep my email addresses private" there before the first merge.
5. If anything is in doubt, do not post. Show the user the exact passage in the chat and follow their decision.
6. Report the result with each layer: what was checked, and the number of open doubts (`0` before pushing). Never describe on GitHub what was left out.

A Reviewer who finds internal information tells the user or the Coordinator directly and posts nothing that hints at it. If the content is already on GitHub, follow [If Something Leaks](#if-something-leaks), hold the public review result, and keep the verdict `PENDING` until the user decides. Later review summaries leave that finding out too.

## If Something Leaks

A pushed layer is public, even if it is deleted a minute later. If it exposes a secret or a private detail, stop and tell the user immediately. Do not point to it in an Issue or PR. A secret must be revoked or replaced; act on the history only on the user's decision.

---

## Mandatory Review Criteria

The Reviewer also receives the stack plan and returns `APPROVED` only if every applicable item holds. A part that the plan leaves for a later layer is not a finding; a broken or misleading state in between is.

**The layer**
1. **One purpose**: the changes match the layer's Issue and its place in the plan, with no unrelated files.
2. **Works alone**: `main` runs after this merge without waiting for a later layer.
3. **Reviewable**: the size allows a careful review, or the reason for a larger one is stated and convincing.

**The code**
1. **Tests**: evidence shows the full suite was run and passed on this state; skipped or missing tests are stated.
2. **Zero-Secret**: `0` hits in the full branch diff and in every commit to be pushed, including names, fixtures, and `*.example` files. No real configs or `data/`.
3. **Correct and safe**: it does what the Issue describes, including failure paths, with no new security weakness, data loss, or undocumented breaking change.
4. **Quality**: readable, and no more complex than this layer needs.
5. **Clarity**: the Issue, PR, and documentation describe what actually changed, and say honestly when code already existed.

**The public repository**
1. **Readable by a stranger**: the Issue, PR, and `README.md` make sense without private context, and the `README.md` does not promise what is not there yet.
2. **No internal information**: the Reviewer applies the [Public Information Check](#public-information-check) to the diff, every commit and its message, names, images, and the PR text. Any doubt blocks approval until the user decides.
3. **Safe to publish now**: this layer contains nothing that depends on a later cleanup, and no exploitable weakness is described or left open.
4. **Rights**: reused code and assets allow publication and are credited.
