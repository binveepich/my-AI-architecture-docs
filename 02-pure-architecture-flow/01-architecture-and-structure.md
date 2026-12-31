# 01. Workspace and `ARCH` Layout (`PURE-ARCHITECTURE`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `PURE-ARCHITECTURE` (`DEV → CLEAN → stable release → ARCH`)
- **`CLEAN` Repository**: `<name>-private`, private
- **`ARCH` Repository**: `<name>-arch`, `<private (default) | public, approved by the user on YYYY-MM-DD>`
- **`ARCH` Describes Release**: `<b<N>>`

## Workspace Topology (`<PROJECT_NAME>-AIO/`)

`<PROJECT_NAME>-AIO/` is the `<WORKSPACE_ROOT>`. **Every folder of this project is inside it**; add subfolders as needed, but never create one beside it or at the drive root.

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md / WORK-CASES.md
├── 02-pure-architecture-flow/  <- This track's rules and project documents (SKILL.md, 00- to 03-; local)
├── <DEV_DIR>/                  <- Working copy: latest code, real configs, tests (never on GitHub)
├── <CLEAN_DIR>/                <- Sanitized runnable code, linked to the CLEAN repository
├── <ARCH_DIR>/                 <- Specification mirror of a CLEAN release, linked to the ARCH repository
├── releases/                   <- Packaged CLEAN release .zip archives and release notes
└── _tmp/                       <- Temporary files and scan output (never published)
```

| Folder | Holds | Source it is made from | Who can open it |
|---|---|---|---|
| `<DEV_DIR>` | Code in progress, real configs | The author's work | The author only |
| `<CLEAN_DIR>` | Runnable code with `0` secrets | `<DEV_DIR>`, after testing and scanning | People the user trusts with the code |
| `<ARCH_DIR>` | Specifications only, nothing runs | One stable `CLEAN` release, **never `<DEV_DIR>`** | People the user lets read the design |

## Visibility and Access

1. **Both repositories are private by default.** `ARCH` becomes public only when the user decides it for that project, after the check in [Before a Repository Becomes Public](../AGENTS.md#before-a-repository-becomes-public), because its whole history, Issues, and PRs become public with it. Once public, assume it has been copied: making it private again does not recall those copies.
2. **Access is granted per repository.** Access to `ARCH` never implies access to `CLEAN`. Only the user decides who is invited, with which role, and who is removed.
3. **Choose the account type before inviting readers.** On a personal GitHub account, every collaborator on a private repository can also write. Read-only access needs a repository owned by a GitHub organization. There, set the organization's base permission to `No permission` and invite each reader to the `ARCH` repository only, as an outside collaborator, so that they cannot open `CLEAN`.
4. **Create both as new repositories, not as forks of a public one.** A fork of a public repository cannot be made private.
5. **Private does not relax any rule.** Zero-Secret, review, and merge rules apply exactly as they would in public.
6. **Check the license.** Private visibility controls who receives a copy, not what they may do with it afterward. An open-source license such as the GPL lets recipients share their copy, and code derived from another project keeps that project's obligations.

The rest of this document describes the inside of `<ARCH_DIR>`.

---

## Core Idea: `CLEAN` You Can Read Instead of Run

Opening `<ARCH_DIR>` should feel like opening the real software. The folders are where a developer expects them, but each file explains what the code does instead of doing it. A newcomer can learn the system from it, and someone who wants to build their own version, by hand or with AI, can work from it.

1. **Same tree as the `CLEAN` release**: same folder names, same nesting, same file names.
2. **Each meaningful source file has a specification file**: `core/scheduler.*` in `CLEAN` becomes `core/scheduler.spec.md`. If two files in a folder share a base name, keep the extension to tell them apart (`scheduler.js.spec.md`). A file with no behavior of its own, such as an empty initializer or generated output, needs no specification; mention it in the folder file only if a reader would wonder about it.
3. **Each folder has an inside file**: its `README.md`, which GitHub shows as soon as the folder is opened. It explains how the folder works inside and how it connects to the rest of the tree.
4. **Diagrams and contracts sit beside what they explain**, not in separate diagram or contract folders.
5. **Never add number prefixes** such as `01-` or `0000-` that `CLEAN` does not have. The links in the text give the reading order.
6. **No empty scaffolding**: if `CLEAN` does not have the folder, neither does `ARCH`, apart from the additions listed below.
7. **Leave confidential parts out**: do not publish a module whose name or existence is private. Say in the root `README.md` that some parts are omitted, without naming them.

`ARCH` adds only these files to the tree: the root `README.md`, `ARCHITECTURE.md`, `REBUILD.md`, the folder `README.md` files, diagrams and contracts beside their unit, `.github/`, `.gitignore`, and an optional `LICENSE`, and optionally `docs/decisions/` and `docs/glossary.md`. Tests may be condensed into one `tests/acceptance.spec.md`, which then also serves as the inside file of that folder.

## Example (Illustration Only — Never Copy the Names)

A fictional notification service. On the left is the `CLEAN` release, on the right its `ARCH` mirror:

```text
CLEAN (release b12)                ARCH (describes b12)
notification-service/              notification-service/
├── README.md                      ├── README.md                    <- what it is, told through one message
│                                  ├── ARCHITECTURE.md              <- how the folders work together
│                                  ├── REBUILD.md                   <- how to build your own, in order
├── main.*                         ├── main.spec.md
├── api/                           ├── api/
│                                  │   ├── README.md                <- inside file of api/
│   └── send_message.*             │   ├── send_message.spec.md
│                                  │   └── send_message.openapi.yaml
├── core/                          ├── core/
│                                  │   ├── README.md                <- inside file of core/
│   ├── scheduler.*                │   ├── scheduler.spec.md
│                                  │   ├── scheduler.states.mmd
│   └── retry_policy.*             │   └── retry_policy.spec.md
├── config/                        ├── config/
│                                  │   ├── README.md
│   └── settings.example.*         │   └── settings.spec.md         <- key names and meaning, no real values
└── tests/                         └── tests/
    └── ...                            └── acceptance.spec.md       <- what a rebuilt version must do
