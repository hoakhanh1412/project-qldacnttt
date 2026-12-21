# DỰ TOÁN CHI PHÍ, HẠ TẦNG TÍNH TOÁN, CÔNG CỤ VÀ DỮ LIỆU DỰ ÁN NCKH

## 1. Thông Tin Chung & Cơ Sở Lập Dự Toán

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Người thực hiện (`R`):** Tạ Minh Hiếu (`2451160776` — `@Maiki3568` — Dev/QA & Scope Control / Thư ký CCB)
- **Người phê duyệt (`A`):** Phạm Thị Khánh Hòa (`2451160778` — `@hoakhanh1412` — Nhóm trưởng / Project Manager)
- **Vị trí lưu trữ:** `nhom01-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md`
- **Tài liệu đầu vào tham chiếu:**
  - `../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` (Mục tiêu SMART, sản phẩm cốt lõi, Stakeholders)
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (In-Scope, 09 hạng mục Out-of-Scope, Giả định & Ràng buộc)
  - `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (Cây WBS 3 cấp gồm 08 hạng mục và 42 gói công việc `1.1` – `8.5`)
  - `../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` & `05_kiem_soat_thay_doi_pham_vi.md` (RACI, 5 Ranh giới đỏ, Change Log `CR-001` – `CR-003`)
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md` (Ma trận 42 Issues In-Scope, tổng nỗ lực nền 202 giờ công, thời gian `02/11/2026` – `27/12/2026`)
  - `TASK03_UOC_LUONG_VA_DANH_GIA_NGUON_LUC.md` & Giáo trình Quản lý Dự án CNTT (Quy trình quản lý chi phí, ước lượng Bottom-Up, EVM và quản lý rủi ro)
- **Ngày cập nhật:** 21/12/2026 — **Phiên bản:** v1.2 *(đồng bộ Hướng A: nỗ lực PERT `294,65` giờ từ `02_bang_uoc_luong_pert_wbs.md` v3.0)*

### 1.1. Phạm vi lập dự toán và nguyên tắc kiểm soát phạm vi (Đáp ứng Checklist C03, C04)
- **Phạm vi bao phủ (In-Scope):** Dự toán bao phủ đầy đủ **03 nhóm nguồn lực phi nhân sự & tài chính** trong Cấu trúc phân rã nguồn lực (**RBS**): Nhóm 2 *(Hạ tầng tính toán & Thiết bị)*, Nhóm 3 *(Phần mềm, Công cụ & Dữ liệu)* và Nhóm 4 *(Ngân sách & Dự phòng)*, đồng thời quy đổi chi phí nhân công theo vai trò cho **100% 42/42 gói công việc WBS Cấp 3** (`WBS 1.0` – `8.0`) trong thời gian thực hiện dự kiến **08 tuần** (`02/11/2026` – `27/12/2026`).
- **Tuyệt đối loại trừ hạng mục Ngoài phạm vi (Out-of-Scope):** Không lập dự toán chi phí phần cứng, bản quyền hay nhân công cho **09 hạng mục Out-of-Scope** trong `02_tuyen_bo_pham_vi.md` và **5 Ranh giới đỏ** trong `05_kiem_soat_thay_doi_pham_vi.md`, cụ thể:
  - Không thuê/mua hạ tầng máy chủ sản xuất quy mô lớn, trực vận hành 24/7 hay cam kết SLA thương mại.
  - Không mua sắm cảm biến IoT, PLC hay kết nối điều khiển trực tiếp robot công nghiệp DENSO (VS, HS, HM, VP, XR; bộ điều khiển RC7/RC7M/RC8/RC8A).
  - Không đầu tư tích hợp ERP, MES, SCADA, CMMS hay phát triển ứng dụng thương mại đa nhà máy.
  - Không phát sinh chi phí xử lý, làm sạch hay lưu trữ cho dữ liệu **Phân hệ 3 — Phụ tùng thương mại Aftermarket** (`denso_parts.csv`, `denso_40_pdfs.zip` — đã bác bỏ tại `CR-002` và Issue `[CR-01]` `#36`).
- **Phương pháp lập dự toán:** Áp dụng quy trình **4 bước quản lý chi phí dự án CNTT** (Lập kế hoạch tài nguyên → Ước lượng chi phí từ dưới lên **Bottom-Up** → Thiết lập Đường cơ sở ngân sách **Cost Baseline** → Kiểm soát chi phí bằng **EVM**), tách bạch rõ **Chi phí quy đổi giả định** *(phục vụ thực hành dự toán CNTT theo chuẩn học phần)* với **Chi phí thực chi sinh viên (Out-of-Pocket)** để bảo đảm tính khả thi tài chính thực tế.

