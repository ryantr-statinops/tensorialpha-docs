# 05 — Lộ trình triển khai 4 Phase

## Tổng quan

Lộ trình được chia thành **4 Phase tuần tự** (khớp với cột `Phase` trên GitHub Project) để mỗi giai đoạn đều có sản phẩm chạy được ngay:

```mermaid
flowchart LR
    P1["Phase 1: FastAPI Gateway (tensorialpha-data-platform Sprint 6)"] --> P2["Phase 2: Web Terminal (tensorialpha-web)"]
    P2 --> P3["Phase 3: ML Forecasting (tensorialpha-ml / Kronos)"]
    P3 --> P4["Phase 4: Production Deploy & Security"]
```

---

## Chi tiết các Phase (Mapping sang GitHub Issues)

### Phase 1 — Data Distribution API (`tensorialpha-data-platform`)
- [ ] Thiết kế FastAPI app & cấu hình `CORSMiddleware` cho Vite origin.
- [ ] Implement REST endpoints: `/health`, `/klines`, `/orderbook/snapshot`.
- [ ] Implement WebSocket `/ws/v1/market/{symbol}` đẩy stream `trade` và `depth`.
- [ ] Bổ sung script backfill nến lịch sử từ Binance REST vào TimescaleDB (đảm bảo đủ `lookback` cho Kronos).

### Phase 2 — Web Terminal (`tensorialpha-web`)
- [ ] Khởi tạo Vite + React + TypeScript + Tailwind + `shadcn/ui`.
- [ ] Sinh types tự động bằng `openapi-typescript` từ FastAPI.
- [ ] Dựng biểu đồ nến K-line với `lightweight-charts`.
- [ ] Dựng bảng L2 Order Book + Trade Tape dùng Zustand + throttle `100ms–250ms`.

### Phase 3 — ML Forecasting (`tensorialpha-ml`)
- [ ] Khởi tạo repo `tensorialpha-ml` với PyTorch + Kronos (`Kronos-mini` / `Kronos-small`).
- [ ] Xây dựng `POST /predict` nhận OHLCV window và trả về chuỗi dự báo.
- [ ] Nối endpoint `POST /api/v1/forecast` từ `tensorialpha-data-platform` FastAPI sang `tensorialpha-ml`.
- [ ] Vẽ đường dự báo (và dải xác suất) lên `lightweight-charts` ở `tensorialpha-web`.

### Phase 4 — Triển khai & Bảo mật (`All Repos`)
- [ ] Chạy stack `tensorialpha-data-platform` + `tensorialpha-ml` trên VPS 24/7.
- [ ] Deploy `tensorialpha-web` lên Cloudflare Pages / Vercel (hoặc Nginx).
- [ ] Cấu hình HTTPS, đổi mật khẩu Grafana và bật xác thực truy cập cá nhân.
