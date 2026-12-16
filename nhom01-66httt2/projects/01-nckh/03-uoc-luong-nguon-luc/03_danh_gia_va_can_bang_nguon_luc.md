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
- **Ngày cập nhật:** 16/12/2026 *(đồng bộ tổng nỗ lực PERT `220,33` giờ công từ `02_bang_uoc_luong_pert_wbs.md` v2.0)*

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
| 4 | **Nguyễn Hữu Thái Bảo** (`@thaibao138`) | Dev / QA & Planning | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| 5 | **Nguyễn Quang Phố** (`@quangpho09`) | Dev / QA | 8 | 9,00 giờ | 0,75 | **54,00 giờ** |
| | **TỔNG CỘNG TOÀN NHÓM** | **5 thành viên** | **8** | **45,00 giờ** | **0,75** | **270,00 giờ** |

### 2.2. Đối chiếu Nhu cầu (Demand) và Mức độ sử dụng nguồn lực (`Utilization %`) toàn dự án

Hệ số sử dụng nguồn lực được tính theo công thức:

$$\text{Utilization (\%)} = \left( \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \right) \times 100\%$$

Ngưỡng đánh giá chuẩn của bài thực hành:
- `< 60%`: **Dư tải** — Phân thêm công việc hỗ trợ nếu hợp lý.
- `60% – 85%`: **Tối ưu** — Giữ kế hoạch.
- `> 85% – 100%`: **Cận biên** — Theo dõi sát; không giao công việc phát sinh.
- `> 100%`: **Quá tải** — *Resource Leveling* hoặc *Resource Smoothing* bắt buộc.

Bảng dưới đây đối chiếu khối lượng ước lượng kỳ vọng PERT từ 42 gói công việc WBS Cấp 3 (`220,33` giờ công kỳ vọng $E$, chưa tính quỹ dự phòng rủi ro tách riêng $15\% = 33,05$ giờ công; nỗ lực nền sơ bộ trước PERT ở Task 02 là `202,00` giờ):

| Thành viên | Số gói WBS (`R`) | Tổng giờ ước lượng $E$ (Demand) | Quỹ giờ khả dụng (Capacity) | `Utilization (%)` | Phân loại trạng thái | Nhận xét kỹ thuật |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** | 8 | 42,18 giờ | 54,00 giờ | **78,11%** | Tối ưu (`60%–85%`) | Cân bằng tốt giữa quản lý (`1.1–1.4`), kiến trúc (`4.1`), UI (`6.1`) và báo cáo (`8.3`, `8.5`). |
| **Nguyễn Thắng Đức An** | 8 | 42,65 giờ | 54,00 giờ | **78,98%** | Tối ưu (`60%–85%`) | Tập trung mạnh ở GĐ1 (`2.1–2.5`), thiết kế luồng (`4.2`), phân tích thực nghiệm (`7.6`) và tài liệu kỹ thuật (`8.2`). |
| **Tạ Minh Hiếu** | 8 | 43,67 giờ | 54,00 giờ | **80,87%** | Tối ưu (`60%–85%`) | Chịu trách nhiệm cốt lõi ở dữ liệu (`3.1`, `3.2`, `3.6`), Safety Gate (`4.4`, `5.5`, `7.5`) và sửa lỗi (`8.1`). |
| **Nguyễn Hữu Thái Bảo** | 9 | 47,33 giờ | 54,00 giờ | **87,65%** | **Cận biên (`> 85%–100%`)** | Chịu tải cao ở chuẩn hóa 44 sự cố (`3.5`: 8,83h) và lõi Hybrid Retrieval (`5.2–5.4`: 19,17h) — cần hỗ trợ san tải. |
| **Nguyễn Quang Phố** | 9 | 44,50 giờ | 54,00 giờ | **82,41%** | Tối ưu (`60%–85%`) | Phụ trách thiết kế UI (`4.3`), tích hợp backend/UI (`5.6–5.7`, `6.3–6.5`), Gold Set (`7.1`), MRR (`7.4`) và bảo vệ (`8.4`). |
| **TOÀN DỰ ÁN** | **42** | **220,33 giờ** | **270,00 giờ** | **81,60%** | **Tối ưu** | Chênh lệch tải Max – Min toàn dự án là **$9,54$ điểm phần trăm** ($87,65\% - 78,11\%$); còn dư **$49,67$ giờ** đủ hấp thụ quỹ dự phòng rủi ro ($33,05$ giờ). |

