# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN NCKH (RESOURCE ASSESSMENT & LEVELING)

## 1. Thông Tin Chung & Cơ Sở Đối Chiếu

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thành viên phụ trách chính (`R`):** Nguyễn Thắng Đức An (MSV: `2451160740` — `@Anduc2608` — Vai trò: Business Analyst / BA)
- **Người phê duyệt (`A`):** Phạm Thị Khánh Hòa (MSV: `2451160778` — `@hoakhanh1412` — Nhóm trưởng / PM)
- **Link GitHub Project (Public):** `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`)
- **Tài liệu đầu vào đối chiếu:**
  - `../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` & `02_tuyen_bo_pham_vi.md` (Ràng buộc nhân lực 5 thành viên, công nghệ, an toàn Zero Hallucination, bảo mật NDA và danh sách 09 hạng mục Out-of-Scope)
  - `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` & `04_raci_va_kiem_soat_pham_vi.md` (08 hạng mục WBS Cấp 2, 42 gói công việc WBS Cấp 3 và phân công vai trò `R / A / C / I`)
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md` (Kế hoạch triển khai từ `02/11/2026` đến `27/12/2026` — 08 tuần thực hiện, tổng khối lượng cơ sở `202,00` giờ công cho 42 Issues)
  - `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md` & `05_du_toan_chi_phi_va_ha_tang.md` (Cơ cấu RBS 4 nhóm, Skill Matrix, `Available Hours = 270,00` giờ, bảng ước lượng PERT và dự toán chi phí/hạ tầng)
- **Ngày cập nhật:** 14/12/2026

---

## 2. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 2.1. Thông số năng lực cung ứng thực tế (Capacity) của 5 thành viên

Dựa trên khung thời gian thực hiện từ `02/11/2026` đến `27/12/2026` (**8 tuần**) của 5 thành viên nhóm `nhom01-66httt2` (đã trừ lịch học chính khóa và lịch ôn thi cuối kỳ tại Trường Đại học Thủy Lợi), quỹ giờ khả dụng thực tế (`Available Hours`) được xác định theo công thức chuẩn:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Số giờ rảnh/tuần} \times \text{Focus Factor}$$

Với hệ số hiệu suất thực tế $\text{Focus Factor} = 0,75$ (nằm trong dải chuẩn $0,70 - 0,80$ của học phần):

| STT | Họ và Tên | Vai trò dự án | Số tuần | Giờ rảnh / tuần | Focus Factor | Quỹ giờ khả dụng thực tế (`Available Hours`) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Phạm Thị Khánh Hòa** (`@hoakhanh1412`) | Nhóm trưởng / PM | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| 2 | **Nguyễn Thắng Đức An** (`@Anduc2608`) | Business Analyst (BA) | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| 3 | **Tạ Minh Hiếu** (`@Maiki3568`) | Dev / QA & Scope Control | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| 4 | **Nguyễn Hữu Thái Bảo** | Dev / QA & Planning | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| 5 | **Nguyễn Quang Phố** | Dev / QA | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| | **TỔNG CỘNG TOÀN NHÓM** | **5 thành viên** | **8** | **45,00 giờ** | **0,75** | **270,00 giờ** |

### 2.2. Đối chiếu Nhu cầu (Demand) và Mức độ sử dụng nguồn lực (`Utilization %`) toàn dự án

Hệ số sử dụng nguồn lực được tính theo công thức:

$$\text{Utilization (\%)} = \left( \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \right) \times 100\%$$

Ngưỡng đánh giá chuẩn của bài thực hành:
- `< 60%`: **Dư tải** — Phân thêm công việc hỗ trợ nếu hợp lý.
- `60% – 85%`: **Tối ưu** — Giữ kế hoạch.
- `> 85% – 100%`: **Cận biên** — Theo dõi sát; không giao công việc phát sinh.
- `> 100%`: **Quá tải** — *Resource Leveling* hoặc *Resource Smoothing* bắt buộc.

Bảng dưới đây đối chiếu khối lượng ước lượng cơ sở từ 42 gói công việc WBS Cấp 3 (`202,00` giờ công kỳ vọng $E$, chưa tính quỹ dự phòng rủi ro tách riêng $15\% = 30,30$ giờ công):

| Thành viên | Số gói WBS (`R`) | Tổng giờ ước lượng $E$ (Demand) | Quỹ giờ khả dụng (Capacity) | `Utilization (%)` | Phân loại trạng thái | Nhận xét kỹ thuật |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** | 8 | 40,00 giờ | 54,00 giờ | **74,07%** | Tối ưu (`60%–85%`) | Cân bằng tốt giữa quản lý (`1.1–1.4`), kiến trúc (`4.1`), UI (`6.1`) và báo cáo (`8.3`, `8.5`). |
| **Nguyễn Thắng Đức An** | 8 | 40,00 giờ | 54,00 giờ | **74,07%** | Tối ưu (`60%–85%`) | Tập trung mạnh ở GĐ1 (`2.1–2.5`), thiết kế luồng (`4.2`), phân tích thực nghiệm (`7.6`) và tài liệu kỹ thuật (`8.2`). |
| **Tạ Minh Hiếu** | 8 | 40,00 giờ | 54,00 giờ | **74,07%** | Tối ưu (`60%–85%`) | Chịu trách nhiệm cốt lõi ở dữ liệu (`3.1`, `3.2`, `3.6`), Safety Gate (`4.4`, `5.5`, `7.5`) và sửa lỗi (`8.1`). |
| **Nguyễn Hữu Thái Bảo** | 9 | 41,00 giờ | 54,00 giờ | **75,93%** | Tối ưu (`60%–85%`) | Phụ trách chuỗi xử lý dữ liệu (`3.3–3.5`), lõi tìm kiếm (`5.2–5.4`), nhập liệu UI (`6.2`) và đo Recall@k (`7.2–7.3`). |
| **Nguyễn Quang Phố** | 9 | 41,00 giờ | 54,00 giờ | **75,93%** | Tối ưu (`60%–85%`) | Phụ trách thiết kế UI (`4.3`), tích hợp backend/UI (`5.6–5.7`, `6.3–6.5`), Gold Set (`7.1`), MRR (`7.4`) và bảo vệ (`8.4`). |
| **TOÀN DỰ ÁN** | **42** | **202,00 giờ** | **270,00 giờ** | **74,81%** | **Tối ưu** | Chênh lệch tải Max – Min toàn dự án chỉ là **$1,86$ điểm phần trăm** ($75,93\% - 74,07\%$), còn dư **$68,00$ giờ** đủ hấp thụ quỹ dự phòng rủi ro ($30,30$ giờ). |

### 2.3. Phân tích tải theo từng Giai đoạn / Milestone (Phát hiện quá tải cục bộ trước điều chỉnh)

Mặc dù tổng tải toàn dự án ở mức tối ưu (`74,81%`), việc phân rã theo 3 giai đoạn lớn (8 Milestones) cho thấy sự dồn tải cục bộ ở một số tuần cao điểm:

| Giai đoạn / Milestone | Thời gian | Capacity mỗi người (giờ) | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Điểm nghẽn tải cục bộ phát hiện |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **GĐ1: `1.0` & `2.0`** *(Khởi động & Khảo sát)* | Tuần 1–2 (`02/11–15/11`) | 13,50h | 10,00h (`74,07%`) | **26,00h (`192,59%`)** | 0,00h (`0,00%`) | 0,00h (`0,00%`) | 0,00h (`0,00%`) | **An quá tải nặng (`192,59%`)** do gánh toàn bộ 5 gói `WBS-2.1` đến `WBS-2.5` trong 2 tuần đầu, trong khi Hiếu, Bảo, Phố đang dư tải (`0,00%`). |
| **GĐ2: `3.0`, `4.0`, `5.0`, `6.0`** *(Dữ liệu, Thiết kế & Xây dựng)* | Tuần 3–6 (`14/11–15/12`) | 27,00h | 16,00h (`59,26%`) | 6,00h (`22,22%`) | **28,00h (`103,70%`)** | **35,00h (`129,63%`)** | **29,00h (`107,41%`)** | **Bảo (`129,63%`), Phố (`107,41%`) và Hiếu (`103,70%`) quá tải (`> 100%`)** tại tuần 5–6 do chồng chéo phát triển Backend (`5.1–5.7`) và Frontend (`6.2–6.5`), trong khi An (`22,22%`) và Hòa (`59,26%`) dư tải. |
| **GĐ3: `7.0` & `8.0`** *(Kiểm thử, Thực nghiệm & Bàn giao)* | Tuần 6–8 (`06/12–27/12`) | 13,50h | **14,00h (`103,70%`)** | 8,00h (`59,26%`) | 12,00h (`88,89%`) | 6,00h (`44,44%`) | 12,00h (`88,89%`) | **Hòa quá tải nhẹ (`103,70%`)** ở tuần cuối (`21/12–27/12`) khi vừa chạy `WBS-1.3`, `WBS-1.4`, vừa viết báo cáo (`8.3`) và bàn giao (`8.5`). |

---

## 3. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

### 3.1. Ma trận năng lực kỹ năng cốt lõi (Skill Matrix — Thang 1 đến 5)

Thang đánh giá: **1** = Chưa biết hoặc mới làm quen, cần hướng dẫn nhiều | **2** = Cơ bản, tự làm tác vụ đơn giản theo hướng dẫn | **3** = Làm được công việc cơ bản độc lập ở mức chuẩn | **4** = Thành thạo, xử lý tốt bài toán phức tạp và hỗ trợ được người khác | **5** = Chuyên gia, có thể dẫn dắt kỹ thuật và review cho cả nhóm.

| STT | Nhóm kỹ năng cốt lõi của đề tài NCKH DENSO | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Yêu cầu tối thiểu của gói WBS |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Quản lý dự án, lập kế hoạch WBS/RACI & kiểm soát phạm vi | **4** | **4** | 3 | 3 | 3 | Mức 3–4 |
| 2 | Phân tích nghiệp vụ công nghiệp (Robot DENSO), đặc tả yêu cầu & NDA | 3 | **4** | 3 | 2 | 2 | Mức 3–4 |
| 3 | Thu thập, làm sạch & chuẩn hóa dữ liệu JSON Schema 16 trường | 3 | 3 | **4** | **4** | 3 | Mức 3–4 |
| 4 | Lập trình Python, thuật toán truy xuất lai (BM25/TF-IDF + Semantic Reranking) | 2 | 2 | 3 | **4** | 3 | Mức 4 |
| 5 | Thiết kế & kiểm thử Cổng an toàn (`Safety Gate` $T_1 = 0,85$, Zero Hallucination) | 3 | 3 | **4** | 3 | 3 | Mức 4 |
| 6 | Xây dựng giao diện Web demo đa thiết bị (Responsive UI) | 3 | 2 | 2 | 3 | **4** | Mức 3–4 |
| 7 | Thực nghiệm định lượng (`Gold Set 100 câu`, đo lường `Recall@k`, `MRR`) | 3 | 3 | 3 | **4** | **4** | Mức 3–4 |
| 8 | Viết báo cáo khoa học NCKH, tài liệu kỹ thuật & thuyết trình bảo vệ | **4** | **4** | 3 | 3 | **4** | Mức 4 |

*(Đối chiếu đồng bộ với Bảng Skill Matrix 5 cột chuẩn tại `01_co_cau_va_nang_luc_nguon_luc.md` Mục 4.2: ở bảng rút gọn 5 nhóm kỹ năng, cột `BA/Tài liệu` đánh giá tổng hợp đặc tả nghiệp vụ & tài liệu nên Bảo và Phố ở mức `2`; khi tách riêng kỹ năng viết báo cáo và thuyết trình bảo vệ cuối kỳ tại dòng 8 bảng trên, Bảo đạt mức `3` và Phố đạt mức `4`.)*

### 3.2. Phân tích Khoảng trống kỹ năng (Skill Gap) và Điểm nghẽn đơn điểm (SPOF)

1. **Khoảng trống kỹ năng (Skill Gap — tổng `12,00` giờ đào tạo/chuẩn bị đã trích vào PERT):**
   - **GAP-01 — Kiến thức miền vận hành robot công nghiệp DENSO (`WBS-2.1`, `3.1`, `3.2`, `3.5`):** Do ràng buộc bảo mật NDA và giới hạn tiếp cận dây chuyền sản xuất thực tế (`02_tuyen_bo_pham_vi.md`, Mục 6 & Mục 7.2), cả 5 thành viên chưa từng vận hành trực tiếp robot công nghiệp dòng VS, HS, HM, VP, XR và bộ điều khiển RC7/RC7M/RC8/RC8A. *Khắc phục:* Trích `4,00` giờ nghiên cứu tài liệu kỹ thuật DENSO Robotics công khai đầu kỳ và ghép cặp `Pair Work` **An (`BA`) ↔ Hiếu (`Dev/QA`) ↔ Bảo (`Dev/QA`)** để chuẩn hóa bảng từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`).
   - **GAP-02 — Tinh chỉnh thuật toán lai & ngưỡng xếp hạng ngữ nghĩa (`WBS-5.3`, `5.4`):** Chỉ có **Bảo** đạt mức `4` ở kỹ năng Python/ML (`Hiếu` và `Phố` mức `3`). *Khắc phục:* Trích `3,00` giờ chia sẻ khung code mẫu và ghép cặp `Pair Work` **Bảo ↔ Hiếu & Phố**.
   - **GAP-03 — Biên tập báo cáo khoa học NCKH cho khối Dev (`WBS-8.3`, `8.4`, `8.5`):** Bảo và Phố mạnh về triển khai kỹ thuật nhưng hạn chế ở chuẩn hóa cấu trúc tài liệu phân tích (`BA/Tài liệu` mức `2`). *Khắc phục:* Trích `1,00` giờ thống nhất template và ghép cặp **Hòa (`PM`) & An (`BA`) ↔ Bảo & Phố**.

