# 00. Chuẩn Định Dạng & Ranh Giới Bảo Mật "Zero-Executable-Code"

Tài liệu này quy định **những định dạng được phép, có điều kiện và bị cấm tuyệt đối** trong repo `PURE-ARCHITECTURE` (`ARCH-DOCS`), nhằm đảm bảo **không chứa bất kỳ mã thực thi, script ngầm hay hướng dẫn chạy trực tiếp hệ thống nào**.

---

## 1. Hai tổ hợp định dạng khuyên dùng

1. **Tổ hợp tối giản, hiển thị trực tiếp trên GitHub (Mặc định)**:
   - Tài liệu: **Markdown (`.md`)** theo khung **arc42** (12 mục; Mục 07 chỉ giữ tô-pô khái niệm) + **MADR 4.0.0** (Architecture Decision Records).
   - Sơ đồ: **Mermaid (`.mmd` hoặc khối nhúng)** với `securityLevel: 'strict'` (hoặc `'stricter'`).
   - Hợp đồng & Dữ liệu: **OpenAPI 3.2.1** (REST), **AsyncAPI 3.0** (sự kiện), **DBML (`.dbml`)** (mô hình dữ liệu).
2. **Tổ hợp đặc tả quy mô lớn, đa giao thức**:
   - Tài liệu: **AsciiDoc (`.adoc`)** (hỗ trợ `include`, thuộc tính tái sử dụng, tham chiếu chéo bền vững).
   - Sơ đồ: **D2 (`.d2`)** (bố cục mạnh, sạch bề mặt thực thi).
   - Hợp đồng & Dữ liệu: **Protobuf Edition 2024 (`.proto`)** / **Avro (`.avsc`)** (ghi rõ chế độ tương thích `BACKWARD_TRANSITIVE` / `FULL`), **OpenAPI 3.2.1 / Smithy 2.0** (chỉ phần IDL thuần), **DBML** (`TablePartial`, `checks`, `Dep:`).

---

## 2. Bảng kiểm soát định dạng & Bề mặt thực thi ngầm

| Thành phần | Trạng thái | Quy tắc bắt buộc |
|---|---|---|
| `.md`, `.adoc` (không HTML/JS nhúng), `.rst` thuần | **Cho phép** | Chỉ viết văn bản, bảng, tham chiếu chéo, siêu dữ liệu khai báo. Cấm nhúng khối lệnh khởi động/chạy hệ thống. |
| `.mmd` / khối Mermaid | **Có điều kiện** | Bắt buộc `securityLevel: 'strict'` hoặc `'stricter'`; cấm `'loose'`; cấm `click` gọi JS; giữ dưới 50.000 ký tự/sơ đồ. |
| `.d2`, `.dot` | **Cho phép** | Mô hình hóa tĩnh; tránh tham chiếu URL ảnh ngoài nếu cần cô lập. |
| `.puml` (PlantUML) | **Có điều kiện chặt** | Cấm `!function`, `!procedure`, `!if`/`!while`, khối Python preprocessor, `%load_json`, `!include` URL xác thực; chỉ dựng ở chế độ `SANDBOX`. |
| `.dsl` (Structurizr) | **Có điều kiện chặt** | Cấm từ khóa `!script` và mọi file `.groovy`/`.kts`/`.rb`/`.js` đi kèm. |
| `.yaml` / `.json` (OpenAPI 3.2.1, AsyncAPI 3.0, Avro, JSON Schema) | **Cho phép** | Chỉ dùng làm đặc tả hợp đồng tĩnh; không kèm script test hay tệp triển khai. |
| `.proto`, `.smithy`, `.tsp`, `.dbml` | **Có điều kiện** | Chỉ giữ tệp mô hình; **loại bỏ** `package.json`, `node_modules/`, `smithy-build.json`, `tspconfig.yaml` có emitter JS/server, và **cấm** file `.sql` migration thực thi. |
| `.org` (Babel), `.typ` (Typst), `.mdx` (JSX) | **CẤM** | Có cơ chế thực thi mã/script trực tiếp trong tài liệu. |
| Mã nguồn, script, binary & tài liệu vận hành | **CẤM TUYỆT ĐỐI** | Không lưu `src/`, `Dockerfile`, `Makefile`, `*.py`, `*.js`, `*.ts`, `*.go`, `*.sh`, `*.ps1`, `*.sql`, IaC, CI/CD chạy hệ thống, runbook triển khai, lệnh khởi động, `.env` hay credential. |
