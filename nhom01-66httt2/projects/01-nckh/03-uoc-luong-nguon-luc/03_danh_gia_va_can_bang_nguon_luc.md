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
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md` (Kế hoạch triển khai từ `02/11/2026` đến `27/12/2026` — 08 tuần thực hiện, 42 Issues In-Scope)
  - `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md` (v3.0) & `05_du_toan_chi_phi_va_ha_tang.md` (v1.2) (Cơ cấu RBS 4 nhóm, Skill Matrix, `Available Hours = 360,00` giờ, tổng nỗ lực PERT `294,65` giờ và dự toán VNĐ)
- **Ngày cập nhật:** 21/12/2026 *(chuẩn hóa theo Hướng A: nâng quỹ giờ rảnh `12,00h/tuần`, đồng bộ PERT `294,65` giờ công v3.0 và tách dứt điểm ngày 3 giai đoạn không chồng chéo)*

---

## 2. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 2.1. Thông số năng lực cung ứng thực tế (Capacity) của 5 thành viên

Dựa trên khung thời gian thực hiện từ `02/11/2026` đến `27/12/2026` (**8 tuần**) của 5 thành viên nhóm `nhom01-66httt2` (đã trừ lịch học chính khóa và lịch ôn thi cuối kỳ tại Trường Đại học Thủy Lợi; mỗi thành viên cam kết **`12,00` giờ rảnh/tuần**, trung bình ~`1,7` giờ/ngày), quỹ giờ khả dụng thực tế (`Available Hours`) được xác định theo công thức chuẩn:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Số giờ rảnh/tuần} \times \text{Focus Factor}$$

Với hệ số hiệu suất thực tế $\text{Focus Factor} = 0,75$ (nằm trong dải chuẩn $0,70 - 0,80$ của học phần):

| STT | Họ và Tên | Vai trò dự án | Số tuần | Giờ rảnh / tuần | Focus Factor | Quỹ giờ khả dụng thực tế (`Available Hours`) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Phạm Thị Khánh Hòa** (`@hoakhanh1412`) | Nhóm trưởng / PM | 8 | 12,00 giờ | 0,75 | **72,00 giờ** |
| 2 | **Nguyễn Thắng Đức An** (`@Anduc2608`) | Business Analyst (BA) | 8 | 12,00 giờ | 0,75 | **72,00 giờ** |
| 3 | **Tạ Minh Hiếu** (`@Maiki3568`) | Dev / QA & Scope Control | 8 | 12,00 giờ | 0,75 | **72,00 giờ** |
| 4 | **Nguyễn Hữu Thái Bảo** (`@thaibao138`) | Dev / QA & Planning | 8 | 12,00 giờ | 0,75 | **72,00 giờ** |
| 5 | **Nguyễn Quang Phố** (`@quangpho09`) | Dev / QA | 8 | 12,00 giờ | 0,75 | **72,00 giờ** |
| | **TỔNG CỘNG TOÀN NHÓM** | **5 thành viên** | **8** | **60,00 giờ** | **0,75** | **360,00 giờ** |

### 2.2. Đối chiếu Nhu cầu (Demand) và Mức độ sử dụng nguồn lực (`Utilization %`) toàn dự án

Hệ số sử dụng nguồn lực được tính theo công thức:

$$\text{Utilization (\%)} = \left( \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \right) \times 100\%$$

Ngưỡng đánh giá chuẩn của bài thực hành:
- `< 60%`: **Dư tải** — Phân thêm công việc hỗ trợ nếu hợp lý.
- `60% – 85%`: **Tối ưu** — Giữ kế hoạch.
- `> 85% – 100%`: **Cận biên** — Theo dõi sát; không giao công việc phát sinh.
- `> 100%`: **Quá tải** — *Resource Leveling* hoặc *Resource Smoothing* bắt buộc.

Bảng dưới đây đối chiếu khối lượng ước lượng kỳ vọng PERT từ 42 gói công việc WBS Cấp 3 (**`294,65` giờ công kỳ vọng $E$**, nằm gọn trong vùng chuẩn thị trường IT Việt Nam cho đề tài AI/RAG sinh viên `280–550h`, chưa tính quỹ dự phòng rủi ro tách riêng $15\% = 44,20$ giờ công):

| Thành viên | Số gói WBS (`R`) | Tổng giờ ước lượng $E$ (Demand) | Quỹ giờ khả dụng (Capacity) | `Utilization (%)` | Phân loại trạng thái | Nhận xét kỹ thuật |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** | 8 | 55,67 giờ | 72,00 giờ | **77,32%** | Tối ưu (`60%–85%`) | Quản lý (`1.1–1.4`), kiến trúc (`4.1`), UI (`6.1`), báo cáo NCKH (`8.3`: `14,67h`) và bàn giao (`8.5`). |
| **Nguyễn Thắng Đức An** | 8 | 49,32 giờ | 72,00 giờ | **68,50%** | Tối ưu (`60%–85%`) | Tập trung mạnh ở GĐ1 (`2.1–2.5`), thiết kế luồng (`4.2`), phân tích thực nghiệm (`7.6`) và tài liệu kỹ thuật (`8.2`). |
| **Tạ Minh Hiếu** | 8 | 60,17 giờ | 72,00 giờ | **83,57%** | Tối ưu (`60%–85%`) | Chịu trách nhiệm cốt lõi dữ liệu (`3.1`, `3.2`, `3.6`), Safety Gate (`4.4`, `5.5`, `7.5`) và sửa lỗi (`8.1`). |
| **Nguyễn Hữu Thái Bảo** | 9 | 66,83 giờ | 72,00 giờ | **92,82%** | **Cận biên (`> 85%–100%`)** | Chịu tải cao ở chuẩn hóa 44 sự cố (`3.5`: `14,67h`) và lõi Hybrid Retrieval (`5.2–5.4`: `26,34h`) — cần hỗ trợ san tải. |
| **Nguyễn Quang Phố** | 9 | 62,66 giờ | 72,00 giờ | **87,03%** | **Cận biên (`> 85%–100%`)** | Phụ trách UI (`4.3`, `6.3–6.5`), tích hợp (`5.6–5.7`: `16,83h`), Gold Set (`7.1`: `12,50h`), MRR (`7.4`) và bảo vệ (`8.4`). |
| **TOÀN DỰ ÁN** | **42** | **294,65 giờ** | **360,00 giờ** | **81,85%** | **Tối ưu** | Chênh lệch tải Max – Min trước cân bằng là **$24,32$ điểm %** ($92,82\% - 68,50\%$); còn dư **$65,35$ giờ**, đủ hấp thụ quỹ dự phòng rủi ro ($44,20$ giờ, dư an toàn $21,15$ giờ). |

### 2.3. Phân tích tải theo từng Giai đoạn / Milestone (Không chồng chéo thời gian — Phát hiện quá tải cục bộ)

Ba giai đoạn được chia **nối tiếp, không chồng chéo ngày** trong đúng **8 tuần** (`02/11/2026` – `27/12/2026`):
- **GĐ1:** Tuần 1–2 (`02/11 – 15/11/2026`, `2` tuần) → Capacity mỗi người = $2 \times 12,00 \times 0,75 =$ **`18,00` giờ**.
- **GĐ2:** Tuần 3–6 (`16/11 – 13/12/2026`, `4` tuần) → Capacity mỗi người = $4 \times 12,00 \times 0,75 =$ **`36,00` giờ**.
- **GĐ3:** Tuần 7–8 (`14/12 – 27/12/2026`, `2` tuần) → Capacity mỗi người = $2 \times 12,00 \times 0,75 =$ **`18,00` giờ**.

| Giai đoạn / Milestone | Thời gian (không chồng chéo) | Capacity mỗi người | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Điểm nghẽn tải cục bộ phát hiện |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **GĐ1: `1.0` (`1.1–1.2`) & `2.0`** *(Khởi động & Khảo sát)* | Tuần 1–2 (`02/11–15/11`) | `18,00h` | `10,50h` (`58,33%`) | **`30,16h` (`167,56%`)** | `0,00h` (`0,00%`) | `0,00h` (`0,00%`) | `0,00h` (`0,00%`) | **An quá tải nặng (`167,56%`)** do gánh toàn bộ 5 gói `WBS-2.1` đến `WBS-2.5` trong 2 tuần đầu, trong khi 3 Dev đang trống lịch (`0,00%`). |
| **GĐ2: `1.3`, `3.0`, `4.0`, `5.0`, `6.0`** *(Dữ liệu, Thiết kế & Xây dựng)* | Tuần 3–6 (`16/11–13/12`) | `36,00h` | `21,16h` (`58,78%`) | `6,50h` (`18,06%`) | **`46,17h` (`128,25%`)** | **`57,33h` (`159,25%`)** | **`38,33h` (`106,47%`)** | **Bảo (`159,25%`), Hiếu (`128,25%`) và Phố (`106,47%`) quá tải (`> 100%`)** tại tuần 3–6, trong khi An (`18,06%`) và Hòa (`58,78%`) dư tải. |
| **GĐ3: `1.4`, `7.0` & `8.0`** *(Kiểm thử, Thực nghiệm & Bàn giao)* | Tuần 7–8 (`14/12–27/12`) | `18,00h` | **`24,01h` (`133,39%`)** | `12,66h` (`70,33%`) | `14,00h` (`77,78%`) | `9,50h` (`52,78%`) | **`24,33h` (`135,17%`)** | **Phố (`135,17%`) và Hòa (`133,39%`) quá tải (`> 100%`)** do dồn Gold Set (`7.1`), bảo vệ (`8.4`), báo cáo (`8.3`) và bàn giao (`8.5`). |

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

1. **Khoảng trống kỹ năng (Skill Gap — tổng `12,00` giờ đào tạo/chuẩn bị đã trích vào PERT ở `08` gói liên quan):**
   - **GAP-01 — Kiến thức miền vận hành robot công nghiệp DENSO (`WBS-2.1`, `3.1`, `3.2`, `3.5`):** Do ràng buộc bảo mật NDA và giới hạn tiếp cận dây chuyền sản xuất thực tế, cả 5 thành viên chưa từng vận hành trực tiếp robot công nghiệp dòng VS, HS, HM, VP, XR và bộ điều khiển RC7/RC7M/RC8/RC8A. *Khắc phục:* Trích `4,00` giờ nghiên cứu tài liệu DENSO Robotics công khai đầu kỳ và ghép cặp `Pair Work` **An (`BA`) ↔ Hiếu (`Dev/QA`) ↔ Bảo (`Dev/QA`)**.
   - **GAP-02 — Tinh chỉnh thuật toán lai & ngưỡng xếp hạng ngữ nghĩa (`WBS-5.3`, `5.4`):** Chỉ có **Bảo** đạt mức `4` ở kỹ năng Python/ML (`Hiếu` và `Phố` mức `3`). *Khắc phục:* Trích `3,00` giờ chia sẻ khung code mẫu và ghép cặp `Pair Work` **Bảo ↔ Hiếu & Phố**.
   - **GAP-03 — Biên tập báo cáo khoa học NCKH cho khối Dev (`WBS-8.3`, `8.4`, `8.5`):** Bảo và Phố mạnh về triển khai kỹ thuật nhưng hạn chế ở chuẩn hóa cấu trúc tài liệu phân tích (`BA/Tài liệu` mức `2`). *Khắc phục:* Trích `1,00` giờ thống nhất template và ghép cặp **Hòa (`PM`) & An (`BA`) ↔ Bảo & Phố**.

2. **Điểm nghẽn đơn điểm (Single Point of Failure — SPOF):**
   - **SPOF-01 — Lõi truy xuất lai (`WBS-5.2`, `5.3`, `5.4`):** Tập trung vào **Nguyễn Hữu Thái Bảo**. *Backup:* **Tạ Minh Hiếu** và **Nguyễn Quang Phố** tham gia review code chéo (`Pair Work` `3,00` giờ tại `WBS-5.3`).
   - **SPOF-02 — Kiến trúc và thực thi Cổng an toàn (`WBS-4.4`, `5.5`, `7.5`):** Tập trung vào **Tạ Minh Hiếu** để bảo đảm khóa cứng Ranh giới đỏ số 3 & số 4 (`Zero Hallucination`, lọc `da_duyet`). *Backup:* **Nguyễn Quang Phố** và **Nguyễn Thắng Đức An** kiểm thử chéo `2,00` giờ trên Gold Set 100 câu.
   - **SPOF-03 — Tích hợp End-to-End và Giao diện hiển thị (`WBS-5.6`, `5.7`, `6.3`, `6.4`, `6.5`):** Tập trung vào **Nguyễn Quang Phố**. *Backup:* **Phạm Thị Khánh Hòa** hỗ trợ đồng bộ trang chính/giao diện và **Nguyễn Thắng Đức An** rà soát câu trả lời bám nguồn (`5.6`).

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (Đối Chiếu 5 Tiêu Chí Mục 10.4)

### 4.1. Dataset có nguồn tải hợp pháp và giấy phép phù hợp không?
- **Kết luận:** **Có — Hoàn toàn hợp pháp và tuân thủ nghiêm NDA.**
- **Minh chứng đối chiếu:** Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.2), toàn bộ **44 bản ghi sự cố** trong `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` (13 nhóm thiết bị, hợp lệ `ban-ghi-loi.schema.json` 16 trường, 100% trạng thái `da_duyet`) được tổng hợp từ tài liệu kỹ thuật công khai **DENSO Robotics Knowledge Base**. Tập **Phân hệ 3 Aftermarket** đã được tách biệt hoàn toàn và bác bỏ tại `CR-002` / `[CR-01]` `#36`.