2. **Điểm nghẽn đơn điểm (Single Point of Failure — SPOF):**
   - **SPOF-01 — Lõi truy xuất lai (`WBS-5.2`, `5.3`, `5.4`):** Tập trung vào **Nguyễn Hữu Thái Bảo** liên tục từ `03/12` đến `09/12/2026`. *Backup:* **Tạ Minh Hiếu** và **Nguyễn Quang Phố** tham gia review code chéo (`Pair Work` `2,00` giờ tại `WBS-5.3`/`5.4`).
   - **SPOF-02 — Kiến trúc và thực thi Cổng an toàn (`WBS-4.4`, `5.5`, `7.5`):** Tập trung vào **Tạ Minh Hiếu** để bảo đảm khóa cứng Ranh giới đỏ số 3 & số 4 (`Zero Hallucination`, lọc `da_duyet`). *Backup:* **Nguyễn Quang Phố** và **Nguyễn Thắng Đức An** kiểm thử chéo `2,00` giờ trên Gold Set 100 câu.
   - **SPOF-03 — Tích hợp End-to-End và Giao diện hiển thị (`WBS-5.6`, `5.7`, `6.3`, `6.4`, `6.5`):** Tập trung dày đặc vào **Nguyễn Quang Phố** trong giai đoạn `09/12` – `15/12/2026`. *Backup:* **Phạm Thị Khánh Hòa** hỗ trợ đồng bộ trang chính (`6.1`) với giao diện kết quả/responsive (`6.3`, `6.5`) và **Nguyễn Thắng Đức An** rà soát câu trả lời bám nguồn (`5.6`).

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (Đối Chiếu 5 Tiêu Chí Mục 10.4)

