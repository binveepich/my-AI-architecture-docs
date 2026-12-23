# 01. Pure-Specification Repository Layout (`PURE-ARCHITECTURE`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`, Zero-Executable-Code)
- **Public Purpose**: Publish architecture, requirements, design decisions, diagrams, API/event contracts, and data models so experts or AI can understand or re-implement the design; **commercial source code remains private inside `<DEV_DIR>`**.

## Standard Directory Layout for `<ARCH_DOCS_DIR>`

```text
<ARCH_DOCS_DIR>/
├── README.md                 <- Specification scope, navigation map, and Zero-Executable-Code notice
├── 01-requirements/          <- Requirements specification (ISO/IEC/IEEE 29148:2018: SRS, actors, business rules, NFRs)
├── 02-architecture/          <- 12 arc42 sections mapped to ISO/IEC/IEEE 42010:2022 (Section 07: conceptual topology only)
├── 03-decisions/             <- Architecture Decision Records using MADR 4.0.0 (0000-*.md, YAML RACI, rejected options)
├── 04-diagrams/              <- Context, component, sequence, state, and ER diagrams (.d2, .mmd strict, .puml SANDBOX)
├── 05-contracts/
│   ├── http/                 <- Synchronous API contracts (OpenAPI 3.2.1 .yaml, no server stubs)
│   └── events/               <- Event contracts & schema evolution rules (AsyncAPI 3.0 .yaml, .avsc, .proto)
├── 06-data-model/            <- Data dictionary, tables, relations, checks, DiagramView, Dep: (.dbml, no .sql)
└── 07-glossary/              <- Ubiquitous language & cross-domain terminology map
```