### 4.2. Số bản ghi đã gán nhãn có phù hợp với thời gian thực hiện không?
- **Kết luận:** **Hoàn toàn phù hợp với quỹ giờ `360,00` giờ của nhóm.**
- **Minh chứng đối chiếu:** Theo `02_bang_uoc_luong_pert_wbs.md` (v3.0), nhóm phân bổ **`50,17` giờ công PERT** cho toàn bộ nhóm `WBS-3.0` *(Thu thập, trích xuất, làm sạch, thiết kế schema, chuẩn hóa 44 sự cố và kiểm duyệt dữ liệu)* và **`12,50` giờ công PERT** cho `WBS-7.1` *(Xây dựng & gán nhãn Gold Set 100 câu gồm 84 nghiệp vụ + 16 bẫy)*. Tổng nỗ lực xử lý & gán nhãn dữ liệu là `62,67` giờ (**`21,27%`** tổng nỗ lực `294,65` giờ), rất sát thực tế công việc trích xuất/chuẩn hóa ~`704` trường dữ liệu và gán nhãn `100` câu hỏi.

### 4.3. GPU / VRAM / RAM có đủ cho huấn luyện và thử nghiệm không?
- **Kết luận:** **Đủ để thực nghiệm và chạy ổn định trên máy tính cá nhân của 5 thành viên.**
- **Minh chứng đối chiếu:** Quy mô kho tri thức gọn nhẹ (**44 bản ghi** < `5 MB`, **100 câu Gold Set** < `2 MB`). Kiến trúc truy xuất lai `BM25/TF-IDF` + `Semantic Embedding/Reranking` nhẹ trên `Python ≥ 3.10` tiêu tốn dưới `2 GB RAM`, chạy mượt trên CPU 05 laptop cá nhân (RAM `8–16 GB`).