---

## 2. Ước Lượng Hạ Tầng Tính Toán & Thiết Bị (RBS Nhóm 2 — Hardware / Compute)

Theo Mục 6 (*Giả định*) của `02_tuyen_bo_pham_vi.md`, nhóm tận dụng tối đa thiết bị cá nhân và kết nối Internet sẵn có của 05 thành viên kết hợp nền tảng triển khai web miễn phí, không đầu tư mua mới phần cứng chuyên dụng.

### 2.1. Danh mục thiết bị cá nhân và hạ tầng tính toán

| STT | Hạng mục hạ tầng / Thiết bị | Vai trò / Đối tượng sử dụng | Yêu cầu cấu hình tối thiểu & Mục đích sử dụng | Đơn vị đo | Định lượng | Chi phí thực chi (VNĐ) |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | **Máy tính cá nhân (Laptop/PC)** | Toàn bộ 05 thành viên (`Hòa`, `An`, `Hiếu`, `Bảo`, `Phố`) | CPU đa nhân (Core i5/Ryzen 5 trở lên), RAM ≥ 8–16 GB, ổ cứng trống ≥ 10 GB. Chạy môi trường `Python ≥ 3.10`, VS Code, Git, xử lý JSON/CSV (44 lỗi + 100 câu Gold Set), chạy thuật toán `BM25/TF-IDF` và `Semantic Reranking`. | Máy × Tháng | 05 máy × 02 tháng (10 máy-tháng) | `0` *(Sẵn có)* |
| 2 | **Thiết bị di động & Máy tính bảng kiểm thử** | `Phố`, `Hòa`, `Bảo` (`WBS-6.5`, `WBS-7.2`) | Điện thoại thông minh (màn hình ~375px) / máy tính bảng sẵn có để kiểm thử hiển thị đa thiết bị (responsive) cho giao diện tra cứu tại khu vực giả lập nhà máy. | Thiết bị | 02–03 thiết bị cá nhân | `0` *(Sẵn có)* |
| 3 | **Hạ tầng triển khai Demo Web (Web Hosting)** | Toàn nhóm (`WBS-5.7`, `WBS-6.1`–`6.5`, `WBS-8.4`) | Môi trường lưu trữ và chạy bản Demo Web trực tuyến tại `https://factory-knowledge-ai-cj2gurs9hod.qoder.website/` phục vụ kiểm thử chức năng, trình diễn và bảo vệ đồ án. | Gói × Tháng | 01 gói Hosting (02 tháng) | `0` *(Gói miễn phí)* |
| 4 | **Tài nguyên tính toán Cloud / GPU dự phòng** | `Bảo`, `Hiếu`, `Phố` (`WBS-5.3`, `WBS-5.4`, `WBS-7.3`–`7.5`) | Google Colab / Kaggle Free Tier (GPU T4 / RAM 12–16 GB) dự phòng trong trường hợp chạy thử nghiệm mô hình embedding/reranking nặng vượt quá tốc độ CPU cục bộ. | Giờ GPU | Tối đa 20 giờ GPU (0–10 giờ/tháng) | `0` *(Free Tier)* |
| 5 | **Kết nối Internet & Điện năng làm việc** | Toàn bộ 05 thành viên | Đường truyền Internet băng thông rộng phục vụ tra cứu tài liệu công khai DENSO Robotics, đồng bộ GitHub/GitHub Projects, họp nhóm trực tuyến và chạy demo web. | Gói × Tháng | 05 kết nối × 02 tháng | `0` *(Sinh hoạt sẵn có)* |

### 2.2. Đánh giá năng lực tính toán thực tế
- **Khối lượng tính toán gọn nhẹ:** Dữ liệu cốt lõi của hệ thống gồm **44 bản ghi sự cố** (JSON/CSV) và bộ kiểm chuẩn **100 câu hỏi Gold Set**. Các tác vụ lập chỉ mục từ vựng (`BM25/TF-IDF`), tính độ tương đồng ngữ nghĩa (`Semantic Reranking`) và kiểm tra ngưỡng Cổng an toàn ($T_1 = 0,85$) chỉ tiêu tốn bộ nhớ RAM ở mức vài trăm MB đến dưới 2 GB, hoàn toàn chạy mượt trên CPU laptop cá nhân mà không bị nghẽn VRAM GPU.
- **Không yêu cầu thiết bị công nghiệp thật:** Theo `02_tuyen_bo_pham_vi.md`, hệ thống không kết nối trực tiếp PLC hay robot dòng VS/HS/HM/VP/XR, do đó loại bỏ hoàn toàn nhu cầu đầu tư thiết bị đo lường hay phần cứng giao tiếp công nghiệp.