### 2.3. Phân tích tải theo từng Giai đoạn / Milestone (Phát hiện quá tải cục bộ trước điều chỉnh)

Mặc dù tổng tải toàn dự án ở mức tối ưu (`81,60%`), việc phân rã theo 3 giai đoạn lớn (8 Milestones) cho thấy sự dồn tải cục bộ vượt ngưỡng `100%` ở cả 3 giai đoạn:

| Giai đoạn / Milestone | Thời gian | Capacity mỗi người (giờ) | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Điểm nghẽn tải cục bộ phát hiện |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **GĐ1: `1.0` (`1.1–1.2`) & `2.0`** *(Khởi động & Khảo sát)* | Tuần 1–2 (`02/11–15/11`) | 13,50h | 10,34h (`76,59%`) | **27,66h (`204,89%`)** | 0,00h (`0,00%`) | 0,00h (`0,00%`) | 0,00h (`0,00%`) | **An quá tải nặng (`204,89%`)** do gánh toàn bộ 5 gói `WBS-2.1` đến `WBS-2.5` trong 2 tuần đầu, trong khi Hiếu, Bảo, Phố đang dư tải (`0,00%`). |
| **GĐ2: `1.3`, `3.0`, `4.0`, `5.0`, `6.0`** *(Dữ liệu, Thiết kế & Xây dựng)* | Tuần 3–6 (`14/11–15/12`) | 27,00h | 16,84h (`62,37%`) | 6,33h (`23,44%`) | **34,50h (`127,78%`)** | **40,83h (`151,22%`)** | **28,33h (`104,93%`)** | **Bảo (`151,22%`), Hiếu (`127,78%`) và Phố (`104,93%`) quá tải (`> 100%`)** tại tuần 5–6 do chồng chéo phát triển Backend (`5.1–5.7`) và Frontend (`6.2–6.5`), trong khi An (`23,44%`) và Hòa (`62,37%`) dư tải. |
| **GĐ3: `1.4`, `7.0` & `8.0`** *(Kiểm thử, Thực nghiệm & Bàn giao)* | Tuần 6–8 (`06/12–27/12`) | 13,50h | **15,00h (`111,11%`)** | 8,66h (`64,15%`) | 9,17h (`67,93%`) | 6,50h (`48,15%`) | **16,17h (`119,78%`)** | **Phố (`119,78%`) và Hòa (`111,11%`) quá tải (`> 100%`)** ở giai đoạn cuối do dồn Gold Set (`7.1`), MRR (`7.4`), bảo vệ (`8.4`), báo cáo (`8.3`) và bàn giao (`8.5`). |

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
- **Minh chứng đối chiếu:** Theo `02_bang_uoc_luong_pert_wbs.md` (Phần 2 & Phần 3), nhóm phân bổ **`34,49` giờ công PERT** cho toàn bộ nhóm `WBS-3.0` *(Thu thập, trích xuất, làm sạch, thiết kế schema, chuẩn hóa 44 sự cố và kiểm duyệt dữ liệu)* và **`7,67` giờ công PERT** cho `WBS-7.1` *(Xây dựng & gán nhãn Gold Set 100 câu gồm 84 câu nghiệp vụ + 16 câu bẫy)*. Tổng nỗ lực xử lý và gán nhãn dữ liệu là `42,16` giờ (`19,13%` tổng nỗ lực `220,33` giờ), thực tế nhóm đã hoàn thành đủ **44 bản ghi** (đạt `110%` mục tiêu `20–40` lỗi) và **100 câu Gold Set** đúng tiến độ.

### 4.3. GPU / VRAM / RAM có đủ cho huấn luyện và thử nghiệm không?
- **Kết luận:** **Đủ để thực nghiệm và chạy ổn định trên máy tính cá nhân của 5 thành viên.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 2.1–2.2), quy mô kho tri thức rất gọn nhẹ (**44 bản ghi** < `5 MB`, **100 câu Gold Set** < `2 MB`). Hệ thống sử dụng kiến trúc truy xuất lai `BM25/TF-IDF` kết hợp mô hình `Semantic Embedding/Reranking` nhẹ trên `Python ≥ 3.10`, tiêu tốn dưới `2 GB RAM`, chạy mượt trên CPU đa nhân của 05 laptop cá nhân (RAM `8–16 GB`) mà không bắt buộc GPU rời chuyên dụng hay huấn luyện lại mô hình lớn từ đầu.