Trả lời trực diện 5 câu hỏi đánh giá tính khả thi kèm minh chứng đối chiếu cụ thể tới hồ sơ của nhóm `nhom01-66httt2`:

### 4.1. Dataset có nguồn tải hợp pháp và giấy phép phù hợp không?
- **Kết luận:** **Có — Hoàn toàn hợp pháp và tuân thủ nghiêm NDA.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5 — Bảng 8.3) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.2), toàn bộ **44 bản ghi sự cố** trong `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` (thuộc 13 nhóm thiết bị, hợp lệ `ban-ghi-loi.schema.json` 16 trường, 100% trạng thái `da_duyet`) được nhóm tự tổng hợp từ tài liệu kỹ thuật công khai của **DENSO Robotics Knowledge Base** và ẩn danh toàn bộ thông tin nội bộ phân xưởng. Tập dữ liệu thương mại **Phân hệ 3 Aftermarket** (`denso_parts.csv`, `denso_40_pdfs.zip`) đã được tách biệt hoàn toàn và bác bỏ tại `CR-002` / Issue `[CR-01]` `#36`, bảo đảm không vi phạm bản quyền hay Ranh giới đỏ số 2.

### 4.2. Số bản ghi đã gán nhãn có phù hợp với thời gian thực hiện không?
- **Kết luận:** **Hoàn toàn phù hợp với quỹ giờ `270,00` giờ của nhóm.**
- **Minh chứng đối chiếu:** Theo `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 3), nhóm phân bổ **32,00 giờ công** cho toàn bộ nhóm `WBS-3.0` *(Thu thập, trích xuất, làm sạch, thiết kế schema, chuẩn hóa 44 sự cố và kiểm duyệt dữ liệu)* và **7,00 giờ công** cho `WBS-7.1` *(Xây dựng & gán nhãn Gold Set 100 câu gồm 84 câu nghiệp vụ + 16 câu bẫy)*. Tổng nỗ lực xử lý và gán nhãn dữ liệu là `39,00` giờ (`19,31%` tổng nỗ lực `202,00` giờ), thực tế nhóm đã hoàn thành đủ **44 bản ghi** (đạt `110%` mục tiêu `20–40` lỗi) và **100 câu Gold Set** đúng tiến độ.

### 4.3. GPU / VRAM / RAM có đủ cho huấn luyện và thử nghiệm không?
- **Kết luận:** **Đủ để thực nghiệm và chạy ổn định trên máy tính cá nhân của 5 thành viên.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 2.1–2.2), quy mô kho tri thức rất gọn nhẹ (**44 bản ghi** < `5 MB`, **100 câu Gold Set** < `2 MB`). Hệ thống sử dụng kiến trúc truy xuất lai `BM25/TF-IDF` kết hợp mô hình `Semantic Embedding/Reranking` nhẹ trên `Python ≥ 3.10`, tiêu tốn dưới `2 GB RAM`, chạy mượt trên CPU đa nhân của 05 laptop cá nhân (RAM `8–16 GB`) mà không bắt buộc GPU rời chuyên dụng hay huấn luyện lại mô hình lớn từ đầu.

### 4.4. API / Hosting có nằm trong ngân sách không?
- **Kết luận:** **Nằm trọn trong ngân sách (`0 VNĐ` chi phí nền tảng; thực chi sinh viên tối đa `575.000 VNĐ/nhóm`).**
- **Minh chứng đối chiếu:** Theo `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4.3 & Mục 4.4), 100% phần mềm (`Python`, `VS Code`, `Git/GitHub Public`), môi trường Demo Web (`https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`) và tài nguyên tính toán đều dùng gói miễn phí/mã nguồn mở (`0 VNĐ`). Tổng ngân sách quy đổi `BAC = 25.300.000 VNĐ` (gồm `21.000.000 VNĐ` nhân công quy đổi giả định + `1.000.000 VNĐ` phi nhân sự + `3.300.000 VNĐ` Quỹ dự phòng rủi ro `15%`), trong khi khoản thực chi tiền mặt tối đa của cả nhóm chỉ là `575.000 VNĐ` (`~115.000 VNĐ/thành viên` cho in ấn báo cáo và dự trù API nhỏ).

