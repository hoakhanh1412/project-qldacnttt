# Cơ Cấu Nguồn Lực (RBS), Ma Trận Kỹ Năng, Quỹ Thời Gian Khả Dụng Và Hạ Tầng Dự Án NCKH

## 1. Thông Tin Chung

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thời gian thực hiện kế hoạch:** 08 tuần (`02/11/2026` – `27/12/2026`, khớp lộ trình 8 Milestones trong Task 02)
- **Link GitHub Project (Public):** `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`)
- **Tài liệu đầu vào & tham chiếu đồng bộ:**
  - **Task 01 (`01-pham-vi-du-an/`):** `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` (09 hạng mục Out-of-Scope, ràng buộc NDA & an toàn), `03_wbs_phan_ra_cong_viec.md` (08 hạng mục WBS Cấp 2, **42 gói công việc** `1.1`–`8.5`), `04_raci_va_kiem_soat_pham_vi.md` (RACI), `05_kiem_soat_thay_doi_pham_vi.md` (5 Ranh giới đỏ, `CR-001`–`CR-003`) và `../../../danhsachnhom.md`.
  - **Task 02 (`02-github-projects/`):** `01_cau_hinh_github_project.md` (8 Milestones, 11 Labels, Custom Fields, 3 Views), `02_bang_anh_xa_wbs_issues.md` (Ma trận 42 Issues In-Scope, tổng nỗ lực cơ sở **202 giờ công**) và `03_phan_cong_va_can_bang_tai.md` (gồm xử lý `[CR-01]` Issue `#36`).
  - **Task 03 (`03-uoc-luong-nguon-luc/`):** `02_bang_uoc_luong_pert_wbs.md` (v3.0 — `294,65` giờ PERT), `03_danh_gia_va_can_bang_nguon_luc.md` & `05_du_toan_chi_phi_va_ha_tang.md` (Đồng bộ `Available Hours = 360,00` giờ và dự toán VNĐ).
- **Ngày cập nhật:** 21/12/2026 — **Phiên bản:** v1.3 *(đồng bộ Hướng A: `12,00h/tuần`, `360,00h` khả dụng, `294,65h` PERT)*

### 1.1. Bảng đối chiếu chuẩn hóa đầu vào từ Task 01 & Task 02

| Nguồn đầu vào | Hạng mục đối chiếu | Số liệu chuẩn khóa từ Task 01 & Task 02 | Cách kế thừa trong Task 03 |
| :--- | :--- | :--- | :--- |
| **Task 01** (`03_wbs...`, `04_raci...`) | Số gói công việc hợp lệ (**In-Scope**) | **08** hạng mục Cấp 2 (`1.0`–`8.0`) / **42** gói công việc (`1.1`–`8.5`) | 100% 42 gói có mặt trong RBS, Skill Matrix & bảng ước lượng PERT. |
| **Task 01** (`02_tuyen_bo...`, `05_kiem_soat...`) | Hạng mục **Out-of-Scope** & Ranh giới đỏ | **09** hạng mục Out-of-Scope + **05** Ranh giới đỏ (không nạp Phân hệ 3 Aftermarket) | **Tuyệt đối không** đưa vào bảng ước lượng nhân lực/chi phí (đáp ứng `C03`). |
| **Task 02** (`01_cau_hinh...`) | Hạ tầng GitHub Project Public | `https://github.com/users/hoakhanh1412/projects/3` (3 Views: Table, Board, Roadmap) | Khai báo trực tiếp trong RBS Nhóm 3 & bảng hạ tầng Mục 5. |
| **Task 02** (`02_bang_anh_xa...`, `03_phan_cong...`) | Phân bổ Issues, nỗ lực cơ sở & lịch trình | **42** Issues (`202` giờ công nền sơ bộ: Hòa `40h`, An `40h`, Hiếu `40h`, Bảo `41h`, Phố `41h`) trong **08 tuần** (`02/11`–`27/12/2026`); `[CR-01]` `#36` đã đóng `Close as not planned` | Đối chiếu trực tiếp với `Available Hours = 360,00` giờ công (`72,00h`/người) để đánh giá `Utilization %` và cân bằng tải. |