---

## 3. Ước Lượng Phần Mềm, Công Cụ, API & Dữ Liệu NCKH (RBS Nhóm 3 — Software, APIs & Data)

### 3.1. Phần mềm, thư viện và công cụ quản trị dự án

| Nhóm công cụ | Tên phần mềm / Thư viện / Nền tảng | Mục đích sử dụng theo WBS | Giấy phép / Gói sử dụng | Định lượng | Chi phí thực chi (VNĐ) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Ngôn ngữ & Môi trường thực thi** | `Python ≥ 3.10`, môi trường ảo (`venv`), thư viện chuẩn hóa JSON/CSV & kiểm định Schema (`jsonschema`) | Xây dựng module nạp dữ liệu (`WBS-5.1`), kiểm tra 16 trường Schema (`WBS-3.4`–`3.6`), chạy pipeline thực nghiệm (`WBS-7.3`–`7.5`). | Mã nguồn mở (Miễn phí) | 05 máy thành viên | `0` |
| **Thư viện Truy xuất & AI** | Thư viện tìm kiếm từ vựng (`BM25` / `TF-IDF`), mô hình/thư viện tìm kiếm ngữ nghĩa (`Semantic Embedding / Reranking`) mã nguồn mở | Triển khai tìm kiếm từ khóa (`WBS-5.2`), tìm kiếm ngữ nghĩa (`WBS-5.3`), kết hợp xếp hạng (`WBS-5.4`) và Cổng an toàn (`WBS-5.5`). | Mã nguồn mở (Miễn phí) | 01 bộ pipeline chuẩn | `0` |
| **Môi trường lập trình (IDE) & Trình duyệt** | Visual Studio Code (VS Code), trình duyệt Chrome / Edge (DevTools kiểm thử responsive) | Lập trình prototype, biên tập tài liệu Markdown, kiểm thử giao diện đa thiết bị (`WBS-6.1`–`6.5`, `WBS-7.2`). | Miễn phí | 05 tài khoản / máy | `0` |
| **Quản lý phiên bản & Quản trị dự án** | Git, GitHub, GitHub Issues, GitHub Projects (chế độ Public — 3 Views: Table, Board, Roadmap), Mermaid | Quản lý nhánh `nhom01-66httt2`, theo dõi 42 Issues WBS + `[CR-01]`, vẽ sơ đồ quy trình/kiến trúc (`WBS-1.1`–`1.4`, `WBS-4.1`–`4.2`). | Miễn phí (GitHub Free / Public) | 05 tài khoản GitHub cá nhân | `0` |
| **Dịch vụ API AI bên ngoài (Tùy chọn dự phòng)** | API LLM / Embedding thương mại (nếu thử nghiệm so sánh bổ sung ngoài pipeline cục bộ) | Hỗ trợ so sánh hoặc sinh câu trả lời tham khảo có kiểm soát nguồn (`WBS-5.6`). Tuân thủ nghiêm ràng buộc NDA: chỉ gửi dữ liệu công khai. | Free Tier (hoặc giới hạn ngân sách dự phòng) | Giới hạn quota miễn phí (ước tính < 500K token kiểm thử) | `0` *(Dự trù tối đa `200.000` nếu mở rộng test)* |
| **Soạn thảo & Trình bày bảo vệ** | Markdown, công cụ tạo Slide thuyết trình / PDF báo cáo | Viết tài liệu kỹ thuật (`WBS-8.2`), báo cáo NCKH (`WBS-8.3`), slide & kịch bản demo (`WBS-8.4`). | Miễn phí / Tài khoản học tập | 05 thành viên | `0` |

### 3.2. Nguồn bộ dữ liệu NCKH và định lượng kiểm soát 3 phân hệ