### 4.5. Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?
- **Kết luận:** **Có — Đã chuẩn bị sẵn 3 phương án dự phòng miễn phí (`0 VNĐ`) cho từng lớp tài nguyên.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 5 — Bảng Fallback Plan):
  - **Compute / GPU:** Nếu Google Colab hoặc Kaggle Free Tier hết quota GPU (`20 giờ/tháng`) hoặc ngắt phiên, chuyển sang tính vector một lần và chạy **100% cục bộ trên CPU laptop** bằng `BM25/TF-IDF` + embedding nhẹ lưu sẵn trên ổ đĩa.
  - **API AI / LLM:** Pipeline cốt lõi không phụ thuộc bắt buộc vào API thương mại; nếu API miễn phí hết hạn mức token/RPM, khóa cứng chế độ vận hành cục bộ **trích xuất trực tiếp bám nguồn JSON đã duyệt** (vẫn bảo đảm 100% Zero Hallucination tại ngưỡng $T_1 = 0,85$).
  - **Hosting Web Demo:** Nếu nền tảng `qoder.website` bảo trì hoặc gián đoạn lúc bảo vệ, kích hoạt ngay bản dự phòng chạy trực tiếp trên **`localhost`** từ máy cá nhân hoặc triển khai miễn phí trên **GitHub Pages / Streamlit Community Cloud** (`0 VNĐ`).

