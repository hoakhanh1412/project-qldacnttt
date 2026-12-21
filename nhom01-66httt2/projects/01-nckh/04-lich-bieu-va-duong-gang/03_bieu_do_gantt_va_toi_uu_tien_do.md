# 03. Biểu Đồ Gantt, Tối Ưu Tiến Độ Và Chốt Đường Cơ Sở Lịch Biểu (Schedule Baseline)

| Thuộc tính tài liệu | Nội dung |
| :--- | :--- |
| **Tên dự án** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam) |
| **Nhóm / Lớp học phần** | `nhom01-66httt2` — Học phần Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`) — GVHD: `TS. Đỗ Oanh Cường` |
| **Phiên bản** | `v1.0 - Schedule Baseline` |
| **Giai đoạn thực hiện** | `2026-11-02` → `2026-12-27` (`8` tuần = `56` ngày lịch) |
| **Người lập (`R`)** | Tạ Minh Hiếu (`@Maiki3568`, MSV: `2451160776` — `Dev/QA & Scope Control` / Thư ký CCB) |
| **Dữ liệu CPM đầu vào** | Nguyễn Hữu Thái Bảo (`@thaibao138`, MSV: `2251172248` — `Dev/QA & Planning`) qua [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md) |
| **Phê duyệt Baseline (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM` / Chủ tịch CCB) |
| **Phạm vi nghiệp vụ đối chiếu** | Nguyễn Thắng Đức An (`@Anduc2608`, MSV: `2451160740` — `BA`) qua [01_quan_he_phu_thuoc_va_thoi_luong.md](01_quan_he_phu_thuoc_va_thoi_luong.md) |
| **Đồng kiểm thử (`QA`)** | Nguyễn Quang Phố (`@quangpho09`, MSV: `2251172448` — `Dev/QA`) |
| **Tài liệu nguồn tham chiếu** | [01_quan_he_phu_thuoc_va_thoi_luong.md](01_quan_he_phu_thuoc_va_thoi_luong.md) · [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md) · [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) · [05_kiem_soat_thay_doi_pham_vi.md](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md) · [01_cau_hinh_github_project.md](../02-github-projects/01_cau_hinh_github_project.md) · [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) · [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) · [05_du_toan_chi_phi_va_ha_tang.md](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md) |

> **Đối chiếu nhãn vai trò với `danhsachnhom.md`:** Tệp [danhsachnhom.md](../../../danhsachnhom.md) ghi nhãn chung `Thành viên (Dev/QA)` cho 3 thành viên kỹ thuật (Hiếu, Bảo, Phố), trong khi các hồ sơ Task 01 (`02_tuyen_bo_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`), Task 03 và Task 04 chi tiết hóa vai trò kép: Tạ Minh Hiếu (`Dev/QA & Scope Control / Thư ký CCB`) và Nguyễn Hữu Thái Bảo (`Dev/QA & Planning`). Sự khác biệt chỉ là mức độ chi tiết của nhãn chức danh, không mâu thuẫn phân công trách nhiệm. Ngoài ra, tệp `04_raci_va_kiem_soat_pham_vi.md` cũ từng ghi quy trình CR Cấp 2 ở mức `≥ 3/5` đồng thuận; tài liệu này khóa thống nhất theo bản chuẩn hóa `05_kiem_soat_thay_doi_pham_vi.md` (Thư ký CCB là Hiếu, Cấp 2 cần `≥ 4/5` đồng thuận).

---

## 1. Quy Ước Lập Lịch & Tổng Quan Tiến Độ

- **Khung lịch dự án:** `2026-11-02` → `2026-12-27` (`8` tuần liên tục, chia thành `3` giai đoạn không chồng chéo: `GĐ1` `02/11–15/11`, `GĐ2` `16/11–13/12`, `GĐ3` `14/12–27/12`).
- **Đơn vị thời gian:** **Ngày lịch (Calendar Days — `7` ngày/tuần)**, không loại trừ Thứ Bảy/Chủ Nhật (nhóm sinh viên tận dụng cả cuối tuần để bù giờ học chính khóa và lịch thi; không dùng `excludes weekends` trong Mermaid Gantt).
- **Quy ước ngày `Start Date` / `Target Date`:** **Inclusive (bao gồm cả ngày bắt đầu và ngày kết thúc)**, tức `Target Date = Start Date + Duration - 1` (tương ứng `ES = 0` là `2026-11-02`, `EF - 1` là ngày kết thúc thực tế).
- **Chỉ số tổng quan Schedule Baseline:**
  - Tổng số Milestones (WBS Cấp 2): **`8` Milestones** (`1.0` – `8.0`).
  - Tổng số gói công việc WBS Cấp 3: **`42/42` gói In-Scope** (khớp 1-1 mã Issue `#3` – `#46`, tổng nỗ lực PERT `294,65` giờ công; quy tròn GitHub Projects `295` giờ).
  - Độ dài đường găng gốc ($D_{CP}$): **`56` ngày lịch** (`σ_CP = 2,05` ngày; xác suất đúng hạn nền $P(X \le 56) = 50,00\%$).
  - Số gói nằm trên đường găng (`TF = 0`): **`20/42` gói**.
  - Tỷ lệ `Utilization %` cao nhất hiện tại (sau cân bằng tải Task 03, trên quỹ `72,00h`/người, tổng `360,00h`): **`83,33%`** (Nguyễn Hữu Thái Bảo — `60,00h / 72,00h`); toàn nhóm **`81,85%`**, chênh lệch Max–Min chỉ **`2,77` điểm %** (5/5 thành viên đều ở vùng Tối ưu `60%–85%`).

---

## 2. Biểu Đồ Gantt Toàn Dự Án (`Mermaid gantt`)

