# 02. Mạng Công Việc PDM, Đường Găng (CPM) Và Xác Suất Hoàn Thành (PERT–CPM)

| Thuộc tính tài liệu | Nội dung |
| :--- | :--- |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`) |
| **Nhóm thực hiện** | `nhom01-66httt2` — GVHD: `TS. Đỗ Oanh Cường` |
| **Đề tài NCKH** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (DENSO Việt Nam) |
| **Người thực hiện (`R`)** | Nguyễn Hữu Thái Bảo (`@thaibao138`, MSV: `2251172248` — `Dev/QA & Planning`) |
| **Người phê duyệt (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM`) |
| **Phạm vi** | `42/42` gói WBS Cấp 3 In-Scope (`Issues #3–#46`), kế thừa 100% `Duration D`, `σ_D` và `Predecessors` từ [01_quan_he_phu_thuoc_va_thoi_luong.md](01_quan_he_phu_thuoc_va_thoi_luong.md) |
| **Phiên bản** | `v2.0` — Ngày cập nhật: `22/12/2026` *(đồng bộ 100% với tệp `01_` của An và tệp `03_` của Hiếu)* |

---

## 1. Dữ Liệu Đầu Vào & Quy Ước Tính CPM

| Thông số đầu vào | Giá trị chuẩn hóa |
| :--- | :---: |
| **Ngày bắt đầu (`t = 0`)** | `2026-11-02` (Thứ Hai, Tuần 1) |
| **Ngày kết thúc kế hoạch** | `2026-12-27` (Chủ Nhật, Tuần 8) |
| **Thời lượng kế hoạch ($T_{\text{mục tiêu}}$)** | **`56` ngày lịch** (`8` tuần, tính cả T7/CN) |
| **Tổng số gói WBS Cấp 3** | **`42/42` gói** (`Issues #3–#46`, `0` Out-of-Scope) |
| **Tổng nỗ lực cơ sở (PERT v3.0)** | **`294,65` giờ công** (quy tròn GitHub Projects: **`295` giờ**) |
| **Quỹ giờ khả dụng** | **`9,00` giờ/tuần/người** (`72,00h/người`, **`360,00h` toàn nhóm**) |
| **Số cạnh phụ thuộc PDM** | **`61` cạnh** (`59` cạnh `FS`, `02` cạnh `SS+1d` là `2.3→2.4` và `6.4→6.5`) |
| **Kiểm chứng đồ thị DAG** | Duyệt topo Kahn: **`42/42` đỉnh**, **`0` vòng lặp**, **`0` nút mồ côi** |

### 1.1. Công thức duyệt xuôi, duyệt ngược và độ dự trữ
- **Duyệt xuôi (Forward Pass):**
  - Công việc khởi đầu (`WBS-1.1`): $ES = 0$, $EF = ES + D$.
  - Quan hệ `FS`: $ES_j = \max(EF_i + \text{Lag}_{ij})$.
  - Quan hệ `SS`: $ES_j = \max(ES_i + \text{Lag}_{ij})$.
  - Thời lượng dự án: $T_{\text{dự án}} = \max(EF_i) = \mathbf{56}$ ngày lịch.
- **Duyệt ngược (Backward Pass):**
  - Công việc kết thúc (`WBS-1.4`): $LF = T_{\text{dự án}} = 56$, $LS = LF - D$.
  - Quan hệ `FS`: $LS_i = \min(LS_j - D_i - \text{Lag}_{ij})$.
  - Quan hệ `SS`: $LS_i = \min(LS_j - \text{Lag}_{ij})$.
- **Độ dự trữ (Float / Slack):**
  - $TF_i = LS_i - ES_i = LF_i - EF_i$.
  - $FF_i = \min_{j \in \text{Succ}(i)} \bigl(\text{dư giữa } ES_j \text{ và ràng buộc cạnh } (i, j)\bigr)$ — bảo đảm $0 \le FF_i \le TF_i$.
- **Quy ước ngày lịch Inclusive:** `Start Date = 2026-11-02 + ES`, `Target Date = 2026-11-02 + EF - 1`.

---

## 2. Bảng Tính CPM Đầy Đủ (42/42 Gói WBS Cấp 3)

