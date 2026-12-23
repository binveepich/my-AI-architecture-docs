---
name: open-source-dev-clean-flow
description: Track 1 (OPEN-SOURCE) Zero-Secret DEV -> CLEAN -> GitHub Issue/PR -> Release -> Host Sync workflow skill.
---

# Skill: Vế 1 — `OPEN-SOURCE` (`DEV → CLEAN`)

Dành cho dự án muốn **công khai mã nguồn sạch chạy được** trên GitHub (public hoặc private) để cộng đồng dùng, fork và đóng góp Issue/PR.

## Quy trình Bootstrap (khi khởi tạo dự án mới)
1. Khảo sát `<DEV_DIR>` (chỉ đọc, tuyệt đối không đọc giá trị thật trong `.env` hay `config/*.json`).
2. Điền `01-architecture-and-structure.md`, `02-workflow-and-security-runbook.md`, `03-audit-log-and-roadmap.md` theo dự án thực tế.
3. Đặt `AGENTS.md`, `CLAUDE.md` ở gốc workspace và copy `.github/` vào gốc `<CLEAN_DIR>`.
4. Kiểm chứng `0` secret trước khi đẩy lên `<CLEAN_DIR>`.

## Hợp đồng 7 bước bắt buộc
1. **DEV + Test**: sửa code và chạy test trên `<DEV_DIR>`.
2. **Secret Scan (`0 hits`)**: quét toàn bộ file sửa/thêm; cấm token, key, ID thật, IP nội bộ, domain thật.
3. **GitHub Issue**: tạo Issue 3 phần (Mô tả, Kết quả mong muốn, Checklist kiểm thử).
4. **Nhánh CLEAN + Test + PR**: tạo nhánh mới từ `main` (`fix/...`, `feat/...`), xuất file sạch từ `DEV` (áp `TRANSFORMS`), chạy full test, commit tiếng Anh, mở PR (`Closes #<issue>`). **Không push thẳng lên `main`.**
5. **Quét PR Diff & Merge**: rà soát `gh pr diff` (`0 hits`) trước khi merge, đồng bộ lại `main` và xóa nhánh tạm.
6. **Release `b<N>`**: đóng gói `.zip` sạch từ `CLEAN` `HEAD`, quét secret bên trong `.zip`, tính SHA-256, publish GitHub Release khi được yêu cầu.
7. **Đồng bộ Host**: chỉ thực hiện khi có yêu cầu rõ ràng; copy đúng file nguồn từ `DEV` (không đè `config/`/`data/`), restart êm.
