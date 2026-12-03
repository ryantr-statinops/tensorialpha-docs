# 04 — Đặc tả Frontend (Vite + TypeScript)

## Tổng quan

`tensorialpha-web` là ứng dụng **Single-Page Application (SPA)** xây bằng **Vite + React + TypeScript**, đóng vai trò là **Presentation Layer** thay thế/bổ sung cho Streamlit UI, tập trung vào trải nghiệm biểu đồ mượt và hiển thị real-time.

---

## Stack lựa chọn

| Thành phần | Công nghệ | Lý do |
|---|---|---|
| **Build & Lang** | Vite + React + TypeScript | Build nhanh, static output gọn, type-safe |
| **Styling** | Tailwind CSS + shadcn/ui | Dựng giao diện Dark Mode terminal nhanh |
| **Financial Chart** | TradingView `lightweight-charts` | Render Canvas 60fps, hỗ trợ nến + volume + đường dự báo |
| **REST State** | TanStack Query | Quản lý cache, loading, retry cho dữ liệu lịch sử & Kronos |
| **Realtime State** | Zustand | Quản lý WebSocket stream tách khỏi vòng render nặng |
| **Contract Sync** | `openapi-typescript` | Tự sinh TypeScript types từ FastAPI OpenAPI |

---

## Luồng dữ liệu trong Frontend

```mermaid
flowchart LR
    API["FastAPI (REST + WS)"] -->|REST JSON| TQ["TanStack Query (Klines & Forecast)"]
    API -->|WS 100ms| ZS["Zustand Store + Throttle (100-250ms)"]
    TQ --> CHART["Lightweight Charts (Candles + Kronos Line)"]
    ZS --> CHART
    ZS --> OB["L2 Order Book & Trade Tape"]
```

---

## Quy tắc kỹ thuật bắt buộc trên Frontend

1. **Không dùng `number` để tính toán tiền/giá:** Giữ giá trị từ API dưới dạng `string` khi hiển thị; nếu cần tính spread/tổng tiền thì dùng `decimal.js` (hoặc `big.js`), chỉ ép `number` ở bước nạp vào `lightweight-charts`.
2. **Throttle WebSocket UI:** Dữ liệu `depth@100ms` và `trade` gom cập nhật theo `requestAnimationFrame` hoặc chu kỳ `100ms–250ms` để tránh re-render DOM liên tục.
3. **Chỉ gọi 1 Backend:** Toàn bộ request REST/WSS chỉ trỏ về `VITE_API_BASE_URL` (FastAPI Gateway), không gọi trực tiếp sang `tensorialpha-ml`.