### 4.4. API / Hosting có nằm trong ngân sách không?
- **Kết luận:** **Nằm trọn trong ngân sách (`0 VNĐ` chi phí nền tảng; thực chi sinh viên tối đa `575.000 VNĐ/nhóm`).**
- **Minh chứng đối chiếu:** 100% phần mềm (`Python`, `VS Code`, `Git/GitHub Public`), Demo Web (`https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`) đều dùng gói miễn phí (`0 VNĐ`). Tổng ngân sách quy đổi `BAC = 36.315.160 VNĐ` (gồm `30.578.400 VNĐ` nhân công quy đổi giả định cho `294,65h` + `1.000.000 VNĐ` phi nhân sự + `4.736.760 VNĐ` Quỹ dự phòng rủi ro `15%`), trong khi khoản thực chi tiền mặt tối đa của cả nhóm chỉ là `575.000 VNĐ` (`~115.000 VNĐ/thành viên`).

### 4.5. Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?
- **Kết luận:** **Có — Đã chuẩn bị sẵn 3 phương án dự phòng miễn phí (`0 VNĐ`).**
- **Minh chứng đối chiếu:**
  - **Compute / GPU:** Hết quota Colab/Kaggle Free (`20h/tháng`) → chạy **100% cục bộ trên CPU laptop** với `BM25/TF-IDF` + vector embedding lưu sẵn.
  - **API AI / LLM:** Hết hạn mức miễn phí → khóa cứng chế độ **trích xuất trực tiếp bám nguồn JSON đã duyệt** (giữ 100% Zero Hallucination tại $T_1 = 0,85$).
  - **Hosting Web Demo:** `qoder.website` bảo trì/lỗi → chuyển sang **`localhost`** hoặc **GitHub Pages / Streamlit Community Cloud** (`0 VNĐ`).

