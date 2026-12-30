# 03 — Hợp đồng Dữ liệu Firestore, GCS & Quy tắc MT5

## Tổng quan

MVP loại bỏ ranh giới FastAPI/Redpanda/Kronos để dùng **2 kênh dữ liệu chính**:
1. **Hot State trên Cloud Firestore (4 Collections):** Phục vụ giám sát realtime từ PWA và điều phối lệnh 1-chạm có kiểm soát.
2. **Cold History Parquet trên GCS / BigQuery:** Lưu lịch sử nến, fills, spread/swap và equity để phân tích dài hạn với chi phí lưu trữ tối thiểu.

```mermaid
sequenceDiagram
    participant MT5 as "MT5 Terminal (mt5linux DEMO)"
    participant BOT as "Local Portfolio Engine & Bridge"
    participant FS as "Cloud Firestore (Hot State)"
    participant GCS as "GCS / BigQuery (Cold Parquet)"
    participant PWA as "Mobile PWA (Firebase Auth)"

    BOT->>MT5: "Fetch closed bars (UTC) & account state"
    BOT->>MT5: "Delta-rebalance orders (DEMO only)"
    BOT->>FS: "Write heartbeats/{node_id} & snapshots/{domain}"
    BOT->>GCS: "Append daily Parquet (fills, spread, swap, equity)"
    PWA->>FS: "Realtime subscribe (read-only)"
    PWA->>FS: "Create commands/{cmd_id} (1-Tap Approve + TTL)"
    BOT->>FS: "Poll commands/{cmd_id} -> Execute -> Ack"
```

---

## 1. Hợp đồng Firestore Hot State (4 Collections)

| Collection | Single-Writer | Nội dung cốt lõi | Ghi chú |
|---|---|---|---|
| `heartbeats/{node_id}` | Local Bridge | `status`, `trade_mode` (`DEMO`), `last_bar_utc`, `mt5_connected`, `updated_at` | Phát hiện node treo / mất kết nối |
| `snapshots/{domain}` | Local Bridge / Cloud Agent | `domain` (`portfolio`, `positions`, `exposure`, `wqb_summary`), `equity`, `drawdown`, `sleeves`, `fx_exposure_8ccy`, `updated_at` | Đọc trực tiếp bởi PWA |
| `alerts/{id}` | Local Bridge / Cloud Agent | `severity` (`info`, `warn`, `critical`), `source`, `message`, `ack`, `created_at` | Kích hoạt thông báo & audit |
| `commands/{cmd_id}` | PWA (tạo) / Bridge (cập nhật status) | `action` (`pause`, `resume`, `kill_switch`, `rebalance_now`), `status` (`pending`, `approved`, `executed`, `expired`, `rejected`), `idempotency_key`, `expires_at`, `created_by_uid` | Bắt buộc **1-chạm Approve + TTL (`expires_at`)**, chống thực thi lặp bằng `idempotency_key` |

---

## 2. Cold History trên GCS / BigQuery

- **Định dạng:** Apache Parquet phân vùng theo ngày (`dt=YYYY-MM-DD`).
- **Dữ liệu lưu trữ:** Equity curve, lịch sử vị thế, fills, **spread và swap thực tế** tại thời điểm khớp lệnh, và Experiment Ledger của WQB (Phase 1C).
- **Truy vấn:** Đọc trực tiếp qua BigQuery External Table hoặc DuckDB/Pandas cục bộ khi cần backtest/audit.

---

## 3. Quy tắc MT5 Cross-Sectional Execution & Reconcile (Phase 1A)

1. **Guardrail `trade_mode == DEMO`:** Bridge và Engine kiểm tra `account_info().trade_mode == ACCOUNT_TRADE_MODE_DEMO` trước mọi chu kỳ; từ chối khởi động hoặc kích hoạt kill-switch nếu sai.
2. **Closed Bar UTC:** Mọi tín hiệu cross-sectional chỉ tính trên **nến đã đóng theo chuẩn UTC** (không dùng tick/nến đang chạy để tránh repaint).
3. **Tách Sleeve theo Asset Class & FX 8-Currency Exposure:**
   - Tách ngân sách rủi ro theo từng sleeve (FX, Metals/Commodities, Indices, Crypto CFD nếu có).
   - Với sleeve **FX**, kiểm soát tổng exposure ròng theo **8 đồng tiền cơ sở** (`USD`, `EUR`, `GBP`, `JPY`, `CHF`, `CAD`, `AUD`, `NZD`) để tránh dồn rủi ro vào một đồng tiền.
4. **Volatility Scaling trước khi làm tròn Lot:**
   - Tính trọng số mục tiêu theo biến động (inverse-volatility / target-vol scaling) **trước**, sau đó mới quy đổi sang khối lượng và làm tròn theo `volume_step` (`0.01` lot) và `volume_min`/`volume_max` của symbol.
5. **Delta-Rebalancing & Reconcile:**
   - Chỉ gửi lệnh chênh lệch (`target_lots - current_lots`) vượt ngưỡng deadband để giảm chi phí spread.
   - Reconcile trạng thái thực tế từ MT5 sau mỗi chu kỳ, ghi nhận **spread và swap thực tế**, và kích hoạt **kill-switch** nếu drawdown hoặc lỗi khớp lệnh vượt ngưỡng.

---

## 4. Hợp đồng Deferred / Optional (Phase 2)

> Các hợp đồng **Binance Spot REST/WSS (`klines`, `depth@100ms`)** và **Kronos ML (`POST /predict`)** đã được chuyển sang trạng thái **Deferred / Optional (Phase 2)** và không triển khai trong MVP.
