---
name: pure-architecture-zero-code-flow
description: Track 2 (PURE-ARCHITECTURE) Zero-Executable-Code DEV -> ARCH-DOCS workflow skill. Publishes only declarative specs, diagrams, contracts, and architecture docs (0 code files, 0 binaries, 0 runnable links).
---

# Skill: Track 2 — `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`)

Use this track for projects that **keep all commercial source code private** inside `DEV` (or a private internal repository) and **publish only architecture, mechanisms, state machines, data contracts, and flows** to GitHub.
- Experts or AI-assisted engineers can read the specifications to understand, review, or independently re-implement the design.
- Buyers who want the battle-tested implementation or deep customization **purchase/license the full source code directly from the author**.

## Bootstrap Procedure (New Project Initialization)
1. Inspect `<DEV_DIR>` read-only for architecture and logic (never read or print real secret values from `.env` or `config/`).
2. Select a pure-specification format stack from [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md) (default: **Markdown + Mermaid `strict` + OpenAPI/AsyncAPI + DBML**, structured with **arc42 + MADR 4.0.0 + ISO/IEC/IEEE 42010 & 29148**).
3. Generate the architecture documentation inside `<ARCH_DOCS_DIR>` using the 7-folder standard layout (`01-requirements/` → `07-glossary/`).
4. Enforce the **3-NO** boundary:
   - **0 code files** of any programming language (`.py`, `.js`, `.ts`, `.go`, `.rs`, `.sh`, `.ps1`, `.sql` migrations, `Dockerfile`, `Makefile`, etc.).
   - **0 hidden execution surfaces** (no Structurizr `!script`, no PlantUML `!function`/`!procedure`/Python preprocessor, no `org-babel`, no `Typst`, no `MDX`, no Mermaid `loose`, no `package.json`/JS emitters).
   - **0 operational runbooks or live links** (no launch commands, no live endpoints, no secrets).

## Mandatory Operating Contract
1. All actual source code development and testing stays **strictly internal** inside `<DEV_DIR>`.
2. Whenever significant architecture, state machine, or API/DB contract changes occur in `DEV`, extract only the declarative specification into `<ARCH_DOCS_DIR>` via a dedicated branch, Issue, and PR.
3. Before opening or merging any PR on `<ARCH_DOCS_DIR>`, verify:
   - `SECRET_SCAN_HITS: 0`
   - `CODE_FILE_HITS: 0` (no code, script, or binary files)
   - `OPERATIONAL_RUNBOOK_HITS: 0` (arc42 Section 07 contains conceptual topology only — no deploy/run commands).
4. Keep all documentation, Issues, PRs, and commits in **English**.