---

## 5. Phương Án Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

### 5.1. Giải pháp điều chỉnh chi tiết & Nhật ký thay đổi

Để loại bỏ toàn bộ 6 điểm quá tải cục bộ (`> 100%`) ở GĐ1 (`An: 167,56%`), GĐ2 (`Bảo: 159,25%`, `Hiếu: 128,25%`, `Phố: 106,47%`), GĐ3 (`Phố: 135,17%`, `Hòa: 133,39%`), đồng thời hạ **Bảo** (`92,82%`) và **Phố** (`87,03%`) từ mức Cận biên về vùng **Tối ưu (`<= 85%`)** mà **giữ nguyên tổng khối lượng `294,65` giờ công PERT**, **giữ nguyên hạn chót `27/12/2026`** và **không thay đổi Acceptance Criteria hay Out-of-Scope**:

#### Bảng Nhật ký chi tiết các đợt điều chuyển và kéo sớm/giãn tiến độ (Ngày cập nhật: `21/12/2026`)

| Đợt | Gói WBS | Kỹ thuật xử lý | Từ (Người / GĐ) | Sang (Người / GĐ) | Số giờ | Nội dung điều phối |
| :-: | :---: | :--- | :---: | :---: | ---: | :--- |
| 1 | `WBS-2.1` | *Resource Smoothing* (`Pair Work`) | An (`GĐ1`) | Hiếu (`GĐ1`) | `5,00h` | Hiếu hỗ trợ An khảo sát tài liệu DENSO mở |
| 2 | `WBS-2.3` | *Resource Smoothing* (`Pair Work`) | An (`GĐ1`) | Bảo (`GĐ1`) | `5,00h` | Bảo hỗ trợ An đặc tả yêu cầu chức năng |
| 3 | `WBS-2.4` | *Resource Smoothing* (`Pair Work`) | An (`GĐ1`) | Phố (`GĐ1`) | `3,00h` | Phố hỗ trợ An đặc tả yêu cầu responsive |
| 4 | `WBS-2.5` | *Resource Smoothing* (`Pair Work`) | An (`GĐ1`) | Hiếu (`GĐ1`) | `2,50h` | Hiếu hỗ trợ An khóa phạm vi dữ liệu NDA |
| 5 | `WBS-2.5` | *Resource Smoothing* (`Pair Work`) | An (`GĐ1`) | Bảo (`GĐ1`) | `2,50h` | Bảo hỗ trợ An phân tách 3 phân hệ |
| 6 | `WBS-3.1` | *Resource Leveling* (kéo sớm) | Hiếu (`GĐ2`) | Hiếu (`GĐ1`) | `6,00h` | Kéo sớm thu thập tài liệu mở sang Tuần 2 (`GĐ1`) |
| 7 | `WBS-3.4`, `3.3` | *Resource Leveling* (kéo sớm) | Bảo (`GĐ2`) | Bảo (`GĐ1`) | `6,50h` | Kéo sớm Schema & làm sạch sơ bộ sang Tuần 2 (`GĐ1`) |
| 8 | `WBS-7.1` | *Resource Leveling* (kéo sớm) | Phố (`GĐ3`) | Phố (`GĐ1`) | `7,00h` | Kéo sớm thu thập câu hỏi thô Gold Set sang Tuần 2 (`GĐ1`) |
| 9 | `WBS-4.3` | *Resource Leveling* (kéo sớm) | Phố (`GĐ2`) | Phố (`GĐ1`) | `4,00h` | Kéo sớm phác thảo khung UI sang Tuần 2 (`GĐ1`) |
| 10 | `WBS-3.5` | *Resource Smoothing* (`Pair Work`) | Bảo (`GĐ2`) | An (`GĐ2`) | `10,00h` | An ghép cặp hỗ trợ Bảo chuẩn hóa 44 sự cố (`704` trường) |
| 11 | `WBS-6.2` | *Resource Smoothing* | Bảo (`GĐ2`) | Hòa (`GĐ2`) | `4,33h` | Hòa hỗ trợ Bảo tích hợp ô nhập UI kết nối trang chính |
| 12 | `WBS-5.3` | *Resource Smoothing* (`Pair Work`) | Bảo (`GĐ2`) | Hiếu (`GĐ2`) | `3,00h` | Hiếu ghép cặp module embedding (**xóa `SPOF-01`**) |
| 13 | `WBS-5.4` | *Resource Leveling* (giãn nhẹ) | Bảo (`GĐ2`) | Bảo (`GĐ3`) | `3,50h` | Giãn tinh chỉnh cuối Hybrid Reranking sang đầu Tuần 7 (`GĐ3`) |
| 14 | `WBS-4.4` | *Resource Smoothing* (`Pair Work`) | Hiếu (`GĐ2`) | An (`GĐ2`) | `4,50h` | An hỗ trợ Hiếu đặc tả Safety Gate & NDA (**xóa `SPOF-02`**) |
| 15 | `WBS-5.5` | *Resource Smoothing* (`Pair Work`) | Hiếu (`GĐ2`) | An (`GĐ2`) | `4,50h` | An hỗ trợ Hiếu rà soát điều kiện `an_toan` & `da_duyet` |
| 16 | `WBS-3.6` | *Resource Smoothing* | Hiếu (`GĐ2`) | Hòa (`GĐ2`) | `3,50h` | Hòa hỗ trợ Hiếu duyệt trạng thái `da_duyet` 44 sự cố |
| 17 | `WBS-5.6` | *Resource Smoothing* (`Pair Work`) | Phố (`GĐ2`) | An (`GĐ2`) | `4,00h` | An hỗ trợ Phố kiểm tra câu trả lời bám nguồn (**xóa `SPOF-03`**) |
| 18 | `WBS-8.3` | *Resource Smoothing* | Hòa (`GĐ3`) | An (`GĐ3`) | `4,00h` | An hỗ trợ Hòa biên tập báo cáo NCKH |
| 19 | `WBS-8.5` | *Resource Smoothing* | Hòa (`GĐ3`) | Bảo (`GĐ3`) | `3,00h` | Bảo hỗ trợ Hòa rà soát hồ sơ & mã nguồn bàn giao |
| 20 | `WBS-8.4` | *Resource Smoothing* | Phố (`GĐ3`) | Hòa (`GĐ3`) | `1,50h` | Hòa hỗ trợ Phố rà soát slide & kịch bản bảo vệ |
| 21 | `WBS-7.4` | *Resource Smoothing* | Phố (`GĐ3`) | Hiếu (`GĐ3`) | `1,50h` | Hiếu hỗ trợ Phố đo lường `MRR` trên 100 câu Gold Set |
| 22 | `WBS-7.1` | *Resource Smoothing* | Phố (`GĐ3`) | An (`GĐ3`) | `0,50h` | An hỗ trợ Phố rà soát 16 câu bẫy ngoài phạm vi |
| 23 | `WBS-8.3` | *Resource Leveling* (kéo sớm) | Hòa (`GĐ3`) | Hòa (`GĐ2`) | `2,00h` | Kéo sớm dàn ý & chương 1–2 báo cáo sang cuối Tuần 6 (`GĐ2`) |

