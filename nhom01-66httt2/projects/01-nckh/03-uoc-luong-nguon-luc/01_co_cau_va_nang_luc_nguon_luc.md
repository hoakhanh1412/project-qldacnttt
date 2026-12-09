# Cơ Cấu Nguồn Lực (RBS), Ma Trận Kỹ Năng, Quỹ Thời Gian Khả Dụng Và Hạ Tầng Dự Án NCKH

## 1. Thông Tin Chung

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thời gian thực hiện kế hoạch:** 08 tuần (`02/11/2026` – `27/12/2026`, bám sát lộ trình 8 Milestones của Task 02)
- **Tài liệu đầu vào tham chiếu:**
  - `../../../danhsachnhom.md` (Danh sách 5 thành viên, vai trò & môi trường công cụ)
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (In-Scope / Out-of-Scope, giả định & ràng buộc)
  - `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (Cây WBS 8 hạng mục Cấp 2, 42 gói công việc)
  - `../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` (Ma trận trách nhiệm RACI)
  - `../02-github-projects/01_cau_hinh_github_project.md` & `../02-github-projects/02_bang_anh_xa_wbs_issues.md` (42 Issues, phân bổ nhân sự & timeline)
- **Ngày ban hành:** 09/12/2026 — **Phiên bản:** v1.0

---

## 2. Cơ Cấu Phân Rã Nguồn Lực (RBS — Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ đề tài NCKH được phân rã theo 4 nhóm chuẩn gồm nhân lực và phi nhân lực:

```mermaid
flowchart TD
    RBS["RBS — NGUỒN LỰC DỰ ÁN NCKH<br/>(nhom01-66httt2)"] --> R1["1. Nhân lực<br/>(Human Resources)"]
    RBS --> R2["2. Hạ tầng tính toán & Thiết bị<br/>(Hardware / Compute)"]
    RBS --> R3["3. Phần mềm, Công cụ & Dữ liệu<br/>(Software, APIs & Data)"]
    RBS --> R4["4. Ngân sách & Dự phòng<br/>(Budget & Contingency)"]

    R1 --> R1A["1.1 PM / Thiết kế kiến trúc<br/>(Phạm Thị Khánh Hòa)"]
    R1 --> R1B["1.2 BA / Kiểm soát phạm vi<br/>(Nguyễn Thắng Đức An)"]
    R1 --> R1C["1.3 Dev/QA & Scope Control<br/>(Tạ Minh Hiếu)"]
    R1 --> R1D["1.4 Dev/QA & Planning<br/>(Nguyễn Hữu Thái Bảo)"]
    R1 --> R1E["1.5 Dev/QA & Demo/RACI<br/>(Nguyễn Quang Phố)"]

    R2 --> R2A["2.1 05 Laptop cá nhân<br/>(Windows 10/11 / Ubuntu / macOS)"]
    R2 --> R2B["2.2 Môi trường Cloud / Colab<br/>(Chạy Embedding/Reranking khi cần)"]
    R2 --> R2C["2.3 Thiết bị di động & Tablet<br/>(Kiểm thử Responsive UI)"]

    R3 --> R3A["3.1 Công cụ QLDA & Code<br/>(Git/GitHub Projects, VS Code, Python >= 3.10)"]
    R3 --> R3B["3.2 Thư viện & API<br/>(BM25/TF-IDF, Semantic Embedding, JSON Schema)"]
    R3 --> R3C["3.3 Kho dữ liệu NCKH DENSO<br/>(44 lỗi JSON/CSV, Gold Set 100 câu)"]

    R4 --> R4A["4.1 Chi phí trực tiếp<br/>(Hosting/API miễn phí, in ấn)"]
    R4 --> R4B["4.2 Nhân công quy đổi giả định<br/>(Thực hành dự toán CNTT)"]
    R4 --> R4C["4.3 Quỹ dự phòng rủi ro<br/>(15% tổng nỗ lực/chi phí)"]