| Phân hệ dữ liệu | Tên tệp / Hiện vật dữ liệu | Nguồn gốc & Tính hợp pháp | Định lượng (Bản ghi / Dung lượng) | Trạng thái phạm vi & Chi phí |
| :--- | :--- | :--- | :--- | :--- |
| **Phân hệ 1** *(Cốt lõi — In-Scope)* | `ban-ghi-loi.schema.json` (16 trường), `kho_tri_thuc_day_chuyen_denso_44_loi.json` / `.csv` | Tổng hợp, bóc tách và chuẩn hóa từ tài liệu kỹ thuật công khai của **DENSO Robotics Knowledge Base** và tài liệu mở (dòng VS, HS, HM, VP, XR; bộ điều khiển RC7/RC7M/RC8/RC8A). Đã loại bỏ 100% thông tin mật nội bộ (tuân thủ NDA). | **44 bản ghi sự cố** thuộc **13 nhóm thiết bị** (đạt 110% mục tiêu 20–40 lỗi); 100% trạng thái `da_duyet`; dung lượng < 5 MB. | **In-Scope** — Chi phí mua dữ liệu: `0 VNĐ` *(tự thu thập & chuẩn hóa trong `WBS 3.1`–`3.6`)*. |
| **Bộ kiểm chuẩn Gold Set** *(Thực nghiệm — In-Scope)* | `bo_cau_hoi_dap_an_chuan_100_cau.json`, `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv` | Nhóm tự xây dựng và gắn nhãn đáp án chuẩn dựa trên kho 44 sự cố và kịch bản câu hỏi bẫy ngoài phạm vi (`WBS-7.1`). | **100 câu hỏi** (**84 câu nghiệp vụ** + **16 câu bẫy từ chối**); dung lượng < 2 MB. | **In-Scope** — Chi phí mua dữ liệu: `0 VNĐ`. |
| **Phân hệ 2** *(Đối chứng)* | Tập dữ liệu đối chứng lưu trữ riêng trong kho tài liệu NCKH gốc | Tài liệu đối chiếu nghiên cứu. | Lưu trữ nội bộ (< 10 MB). | **Chỉ dùng đối chứng** — Không tốn chi phí phát sinh. |
| **Phân hệ 3** *(Aftermarket — Out-of-Scope)* | `denso_parts.csv`, `denso_40_pdfs.zip`, `denso_pdfs_part1.zip`, `denso_pdfs_part2.zip` | Danh mục phụ tùng thương mại bán lẻ (bugi, máy phát...). | Giữ nguyên vẹn, tách biệt hoàn toàn khỏi hệ thống truy xuất. | **Out-of-Scope** *(Ranh giới đỏ số 2, đã từ chối tại `CR-002` / `#36`)* — Chi phí xử lý: `0 VNĐ`. |

---

## 4. Dự Toán Ngân Sách Chi Tiết & Quỹ Dự Phòng (RBS Nhóm 4 — Budget & Contingency)

### 4.1. Cơ sở đơn giá nhân công quy đổi giả định theo vai trò
Để thực hành đầy đủ kỹ thuật lập dự toán dự án CNTT theo yêu cầu Phần 1.1 của Nhiệm vụ 03 và Bài giảng Quản lý Chi phí Dự án, nhóm áp dụng bảng **đơn giá nhân công quy đổi giả định** (mức thực tập sinh / kỹ sư nghiên cứu mới ra trường tại thị trường CNTT Việt Nam). **Lưu ý:** Khoản nhân công này mang tính **quy đổi giả định để tính giá trị dự án (Project Valuation)**, không phải tiền mặt sinh viên phải đóng góp.

| STT | Thành viên | Vai trò dự án | GitHub Username | Số gói WBS (`R`) | Nỗ lực kỳ vọng PERT `E` (giờ công) | Đơn giá quy đổi giả định (VNĐ/giờ) | Thành tiền nhân công quy đổi (VNĐ) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | Phạm Thị Khánh Hòa | Nhóm trưởng / Project Manager (PM) | `@hoakhanh1412` | 8 | 55,67 | 120.000 | 6.680.400 |
| 2 | Nguyễn Thắng Đức An | Business Analyst (BA) | `@Anduc2608` | 8 | 49,32 | 100.000 | 4.932.000 |
| 3 | Tạ Minh Hiếu | Dev/QA & Scope Control (Thư ký CCB) | `@Maiki3568` | 8 | 60,17 | 100.000 | 6.017.000 |
| 4 | Nguyễn Hữu Thái Bảo | Dev/QA & Planning | `@thaibao138` | 9 | 66,83 | 100.000 | 6.683.000 |
| 5 | Nguyễn Quang Phố | Dev/QA | `@quangpho09` | 9 | 62,66 | 100.000 | 6.266.000 |
| | **TỔNG CỘNG NHÂN CÔNG (42 GÓI WBS)** | | | **42** | **294,65** | | **30.578.400** |

> **Quy tắc đồng bộ với bảng PERT (`02_bang_uoc_luong_pert_wbs.md` v3.0):** Nỗ lực nền sơ bộ ở Task 02 là `202,00` giờ; sau khi hiệu chỉnh theo thực tế triển khai đồ án AI/RAG (Hướng A — `M` = `278,00` giờ, bỏ gán `±20%`), tổng giờ công kỳ vọng đạt **`294,65` giờ công** theo công thức: $\text{Chi phí nhân công} = \sum (\text{Giờ công kỳ vọng } E_i \times \text{Đơn giá vai trò}_i)$.

### 4.2. Dự toán chi phí nhân công theo phương pháp Bottom-Up (phân bổ theo 08 Hạng mục WBS Cấp 2)