### 5.2. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

#### Bảng A: So sánh mức độ sử dụng nhân lực (`Utilization %`) toàn dự án

| Thành viên | Quỹ giờ khả dụng (`Available Hours`) | Trước điều chỉnh: Giờ giao (`E`) | Trước điều chỉnh: `Utilization %` | Sau điều chỉnh: Giờ thực hiện (`E'`) | Sau điều chỉnh: `Utilization %` | Giờ điều chỉnh ròng | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa (PM)** | 72,00 giờ | 55,67 giờ | 77,32% | **58,00 giờ** | **80,56%** | `+2,33` giờ | **Tối ưu (`60%–85%`)** |
| **Nguyễn Thắng Đức An (BA)** | 72,00 giờ | 49,32 giờ | 68,50% | **58,82 giờ** | **81,69%** | `+9,50` giờ | **Tối ưu (`60%–85%`)** |
| **Tạ Minh Hiếu (Dev/QA)** | 72,00 giờ | 60,17 giờ | 83,57% | **59,67 giờ** | **82,88%** | `-0,50` giờ | **Tối ưu (`60%–85%`)** |
| **Nguyễn Hữu Thái Bảo (Dev/QA)** | 72,00 giờ | 66,83 giờ | **92,82%** *(Cận biên)* | **60,00 giờ** | **83,33%** | `-6,83` giờ | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Phố (Dev/QA)** | 72,00 giờ | 62,66 giờ | **87,03%** *(Cận biên)* | **58,16 giờ** | **80,78%** | `-4,50` giờ | **Tối ưu (`60%–85%`)** |
| **TỔNG / TRUNG BÌNH** | **360,00 giờ** | **294,65 giờ** | **81,85%** | **294,65 giờ** | **81,85%** | **`0,00` giờ** | **Đạt chuẩn toàn diện** |