---

## 5. Phương Án Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

### 5.1. Giải pháp điều chỉnh chi tiết & Nhật ký thay đổi

Để loại bỏ toàn bộ điểm quá tải cục bộ (`> 100%`) ở GĐ1 (`An: 192,59%`), GĐ2 (`Bảo: 129,63%`, `Phố: 107,41%`, `Hiếu: 103,70%`) và GĐ3 (`Hòa: 103,70%`) mà **giữ nguyên tổng khối lượng `202,00` giờ công**, **giữ nguyên hạn chót `27/12/2026`** và **không thay đổi Acceptance Criteria hay Out-of-Scope**:

1. **San tải GĐ1 (`Resource Smoothing` & `Resource Leveling` nhẹ cho BA — Nguyễn Thắng Đức An):**
   - Huy động **Hiếu**, **Bảo** và **Phố** (đang dư tải `0,00%` trong 2 tuần đầu) tham gia đồng thực hiện (`Pair Work` theo đúng nhóm `C` trong RACI) tổng `12,00` giờ tại `WBS-2.1`, `WBS-2.3`, `WBS-2.4`, `WBS-2.5`.
   - Áp dụng *Resource Leveling* giãn ngày bắt đầu của `WBS-2.4` (`12/11` → `16/11/2026`) và `WBS-2.5` (`13/11` → `17/11/2026`) sang đầu tuần 3 (trước mốc nạp dữ liệu `WBS-3.1`/`3.4`) để đỉnh tải của **An** giảm từ `26,00` giờ (`192,59%`) xuống **`11,00` giờ (`81,48%`)**.