```mermaid
gantt
    title Bieu do Gantt Du an NCKH DENSO (42 goi WBS, 8 Milestones, 2026-11-02 den 2026-12-27)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section MS 1.0 Quan ly de tai
    WBS-1.1 Khoi dong de tai          :crit, w1_1, 2026-11-02, 2d
    WBS-1.2 Lap ke hoach              :w1_2, 2026-11-04, 3d
    WBS-1.3 Theo doi va kiem soat     :w1_3, 2026-11-07, 44d
    WBS-1.4 Tong ket                  :crit, w1_4, 2026-12-26, 2d
    MS 1.0 Hoan thanh Quan ly         :crit, milestone, m1, 2026-12-27, 0d

    section MS 2.0 Khao sat va phan tich yeu cau
    WBS-2.1 Khao sat bai toan         :crit, w2_1, 2026-11-04, 2d
    WBS-2.2 Xac dinh nguoi dung       :w2_2, 2026-11-06, 2d
    WBS-2.3 Phan tich YC chuc nang    :w2_3, 2026-11-08, 2d
    WBS-2.4 Phan tich YC phi chuc nang :w2_4, 2026-11-09, 1d
    WBS-2.5 Xac dinh pham vi du lieu  :crit, w2_5, 2026-11-06, 2d
    MS 2.0 Hoan thanh Khao sat        :crit, milestone, m2, 2026-11-15, 0d

    section MS 3.0 Thu thap va chuan hoa tri thuc
    WBS-3.1 Thu thap tai lieu nguon   :crit, w3_1, 2026-11-08, 3d
    WBS-3.2 Trich xuat su co          :crit, w3_2, 2026-11-11, 4d
    WBS-3.3 Lam sach du lieu          :crit, w3_3, 2026-11-15, 3d
    WBS-3.4 Thiet ke cau truc du lieu :w3_4, 2026-11-08, 2d
    WBS-3.5 Chuan hoa 44 su co        :crit, w3_5, 2026-11-18, 4d
    WBS-3.6 Kiem tra va duyet du lieu :crit, w3_6, 2026-11-22, 2d
    MS 3.0 Hoan thanh Kho tri thuc    :crit, milestone, m3, 2026-11-26, 0d

    section MS 4.0 Phan tich va thiet ke he thong
    WBS-4.1 Thiet ke kien truc        :w4_1, 2026-11-10, 3d
    WBS-4.2 Thiet ke quy trinh        :w4_2, 2026-11-13, 3d
    WBS-4.3 Thiet ke giao dien        :w4_3, 2026-11-13, 2d
    WBS-4.4 Thiet ke co che kiem soat :w4_4, 2026-11-24, 2d
    MS 4.0 Hoan thanh Thiet ke        :milestone, m4, 2026-12-02, 0d

    section MS 5.0 Xay dung he thong truy xuat
    WBS-5.1 Nap du lieu               :crit, w5_1, 2026-11-24, 2d
    WBS-5.2 Tim kiem tu khoa BM25     :w5_2, 2026-11-26, 3d
    WBS-5.3 Tim kiem ngu nghia        :crit, w5_3, 2026-11-26, 5d
    WBS-5.4 Ket hop va xep hang       :crit, w5_4, 2026-12-01, 3d
    WBS-5.5 Xay dung Safety Gate      :crit, w5_5, 2026-12-04, 3d
    WBS-5.6 Xay dung chuc nang tra loi :crit, w5_6, 2026-12-07, 2d
    WBS-5.7 Tich hop thanh phan       :crit, w5_7, 2026-12-09, 4d
    MS 5.0 Hoan thanh He thong AI     :crit, milestone, m5, 2026-12-12, 0d

    section MS 6.0 Xay dung giao dien nguoi dung
    WBS-6.1 Thiet ke trang chinh      :w6_1, 2026-11-15, 2d
    WBS-6.2 Xay dung o nhap cau hoi   :w6_2, 2026-11-17, 1d
    WBS-6.3 Hien thi ket qua          :w6_3, 2026-11-18, 2d
    WBS-6.4 Hien thi canh bao         :w6_4, 2026-11-26, 2d
    WBS-6.5 Toi uu da thiet bi        :w6_5, 2026-11-27, 2d
    MS 6.0 Hoan thanh Giao dien       :milestone, m6, 2026-12-13, 0d

    section MS 7.0 Kiem thu va thuc nghiem
    WBS-7.1 Xay dung Gold Set 100 cau :w7_1, 2026-11-24, 5d
    WBS-7.2 Kiem thu chuc nang        :w7_2, 2026-12-13, 2d
    WBS-7.3 Do luong Recall@k         :w7_3, 2026-12-13, 1d
    WBS-7.4 Do luong MRR              :w7_4, 2026-12-14, 1d
    WBS-7.5 Kiem thu Safety Gate      :crit, w7_5, 2026-12-13, 3d
    WBS-7.6 Phan tich ket qua         :crit, w7_6, 2026-12-16, 3d
    MS 7.0 Hoan thanh Thuc nghiem     :crit, milestone, m7, 2026-12-21, 0d

    section MS 8.0 Hoan thien va ban giao
    WBS-8.1 Sua loi va toi uu         :w8_1, 2026-12-19, 3d
    WBS-8.2 Tai lieu ky thuat         :w8_2, 2026-12-22, 2d
    WBS-8.3 Viet bao cao NCKH         :crit, w8_3, 2026-12-19, 4d
    WBS-8.4 Chuan bi bao ve           :crit, w8_4, 2026-12-23, 2d
    WBS-8.5 Ban giao san pham         :crit, w8_5, 2026-12-25, 1d
    MS 8.0 Hoan thanh Ban giao        :crit, milestone, m8, 2026-12-27, 0d
```

- **Chú thích đọc biểu đồ:** Thanh màu **`crit` (đỏ)** biểu thị các gói nằm trên đường găng (`TF = 0`, thực tế **`20/42` gói WBS**); hình thoi **`:milestone` (`0d`)** biểu thị **8 mốc WBS Cấp 2** đặt tại `Due Date` chính thức (6 mốc chứa gói đường găng gồm `MS 1.0`, `2.0`, `3.0`, `5.0`, `7.0`, `8.0` được đánh dấu `crit`).
- **Quy ước đọc chống lệch 1 ngày (off-by-1):** Trong Mermaid `gantt`, một tác vụ khai báo `Start, Nd` (ví dụ `w1_1, 2026-11-02, 2d`) được vẽ từ đầu ngày `2026-11-02` đến `2026-11-04 00:00` — tức phủ trọn **`2` ngày lịch** (`2026-11-02` và `2026-11-03`). Do đó, **mốc kết thúc Inclusive (`Target Date`)** trong bảng CPM và Bảng 4.2 là `Start + N - 1` (ví dụ `2026-11-03`), khớp chính xác `100%` với `EF - 1` của [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md).

---

## 3. Bài Toán Giả Lập Nén Tiến Độ (Schedule Compression)

### 3.1. Xác định gói kỹ thuật mục tiêu & Giả định sự cố trễ `7` ngày

Dựa trên bảng PERT-CPM ([02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md), Mục 4.1) và giá trị `O / M / P`, độ lệch chuẩn $\sigma_E = \dfrac{P - O}{6}$ của [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), dưới đây là **Top 5 gói kỹ thuật trên đường găng (`TF = 0`) có $\sigma$ lớn nhất** *(loại trừ `WBS-8.3` vì đây là gói biên tập tài liệu báo cáo dù cũng có $\sigma_E = 2,00$h)*:

| Hạng | Mã WBS | Tên gói công việc | `TF` (ngày) | `Duration` (ngày) | `O / M / P` (giờ) | $\sigma_E$ (giờ) | $\sigma_D$ (ngày) | Phụ trách (`R`) |
| :-: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **`WBS-5.3`** | **Xây dựng tìm kiếm ngữ nghĩa** (`#23`) | **`0`** | **`5`** | `8 / 11 / 20` | **`2,00`** | **`0,80`** | Nguyễn Hữu Thái Bảo (`@thaibao138`) |
| 2 | `WBS-3.5` | Chuẩn hóa 44 sự cố (`#21`) | `0` | `4` | `10 / 14 / 22` | `2,00` | `0,57` | Nguyễn Hữu Thái Bảo (`@thaibao138`) |
| 3 | `WBS-5.7` | Tích hợp các thành phần (`#40`) | `0` | `4` | `7 / 10 / 18` | `1,83` | `0,73` | Nguyễn Quang Phố (`@quangpho09`) |
| 4 | `WBS-3.2` | Trích xuất thông tin sự cố (`#4`) | `0` | `4` | `6 / 9 / 15` | `1,50` | `0,60` | Tạ Minh Hiếu (`@Maiki3568`) |
| 5 | `WBS-5.4` | Kết hợp và xếp hạng kết quả (`#24`) | `0` | `3` | `5 / 8 / 14` | `1,50` | `0,60` | Nguyễn Hữu Thái Bảo (`@thaibao138`) |