### 1.2. Quy ước đơn vị đo và quy tắc làm tròn (Bước 1 — Mục 7)

- **Đơn vị đo thống nhất:** Nhân lực tính theo **giờ công (`person-hours`)**; toàn bộ chi phí tài chính quy đổi nhất quán sang **VNĐ** (không trộn đơn vị tiền tệ).
- **Quy tắc chữ số thập phân & làm tròn:** Các bảng tính trung gian (`Available Hours`, giá trị kỳ vọng PERT `E`, độ lệch chuẩn `sigma`, `Utilization %`) giữ **02 chữ số thập phân** (ví dụ `72,00` giờ, `360,00` giờ); khi cập nhật trường `Estimate` (kiểu `Number`) lên GitHub Project, làm tròn có kiểm soát về số nguyên giờ gần nhất (`round(E)`) và vẫn giữ nguyên giá trị `E` chính xác ở bảng PERT (`02_bang_uoc_luong_pert_wbs.md`).

---

## 2. Cơ Cấu Phân Rã Nguồn Lực (RBS — Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ đề tài NCKH được phân rã theo đúng **4 nhóm RBS** bắt buộc (tất cả tiền tệ quy đổi nhất quán sang **VNĐ**, mọi tài nguyên miễn phí đều ghi rõ giới hạn và rủi ro hết hạn mức):

```mermaid
flowchart TD
    RBS["RBS — NGUỒN LỰC DỰ ÁN NCKH<br/>(nhom01-66httt2)"] --> R1["1. Nhân lực<br/>(Human Resources)"]
    RBS --> R2["2. Hạ tầng, thiết bị<br/>(Hardware / Compute)"]
    RBS --> R3["3. Phần mềm, API, dữ liệu<br/>(Software, APIs & Data)"]
    RBS --> R4["4. Ngân sách, dự phòng<br/>(Budget & Contingency)"]

    R1 --> R1A["5 thành viên 66HTTT2<br/>(PM, BA, 3 Dev/QA)<br/>Focus Factor = 0,75"]
    R2 --> R2A["05 Laptop cá nhân, ĐT/Tablet,<br/>Colab/Kaggle Free, Web Demo Hosting"]
    R3 --> R3A["VS Code, Git/GitHub, Python >= 3.10,<br/>44 lỗi JSON/CSV, 100 câu Gold Set"]
    R4 --> R4A["Nhân công quy đổi: 30.578.400 VNĐ<br/>Phi nhân sự: 1.000.000 VNĐ<br/>Contingency Reserve 15%: 4.736.760 VNĐ"]
```

### Bảng tổng hợp 4 nhóm RBS chuẩn

