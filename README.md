# my-AI-architecture-docs — Two-Track AI Engineering Blueprint

Kho tài liệu kiến trúc & quy trình chuẩn (thuần tài liệu, **0 file code**) dùng để copy-paste vào bất kỳ dự án nào. Hệ thống được tách rõ thành **hai thư mục chủ đích**:

| Thư mục | Vế vận hành | Mục đích |
|---|---|---|
| [`01-open-source-flow/`](./01-open-source-flow/) | **Vế 1: `OPEN-SOURCE` (`DEV → CLEAN`)** | Phát triển trên `DEV` local, quét secret `0 hits`, đẩy **mã nguồn sạch chạy được** lên GitHub (public/private) qua Issue/PR & Release `.zip`. |
| [`02-pure-architecture-flow/`](./02-pure-architecture-flow/) | **Vế 2: `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`)** | Giữ kín toàn bộ source code ở `DEV`/private; chỉ xuất bản **tài liệu đặc tả thuần (0 file code, 0 binary, 0 hướng dẫn chạy hệ thống)** lên GitHub công khai để chuyên gia/AI tự reverse-build hoặc khách hàng mua trực tiếp source code. |

## Tệp dùng chung ở gốc
- [`AGENTS.md`](./AGENTS.md) — Quy tắc tự động nạp cho Antigravity, Codex, Cursor, Windsurf.
- [`CLAUDE.md`](./CLAUDE.md) — Quy tắc tự động nạp cho Claude Code.
- [`.github/`](./.github/) — Mẫu Issue & Pull Request chuẩn.
- [`.gitignore`](./.gitignore) — Chặn secret, cấu hình thật và file runtime.