#### Bảng B: Chi tiết tải SAU CÂN BẰNG theo từng Giai đoạn không chồng chéo (`0/15` ô vượt `100%`)

| Thành viên | `GĐ1` (`02/11–15/11`, Cap `18,00h`) | `GĐ2` (`16/11–13/12`, Cap `36,00h`) | `GĐ3` (`14/12–27/12`, Cap `18,00h`) | Tổng cả dự án (`Cap 72,00h`) |
| :--- | :---: | :---: | :---: | :---: |
| **Phạm Thị Khánh Hòa (PM)** | `10,50h` (`58,33%`) | `30,99h` (`86,08%`) | `16,51h` (`91,72%`) | **`58,00h` (`80,56%`)** |
| **Nguyễn Thắng Đức An (BA)** | `12,16h` (`67,56%`) | `29,50h` (`81,94%`) | `17,16h` (`95,33%`) | **`58,82h` (`81,69%`)** |
| **Tạ Minh Hiếu (Dev/QA)** | `13,50h` (`75,00%`) | `30,67h` (`85,19%`) | `15,50h` (`86,11%`) | **`59,67h` (`82,88%`)** |
| **Nguyễn Hữu Thái Bảo (Dev/QA)** | `14,00h` (`77,78%`) | `30,00h` (`83,33%`) | `16,00h` (`88,89%`) | **`60,00h` (`83,33%`)** |
| **Nguyễn Quang Phố (Dev/QA)** | `14,00h` (`77,78%`) | `30,33h` (`84,25%`) | `13,83h` (`76,83%`) | **`58,16h` (`80,78%`)** |