| Nhóm RBS | Thành phần bắt buộc trong dự án DENSO Việt Nam | Định lượng / Quy mô hiện có | Chi phí quy đổi (VNĐ) & Giới hạn / Rủi ro |
| :--- | :--- | :--- | :--- |
| **1. Nhân lực** | 05 thành viên (`Hòa` PM, `An` BA, `Hiếu` Dev/QA, `Bảo` Dev/QA, `Phố` Dev/QA); chấm năng lực thang 1–5; quỹ giờ rảnh `12,00 giờ/tuần` × `8 tuần`; `Focus Factor = 0,75`. | **05 thành viên**<br>Tổng quỹ khả dụng: **`360,00` giờ công** (`72,00` giờ/người) | Nhân công quy đổi giả định: **`30.578.400 VNĐ`** *(55,67h PM × 120.000 VNĐ + 238,98h BA/Dev/QA × 100.000 VNĐ theo PERT `294,65h`)*; Thực chi: `0 VNĐ`. |
| **2. Hạ tầng, thiết bị** | - **Máy cá nhân:** 05 laptop của 5 thành viên (CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD trống ≥ 10 GB), không có GPU rời chuyên dụng.<br>- **ĐT/Tablet:** 02–03 thiết bị kiểm thử Responsive.<br>- **Colab/Kaggle:** Gói Free Tier (GPU T4 / 12–16 GB RAM) dự phòng.<br>- **Hosting Demo Web:** Nền tảng `qoder.website` (`factory-knowledge-ai-cj2gurs9hod.qoder.website`). | - **05 máy** × 2 tháng (10 máy-tháng)<br>- **02–03** thiết bị di động<br>- Tối đa **20 giờ GPU** Colab/Kaggle Free<br>- **01 gói** Web Demo (02 tháng) | Điện năng/Internet/khấu hao quy đổi: **`500.000 VNĐ`** (thực chi: `0 VNĐ`).<br>*Rủi ro hết hạn mức:* Colab/Kaggle giới hạn phiên (~12h) và quota GPU ngày; Demo miễn phí phụ thuộc uptime nền tảng. |
| **3. Phần mềm, API, dữ liệu** | - **IDE & QLDA:** VS Code, Git/GitHub (`hoakhanh1412/project-qldacnttt`), GitHub Projects (Public), Mermaid, Excel.<br>- **Thư viện:** Python ≥ 3.10, `jsonschema`, `BM25/TF-IDF`, `Semantic Embedding` mã nguồn mở.<br>- **API (tùy chọn):** API LLM Free Tier (< 500K token kiểm thử, không bắt buộc).<br>- **Dataset:** `ban-ghi-loi.schema.json` (16 trường), `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` (44 lỗi), `bo_cau_hoi_dap_an_chuan_100_cau.json` (100 câu), `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv`. | - **05 tài khoản** GitHub & VS Code<br>- **44 bản ghi lỗi** (< 5 MB, 13 nhóm thiết bị)<br>- **100 câu Gold Set** (< 2 MB: 84 nghiệp vụ + 16 bẫy)<br>- Phân hệ 2 đối chứng (< 10 MB); Phân hệ 3 tách biệt | Phần mềm/dữ liệu công khai: **`0 VNĐ`**.<br>API LLM dự trù tối đa: **`200.000 VNĐ`** (Free Tier `0 VNĐ`).<br>*Giới hạn:* API miễn phí giới hạn RPM/TPM/token và cấm gửi dữ liệu mật NDA. |
| **4. Ngân sách, dự phòng** | - **Chi phí trực tiếp:** In ấn báo cáo/bảo vệ (~60.000 VNĐ × 5) + dự phòng API.<br>- **Nhân công quy đổi giả định:** Thực hành dự toán theo vai trò.<br>- **Contingency Reserve (15%):** Tách thành dòng riêng theo chuẩn `10%–20%`. | - Base Cost quy đổi: **`31.578.400 VNĐ`**<br>- Dự phòng **15%**: **`4.736.760 VNĐ`** (`44,20` giờ công)<br>- Thực chi tối đa: **`575.000 VNĐ`** | Tổng ngân sách dự kiến (`BAC`): **`36.315.160 VNĐ`** *(thực chi sinh viên tối đa `575.000 VNĐ` ≈ `115.000 VNĐ/người`)* — đồng bộ 100% với `02_` và `05_du_toan_chi_phi_va_ha_tang.md`. |

---

## 3. Bảng RBS Nhân Sự & Quỹ Giờ Khả Dụng (Available Hours)

### 3.1. Công thức và tham số tính

- **Thời gian thực hiện kế hoạch:** `8` tuần (`02/11/2026` – `27/12/2026`).
- **Giờ rảnh/tuần:** `12,00` giờ/tuần cho mỗi thành viên — **đã trừ** lịch học chính khóa trên lớp, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân tại Trường Đại học Thủy Lợi (đáp ứng Checklist `C09`).
- **Focus Factor:** **`0,75`** (nằm trong khoảng `0,70 – 0,80`, khấu trừ `25%` thời gian họp, chuyển ngữ cảnh, xử lý lỗi môi trường).
- **Công thức mỗi dòng:**
  $$\text{Available Hours} = \text{Giờ rảnh/tuần} \times \text{Focus Factor} \times \text{Số tuần}$$

### 3.2. Bảng RBS nhân sự chuẩn (Bước 2 — Mục 8.1)