| Mã WBS Cấp 2 | Hạng mục công việc (Milestone) | Số gói Cấp 3 | Giai đoạn | Tổng nỗ lực PERT `E` (giờ) | Phân bổ theo vai trò (giờ) | Dự toán nhân công quy đổi (VNĐ) | Tỷ trọng (%) |
| :---: | :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| `1.0` | Quản lý đề tài (`1.1` – `1.4`) | 4 | GĐ1 (xuyên suốt) | 24,17 | PM: 24,17h | 2.900.400 | 9,49% |
| `2.0` | Khảo sát và phân tích yêu cầu (`2.1` – `2.5`) | 5 | GĐ1 | 30,16 | BA: 30,16h | 3.016.000 | 9,86% |
| `3.0` | Thu thập và chuẩn hóa tri thức (`3.1` – `3.6`) | 6 | GĐ2 | 50,17 | Dev/QA: 50,17h (`Hiếu` 24,00h, `Bảo` 26,17h) | 5.017.000 | 16,41% |
| `4.0` | Phân tích và thiết kế hệ thống (`4.1` – `4.4`) | 4 | GĐ2 | 26,50 | PM: 7,33h; BA: 6,50h; Dev/QA: 12,67h (`Hiếu` 7,50h, `Phố` 5,17h) | 2.796.600 | 9,15% |
| `5.0` | Xây dựng hệ thống truy xuất tri thức (`5.1` – `5.7`) | 7 | GĐ2 | 58,66 | Dev/QA: 58,66h (`Bảo` 26,34h, `Hiếu` 15,50h, `Phố` 16,82h) | 5.866.000 | 19,18% |
| `6.0` | Xây dựng giao diện người dùng (`6.1` – `6.5`) | 5 | GĐ2 | 24,66 | PM: 4,33h; Dev/QA: 20,33h (`Phố` 16,00h, `Bảo` 4,33h) | 2.552.600 | 8,35% |
| `7.0` | Kiểm thử và thực nghiệm (`7.1` – `7.6`) | 6 | GĐ3 | 37,99 | BA: 6,33h; Dev/QA: 31,66h (`Phố` 15,83h, `Bảo` 9,50h, `Hiếu` 6,33h) | 3.799.000 | 12,42% |
| `8.0` | Hoàn thiện và bàn giao (`8.1` – `8.5`) | 5 | GĐ3 | 42,34 | PM: 19,84h; BA: 6,33h; Dev/QA: 16,17h (`Phố` 8,50h, `Hiếu` 7,67h) | 4.630.800 | 15,14% |
| | **TỔNG CỘNG (42 GÓI WBS CẤP 3)** | **42** | **3 Giai đoạn** | **294,65** | **PM: 55,67h; BA: 49,32h; Dev/QA: 189,66h** | **30.578.400** | **100,00%** |

### 4.3. Dự toán chi phí phi nhân sự và chi phí trực tiếp

| STT | Khoản mục chi phí phi nhân sự | Cơ sở ước lượng (Basis of Estimates) | Dự toán quy đổi (VNĐ) | Thực chi tiền mặt sinh viên (VNĐ) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Chi phí điện năng, Internet & khấu hao thiết bị cá nhân** | Ước tính quy đổi 50.000 VNĐ/máy/tháng × 05 máy × 02 tháng thực hiện dự án. | 500.000 | 0 *(Tận dụng sẵn có)* |
| 2 | **Hạ tầng Cloud, Hosting Demo Web & Công cụ quản lý** | Sử dụng hoàn toàn gói miễn phí (`GitHub Public`, `Google Colab/Kaggle Free`, `qoder.website` demo, mã nguồn mở `Python`). | 0 | 0 |
| 3 | **Dự trù hạn mức API AI thử nghiệm (nếu phát sinh)** | Mặc định dùng mô hình mã nguồn mở & Free Tier; dự trù khoản trần nhỏ cho kịch bản kiểm thử bổ sung API bên ngoài nếu cần. | 200.000 | 0 – 200.000 *(Tùy chọn)* |
| 4 | **In ấn báo cáo NCKH, đóng quyển & văn phòng phẩm bảo vệ** | In báo cáo tổng kết, bản đồ WBS/tài liệu minh chứng và phụ kiện trình bày buổi bảo vệ đồ án (~60.000 VNĐ/thành viên × 5 người). | 300.000 | 300.000 |
| | **TỔNG CHI PHÍ PHI NHÂN SỰ** | | **1.000.000** | **300.000 – 500.000** |

### 4.4. Tổng hợp ngân sách dự án & Tách dòng Quỹ dự phòng rủi ro (Đáp ứng Checklist C08)

