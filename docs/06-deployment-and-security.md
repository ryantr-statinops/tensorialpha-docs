# 06 — Triển khai, Bảo mật & Kiểm soát Chi phí

## Tổng quan

Hệ thống vận hành theo mô hình **Local Linux + Google AI Pro ($10/tháng GCP credit + Firebase Always Free)**, giữ chi phí thực tế ở mức **`~$0–$5/tháng`** và không cần thuê VPS 8GB 24/7.

```mermaid
flowchart LR
    DEV["Local Linux Host (Wine mt5linux)"] -->|Outbound HTTPS Only| FS["Cloud Firestore (UID-Locked Rules)"]
    DEV -->|Batch Upload| GCS["GCS / BigQuery (Cold Parquet)"]
    USER["Mobile Browser (Vite PWA)"] -->|Firebase Auth| HOST["Firebase Hosting"]
    HOST <-->|Realtime Read / 1-Tap Approve| FS
    SCH["Cloud Scheduler"] --> CR["Cloud Run (max-instances capped + Gemini API)"]
    CR <--> FS
```

---

## 1. Ước tính tài nguyên & Kiểm soát Chi phí

| Thành phần | Hạ tầng | Chi phí dự kiến | Kiểm soát ngân sách |
|---|---|---|---|
| **MT5 Bot & Outbound Bridge** | Local Linux (Wine `mt5linux`) | `$0` (phần cứng sẵn có) | Tắt hoàn toàn nhu cầu VPS 8GB |
| **Vite PWA + Auth + Firestore** | Firebase Always Free Spark/Blaze | `$0` (trong hạn mức free) | Giới hạn document size & tần suất ghi snapshot |
| **Cloud Agent + Scheduler + GCS** | GCP (trừ vào **$10/tháng** Google AI Pro credit) | `~$0 – $5/tháng` | Đặt **Cloud Run `max-instances`** (ví dụ `1–2`) để chặn scale đột biến |
| **Billing Budget Alert** | GCP Billing | — | Bắt buộc cấu hình cảnh báo tại các mốc **$5 / $8 / $10** |

---

## 2. Checklist Bảo mật bắt buộc

1. **Firestore Security Rules khóa theo UID:**
   - Chỉ cho phép đúng **1 UID cá nhân** (`request.auth.uid == "<OWNER_UID>"`) đọc/ghi qua PWA; chặn toàn bộ truy cập ẩn danh hoặc user khác.
   - Ràng buộc schema cơ bản cho `commands/{cmd_id}` (bắt buộc có `idempotency_key` và `expires_at`).
2. **Không lưu Credentials nhạy cảm trong Firestore:**
   - Tuyệt đối **không** lưu mật khẩu/tài khoản MT5 hoặc WQB credentials vào Firestore.
   - Secrets của Local Bridge lưu cục bộ (`.env` quyền `600` / OS keyring); API key của Cloud Agent dùng **GCP Secret Manager**.
3. **Local Bridge Outbound-Only:**
   - Máy Linux chỉ mở kết nối **outbound HTTPS** tới Firestore/GCS; **không mở port inbound** ra Internet, không cần Reverse Proxy hay Cloudflare Tunnel cho local execution.
4. **Guardrail `trade_mode == DEMO`:**
   - Engine và Bridge kiểm tra cứng `trade_mode == DEMO` trước khi gửi bất kỳ lệnh nào tới MT5; nếu phát hiện tài khoản Real sẽ lập tức dừng thực thi và bắn alert `critical`.
5. **Human-in-the-loop (1-Tap Approve & WQB Submit):**
   - Lệnh điều khiển từ PWA phải có **TTL (`expires_at`)** và **1-chạm Approve**; bước submit alpha của WQB (Phase 1C) luôn giữ xác nhận thủ công.