| Thành viên | Vai trò | Giờ rảnh/tuần | Focus Factor | Số tuần | Available Hours |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Phạm Thị Khánh Hòa** (`2451160778` — `@hoakhanh1412`) | `PM` (Nhóm trưởng) | `12,00` | `0,75` | `8` | **`72,00` giờ** |
| **Nguyễn Thắng Đức An** (`2451160740` — `@Anduc2608`) | `BA` (Business Analyst) | `12,00` | `0,75` | `8` | **`72,00` giờ** |
| **Tạ Minh Hiếu** (`2451160776` — `@Maiki3568`) | `Dev/QA` (Scope Control) | `12,00` | `0,75` | `8` | **`72,00` giờ** |
| **Nguyễn Hữu Thái Bảo** (`2251172248` — `@thaibao138`) | `Dev/QA` (Planning) | `12,00` | `0,75` | `8` | **`72,00` giờ** |
| **Nguyễn Quang Phố** (`2251172448` — `@quangpho09`) | `Dev/QA` | `12,00` | `0,75` | `8` | **`72,00` giờ** |
| **TỔNG CỘNG TOÀN NHÓM** | **5 thành viên** | **60,00** | **0,75** | **8** | **`360,00` giờ** |

*(Kiểm chứng đồng bộ: Kết quả `72,00` giờ/người và `360,00` giờ toàn nhóm khớp 100% với Bảng Mục 2.1 trong `03_danh_gia_va_can_bang_nguon_luc.md`.)*

---

## 4. Ma Trận Kỹ Năng (Skill Matrix), Skill Gap & Phương Án Đào Tạo / Pair Work

### 4.1. Quy ước thang đánh giá năng lực (1–5)

| Mức điểm | Ý nghĩa năng lực |
| :---: | :--- |
| **1** | Chưa biết hoặc mới làm quen, cần hướng dẫn nhiều |
| **2** | Biết cơ bản, tự làm tác vụ đơn giản theo hướng dẫn |
| **3** | Làm được công việc cơ bản độc lập ở mức chuẩn |
| **4** | Thành thạo, xử lý tốt bài toán phức tạp và hỗ trợ được người khác |
| **5** | Chuyên gia, có thể dẫn dắt kỹ thuật và review cho cả nhóm |

### 4.2. Bảng Skill Matrix (Bước 2 — Mục 8.2)

| Thành viên | Python/ML | Xử lý dữ liệu | Hệ thống | BA/Tài liệu | QA/Thử nghiệm |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Phạm Thị Khánh Hòa** (`PM`) | `2` | `3` | `3` | `4` | `3` |
| **Nguyễn Thắng Đức An** (`BA`) | `2` | `3` | `3` | `4` | `3` |
| **Tạ Minh Hiếu** (`Dev/QA`) | `3` | `4` | `3` | `3` | `4` |
| **Nguyễn Hữu Thái Bảo** (`Dev/QA`) | `4` | `4` | `3` | `2` | `4` |
| **Nguyễn Quang Phố** (`Dev/QA`) | `3` | `3` | `4` | `2` | `4` |

*(Ghi chú đối chiếu: 5 cột kỹ năng trên khớp đúng mẫu Mục 8.2 của đề bài TH3 và đồng bộ với bảng chi tiết 8 kỹ năng trong `03_danh_gia_va_can_bang_nguon_luc.md` Mục 3.1: `Python/ML` = Truy xuất lai Python; `Xử lý dữ liệu` = Chuẩn hóa JSON Schema 16 trường; `Hệ thống` = Kiến trúc & Giao diện Web Demo; `BA/Tài liệu` = Phân tích nghiệp vụ & đặc tả NDA — riêng kỹ năng viết báo cáo/slide thuyết trình ở cuối kỳ của Bảo là `3` và Phố là `4`; `QA/Thử nghiệm` = Safety Gate $T_1 = 0,85$, Gold Set 100 câu, Recall@k & MRR.)*

### 4.3. Tổng hợp Skill Gap, SPOF, Số giờ dự kiến đào tạo và Cặp ghép Pair Work

Để đáp ứng yêu cầu *"Ghi thêm tổng số giờ dự kiến cần đào tạo và cặp ghép Pair Work cho từng gap"* và tránh điểm nghẽn đơn điểm (**SPOF**):

