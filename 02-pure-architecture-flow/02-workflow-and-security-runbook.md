# 02. Pure-Specification Publishing Workflow (`PURE-ARCHITECTURE`)

```mermaid
flowchart LR
    A["1. Internal Dev & Testing (DEV)"] --> B["2. Extract Pure Specs"]
    B --> C["3. 3-NO Gate (0 Code, 0 Secrets, 0 Runbooks)"]
    C --> G1{"Review Gate 1"}
    G1 -->|Approved| D["4. GitHub Issue"]
    G1 -->|Changes requested| B
    D --> E["5. ARCH-DOCS Branch + Local Commit"]
    E --> G2{"Review Gate 2"}
    G2 -->|Approved| F["5. Push + PR + Merge"]
    G2 -->|Changes requested| B
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, and temporary files never leave it. Both review gates follow [`AGENTS.md`](../AGENTS.md#independent-review-both-tracks).

1. **Internal Development & Testing (`<DEV_DIR>`)**: All source code, real configs, and tests remain strictly local/private.
2. **Extract Pure Specifications**: Translate updated architecture, state machines, invariants, API/event contracts, and DBML models into `<ARCH_DOCS_DIR>`, at the same path as the module they describe. Follow the layout in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) and the formats in [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md).
3. **3-NO Gate**:
   - **0 code files** (no `.py`, `.js`, `.ts`, `.go`, `.sh`, `.ps1`, `.sql`, `Dockerfile`, etc.).
   - **0 secrets** (no tokens, keys, real IDs, internal IPs, or real domains).
   - **0 operational runbooks** (no launch commands or live endpoints).
4. **Review Gate 1 + GitHub Issue**: Draft an Issue describing the architecture or contract update, have it reviewed with the change summary and 3-NO results, and create it only after `PASS` and `APPROVED`.
5. **`ARCH-DOCS` Branch + Review Gate 2 + PR + Merge**: Work on a dedicated branch (`docs/...`, `spec/...`), commit locally, re-run the 3-NO gate on the full branch diff, and have it reviewed. Only after `PASS` and `APPROVED`, push and open a PR (`Closes #<issue>`). Before merging into `main`, confirm that `Files changed` still passes the 3-NO criteria and that the PR head is the commit approved at Gate 2.

---

## Mandatory Review Criteria (Gates 1 and 2)

### Checker: `3-NO` and Structure

The Checker returns `PASS` only after confirming all three items across the entire review package (the Issue draft at Gate 1, the full branch diff at Gate 2). The same items are confirmed again on `Files changed` before merging:

1. **0 code files / programming data**: No source files, scripts, build configs, `Dockerfile`, `Makefile`, `.sql` migrations, or binaries.
2. **0 hidden execution surfaces**: No Mermaid `loose`/`click`, Structurizr `!script`, PlantUML `!function`/`!procedure`/Python blocks, `org-babel`, `Typst`, `MDX`, or remote includes.
3. **0 operational runbooks & 0 secrets**: No launch/deploy commands, live URLs/endpoints, tokens, keys, IDs, or internal IPs.

At Gate 2, the Checker also confirms that there are no numbered folders or files and that the Readability Check in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) passes. The Worker, who can see `<DEV_DIR>`, states in the package that the tree still mirrors the real software and lists any intentional omissions.

### Reviewer: Design Quality

The Reviewer returns `APPROVED` only if every applicable item holds:

1. **Correctness**: flows, states, contracts, and data models are consistent with each other, including failure cases.
2. **Completeness**: a reader could re-implement the changed units without asking the author; intentional gaps are stated.
3. **Confidentiality**: nothing reveals a module, detail, or name that the author marked as private.
4. **Clarity**: the Issue, PR, and specifications describe what actually changed, in plain language.
