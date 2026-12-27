# 00. Allowed Formats & Zero-Executable-Code Guardrails

This document defines **allowed, conditional, and strictly forbidden formats** for the `ARCH` repository of a `PURE-ARCHITECTURE` project so it contains **no executable code, no hidden scripting surfaces, and no system-operation runbooks**. It does not restrict the private `CLEAN` repository, which holds the runnable code.

---

## 1. Recommended Format Stacks

These are tools, not a checklist. Use a format only where it explains something better than plain text, and do not add one to make the repository look complete.

1. **Minimal Git-Native Stack (Default)**:
   - Documentation: **Markdown (`.md`)** placed in the mirror tree from [`01-architecture-and-structure.md`](./01-architecture-and-structure.md). Use **arc42** as a content checklist for `ARCHITECTURE.md` (conceptual topology only, never one folder per section) and **MADR 4.0.0** fields for decision records, named by topic instead of number.
   - Diagrams: **Mermaid (`.mmd` or fenced blocks)** with `securityLevel: 'strict'` (or `'stricter'`).
   - Contracts & Data: **OpenAPI 3.2.1** (REST), **AsyncAPI 3.0** (events), and **DBML (`.dbml`)** (data model).
2. **Large-Scale Multi-Protocol Stack**:
   - Documentation: **AsciiDoc (`.adoc`)** (modular includes, reusable attributes, robust cross-references).
   - Diagrams: **D2 (`.d2`)** (strong automatic layout, minimal execution surface).
   - Contracts & Data: **Protobuf Edition 2024 (`.proto`)** / **Avro (`.avsc`)** (explicitly documenting `BACKWARD_TRANSITIVE` / `FULL` compatibility), **OpenAPI 3.2.1 / Smithy 2.0** (pure IDL only), and **DBML** (`TablePartial`, `checks`, `Dep:`).

---

## 2. Format & Hidden-Execution Control Matrix

| Component | Status | Mandatory Rule |
|---|---|---|
| `.md`, `.adoc` (no embedded HTML/JS), pure `.rst` | **Allowed** | Prose, tables, cross-references, and declarative metadata only. No system-launch or deployment command blocks. |
| `.mmd` / Mermaid blocks | **Conditional** | Enforce `securityLevel: 'strict'` or `'stricter'`; forbid `'loose'` and JS `click` callbacks; keep diagrams under 50,000 characters. |
| `.d2`, `.dot` | **Allowed** | Static modeling only; avoid remote image URLs when network isolation is required. |
| `.puml` (PlantUML) | **Strictly Conditional** | Forbid `!function`, `!procedure`, `!if`/`!while`, embedded Python preprocessor blocks, `%load_json`, and every `!include` that loads a remote URL; render in `SANDBOX` mode only. |
| `.dsl` (Structurizr) | **Strictly Conditional** | Forbid the `!script` keyword and any companion `.groovy`/`.kts`/`.rb`/`.js` files. |
| `.yaml` / `.json` (OpenAPI 3.2.1, AsyncAPI 3.0, Avro, JSON Schema) | **Allowed** | Static interface/data contracts only; no test scripts or deployment manifests. |
| `.proto`, `.smithy`, `.tsp`, `.dbml` | **Conditional** | Keep pure model files only; **exclude** `package.json`, `node_modules/`, `smithy-build.json`, `tspconfig.yaml` with JS/server emitters, and **forbid** executable `.sql` migrations. |
| Images (`.png`, `.jpg`, `.svg`, and similar) | **Forbidden** | Draw with Mermaid or D2 instead. Image files are binaries that a diff cannot show, and an SVG can carry scripts. |
| `.org` (Babel), `.typ` (Typst), `.mdx` (JSX) | **Forbidden** | All support direct code or script execution inside documentation files. |
| Source code, scripts, binaries & operational runbooks | **Strictly Forbidden** | Never store source files, `Dockerfile`, `Makefile`, `*.py`, `*.js`, `*.ts`, `*.go`, `*.sh`, `*.ps1`, `*.sql`, IaC, operational CI/CD workflows, deployment runbooks, startup commands, `.env`, or credentials. Folders named after real modules (`core/`, `api/`, even `src/`) are allowed when they contain only permitted specification formats. |