| Mã Gap / SPOF | Mô tả khoảng trống kỹ năng / điểm nghẽn (WBS liên quan) | Mức yêu cầu vs Thực tế | Giờ dự kiến đào tạo / tự nghiên cứu | Cặp ghép `Pair Work` & Phương án xử lý |
| :---: | :--- | :---: | :---: | :--- |
| **GAP-01** *(Domain Knowledge)* | Kiến thức thực tế vận hành dây chuyền robot công nghiệp DENSO (VS, HS, HM, VP, XR; bộ điều khiển RC7/RC7M/RC8/RC8A) để thu thập đúng từ đồng nghĩa hiện trường (`WBS-2.1`, `3.2`, `3.5`). | Yêu cầu: `3–4`<br>Nhóm: `2–3` (kiến thức miền) | **`4,0` giờ**<br>*(Đọc trước tài liệu DENSO Robotics công khai tại `WBS-2.1` & `WBS-3.1`)* | **An (`BA`) ↔ Hiếu (`Dev/QA`) ↔ Bảo (`Dev/QA`)**: cùng rà soát tài liệu nguồn công khai, xây bảng từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`) và tách ranh giới Phân hệ 3 Aftermarket. |
| **GAP-02 / SPOF-01** *(Python/ML — Hybrid Retrieval)* | Lõi tìm kiếm ngữ nghĩa & kết hợp xếp hạng `BM25/TF-IDF + Semantic Reranking` (`WBS-5.2`, `5.3`, `5.4`) đang dồn vào **Bảo** (mức `4`), trong khi các bạn khác mức `2–3`. | Yêu cầu: `4`<br>Backup hiện tại: `3` (`Hiếu`, `Phố`) | **`3,0` giờ**<br>*(Chia sẻ code mẫu & chạy thử pipeline cục bộ trước `WBS-5.3`)* | **Bảo (`R`, mức 4) ↔ Hiếu (`Backup`, mức 3) & Phố (`Backup`, mức 3)**: ghép cặp `Pair Work` đọc/review module embedding và reranking để có ít nhất 2 người nắm lõi code. |
| **GAP-03 / SPOF-02** *(Safety Gate $T_1 = 0,85$)* | Thiết kế, hiệu chỉnh ngưỡng từ vựng $T_1 = 0,85$ và kiểm thử 16 câu bẫy để bảo đảm Zero Hallucination (`WBS-4.4`, `5.5`, `7.5`) tập trung vào **Hiếu**. | Yêu cầu: `4`<br>Hiếu: `4`; Phố/Bảo/An: `3–4` | **`2,0` giờ**<br>*(Thử nghiệm chéo giữa ngưỡng `0,70` và `0,85` trên Gold Set)* | **Hiếu (`R`, mức 4) ↔ Phố (`Backup`, mức 4) ↔ An (`BA`, mức 3)**: đối chiếu chéo các ca từ chối sai/đúng trên 100 câu Gold Set trước khi chốt ngưỡng. |
| **GAP-04 / SPOF-03** *(Hệ thống UI Demo & Tích hợp)* | Tích hợp end-to-end và xây dựng giao diện hiển thị kết quả, cảnh báo an toàn, responsive đa thiết bị (`WBS-5.6`, `5.7`, `6.3`–`6.5`) tập trung vào **Phố** (mức `4`). | Yêu cầu: `3–4`<br>Phố: `4`; Hòa/Bảo: `3` | **`2,0` giờ**<br>*(Thống nhất khung UI & hướng dẫn test DevTools)* | **Phố (`R`, mức 4) ↔ Hòa (`Backup`, mức 3) ↔ An (`BA`, mức 3)**: Hòa hỗ trợ đồng bộ trang chính (`6.1`) với kết quả/responsive (`6.3`, `6.5`); An kiểm tra câu trả lời bám nguồn (`5.6`). |
| **GAP-05** *(BA/Tài liệu cho khối Dev)* | Kỹ năng viết báo cáo NCKH, chuẩn hóa tài liệu kỹ thuật của **Bảo** và **Phố** ở mức `2` khi tham gia `WBS-8.3`, `8.4`, `8.5`. | Yêu cầu: `4`<br>Bảo/Phố: `2`; Hòa/An: `4` | **`1,0` giờ**<br>*(Dùng template chuẩn báo cáo & slide nhóm)* | **Hòa (`PM`, mức 4) & An (`BA`, mức 4) ↔ Bảo & Phố**: Hòa/An biên tập khung báo cáo và review nội dung kỹ thuật do Bảo/Phố đóng góp. |
| **TỔNG** | **5 nhóm Gap / SPOF đã nhận diện** | — | **`12,00` giờ đào tạo/chuẩn bị** *(được trích trực tiếp vào nỗ lực ước lượng PERT của 08 gói WBS `2.1`, `3.1`, `4.4`, `5.3`, `5.6`, `5.7`, `7.5`, `8.3` thay vì bỏ qua)* | **0% SPOF không có người dự phòng (`Backup`)** |

---

## 5. Bảng Hạ Tầng, Công Cụ Và Dữ Liệu (Bước 2 — Mục 8.3)

Bảng dưới đây tuân thủ đúng 4 nhóm cấu hình của Mục 8.3 (đề bài TH3), làm rõ khả năng cung ứng, giới hạn miễn phí và ràng buộc dữ liệu/API:

| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn & Ràng buộc thực tế |
| :--- | :--- | :--- | :--- |
| **Máy tính/GPU** | **05 Laptop/PC cá nhân** của 5 thành viên (CPU đa nhân Core i5/Ryzen 5+, RAM `8–16 GB`, SSD trống ≥ `10 GB`, không bắt buộc GPU rời); **02–03 thiết bị di động/tablet** kiểm thử Responsive. | **Có sẵn 05 máy × 02 tháng** (`10` máy-tháng). Đủ năng lực chạy `Python ≥ 3.10`, `BM25/TF-IDF`, `Semantic Reranking` nhẹ và `localhost` Demo cho quy mô 44 bản ghi + 100 câu Gold Set (< 2 GB RAM). | Giới hạn RAM `8 GB` và không có GPU rời trên một số máy sinh viên: nếu chạy mô hình embedding quá lớn sẽ chậm tốc độ suy luận. *Biện pháp:* ưu tiên mô hình embedding nhẹ hoặc tính sẵn vector trên Cloud Free. |
| **Cloud/GPU** | **Google Colab / Kaggle Free Tier** (GPU T4 / RAM `12–15 GB`); **Hosting Demo Web miễn phí** (`https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`). | **Tối đa 20 giờ GPU/tháng** (ước dùng `0–10` giờ/tháng khi cần tính embedding nặng); **01 gói Web Demo** hoạt động trực tuyến trong 02 tháng. | **Giới hạn miễn phí & rủi ro hết hạn mức:** Colab/Kaggle giới hạn thời lượng phiên (~12 giờ), ngắt kết nối khi nhàn rỗi và giới hạn quota GPU/tuần; Web hosting miễn phí phụ thuộc uptime bên cung cấp. *Phương án thay thế:* chạy 100% cục bộ bằng `BM25/TF-IDF` + vector lưu sẵn và demo dự phòng trên `localhost` / GitHub Pages (`0 VNĐ`). |
| **API/Dữ liệu** | - **Dataset In-Scope:** `ban-ghi-loi.schema.json` (16 trường), `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` (**44 bản ghi lỗi** thuộc 13 nhóm thiết bị, < `5 MB`), `bo_cau_hoi_dap_an_chuan_100_cau.json` (**100 câu Gold Set**, < `2 MB`), `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv`.<br>- **Dữ liệu đối chứng & loại trừ:** Phân hệ 2 (< `10 MB`); Phân hệ 3 Aftermarket (tách biệt hoàn toàn).<br>- **API LLM (tùy chọn):** Free Tier (< `500.000` token kiểm thử nếu thử nghiệm so sánh bổ sung). | - **Dataset:** Sẵn có **100%** do nhóm tự tổng hợp, chuẩn hóa từ tài liệu kỹ thuật công khai **DENSO Robotics Knowledge Base** và gán nhãn Gold Set.<br>- **API LLM:** Free Tier `0 VNĐ` (hoặc dự trù tối đa `200.000 VNĐ` trong `05_du_toan_chi_phi_va_ha_tang.md`). | - **Điều khoản, giấy phép & NDA:** Toàn bộ dataset dùng tài liệu công khai hợp pháp và ẩn danh phân xưởng nội bộ, **không vi phạm NDA** và **không trộn Phân hệ 3**.<br>- **Giới hạn API miễn phí:** Có giới hạn RPM/TPM/token và rủi ro hết hạn mức hoặc lỗi mạng.<br>- **Kiểm tra điều kiện hủy thí nghiệm:** Vì dataset có nguồn công khai hợp pháp (không thiếu giấy phép) và bài toán truy xuất cốt lõi vận hành hoàn toàn cục bộ không phụ thuộc bắt buộc vào API trả phí (chế độ fallback: `BM25/TF-IDF` + embedding mã nguồn mở + trích xuất bám nguồn trực tiếp), dự án **không bị ràng buộc hủy thí nghiệm** và khả thi để thực hiện. |
| **Phần mềm** | **IDE & QLDA:** VS Code, Git, GitHub (`hoakhanh1412/project-qldacnttt`), GitHub Project Public (`https://github.com/users/hoakhanh1412/projects/3`), Draw.io/Mermaid, Excel.<br>**Môi trường AI:** `Python ≥ 3.10` (`venv`), thư viện mã nguồn mở (`jsonschema`, `rank-bm25`/TF-IDF, `pandas`, embedding open-source), trình duyệt Chrome/Edge/Safari. | **Miễn phí / Open-source** (MIT/BSD/Apache 2.0) cho **05 tài khoản/máy** thành viên; **01 bộ pipeline** chuẩn. | **Giới hạn tài khoản miễn phí:** GitHub Free yêu cầu bật Issues trên kho Fork và đặt GitHub Project ở chế độ **Public** để giảng viên chấm điểm; cần khóa danh sách gói qua `requirements.txt` để tránh lệch phiên bản giữa 5 máy. |

