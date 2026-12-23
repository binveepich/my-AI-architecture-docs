# 01. Kiến trúc & Cấu trúc Dự án (`OPEN-SOURCE`) — `<PROJECT_NAME>`

- **Tên dự án**: `<PROJECT_NAME>`
- **Chế độ**: `OPEN-SOURCE` (`DEV → CLEAN`)
- **Loại repository GitHub (`CLEAN`)**: `<public | private>`
- **Công nghệ chính**: `<LANGUAGE / FRAMEWORK / RUNTIME>`

## Bản đồ thư mục Workspace (`<PROJECT_NAME>-AIO/`)

```text
<PROJECT_NAME>-AIO/
├── AGENTS.md / CLAUDE.md
├── docs/                       <- 01-, 02-, 03- của 01-open-source-flow/
├── <DEV_DIR>/                  <- Bản DEV chính (code mới nhất, config thật, test)
├── <CLEAN_DIR>/                <- Bản CLEAN sạch nối GitHub (chỉ *.example)
└── releases/                   <- Gói phát hành .zip & release notes .md
```

## Cấu trúc mã nguồn `<DEV_DIR>/`
- `<ENTRYPOINT_FILES>`: điểm vào ứng dụng
- `core/`: lõi điều phối & domain logic
- `modules/` / `services/`: dịch vụ phụ trợ & tích hợp
- `config/`: cấu hình thật (chỉ ở `DEV`) và `*.example` (ở cả `DEV` & `CLEAN`)
- `tests/`: kiểm thử đơn vị và tích hợp (chỉ dùng dữ liệu giả lập trung tính)

## Cấu hình & Biến môi trường (Chỉ nêu tên khóa)
| Tên file | Nhóm khóa chính | Đưa lên CLEAN? |
|---|---|---|
| `<config/app.json>` | `<group.key>` | Không (chỉ giữ `.example`) |
| `<.env>` | `<ENV_KEYS>` | Tuyệt đối không (chỉ giữ `.env.example`) |
