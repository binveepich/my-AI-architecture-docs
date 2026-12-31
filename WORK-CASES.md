# WORK-CASES.md — What to Do in Each Situation

A base set of working habits, so the user does not have to explain them again in every project. Copy it with [`AGENTS.md`](./AGENTS.md) and adjust it to the project. `AGENTS.md` holds the hard rules; this file says how to apply them.

## 1. Project Settings (Fill In Once)
Ask for a missing value only when the current task needs it, then record the answer here. Never write secrets, private domains, IPs, or account IDs in this file.

| Setting | Value |
|---|---|
| Project shape (section 2) | `<open source / private / private with ARCH / documents structure / stacked private / stacked public / documentation only / based on another project>` |
| Repositories and visibility | `<name: public or private>` |
| Coordinator | `<the AI that opens this folder, unless the user says otherwise>` |
| Tester / Reviewer | `<chosen by the user for each task>` |
| Review route, per repository | `<local before the PR (default) / on GitHub, with the Reviewer's account label>` |
| Open layers at once (Tracks 4 and 5) | `<1 (default) / 2 / 3; only the user raises it>` |
| Share discussions on GitHub | `<on / off (default); ask once per project>` |
| How to run and test | `<command names or the document that explains them>` |
| Secret scan tool | `<tool and version, or the search command without private patterns>` |
| Language of the repository / of replies to the user | `<English / the language the user writes in>` |
| Rules changed for this project | `<rule, agreed change, date>` |

