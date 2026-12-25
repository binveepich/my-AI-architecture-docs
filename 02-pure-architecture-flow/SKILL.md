---
name: pure-architecture-zero-code-flow
description: Track 2 (PURE-ARCHITECTURE) Zero-Executable-Code DEV -> ARCH-DOCS workflow skill with independent review before GitHub. Publishes only declarative specs, diagrams, contracts, and architecture docs (0 code files, 0 binaries, 0 runnable links).
---

# Skill: Track 2 — `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`)

Use this track for projects that **keep all commercial source code private** inside `DEV` (or a private internal repository) and **publish only architecture, mechanisms, state machines, data contracts, and flows** to GitHub.
- Experts or AI-assisted engineers can read the specifications to understand, review, or independently re-implement the design.
- Buyers who want the battle-tested implementation or deep customization **purchase/license the full source code directly from the author**.

## Bootstrap Procedure (New Project Initialization)
1. Confirm `<WORKSPACE_ROOT>`: the single folder that holds `<DEV_DIR>`, `<ARCH_DOCS_DIR>`, and everything else. Create all of them inside it, never beside it (Single Workspace Root rule in `AGENTS.md`).
2. Inspect `<DEV_DIR>` read-only for architecture and logic (never read or print real secret values from `.env` or `config/`).
3. Select a pure-specification format stack from [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md) (default: **Markdown + Mermaid `strict` + OpenAPI/AsyncAPI + DBML**, with **arc42, MADR 4.0.0, and ISO/IEC/IEEE 42010 & 29148** as content checklists, not as folder names).
4. Generate the architecture documentation inside `<ARCH_DOCS_DIR>` by **mirroring the real module tree of `<DEV_DIR>`**, following [`01-architecture-and-structure.md`](./01-architecture-and-structure.md):
   - Map the modules, entrypoints, and dependencies of the software first, then create the tree from that map.
   - Replace each significant source unit with `<unit>.spec.md` in the same location, with its diagrams and contracts beside it.
   - Write the root `README.md`, `ARCHITECTURE.md`, `REBUILD.md`, and one `README.md` per module.
   - Never number folders or files, and never copy the example tree as a fixed template.
   - Keep the numbered `00-` to `03-` files of this track in the private workspace; they guide the author and are not published into `<ARCH_DOCS_DIR>`.
5. Enforce the **3-NO** boundary:
   - **0 code files** of any programming language (`.py`, `.js`, `.ts`, `.go`, `.rs`, `.sh`, `.ps1`, `.sql` migrations, `Dockerfile`, `Makefile`, etc.).
   - **0 hidden execution surfaces** (no Structurizr `!script`, no PlantUML `!function`/`!procedure`/Python preprocessor, no `org-babel`, no `Typst`, no `MDX`, no Mermaid `loose`, no `package.json`/JS emitters).
   - **0 operational runbooks or live links** (no launch commands, no live endpoints, no secrets).

## Mandatory Operating Contract
1. All actual source code development and testing stays **strictly internal** inside `<DEV_DIR>`.
2. Whenever significant architecture, state machine, or API/DB contract changes occur in `DEV`, extract only the declarative specification into `<ARCH_DOCS_DIR>` via a dedicated branch, Issue, and PR.
3. Pass both independent review gates defined in [`AGENTS.md`](../AGENTS.md#independent-review-both-tracks):
   - **Gate 1**: the Issue draft is approved before the Issue is created.
   - **Gate 2**: the full diff of the local commit is approved before the branch is pushed or the PR is opened.
   - Review packages contain only specifications, never private source from `<DEV_DIR>`.
4. Before submitting Gate 2, and again before merging any PR on `<ARCH_DOCS_DIR>`, verify:
   - `SECRET_SCAN_HITS: 0`
   - `CODE_FILE_HITS: 0` (no code, script, or binary files)
   - `OPERATIONAL_RUNBOOK_HITS: 0` (conceptual topology only — no deploy/run commands).
   - `NUMBERED_PATH_HITS: 0` and the Readability Check in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) passes.
5. Keep all documentation, Issues, PRs, and commits in **English**.