| Mã WBS | D (ngày) | $\sigma_D$ (ngày) | Predecessors | ES | EF | LS | LF | Total Float (TF) | Free Float (FF) | Găng (TF = 0)? | Start Date | Target Date |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `WBS-1.1` | 2 | 0,20 | — | 0 | 2 | 0 | 2 | **0** | 0 | **Có** | `2026-11-02` | `2026-11-03` |
| `WBS-1.2` | 3 | 0,40 | `1.1 (FS)` | 2 | 5 | 7 | 10 | 5 | 0 | Không | `2026-11-04` | `2026-11-06` |
| `WBS-1.3` | 44 | 0,00 | `1.2 (FS)` | 5 | 49 | 10 | 54 | 5 | 5 | Không | `2026-11-07` | `2026-12-20` |
| `WBS-1.4` | 2 | 0,20 | `8.5 (FS)`, `1.3 (FS)` | 54 | 56 | 54 | 56 | **0** | 0 | **Có** | `2026-12-26` | `2026-12-27` |
| `WBS-2.1` | 2 | 0,33 | `1.1 (FS)` | 2 | 4 | 2 | 4 | **0** | 0 | **Có** | `2026-11-04` | `2026-11-05` |
| `WBS-2.2` | 2 | 0,27 | `2.1 (FS)` | 4 | 6 | 14 | 16 | 10 | 0 | Không | `2026-11-06` | `2026-11-07` |
| `WBS-2.3` | 2 | 0,33 | `2.2 (FS)` | 6 | 8 | 16 | 18 | 10 | 0 | Không | `2026-11-08` | `2026-11-09` |
| `WBS-2.4` | 1 | 0,19 | `2.2 (FS)`, `2.3 (SS+1d)` | 7 | 8 | 17 | 18 | 10 | 0 | Không | `2026-11-09` | `2026-11-09` |
| `WBS-2.5` | 2 | 0,33 | `2.1 (FS)` | 4 | 6 | 4 | 6 | **0** | 0 | **Có** | `2026-11-06` | `2026-11-07` |
| `WBS-3.1` | 3 | 0,53 | `2.5 (FS)` | 6 | 9 | 6 | 9 | **0** | 0 | **Có** | `2026-11-08` | `2026-11-10` |
| `WBS-3.2` | 4 | 0,60 | `3.1 (FS)` | 9 | 13 | 9 | 13 | **0** | 0 | **Có** | `2026-11-11` | `2026-11-14` |
| `WBS-3.3` | 3 | 0,40 | `3.2 (FS)` | 13 | 16 | 13 | 16 | **0** | 0 | **Có** | `2026-11-15` | `2026-11-17` |
| `WBS-3.4` | 2 | 0,33 | `2.5 (FS)` | 6 | 8 | 14 | 16 | 8 | 8 | Không | `2026-11-08` | `2026-11-09` |
| `WBS-3.5` | 4 | 0,57 | `3.3 (FS)`, `3.4 (FS)` | 16 | 20 | 16 | 20 | **0** | 0 | **Có** | `2026-11-18` | `2026-11-21` |
| `WBS-3.6` | 2 | 0,24 | `3.5 (FS)` | 20 | 22 | 20 | 22 | **0** | 0 | **Có** | `2026-11-22` | `2026-11-23` |
| `WBS-4.1` | 3 | 0,40 | `2.3 (FS)`, `2.4 (FS)` | 8 | 11 | 18 | 21 | 10 | 0 | Không | `2026-11-10` | `2026-11-12` |
| `WBS-4.2` | 3 | 0,47 | `4.1 (FS)` | 11 | 14 | 21 | 24 | 10 | 2 | Không | `2026-11-13` | `2026-11-15` |
| `WBS-4.3` | 2 | 0,33 | `2.3 (FS)`, `4.1 (FS)` | 11 | 13 | 27 | 29 | 16 | 0 | Không | `2026-11-13` | `2026-11-14` |
| `WBS-4.4` | 2 | 0,33 | `3.6 (FS)`, `4.2 (FS)` | 22 | 24 | 30 | 32 | 8 | 0 | Không | `2026-11-24` | `2026-11-25` |
| `WBS-5.1` | 2 | 0,33 | `3.6 (FS)`, `4.1 (FS)` | 22 | 24 | 22 | 24 | **0** | 0 | **Có** | `2026-11-24` | `2026-11-25` |
| `WBS-5.2` | 3 | 0,40 | `5.1 (FS)`, `4.2 (FS)` | 24 | 27 | 26 | 29 | 2 | 2 | Không | `2026-11-26` | `2026-11-28` |
| `WBS-5.3` | 5 | 0,80 | `5.1 (FS)`, `4.2 (FS)` | 24 | 29 | 24 | 29 | **0** | 0 | **Có** | `2026-11-26` | `2026-11-30` |
| `WBS-5.4` | 3 | 0,60 | `5.2 (FS)`, `5.3 (FS)` | 29 | 32 | 29 | 32 | **0** | 0 | **Có** | `2026-12-01` | `2026-12-03` |
| `WBS-5.5` | 3 | 0,43 | `4.4 (FS)`, `5.4 (FS)` | 32 | 35 | 32 | 35 | **0** | 0 | **Có** | `2026-12-04` | `2026-12-06` |
| `WBS-5.6` | 2 | 0,29 | `5.5 (FS)` | 35 | 37 | 35 | 37 | **0** | 0 | **Có** | `2026-12-07` | `2026-12-08` |
| `WBS-5.7` | 4 | 0,73 | `5.6 (FS)`, `6.5 (FS)` | 37 | 41 | 37 | 41 | **0** | 0 | **Có** | `2026-12-09` | `2026-12-12` |
| `WBS-6.1` | 2 | 0,27 | `4.3 (FS)` | 13 | 15 | 29 | 31 | 16 | 0 | Không | `2026-11-15` | `2026-11-16` |
| `WBS-6.2` | 1 | 0,19 | `6.1 (FS)` | 15 | 16 | 31 | 32 | 16 | 0 | Không | `2026-11-17` | `2026-11-17` |
| `WBS-6.3` | 2 | 0,33 | `4.2 (FS)`, `6.2 (FS)` | 16 | 18 | 32 | 34 | 16 | 6 | Không | `2026-11-18` | `2026-11-19` |
| `WBS-6.4` | 2 | 0,33 | `4.4 (FS)`, `6.3 (FS)` | 24 | 26 | 34 | 36 | 10 | 0 | Không | `2026-11-26` | `2026-11-27` |
| `WBS-6.5` | 2 | 0,40 | `6.4 (SS+1d)` | 25 | 27 | 35 | 37 | 10 | 10 | Không | `2026-11-27` | `2026-11-28` |
| `WBS-7.1` | 5 | 0,73 | `3.6 (FS)` | 22 | 27 | 36 | 41 | 14 | 14 | Không | `2026-11-24` | `2026-11-28` |
| `WBS-7.2` | 2 | 0,29 | `5.7 (FS)` | 41 | 43 | 42 | 44 | 1 | 1 | Không | `2026-12-13` | `2026-12-14` |
| `WBS-7.3` | 1 | 0,20 | `5.7 (FS)`, `7.1 (FS)` | 41 | 42 | 42 | 43 | 1 | 0 | Không | `2026-12-13` | `2026-12-13` |
| `WBS-7.4` | 1 | 0,19 | `7.3 (FS)` | 42 | 43 | 43 | 44 | 1 | 1 | Không | `2026-12-14` | `2026-12-14` |
| `WBS-7.5` | 3 | 0,40 | `5.7 (FS)`, `7.1 (FS)` | 41 | 44 | 41 | 44 | **0** | 0 | **Có** | `2026-12-13` | `2026-12-15` |
| `WBS-7.6` | 3 | 0,40 | `7.2 (FS)`, `7.4 (FS)`, `7.5 (FS)` | 44 | 47 | 44 | 47 | **0** | 0 | **Có** | `2026-12-16` | `2026-12-18` |
| `WBS-8.1` | 3 | 0,53 | `7.6 (FS)` | 47 | 50 | 48 | 51 | 1 | 0 | Không | `2026-12-19` | `2026-12-21` |
| `WBS-8.2` | 2 | 0,29 | `8.1 (FS)` | 50 | 52 | 51 | 53 | 1 | 1 | Không | `2026-12-22` | `2026-12-23` |
| `WBS-8.3` | 4 | 0,57 | `7.6 (FS)` | 47 | 51 | 47 | 51 | **0** | 0 | **Có** | `2026-12-19` | `2026-12-22` |
| `WBS-8.4` | 2 | 0,33 | `8.1 (FS)`, `8.3 (FS)` | 51 | 53 | 51 | 53 | **0** | 0 | **Có** | `2026-12-23` | `2026-12-24` |
| `WBS-8.5` | 1 | 0,24 | `8.2 (FS)`, `8.4 (FS)` | 53 | 54 | 53 | 54 | **0** | 0 | **Có** | `2026-12-25` | `2026-12-25` |