#### Bảng C: Tổng hợp chỉ số cải thiện Trước và Sau cân bằng tải

| Chỉ tiêu đánh giá cân bằng tải | Trước điều chỉnh | Sau điều chỉnh | Mức cải thiện & Đánh giá |
| :--- | :---: | :---: | :--- |
| **Số điểm quá tải cục bộ (`Utilization > 100%`)** | **6 điểm quá tải** (`GĐ1`: An `167,56%`; `GĐ2`: Bảo `159,25%`, Hiếu `128,25%`, Phố `106,47%`; `GĐ3`: Phố `135,17%`, Hòa `133,39%`) | **0 điểm quá tải** (`0/15` ô vượt `100%`; cao nhất `95,33%`) | **Loại bỏ 100% điểm quá tải** trên toàn bộ dự án. |
| **Utilization cao nhất ở GĐ1 (`02/11–15/11`)** | `167,56%` (An: `30,16h`) | **`77,78%`** (Bảo & Phố: `14,00h / 18,00h`) | Giảm `89,78` điểm % đỉnh tải nhờ `Pair Work` & kéo sớm chuẩn bị. |
| **Utilization cao nhất ở GĐ2 (`16/11–13/12`)** | `159,25%` (Bảo: `57,33h`) | **`86,08%`** (Hòa: `30,99h / 36,00h`) | Giảm `73,17` điểm % đỉnh tải nhờ An & Hòa ghép cặp dữ liệu/UI/Safety Gate. |
| **Utilization cao nhất ở GĐ3 (`14/12–27/12`)** | `135,17%` (Phố: `24,33h`) | **`95,33%`** (An: `17,16h / 18,00h`) | Giảm `39,84` điểm % tải đỉnh GĐ3, không ai vượt `100%`. |
| **Chênh lệch tải Max – Min toàn dự án** | `24,32` điểm % (`92,82% - 68,50%`) | **`2,77` điểm %** (`83,33% - 80,56%`) | Đạt cực tốt (chuẩn **`<= 20` điểm %**, 5/5 thành viên đều ở vùng **Tối ưu `80%–84%`**). |
| **Số điểm nghẽn đơn điểm (SPOF) chưa có Backup** | 3 SPOF (`5.2–5.4`, `5.5`, `5.6–5.7`) | **0 SPOF không kiểm soát** | Mọi module cốt lõi đều có thành viên Backup nắm rõ mã nguồn & quy trình. |

