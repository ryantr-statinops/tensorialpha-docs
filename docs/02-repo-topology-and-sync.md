# 02 — Cấu trúc Repo & Quy trình GitHub Project

## Tổng quan

TensoriAlpha tổ chức theo mô hình **Polyrepo gọn nhẹ**, tách biệt rõ phần **tài liệu thiết kế**, **lõi thực thi Python (Local + WQB)** và **giao diện PWA (TypeScript)**, nhưng điều phối chung trên **1 GitHub Project**.

---

## Sơ đồ quan hệ giữa các Repo / Module

```mermaid
flowchart TB
    PROJ["GitHub Project (Roadmap & Board)"]
    DOCS["tensorialpha-docs (Architecture, Contracts, Roadmap)"]

    DOCS -->|Định nghĩa Contracts & MT5 Rules| R1["tensorialpha-platform (Local MT5 Bot + Outbound Bridge + WQB Module)"]
    DOCS -->|Định nghĩa PWA Spec & Firestore Rules| R2["tensorialpha-web (Vite PWA trên Firebase Hosting)"]

    PROJ -.->|Issues| DOCS
    PROJ -.->|Issues| R1
    PROJ -.->|Issues| R2
```

---

## Vai trò từng Repo & Module

| Repo / Module | Phạm vi quản lý | Ghi chú kiến trúc |
|---|---|---|
| **tensorialpha-docs** | Tài liệu kiến trúc, Firestore/MT5 Contracts, Roadmap, Security | Nơi chốt thiết kế trước khi code |
| **tensorialpha-platform** | **Phase 1A:** MT5 `mt5linux` bridge, Cross-Sectional Portfolio Engine, Outbound Cloud Sync<br>**Phase 1C:** Module `wqb` tách độc lập (Core Skills, Contest YAML, Ledger, Alpha Gate) | Tách riêng entrypoint & dependency giữa MT5 và WQB để không ảnh hưởng lẫn nhau |
| **tensorialpha-web** | **Phase 1B:** Vite + React + TypeScript Mobile-friendly PWA, Firebase Auth & Firestore SDK | Deploy static lên Firebase Hosting (Always Free) |
| *Deferred / Archived* | `tensorialpha-data-platform` (Redpanda/TimescaleDB), `tensorialpha-ml` (Kronos PyTorch) | Loại khỏi MVP; giữ ở trạng thái tham khảo cho Phase 2 nếu cần |

---

## Quy ước trên GitHub Project

Mọi Issue/Task được gắn vào cùng 1 **GitHub Project** với 3 Custom Fields chuẩn:

- **`Repo`:** `tensorialpha-docs` · `tensorialpha-platform` · `tensorialpha-web`
- **`Phase`:** `Phase 1A: MT5 Bot` · `Phase 1B: Cloud & PWA` · `Phase 1C: WQB Service` · `Phase 2: Deferred`
- **`Priority`:** `P0 (Core)` · `P1 (Important)` · `P2 (Nice-to-have)`