- **Gói kỹ thuật được chọn giả lập trễ `7` ngày:** **`WBS-5.3` — Xây dựng tìm kiếm ngữ nghĩa (`#23`)**.
- **Tiêu chí phá hòa (khi `WBS-5.3` và `WBS-3.5` đều có $\sigma_E = 2,00$h):** Chọn `WBS-5.3` vì đồng thời đứng đầu ở **3 chỉ báo rủi ro**: (1) `Duration` lớn nhất (`5` ngày vs `4` ngày), (2) độ lệch chuẩn thời gian $\sigma_D = \mathbf{0,80}$ ngày lớn nhất toàn dự án (vs `0,57` ngày), và (3) hệ số biến thiên tương đối $\sigma_E / E = 2,00 / 12,00 = \mathbf{16,67\%}$ cao hơn `WBS-3.5` (`13,63%`), đồng thời là điểm nghẽn đơn điểm **`SPOF-01` & `GAP-02`**.
- **Giả định sự cố kỹ thuật thực tế:** Khi chạy thư viện `sentence-transformers` trên laptop sinh viên (`8 GB RAM`, không có GPU rời), mô hình embedding đa ngôn ngữ bị tràn bộ nhớ / suy luận quá chậm; đồng thời kết quả tương đồng ngữ nghĩa cho thuật ngữ mã lỗi robot công nghiệp DENSO (dòng VS/HS/HM/VP/XR, RC7–RC8A) bị suy giảm độ chính xác, buộc nhóm phải đổi sang mô hình nhẹ hơn, chuyển bước tính trước vector sang Google Colab Free và hiệu chỉnh lại từ đồng nghĩa hiện trường, khiến `WBS-5.3` kéo dài từ **`5` ngày lên `12` ngày (`+7` ngày)** (`2026-11-26` → `2026-12-07`).

### 3.2. Phân tích tác động lan truyền khi trễ `7` ngày (Unmitigated Impact)

Khi `WBS-5.3` trễ `+7` ngày và chưa áp dụng biện pháp nén, toàn bộ **`10` gói hậu nhiệm trên đường găng** cùng **`5` gói hậu nhiệm nhánh phụ** bị đẩy lùi đúng `+7` ngày; ngày kết thúc dự án lùi từ **`2026-12-27` (`56` ngày)** sang **`2027-01-03` (`63` ngày)**:

| Mã WBS | Gói hậu nhiệm bị ảnh hưởng | `Start → Target` gốc | `Start → Target` khi trễ `+7d` | Độ trễ | `TF` gốc → `TF` mới | Ảnh hưởng Milestone |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **`WBS-5.3`** | Xây dựng tìm kiếm ngữ nghĩa *(gốc trễ)* | `2026-11-26 → 2026-11-30` | `2026-11-26 → 2026-12-07` | `+7d` | `0 → 0` | `MS 5.0` |
| `WBS-5.4` | Kết hợp và xếp hạng kết quả | `2026-12-01 → 2026-12-03` | `2026-12-08 → 2026-12-10` | `+7d` | `0 → 0` | `MS 5.0` |
| `WBS-5.5` | Xây dựng Safety Gate | `2026-12-04 → 2026-12-06` | `2026-12-11 → 2026-12-13` | `+7d` | `0 → 0` | `MS 5.0` *(vỡ hạn `+1d`)* |
| `WBS-5.6` | Xây dựng chức năng trả lời | `2026-12-07 → 2026-12-08` | `2026-12-14 → 2026-12-15` | `+7d` | `0 → 0` | `MS 5.0` *(vỡ hạn `+3d`)* |
| `WBS-5.7` | Tích hợp các thành phần | `2026-12-09 → 2026-12-12` | `2026-12-16 → 2026-12-19` | `+7d` | `0 → 0` | **`MS 5.0` vỡ hạn `+7d`** |
| `WBS-7.2` | Kiểm thử chức năng *(nhánh phụ)* | `2026-12-13 → 2026-12-14` | `2026-12-20 → 2026-12-21` | `+7d` | `1 → 1` | `MS 7.0` *(cận biên)* |
| `WBS-7.3` | Đo lường Recall@k *(nhánh phụ)* | `2026-12-13 → 2026-12-13` | `2026-12-20 → 2026-12-20` | `+7d` | `1 → 1` | `MS 7.0` |
| `WBS-7.4` | Đo lường MRR *(nhánh phụ)* | `2026-12-14 → 2026-12-14` | `2026-12-21 → 2026-12-21` | `+7d` | `1 → 1` | `MS 7.0` *(cận biên)* |
| `WBS-7.5` | Kiểm thử Safety Gate | `2026-12-13 → 2026-12-15` | `2026-12-20 → 2026-12-22` | `+7d` | `0 → 0` | `MS 7.0` *(vỡ hạn `+1d`)* |
| `WBS-7.6` | Phân tích kết quả | `2026-12-16 → 2026-12-18` | `2026-12-23 → 2026-12-25` | `+7d` | `0 → 0` | **`MS 7.0` vỡ hạn `+4d`** |
| `WBS-8.1` | Sửa lỗi và tối ưu *(nhánh phụ)* | `2026-12-19 → 2026-12-21` | `2026-12-26 → 2026-12-28` | `+7d` | `1 → 1` | `MS 8.0` *(vỡ hạn `+1d`)* |
| `WBS-8.2` | Hoàn thiện tài liệu kỹ thuật *(nhánh phụ)* | `2026-12-22 → 2026-12-23` | `2026-12-29 → 2026-12-30` | `+7d` | `1 → 1` | `MS 8.0` *(vỡ hạn `+3d`)* |
| `WBS-8.3` | Viết báo cáo nghiên cứu | `2026-12-19 → 2026-12-22` | `2026-12-26 → 2026-12-29` | `+7d` | `0 → 0` | `MS 8.0` *(vỡ hạn `+2d`)* |
| `WBS-8.4` | Chuẩn bị bảo vệ | `2026-12-23 → 2026-12-24` | `2026-12-30 → 2026-12-31` | `+7d` | `0 → 0` | `MS 8.0` *(vỡ hạn `+4d`)* |
| `WBS-8.5` | Bàn giao sản phẩm | `2026-12-25 → 2026-12-25` | `2027-01-01 → 2027-01-01` | `+7d` | `0 → 0` | **`MS 8.0` vỡ hạn `+5d`** |
| `WBS-1.4` | Tổng kết | `2026-12-26 → 2026-12-27` | `2027-01-02 → 2027-01-03` | `+7d` | `0 → 0` | **`MS 1.0` vỡ hạn `+7d`** |

- **Tổng hợp Milestones bị vỡ `Due Date`:** **`4/8` Milestones** bị vỡ hạn (`MS 5.0`: `2026-12-19`, `+7d`; `MS 7.0`: `2026-12-25`, `+4d`; `MS 8.0`: `2027-01-01`, `+5d`; `MS 1.0`: `2027-01-03`, `+7d`). Bốn mốc `MS 2.0`, `MS 3.0`, `MS 4.0`, `MS 6.0` nằm trước hoặc song song với `WBS-5.3` nên không bị ảnh hưởng.
- **Kiểm tra `Total Float` nhánh phụ:** Không có nhánh phụ trước/ngang `5.3` nào bị ăn hết `TF` (ngược lại `WBS-5.2` tăng `TF` từ `2d` lên `9d`, `WBS-6.5` tăng từ `10d` lên `17d`, `WBS-7.1` tăng từ `14d` lên `21d`). Riêng các nhánh hậu nhiệm **`7.2` (`TF = 1d`)**, **`7.3 → 7.4` (`TF = 1d`)** và **`8.1 → 8.2` (`TF = 1d`)** vẫn giữ khoảng dự trữ rất mỏng (`1` ngày), **rất dễ rơi về `TF = 0` (tạo đường găng mới)** khi nén tiến độ.

### 3.3. Thiết kế phương án khôi phục tiến độ (chỉ nén các gói còn lại SAU `WBS-5.3`)

> **Nguyên tắc bắt buộc:** Tuyệt đối **không nén** các gói đã hoàn tất trước `WBS-5.3` (`1.1`, `2.1`, `2.5`, `3.1–3.6`, `5.1`) và **không nén** gói có `TF` lớn (`4.x`, `6.x`, `7.1`, `1.3`). **Cấm tuyệt đối** chạy đo kiểm `Recall@k`, `MRR` hoặc `Safety Gate` trước khi hoàn tất chuẩn hóa `44` bản ghi lỗi và `Gold Set 100 câu`.

