# 02 — Cấu trúc 3+1 Repo & Quy trình GitHub Project

## Tổng quan

TensoriAlpha áp dụng mô hình **Polyrepo có kiểm soát (3 Repo triển khai + 1 Repo tài liệu)** để tách biệt hoàn toàn môi trường Python Data Engineering, PyTorch ML và Node.js/TypeScript, nhưng vẫn điều phối tập trung trên **1 GitHub Project**.

---

## Sơ đồ quan hệ giữa các Repo

```mermaid
flowchart TB
    PROJ["GitHub Project (Roadmap & Board)"]
    DOCS["tensorialpha-docs (Architecture, Contracts, Roadmap)"]

    DOCS -->|Định nghĩa Contract & Spec| R1["tensorialpha-data-platform (Repo 1: Data + FastAPI)"]
    DOCS -->|Định nghĩa ML Contract| R2["tensorialpha-ml (Repo 2: Kronos)"]
    DOCS -->|Định nghĩa UI Spec & OpenAPI| R3["tensorialpha-web (Repo 3: Vite + TS)"]

    PROJ -.->|Theo dõi Issues| DOCS
    PROJ -.->|Theo dõi Issues| R1
    PROJ -.->|Theo dõi Issues| R2
    PROJ -.->|Theo dõi Issues| R3
```

---

## Vai trò từng Repo

| Repo | Phạm vi quản lý | Lý do tách / gộp |
|---|---|---|
| **tensorialpha-docs** | Tài liệu kiến trúc, Contracts, Roadmap | Nơi chốt thiết kế trước khi code ở các repo triển khai |
| **tensorialpha-data-platform** | Ingestion, Processing, Redpanda, TimescaleDB, FastAPI | 3 service dùng chung Pydantic v2 contracts (`marketstream`) & Docker network |
| **tensorialpha-ml** | Model weights, PyTorch inference, fine-tuning | Tránh xung đột dependency & cô lập tài nguyên RAM/GPU |
| **tensorialpha-web** | Vite, React, TypeScript, Charts | Độc lập vòng đời build/deploy static lên Vercel/Cloudflare Pages |

---

## Quy ước trên GitHub Project

Mọi Issue/Task từ cả 4 repo được gắn vào cùng 1 **GitHub Project** với 3 Custom Fields chuẩn:

- **`Repo`:** `tensorialpha-docs` · `tensorialpha-data-platform` · `tensorialpha-ml` · `tensorialpha-web`
- **`Phase`:** `Phase 1: FastAPI` · `Phase 2: Vite UI` · `Phase 3: Kronos ML` · `Phase 4: Deploy`
- **`Priority`:** `P0 (Core)` · `P1 (Important)` · `P2 (Nice-to-have)`