### 4.4. API / Hosting có nằm trong ngân sách không?
- **Kết luận:** **Nằm trọn trong ngân sách (`0 VNĐ` chi phí nền tảng; thực chi sinh viên tối đa `575.000 VNĐ/nhóm`).**
- **Minh chứng đối chiếu:** Theo `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4.3 & Mục 4.4), 100% phần mềm (`Python`, `VS Code`, `Git/GitHub Public`), môi trường Demo Web (`https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`) và tài nguyên tính toán đều dùng gói miễn phí/mã nguồn mở (`0 VNĐ`). Tổng ngân sách quy đổi `BAC = 27.458.090 VNĐ` (gồm `22.876.600 VNĐ` nhân công quy đổi giả định cho `220,33h` + `1.000.000 VNĐ` phi nhân sự + `3.581.490 VNĐ` Quỹ dự phòng rủi ro `15%`), trong khi khoản thực chi tiền mặt tối đa của cả nhóm chỉ là `575.000 VNĐ` (`~115.000 VNĐ/thành viên` cho in ấn báo cáo và dự trù API nhỏ).

### 4.5. Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?
- **Kết luận:** **Có — Đã chuẩn bị sẵn 3 phương án dự phòng miễn phí (`0 VNĐ`) cho từng lớp tài nguyên.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 5 — Bảng Fallback Plan):
  - **Compute / GPU:** Nếu Google Colab hoặc Kaggle Free Tier hết quota GPU (`20 giờ/tháng`) hoặc ngắt phiên, chuyển sang tính vector một lần và chạy **100% cục bộ trên CPU laptop** bằng `BM25/TF-IDF` + embedding nhẹ lưu sẵn trên ổ đĩa.
  - **API AI / LLM:** Pipeline cốt lõi không phụ thuộc bắt buộc vào API thương mại; nếu API miễn phí hết hạn mức token/RPM, khóa cứng chế độ vận hành cục bộ **trích xuất trực tiếp bám nguồn JSON đã duyệt** (vẫn bảo đảm 100% Zero Hallucination tại ngưỡng $T_1 = 0,85$).
  - **Hosting Web Demo:** Nếu nền tảng `qoder.website` bảo trì hoặc gián đoạn lúc bảo vệ, kích hoạt ngay bản dự phòng chạy trực tiếp trên **`localhost`** từ máy cá nhân hoặc triển khai miễn phí trên **GitHub Pages / Streamlit Community Cloud** (`0 VNĐ`).

---

## 5. Phương Án Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

### 5.1. Giải pháp điều chỉnh chi tiết & Nhật ký thay đổi

Để loại bỏ toàn bộ 6 điểm quá tải cục bộ (`> 100%`) ở GĐ1 (`An: 204,89%`), GĐ2 (`Bảo: 151,22%`, `Hiếu: 127,78%`, `Phố: 104,93%`), GĐ3 (`Phố: 119,78%`, `Hòa: 111,11%`), đồng thời hạ **Bảo** từ mức Cận biên toàn dự án (`87,65%`) về vùng Tối ưu (`<= 85%`) mà **giữ nguyên tổng khối lượng `220,33` giờ công PERT**, **giữ nguyên hạn chót `27/12/2026`** và **không thay đổi Acceptance Criteria hay Out-of-Scope**:

1. **San tải & Kéo sớm GĐ1 (`02/11–15/11`):**
   - Huy động **Hiếu**, **Bảo** và **Phố** hỗ trợ **An** tổng `12,00` giờ tại `WBS-2.1`, `2.3`, `2.4`, `2.5` và giãn `4,83` giờ phần hoàn thiện `WBS-2.4`/`2.5` của An sang đầu tuần 3 (`16–17/11`), đưa tải GĐ1 của **An** từ `27,66` giờ (`204,89%`) xuống **`10,83` giờ (`80,22%`)**.
   - Kéo sớm phần chuẩn bị tài liệu mở (`WBS-3.1`: `4,33h` của Hiếu), thiết kế Schema/làm sạch sơ bộ (`WBS-3.4` & `3.3`: `5,33h` của Bảo), phác thảo khung UI (`WBS-4.3`: `2,00h` của Phố) và thu thập câu hỏi thô Gold Set (`WBS-7.1`: `4,67h` của Phố) sang cuối Tuần 2 (`12–15/11`) khi 3 Dev còn trống lịch.
2. **San tải GĐ2 (`14/11–15/12`) & Triệt tiêu 3 SPOF:**
   - **An** (`+10,84h`) ghép cặp hỗ trợ **Bảo** (`WBS-3.5`: `6,00h`), **Hiếu** (`WBS-4.4`/`5.5`: `2,84h`), **Phố** (`WBS-5.6`: `2,00h`).
   - **Hòa** (`+6,17h`) ghép cặp hỗ trợ **Bảo** (`WBS-6.2` & `3.3`: `3,67h`) và **Phố** (`WBS-6.3`: `2,50h`).
   - **Hiếu** nhận `2,00h` `Pair Work` tại `WBS-5.3`/`5.4` (xóa `SPOF-01`) và giãn `4,50h` hiệu chỉnh cuối `WBS-5.5` + `1,00h` chạy thử của Bảo sang đầu GĐ3 (`14–16/12`); **Phố** giãn `1,50h` responsive `WBS-6.5` và **Bảo** giãn `1,00h` tích hợp ô nhập `WBS-6.2` sang đầu GĐ3 (`14–16/12`).
3. **San tải GĐ3 (`06/12–27/12`) cho Phố & Hòa:**
   - **Bảo** hỗ trợ **Phố** `1,50h` đo `MRR` (`WBS-7.4`) và hỗ trợ **Hòa** `1,50h` rà soát bàn giao (`WBS-8.5`) + hỗ trợ **Hiếu** `1,00h` test hồi quy (`WBS-8.1`); **An** hỗ trợ **Hòa** `2,50h` tổng hợp biểu đồ KPI vào báo cáo (`WBS-8.3`).

#### Bảng Nhật ký chi tiết các đợt điều chuyển và giãn tiến độ (Ngày cập nhật: `16/12/2026`)

| Gói WBS | Tên gói công việc | Nguyên nhân điều chỉnh | Kỹ thuật xử lý | Người nhận / phối hợp hỗ trợ | Giờ điều chuyển / Lịch mới | Ngày cập nhật |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| `WBS-2.1`, `2.3` | Khảo sát & Yêu cầu chức năng | BA quá tải GĐ1 (`204,89%`) | *Resource Smoothing* (`Pair Work`) | **Hiếu** (`3,00h`), **Bảo** (`3,00h`) hỗ trợ `An` | `6,00` giờ tại GĐ1 | `16/12/2026` |
| `WBS-2.4`, `2.5` | Phi chức năng & Phạm vi dữ liệu | BA quá tải tuần 2 | *Smoothing* + *Leveling* | **Phố** (`2,00h`), **Hiếu** (`2,00h`), **Bảo** (`2,00h`) hỗ trợ `An` | `6,00h` hỗ trợ; giãn `4,83h` sang `16–17/11` (GĐ2) | `16/12/2026` |
| `WBS-3.1`, `3.3`, `3.4`, `4.3`, `7.1` | Chuẩn bị tài liệu, Schema, UI & Gold Set thô | GĐ1 Dev rảnh; GĐ2–3 dồn tải | *Resource Leveling* (kéo sớm) | **Hiếu** (`4,33h`), **Bảo** (`5,33h`), **Phố** (`6,67h`) | Kéo sớm sang cuối Tuần 2 (`12–15/11`, GĐ1) | `16/12/2026` |
| `WBS-3.5` | Chuẩn hóa 44 sự cố (`8,83h`) | Bảo quá tải GĐ2 (`151,22%`) | *Resource Smoothing* (`Pair Work`) | **Nguyễn Thắng Đức An** hỗ trợ `Bảo` | `6,00` giờ tại GĐ2 | `16/12/2026` |
| `WBS-5.3` / `5.4` | Ngữ nghĩa & Xếp hạng (`13,67h`) | Rủi ro `SPOF-01` lõi Hybrid Retrieval | *Resource Smoothing* (`Pair Work`) | **Tạ Minh Hiếu** hỗ trợ `Bảo` | `2,00` giờ tại GĐ2 | `16/12/2026` |
| `WBS-4.4`, `5.5` | Đặc tả & Xây dựng Safety Gate | Hiếu quá tải GĐ2 (`127,78%`) & `SPOF-02` | *Smoothing* + *Leveling* | **An** (`2,84h` GĐ2), **Bảo** (`1,00h` GĐ3) hỗ trợ `Hiếu` | `3,84h` hỗ trợ; giãn `4,50h` của Hiếu sang `14–16/12` | `16/12/2026` |
| `WBS-5.6`, `6.2`, `6.3`, `6.5` | Trả lời, Ô nhập, Kết quả, Responsive | Bảo & Phố quá tải GĐ2; `SPOF-03` | *Smoothing* + *Leveling* | **Hòa** (`6,17h`), **An** (`2,00h`) hỗ trợ | `8,17h` hỗ trợ; giãn `2,50h` (`6.2`, `6.5`) sang `14–16/12` | `16/12/2026` |
| `WBS-7.4`, `8.1`, `8.3`, `8.5` | Đo MRR, Fix bug, Báo cáo & Bàn giao | Phố (`119,78%`) & Hòa (`111,11%`) quá tải GĐ3 | *Resource Smoothing* | **Bảo** (`4,00h`: `7.4`, `8.1`, `8.5`), **An** (`2,50h`: `8.3`) | `6,50` giờ tại GĐ3 | `16/12/2026` |

### 5.2. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

#### Bảng A: So sánh mức độ sử dụng nhân lực (`Utilization %`) toàn dự án

| Thành viên | Quỹ giờ khả dụng (`Available Hours`) | Trước điều chỉnh: Giờ giao (`E`) | Trước điều chỉnh: `Utilization %` | Sau điều chỉnh: Giờ thực hiện (`E'`) | Sau điều chỉnh: `Utilization %` | Giờ điều chỉnh ròng | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa (PM)** | 54,00 giờ | 42,18 giờ | 78,11% | **44,35 giờ** | **82,13%** | `+2,17` giờ | Tối ưu (`60%–85%`) |
| **Nguyễn Thắng Đức An (BA)** | 54,00 giờ | 42,65 giờ | 78,98% | **43,99 giờ** | **81,46%** | `+1,34` giờ | Tối ưu (`60%–85%`) |
| **Tạ Minh Hiếu (Dev/QA)** | 54,00 giờ | 43,67 giờ | 80,87% | **45,83 giờ** | **84,87%** | `+2,16` giờ | Tối ưu (`60%–85%`) |
| **Nguyễn Hữu Thái Bảo (Dev/QA)** | 54,00 giờ | 47,33 giờ | **87,65%** *(Cận biên)* | **45,66 giờ** | **84,56%** | `-1,67` giờ | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Phố (Dev/QA)** | 54,00 giờ | 44,50 giờ | 82,41% | **40,50 giờ** | **75,00%** | `-4,00` giờ | Tối ưu (`60%–85%`) |
| **TỔNG / TRUNG BÌNH** | **270,00 giờ** | **220,33 giờ** | **81,60%** | **220,33 giờ** | **81,60%** | **`0,00` giờ** | **Đạt chuẩn toàn diện** |