### 2.1. Kiểm chứng toán học CPM
- **Độ bao phủ:** **`42/42` gói WBS** (`0` thiếu, `0` thừa, `0` Out-of-Scope).
- **Ràng buộc `EF = ES + D` và `TF = LS - ES = LF - EF`:** Đúng **`42/42` dòng**.
- **Ràng buộc `0 ≤ FF ≤ TF`:** Đúng **`42/42` dòng**.
- **Thời lượng hoàn thành dự án:** **`56` ngày lịch** (`2026-11-02` → `2026-12-27`, **khớp đúng hạn 8 tuần**).
- **Các nhánh cận găng (`TF = 1` ngày — cần theo dõi sát):** `WBS-7.2`, `WBS-7.3 → WBS-7.4`, `WBS-8.1 → WBS-8.2`.

---

## 3. Sơ Đồ Mạng Công Việc PDM (`Mermaid flowchart LR`)

*(Nút và mũi tên màu **đỏ đậm** là **Đường găng — `20/42` gói `TF = 0`**; mũi tên nét đứt là quan hệ `SS+1d`.)*

```mermaid
flowchart LR
  W1_1["WBS-1.1 (2d)<br/>Khoi dong"]
  W1_2["WBS-1.2 (3d)<br/>Lap ke hoach"]
  W1_3["WBS-1.3 (44d)<br/>Theo doi & KS"]
  W1_4["WBS-1.4 (2d)<br/>Tong ket"]
  W2_1["WBS-2.1 (2d)<br/>Khao sat"]
  W2_2["WBS-2.2 (2d)<br/>Nguoi dung"]
  W2_3["WBS-2.3 (2d)<br/>YC chuc nang"]
  W2_4["WBS-2.4 (1d)<br/>YC phi CN"]
  W2_5["WBS-2.5 (2d)<br/>Pham vi DL"]
  W3_1["WBS-3.1 (3d)<br/>Thu thap nguon"]
  W3_2["WBS-3.2 (4d)<br/>Trich xuat loi"]
  W3_3["WBS-3.3 (3d)<br/>Lam sach DL"]
  W3_4["WBS-3.4 (2d)<br/>JSON Schema"]
  W3_5["WBS-3.5 (4d)<br/>Chuan hoa 44 loi"]
  W3_6["WBS-3.6 (2d)<br/>Duyet du lieu"]
  W4_1["WBS-4.1 (3d)<br/>Kien truc"]
  W4_2["WBS-4.2 (3d)<br/>QT truy xuat"]
  W4_3["WBS-4.3 (2d)<br/>TK giao dien"]
  W4_4["WBS-4.4 (2d)<br/>TK kiem soat"]
  W5_1["WBS-5.1 (2d)<br/>Nap du lieu"]
  W5_2["WBS-5.2 (3d)<br/>BM25"]
  W5_3["WBS-5.3 (5d)<br/>Ngu nghia"]
  W5_4["WBS-5.4 (3d)<br/>Xep hang lai"]
  W5_5["WBS-5.5 (3d)<br/>Safety Gate"]
  W5_6["WBS-5.6 (2d)<br/>Tra loi bam nguon"]
  W5_7["WBS-5.7 (4d)<br/>Tich hop E2E"]
  W6_1["WBS-6.1 (2d)<br/>Trang chinh"]
  W6_2["WBS-6.2 (1d)<br/>O nhap cau hoi"]
  W6_3["WBS-6.3 (2d)<br/>Hien ket qua"]
  W6_4["WBS-6.4 (2d)<br/>Hien canh bao"]
  W6_5["WBS-6.5 (2d)<br/>Responsive"]
  W7_1["WBS-7.1 (5d)<br/>Gold Set 100"]
  W7_2["WBS-7.2 (2d)<br/>Test chuc nang"]
  W7_3["WBS-7.3 (1d)<br/>Do Recall@k"]
  W7_4["WBS-7.4 (1d)<br/>Do MRR"]
  W7_5["WBS-7.5 (3d)<br/>Test Safety Gate"]
  W7_6["WBS-7.6 (3d)<br/>Phan tich KQ"]
  W8_1["WBS-8.1 (3d)<br/>Sua loi & toi uu"]
  W8_2["WBS-8.2 (2d)<br/>TL ky thuat"]
  W8_3["WBS-8.3 (4d)<br/>Bao cao NCKH"]
  W8_4["WBS-8.4 (2d)<br/>Slide & Demo"]
  W8_5["WBS-8.5 (1d)<br/>Ban giao"]

  %% Duong gang chinh (Critical Path - 20 nut)
  W1_1 ==> W2_1 ==> W2_5 ==> W3_1 ==> W3_2 ==> W3_3 ==> W3_5 ==> W3_6 ==> W5_1 ==> W5_3 ==> W5_4 ==> W5_5 ==> W5_6 ==> W5_7 ==> W7_5 ==> W7_6 ==> W8_3 ==> W8_4 ==> W8_5 ==> W1_4

  %% Cac nhanh phu
  W1_1 --> W1_2 --> W1_3 --> W1_4
  W2_1 --> W2_2 --> W2_3
  W2_2 --> W2_4
  W2_3 -.->|SS+1d| W2_4
  W2_5 --> W3_4 --> W3_5
  W2_3 --> W4_1
  W2_4 --> W4_1 --> W4_2
  W2_3 --> W4_3
  W4_1 --> W4_3
  W4_1 --> W5_1
  W3_6 --> W4_4
  W4_2 --> W4_4 --> W5_5
  W5_1 --> W5_2
  W4_2 --> W5_2 --> W5_4
  W4_2 --> W5_3
  W4_3 --> W6_1 --> W6_2 --> W6_3
  W4_2 --> W6_3
  W4_4 --> W6_4
  W6_3 --> W6_4
  W6_4 -.->|SS+1d| W6_5 --> W5_7
  W3_6 --> W7_1
  W7_1 --> W7_3
  W7_1 --> W7_5
  W5_7 --> W7_2 --> W7_6
  W5_7 --> W7_3 --> W7_4 --> W7_6
  W7_6 --> W8_1 --> W8_2 --> W8_5
  W8_1 --> W8_4

  classDef crit fill:#ffe0e0,stroke:#b60205,stroke-width:2.5px,color:#111;
  classDef norm fill:#f0f6ff,stroke:#2b6cb0,stroke-width:1px,color:#111;
  class W1_1,W2_1,W2_5,W3_1,W3_2,W3_3,W3_5,W3_6,W5_1,W5_3,W5_4,W5_5,W5_6,W5_7,W7_5,W7_6,W8_3,W8_4,W8_5,W1_4 crit;
  class W1_2,W1_3,W2_2,W2_3,W2_4,W3_4,W4_1,W4_2,W4_3,W4_4,W5_2,W6_1,W6_2,W6_3,W6_4,W6_5,W7_1,W7_2,W7_3,W7_4,W8_1,W8_2 norm;
```

