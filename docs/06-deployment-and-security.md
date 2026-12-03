# 06 — Triển khai, Bảo mật & Tài nguyên

## Tổng quan

Để TensoriAlpha hoạt động như một trang web cá nhân 24/7, hệ thống áp dụng mô hình **Deploy Hybrid**:
- **Frontend (`tensorialpha-web`):** Build thành static files, host trên **Cloudflare Pages / Vercel** (hoặc Nginx).
- **Backend & Data (`tensorialpha-data-platform` + `tensorialpha-ml`):** Chạy qua Docker trên **VPS / Home Server**.

```mermaid
flowchart LR
    USER["Trình duyệt cá nhân"] -->|HTTPS| CDN["Cloudflare Pages / Vercel (Vite Static)"]
    USER -->|HTTPS & WSS| EDGE["Reverse Proxy + Auth (Cloudflare Tunnel / Caddy)"]
    EDGE --> API["FastAPI Gateway (tensorialpha-data-platform)"]
    API --> CORE["Ingestion + Redpanda + Processing + TimescaleDB"]
    API --> ML["Kronos ML Container (tensorialpha-ml)"]
```

---

## 1. Ước tính tài nguyên VPS

| Thành phần | RAM ước tính | Ghi chú |
|---|---|---|
| **tensorialpha-data-platform Core** (Ingestion, Processing, Redpanda, TimescaleDB, Prometheus, Grafana) | ~3.0 – 4.5 GB | Chạy liên tục 24/7 |
| **FastAPI Gateway** | ~0.3 – 0.5 GB | Nhẹ, phụ thuộc lượng kết nối WS |
| **Kronos ML** (`Kronos-mini` 4.1M / `small` 24.7M trên CPU/GPU) | ~1.5 – 3.5 GB | Nên tách container, đặt memory limit |
| **Khuyến nghị tổng VPS** | **8 GB RAM / 4 vCPU** | Tối thiểu 4 GB RAM nếu chưa bật Kronos |

---

## 2. Checklist Bảo mật trước khi mở Internet

1. **Không mở port nội bộ ra ngoài:** Đóng hoàn toàn port của Redpanda (`9092`/`19092`), TimescaleDB (`5432`), và `tensorialpha-ml` khỏi public internet — chỉ mở cổng qua Reverse Proxy (HTTPS/WSS).
2. **Bảo vệ truy cập:** Đặt lớp xác thực trước web/API (ví dụ **Cloudflare Access** hoặc Bearer Token/JWT trên FastAPI) và đổi mật khẩu mặc định của Grafana (`admin`/`admin`).
3. **CORS chặt chẽ:** Chỉ cho phép origin của domain `tensorialpha-web` trong `CORSMiddleware` của FastAPI (không dùng `*` ở môi trường production).
4. **Giới hạn tải ML:** Đặt rate-limit hoặc cache cho `/api/v1/forecast` để tránh trigger inference liên tục làm quá tải CPU/RAM.