2. **San tải GĐ2 & Triệt tiêu 3 SPOF (`Resource Smoothing` & `Pair Work`):**
   - Điều chuyển **An** (đang dư tải ở GĐ2 với `22,22%`) và **Hòa** (`59,26%`) sang hỗ trợ ghép cặp với **Bảo**, **Phố**, **Hiếu** tổng `13,00` giờ tại `WBS-3.5`, `WBS-5.3`/`5.4`, `WBS-5.6` và `WBS-6.3`/`6.5`.
3. **San tải GĐ3 tuần cuối cho PM (`Phạm Thị Khánh Hòa`):**
   - Điều chuyển `3,00` giờ tổng hợp biểu đồ thực nghiệm tại `WBS-8.3` sang **An** (sau khi An xong `WBS-7.6` vào `21/12/2026`) và `2,00` giờ rà soát hồ sơ bàn giao tại `WBS-8.5` sang **Bảo**, đưa tải GĐ3 của **Hòa** từ `14,00` giờ (`103,70%`) xuống **`9,00` giờ (`66,67%`)**.

#### Bảng Nhật ký chi tiết các đợt điều chuyển và giãn tiến độ (Ngày cập nhật: `14/12/2026`)

| Gói WBS | Tên gói công việc | Nguyên nhân điều chỉnh | Kỹ thuật xử lý | Người nhận / phối hợp hỗ trợ | Giờ điều chuyển / Lịch mới | Ngày cập nhật |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| `WBS-2.1` | Khảo sát bài toán | BA quá tải GĐ1 (`192,59%`); thiếu ngữ cảnh robot DENSO | *Resource Smoothing* (`Pair Work`) | **Tạ Minh Hiếu** hỗ trợ `An` | `3,00` giờ *(An: `6,00h → 3,00h`)* | `14/12/2026` |
| `WBS-2.3` | Phân tích yêu cầu chức năng | BA quá tải GĐ1; cần gắn yêu cầu với cấu trúc dữ liệu | *Resource Smoothing* (`Pair Work`) | **Nguyễn Hữu Thái Bảo** hỗ trợ `An` | `3,00` giờ *(An: `6,00h → 3,00h`)* | `14/12/2026` |
| `WBS-2.4` | Phân tích yêu cầu phi chức năng | BA quá tải tuần 2; Dev UI đang rảnh ở GĐ1 | *Resource Smoothing* + *Leveling* | **Nguyễn Quang Phố** hỗ trợ `An` | `2,00` giờ; `Start Date`: `16/11/2026` | `14/12/2026` |
| `WBS-2.5` | Xác định phạm vi dữ liệu | BA quá tải tuần 2; cần khóa ranh giới 3 phân hệ | *Resource Smoothing* + *Leveling* | **Hiếu** (`2,00h`) & **Bảo** (`2,00h`) hỗ trợ `An` | `4,00` giờ; `Start Date`: `17/11/2026` | `14/12/2026` |
| `WBS-3.5` | Chuẩn hóa 44 sự cố | Bảo quá tải GĐ2 (`129,63%`); An dư tải (`22,22%`) | *Resource Smoothing* (`Pair Work`) | **Nguyễn Thắng Đức An** hỗ trợ `Bảo` | `5,00` giờ *(Bảo: `8,00h → 3,00h`)* | `14/12/2026` |
| `WBS-5.3` / `5.4` | Tìm kiếm ngữ nghĩa & Xếp hạng | Bảo quá tải GĐ2 & rủi ro `SPOF-01` lõi Hybrid Retrieval | *Resource Smoothing* (`Pair Work`) | **Tạ Minh Hiếu** hỗ trợ `Bảo` | `2,00` giờ *(Bảo: `10,00h → 8,00h`)* | `14/12/2026` |
| `WBS-5.6` | Xây dựng chức năng trả lời | Phố quá tải GĐ2 (`107,41%`); cần BA kiểm tra bám nguồn | *Resource Smoothing* (`Pair Work`) | **Nguyễn Thắng Đức An** hỗ trợ `Phố` | `3,00` giờ *(Phố: `4,00h → 1,00h`)* | `14/12/2026` |
| `WBS-6.3` / `6.5` | Hiển thị kết quả & Responsive | Phố quá tải GĐ2 & rủi ro `SPOF-03` giao diện | *Resource Smoothing* (`Pair Work`) | **Phạm Thị Khánh Hòa** hỗ trợ `Phố` | `3,00` giờ *(Phố: `8,00h → 5,00h`)* | `14/12/2026` |
| `WBS-8.3` | Viết báo cáo nghiên cứu | Hòa quá tải GĐ3 (`103,70%`) tuần cuối | *Resource Smoothing* | **Nguyễn Thắng Đức An** hỗ trợ `Hòa` | `3,00` giờ *(Hòa: `6,00h → 3,00h`)* | `14/12/2026` |
| `WBS-8.5` | Bàn giao sản phẩm | Hòa quá tải GĐ3; Bảo dư tải GĐ3 (`44,44%`) | *Resource Smoothing* | **Nguyễn Hữu Thái Bảo** hỗ trợ `Hòa` | `2,00` giờ *(Hòa: `4,00h → 2,00h`)* | `14/12/2026` |