---

## 4. Xác Định Đường Găng & Xác Suất Hoàn Thành Đúng Hạn (`PERT–CPM`, `Z-score`)

### 4.1. Chuỗi đường găng duy nhất (`20/42` gói, `TF = 0`)

```text
WBS-1.1 → WBS-2.1 → WBS-2.5 → WBS-3.1 → WBS-3.2 → WBS-3.3 → WBS-3.5 → WBS-3.6
        → WBS-5.1 → WBS-5.3 → WBS-5.4 → WBS-5.5 → WBS-5.6 → WBS-5.7
        → WBS-7.5 → WBS-7.6 → WBS-8.3 → WBS-8.4 → WBS-8.5 → WBS-1.4
```

| Mã WBS trên đường găng | `D_i` (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma_{D,i}^2$ ($\text{ngày}^2$) |
| :---: | :---: | :---: | :---: |
| `WBS-1.1` | 2 | 0,20 | 0,0400 |
| `WBS-2.1` | 2 | 0,33 | 0,1089 |
| `WBS-2.5` | 2 | 0,33 | 0,1089 |
| `WBS-3.1` | 3 | 0,53 | 0,2809 |
| `WBS-3.2` | 4 | 0,60 | 0,3600 |
| `WBS-3.3` | 3 | 0,40 | 0,1600 |
| `WBS-3.5` | 4 | 0,57 | 0,3249 |
| `WBS-3.6` | 2 | 0,24 | 0,0576 |
| `WBS-5.1` | 2 | 0,33 | 0,1089 |
| **`WBS-5.3`** *(lớn nhất)* | **5** | **0,80** | **0,6400** |
| `WBS-5.4` | 3 | 0,60 | 0,3600 |
| `WBS-5.5` | 3 | 0,43 | 0,1849 |
| `WBS-5.6` | 2 | 0,29 | 0,0841 |
| `WBS-5.7` | 4 | 0,73 | 0,5329 |
| `WBS-7.5` | 3 | 0,40 | 0,1600 |
| `WBS-7.6` | 3 | 0,40 | 0,1600 |
| `WBS-8.3` | 4 | 0,57 | 0,3249 |
| `WBS-8.4` | 2 | 0,33 | 0,1089 |
| `WBS-8.5` | 1 | 0,24 | 0,0576 |
| `WBS-1.4` | 2 | 0,20 | 0,0400 |
| **TỔNG ĐƯỜNG GĂNG (`20` gói)** | **$D_{CP} = 56$ ngày** | **$\sigma_{CP} = \sqrt{4,2034} = \mathbf{2,05}$ ngày** | **$\sum \sigma_{D,i}^2 = \mathbf{4,2034}$** |

### 4.2. Tính `Z-score` và xác suất hoàn thành đúng hạn $P(X \le T_{\text{mục tiêu}})$

Công thức chuẩn:
$$Z = \frac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}} = \frac{T_{\text{mục tiêu}} - 56}{2,05}$$