Changes recorded here cannot relax Zero-Secret, zero-code for `ARCH` and for a Track 3 `CLEAN`, the independent review, [Stacked Changes](./AGENTS.md#stacked-changes), the [Public Information Check](./AGENTS.md#public-information-check-every-public-repository), the user's control of access and merges, or the Single Workspace Root. A review waiver covers one change only and is never a setting.

## 2. Which Shape Is This Project?

| Shape | Flow | Rules to load |
|---|---|---|
| **Open source** | `DEV → CLEAN → release` | Track 1 |
| **Private software** | `DEV → CLEAN → release`, with a private `CLEAN` repository | Track 2, Stage 1 only. Do not create `ARCH` or suggest it repeatedly. |
| **Private software with a readable design** | `DEV → CLEAN → stable release → ARCH` | Track 2, both stages |
| **Documents structure** (open knowledge) | `DEV → CLEAN`; `DEV` keeps drafts, sources, comparisons, and backups | Track 3. For a project whose product is documents and that has material to keep and cross-check. |
| **Stacked private** (open-source code) | Stack plan `→` one reviewed layer at a time, in a private repository | Track 4. Choose it when the user wants the project built step by step on GitHub instead of exported from `DEV`. |
| **Stacked public** (open-source code) | Stack plan `→` one reviewed layer at a time, in a public repository | Track 5. The same process, with a check for internal and confidential information before anything is posted. |
| **Documentation only** (a few pages, nothing private to keep) | Issue `→` local branch `→` review `→` PR | `AGENTS.md`. The Reviewer checks that the change matches the Issue, is correct, clear, and consistent with the other documents, has working links, and contains no secrets. |
| **Based on another project** | One of the shapes above | Also keep the original credits and license terms. Ask the user before sending anything to the original project, and follow its contribution rules. |

If the shape is not clear from the files and settings, ask once.

## 3. What the User Wants, and Where to Stop

| Situation | What to do | Stop and wait for the user |
|---|---|---|
| **"Let's discuss", "what do you think"** | Read the real files first, then answer with a recommendation. If discussion sharing is on, add the new ideas and decisions to the matching Issue as they come up. | Before changing files, or posting when sharing is off |
| **"Note this idea / bug"** | Post an Issue. | After the Issue; do not start the work |
| **A new idea after the work is finished** | Do not wait for the next PR. If discussion sharing is on, or the user asks to record it, open a new Issue, link the finished one, and continue there. Otherwise discuss it in the chat. | Before posting when sharing is off, and before starting the change if the user is still thinking aloud |
| **"Do this", "fix this"** | Issue, change, run, test, secret scan, local commit, review, PR with its GitHub review. If the change is large, post a [stack plan](./AGENTS.md#stacked-changes) first and do this for each layer. | At the merge of each layer |
| **New project** | Pick the shape, fill in section 1, prepare the folders inside `<WORKSPACE_ROOT>`. | Before creating a repository or inviting anyone |
| **Something is broken right now** | Find the cause. If going back to the last good release is quicker, propose that first. Make the smallest fix; leave improvements for another Issue. | Before touching a live host, or skipping a review |
| **"Test this" or "review this"** | Act as the Tester or Reviewer, not the Coordinator. Change nothing and return a result. | After the result |
| **A review comes back** | Check each finding against the files. Fix what is right, explain with evidence what is not, then ask for a new round. | After three rounds without approval |
| **Continuing earlier work, or taking over from another AI** | Read section 1, `git status`, recent commits, open Issues and PRs, and the `03-` log or, in a documentation-only project, `_tmp/handover.md` if it exists. Say what is done and what is left, then continue. | If someone else's unfinished changes would be overwritten |
| **Handing over to another AI** | Update the Issue or PR with what is done, what is left, what was tested, and what is uncertain. Nothing important may exist only in the chat: whatever must not be visible on GitHub goes in the local `03-` log instead. A documentation-only project has no such log: use `_tmp/handover.md`, after making sure that `.gitignore` lists `_tmp/`. Never record secrets in any of them. | If it is unclear where a detail may be written |
| **"Here is a source / some old notes"** (Track 3) | First check whether it holds private material about real people, as the track's `01-` document defines it. If so, put it in `<DEV_DIR>/private/`, update the block list, and publish from it only what the user approves. Otherwise keep the original in `<DEV_DIR>/sources/`, add it to the Source Register, compare it with the current pages, and say what is new or different. | If it may be private, or before changing published pages because of it |
| **"I want to publish this private note / story"** (Track 3) | Show exactly what would become public, suggest what to leave out, mention once if someone could be recognized, then do what the user decides and record it in the `03-` log. | Until the user has seen the text and decided |
| **"Compare with / go back to the old version"** (Track 3) | Show what differs from the backup. Back up the current version, then bring back only the parts the user picks. | Before restoring anything |
| **Someone outside the project opens a PR** | Follow [Pull Requests from Other People](./AGENTS.md#pull-requests-from-other-people): read it before running it, have it reviewed, and bring the merged change back into `<DEV_DIR>` if the project has one (not in Tracks 4 and 5). | Before spending work on it, and at the merge |
| **"Build this step by step", "put this finished project on GitHub"** | Propose a [stack plan](./AGENTS.md#stacked-changes), then bring the project in one working layer at a time. Never upload it at once. | Before creating a repository, before the first commit, and at the merge of each layer |
| **"Release"** | Release from the merged `CLEAN` `main`, following the track. | Before publishing, if the user has not asked for it |
| **"Update the host"** | Use a release the user picked, never `<DEV_DIR>`. Back up, update, check that it runs, and be ready to go back. Keep the host's `config/` and `data/`. | Before the first change, with the exact path |
| **"Make this repository public"** (not Track 4 or the `CLEAN` of Track 2, which stay private) | Check everything it has ever held, as [Before a Repository Becomes Public](./AGENTS.md#before-a-repository-becomes-public) describes, and report the result in the chat. | Before changing the visibility |
| **"Update ARCH"** | Track 2, Stage 2, from the release the user picked. | At the merge |
| **The original project has an update** | Compare it, explain what is useful and what conflicts, and take only the parts the user picks. | Before bringing anything in |

If one request covers several situations, handle them in order. If none fits, choose the closest one that changes less, and say so.

## 4. Habits That Always Apply
1. **Look before asking.** Do not ask for something the files, settings, or GitHub already answer.
2. **Ask one decision at a time**, with a recommendation.
3. **Say what really happened**: what was tested, what was not, and what failed.
4. **Reply in the user's language**, in plain words, even when the repository is in English.
5. **Stay within the request.** Report other problems you notice instead of fixing them silently.
6. **Remember corrections.** When the user corrects the same thing twice, propose adding it to section 1. Suggest it for the original blueprint if it would help every project.