---

## 6. Đối Chiếu Tiêu Chí Nghiệm Thu (Mục 14) & Checklist Liên Quan (Mục 12)

Tệp `01_co_cau_va_nang_luc_nguon_luc.md` đáp ứng trực tiếp **Tiêu chí 1 (`2,0 / 10,0` điểm)** và cung cấp minh chứng cho các tiêu chí Checklist sau của **Bài thực hành 03 (TH3)**:

| Hạng mục đánh giá (DOCX TH3) | Yêu cầu bắt buộc của giảng viên | Minh chứng đối chiếu ngay trong tệp `01_` | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Tiêu chí 1 — RBS và năng lực thực tế (`2,0 điểm`)** | Đủ 4 nhóm RBS, Skill Matrix 1–5, Available Hours trừ lịch học/thi | **Mục 2** (4 nhóm RBS quy đổi VNĐ), **Mục 3.2** (Bảng 8.1 đủ 5 thành viên = `360,00` giờ), **Mục 4.2 & 4.3** (Skill Matrix 1–5, 5 Gap/SPOF, `12,00` giờ đào tạo & Pair Work) | Đạt |
| **Checklist `C03` & `C04`** | Không ước lượng Out-of-Scope; đủ nhân sự + 3 nhóm phi nhân sự, đơn vị thống nhất | **Mục 1.1** (loại trừ 9 Out-of-Scope & Phân hệ 3) và **Mục 2 & Mục 5** (đơn vị `person-hours` & `VNĐ`) | Đạt |
| **Checklist `C08` & `C09`** | Focus Factor `0.70–0.80`, Contingency `10%–20%` tách riêng; Available Hours trừ lịch học/thi | **Mục 2** (`Contingency Reserve 15% = 4.736.760 VNĐ` tách dòng riêng) và **Mục 3.1–3.2** (`Focus Factor = 0,75`; `12,00h`/tuần đã trừ lịch học & thi) | Đạt |
| **Checklist `C11` & `C12`** | Có Skill Matrix, Skill Gap, SPOF & khắc phục; đánh giá hạ tầng/API/dataset kèm phương án dự phòng | **Mục 4.2–4.3** (Skill Matrix + `12,00h` đào tạo + Pair Work) và **Mục 5** (Bảng 8.3 đủ 4 dòng, ghi rõ giới hạn miễn phí, NDA & kiểm tra điều kiện hủy thí nghiệm) | Đạt |