Theo quy chuẩn Nhiệm vụ 03 (yêu cầu **Quỹ dự phòng rủi ro — Contingency Reserve từ 10% đến 20%** tách riêng thành một dòng độc lập, cao hơn mức 5%–7% của dự án vận hành thông thường do đặc thù dự án NCKH ứng dụng AI có độ bất định kỹ thuật và thử nghiệm cao hơn), nhóm áp dụng mức **15%** trên tổng chi phí cơ sở:

| STT | Hạng mục tổng hợp ngân sách | Giá trị quy đổi toàn dự án (VNĐ) | Giá trị thực chi sinh viên tối đa (VNĐ) | Quy đổi nỗ lực dự phòng (giờ công) | Ghi chú quản trị |
| :-: | :--- | :---: | :---: | :---: | :--- |
| 1 | Tổng chi phí nhân công quy đổi (42 gói WBS — 294,65 giờ PERT) | 30.578.400 | 0 | 294,65 giờ | Tính Bottom-Up theo vai trò RACI |
| 2 | Tổng chi phí phi nhân sự & trực tiếp | 1.000.000 | 500.000 | — | Hạ tầng, công cụ, API dự trù, in ấn |
| **A** | **Tổng chi phí cơ sở (Base Cost = 1 + 2)** | **31.578.400** | **500.000** | **294,65 giờ** | **Trước dự phòng** |
| **B** | **Quỹ dự phòng rủi ro (Contingency Reserve — 15% × A)** | **4.736.760** | **75.000** | **44,20 giờ** | **Tách dòng riêng; chỉ giải ngân/dùng khi có phê duyệt của PM/CCB** |
| **C** | **TỔNG NGÂN SÁCH DỰ KIẾN (BAC = A + B)** | **36.315.160** | **575.000** | **338,85 giờ** | **Thực chi tối đa ~115.000 VNĐ/sinh viên** |

---

## 5. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (Đáp ứng Mục 2.3 & Checklist C12)

| Trục đánh giá | Mức độ khả thi | Phân tích thực tế dựa trên hồ sơ dự án `nhom01-66httt2` | Phương án thay thế miễn phí / dự phòng (Fallback Plan) |
| :--- | :---: | :--- | :--- |
| **1. Tính khả thi về Dữ liệu NCKH** | **Rất cao (Đã kiểm chứng)** | 100% dữ liệu Phân hệ 1 được tổng hợp từ nguồn công khai hợp pháp (DENSO Robotics Knowledge Base & tài liệu mở). Nhóm đã hoàn tất **44 bản ghi lỗi** thuộc 13 nhóm thiết bị (đạt 110% mục tiêu 20–40 lỗi), hợp lệ Schema 16 trường ở trạng thái `da_duyet`, và xây dựng đủ **100 câu Gold Set** (84 nghiệp vụ + 16 câu bẫy). Hoàn toàn không phụ thuộc dữ liệu nội bộ mật của nhà máy DENSO (tuân thủ NDA). | Nếu phát sinh nhu cầu mở rộng kịch bản thử nghiệm mà chưa có dữ liệu nhà máy thực, tiếp tục sử dụng các tình huống giả lập bám sát tài liệu kỹ thuật công khai và ghi rõ giới hạn này trong báo cáo (`02_tuyen_bo_pham_vi.md`). |
| **2. Tính khả thi về Hạ tầng tính toán & Thiết bị** | **Rất cao** | Quy mô kho tri thức (44 bản ghi JSON/CSV) và bộ kiểm thử (100 truy vấn) yêu cầu tài nguyên tính toán nhẹ; 05 máy tính cá nhân của sinh viên chạy ổn định `Python ≥ 3.10`, `BM25/TF-IDF` và `Semantic Reranking` mà không cần GPU rời đắt tiền. Bản Demo Web đã triển khai trực tuyến thành công tại `https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`. | Nếu mô hình ngữ nghĩa chạy chậm trên máy cá nhân: chuyển bước trích xuất vector/embedding sang **Google Colab / Kaggle (GPU Free)** và lưu sẵn tệp vector cục bộ. Nếu nền tảng host demo gặp sự cố khi bảo vệ: chạy trực tiếp bản dự phòng trên `localhost` (máy cá nhân) hoặc triển khai dự phòng lên **GitHub Pages / Streamlit Community Cloud** (0 VNĐ). |
| **3. Tính khả thi về Ngân sách & Chi phí API** | **Rất cao** | Toàn bộ công cụ phát triển, quản trị dự án và kho mã nguồn đều là phần mềm mã nguồn mở hoặc gói miễn phí (`0 VNĐ`). Chi phí thực chi tiền mặt chỉ nằm ở in ấn báo cáo/bảo vệ và dự trù nhỏ (tối đa **575.000 VNĐ/nhóm**, tức **~115.000 VNĐ/sinh viên** — hoàn toàn phù hợp khả năng chi trả của sinh viên), còn tổng nỗ lực kèm dự phòng `338,85` giờ nằm gọn trong `360,00` giờ khả dụng. | Nếu dịch vụ AI/API bên ngoài thay đổi chính sách hoặc vượt hạn mức miễn phí (Free Tier): khóa cứng chế độ vận hành **100% cục bộ không tốn phí** bằng `BM25/TF-IDF` + mô hình embedding mã nguồn mở nhẹ + trả lời trích xuất trực tiếp bám nguồn từ bản ghi JSON đã duyệt (vẫn bảo đảm 100% Zero Hallucination tại $T_1 = 0,85$). |

