---
name: Task / Spec / Bug (Two-Track)
about: Mẫu Issue 3 phần cho cả Vế 1 (OPEN-SOURCE) và Vế 2 (PURE-ARCHITECTURE)
title: "[docs/fix/feat] "
labels: []
assignees: []
---

## Mô tả
- **Vế áp dụng**: `[ ] Vế 1: OPEN-SOURCE (DEV → CLEAN)` | `[ ] Vế 2: PURE-ARCHITECTURE (DEV → ARCH-DOCS)`
- Hiện tượng lỗi, nhu cầu tính năng hoặc thay đổi kiến trúc cần cập nhật:
- Nguyên nhân gốc rễ / bối cảnh thiết kế:
- Phạm vi ảnh hưởng (tài liệu / module / hợp đồng liên quan):

## Kết quả mong muốn
- Hành vi hoặc nội dung đặc tả chuẩn cần đạt được sau khi hoàn tất:

## Checklist kiểm thử
- [ ] **Chung**: tuân thủ Zero-Secret (không token, key, ID thật, IP nội bộ, domain thật)
- [ ] **Chung**: thực hiện qua nhánh riêng + PR, không push thẳng lên `main`
- [ ] **Nếu Vế 1 (`OPEN-SOURCE`)**: đã sửa và test trên `<DEV_DIR>`, quét secret `0 hits`, xuất sạch sang nhánh `<CLEAN_DIR>` và chạy lại test
- [ ] **Nếu Vế 2 (`PURE-ARCHITECTURE`)**: đạt quy tắc **3-KHÔNG** (0 file code/script/binary, 0 secret, 0 hướng dẫn vận hành chạy hệ thống)
- [ ] Đã cập nhật `03-audit-log-and-roadmap.md` tương ứng (nếu là thay đổi lớn)