| Mốc thời hạn kiểm tra ($T_{\text{mục tiêu}}$) | Số ngày đệm | `Z-score` | Xác suất đúng hạn $P(X \le T)$ | Nhận xét quản trị |
| :--- | :---: | :---: | :---: | :--- |
| **`56` ngày** (`2026-12-27` — hạn chính thức) | `0` ngày | **`0,00`** | **`50,00%`** | **`< 85%` — Rủi ro trễ hạn cao nếu không có phương án nén/dự phòng!** |
| `58` ngày (`2026-12-29`) | `+2` ngày | `+0,98` | `83,53%` | Gần đạt ngưỡng khuyến nghị `85%`. |
| `59` ngày (`2026-12-30`) | `+3` ngày | `+1,46` | `92,83%` | Đạt mức tin cậy khá cao. |
| `60` ngày (`2026-12-31`) | `+4` ngày | `+1,95` | `97,44%` | Đạt và vượt mức tin cậy `95%` (`T_95% = 56 + 1,645 × 2,05 = 59,37` ngày). |

### 4.3. Kết luận & bàn giao cho Chặng 3 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`)
- Đường găng hiện tại khớp chính xác **`56` ngày lịch** (`2026-11-02` → `2026-12-27`), tuy nhiên vì xác suất nền đúng hạn chỉ đạt **`50,00% < 85%`** nên nhóm **bắt buộc xây dựng kế hoạch nén tiến độ** ở tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (tập trung vào gói rủi ro lớn nhất trên đường găng là **`WBS-5.3`**, $\sigma_D = 0,80$ ngày, và **`WBS-5.7`**, $\sigma_D = 0,73$ ngày).
- **20/42 Issues** nằm trên đường găng (`TF = 0`) được bàn giao cho PM (`@hoakhanh1412`) để gắn label **`critical-path` (`#B60205`)** và đồng bộ `Start Date` / `Target Date` lên **GitHub Projects Roadmap**.