---

## 6. Cơ Chế Theo Dõi, Kiểm Soát Chi Phí (EVM) & Quản Lý Rủi Ro Hạ Tầng

### 6.1. Đường cơ sở ngân sách phân bổ theo giai đoạn (Cost Baseline — PV) và khung kiểm soát EVM
Vận dụng 04 kiểu tính chi phí (*Estimate Costs, Budget Costs, Actual Costs, Estimate-at-Completion*) và kỹ thuật **Quản lý giá trị thu được (EVM — Earned Value Management)** từ Giáo trình Quản lý Dự án CNTT, PM và Thư ký CCB kiểm soát chi phí quy đổi theo 03 mốc giai đoạn:

| Giai đoạn (Milestone) | Hạng mục WBS bao gồm | Khối lượng kế hoạch (giờ) | Giá trị dự tính `PV` (VNĐ) | Tỷ trọng tích lũy `PV` | Tiêu chí kiểm soát (Ngưỡng cảnh báo EVM) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Giai đoạn 1 (Khởi tạo & Khảo sát)** | `1.0` (24,17h), `2.0` (30,16h) | 54,33 | 5.916.400 | 19,35% | Kiểm tra đủ hồ sơ Task 01 & 02; không lạm giờ do thiếu rõ ràng yêu cầu. |
| **Giai đoạn 2 (Dữ liệu, Thiết kế, Xây dựng & UI)** | `3.0` (50,17h), `4.0` (26,50h), `5.0` (58,66h), `6.0` (24,66h) | 159,99 | 16.232.200 | 72,43% | Trọng tâm kiểm soát vì chiếm > 50% tổng nỗ lực; kiểm tra nghiêm Cổng an toàn $T_1 = 0,85$. |
| **Giai đoạn 3 (Kiểm thử, Thực nghiệm & Bàn giao)** | `7.0` (37,99h), `8.0` (42,34h) | 80,33 | 8.429.800 | 100,00% | Nghiệm thu 6 KPIs trên 100 câu Gold Set và bàn giao sạch trên `nhom01-66httt2`. |
| **Tổng Cost Baseline nhân công (`BAC_nhân_công`)** | **42/42 gói WBS** | **294,65** | **30.578.400** | **100,00%** | Chưa bao gồm `1.000.000` chi phí phi nhân sự và `4.736.760` dự phòng rủi ro (`BAC tổng = 36.315.160`). |

**Bộ công thức kiểm soát định kỳ hàng tuần:**
- Sai lệch chi phí: $CV = EV - AC$ *(nếu $CV < 0$: dự án đang vượt ngân sách/vượt giờ công)*.
- Sai lệch lịch trình: $SV = EV - PV$ *(nếu $SV < 0$: dự án đang chậm tiến độ)*.
- Chỉ số hiệu suất chi phí: $CPI = EV / AC$ *(đạt chuẩn khi $CPI \ge 1,0$; nếu $CPI < 0,9$ phải kích hoạt điều chỉnh/cân bằng tải)*.
- Chỉ số hiệu suất lịch trình: $SPI = EV / PV$ *(đạt chuẩn khi $SPI \ge 1,0$; nếu $SPI < 0,9$ phải ưu tiên nguồn lực cho đường găng)*.
- Ước lượng chi phí khi hoàn tất: $EAC = BAC / CPI$.

### 6.2. Ma trận rủi ro Hạ tầng – Dữ liệu – Ngân sách và Kế hoạch ứng phó

