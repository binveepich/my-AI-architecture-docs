# 01. Architecture & Project Structure (`OPEN-SOURCE`) — `<PROJECT_NAME>`

- **Project Name**: `<PROJECT_NAME>`
- **Track Mode**: `OPEN-SOURCE` (`DEV → CLEAN`)
- **GitHub Repository Visibility (`CLEAN`)**: `<public | private>`
- **License**: `<chosen by the user>`
- **Primary Stack**: `<LANGUAGE / FRAMEWORK / RUNTIME>`

## Workspace Topology (`<PROJECT_NAME>-AIO/`)

`<PROJECT_NAME>-AIO/` is the `<WORKSPACE_ROOT>`. **Every folder of this project is inside it**; add subfolders as needed, but never create one beside it or at the drive root.

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md / WORK-CASES.md
├── 01-open-source-flow/        <- This track's rules and project documents (SKILL.md, 01- to 03-; local)
├── <DEV_DIR>/                  <- Primary DEV copy (latest code, real configs, tests)
├── <CLEAN_DIR>/                <- Sanitized CLEAN mirror linked to GitHub (*.example only)
├── releases/                   <- Packaged release .zip archives & release notes .md
└── _tmp/                       <- Temporary files, scan output, extra worktrees (never published)
```

## Source Layout Inside `<DEV_DIR>/`
- `<ENTRYPOINT_FILES>`: application entrypoints
- `core/`: orchestration core and domain logic
- `modules/` / `services/`: auxiliary services and external integrations
- `config/`: real configs (`DEV` only) and `*.example` templates (both `DEV` and `CLEAN`)
- `tests/`: unit and integration tests (neutral synthetic fixtures only)

## Configuration & Environment Variables (Key Names Only)
| File | Key Groups | Include in `CLEAN`? |
|---|---|---|
| `<config/app.json>` | `<group.key>` | No (keep `.example` only) |
| `<.env>` | `<ENV_KEYS>` | Never (keep `.env.example` only) |