```

## What Each File Is For

**Root `README.md`**: says in its first lines that this is a specification without runnable code and which release it describes. Then it explains what the software does by following one real use from start to finish, linking to each folder as the story reaches it. One diagram of the whole system is enough. It ends with where to go next and what was left out.

**`ARCHITECTURE.md`**: the parts of the story that cross folders, such as the main flows, shared states, constraints, and why the system is divided this way.

**`REBUILD.md`**: for someone building their own version. What to build first and why, what can wait, and how to tell that each part works. No install, launch, or deploy commands.

**Folder `README.md` (the inside file)**: explains the mechanism, not the contents. Cover these points in whatever order reads best:

- What this folder is responsible for, and what would stop working without it.
- What happens inside when it is used: which file acts first, what it hands to the next one, and where a decision is made.
- How it connects to the rest of the tree: what reaches it, what it calls, and what it must never touch directly.
- Which file to open first.

**`<unit>.spec.md` (the specification file)**: enough detail to rebuild that one file. These are questions to answer, not headings to fill in. Skip any that do not apply:

- What problem does it solve, and who uses it?
- What goes in and what comes out, with types, limits, and defaults?
- What does it do, step by step, including every rule another part depends on?
- What can go wrong, and what must it do then?
- What must stay true in any rebuilt version, and what may the builder change freely?

## Write Like the Person Who Built It

The mirror tree already shows what exists. The text has to add what the tree cannot show: how things work and why.

1. **Explain, do not inventory.** No full folder listing, file counts, format lists, or compliance badges in the published files.
2. **Start from a situation.** "A message arrives while the provider is down" teaches more than "This module handles errors".
3. **Give the reason.** Say why a limit, order, or split exists. If the reason is unknown, ask the author; never invent one.
4. **Use one concrete example** with neutral values wherever a rule is hard to picture.
5. **Let depth follow importance.** The scheduler may need two pages and a small helper three sentences. Files should not all have the same shape or length.
6. **Use a diagram when it is quicker than the text**, not because every folder should have one.
7. **Cut generic sentences.** If a sentence would be equally true of any other software, remove it.

For example, instead of:

> The retry policy module provides a robust and scalable mechanism for handling delivery failures.

write:

> When a provider rejects a message, we wait before trying again, and each wait is longer than the last. After the fifth failure the message is parked for a person to look at, because by then the address is usually wrong, not the network.

## Project-Specific `ARCH` Rules

`ARCH` does not have to copy the working rules of `CLEAN`. Each project may agree with the user on its own layout details, depth, language, or presentation. Record the agreement here:

- `<rule agreed with the user, and the date>`

These rules cannot relax Zero-Secret, the `3-NO` gate, the independent review, the user's control of access and merges, or the Single Workspace Root.

## Readability Check

- After reading only the root `README.md`, a newcomer can say what the software does and follow one use of it through the system.
- After reading a folder `README.md`, they can explain how that folder works and what it connects to, without opening every file in it.
- Every folder can be reached by following links from the root `README.md`, and every folder `README.md` links back to it.
- Every unit that others depend on has enough detail to be rebuilt without asking the author. Intentional gaps are stated without naming confidential parts.
- Nothing reads like a generated catalogue: no inventories, filler, or repeated template headings.