```

### Bảng định lượng 4 nhóm nguồn lực theo RBS

| Nhóm nguồn lực (RBS) | Thành phần chi tiết trong dự án DENSO Việt Nam | Số lượng / Quy mô hiện có | Đơn vị đo thống nhất |
| :--- | :--- | :--- | :--- |
| **1. Nhân lực (Human Resources)** | 05 sinh viên lớp `66HTTT2` đảm nhiệm các vai trò: PM (`1`), BA (`1`), Dev/QA (`3` — kiêm Scope Control/Planning/Testing), áp dụng `Focus Factor = 0,75`. | 05 thành viên (tổng quỹ khả dụng: xem Mục 4) | Giờ công (`person-hours`) |
| **2. Hạ tầng tính toán & Thiết bị (Hardware / Compute)** | - 05 máy tính cá nhân của 5 thành viên chạy Python ≥ 3.10, VS Code, trình duyệt.<br>- Tài nguyên Cloud miễn phí (Google Colab / Kaggle) dự phòng cho bước nhúng ngữ nghĩa nếu máy cá nhân hạn chế RAM/GPU.<br>- Thiết bị di động/tablet cá nhân phục vụ kiểm thử Responsive (`WBS-6.5`).<br>- Hosting Demo Web (`factory-knowledge-ai-cj2gurs9hod.qoder.website`). | - 05 máy tính cá nhân (tối thiểu 8–16 GB RAM/máy)<br>- 01–02 phiên Colab/Kaggle miễn phí (khi cần)<br>- ≥ 02 điện thoại/máy tính bảng kiểm thử UI | Máy / GB RAM / Giờ GPU |
| **3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)** | - **QLDA & Phiên bản:** Git, kho Fork GitHub (`hoakhanh1412/project-qldacnttt`), GitHub Projects (Public), Trello/GitHub Issues.<br>- **Phát triển & Tài liệu:** VS Code (Markdown Preview Mermaid Support), Microsoft Excel, Draw.io / Mermaid.<br>- **Thực thi AI/Truy xuất:** Python ≥ 3.10, các thư viện mã nguồn mở (xử lý JSON/CSV, JSON Schema, BM25/TF-IDF, Semantic Reranking).<br>- **Dữ liệu NCKH:** `ban-ghi-loi.schema.json` (16 trường), `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` (44 lỗi thuộc 13 nhóm thiết bị), `bo_cau_hoi_dap_an_chuan_100_cau.json` (84 nghiệp vụ + 16 bẫy), `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv`. | - 05 tài khoản GitHub cá nhân<br>- 01 kho dữ liệu chuẩn hóa **44 bản ghi lỗi** (< 5 MB)<br>- 01 bộ kiểm chuẩn **100 câu Gold Set**<br>- 100% phần mềm/thư viện mã nguồn mở hoặc miễn phí | Tài khoản / Bản ghi / MB dữ liệu / Token API |
| **4. Ngân sách & Dự phòng (Budget & Contingency)** | - **Chi phí trực tiếp:** Ưu tiên dùng công cụ/thư viện/hosting miễn phí; dự trù chi phí nhỏ cho in ấn báo cáo, kiểm thử hoặc API (nếu phát sinh).<br>- **Chi phí nhân công quy đổi giả định:** Quy đổi đơn giá tham chiếu theo vai trò (PM/BA/Dev/QA) để thực hành lập dự toán CNTT.<br>- **Quỹ dự phòng rủi ro (`Contingency Reserve`):** Tách dòng riêng theo mức **15%** (nằm trong chuẩn `10%–20%`) để ứng phó rủi ro kỹ thuật/lịch thi. | - Chi phí tiền mặt thực tế: ưu tiên tối giản mức sinh viên<br>- Quỹ dự phòng ước lượng: **15%** tổng `E` | VNĐ & Giờ công dự phòng |

---

## 3. Năng Lực Nhân Sự & Ma Trận Kỹ Năng (Skill Matrix)

### 3.1. Thang đánh giá năng lực (1–5)

| Điểm | Mức độ | Mô tả năng lực thực tế |
| :-: | :--- | :--- |
| **1** | Mới biết (`Awareness`) | Đã biết khái niệm cơ bản, cần hướng dẫn chi tiết và tài liệu mẫu để thực hiện. |
| **2** | Cơ bản (`Beginner`) | Tự làm được các tác vụ đơn giản theo hướng dẫn, cần rà soát khi gặp lỗi phức tạp. |
| **3** | Độc lập (`Intermediate`) | Tự hoàn thành tốt gói công việc chuẩn, xử lý được các tình huống thường gặp. |
| **4** | Thành thạo (`Proficient`) | Làm chủ kỹ thuật, tối ưu được giải pháp và hỗ trợ/review được cho thành viên khác. |
| **5** | Chuyên sâu (`Expert`) | Có kinh nghiệm sâu, xử lý được bài toán lõi khó nhất và dẫn dắt chất lượng nhóm. |

### 3.2. Ma trận kỹ năng của 5 thành viên (`Skill Matrix`)

| STT | Nhóm kỹ năng cốt lõi của đề tài NCKH DENSO | Hòa (PM)<br>`2451160778` | An (BA)<br>`2451160740` | Hiếu (Dev/QA)<br>`2451160776` | Bảo (Dev/QA)<br>`2251172248` | Phố (Dev/QA)<br>`2251172448` | Yêu cầu tối thiểu của dự án |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **K1** | Quản lý dự án (WBS, RACI, GitHub Projects, điều phối nhóm) | **4** | 3 | 3 | 3 | 3 | ≥ 4 |
| **K2** | Phân tích nghiệp vụ (BA), đặc tả yêu cầu, quản lý phạm vi & NDA | 4 | **4** | 4 | 2 | 2 | ≥ 4 |
| **K3** | Thu thập, làm sạch dữ liệu & chuẩn hóa JSON Schema 16 trường / CSV | 2 | 3 | 4 | **4** | 3 | ≥ 4 |
| **K4** | Lập trình Python & Thuật toán Hybrid Retrieval (BM25/TF-IDF + Semantic) | 2 | 2 | 3 | **4** | 3 | ≥ 4 |
| **K5** | Thiết kế Safety Gate ($T_1=0,85$), kiểm thử Gold Set (`Recall@k`, `MRR`) | 2 | 3 | **4** | 3 | **4** | ≥ 4 |
| **K6** | Thiết kế UI/UX, Web Demo & tối ưu Responsive đa thiết bị | 3 | 2 | 2 | 3 | **4** | ≥ 3 |
| **K7** | Viết báo cáo khoa học NCKH, tổng hợp tài liệu & trình bày bảo vệ | **4** | 4 | 3 | 3 | 3 | ≥ 4 |

*(Ghi chú: Điểm trong bảng trên là mức tự đánh giá năng lực đầu kỳ của nhóm phục vụ phân công WBS và nhận diện rủi ro kỹ năng; các thành viên kiểm tra lại và cập nhật ngay nếu có thay đổi trong quá trình làm `[task03]`.)*

### 3.3. Nhận diện sơ bộ Khoảng trống kỹ năng (Skill Gap) & Điểm nghẽn đơn điểm (SPOF)

Từ Ma trận kỹ năng ở Mục 3.2 đối chiếu với 42 gói công việc WBS:

1. **Khu vực dễ phát sinh điểm nghẽn đơn điểm (`Single Point of Failure` — SPOF):**
   - **K4 (Tìm kiếm ngữ nghĩa & Hybrid Reranking — `WBS-5.3`, `WBS-5.4`):** Hiện chỉ có **Bảo** đạt mức `4`, các thành viên khác ở mức `2–3`. Nếu Bảo bận lịch thi cùng thời điểm, các gói phía sau (`WBS-5.5`..`5.7`) sẽ bị chậm.
   - **K6 (Giao diện Web & Responsive — `WBS-6.3`, `WBS-6.4`, `WBS-6.5`):** Hiện chỉ có **Phố** đạt mức `4` (Hòa và Bảo ở mức `3`).
   - **K1 (Điều phối GitHub Projects & hồ sơ PM — `WBS-1.2`..`1.4`, `WBS-8.5`):** Tập trung chủ yếu vào **Hòa**.
2. **Khoảng trống kỹ năng (`Skill Gap`) cần lưu ý:**
   - **Tri thức chuyên ngành dây chuyền robot DENSO (VS, HS, HM, VP, XR / RC7–RC8A):** Cả 5 thành viên đều xuất phát từ ngành HTTT nên chưa có kinh nghiệm thực tế vận hành nhà máy DENSO → dễ gặp khó khăn khi gán nhãn dấu hiệu hiện trường (`dau_hieu`, `luu_y_tho`) hoặc nhận diện bẫy an toàn.
   - **Hiệu chỉnh ngưỡng Semantic Reranking & Safety Gate (`T1 = 0,85`):** Yêu cầu kết hợp kiến thức truy xuất thông tin (IR) với kiểm thử thực nghiệm nhiều vòng.
3. **Định hướng khắc phục (sẽ lượng hóa cụ thể ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`):**
   - Áp dụng **Pair Work & Backup chéo:** Bảo (`4`) ghép cặp cùng Phố (`3`) ở nhóm `WBS-5.x`; Hiếu (`4`) và Phố (`4`) dự phòng chéo cho `WBS-5.5` & `WBS-7.5` (Safety Gate); Hòa (`3`) hỗ trợ Phố phần bố cục trang chính (`WBS-6.1`) và An (`4`) hỗ trợ viết tài liệu/báo cáo (`WBS-8.2`, `8.3`).
   - Chuẩn bị sẵn **tài liệu gốc `Tong_hop_NCKH_DENSO.md`** và các nguồn công khai DENSO Robotics ngay từ `WBS-3.1` để bù đắp khoảng trống kiến thức miền công nghiệp.

