# 01. Software-Shaped Repository Layout (`PURE-ARCHITECTURE`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`, Zero-Executable-Code)
- **Public Purpose**: Publish a repository that is shaped like the real software, where every source unit is replaced by a readable specification. Anyone may read, download, and re-implement it, by hand or with AI, but nothing in it runs. **The source code remains private inside `<DEV_DIR>`**.

## Private Workspace Topology (`<PROJECT_NAME>-AIO/`)

`<PROJECT_NAME>-AIO/` is the `<WORKSPACE_ROOT>`. **Every folder of this project is inside it**; add subfolders as needed, but never create one beside it or at the drive root.

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md
├── docs/                       <- 00-, 01-, 02-, 03- from 02-pure-architecture-flow/ (private)
├── <DEV_DIR>/                  <- Private source code, real configs, tests (never published)
├── <ARCH_DOCS_DIR>/            <- Specification repository, the only folder linked to GitHub
└── _tmp/                       <- Temporary files and scan output (never published)
```

The rest of this document describes the inside of `<ARCH_DOCS_DIR>`.

## Core Principle: Mirror the Software, Not the Document Type

A reader opening `<ARCH_DOCS_DIR>` must see **how the software is built**, not a list of document categories.

1. **Same tree as `DEV`**: Folders are the real modules of the software, with the same names and nesting. Do not publish a module whose name or existence is itself confidential; list it as omitted in the root `README.md`.
2. **One unit, one spec**: Each significant source unit becomes `<unit>.spec.md` in the same location (a private `core/scheduler.*` becomes `core/scheduler.spec.md`).
3. **Everything about a module lives in that module**: Its diagram, contract, and data model sit beside its spec, not in a separate diagrams or contracts folder.
4. **No numbered folders or files**: Never use prefixes such as `01-` or `0000-`. Reading order is given by links in `README.md`, not by file names.
5. **No empty scaffolding**: Create a folder only when the software has that module. Two projects should produce two different trees.
6. **Be open about what it is**: The first lines of the root `README.md` state that this is a specification without runnable code.

## Example Tree (Illustration Only — Never Copy the Module Names)

A fictional notification service:

```text
notification-service/
├── README.md                      <- What the software does, system map, module table, where to start
├── ARCHITECTURE.md                <- How the modules work together: main flows, states, constraints
├── REBUILD.md                     <- Order for re-implementing the modules and how to know each is done
├── api/
│   ├── README.md
│   ├── send-message.spec.md
│   └── public-api.openapi.yaml    <- Contract kept beside the module that owns it
├── core/
│   ├── README.md
│   ├── scheduler.spec.md
│   ├── scheduler.states.mmd       <- Diagram kept beside the unit it explains
│   └── retry-policy.spec.md
├── channels/
│   ├── README.md
│   ├── email.spec.md
│   └── sms.spec.md
├── storage/
│   ├── README.md
│   └── schema.dbml
├── config/
│   └── settings.spec.md           <- Key names, meaning, and valid ranges; never real values
├── tests/
│   └── acceptance.spec.md         <- Behaviors a re-implementation must satisfy
└── docs/
    ├── decisions/                 <- One file per decision, named by topic: why-queue-before-send.md
    └── glossary.md
```

Only `README.md`, `ARCHITECTURE.md`, and `REBUILD.md` are fixed. Every other folder comes from the real software.

## What Each File Must Answer

| File | Questions it answers |
|---|---|
| Root `README.md` | What is this software? What does the whole system look like (one diagram)? What does each module do (one table with links)? Which file do I read first? What was intentionally left out? |
| `ARCHITECTURE.md` | How does a request or event travel through the modules? What are the states, quality requirements, and constraints? |
| `REBUILD.md` | Which module is built first, what does it depend on, and which acceptance behaviors prove it works? No install, launch, or deploy commands. |
| Module `README.md` | **You are here**: where does this module sit in the system? Who calls it, and what does it call? What does each file in this folder describe? |
| `<unit>.spec.md` | See the template below. |

## `<unit>.spec.md` Template

```markdown
# <Unit name>

> Part of `<module>` · Called by `<unit>` · Calls `<unit>`

## Purpose
One or two sentences: the problem this unit solves.

## Inputs and Outputs
Table of names, types, meaning, and valid ranges.

## Behavior
Numbered steps in plain language, with every rule, limit, and default.

## States and Failures
What can go wrong, and what the unit must do in each case.

## Rebuild Notes
Invariants that must hold, freedom left to the implementer, and links to acceptance behaviors.
```

## Readability Check

- A new reader can say what the software does and name its main modules after reading only the root `README.md`.
- Every module is reachable from the root `README.md`, and every module `README.md` links back to it.
- Every unit that others depend on has enough detail to be re-implemented without asking the author. Intentional gaps are stated, not hidden.
