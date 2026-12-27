# 01. Workspace and Content Structure (`DOCUMENTS-STRUCTURE`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `DOCUMENTS-STRUCTURE` (`DEV → CLEAN`)
- **Subject and Limits**: `<what it covers, and what it leaves out>`
- **Readers**: `<newcomers / people who work with the subject / researchers>`
- **Language of the Content**: `<chosen by the user>`
- **`CLEAN` Repository**: `<name>`, `<public | private, chosen by the user>`
- **License**: `<chosen by the user>`

## Workspace Topology (`<PROJECT_NAME>-AIO/`)

`<PROJECT_NAME>-AIO/` is the `<WORKSPACE_ROOT>`. **Every folder of this project is inside it**; add subfolders as needed, but never create one beside it or at the drive root.

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md / WORK-CASES.md
├── 03-documents-structure-flow/ <- This track's rules and project documents (SKILL.md, 01- to 03-; local)
├── <DEV_DIR>/                   <- The workshop (never on GitHub)
│   ├── private/                 <- Personal notes and details of real people: the user decides, see below
│   ├── drafts/                  <- Pages being written, in the same layout as CLEAN
│   ├── sources/                 <- Originals: books, scans, articles, interviews, old notes
│   ├── compare/                 <- Side-by-side notes: source against source, new version against old
│   └── backup/                  <- Dated copies, never edited
├── <CLEAN_DIR>/                 <- The published version, linked to GitHub
├── releases/                    <- Packaged editions (optional)
└── _tmp/                        <- Temporary files and scan output (never published)
```

Create a folder only when there is something to put in it.

## What `DEV` May Hold

`DEV` is allowed to be messy and repetitive. That is what makes it possible to go back and compare.

- **`sources/`** keeps the original untouched. Work on a copy in `drafts/`. Record where each source came from in the Source Register in [`03-audit-log-and-roadmap.md`](./03-audit-log-and-roadmap.md).
- **`compare/`** records where sources disagree, what an old version said that a new one does not, and why one version was chosen.
- **`backup/`** holds one folder per copy, named `<YYYY-MM-DD>-<reason>/`. If the name is taken, add `-2`, `-3`, and so on. Never overwrite or edit a backup. To restore one, compare it with the current version first, back up the current version, then bring back only what is needed.

Backups stay inside `<WORKSPACE_ROOT>`, so they do not protect against losing the disk. A copy elsewhere is the user's decision.

Being allowed in `DEV` does not make something allowed in `CLEAN`. Even in `DEV`, never store passwords or tokens.

## Private Material Stays in `DEV` by Default

A documents project may hold private material about real people, such as personal notes, interviews, letters, or case records. **An AI never publishes any of it on its own. The user decides what may be published**, and the AI then helps to do it.

**General knowledge is never blocked.** Facts, concepts, methods, history, and the author's own views are what the project is for. They follow the normal workflow and need no special approval.

**What counts as private**: names, nicknames, contact details, birth details, faces, handwriting, and voices of real people; what a real person told, asked, or went through; and anything the user calls private. Authors credited for published works and figures known from history are not private because of that. If it is unclear, ask instead of refusing.

1. **Store it apart.** Private material goes into `<DEV_DIR>/private/`, and its backups into `<DEV_DIR>/private/backup/`.
2. **Do not copy from it unasked.** Without the user's approval, nothing from `private/` goes into a draft, and examples are invented.
3. **Keep a block list.** `<DEV_DIR>/private/block-list.txt` holds names, nicknames, and other identifying details, with spelling variants and forms without accents. Update it when private material arrives.
4. **A hit is a question, not a refusal.** Pause that page, tell the user the file and line, and ask. Other work continues.
5. **Open it only when the user's task needs it.** Do not repeat its details in Issues, PRs, commits, logs, or handover notes, and do not pass it to another AI or an online tool unless the user asks for that.

**When the user wants to publish something private:**

1. Show exactly what would become public, and suggest the lightest protection that keeps its meaning, such as leaving out the name or the date.
2. Say once, in plain words, if a real person could be recognized or has not agreed. Do not lecture or ask again.
3. Follow the user's decision. It must be given directly in the Coordinator's session and covers only the content that was shown.
4. Record it in the Publishing Decisions table in [`03-audit-log-and-roadmap.md`](./03-audit-log-and-roadmap.md) without private details, so the same question is not asked twice.

Passwords, tokens, and other secrets are different: they are never published.

An AI that opens private files sends their content to the service it runs on. Tell the user this once, before opening them for the first time.

## What `CLEAN` Holds

- Finished pages, and images, tables, or diagrams the project has the right to publish.
- A root `README.md`: what the subject is, who it is for, where to start, and how far to trust it.
- `.github/`, `.gitignore`, and the `LICENSE` the user chose.
- Optionally a glossary and a page of sources.

No private material the user has not approved, and no drafts, backups, copied books, comparison notes, or runnable code.

## Organize by Subject

1. **Follow the subject, not the file type.** Use the divisions a knowledgeable person would expect. No separate folders for "notes", "images", or "PDFs"; an image sits beside the page that uses it.
2. **One page, one question.** If a page answers two unrelated questions, split it.
3. **Give each larger folder a `README.md`** that explains how its ideas fit together and what to read first. It is an introduction, not a list of files.
4. **Link ideas where they meet**, and explain a term in one place only.
5. **Add number prefixes only when the order matters**, as in a course.

## Write So People Want to Read It

1. **Begin with what the reader wonders about**, not with a definition.
2. **Explain a term the first time it appears**, and keep the original word beside it if the subject uses one.
3. **Use one concrete example** when an idea is hard to picture. People, dates, and cases in examples are invented, and the page says so, unless the user approved a real one.
4. **Show disagreement.** If two schools differ, say so and say who holds which view. Do not blend them into one smooth answer.
5. **Be honest about certainty.** Let the sentence show whether a source says it, people commonly believe it, or the author thinks it. Beliefs can be explained with respect without being presented as proven fact.
6. **Leave a gap visible.** "I have not found where this comes from" is better than a guess.
7. **Cut filler.** Pages need not have the same headings or length.

For example, instead of:

> A sourdough starter is a complex and fascinating ecosystem that plays an important role in baking.

write:

> A starter that smells sharp and lies flat is usually hungry, not dead. Many bakers feed it twice a day until it rises again; others keep it in the fridge and feed it once a week. This page follows the first way and says when the second one is enough.

## Project-Specific Rules

This track holds only what every documents project shares. Anything special to one subject belongs here, in that project's own copy, not in the shared rules. Record what the user agrees, such as spelling of terms, how to cite, what else counts as private, or the shape of certain pages:

- `<rule agreed with the user, and the date>`

These rules cannot relax Zero-Secret, the ban on invented sources, the user's decision over private material, the protection of other people's work, the independent review, the user's control of access and merges, or the Single Workspace Root.