---

## 4. Quỹ Thời Gian Khả Dụng Thực Tế (`Available Hours`)

### 4.1. Tham số và công thức tính

- **Tổng thời gian thực hiện theo kế hoạch (Task 02):** **08 tuần** (`02/11/2026` – `27/12/2026`), chia làm 2 giai đoạn thực tế theo lịch học tập của sinh viên:
  - **Tuần 1 – Tuần 5 (`02/11` – `06/12/2026`):** Giai đoạn học kỳ bình thường (đã trừ lịch học chính khóa và bài tập các môn khác).
  - **Tuần 6 – Tuần 8 (`07/12` – `27/12/2026`):** Giai đoạn cao điểm ôn thi/nộp đồ án cuối kỳ (quỹ giờ rảnh mỗi tuần giảm do phải trừ thời gian ôn thi).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Chọn thống nhất **`0,75`** (nằm giữa ngưỡng chuẩn `0,70 – 0,80`) để khấu trừ thời gian trao đổi vặt, chuyển ngữ cảnh và khắc phục sự cố môi trường.
- **Công thức bắt buộc:**
  $$\text{Available Hours} = (\text{Tổng số giờ rảnh thực tế trong 8 tuần}) \times \text{Focus\_Factor}$$

### 4.2. Bảng tính quỹ giờ khả dụng thực tế của 5 thành viên

