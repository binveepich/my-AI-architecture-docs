---
name: Task / Bug (DEV -> CLEAN)
about: Standard 3-part issue template following the 7-step Zero-Secret workflow
title: "[fix/feat] "
labels: []
assignees: []
---

## Mô tả
- Hiện tượng lỗi hoặc nhu cầu tính năng:
- Nguyên nhân gốc rễ (nếu là lỗi):
- Phạm vi ảnh hưởng (module/file liên quan):

## Kết quả mong muốn
- Hành vi đúng cần đạt được sau khi sửa/thêm:

## Checklist kiểm thử
- [ ] Đã sửa và chạy test trên `<DEV_DIR>`
- [ ] Đã quét secret bằng `python tools/export_clean.py scan` (`0 hits`)
- [ ] Đã export sang nhánh riêng của `<CLEAN_DIR>` (không commit thẳng `main`)
- [ ] Đã chạy lại test trên `<CLEAN_DIR>`
- [ ] Đã quét PR diff bằng `python tools/export_clean.py scan-pr <PR>` (`0 hits`)
- [ ] Đã cập nhật `03-audit-log-and-roadmap.md` (nếu là thay đổi lớn)
