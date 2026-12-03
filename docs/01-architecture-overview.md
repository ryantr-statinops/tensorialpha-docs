# 01 — Kiến trúc 5 Services & Luồng dữ liệu

## Tổng quan

TensoriAlpha tách rõ **tầng dữ liệu thời gian thực**, **tầng API phân phối**, **tầng AI/ML**, và **tầng giao diện** thành 5 services độc lập:

1. **Ingestion Service** (`tensorialpha-data-platform`): Hút stream Binance Spot (`BTCUSDT`) đẩy vào Redpanda.
2. **Processing Service** (`tensorialpha-data-platform`): Validate Pydantic v2, tái tạo L2 Order Book, ghi Bronze Parquet & Silver/Gold TimescaleDB.
3. **API / Distribution Service** (`tensorialpha-data-platform`): FastAPI REST + WebSocket làm cổng giao tiếp duy nhất cho bên ngoài.
4. **ML Inference Service** (`tensorialpha-ml`): Chạy PyTorch (`Kronos`) dự báo chuỗi K-line OHLCV.
5. **Frontend** (`tensorialpha-web`): Giao diện Vite + TypeScript hiển thị biểu đồ, sổ lệnh và kết quả dự báo.

---

## Sơ đồ luồng dữ liệu (Hot Path vs. Cold/ML Path)

```mermaid
flowchart TD
    B["Binance Spot WS & REST"] --> S1["1. Ingestion Service"]
    S1 -->|"market.btcusdt.trades / klines / depth-diffs"| RP[("Redpanda")]
    RP --> S2["2. Processing Service"]
    S2 -->|Append-only| BR[("Bronze Parquet")]
    S2 -->|Idempotent Upsert| TS[("Silver/Gold TimescaleDB")]

    TS -->|Historical OHLCV & Trades| S3["3. FastAPI Gateway"]
    RP -.->|Low-latency WS Stream| S3

    S3 <-->|OHLCV Request / Forecast Response| S4["4. Kronos ML Service"]
    S3 <-->|REST + WebSocket| S5["5. Vite + TS Frontend"]
```

---

## Chi tiết từng Service

| Service | Input | Output | Nguyên tắc cốt lõi |
|---|---|---|---|
| **1. Ingestion** | Binance WS (`trade`, `kline_1m`, `depth@100ms`) + REST snapshot | 3 topics trên Redpanda | Backoff/Jitter reconnect, không xử lý nặng trên luồng nhận |
| **2. Processing** | 3 topics Redpanda | Bronze Parquet + TimescaleDB | Chuẩn `Decimal` (`NUMERIC(18,8)`), UTC, L2 Order Book auto-resync |
| **3. API Gateway** | TimescaleDB + Redpanda + Kronos | REST JSON + WebSocket | Điểm truy cập duy nhất cho FE, xử lý CORS & Auth |
| **4. ML Inference** | Chuỗi OHLCV (`lookback` nến) | Quỹ đạo giá/volume dự báo | Tách container riêng để PyTorch không làm nghẽn pipeline real-time |
| **5. Frontend** | REST + WSS từ FastAPI | UI Dashboard trên trình duyệt | Không kết nối trực tiếp tới DB hay Redpanda |