| STT | Thành viên | Vai trò | Số giờ rảnh/tuần (Tuần 1–5) | Số giờ rảnh/tuần (Tuần 6–8, đã trừ ôn thi) | Tổng giờ rảnh thô (8 tuần) | Hệ số `Focus Factor` | Quỹ giờ khả dụng thực tế (`Available Hours`) | Ghi chú lịch bận đã trừ |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | **Phạm Thị Khánh Hòa** (`2451160778`) | PM | 9,0 giờ/tuần | 7,0 giờ/tuần | `5×9 + 3×7 = 66,0` giờ | `0,75` | **`49,5` giờ** | Đã trừ lịch học chính khóa trên lớp & 2 tuần cao điểm ôn thi cuối kỳ |
| 2 | **Nguyễn Thắng Đức An** (`2451160740`) | BA | 9,0 giờ/tuần | 7,0 giờ/tuần | `5×9 + 3×7 = 66,0` giờ | `0,75` | **`49,5` giờ** | Đã trừ lịch học chính khóa & lịch ôn thi/bài tập lớn môn khác |
| 3 | **Tạ Minh Hiếu** (`2451160776`) | Dev/QA | 9,0 giờ/tuần | 7,0 giờ/tuần | `5×9 + 3×7 = 66,0` giờ | `0,75` | **`49,5` giờ** | Đã trừ lịch học chính khóa & thời gian thi cuối kỳ |
| 4 | **Nguyễn Hữu Thái Bảo** (`2251172248`) | Dev/QA | 9,0 giờ/tuần | 7,5 giờ/tuần | `5×9 + 3×7,5 = 67,5` giờ | `0,75` | **`50,6` giờ** | Đã trừ lịch học trên lớp & lịch thi; tăng nhẹ 0,5h/tuần ở tuần cuối hỗ trợ code/test |
| 5 | **Nguyễn Quang Phố** (`2251172448`) | Dev/QA | 9,0 giờ/tuần | 7,5 giờ/tuần | `5×9 + 3×7,5 = 67,5` giờ | `0,75` | **`50,6` giờ** | Đã trừ lịch học trên lớp & lịch thi; ưu tiên giờ cho thực nghiệm Gold Set & Demo |
| | **TỔNG TOÀN NHÓM** | **5 thành viên** | **45,0 giờ/tuần** | **36,0 giờ/tuần** | **`333,0` giờ** | **`0,75`** | **`249,7` giờ** | **Quỹ giờ cung ứng (`Capacity`) làm cơ sở đối chiếu PERT ở tệp 02 & 03** |