#### Phương án A — `Fast Tracking` (Thực hiện song song / chồng lấn)
Chuyển `7` cặp quan hệ từ `FS` sang `SS` có kiểm soát hợp đồng dữ liệu:

| Cặp gói chồng lấn | Đổi phụ thuộc | Rút ngắn | Cơ chế kỹ thuật khả thi (đúng Tech Stack repo) |
| :--- | :---: | :---: | :--- |
| `5.4 → 5.5` | `FS` → `SS + 2d` | `1d` | Khóa trước API contract JSON (`top_k`, `lexical_score`, `semantic_score`, `trang_thai_duyet`, `an_toan`) theo Schema 16 trường; Hiếu lập trình khung Safety Gate $T_1 = 0,85$ bằng mock output trong khi Bảo tinh chỉnh trọng số `rank-bm25` + `sentence-transformers`. |
| `5.5 → 5.6` | `FS` → `SS + 2d` | `1d` | Phố dựng hàm định dạng câu trả lời bám nguồn & khóa cứng trường `an_toan` theo JSON response contract của `5.5` (mock case *pass* và *reject*). |
| `5.6 → 5.7` | `FS` → `SS + 1d` | `1d` | Tích hợp staging giao diện `factory-knowledge-ai` và kiểm tra đồng bộ `venv` / `requirements.txt` song song ngày cuối của `5.6` trên nhánh Git tích hợp. |
| `7.5 → 7.6` | `FS` → `SS + 2d` | `1d` | Chỉ sau khi **`7.2` và `7.4` đã xong** (`44` bản ghi & `Gold Set 100 câu` đã chốt từ trước!), An dựng khung bảng đối chiếu `6` KPIs và phân tích log chức năng song song ngày cuối `7.5` (không chạm kết luận `T1` trước khi `7.5` hoàn tất). |
| `7.6 → 8.3` | `FS` → `SS + 2d` | `1d` | Hòa & An hoàn thiện Chương 1–3 (cơ sở lý thuyết, dữ liệu, kiến trúc) song song ngày cuối phân tích kết quả `7.6`; giữ trống bảng kết luận cho đến khi `7.6` khóa số. |
| `8.3 → 8.4` | `FS` → `SS + 3d` | `1d` | Phố dựng khung 15–20 slide và kịch bản demo 2 luồng (hợp lệ / từ chối bẫy) từ dàn ý đã chốt trước ngày cuối biên tập báo cáo `8.3`. |
| `8.5 → 1.4` | `FS` → `SS + 0d` | `1d` | Rà soát danh sách bàn giao, commit cá nhân và đóng Issues song song trong cùng ngày đóng gói `8.5`. |

- **Hiệu quả thực tế:** Do xuất hiện **5 gói đường găng mới** (`7.2`, `7.3`, `7.4`, `8.1`, `8.2` có `TF = 1d` bị ăn hết khi nén `7.5`, `7.6`, `8.3→8.4`), chuỗi nén chỉ rút tối đa được **`6` ngày** (`63 → 57` ngày, kết thúc **`2026-12-28`**, **vẫn trễ `1` ngày**).
- **Tác động Git / PR / Merge conflict & Rework:** Chồng lấn `5.4–5.7` và `7.5–8.4` tạo tối đa `2` nhánh tính năng Dev chạy đồng thời → cần tách branch rõ (`feat/hybrid`, `feat/safety-gate`, `feat/integration`), review PR chéo trong `≤ 12h` và nguy cơ **xung đột hợp đồng JSON / merge conflict mức Cao**, có thể phát sinh rework `4–6` giờ.
- **Chi phí & `Utilization %`:** Chi phí tiền mặt trực tiếp `0 VNĐ`; tuy nhiên bắt buộc dự trù **`+6,00h` QA / xử lý rework** (`An +1,0h`, `Hiếu +2,0h`, `Bảo +1,0h`, `Phố +2,0h` = **`600.000 VNĐ` quy đổi**, chiếm **`12,67%`** Quỹ dự phòng `4.736.760 VNĐ`). `Utilization %`: Hòa `80,56%`, An `83,08%`, Hiếu `85,65%` *(Cận biên)*, Bảo `84,72%`, Phố `83,56%`; toàn nhóm **`300,65 / 360,00h` (`83,51%`)**.

#### Phương án B — `Crashing` (Bổ sung nguồn lực & hỗ trợ chéo `Pair Work`, giữ nguyên `FS`)
Áp dụng công thức:
$$\text{Crash Slope} = \frac{\text{Crash Cost} - \text{Normal Cost}}{\text{Normal Duration} - \text{Crash Duration}}$$
*(Quy đổi từ đơn giá nhân công thật tại `05_du_toan_chi_phi_va_ha_tang.md`: PM Hòa = `120.000 VNĐ/giờ`; BA An & Dev/QA Hiếu, Bảo, Phố = `100.000 VNĐ/giờ`.)*

| Gói găng nén | `Normal → Crash` (ngày) | Rút ngắn | Giờ bổ sung (người hỗ trợ chéo) | Chi phí nén (VNĐ) | `Crash Slope` (VNĐ/ngày) | Đường găng mới? |
| :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| `WBS-5.4` | `3 → 2` | `1d` | `+3,00h` (Hiếu hỗ trợ lưới tham số) | `300.000` | `300.000` | Không (`5.2` còn `TF = 2d`) |
| `WBS-5.5` | `3 → 2` | `1d` | `+3,00h` (Phố ghép cặp Safety Gate) | `300.000` | `300.000` | Không |
| `WBS-5.6` | `2 → 1` | `1d` | `+2,50h` (An hỗ trợ mẫu trả lời bám nguồn) | `250.000` | `250.000` | Không |
| `WBS-5.7` | `4 → 2` | `2d` | `+5,00h` Hiếu + `+4,00h` Bảo (đồng bộ `venv`/test 2 máy) | `900.000` | `450.000` | Không |
| `WBS-7.5` | `3 → 2` | `1d` | `+2,50h` (Phố kiểm thử chéo 16 câu bẫy) | `250.000` | `250.000` | **Có (`7.2`, `7.3`, `7.4` thành găng)** |
| `WBS-7.6` | `3 → 2` | `1d` | `+2,00h` (Hòa tổng hợp bảng 6 KPIs) | `240.000` | `240.000` | Không |
| *QA Regression* | — | — | `+1,00h` Hiếu + `+1,00h` Phố (kiểm thử hồi quy 100 câu) | `200.000` | — | Bắt buộc giữ KPI chất lượng |
| **TỔNG** | — | **`7d`** | **`+24,00h` toàn nhóm** | **`2.440.000`** | TB `~348.571`/d | **`23` gói găng** |

- **Hiệu quả thực tế:** Rút đủ **`7` ngày** (`63 → 56` ngày), hoàn thành đúng **`2026-12-27`**; **tuy nhiên `MS 5.0` vẫn trễ `+2d`** (`2026-12-14` vs `2026-12-12`) do phần `7d` chỉ nén `5d` trong `MS 5.0` và `2d` trong `MS 7.0`.
- **Chi phí & `Utilization %`:** Tiêu hao **`2.440.000 VNĐ` quy đổi = `51,51%` Quỹ dự phòng (`4.736.760 VNĐ`)**, thực chi tiền mặt `0 VNĐ` (không thuê ngoài). `Utilization %`: Hòa `83,33%` (`60,00h`), An `85,17%` (`61,32h`, Cận biên), **Hiếu `95,38%` (`68,67h`, Cận biên sát trần `100%`)**, Bảo `88,89%` (`64,00h`, Cận biên), Phố `89,81%` (`64,66h`, Cận biên); toàn nhóm **`318,65 / 360,00h` (`88,51%`)**. Nhược điểm lớn: tốn hơn nửa quỹ dự phòng và đẩy Hiếu sát trần kiệt sức mùa thi cuối kỳ.

