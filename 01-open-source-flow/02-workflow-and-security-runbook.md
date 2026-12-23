# 02. Quy trình Làm việc 7 Bước (`OPEN-SOURCE`)

```mermaid
flowchart LR
    A["1. DEV + Test"] --> B["2. Secret Scan (0 hits)"]
    B --> C["3. GitHub Issue"]
    C --> D["4. Nhánh CLEAN + Test + PR"]
    D --> E["5. Scan PR Diff & Merge"]
    E --> F["6. Pack Zip & Release b<N>"]
    F --> G["7. Đồng bộ Host (nếu yêu cầu)"]
```

1. **DEV + Test**: mọi thay đổi và unit test thực hiện trên `<DEV_DIR>/`. Code/comment/commit dùng **tiếng Anh**; trao đổi/Issue/PR dùng **tiếng Việt**.
2. **Quét Secret (`0 hits`)**: kiểm tra toàn bộ file sửa/thêm, áp dụng `TRANSFORMS` (thay domain/ID thật sang giá trị mẫu).
3. **Tạo GitHub Issue**: 3 phần (`Mô tả`, `Kết quả mong muốn`, `Checklist kiểm thử`).
4. **Nhánh CLEAN + Test + PR**: checkout nhánh mới từ `main`, copy file sạch từ `DEV`, chạy full test, push và mở PR (`Closes #<issue>`). Cấm push thẳng `main`.
5. **Quét PR Diff & Merge**: xác nhận `0 hits` trên diff PR trước khi merge, sau đó kéo `main` và xóa nhánh tạm.
6. **Đóng gói Release `b<N>`**: tăng bậc `+1/+2/+3` theo độ phức tạp; xuất `.zip` từ `git archive` của `CLEAN`, quét secret trong `.zip` (`0 hits`), tính SHA-256.
7. **Đồng bộ Host (tùy chọn)**: chỉ chạy khi người dùng yêu cầu rõ ràng; copy từ `<DEV_DIR>`, không đè `config/`/`data/`.
