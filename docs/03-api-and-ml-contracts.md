# 03 — Hợp đồng giao tiếp API & ML (Contracts)

## Tổng quan

Mọi giao tiếp giữa 3 repo triển khai chỉ đi qua **2 ranh giới hợp đồng chính**:
1. **Frontend ↔ FastAPI (`tensorialpha-data-platform`):** REST JSON + WebSocket (giữ số tài chính dạng `string`).
2. **FastAPI ↔ ML Service (`tensorialpha-ml`):** HTTP JSON nội bộ nhận chuỗi OHLCV và trả về chuỗi dự báo Kronos.

```mermaid
sequenceDiagram
    participant FE as "Vite Frontend"
    participant API as "FastAPI Gateway"
    participant DB as "TimescaleDB / Redpanda"
    participant ML as "Kronos ML Service"

    FE->>API: "GET /api/v1/klines?symbol=BTCUSDT&interval=1m&limit=400"
    API->>DB: "Query OHLCV"
    DB-->>API: "Rows (NUMERIC -> string)"
    API-->>FE: "JSON OHLCV[]"

    FE->>API: "WSS /ws/v1/market/BTCUSDT"
    DB-->>API: "Trade & L2 Depth Updates"
    API-->>FE: "Realtime JSON Frames"

    FE->>API: "POST /api/v1/forecast (lookback=400, pred_len=24)"
    API->>ML: "POST /predict (OHLCV window)"
    ML-->>API: "Predicted OHLCV + Quantiles"
    API-->>FE: "Forecast JSON"
```

---

## 1. Hợp đồng FastAPI ↔ Frontend (`tensorialpha-data-platform` Sprint 6)

### REST Endpoints dự kiến
| Endpoint | Mục đích | Ghi chú |
|---|---|---|
| `GET /api/v1/health` | Kiểm tra trạng thái API, DB, Redpanda | Trả HTTP 200/503 |
| `GET /api/v1/klines` | Lấy nến lịch sử (`symbol`, `interval`, `limit`) | Dữ liệu chuẩn UTC |
| `GET /api/v1/orderbook/snapshot` | Lấy snapshot L2 Order Book hiện tại | Top Bids/Asks |
| `POST /api/v1/forecast` | Gọi `tensorialpha-ml` dự báo tương lai | Cache ngắn hạn theo nến đóng |

### WebSocket Stream (`/ws/v1/market/{symbol}`)
- Kênh `trade`: `{ "type": "trade", "ts": 1733240000000, "price": "96500.10", "qty": "0.02500000", "side": "buy" }`
- Kênh `depth`: `{ "type": "depth", "ts": 1733240000100, "bids": [["96500.00", "1.20"]], "asks": [["96501.00", "0.85"]] }`
- **Quy tắc Precision:** Giá và khối lượng truyền qua JSON dưới dạng **`string`** để không mất độ chính xác của `Decimal` ở tầng Python.

---

## 2. Hợp đồng FastAPI ↔ Kronos ML (`tensorialpha-ml`)

- **Input (`POST /predict`):**
  - `symbol`: `"BTCUSDT"`
  - `interval`: `"1m"` (hoặc `"5m"`, `"15m"`, `"1h"`)
  - `candles`: Mảng `lookback` nến (khuyến nghị `400`–`512` nến) gồm `timestamp` (UTC), `open`, `high`, `low`, `close`, `volume`.
  - `pred_len`: Số nến cần dự báo (ví dụ `24`).
  - `sample_count`: Số đường Monte Carlo (ví dụ `1` cho point forecast, `10`–`20` cho dải xác suất).
- **Output:**
  - Mảng `predictions` có độ dài `pred_len` với `timestamp`, `open`, `high`, `low`, `close`, `volume` (và `p10`/`p50`/`p90` nếu bật multi-sample).
- **Lưu ý ranh giới kiểu dữ liệu:** `tensorialpha-ml` chuyển đổi `string`/`Decimal` sang `float` tại adapter đầu vào của PyTorch, không thay đổi chuẩn `Decimal` của `tensorialpha-data-platform`.