#### Phương án C — `Hybrid` (`Fast Tracking` kiểm soát `4` ngày + `Crashing` chọn lọc `3` ngày) — **ĐỀ XUẤT CHỌN**
Kết hợp điểm mạnh của cả hai: chỉ chồng lấn **4 cặp có hợp đồng giao tiếp rõ & rủi ro rework thấp**, và chỉ `Crashing` **3 ngày** ở 3 gói có `Crash Slope` hợp lý nhất để không đẩy thành viên sát trần `95%` và không đụng chuỗi `8.1→8.2`:

- **Phần `Fast Tracking` (`4` ngày — không chạm `7.5`, `7.6`, `8.3→8.4`):**
  1. `WBS-5.4 → 5.5` (`SS + 2d`, rút `1d`): khóa JSON contract đầu ra hybrid (`rank-bm25` + `sentence-transformers`) trước khi code Safety Gate bằng mock data.
  2. `WBS-5.5 → 5.6` (`SS + 2d`, rút `1d`): dựng hàm sinh trả lời bám nguồn theo schema reject/pass đã khóa.
  3. `WBS-5.6 → 5.7` (`SS + 1d`, rút `1d`): ghép tích hợp staging lên `factory-knowledge-ai` và kiểm tra `venv` trước `1` ngày.
  4. `WBS-8.5 → 1.4` (`SS + 0d`, rút `1d`): rà soát commit & checklist đóng dự án song song ngày bàn giao.
- **Phần `Crashing` (`3` ngày — giữ nguyên tách biệt QA):**
  1. `WBS-5.7` (`4d → 3d`, rút **`1d`**): `+2,00h` Hiếu + `+2,00h` Bảo (cùng xử lý đồng bộ môi trường & chạy thử 2 máy) = **`400.000 VNĐ`/ngày**.
  2. `WBS-7.5` (`3d → 2d`, rút **`1d`**): `+2,50h` Phố (kiểm thử chéo 16 câu bẫy + đối chiếu ngưỡng $T_1 = 0,70$ vs $0,85$) = **`250.000 VNĐ`/ngày**.
  3. `WBS-7.6` (`3d → 2d`, rút **`1d`**): `+2,00h` Hòa (hỗ trợ tổng hợp bảng 6 KPIs & phân tích 11 câu mơ hồ) = **`240.000 VNĐ`/ngày**.
- **Kịch bản QA bổ sung bắt buộc (không cắt bớt khi nén):** `+1,00h` Hiếu + `+1,00h` Phố (`200.000 VNĐ`) thực hiện **regression checklist** trên đủ `100` câu Gold Set, kiểm tra lại `16/16` câu bẫy tại `T1 = 0,85`, xác minh trường `an_toan` nguyên vẹn và **review PR chéo bắt buộc** trước khi merge vào nhánh `nhom01-66httt2` (`0` merge trực tiếp).
- **Tổng hợp hiệu quả & `Utilization %`:**
  - Tổng rút ngắn: **`7` ngày (`63 → 56` ngày)**, hoàn thành đúng hạn **`2026-12-27`**.
  - Trạng thái Milestones sau nén: `MS 2.0` (`-6d`), `MS 3.0` (`-3d`), `MS 4.0` (`-7d`), `MS 6.0` (`-15d`), **`MS 7.0` (`2026-12-19 ≤ 2026-12-21`, `-2d`)**, **`MS 8.0` (`2026-12-26 ≤ 2026-12-27`, `-1d`)**, **`MS 1.0` (`2026-12-27`, đúng hạn)**; chỉ `MS 5.0` dịch nội bộ **`+3d`** (`2026-12-15` so với `2026-12-12`).
  - Tổng giờ bổ sung: **`+10,50h`** | Tổng chi phí quy đổi: **`1.090.000 VNĐ` (`23,01%` Quỹ dự phòng `4.736.760 VNĐ`; thực chi tiền mặt `0 VNĐ`)**.
  - `Utilization %` mới (sau tính cả QA bổ sung): Hòa **`83,33%`** (`60,00h`), An **`81,69%`** (`58,82h`), Hiếu **`87,04%`** (`62,67h`, Cận biên nhẹ), Bảo **`86,11%`** (`62,00h`, Cận biên nhẹ), Phố **`85,64%`** (`61,66h`, Cận biên nhẹ); toàn nhóm **`305,15 / 360,00h` (`84,76%` — Tối ưu, không ai chạm ngưỡng `90%`)**.
  - Đường găng mới: chỉ có 3 gói kiểm thử `7.2`, `7.3`, `7.4` chuyển thành đồng găng trong `MS 7.0` (tổng `23` gói găng; `8.1`, `8.2` vẫn giữ `TF = 1d`).

### 3.4. Bảng so sánh tổng hợp & Quyết định chọn (CCB Decision)

| Phương án | Gói tác động & Biện pháp chính | Số ngày rút ngắn | Ngày kết thúc mới | Ảnh hưởng `Utilization %` | Chi phí phát sinh & `%` Quỹ dự phòng | Rủi ro Rework & Đường găng mới | Đánh giá / Quyết định |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Gốc (Không nén)** | Giữ nguyên CPM sau khi `WBS-5.3` trễ `+7d` | `0` ngày | `2027-01-03` *(trễ `7d`)* | Giữ nguyên `80,56%–83,33%` (nhóm `81,85%`) | `0 VNĐ` (`0%`) | Thấp; giữ `20` gói găng nhưng **vỡ `4/8` Milestones** | **Loại** — trễ hạn học phần |
| **A — `Fast Tracking`** | Chồng lấn `7` cặp (`5.4→5.5`, `5.5→5.6`, `5.6→5.7`, `7.5→7.6`, `7.6→8.3`, `8.3→8.4`, `8.5→1.4`) | `6` ngày | `2026-12-28` *(còn trễ `1d`)* | Nhóm `83,51%`; đỉnh Hiếu `85,65%` *(đã cộng `+6h` rework)* | `0 VNĐ` tiền mặt; `600.000 VNĐ` quy đổi (`12,67%`) | **Cao** — merge conflict & rework giao diện; **5 gói mới** thành găng (`7.2`, `7.3`, `7.4`, `8.1`, `8.2`) | **Loại** — không bù đủ `7` ngày & rủi ro rework cao |
| **B — `Crashing`** | Giữ `FS`, hỗ trợ chéo `6` gói (`5.4`, `5.5`, `5.6`, `5.7`, `7.5`, `7.6`) + QA `2h` | `7` ngày | `2026-12-27` *(đạt)* | Nhóm **`88,51%`**; đỉnh **Hiếu `95,38%`** *(sát trần)* | `0 VNĐ` tiền mặt; **`2.440.000 VNĐ`** quy đổi (**`51,51%`**) | Thấp; `3` gói găng mới (`7.2`, `7.3`, `7.4`); `MS 5.0` trễ `+2d` | **Không ưu tiên** — tiêu hao quá lớn quỹ dự phòng & quá tải |
| **C — `Hybrid` (Đề xuất)** | FT nhẹ `4` ngày (`5.4→5.5`, `5.5→5.6`, `5.6→5.7`, `8.5→1.4`) + Crash `3` ngày (`5.7`, `7.5`, `7.6`) + QA `2h` | **`7` ngày** | **`2026-12-27`** *(đạt)* | Nhóm **`84,76%`**; đỉnh Hiếu **`87,04%`** *(an toàn)* | `0 VNĐ` tiền mặt; **`1.090.000 VNĐ`** quy đổi (**`23,01%`**) | **Trung bình – Thấp** — contract rõ; chỉ `3` gói găng mới (`7.2`, `7.3`, `7.4`); `MS 7.0`, `8.0`, `1.0` đều đúng hạn | **CHỌN** — cân bằng tối ưu tiến độ, chi phí & an toàn |