### 5.2. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

#### Bảng A: So sánh mức độ sử dụng nhân lực (`Utilization %`) toàn dự án

| Thành viên | Quỹ giờ khả dụng (`Available Hours`) | Trước điều chỉnh: Giờ giao (`E`) | Trước điều chỉnh: `Utilization %` | Sau điều chỉnh: Giờ thực hiện (`E'`) | Sau điều chỉnh: `Utilization %` | Giờ điều chỉnh ròng | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa (PM)** | 54,00 giờ | 40,00 giờ | 74,07% | **38,00 giờ** | **70,37%** | `-2,00` giờ | Tối ưu (`60%–85%`) |
| **Nguyễn Thắng Đức An (BA)** | 54,00 giờ | 40,00 giờ | 74,07% | **39,00 giờ** | **72,22%** | `-1,00` giờ | Tối ưu (`60%–85%`) |
| **Tạ Minh Hiếu (Dev/QA)** | 54,00 giờ | 40,00 giờ | 74,07% | **41,00 giờ** | **75,93%** | `+1,00` giờ | Tối ưu (`60%–85%`) |
| **Nguyễn Hữu Thái Bảo (Dev/QA)** | 54,00 giờ | 41,00 giờ | 75,93% | **42,00 giờ** | **77,78%** | `+1,00` giờ | Tối ưu (`60%–85%`) |
| **Nguyễn Quang Phố (Dev/QA)** | 54,00 giờ | 41,00 giờ | 75,93% | **42,00 giờ** | **77,78%** | `+1,00` giờ | Tối ưu (`60%–85%`) |
| **TỔNG / TRUNG BÌNH** | **270,00 giờ** | **202,00 giờ** | **74,81%** | **202,00 giờ** | **74,81%** | **`0,00` giờ** | **Đạt chuẩn toàn diện** |

#### Bảng B: So sánh chỉ số cân bằng tải theo từng Giai đoạn (`Utilization %` từng Milestone)