| Mã rủi ro | Mô tả rủi ro | Xác suất | Tác động | Chiến thuật xử lý | Kế hoạch phòng ngừa (Contingency) & Dự phòng (Fallback) | Người chịu trách nhiệm |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **R-INF-01** | Hết hạn mức miễn phí (Free Tier) API AI bên ngoài hoặc mất kết nối Internet khi chạy thử nghiệm/demo. | Trung bình (30–40%) | Trung bình | **Làm nhẹ & Dự phòng** | Thiết kế pipeline ưu tiên thuật toán chạy cục bộ (`BM25/TF-IDF` + embedding mã nguồn mở); chuẩn bị sẵn bản demo chạy `localhost` dự phòng khi bảo vệ. | `Hiếu`, `Bảo` |
| **R-INF-02** | Không đồng bộ phiên bản môi trường `Python ≥ 3.10` và thư viện giữa máy 05 thành viên gây lỗi tích hợp (`WBS-5.7`). | Trung bình (40%) | Trung bình | **Tránh rủi ro** | Chuẩn hóa tệp khai báo thư viện (`requirements.txt`), dùng chung môi trường ảo `venv` và kiểm tra chạy thử trên ít nhất 02 máy trước khi chốt bản tích hợp. | `Phố`, `Hiếu` |
| **R-DAT-01** | Trộn lẫn dữ liệu Phân hệ 3 (Aftermarket) hoặc đưa bản ghi chưa duyệt (`chua_duyet`) vào kho tri thức làm nhiễu kết quả và mất an toàn. | Thấp (10–20%) | **Rất cao** | **Tránh rủi ro** | Áp dụng khóa cứng 5 Ranh giới đỏ (`05_kiem_soat_thay_doi_pham_vi.md`); module `WBS-5.1` tự động lọc `trang_thai_duyet == "da_duyet"` và kiểm tra JSON Schema 16 trường; mọi đề xuất thêm dữ liệu phải qua CCB. | `Hiếu` (Thư ký CCB), `An` (BA) |
| **R-DAT-02** | Rò rỉ thông tin mật nội bộ nhà máy (vi phạm NDA) khi đưa dữ liệu lên GitHub Public hoặc dịch vụ AI bên ngoài. | Thấp (10%) | **Rất cao** | **Tránh rủi ro** | Chỉ dùng 100% tài liệu DENSO Robotics công khai; kiểm tra rà soát chéo trước khi `git push` lên kho Public; tuyệt đối không tải tài liệu mật lên API bên thứ ba. | `Hòa` (PM), `An` (BA) |
| **R-BUD-01** | Phát sinh chi phí bất ngờ (lỗi in ấn, cần thuê thêm tài nguyên thử nghiệm hoặc phát sinh công việc sửa lỗi). | Thấp (20%) | Thấp | **Chấp nhận & Dự phòng** | Sử dụng Quỹ dự phòng rủi ro tách riêng (**15%**: `4.736.760 VNĐ` quy đổi / `75.000 VNĐ` thực chi / `44,20` giờ dự phòng) dưới sự phê duyệt của PM (`@hoakhanh1412`). | `Hòa` (PM), `Hiếu` |

---

## 7. Bảng Đối Chiếu Minh Chứng Cho Checklist Task 03 (`04_checklist_kiem_tra_uoc_luong.md`)

Tệp `05_du_toan_chi_phi_va_ha_tang.md` cung cấp minh chứng trực tiếp cho các tiêu chí sau trong bộ Checklist 15 tiêu chí của Nhiệm vụ 03:

| Mã Checklist | Yêu cầu tiêu chí | Trạng thái | Vị trí minh chứng trong tệp `05_du_toan_chi_phi_va_ha_tang.md` |
| :---: | :--- | :---: | :--- |
| **C03** | Không đưa hạng mục thuộc danh sách **Out-of-Scope** vào bảng ước lượng. | `[x]` Đạt | **Mục 1.1** và **Mục 3.2**: loại trừ rõ 09 hạng mục Out-of-Scope và Phân hệ 3 Aftermarket (`0 VNĐ`). |
| **C04** | Tách bạch và ước lượng đủ nguồn lực nhân sự lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách), đơn vị đo thống nhất. | `[x]` Đạt | **Mục 2** (Hạ tầng/Thiết bị), **Mục 3** (Phần mềm, API, Dữ liệu 3 phân hệ), **Mục 4** (Ngân sách nhân công quy đổi & phi nhân sự theo VNĐ và giờ công). |
| **C08** | Khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện. | `[x]` Đạt | **Mục 4.4**: tách riêng dòng **Quỹ dự phòng rủi ro 15%** (`4.736.760 VNĐ` quy đổi / `75.000 VNĐ` thực chi / `44,20 giờ`). |
| **C12** | Đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức. | `[x]` Đạt | **Mục 5** (Bảng đánh giá 3 trục khả thi + Fallback Plan miễn phí 0 VNĐ) và **Mục 6.2** (Ma trận rủi ro `R-INF-01` đến `R-BUD-01`). |