#### Bảng B: So sánh chỉ số cân bằng tải theo từng Giai đoạn (`Utilization %` từng Milestone)

| Chỉ tiêu đánh giá cân bằng tải | Trước điều chỉnh | Sau điều chỉnh | Mức cải thiện & Đánh giá |
| :--- | :---: | :---: | :--- |
| **Số điểm quá tải cục bộ (`Utilization > 100%`)** | **6 điểm quá tải**<br>*(GĐ1: An `204,89%`; GĐ2: Bảo `151,22%`, Hiếu `127,78%`, Phố `104,93%`; GĐ3: Phố `119,78%`, Hòa `111,11%`)* | **0 điểm quá tải**<br>*(100% thành viên ở mọi giai đoạn đều `<= 93,85%`)* | **Loại bỏ 100% điểm quá tải** trên toàn bộ đường găng dự án. |
| **Utilization cao nhất ở GĐ1 (`02/11–15/11`)** | `204,89%` (An: `27,66h`) | **`80,22%`** (An: `10,83h / 13,50h`) | Giảm `124,67` điểm % đỉnh tải nhờ huy động Hiếu, Bảo, Phố hỗ trợ & giãn 2 gói. |
| **Utilization cao nhất ở GĐ2 (`14/11–15/12`)** | `151,22%` (Bảo: `40,83h`) | **`88,26%`** (Hiếu: `23,83h`; Bảo: `84,56%`) | Giảm `62,96` điểm % đỉnh tải nhờ An và Hòa ghép cặp dữ liệu, giao diện & QA. |
| **Utilization cao nhất ở GĐ3 (`06/12–27/12`)** | `119,78%` (Phố: `16,17h`; Hòa: `111,11%`) | **`93,85%`** (Hiếu: `12,67h`; Phố: `85,19%`; Hòa: `81,48%`) | Giảm `25,93` điểm % tải đỉnh GĐ3, không ai vượt `100%`. |
| **Chênh lệch tải Max – Min toàn dự án** | `9,54` điểm % (`87,65% - 78,11%`) | **`9,87` điểm %** (`84,87% - 75,00%`) | Đạt chuẩn khuyến nghị **`<= 20` điểm %** (Tiêu chí `C10`) và đưa 5/5 thành viên về vùng **Tối ưu (`<= 85%`)**. |
| **Số điểm nghẽn đơn điểm (SPOF) chưa có Backup** | 3 SPOF (`5.2–5.4`, `5.5`, `5.6–5.7`) | **0 SPOF không kiểm soát** | Mọi module cốt lõi đều có thành viên Backup nắm rõ mã nguồn & quy trình. |