| Chỉ tiêu đánh giá cân bằng tải | Trước điều chỉnh | Sau điều chỉnh | Mức cải thiện & Đánh giá |
| :--- | :---: | :---: | :--- |
| **Số điểm quá tải cục bộ (`Utilization > 100%`)** | **5 điểm quá tải**<br>*(GĐ1: An `192,59%`; GĐ2: Bảo `129,63%`, Phố `107,41%`, Hiếu `103,70%`; GĐ3: Hòa `103,70%`)* | **0 điểm quá tải**<br>*(100% thành viên ở mọi giai đoạn đều `<= 85,19%`)* | **Loại bỏ 100% điểm quá tải** trên toàn bộ đường găng dự án. |
| **Utilization cao nhất ở GĐ1 (`02/11–15/11`)** | `192,59%` (An) | **`81,48%`** (An: `11,00h / 13,50h`) | Giảm `111,11` điểm % đỉnh tải nhờ huy động Hiếu, Bảo, Phố hỗ trợ khảo sát & phân tích. |
| **Utilization cao nhất ở GĐ2 (`14/11–15/12`)** | `129,63%` (Bảo) | **`85,19%`** (Bảo & Hiếu: `23,00h / 27,00h`) | Giảm `44,44` điểm % đỉnh tải nhờ An và Hòa tham gia ghép cặp dữ liệu, giao diện & QA. |
| **Utilization cao nhất ở GĐ3 (`06/12–27/12`)** | `103,70%` (Hòa) | **`81,48%`** (Hiếu & Phố: `11,00h / 13,50h`; Hòa: `66,67%`) | Giảm `37,03` điểm % tải tuần cuối cho PM nhờ An và Bảo chia sẻ phần báo cáo/bàn giao. |
| **Chênh lệch tải Max – Min toàn dự án** | `1,86` điểm % (`75,93% - 74,07%`) | **`7,41` điểm %** (`77,78% - 70,37%`) | Đạt chuẩn khuyến nghị **`<= 20` điểm %** (Tiêu chí `C10` của Checklist Task 03). |
| **Số điểm nghẽn đơn điểm (SPOF) chưa có Backup** | 3 SPOF (`5.2–5.4`, `5.5`, `5.6–5.7`) | **0 SPOF không kiểm soát** | Mọi module cốt lõi đều có thành viên Backup nắm rõ mã nguồn & quy trình. |

---

## 6. Kế Hoạch Đồng Bộ Hóa Lên GitHub Projects (Task 02)

Sau khi thống nhất kết quả ước lượng PERT (`02_bang_uoc_luong_pert_wbs.md`) và phương án cân bằng tải tại Mục 5, các thành viên cập nhật đồng bộ lên bảng **GitHub Projects** của nhóm (`https://github.com/users/hoakhanh1412/projects/3`) theo 4 nguyên tắc sau:

1. **Cập nhật trường `Estimate`:** Đối chiếu giá trị kỳ vọng $E = (O + 4M + P)/6$ của từng gói WBS Cấp 3 (`round(E)` về số nguyên giờ gần nhất); giữ nguyên các gói không đổi và cập nhật chính xác các gói có điều chỉnh giờ công (tổng toàn bộ 42 Issues giữ đúng mức cơ sở `202` giờ công, khoản dự phòng rủi ro `15%` = `30,30` giờ được quản lý tập trung tại mốc theo dõi `WBS-1.3`).
2. **Cập nhật `Start Date` và `Target Date`:** Điều chỉnh ngày bắt đầu của `WBS-2.4` (`12/11` → `16/11/2026`) và `WBS-2.5` (`13/11` → `17/11/2026`) để san phẳng đỉnh tải tuần 2 của **Nguyễn Thắng Đức An** mà vẫn hoàn tất trước mốc nạp dữ liệu `WBS-3.1` / `WBS-3.4`.
3. **Ghi nhận người hỗ trợ (`Backup` / `Pair Work`) & bình luận thay đổi trên Issue:** Bổ sung bình luận trên các Issue có điều chỉnh (`WBS-2.1`, `WBS-2.3`, `WBS-2.4`, `WBS-2.5`, `WBS-3.5`, `WBS-5.3`/`5.4`, `WBS-5.6`, `WBS-6.3`/`6.5`, `WBS-8.3`, `WBS-8.5`) ghi rõ: *lý do điều chỉnh, giờ `E` trước/sau, người hỗ trợ mới và ngày cập nhật `14/12/2026`*, đồng thời giữ nguyên `Assignee` chính thức là người giữ vai trò `R` trong RACI.
4. **Kiểm chứng đồng bộ 3 Views (`Table`, `Board`, `Roadmap`):** Rà soát lại biểu đồ thời gian trên View `Roadmap` để bảo đảm không có dải công việc nào bị chồng chéo gây quá tải vượt `85%` cho bất kỳ thành viên nào đến mốc hoàn thành `27/12/2026`.