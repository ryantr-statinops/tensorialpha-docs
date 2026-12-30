# 04 — Đặc tả Frontend PWA (Vite + TypeScript)

## Tổng quan

`tensorialpha-web` là ứng dụng **Mobile-friendly Progressive Web App (PWA)** xây bằng **Vite + React + TypeScript**, deploy lên **Firebase Hosting**. Giao diện đọc realtime trực tiếp từ **Cloud Firestore** (bảo vệ bởi **Firebase Auth**), tập trung vào giám sát danh mục **Custom MT5 Portfolio** và xử lý **Alerts / 1-Tap Approve**.

---

## Stack lựa chọn

| Thành phần | Công nghệ | Lý do |
|---|---|---|
| **Build & Lang** | Vite + React + TypeScript + `vite-plugin-pwa` | Cài đặt gọn trên điện thoại (Add to Home Screen), type-safe |
| **Styling** | Tailwind CSS + `shadcn/ui` | Responsive mobile-first, Dark Mode tối ưu đọc nhanh |
| **Auth & Data** | Firebase Auth + Cloud Firestore SDK (`onSnapshot`) | Realtime sync không cần vận hành backend FastAPI/WebSocket riêng |
| **Charts** | Recharts / SVG nhẹ (hoặc `lightweight-charts` nếu cần) | Hiển thị Equity Curve & Drawdown mượt trên mobile |

---

## Luồng dữ liệu trong PWA

```mermaid
flowchart LR
    AUTH["Firebase Auth (Single UID)"] --> FS["Cloud Firestore (onSnapshot)"]
    FS --> PORT["Custom MT5 Portfolio View (Equity, DD, Positions, Exposure, Heartbeat)"]
    FS --> ALERT["Alerts Feed (Cloud Agent & Bridge)"]
    PORT --> CMD["1-Tap Approve + TTL (commands/{cmd_id})"]
    CMD -->|Write with idempotency_key + expires_at| FS
```

---

## Các màn hình & Quy tắc kỹ thuật

1. **Custom MT5 Portfolio (Read-only Monitor):**
   - Hiển thị **Equity Curve**, **Drawdown**, danh sách **Positions** đang mở, **Exposure theo sleeve / 8 đồng tiền FX**, và **Heartbeat** của node Linux (`last_bar_utc`, `trade_mode == DEMO`).
2. **Alerts & Cloud Agent Feed:**
   - Hiển thị cảnh báo từ Local Bridge và Cloud Agent (Gemini API), cho phép đánh dấu đã đọc (`ack`).
3. **1-Chạm Approve + TTL cho lệnh nhạy cảm:**
   - Mặc định PWA chỉ đọc (**read-only**).
   - Mọi lệnh thay đổi trạng thái bot (như `kill_switch`, `pause`, `resume`, `rebalance_now`) phải qua **hộp thoại xác nhận 1-chạm**, gắn **`idempotency_key`** và **`expires_at` (TTL ngắn)** khi ghi vào `commands/{cmd_id}`.
4. **Tính năng Deferred (Phase 2):**
   - Biểu đồ nến L2 Order Book và Option Pricing Charts (Deribit / Tradier) được dời sang Phase 2.