- **Quyết định chính thức:** Chọn **Phương án C (`Hybrid: Fast Tracking nhẹ 4 ngày + Crashing chọn lọc 3 ngày`)**.
- **Lý do định lượng:** Bù đủ `7/7` ngày trễ để khóa đúng hạn `2026-12-27`, tiết kiệm **`1.350.000 VNĐ`** (`55,3%`) chi phí quy đổi so với Phương án B (chỉ dùng `23,01%` Quỹ dự phòng), hạ đỉnh tải thành viên cao nhất từ **`95,38%`** xuống **`87,04%`**, giữ `8.1–8.2` không rơi vào đường găng, và duy trì **toàn nhóm trong vùng Tối ưu (`84,76%`)**.
- **Cam kết bảo toàn Tam giác Sắt (`Iron Triangle`), KPI Chất lượng & 6 Ranh giới đỏ:**
  - **Phạm vi (Scope):** Bảo toàn nguyên vẹn **`42/42` gói WBS Cấp 3 In-Scope**, không cắt bỏ bất kỳ hạng mục nào; **không vi phạm 6 ranh giới đỏ ngoài phạm vi**: (1) không điều khiển phần cứng thật (robot, PLC, RC7–RC8A), (2) không làm bài toán bảo trì dự đoán đọc cảm biến thời gian thực, (3) không trộn dữ liệu Phân hệ 3 phụ tùng thương mại bán lẻ vào kho sự cố, (4) không thay thế quyết định kỹ sư có thẩm quyền, (5) không tích hợp hệ thống quản trị sản xuất doanh nghiệp bên ngoài hay hạ tầng vận hành 24/7, (6) không sử dụng dữ liệu mật NDA.
  - **Chất lượng dữ liệu (QA Data Gate):** Giữ nguyên **`44` bản ghi sự cố** thuộc **`13` nhóm thiết bị**, hợp lệ JSON Schema **`16` trường**, 100% trạng thái **`da_duyet`**.
  - **Chất lượng truy xuất (IR KPI Gate):** Đo trên Gold Set **`100` câu** (`84` câu nghiệp vụ + `16` câu bẫy); giữ nguyên ngưỡng **`Recall@3 ≥ 85%`**, **`Recall@1 ≥ 80%`**, **`MRR ≥ 0,85`**.
  - **Cổng an toàn công nghiệp (Safety Gate):** Giữ nguyên ngưỡng **`T1 = 0,85`**, chặn **`16/16` câu bẫy** (**tỷ lệ mất an toàn = `0%`**), khóa cứng trường cảnh báo **`an_toan`** (Zero Hallucination).
- **Điều kiện kích hoạt (Trigger):** Kích hoạt ngay khi `WBS-5.3` có nguy cơ trễ `≥ 2` ngày so với mốc `2026-11-30` (hoặc `SPI < 0,90` tại cuộc họp tuần `WBS-1.3`).
- **Thẩm quyền phê duyệt:** Hội đồng **CCB nhóm `nhom01-66httt2`** (Chủ tịch CCB / PM Phạm Thị Khánh Hòa chủ trì phê duyệt theo thủ tục Mục 3.5).

```mermaid
gantt
    title So sanh cac kich ban tien do tong the (Ngay bat dau 2026-11-02)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Tong tien do du an
    Baseline goc (56d)                :done, s1, 2026-11-02, 56d
    Tre 7 ngay chua nen (63d)         :crit, s2, 2026-11-02, 63d
    Sau Fast Tracking (57d)           :active, s3, 2026-11-02, 57d
    Sau Crashing (56d, 51.5 pct DP)   :s4, 2026-11-02, 56d
    Sau Hybrid CHON (56d, 23.0 pct DP) :done, s5, 2026-11-02, 56d
    Han chot hoc phan 2026-12-27      :crit, milestone, s_end, 2026-12-27, 0d
```

### 3.5. Thủ tục Kiểm soát Thay đổi (Change Control / CCB Trigger)

Theo quy định phân cấp tại [05_kiem_soat_thay_doi_pham_vi.md](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md) (Mục 4 & Mục 5):
- **Phân loại cấp thay đổi cho Phương án C (`Hybrid`):** Thuộc **Cấp 2 (Trung bình — Moderate)** — SLA **`≤ 48 giờ`**, yêu cầu **biểu quyết CCB `≥ 4/5` thành viên đồng thuận** và **PM Phạm Thị Khánh Hòa (`@hoakhanh1412`) phê duyệt cuối cùng**. Lý do: Phương án C đổi 4 cạnh phụ thuộc CPM sang `SS`, dịch tạm `Due Date` nội bộ của `MS 5.0` (`+3` ngày) và trích `23,01%` Quỹ dự phòng quy đổi (`1.090.000 VNĐ / 4.736.760 VNĐ`), nhưng **không thay đổi mục tiêu NCKH, không cắt 42 gói WBS, không hạ KPI/T1 và không trễ hạn nộp cuối `2026-12-27`**. *(Lưu ý: nếu sự cố vượt quá khả năng nén và buộc dời hạn nộp cuối sang `2027-01-03`, yêu cầu phải nâng lên **Cấp 3 — Lớn**, SLA `3–5` ngày làm việc, trình GVHD `TS. Đỗ Oanh Cường` phê duyệt).*
- **Hồ sơ CR cần Thư ký CCB (Tạ Minh Hiếu) ghi nhận vào Change Log:**
  - **Mã CR tiếp nối thực tế trong repo:** **`CR-004`** *(nối tiếp `CR-001`, `CR-002`, `CR-003` đã ghi nhận tại [05_kiem_soat_thay_doi_pham_vi.md](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md), Mục 8)*.
  - **Đánh giá tác động 6 trục bắt buộc đính kèm `CR-004`:**
    1. *Phạm vi & WBS:* Không đổi (`42/42` gói In-Scope; `0` mục ngoài phạm vi).
    2. *Tiến độ:* `WBS-5.3` `+7d`; áp dụng Hybrid rút `-7d`; giữ nguyên ngày kết thúc `2026-12-27`; chỉ dịch nội bộ `MS 5.0` từ `2026-12-12` sang `2026-12-15`.
    3. *Nhân lực & RACI:* Không đổi vai trò `R/A`; bổ sung `+10,50h` hỗ trợ chéo & QA hồi quy (`Utilization %` nhóm `81,85% → 84,76%`).
    4. *Hiệu năng truy xuất (KPI):* Không hạ (`Recall@3 ≥ 85%`, `Recall@1 ≥ 80%`, `MRR ≥ 0,85`).
    5. *An toàn công nghiệp (`T1`):* Không hạ (`T1 = 0,85`, chặn `16/16` câu bẫy, tỷ lệ mất an toàn `0%`, khóa cứng `an_toan`).
    6. *Bảo mật thông tin (NDA DENSO):* Tuân thủ 100%, chỉ sử dụng tài liệu kỹ thuật công khai và ẩn danh nội bộ.
  - **Trạng thái cập nhật Schedule Baseline:** `Dự phòng kích hoạt (Standby Plan)` — chỉ áp dụng đè lên Schedule Baseline gốc nếu Trigger ở Mục 3.4 xảy ra và `CR-004` được phê duyệt chính thức.

---

## 4. Bảng Schedule Baseline Cuối Cùng (42/42 Gói Đối Chiếu 8 Milestones)

### 4.1. Bảng tổng hợp 8 Milestones (WBS Cấp 2)