> **Nhận xét nhanh đối chiếu với ước lượng sơ bộ Task 02:**
> - Tổng quỹ giờ khả dụng thực tế của cả nhóm là **`249,7` giờ công** (khoảng `49,5 – 50,6` giờ/người trong 8 tuần).
> - So với mức phân bổ sơ bộ `202` giờ trong `02_bang_anh_xa_wbs_issues.md` (`40–41` giờ/người), hệ số sử dụng sơ bộ vào khoảng `80,9%` — nằm trong vùng an toàn (`60%–85%`), còn dư **`~47,7` giờ** làm biên độ an toàn cho các công việc ẩn và quỹ dự phòng 15% khi tính PERT 3 điểm ở tệp `02_bang_uoc_luong_pert_wbs.md`.

---

## 5. Chi Tiết Hạ Tầng Tính Toán, Công Cụ Phần Mềm & Tài Nguyên Dữ Liệu Hiện Có

### 5.1. Hạ tầng tính toán & thiết bị cá nhân

| Hạng mục thiết bị | Chủ sở hữu / Nguồn cung | Cấu hình tối thiểu / Hiện có | Mục đích sử dụng trong dự án NCKH | Ghi chú / Dự phòng |
| :--- | :--- | :--- | :--- | :--- |
| **Laptop cá nhân (05 máy)** | 5 thành viên `nhom01-66httt2` | CPU đa nhân (Core i5/Ryzen 5 trở lên), RAM ≥ 8–16 GB, ổ cứng SSD trống ≥ 20 GB; HĐH Windows 10/11 (64-bit) hoặc Ubuntu/macOS | Soạn hồ sơ Markdown/Mermaid, chạy Python ≥ 3.10 (chuẩn hóa JSON/CSV, BM25/TF-IDF, đánh giá Gold Set), chạy thử giao diện Web | Đáp ứng tốt bài toán quy mô 44 lỗi và 100 câu Gold Set (không cần train mô hình LLM từ đầu) |
| **Cloud Compute miễn phí (Google Colab / Kaggle)** | Tài khoản Google cá nhân của nhóm | GPU T4 / RAM ~12–15 GB theo phiên miễn phí (khi cần) | Dự phòng chạy thử nghiệm mô hình nhúng ngữ nghĩa (`Semantic Embedding/Reranking`) nếu máy cá nhân RAM 8 GB chạy chậm | Chỉ dùng cho dữ liệu công khai (Phân hệ 1), không đẩy dữ liệu mật NDA |
| **Thiết bị di động & Tablet** | Điện thoại/Tablet cá nhân của thành viên | Chrome / Safari di động (màn hình 375px–768px) | Kiểm thử hiển thị Responsive của giao diện tra cứu tại hiện trường giả lập (`WBS-6.5`) | Đủ thiết bị kiểm tra trên cả iOS và Android |
| **Môi trường Demo Web trực tuyến** | Triển khai Web Prototype của nhóm | `https://factory-knowledge-ai-cj2gurs9hod.qoder.website/` | Trình diễn luồng tra cứu 44 sự cố, cảnh báo `an_toan` và từ chối câu hỏi ngoài phạm vi | Không cần thuê VPS thương mại 24/7 trong giai đoạn prototype |

### 5.2. Phần mềm, công cụ & thư viện kỹ thuật

