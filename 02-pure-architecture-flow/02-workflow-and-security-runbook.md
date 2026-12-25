# 02. Pure-Specification Publishing Workflow (`PURE-ARCHITECTURE`)

```mermaid
flowchart LR
    A["1. Internal Dev & Testing (DEV)"] --> B["2. Extract Pure Specs"]
    B --> C["3. 3-NO Gate (0 Code, 0 Secrets, 0 Runbooks)"]
    C --> D["4. GitHub Issue"]
    D --> E["5. ARCH-DOCS Branch + PR + Merge"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, and temporary files never leave it.

1. **Internal Development & Testing (`<DEV_DIR>`)**: All source code, real configs, and tests remain strictly local/private.
2. **Extract Pure Specifications**: Translate updated architecture, state machines, invariants, API/event contracts, and DBML models into `<ARCH_DOCS_DIR>`, at the same path as the module they describe. Follow the layout in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) and the formats in [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md).
3. **3-NO Gate**:
   - **0 code files** (no `.py`, `.js`, `.ts`, `.go`, `.sh`, `.ps1`, `.sql`, `Dockerfile`, etc.).
   - **0 secrets** (no tokens, keys, real IDs, internal IPs, or real domains).
   - **0 operational runbooks** (no launch commands or live endpoints).
4. **GitHub Issue**: Open an Issue describing the architecture or contract update.
5. **`ARCH-DOCS` Branch + PR + Merge**: Work on a dedicated branch (`docs/...`, `spec/...`), open a PR (`Closes #<issue>`), review the diff against the 3-NO criteria, and merge into `main`.

---

## Mandatory PR Review Criteria (`3-NO`)

Reviewers (human or AI) may approve/merge a PR only after confirming all three items across the entire `Files changed` diff:

1. **0 code files / programming data**: No source files, scripts, build configs, `Dockerfile`, `Makefile`, `.sql` migrations, or binaries.
2. **0 hidden execution surfaces**: No Mermaid `loose`/`click`, Structurizr `!script`, PlantUML `!function`/`!procedure`/Python blocks, `org-babel`, `Typst`, `MDX`, or remote includes.
3. **0 operational runbooks & 0 secrets**: No launch/deploy commands, live URLs/endpoints, tokens, keys, IDs, or internal IPs.

Reviewers also confirm that the tree still mirrors the real software: no numbered folders or files, and the Readability Check in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) passes.