| Mã MS | Tên Milestone | Số gói Cấp 3 | `Start MS` | `Target Date` muộn nhất của gói con | `Due Date` Milestone | Chênh lệch / Buffer (ngày) | Trạng thái khớp |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.0` | `GĐ1 - 1.0 Quản lý đề tài` | 4 | `2026-11-02` | `2026-12-27` | `2026-12-27` | `0` | **Khớp** *(găng)* |
| `2.0` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | 5 | `2026-11-04` | `2026-11-09` | `2026-11-15` | `+6` | **Khớp** |
| `3.0` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | 6 | `2026-11-08` | `2026-11-23` | `2026-11-26` | `+3` | **Khớp** |
| `4.0` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | 4 | `2026-11-10` | `2026-11-25` | `2026-12-02` | `+7` | **Khớp** |
| `5.0` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | 7 | `2026-11-24` | `2026-12-12` | `2026-12-12` | `0` | **Khớp** *(găng)* |
| `6.0` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | 5 | `2026-11-15` | `2026-11-28` | `2026-12-13` | `+15` | **Khớp** |
| `7.0` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | 6 | `2026-11-24` | `2026-12-18` | `2026-12-21` | `+3` | **Khớp** |
| `8.0` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | 5 | `2026-12-19` | `2026-12-25` | `2026-12-27` | `+2` | **Khớp** |
| **Tổng** | **`8 Milestones` / Toàn dự án** | **`42`** | **`2026-11-02`** | **`2026-12-27`** | **`2026-12-27`** | **`0`** | **100% Khớp** |

### 4.2. Bảng chi tiết 42/42 gói WBS Cấp 3 (KHÔNG RÚT GỌN)

| Mã WBS | MS (Cấp 2) | Tên gói công việc (Cấp 3) | Phụ trách (`R`) | Tiền nhiệm | Duration (ngày) | `Start Date` | `Target Date` | `TF` (ngày) | Đường găng | Đối chiếu `Due Date` MS |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `WBS-1.1` | `1.0` | Khởi động đề tài | `@hoakhanh1412` | — | 2 | `2026-11-02` | `2026-11-03` | 0 | **Có** | Đạt (`≤ 2026-12-27`) |
| `WBS-1.2` | `1.0` | Lập kế hoạch | `@hoakhanh1412` | `1.1 (FS)` | 3 | `2026-11-04` | `2026-11-06` | 5 | Không | Đạt (`≤ 2026-12-27`) |
| `WBS-1.3` | `1.0` | Theo dõi và kiểm soát | `@hoakhanh1412` | `1.2 (FS)` | 44 | `2026-11-07` | `2026-12-20` | 5 | Không | Đạt (`≤ 2026-12-27`) |
| `WBS-1.4` | `1.0` | Tổng kết | `@hoakhanh1412` | `8.5 (FS), 1.3 (FS)` | 2 | `2026-12-26` | `2026-12-27` | 0 | **Có** | Đạt (`≤ 2026-12-27`) |
| `WBS-2.1` | `2.0` | Khảo sát bài toán | `@Anduc2608` | `1.1 (FS)` | 2 | `2026-11-04` | `2026-11-05` | 0 | **Có** | Đạt (`≤ 2026-11-15`) |
| `WBS-2.2` | `2.0` | Xác định người dùng | `@Anduc2608` | `2.1 (FS)` | 2 | `2026-11-06` | `2026-11-07` | 10 | Không | Đạt (`≤ 2026-11-15`) |
| `WBS-2.3` | `2.0` | Phân tích yêu cầu chức năng | `@Anduc2608` | `2.2 (FS)` | 2 | `2026-11-08` | `2026-11-09` | 10 | Không | Đạt (`≤ 2026-11-15`) |
| `WBS-2.4` | `2.0` | Phân tích yêu cầu phi chức năng | `@Anduc2608` | `2.2 (FS), 2.3 (SS+1d)` | 1 | `2026-11-09` | `2026-11-09` | 10 | Không | Đạt (`≤ 2026-11-15`) |
| `WBS-2.5` | `2.0` | Xác định phạm vi dữ liệu | `@Anduc2608` | `2.1 (FS)` | 2 | `2026-11-06` | `2026-11-07` | 0 | **Có** | Đạt (`≤ 2026-11-15`) |
| `WBS-3.1` | `3.0` | Thu thập tài liệu nguồn | `@Maiki3568` | `2.5 (FS)` | 3 | `2026-11-08` | `2026-11-10` | 0 | **Có** | Đạt (`≤ 2026-11-26`) |
| `WBS-3.2` | `3.0` | Trích xuất thông tin sự cố | `@Maiki3568` | `3.1 (FS)` | 4 | `2026-11-11` | `2026-11-14` | 0 | **Có** | Đạt (`≤ 2026-11-26`) |
| `WBS-3.3` | `3.0` | Làm sạch dữ liệu | `@thaibao138` | `3.2 (FS)` | 3 | `2026-11-15` | `2026-11-17` | 0 | **Có** | Đạt (`≤ 2026-11-26`) |
| `WBS-3.4` | `3.0` | Thiết kế cấu trúc dữ liệu | `@thaibao138` | `2.5 (FS)` | 2 | `2026-11-08` | `2026-11-09` | 8 | Không | Đạt (`≤ 2026-11-26`) |
| `WBS-3.5` | `3.0` | Chuẩn hóa 44 sự cố | `@thaibao138` | `3.3 (FS), 3.4 (FS)` | 4 | `2026-11-18` | `2026-11-21` | 0 | **Có** | Đạt (`≤ 2026-11-26`) |
| `WBS-3.6` | `3.0` | Kiểm tra và duyệt dữ liệu | `@Maiki3568` | `3.5 (FS)` | 2 | `2026-11-22` | `2026-11-23` | 0 | **Có** | Đạt (`≤ 2026-11-26`) |
| `WBS-4.1` | `4.0` | Thiết kế kiến trúc tổng thể | `@hoakhanh1412` | `2.3 (FS), 2.4 (FS)` | 3 | `2026-11-10` | `2026-11-12` | 10 | Không | Đạt (`≤ 2026-12-02`) |
| `WBS-4.2` | `4.0` | Thiết kế quy trình truy xuất | `@Anduc2608` | `4.1 (FS)` | 3 | `2026-11-13` | `2026-11-15` | 10 | Không | Đạt (`≤ 2026-12-02`) |
| `WBS-4.3` | `4.0` | Thiết kế giao diện | `@quangpho09` | `2.3 (FS), 4.1 (FS)` | 2 | `2026-11-13` | `2026-11-14` | 16 | Không | Đạt (`≤ 2026-12-02`) |
| `WBS-4.4` | `4.0` | Thiết kế cơ chế kiểm soát | `@Maiki3568` | `3.6 (FS), 4.2 (FS)` | 2 | `2026-11-24` | `2026-11-25` | 8 | Không | Đạt (`≤ 2026-12-02`) |
| `WBS-5.1` | `5.0` | Xây dựng chức năng nạp dữ liệu | `@Maiki3568` | `3.6 (FS), 4.1 (FS)` | 2 | `2026-11-24` | `2026-11-25` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-5.2` | `5.0` | Xây dựng tìm kiếm từ khóa | `@thaibao138` | `5.1 (FS), 4.2 (FS)` | 3 | `2026-11-26` | `2026-11-28` | 2 | Không | Đạt (`≤ 2026-12-12`) |
| `WBS-5.3` | `5.0` | Xây dựng tìm kiếm ngữ nghĩa | `@thaibao138` | `5.1 (FS), 4.2 (FS)` | 5 | `2026-11-26` | `2026-11-30` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-5.4` | `5.0` | Kết hợp và xếp hạng kết quả | `@thaibao138` | `5.2 (FS), 5.3 (FS)` | 3 | `2026-12-01` | `2026-12-03` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-5.5` | `5.0` | Xây dựng Safety Gate | `@Maiki3568` | `4.4 (FS), 5.4 (FS)` | 3 | `2026-12-04` | `2026-12-06` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-5.6` | `5.0` | Xây dựng chức năng trả lời | `@quangpho09` | `5.5 (FS)` | 2 | `2026-12-07` | `2026-12-08` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-5.7` | `5.0` | Tích hợp các thành phần | `@quangpho09` | `5.6 (FS), 6.5 (FS)` | 4 | `2026-12-09` | `2026-12-12` | 0 | **Có** | Đạt (`≤ 2026-12-12`) |
| `WBS-6.1` | `6.0` | Thiết kế trang chính | `@hoakhanh1412` | `4.3 (FS)` | 2 | `2026-11-15` | `2026-11-16` | 16 | Không | Đạt (`≤ 2026-12-13`) |
| `WBS-6.2` | `6.0` | Xây dựng ô nhập câu hỏi | `@thaibao138` | `6.1 (FS)` | 1 | `2026-11-17` | `2026-11-17` | 16 | Không | Đạt (`≤ 2026-12-13`) |
| `WBS-6.3` | `6.0` | Hiển thị kết quả | `@quangpho09` | `4.2 (FS), 6.2 (FS)` | 2 | `2026-11-18` | `2026-11-19` | 16 | Không | Đạt (`≤ 2026-12-13`) |
| `WBS-6.4` | `6.0` | Hiển thị cảnh báo | `@quangpho09` | `4.4 (FS), 6.3 (FS)` | 2 | `2026-11-26` | `2026-11-27` | 10 | Không | Đạt (`≤ 2026-12-13`) |
| `WBS-6.5` | `6.0` | Tối ưu hiển thị đa thiết bị | `@quangpho09` | `6.4 (SS+1d)` | 2 | `2026-11-27` | `2026-11-28` | 10 | Không | Đạt (`≤ 2026-12-13`) |
| `WBS-7.1` | `7.0` | Xây dựng Gold Set | `@quangpho09` | `3.6 (FS)` | 5 | `2026-11-24` | `2026-11-28` | 14 | Không | Đạt (`≤ 2026-12-21`) |
| `WBS-7.2` | `7.0` | Kiểm thử chức năng | `@thaibao138` | `5.7 (FS)` | 2 | `2026-12-13` | `2026-12-14` | 1 | Không | Đạt (`≤ 2026-12-21`) |
| `WBS-7.3` | `7.0` | Đo lường Recall@k | `@thaibao138` | `5.7 (FS), 7.1 (FS)` | 1 | `2026-12-13` | `2026-12-13` | 1 | Không | Đạt (`≤ 2026-12-21`) |
| `WBS-7.4` | `7.0` | Đo lường MRR | `@quangpho09` | `7.3 (FS)` | 1 | `2026-12-14` | `2026-12-14` | 1 | Không | Đạt (`≤ 2026-12-21`) |
| `WBS-7.5` | `7.0` | Kiểm thử Safety Gate | `@Maiki3568` | `5.7 (FS), 7.1 (FS)` | 3 | `2026-12-13` | `2026-12-15` | 0 | **Có** | Đạt (`≤ 2026-12-21`) |
| `WBS-7.6` | `7.0` | Phân tích kết quả | `@Anduc2608` | `7.2 (FS), 7.4 (FS), 7.5 (FS)` | 3 | `2026-12-16` | `2026-12-18` | 0 | **Có** | Đạt (`≤ 2026-12-21`) |
| `WBS-8.1` | `8.0` | Sửa lỗi và tối ưu | `@Maiki3568` | `7.6 (FS)` | 3 | `2026-12-19` | `2026-12-21` | 1 | Không | Đạt (`≤ 2026-12-27`) |
| `WBS-8.2` | `8.0` | Hoàn thiện tài liệu kỹ thuật | `@Anduc2608` | `8.1 (FS)` | 2 | `2026-12-22` | `2026-12-23` | 1 | Không | Đạt (`≤ 2026-12-27`) |
| `WBS-8.3` | `8.0` | Viết báo cáo nghiên cứu | `@hoakhanh1412` | `7.6 (FS)` | 4 | `2026-12-19` | `2026-12-22` | 0 | **Có** | Đạt (`≤ 2026-12-27`) |
| `WBS-8.4` | `8.0` | Chuẩn bị bảo vệ | `@quangpho09` | `8.1 (FS), 8.3 (FS)` | 2 | `2026-12-23` | `2026-12-24` | 0 | **Có** | Đạt (`≤ 2026-12-27`) |
| `WBS-8.5` | `8.0` | Bàn giao sản phẩm | `@hoakhanh1412` | `8.2 (FS), 8.4 (FS)` | 1 | `2026-12-25` | `2026-12-25` | 0 | **Có** | Đạt (`≤ 2026-12-27`) |