| Nhóm công cụ | Tên công cụ / thư viện | Phiên bản / Giấy phép | Mục đích áp dụng | Chi phí |
| :--- | :--- | :--- | :--- | :---: |
| **Quản trị dự án & Git** | Git, GitHub (`hoakhanh1412/project-qldacnttt`), GitHub Projects (Public), Trello | Miễn phí | Quản lý phiên bản nhánh `nhom01-66httt2`, theo dõi Issues, Board/Table/Roadmap | `0 VNĐ` |
| **Soạn thảo & Mô hình hóa** | Visual Studio Code, *Markdown Preview Mermaid Support*, Draw.io, Microsoft Excel | Miễn phí / Bản quyền trường học | Biên soạn tài liệu Task 01–03, vẽ sơ đồ RBS/WBS/kiến trúc, đối soát bảng CSV & KPI | `0 VNĐ` |
| **Môi trường lập trình & AI** | Python ≥ 3.10, `venv`, các gói thư viện Python mã nguồn mở (`jsonschema`, `rank-bm25`/TF-IDF, thư viện embedding ngữ nghĩa, `pandas`) | Open-source (MIT/BSD/Apache 2.0) | Kiểm chứng JSON Schema 16 trường, xây dựng Hybrid Retrieval, Safety Gate $T_1 = 0,85$ và đo `Recall@k`, `MRR` | `0 VNĐ` |
| **Trình duyệt kiểm thử** | Google Chrome, Microsoft Edge, Safari | Miễn phí | Kiểm thử chức năng giao diện và Responsive đa màn hình | `0 VNĐ` |

### 5.3. Nguồn lực dữ liệu NCKH hiện có

| Tên tập dữ liệu / Hiện vật | Định dạng & Tên tệp tham chiếu | Quy mô định lượng | Tình trạng sẵn sàng & Lưu ý NDA |
| :--- | :--- | :--- | :--- |
| **Khung chuẩn hóa dữ liệu** | JSON Schema (`ban-ghi-loi.schema.json`) | **16 trường** chuẩn hóa | Sẵn sàng; khóa cứng trường `an_toan` và lọc `trang_thai_duyet = "da_duyet"`. |
| **Kho tri thức sự cố dây chuyền robot DENSO (Phân hệ 1)** | `kho_tri_thuc_day_chuyen_denso_44_loi.json` và `.csv` | **44 bản ghi lỗi** thuộc **13 nhóm thiết bị** (< 5 MB) | Đã chuẩn hóa xong từ tài liệu DENSO Robotics công khai; ẩn danh thông tin phân xưởng nội bộ. |
| **Bộ kiểm chuẩn thực nghiệm (Gold Set)** | `bo_cau_hoi_dap_an_chuan_100_cau.json` | **100 câu hỏi** (**84 câu nghiệp vụ** + **16 câu bẫy ngoài phạm vi**) | Dùng để đo khách quan `Recall@1`, `Recall@3`, `MRR` và tỷ lệ mất an toàn tại $T_1 = 0,85$. |
| **Bảng kết quả đánh giá truy xuất** | `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv` | **100 dòng đánh giá** | Lưu kết quả thực nghiệm đối chiếu giữa các ngưỡng $T_1 = 0,70$ và $T_1 = 0,85$. |
| **Dữ liệu ngoài phạm vi (Phân hệ 3 Aftermarket)** | `denso_parts.csv`, `denso_40_pdfs.zip`... | Giữ nguyên, **không nạp vào kho tri thức** | Dùng làm ranh giới loại trừ để thiết kế câu hỏi bẫy kiểm chứng khả năng từ chối của Safety Gate. |

---

## 6. Kết Luận Cơ Sở Cho Bước Ước Lượng PERT & Đánh Giá Nguồn Lực Tiếp Theo

1. **Cấu trúc RBS** đã bao phủ đủ 4 nhóm (Nhân lực, Hạ tầng tính toán, Phần mềm/Công cụ/Dữ liệu, Ngân sách & Dự phòng 15%), bảo đảm không bỏ sót tài nguyên phi nhân sự.
2. **Quỹ giờ khả dụng (`249,7` giờ công)** đã trừ lịch học chính khóa, lịch ôn thi 3 tuần cuối và áp dụng `Focus Factor = 0,75`, làm căn cứ tính `Utilization %` ở bước đánh giá.
3. Các điểm **SPOF** (`K4`, `K6`, `K1`) và **Skill Gap** (kiến thức miền robot DENSO) đã được nhận diện sớm để lập kế hoạch ước lượng PERT (`02_bang_uoc_luong_pert_wbs.md`) và phương án cân bằng tải (`03_danh_gia_va_can_bang_nguon_luc.md`).