---

## 6. Kế Hoạch Đồng Bộ Hóa Lên GitHub Projects (Task 02)

Sau khi thống nhất kết quả ước lượng PERT (`02_bang_uoc_luong_pert_wbs.md` v3.0 — `294,65` giờ công) và phương án cân bằng tải tại Mục 5, các thành viên cập nhật đồng bộ lên bảng **GitHub Projects** (`https://github.com/users/hoakhanh1412/projects/3`) theo 4 nguyên tắc sau:

1. **Cập nhật trường `Estimate`:** Đối chiếu giá trị kỳ vọng $E = (O + 4M + P)/6$ của từng gói WBS Cấp 3 (`round(E)` về số nguyên giờ gần nhất, tổng làm tròn kiểm soát = `295` giờ; ví dụ `WBS-3.5` → `15`, `WBS-5.3` → `12`, `WBS-5.7` → `11`, `WBS-7.1` → `13`, `WBS-8.3` → `15`...); khoản dự phòng rủi ro `15%` = `44,20` giờ được quản lý tách riêng tại mốc theo dõi `WBS-1.3`.
2. **Cập nhật `Start Date` và `Target Date`:** Điều chỉnh ngày theo 3 giai đoạn không chồng chéo (`GĐ1: 02/11–15/11`, `GĐ2: 16/11–13/12`, `GĐ3: 14/12–27/12`), ghi chú các phần việc kéo sớm (`WBS-3.1`, `3.3/3.4`, `4.3`, `7.1` thô, dàn ý `8.3`) và giãn nhẹ (`WBS-5.4`).
3. **Ghi nhận người hỗ trợ (`Backup` / `Pair Work`) & bình luận thay đổi trên Issue:** Giữ nguyên `Assignee` chính thức là người giữ vai trò `R` trong RACI, bổ sung bình luận ghi rõ giờ hỗ trợ theo Bảng Nhật ký Mục 5.1.
4. **Kiểm chứng đồng bộ 3 Views (`Table`, `Board`, `Roadmap`):** Rà soát View `Roadmap` bảo đảm hoàn thành đúng hạn `27/12/2026` và không còn bất kỳ ai vượt `100%` tải.
