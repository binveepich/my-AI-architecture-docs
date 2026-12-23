# 01. Cấu trúc Kho Đặc Tả Thuần (`PURE-ARCHITECTURE`) — `<PROJECT_NAME>`

- **Tên dự án**: `<PROJECT_NAME>`
- **Chế độ**: `PURE-ARCHITECTURE` (`DEV → ARCH-DOCS`, Zero-Executable-Code)
- **Mục đích công khai**: Công bố kiến trúc, yêu cầu, quyết định thiết kế, sơ đồ, hợp đồng API/Event và mô hình dữ liệu để chuyên gia/AI đọc hiểu hoặc tự build lại; **source code thương mại được giữ kín tại `<DEV_DIR>`**.

## Cấu trúc thư mục chuẩn của `<ARCH_DOCS_DIR>`

```text
<ARCH_DOCS_DIR>/
├── README.md                 <- Tổng quan phạm vi đặc tả, bản đồ điều hướng & tuyên bố Zero-Executable-Code
├── 01-requirements/          <- Đặc tả yêu cầu hệ thống (ISO/IEC/IEEE 29148:2018: SRS, tác nhân, quy tắc nghiệp vụ, NFR)
├── 02-architecture/          <- 12 mục arc42 ánh xạ ISO/IEC/IEEE 42010:2022 (Mục 07 chỉ giữ tô-pô khái niệm)
├── 03-decisions/             <- Nhật ký quyết định kiến trúc theo MADR 4.0.0 (0000-*.md, YAML RACI, phương án đã loại)
├── 04-diagrams/              <- Sơ đồ ngữ cảnh, thành phần, sequence, state, ER (.d2, .mmd strict, .puml SANDBOX)
├── 05-contracts/
│   ├── http/                 <- Hợp đồng API đồng bộ (OpenAPI 3.2.1 .yaml, không server stub)
│   └── events/               <- Hợp đồng sự kiện & schema evolution (AsyncAPI 3.0 .yaml, .avsc, .proto)
├── 06-data-model/            <- Từ điển dữ liệu, bảng, quan hệ, checks, DiagramView, Dep: (.dbml, không .sql)
└── 07-glossary/              <- Ngôn ngữ thống nhất (ubiquitous language) & ánh xạ thuật ngữ
```
