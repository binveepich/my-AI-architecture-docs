# 02. Quy trình Xuất Bản Đặc Tả Thuần (`PURE-ARCHITECTURE`)

```mermaid
flowchart LR
    A["1. Phát triển & Test nội bộ (DEV)"] --> B["2. Trích xuất Đặc tả thuần"]
    B --> C["3. Kiểm tra 3-KHÔNG (0 Code, 0 Secret, 0 Runbook)"]
    C --> D["4. GitHub Issue"]
    D --> E["5. Nhánh ARCH-DOCS + PR + Merge"]
```

1. **Phát triển & Test nội bộ (`<DEV_DIR>`)**: mọi mã nguồn, cấu hình thật và kiểm thử chạy hoàn toàn ở local/private.
2. **Trích xuất Đặc tả thuần**: chuyển đổi kiến trúc, state machine, invariants, hợp đồng API/Event và mô hình DBML mới nhất sang `<ARCH_DOCS_DIR>` theo đúng chuẩn trong [`00-allowed-formats-and-guardrails.md`](./00-allowed-formats-and-guardrails.md).
3. **Kiểm tra 3-KHÔNG**:
   - **0 file code** (không `.py`, `.js`, `.ts`, `.go`, `.sh`, `.ps1`, `.sql`, `Dockerfile`, ...).
   - **0 secret** (không token, key, ID thật, IP nội bộ, domain thật).
   - **0 hướng dẫn vận hành** (không lệnh chạy hệ thống, không URL/endpoint thật).
4. **GitHub Issue**: tạo Issue mô tả thay đổi kiến trúc/hợp đồng cần cập nhật.
5. **Nhánh `ARCH-DOCS` + PR + Merge**: mở nhánh mới (`docs/...`, `spec/...`), mở PR (`Closes #<issue>`), rà soát diff đảm bảo sạch 100% trước khi merge vào `main`.

---

## Tiêu chí Review PR bắt buộc (`3-KHÔNG`)

Reviewer (người hoặc AI) chỉ được approve/merge PR khi xác nhận đủ 3 mục sau trên toàn bộ `Files changed`:

1. **0 file code / dữ liệu lập trình**: không có tệp nguồn, script, cấu hình biên dịch, `Dockerfile`, `Makefile`, migration `.sql`, hay tệp nhị phân.
2. **0 bề mặt thực thi ngầm**: không dùng `Mermaid loose`/`click`, `!script` Structurizr, `!function`/`!procedure`/Python PlantUML, `org-babel`, `Typst`, `MDX`, hay URL nạp từ xa.
3. **0 hướng dẫn vận hành & 0 secret**: không chứa lệnh khởi động/triển khai, không URL/endpoint thật, không token/key/ID/IP nội bộ.
