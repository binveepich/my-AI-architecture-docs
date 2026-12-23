---
name: pure-architecture-zero-code-flow
description: Track 2 (PURE-ARCHITECTURE) Zero-Executable-Code DEV -> ARCH-DOCS workflow skill. Publishes only declarative specs, diagrams, contracts, and architecture docs (0 code files, 0 binaries, 0 runnable links).
---

# Skill: Vế 2 — `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`)

Dành cho dự án muốn **giữ kín toàn bộ source code thương mại** trong `DEV` (hoặc repo private nội bộ), và **chỉ công bố kiến trúc, cơ chế, state machine, hợp đồng dữ liệu & flow** lên GitHub công khai.
- Chuyên gia hoặc người dùng AI có thể đọc tài liệu để hiểu, phản biện hoặc tự reverse-build lại.
- Khách hàng muốn dùng ngay hoặc tùy biến sâu sẽ **mua trực tiếp source code/hệ thống từ tác giả**.

## Quy trình Bootstrap (khi khởi tạo dự án mới)
1. Khảo sát `<DEV_DIR>` (chỉ đọc logic/kiến trúc; tuyệt đối không đọc giá trị thật trong `.env`/`config/`).
2. Chọn tổ hợp định dạng thuần đặc tả trong [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md) (mặc định: **Markdown + Mermaid `strict` + OpenAPI/AsyncAPI + DBML**, theo chuẩn **arc42 + MADR 4.0.0 + ISO 42010/29148**).
3. Sinh bộ tài liệu kiến trúc vào `<ARCH_DOCS_DIR>` theo cấu trúc 7 mục chuẩn (`01-requirements/` → `07-glossary/`).
4. Kiểm chứng **3 KHÔNG**:
   - **0 file code** thuộc bất kỳ ngôn ngữ lập trình nào (`.py`, `.js`, `.ts`, `.go`, `.rs`, `.sh`, `.ps1`, `.sql` migration, `Dockerfile`, `Makefile`, ...).
   - **0 bề mặt thực thi ngầm** (`!script` Structurizr, `!function`/`!procedure`/Python PlantUML, `org-babel`, `Typst`, `MDX`, Mermaid `loose`, `package.json`/emitter JS).
   - **0 hướng dẫn vận hành / link chạy hệ thống** (không lệnh khởi động, không URL/endpoint thật, không secret).

## Hợp đồng vận hành bắt buộc
1. Mọi phát triển/test code thật diễn ra **hoàn toàn nội bộ** trong `<DEV_DIR>`.
2. Khi có thay đổi kiến trúc, state machine hoặc hợp đồng API/DB đáng chú ý trên `DEV`, AI trích xuất phần thiết kế thuần túy sang `<ARCH_DOCS_DIR>` qua nhánh riêng + Issue + PR.
3. Trước khi mở PR/merge trên `<ARCH_DOCS_DIR>`, bắt buộc rà soát:
   - `SECRET_SCAN_HITS: 0`
   - `CODE_FILE_HITS: 0` (không có bất kỳ file code/script/binary nào)
   - `OPERATIONAL_RUNBOOK_HITS: 0` (Mục 07 arc42 chỉ giữ tô-pô khái niệm, không chứa lệnh deploy/run).
4. Ngôn ngữ tài liệu/Issue/PR: **tiếng Việt** (hoặc ngôn ngữ người dùng đang dùng).
