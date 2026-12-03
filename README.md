# TensoriAlpha — Quant Market Data & Forecasting Platform

**TensoriAlpha** là hệ sinh thái Quant cá nhân gồm **5 Services** chạy trên **3 Repo triển khai** (+ 1 Repo tài liệu tổng quan này), kết hợp:
- **Real-time Market Data Engineering** (`tensorialpha-data-platform`, engine lõi `marketstream` — Binance Spot `BTCUSDT`, Redpanda, L2 Order Book, Medallion Parquet/TimescaleDB).
- **AI Time-Series Forecasting** (`Kronos` — Foundation model dự báo chuỗi K-line OHLCV).
- **Interactive Web Terminal** (`Vite + TypeScript` — biểu đồ nến, L2 Order Book & đường dự báo).

---

## Kiến trúc tổng thể (5 Services · 3 Repos)

```mermaid
flowchart LR
    EXT["Binance Spot (WS & REST)"] -->|WS & REST| S1

    subgraph R1["Repo 1: tensorialpha-data-platform"]
        S1["1. Ingestion Service"] -->|aiokafka| RP[("Redpanda (3 Topics)")]
        RP -->|aiokafka| S2["2. Processing Service (L2 Order Book)"]
        S2 -->|Append| BR[("Bronze Parquet")]
        S2 -->|Upsert| TS[("Silver/Gold TimescaleDB")]
        TS -->|SQL| S3["3. API Gateway (FastAPI REST + WS)"]
        RP -.->|Stream| S3
    end

    subgraph R2["Repo 2: tensorialpha-ml"]
        S4["4. ML Inference (Kronos PyTorch)"]
    end

    subgraph R3["Repo 3: tensorialpha-web"]
        S5["5. Frontend (Vite + TypeScript)"]
    end

    S3 <-->|HTTP / OHLCV & Forecast| S4
    S5 <-->|HTTPS REST & WSS| S3
```

---

## Bản đồ Repositories

| Repo | Vai trò | Tech Stack chính | Trạng thái |
|---|---|---|---|
| **tensorialpha-docs** *(Repo này)* | Kiến trúc tổng thể, Contracts, Roadmap | Markdown, Mermaid, GitHub Projects | Đang hoạt động |
| **[tensorialpha-data-platform](https://github.com/ryantr-statinops/tensorialpha-data-platform)** | Data Platform (Ingestion, Processing, FastAPI) | Python 3.11+, `asyncio`, Redpanda, Pydantic v2, TimescaleDB, FastAPI | MVP (Sprints 1–5) · Chờ Sprint 6 |
| **tensorialpha-ml** | ML Forecasting Service (tích hợp Kronos) | Python, PyTorch, Hugging Face (`Kronos`), FastAPI | Dự kiến (Phase 3) |
| **tensorialpha-web** | Personal Web Terminal | Vite, React, TypeScript, Tailwind, `lightweight-charts`, Zustand | Dự kiến (Phase 2) |

---

## Tài liệu chi tiết

1. [01 — Kiến trúc 5 Services & Luồng dữ liệu](docs/01-architecture-overview.md)
2. [02 — Cấu trúc 3+1 Repo & Quy trình GitHub Project](docs/02-repo-topology-and-sync.md)
3. [03 — Hợp đồng giao tiếp API & ML (Contracts)](docs/03-api-and-ml-contracts.md)
4. [04 — Đặc tả Frontend (Vite + TypeScript)](docs/04-frontend-spec-vite-ts.md)
5. [05 — Lộ trình triển khai 4 Phase](docs/05-roadmap-and-phases.md)
6. [06 — Triển khai, Bảo mật & Tài nguyên](docs/06-deployment-and-security.md)
