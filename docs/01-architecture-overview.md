# 01 — Kiến trúc Hybrid & Luồng dữ liệu

## Tổng quan

TensoriAlpha được thiết kế theo mô hình **Hybrid (Local Execution + Serverless Cloud Control Plane)** để vừa đảm bảo độ tin cậy khi khớp lệnh cục bộ, vừa có thể giám sát từ xa với chi phí gần như bằng `0`:

1. **Local Execution Plane (`tensorialpha-platform` trên Linux):** Chạy MT5 Demo qua Wine (`mt5linux`), tính toán danh mục Cross-Sectional trên closed bar UTC, thực thi delta-rebalancing và đẩy trạng thái ra ngoài qua **Outbound Bridge** (không mở port inbound).
2. **Serverless Cloud Control Plane (GCP + Firebase):** Lưu trạng thái nóng trên **Cloud Firestore**, lịch sử lạnh dạng Parquet trên **GCS / BigQuery**, chạy **Cloud Agent** (Cloud Run + Cloud Scheduler + Gemini API) để phân tích/cảnh báo, và phục vụ giao diện **Vite PWA** qua **Firebase Hosting + Firebase Auth**.
3. **WQB Automation Service (Phase 1C — Độc lập):** Tách hoàn toàn khỏi stack MT5 để tránh xung đột vòng đời và rủi ro; giữ human-in-the-loop tại bước submit alpha.

---

## Sơ đồ kiến trúc Hybrid

```mermaid
flowchart TD
    subgraph LOCAL["Local Linux Host (Wine + mt5linux)"]
        MT5["MT5 Demo Terminal"] <-->|mt5linux IPC| ENG["Cross-Sectional Portfolio Engine"]
        ENG --> KS["Kill-Switch & DEMO Guardrail"]
        ENG --> BR["Outbound Bridge (Single-Writer)"]
    end

    subgraph CLOUD["Serverless Cloud Control Plane"]
        FS[("Cloud Firestore (4 Hot Collections)")]
        GCS[("GCS / BigQuery (Cold Parquet)")]
        SCH["Cloud Scheduler"] -->|Trigger| CR["Cloud Run (Cloud Agent + Gemini API)"]
        CR <--> FS
        PWA["Firebase Hosting (Vite PWA)"] <-->|Firebase Auth + onSnapshot| FS
    end

    subgraph WQB["Phase 1C: WQB Service (Tách độc lập)"]
        WQB_CORE["9-Step Pipeline + Contest YAML + Alpha Gate"]
        HIL["Human-in-the-loop Submit"]
        WQB_CORE --> HIL
    end

    BR -->|Outbound HTTPS: Heartbeats, Snapshots, Alerts| FS
    BR -->|Poll & Ack Commands| FS
    BR -->|Batch Parquet| GCS
    WQB_CORE -.->|Status / Alerts| FS
```

---

## Chi tiết từng thành phần

| Thành phần | Môi trường | Input | Output | Nguyên tắc cốt lõi |
|---|---|---|---|---|
| **1. MT5 Portfolio Engine** | Local Linux (`mt5linux`) | Closed bar UTC từ MT5 | Tín hiệu rebalance, log spread/swap | Tách sleeve theo asset class, FX 8 đồng tiền cơ sở, vol scaling trước `volume_step` `0.01` |
| **2. Outbound Bridge** | Local Linux | State từ Engine + `commands/{cmd_id}` | Ghi Firestore & Cold Parquet | Outbound-only, single-writer, `trade_mode == DEMO`, không lưu credentials lên Cloud |
| **3. Cloud Firestore** | Firebase (Always Free) | Ghi từ Bridge & Cloud Agent | Realtime stream cho PWA | Chỉ 4 collections hot state; TTL và `idempotency_key` cho commands |
| **4. Cloud Agent & Alerts** | Cloud Run + Scheduler + Gemini | Snapshots & Heartbeats | Alerts & tóm tắt rủi ro | `max-instances` giới hạn chi phí; chỉ phân tích & cảnh báo |
| **5. Mobile PWA** | Firebase Hosting + Auth | Firestore realtime | Dashboard + 1-Tap Approve | Read-only mặc định; thao tác nhạy cảm phải qua 1-chạm Approve + TTL |
| **6. WQB Service (1C)** | Độc lập MT5 | Contest YAML + WQB API | Experiment Ledger + Alpha candidates | Alpha Gate chống overfitting/multiple testing; human-in-the-loop khi submit |

> **Ghi chú Deferred (Phase 2):** Redpanda, TimescaleDB 8GB VPS, L2 Order Book, Kronos PyTorch, Windows native MT5 bridge và Option Pricing Charts (Deribit / Tradier) được loại khỏi MVP và chỉ xem xét lại ở Phase 2.