---

## 6. Kế Hoạch Đồng Bộ Hóa Lên GitHub Projects (Task 02)

Sau khi thống nhất kết quả ước lượng PERT (`02_bang_uoc_luong_pert_wbs.md` v2.0) và phương án cân bằng tải tại Mục 5, các thành viên cập nhật đồng bộ lên bảng **GitHub Projects** của nhóm (`https://github.com/users/hoakhanh1412/projects/3`) theo 4 nguyên tắc sau:

1. **Cập nhật trường `Estimate`:** Đối chiếu giá trị kỳ vọng $E = (O + 4M + P)/6$ của từng gói WBS Cấp 3 (`round(E)` về số nguyên giờ gần nhất; ví dụ `WBS-3.5` → `9`, `WBS-5.3` → `8`, `WBS-5.4` → `6`, `WBS-5.5` → `7`, `WBS-5.7` → `7`, `WBS-7.1` → `8`, `WBS-8.1` → `5`...); khoản dự phòng rủi ro `15%` = `33,05` giờ được quản lý tách riêng tập trung tại mốc theo dõi `WBS-1.3`.
2. **Cập nhật `Start Date` và `Target Date`:** Điều chỉnh ngày bắt đầu của `WBS-2.4` (`12/11` → `16/11/2026`), `WBS-2.5` (`13/11` → `17/11/2026`), kéo sớm phần chuẩn bị `WBS-3.1`, `3.4`, `4.3`, `7.1` sang `12–15/11` và giãn mốc hoàn tất `WBS-5.5`, `6.2`, `6.5` sang `14–16/12/2026`.
3. **Ghi nhận người hỗ trợ (`Backup` / `Pair Work`) & bình luận thay đổi trên Issue:** Bổ sung bình luận trên các Issue có điều chỉnh ghi rõ: *lý do điều chỉnh, giá trị `E` trước/sau, người hỗ trợ mới và ngày cập nhật*, đồng thời giữ nguyên `Assignee` chính thức là người giữ vai trò `R` trong RACI.
4. **Kiểm chứng đồng bộ 3 Views (`Table`, `Board`, `Roadmap`):** Rà soát lại biểu đồ thời gian trên View `Roadmap` để bảo đảm không có dải công việc nào bị chồng chéo gây quá tải `> 100%` cho bất kỳ thành viên nào đến mốc hoàn thành `27/12/2026`.