# 01. Architecture & Project Structure (`STACKED-PUBLIC`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `STACKED-PUBLIC`
- **GitHub Repository Visibility (`CLEAN`)**: `public`
- **License**: `<chosen by the user>`
- **Primary Stack**: `<LANGUAGE / FRAMEWORK / RUNTIME>`

## Workspace Topology (`<PROJECT_NAME>-AIO/`)

`<PROJECT_NAME>-AIO/` is the `<WORKSPACE_ROOT>`. **Every folder of this project is inside it**; never create one beside it or at the drive root.

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md / WORK-CASES.md
├── 05-stacked-public-flow/     <- This track's rules and project documents (local)
├── <CLEAN_DIR>/                <- The public repository; the project is built here, layer by layer
├── <DEV_DIR>/                  <- Optional: real configs, experiments, existing code (never published)
├── releases/                   <- Packaged releases
└── _tmp/                       <- Temporary files, scan output, extra worktrees (never published)
```

Tests in `<CLEAN_DIR>` use neutral synthetic data and `*.example` configs. Real configs stay in `<DEV_DIR>`, outside the repository.

## Layer Map
Which part of the project each layer adds. The stack plan Issue holds the current status; this map explains the structure.

| Layer | Adds | Depends on | Works after the merge |
|---|---|---|---|
| 1 | `<smallest base that runs>` | — | `<what can be run or tested>` |
| 2 | `<core part>` | 1 | `<what can be run or tested>` |
| 3 | `<first feature>` | 2 | `<what can be run or tested>` |

## Configuration & Environment Variables (Key Names Only)
| File | Key Groups | Include in `CLEAN`? |
|---|---|---|
| `<config/app.json>` | `<group.key>` | No (keep `.example` only) |
| `<.env>` | `<ENV_KEYS>` | Never (keep `.env.example` only) |
