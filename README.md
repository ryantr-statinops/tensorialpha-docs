# TensoriAlpha — Personal Quant & Trading OS

**TensoriAlpha** là hệ điều hành Quant & Trading cá nhân theo kiến trúc **Hybrid (Local Execution + Serverless Cloud Control Plane)**, tối ưu chi phí vận hành (`~$0–$5/tháng`) bằng **Google AI Pro** ($10/tháng GCP credit + Firebase Always Free).

Hệ thống loại bỏ các thành phần nặng hạ tầng khỏi MVP (Redpanda, TimescaleDB 8GB VPS, L2 Order Book, Kronos PyTorch) để tập trung vào:
- **Phase 1A — Local Execution & Quant Core** (`tensorialpha-platform`): Bot giao dịch **MT5 Demo Cross-Sectional + Custom Portfolio** chạy trên **Linux (Wine `mt5linux`)**.
- **Phase 1B — Serverless Cloud Control Plane & Mobile PWA** (`tensorialpha-web` + GCP/Firebase): Giám sát read-only trên di động, Cloud Agent (Gemini API) và cảnh báo realtime qua Firestore.
- **Phase 1C — WorldQuant BRAIN (WQB) Automation Service**: Module tách độc lập khỏi stack MT5, kế thừa pattern 9 bước từ `Alpha_Stratergy_Agent` kèm Alpha Gate và human-in-the-loop khi submit.

---

## Kiến trúc tổng thể Hybrid

```mermaid
flowchart LR
    subgraph LOCAL["Local Linux Host (Outbound-Only)"]
        MT5["MT5 Terminal (Wine + mt5linux, DEMO)"]
        BOT["Cross-Sectional Portfolio Engine"]
        BRIDGE["Outbound Sync & Command Worker"]
        MT5 <-->|Local IPC| BOT
        BOT <--> BRIDGE
    end

    subgraph CLOUD["Serverless Cloud Control Plane (GCP / Firebase)"]
        FS[("Cloud Firestore (Hot State: 4 Collections)")]
        GCS[("GCS / BigQuery (Cold History Parquet)")]
        CR["Cloud Run + Cloud Scheduler (Cloud Agent / Gemini API)"]
        PWA["Firebase Hosting (Vite PWA) + Firebase Auth"]
        CR <--> FS
        CR --> GCS
        PWA <-->|Realtime Read / 1-Tap Approve| FS
    end

    subgraph WQB["Phase 1C: WQB Automation Service (Độc lập)"]
        WQB_SVC["Core Skills + Contest YAML + Ledger + Alpha Gate"]
    end

    BRIDGE -->|Outbound HTTPS / Single-Writer| FS
    BRIDGE -->|Append Parquet| GCS
    WQB_SVC -.->|Alerts / Summary| FS
```

---

## Bản đồ Repositories & Modules

| Repo / Module | Vai trò | Tech Stack chính | Trạng thái |
|---|---|---|---|
| **tensorialpha-docs** *(Repo này)* | Kiến trúc tổng thể, Contracts, Roadmap | Markdown, Mermaid, GitHub Projects | Đang hoạt động |
| **tensorialpha-platform** | Local MT5 Bot, Outbound Bridge, và WQB Automation (Phase 1C) | Python 3.11+, `mt5linux` (Wine), Pandas/NumPy, Firestore SDK, Parquet | **Phase 1A (Ưu tiên)** |
| **tensorialpha-web** | Mobile-friendly PWA Monitor & 1-Tap Approve | Vite, React, TypeScript, Tailwind, Firebase SDK | **Phase 1B** |
| **WQB Automation Service** | Tự động hóa nghiên cứu alpha WorldQuant BRAIN (độc lập MT5) | Python, Contest YAML Profile, Experiment Ledger, Alpha Gate | **Phase 1C** |
| *Legacy / Deferred* | `tensorialpha-data-platform` (Redpanda/TimescaleDB), `tensorialpha-ml` (Kronos) | Redpanda, TimescaleDB, PyTorch | **Phase 2 (Deferred)** |

---

## Tài liệu chi tiết

1. [01 — Kiến trúc Hybrid & Luồng dữ liệu](docs/01-architecture-overview.md)
2. [02 — Cấu trúc Repo & Quy trình GitHub Project](docs/02-repo-topology-and-sync.md)
3. [03 — Hợp đồng Dữ liệu Firestore, GCS & Quy tắc MT5](docs/03-api-and-ml-contracts.md)
4. [04 — Đặc tả Frontend PWA (Vite + TypeScript)](docs/04-frontend-spec-vite-ts.md)
5. [05 — Lộ trình triển khai 4 Giai đoạn (1A → 1B → 1C → 2)](docs/05-roadmap-and-phases.md)
6. [06 — Triển khai, Bảo mật & Kiểm soát Chi phí](docs/06-deployment-and-security.md)
