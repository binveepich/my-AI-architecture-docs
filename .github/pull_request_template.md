## Tóm tắt
- **Vế áp dụng**: `[ ] Vế 1: OPEN-SOURCE` | `[ ] Vế 2: PURE-ARCHITECTURE`
- Mô tả ngắn gọn thay đổi và lý do thực hiện.
- Lưu ý thiết kế hoặc ranh giới cần reviewer chú ý (nếu có).

## Kiểm tra sạch & Ranh giới bảo mật
- [ ] **Zero-Secret**: `0` token, API key, webhook, mật khẩu, ID thật, IP nội bộ, domain thật
- [ ] **Nếu Vế 1 (`OPEN-SOURCE`)**: đã quét secret toàn bộ file sửa/thêm và diff PR (`0 hits`)
- [ ] **Nếu Vế 2 (`PURE-ARCHITECTURE`)**: **0 file code**, **0 bề mặt thực thi ngầm** (không `!script`, không preprocessor PlantUML động, không `org-babel`/`Typst`/`MDX`, không `package.json`/emitter), **0 hướng dẫn chạy hệ thống**
- Danh sách file thay đổi:
  - `path/to/file`

## Kiểm thử / Thẩm định
- `<DEV_DIR>` / `<CLEAN_DIR>` / `<ARCH_DOCS_DIR>`: `<kết quả kiểm tra>`

## Đóng Issue
Closes #<số_issue>