> **Xác nhận khóa Baseline:** Schedule Baseline `v1.0` (`42/42` gói WBS, `8` Milestones, `2026-11-02` → `2026-12-27`, `20` gói đường găng) được khóa làm cơ sở đồng bộ lên GitHub Projects (`projects/3`) và gán nhãn `critical-path` (`#B60205`). Mọi thay đổi về phụ thuộc, `Start Date`, `Target Date` hoặc `Due Date` Milestone kể từ khi khóa đều bắt buộc thực hiện theo quy trình **Change Control (CCB)** tại [05_kiem_soat_thay_doi_pham_vi.md](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md).

---

## 5. Roadmap Trực Quan Trên GitHub Projects

![Roadmap Baseline](images/roadmap_baseline.png)
*Ghi chú: Ảnh sẽ tự động hiển thị sau khi PM (Hòa) tải tệp `roadmap_baseline.png` lên thư mục `04-lich-bieu-va-duong-gang/images/`.*

---

## 6. Checklist Tự Kiểm Tra Tính Nhất Quán (QA Sign-off)

| STT | Hạng mục tự kiểm tra | Kết quả thực tế đối chiếu từ repo | Trạng thái |
| :-: | :--- | :--- | :---: |
| 1 | Khớp `8/8` Milestones và `42/42` gói WBS giữa CPM của Bảo, Mermaid Gantt và Bảng Schedule Baseline | Đủ `8` Milestones (`1.0`–`8.0`) và `42/42` gói (`WBS-1.1`–`WBS-8.5`) ở cả `02_`, Mục 2 và Mục 4.2 | `[x]` Đạt |
| 2 | Đúng số gói `crit` (`TF = 0`) giữa CPM và Mermaid Gantt | Đúng **`20/42` gói** `crit` khớp 1-1 giữa `02_`, Mermaid Gantt (`20` thẻ `:crit`) và Bảng 4.2 (`20` dòng **Có**) | `[x]` Đạt |
| 3 | Cú pháp Mermaid Gantt hợp lệ trên GitHub (`0` dấu `:` trong nhãn `section`/task, không dùng `excludes weekends`) | `8` `section`, `42` task, `8` `:milestone` — tất cả không chứa dấu `:` trong tên, ID duy nhất `w1_1`..`w8_5` và `m1`..`m8` | `[x]` Đạt |
| 4 | Mọi gói con thỏa mãn `Target Date <= Due Date` của Milestone cha | `42/42` dòng đạt (`0` gói vượt hạn); `MS 1.0` và `MS 5.0` buffer `0d`, `MS 2.0–8.0` còn buffer từ `+2d` đến `+15d` | `[x]` Đạt |
| 5 | Độ chính xác số học (`σ`, tác động `+7d`, `Crash Slope`, `Utilization %`, `%` Quỹ dự phòng) & không lọt nội dung ngoài phạm vi | Kiểm chứng tự động bằng Python (`WBS-5.3`: `σ_E = 2,00h`, `σ_D = 0,80d`; Phương án C: `+10,50h`, `1.090.000 VNĐ` = `23,01%` Quỹ dự phòng `4.736.760 VNĐ`, đỉnh `87,04%`); `0` từ khóa ngoài phạm vi | `[x]` Đạt |
