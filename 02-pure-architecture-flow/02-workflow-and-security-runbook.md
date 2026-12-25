# 02. Pure-Specification Publishing Workflow (`PURE-ARCHITECTURE`)

```mermaid
flowchart LR
    A["1. GitHub Issue"] --> B["2. Internal Dev & Testing (DEV)"]
    B --> C["3. Extract Pure Specs"]
    C --> D["4. 3-NO Gate (0 Code, 0 Secrets, 0 Runbooks)"]
    D --> E["5. ARCH-DOCS Branch + Local Commit"]
    E --> R{"Independent Review"}
    R -->|Changes requested| C
    R -->|Approved| P["5. Push + PR"]
    P --> F["6. User Approval & Merge"]
```

Every step runs inside `<WORKSPACE_ROOT>`; clones, exports, and temporary files never leave it. Issues, reviews, and merges follow [`AGENTS.md`](../AGENTS.md#issue-review-and-merge-both-tracks).

1. **GitHub Issue**: Open an Issue as soon as the user asks to record an idea or an architecture or contract change. Describe only what may be public, and confirm `0` secret hits before posting; no review is needed.
2. **Internal Development & Testing (`<DEV_DIR>`)**: All source code, real configs, and tests remain strictly local/private.
3. **Extract Pure Specifications**: Translate updated architecture, state machines, invariants, API/event contracts, and DBML models into `<ARCH_DOCS_DIR>`, at the same path as the module they describe. Follow the layout in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) and the formats in [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md).
4. **3-NO Gate**:
   - **0 code files** (no `.py`, `.js`, `.ts`, `.go`, `.sh`, `.ps1`, `.sql`, `Dockerfile`, etc.).
   - **0 secrets** (no tokens, keys, real IDs, internal IPs, or real domains).
   - **0 operational runbooks** (no launch commands or live endpoints).
5. **`ARCH-DOCS` Branch + Review + PR**: Work on a dedicated branch (`docs/...`, `spec/...`), commit locally, re-run the 3-NO gate on the full branch diff, and have it reviewed against the criteria below. Only after `APPROVED`, push and open a PR (`Closes #<issue>`).
6. **User Approval & Merge**: Confirm that `Files changed` still passes the 3-NO criteria and that the PR head is the approved commit, then merge into `main` only when the user approves.

---

## Mandatory Review Criteria

The Reviewer returns `APPROVED` only if every applicable item in both lists holds.

### `3-NO` and Structure

All three items must hold across the full branch diff. The Worker confirms them again on `Files changed` before merging:

1. **0 code files / programming data**: No source files, scripts, build configs, `Dockerfile`, `Makefile`, `.sql` migrations, or binaries.
2. **0 hidden execution surfaces**: No Mermaid `loose`/`click`, Structurizr `!script`, PlantUML `!function`/`!procedure`/Python blocks, `org-babel`, `Typst`, `MDX`, or remote includes.
3. **0 operational runbooks & 0 secrets**: No launch/deploy commands, live URLs/endpoints, tokens, keys, IDs, or internal IPs.

The Reviewer also confirms that there are no numbered folders or files and that the Readability Check in [`01-architecture-and-structure.md`](./01-architecture-and-structure.md) passes. The Worker, who can see `<DEV_DIR>`, states in the review material that the tree still mirrors the real software and lists any intentional omissions in general terms, never naming a module whose name or existence is confidential.

### Design Quality

1. **Correctness**: flows, states, contracts, and data models are consistent with each other, including failure cases.
2. **Completeness**: a reader could re-implement the changed units without asking the author; intentional gaps are stated.
3. **Confidentiality**: nothing reveals a module, detail, or name that the author marked as private.
4. **Clarity**: the Issue, PR, and specifications describe what actually changed, in plain language.
