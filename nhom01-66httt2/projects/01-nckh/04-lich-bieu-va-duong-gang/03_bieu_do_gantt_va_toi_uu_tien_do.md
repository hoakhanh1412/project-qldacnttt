# 03. Biểu Đồ Gantt, Tối Ưu Tiến Độ Và Chốt Đường Cơ Sở Lịch Biểu (Schedule Baseline)

| Thuộc tính tài liệu | Nội dung |
| :--- | :--- |
| **Tên dự án** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (DENSO Việt Nam) |
| **Nhóm / Lớp** | `nhom01-66httt2` — GVHD: `TS. Đỗ Oanh Cường` |
| **Phiên bản** | `v2.0 - Schedule Baseline` *(đồng bộ công thức slide thầy: `9,00h/tuần/người`, `D ≥ 2` ngày ở 42/42 gói, `22/42` nút găng)* |
| **Giai đoạn thực hiện** | `2026-11-02` → `2026-12-27` (`8` tuần = `56` ngày lịch) |
| **Người lập (`R`)** | Tạ Minh Hiếu (`@Maiki3568`, MSV: `2451160776` — `Dev/QA & Scope Control`) |
| **Phê duyệt (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM`) |

---

## 1. Quy Ước & Chỉ Số Tổng Quan

- **Khung lịch:** `2026-11-02 → 2026-12-27` (**`56` ngày lịch**, tính cả T7/CN, **không** dùng `excludes weekends`).
- **Công suất thực tế (đúng slide thầy):** **`9,00h/tuần/người`** (`S=9`, `P=18`, `T=27 h/tuần`, `D = ⌈(E / ∑cap) × 7⌉`, trung bình **`~1,29h/người/ngày`**, **`0` gói `D = 1` ngày**).
- **Tổng hợp:** **`8` Milestones**, **`42/42` gói WBS** (`#3`–`#46`, `294,65h` PERT v3.0 / `295h` GitHub), **`22/42` gói đường găng (`TF = 0`)**, `D_CP = 56d`, `σ_CP = 2,19d`, `Z = 0,00 → P = 50,00%`.

---

## 2. Biểu Đồ Gantt Toàn Dự Án (`Mermaid gantt`)

```mermaid
gantt
    title Bieu do Gantt Du an NCKH DENSO (v2.0 - Cong thuc slide thay 9h/tuan/nguoi, 56 ngay lich)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section MS 1.0 Quan ly de tai
    WBS-1.1 Khoi dong de tai          :crit, w1_1, 2026-11-02, 2d
    WBS-1.2 Lap ke hoach              :w1_2, 2026-11-04, 3d
    WBS-1.3 Theo doi va kiem soat     :w1_3, 2026-11-07, 44d
    WBS-1.4 Tong ket                  :crit, w1_4, 2026-12-26, 2d
    MS 1.0 Hoan thanh Quan ly         :crit, milestone, m1, 2026-12-27, 0d

    section MS 2.0 Khao sat va phan tich yeu cau
    WBS-2.1 Khao sat bai toan         :crit, w2_1, 2026-11-04, 3d
    WBS-2.2 Xac dinh nguoi dung       :w2_2, 2026-11-05, 2d
    WBS-2.3 Phan tich YC chuc nang    :w2_3, 2026-11-06, 3d
    WBS-2.4 Phan tich YC phi chuc nang :w2_4, 2026-11-06, 2d
    WBS-2.5 Xac dinh pham vi du lieu  :crit, w2_5, 2026-11-06, 2d
    MS 2.0 Hoan thanh Khao sat        :crit, milestone, m2, 2026-11-15, 0d

    section MS 3.0 Thu thap va chuan hoa tri thuc
    WBS-3.1 Thu thap tai lieu nguon   :crit, w3_1, 2026-11-08, 4d
    WBS-3.2 Trich xuat su co          :crit, w3_2, 2026-11-10, 4d
    WBS-3.3 Lam sach du lieu          :crit, w3_3, 2026-11-12, 3d
    WBS-3.4 Thiet ke cau truc du lieu :w3_4, 2026-11-08, 5d
    WBS-3.5 Chuan hoa 44 su co        :crit, w3_5, 2026-11-15, 4d
    WBS-3.6 Kiem tra va duyet du lieu :crit, w3_6, 2026-11-17, 3d
    MS 3.0 Hoan thanh Kho tri thuc    :crit, milestone, m3, 2026-11-26, 0d

    section MS 4.0 Phan tich va thiet ke he thong
    WBS-4.1 Thiet ke kien truc        :w4_1, 2026-11-09, 3d
    WBS-4.2 Thiet ke quy trinh        :w4_2, 2026-11-14, 3d
    WBS-4.3 Thiet ke giao dien        :w4_3, 2026-11-17, 5d
    WBS-4.4 Thiet ke co che kiem soat :w4_4, 2026-11-18, 3d
    MS 4.0 Hoan thanh Thiet ke        :milestone, m4, 2026-12-02, 0d

    section MS 5.0 Xay dung he thong truy xuat
    WBS-5.1 Nap du lieu               :crit, w5_1, 2026-11-20, 5d
    WBS-5.2 Tim kiem tu khoa BM25     :w5_2, 2026-11-22, 5d
    WBS-5.3 Tim kiem ngu nghia        :crit, w5_3, 2026-11-22, 5d
    WBS-5.4 Ket hop va xep hang       :crit, w5_4, 2026-11-27, 4d
    WBS-5.5 Xay dung Safety Gate      :crit, w5_5, 2026-11-29, 4d
    WBS-5.6 Xay dung chuc nang tra loi :crit, w5_6, 2026-12-03, 3d
    WBS-5.7 Tich hop thanh phan       :crit, w5_7, 2026-12-06, 3d
    MS 5.0 Hoan thanh He thong AI     :crit, milestone, m5, 2026-12-12, 0d

    section MS 6.0 Xay dung giao dien nguoi dung
    WBS-6.1 Thiet ke trang chinh      :w6_1, 2026-11-22, 4d
    WBS-6.2 Xay dung o nhap cau hoi   :w6_2, 2026-11-23, 2d
    WBS-6.3 Hien thi ket qua          :w6_3, 2026-11-25, 5d
    WBS-6.4 Hien thi canh bao         :w6_4, 2026-11-27, 5d
    WBS-6.5 Toi uu da thiet bi        :w6_5, 2026-11-29, 5d
    MS 6.0 Hoan thanh Giao dien       :milestone, m6, 2026-12-13, 0d

    section MS 7.0 Kiem thu va thuc nghiem
    WBS-7.1 Xay dung Gold Set 100 cau :w7_1, 2026-11-20, 5d
    WBS-7.2 Kiem thu chuc nang        :w7_2, 2026-12-09, 3d
    WBS-7.3 Do luong Recall@k         :crit, w7_3, 2026-12-09, 3d
    WBS-7.4 Do luong MRR              :crit, w7_4, 2026-12-12, 2d
    WBS-7.5 Kiem thu Safety Gate      :w7_5, 2026-12-09, 3d
    WBS-7.6 Phan tich ket qua         :crit, w7_6, 2026-12-14, 3d
    MS 7.0 Hoan thanh Thuc nghiem     :crit, milestone, m7, 2026-12-21, 0d

    section MS 8.0 Hoan thien va ban giao
    WBS-8.1 Sua loi va toi uu         :crit, w8_1, 2026-12-17, 3d
    WBS-8.2 Tai lieu ky thuat         :w8_2, 2026-12-18, 3d
    WBS-8.3 Viet bao cao NCKH         :crit, w8_3, 2026-12-17, 4d
    WBS-8.4 Chuan bi bao ve           :crit, w8_4, 2026-12-19, 4d
    WBS-8.5 Ban giao san pham         :crit, w8_5, 2026-12-23, 3d
    MS 8.0 Hoan thanh Ban giao        :crit, milestone, m8, 2026-12-27, 0d
```

---

## 3. Bài Toán Giả Lập Nén Tiến Độ (Schedule Compression)

- **Gói mục tiêu:** **`WBS-5.3` — Xây dựng tìm kiếm ngữ nghĩa (`#23`)** — có **$\sigma_D = 0,78$ ngày** lớn nhất trên đường găng (`TF = 0`, `D = 5d`, `2026-11-22 → 2026-11-26`).
- **Tình huống giả lập:** Mô hình embedding `sentence-transformers` chạy chậm / tràn RAM 8 GB trên laptop, buộc đổi mô hình nhẹ + tính trước vector trên Google Colab Free → **`WBS-5.3` trễ `+7` ngày** (`5 → 12d`), đẩy kết thúc dự án từ `2026-12-27` (`56d`) sang **`2027-01-03` (`63d`)**, làm vỡ hạn `MS 5.0` (`+3d`), `MS 7.0` (`+2d`), `MS 8.0` (`+5d`), `MS 1.0` (`+7d`).

| Phương án | Cơ chế thực hiện sau `WBS-5.3` | Số ngày rút | Ngày kết thúc | Chi phí / `Utilization %` | Rủi ro rework / Đường găng mới | Quyết định |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| **Gốc (Không nén)** | Giữ nguyên sau trễ `+7d` | `0d` | `2027-01-03` | `0 VNĐ` / `81,85%` | Vỡ `4/8` Milestones | Loại |
| **A — `Fast Tracking`** | Gối đầu `5.5→5.6 (SS+1d)`, `5.6→5.7 (SS+1d)`, `7.3→7.4 (SS+1d)`, `7.6→8.3 (SS+1d)`, `8.5→1.4 (SS+0d)` | `7d` | `2026-12-27` | `0 VNĐ` tiền mặt; `+6,00h` rework (`600.000 VNĐ` = `12,67%` dự phòng) | **Cao** — merge conflict & nguy cơ đo `MRR` khi `7.3` chưa chốt | Không ưu tiên |
| **B — `Crashing`** | Thêm `1` TV (`+9h/tuần`) vào `5.4`, `5.6`, `7.3`, `8.1`, `8.4`, `8.5` + QA `2h` | `7d` | `2026-12-27` | **`2.100.000 VNĐ`** quy đổi (`44,33%` dự phòng); đỉnh tải ~`93%` | Thấp nhưng tốn gần nửa dự phòng | Không ưu tiên |
| **C — `Hybrid` (Đề xuất)** | FT nhẹ `4d` (`5.5→5.6 SS+1d`, `5.6→5.7 SS+1d`, `8.4→8.5 SS+1d`, `8.5→1.4 SS+0d`) + Crash `3d` (`5.4`, `7.3`, `8.4`) + QA hồi quy `2h` | **`7d`** | **`2026-12-27`** | **`1.050.000 VNĐ`** quy đổi (`22,17%` dự phòng); đỉnh tải `~87%` | **Thấp–TB** — contract JSON rõ, giữ đủ `100` câu Gold Set & `T1 = 0,85` | **CHỌN** (`CR-004` CCB) |

---

## 4. Bảng Schedule Baseline `v2.0` (42/42 Gói Đối Chiếu 8 Milestones)

| MS | Tên Milestone | Số gói | `Start MS` | `Target` muộn nhất | `Due Date` MS | Buffer | Trạng thái |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.0` | Quản lý đề tài | 4 | `2026-11-02` | `2026-12-27` | `2026-12-27` | `0d` | **Khớp** *(găng)* |
| `2.0` | Khảo sát và phân tích yêu cầu | 5 | `2026-11-04` | `2026-11-08` | `2026-11-15` | `+7d` | **Khớp** |
| `3.0` | Thu thập và chuẩn hóa tri thức | 6 | `2026-11-08` | `2026-11-19` | `2026-11-26` | `+7d` | **Khớp** |
| `4.0` | Phân tích và thiết kế hệ thống | 4 | `2026-11-09` | `2026-11-21` | `2026-12-02` | `+11d` | **Khớp** |
| `5.0` | Xây dựng hệ thống truy xuất | 7 | `2026-11-20` | `2026-12-08` | `2026-12-12` | `+4d` | **Khớp** |
| `6.0` | Xây dựng giao diện người dùng | 5 | `2026-11-22` | `2026-12-03` | `2026-12-13` | `+10d` | **Khớp** |
| `7.0` | Kiểm thử và thực nghiệm | 6 | `2026-11-20` | `2026-12-16` | `2026-12-21` | `+5d` | **Khớp** |
| `8.0` | Hoàn thiện và bàn giao | 5 | `2026-12-17` | `2026-12-25` | `2026-12-27` | `+2d` | **Khớp** |

*(Chi tiết `Start Date` / `Target Date` và `TF` cho toàn bộ **`42/42` gói WBS** nằm đồng bộ tại bảng Mục 2 của [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md) `v3.0`.)*

---

## 5. Roadmap Trực Quan Trên GitHub Projects

![Roadmap Baseline](images/roadmap_baseline.png)
*Ảnh chụp trực tiếp từ Roadmap View (`https://github.com/users/hoakhanh1412/projects/3/views/4`) sau khi đồng bộ 42/42 ngày `Start/Target Date` và `22/22` nhãn `critical-path` theo bản `v2.0` (`9,00h/tuần/người`).*
