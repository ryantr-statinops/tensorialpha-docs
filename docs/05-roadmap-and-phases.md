# 05 — Lộ trình triển khai 4 Giai đoạn

## Tổng quan

Lộ trình MVP được sắp xếp theo thứ tự ưu tiên **Phase 1A → Phase 1B → Phase 1C → Phase 2 (Deferred)** để nhanh chóng có bot chạy thực tế trên MT5 Demo trước khi mở rộng lên Cloud và WQB:

```mermaid
flowchart LR
    P1A["Phase 1A: MT5 Demo Cross-Sectional Bot (Linux Wine mt5linux)"] --> P1B["Phase 1B: Mobile PWA + Cloud Agent + Alerts (Firebase / GCP)"]
    P1B --> P1C["Phase 1C: WQB Automation Service (Độc lập MT5)"]
    P1C --> P2["Phase 2 (Deferred): Option Charts, Win Bridge, Kronos / L2"]
```

---

## Chi tiết từng giai đoạn

### Phase 1A — MT5 Demo Cross-Sectional Bot + Custom Portfolio *(Ưu tiên trước)*
- [ ] Dựng môi trường **Linux + Wine `mt5linux`** và guardrail bắt buộc `trade_mode == DEMO`.
- [ ] Xây dựng Cross-Sectional Engine tính tín hiệu trên **closed bar theo UTC**.
- [ ] Tách **sleeve theo asset class**; với **FX**, kiểm soát exposure theo **8 đồng tiền cơ sở**.
- [ ] Áp dụng **volatility scaling trước khi làm tròn `volume_step` `0.01` lot**.
- [ ] Thực thi **delta-rebalancing**, reconcile vị thế, **log spread/swap thực tế** và tích hợp **kill-switch**.

### Phase 1B — Mobile Monitoring + Cloud Agent + Alerts
- [ ] Thiết lập **Cloud Firestore** (4 collections hot state + Security Rules khóa theo UID) và **GCS/BigQuery** (Cold Parquet).
- [ ] Xây dựng **Outbound Bridge** trên Linux đẩy `heartbeats`, `snapshots`, `alerts` và nhận `commands` có TTL.
- [ ] Triển khai **Cloud Run + Cloud Scheduler + Gemini API** cho Cloud Agent phân tích rủi ro và gửi cảnh báo.
- [ ] Xây dựng & deploy **`tensorialpha-web` (Vite PWA)** lên **Firebase Hosting** với **Firebase Auth** và cơ chế **1-chạm Approve + TTL**.

### Phase 1C — WorldQuant BRAIN (WQB) Automation Service *(Độc lập MT5)*
- [ ] Tách module WQB độc lập khỏi stack MT5 (riêng config, ledger và runtime).
- [ ] Chuẩn hóa **Core Skills + Contest YAML Profile + Experiment Ledger**.
- [ ] Kế thừa pattern **9 bước** từ `Alpha_Stratergy_Agent` và xây dựng **Alpha Gate** chống multiple testing, overfitting và correlation collapse.
- [ ] Giữ **human-in-the-loop** bắt buộc tại bước submit alpha.

### Phase 2 — Deferred / Mở rộng sau MVP
- [ ] **Free Data Option Pricing Charts** (Deribit / Tradier).
- [ ] **Windows native MT5 bridge** (nếu cần tách khỏi Wine Linux).
- [ ] Mở rộng sang các nền tảng alpha khác.
- [ ] **Kronos ML / L2 Order Book** (chỉ kích hoạt nếu có nhu cầu thực tế).
