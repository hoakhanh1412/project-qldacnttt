# ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN NCKH (RESOURCE ASSESSMENT & LEVELING)

## 1. Thông Tin Chung & Cơ Sở Đối Chiếu

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thành viên phụ trách chính:** Nguyễn Thắng Đức An (MSV: `2451160740` — Vai trò: Business Analyst / BA)
- **Tài liệu đầu vào đối chiếu:**  
  - `01_tong_quan_va_muc_tieu.md` & `02_tuyen_bo_pham_vi.md` (Ràng buộc nhân lực 5 thành viên, công nghệ, an toàn Zero Hallucination, bảo mật NDA và danh sách 9 hạng mục Out-of-Scope)
  - `03_wbs_phan_ra_cong_viec.md` & `04_raci_va_kiem_soat_pham_vi.md` (8 hạng mục WBS Cấp 2, 42 gói công việc WBS Cấp 3 và phân công vai trò `R / A / C / I`)
  - `02_bang_anh_xa_wbs_issues.md` (Kế hoạch triển khai từ `02/11/2026` đến `27/12/2026` — 8 tuần thực hiện, tổng khối lượng cơ sở `202` giờ công cho 42 Issues)
  - `01_co_cau_va_nang_luc_nguon_luc.md` & `02_bang_uoc_luong_pert_wbs.md` (Cơ cấu RBS, Skill Matrix, Available Hours và bảng ước lượng 3 điểm PERT)

---

## 2. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 2.1. Thông số năng lực cung ứng thực tế (Capacity) của 5 thành viên

Dựa trên khung thời gian thực hiện từ `02/11/2026` đến `27/12/2026` (**8 tuần**) của 5 thành viên nhóm `nhom01-66httt2` (đã trừ lịch học chính khóa và lịch ôn thi cuối kỳ tại Trường Đại học Thủy Lợi), quỹ giờ khả dụng thực tế (`Available Hours`) được xác định theo công thức chuẩn:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Số giờ rảnh/tuần} \times \text{Focus Factor}$$

Với hệ số hiệu suất thực tế $\text{Focus Factor} = 0,75$ (nằm trong dải chuẩn $0,70 - 0,80$ của học phần):

| STT | Họ và Tên | Vai trò dự án | Số tuần | Giờ rảnh / tuần | Focus Factor | Quỹ giờ khả dụng thực tế (`Available Hours`) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Phạm Thị Khánh Hòa** | Nhóm trưởng / PM | 8 | 9,0 giờ | 0,75 | **54,0 giờ** |
| 2 | **Nguyễn Thắng Đức An** | Business Analyst (BA) | 8 | 9,0 giờ | 0,75 | **54,0 giờ** |
| 3 | **Tạ Minh Hiếu** | Dev / QA & Scope Control | 8 | 9,0 giờ | 0,75 | **54,0 giờ** |
| 4 | **Nguyễn Hữu Thái Bảo** | Dev / QA & Planning | 8 | 9,0 giờ | 0,75 | **54,0 giờ** |
| 5 | **Nguyễn Quang Phố** | Dev / QA | 8 | 9,0 giờ | 0,75 | **54,0 giờ** |
| | **TỔNG CỘNG TOÀN NHÓM** | **5 thành viên** | **8** | **45,0 giờ** | **0,75** | **270,0 giờ** |

### 2.2. Đối chiếu Nhu cầu (Demand) và Mức độ sử dụng nguồn lực (`Utilization %`) toàn dự án

Hệ số sử dụng nguồn lực được tính theo công thức:

$$\text{Utilization (\%)} = \left( \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \right) \times 100\%$$

Bảng dưới đây đối chiếu khối lượng ước lượng cơ sở từ 42 gói công việc WBS Cấp 3 (`202` giờ công kỳ vọng $E$, chưa tính quỹ dự phòng rủi ro $15\% \approx 30,3$ giờ công):

| Thành viên | Số gói WBS (`R`) | Tổng giờ ước lượng $E$ (Demand) | Quỹ giờ khả dụng (Capacity) | `Utilization (%)` | Phân loại trạng thái | Nhận xét kỹ thuật |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** | 8 | 40,0 giờ | 54,0 giờ | **74,1%** | Tối ưu / An toàn (`60%–85%`) | Cân bằng tốt giữa quản lý (`1.1–1.4`), kiến trúc (`4.1`), UI (`6.1`) và báo cáo (`8.3`, `8.5`). |
| **Nguyễn Thắng Đức An** | 8 | 40,0 giờ | 54,0 giờ | **74,1%** | Tối ưu / An toàn (`60%–85%`) | Tập trung mạnh ở GĐ1 (`2.1–2.5`), thiết kế luồng (`4.2`), phân tích thực nghiệm (`7.6`) và tài liệu kỹ thuật (`8.2`). |
| **Tạ Minh Hiếu** | 8 | 40,0 giờ | 54,0 giờ | **74,1%** | Tối ưu / An toàn (`60%–85%`) | Chịu trách nhiệm cốt lõi ở dữ liệu (`3.1`, `3.2`, `3.6`), Safety Gate (`4.4`, `5.5`, `7.5`) và sửa lỗi (`8.1`). |
| **Nguyễn Hữu Thái Bảo** | 9 | 41,0 giờ | 54,0 giờ | **75,9%** | Tối ưu / An toàn (`60%–85%`) | Phụ trách chuỗi xử lý dữ liệu (`3.3–3.5`), lõi tìm kiếm (`5.2–5.4`), nhập liệu UI (`6.2`) và đo Recall@k (`7.2–7.3`). |
| **Nguyễn Quang Phố** | 9 | 41,0 giờ | 54,0 giờ | **75,9%** | Tối ưu / An toàn (`60%–85%`) | Phụ trách thiết kế UI (`4.3`), tích hợp backend/UI (`5.6–5.7`, `6.3–6.5`), Gold Set (`7.1`), MRR (`7.4`) và bảo vệ (`8.4`). |
| **TOÀN DỰ ÁN** | **42** | **202,0 giờ** | **270,0 giờ** | **74,8%** | **Tối ưu / An toàn** | Chênh lệch tải Max – Min toàn dự án chỉ là **$1,8\%$** ($75,9\% - 74,1\%$), còn dư **$68,0$ giờ** đủ hấp thụ quỹ dự phòng rủi ro ($30,3$ giờ). |

### 2.3. Phân tích tải theo từng Giai đoạn / Milestone (Phát hiện quá tải cục bộ trước điều chỉnh)

Mặc dù tổng tải toàn dự án ở mức tối ưu (`74,8%`), việc phân rã theo 3 giai đoạn lớn (8 Milestones) cho thấy sự dồn tải cục bộ ở một số tuần cao điểm:

| Giai đoạn / Milestone | Thời gian | Capacity mỗi người (giờ) | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Điểm nghẽn tải cục bộ phát hiện |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **GĐ1: `1.0` & `2.0`** *(Khởi động & Khảo sát)* | Tuần 1–2 (`02/11–15/11`) | 13,5h | 10h (`74,1%`) | **26h (`192,6%`)** | 0h (`0%`) | 0h (`0%`) | 0h (`0%`) | **An quá tải nặng (`192,6%`)** do gánh toàn bộ 5 gói `WBS-2.1` đến `WBS-2.5` trong 2 tuần đầu, trong khi Hiếu, Bảo, Phố chưa có gói `R` chính thức. |
| **GĐ2: `3.0`, `4.0`, `5.0`, `6.0`** *(Dữ liệu, Thiết kế & Xây dựng)* | Tuần 3–6 (`14/11–15/12`) | 27,0h | 16h (`59,3%`) | 6h (`22,2%`) | 28h (`103,7%`) | **35h (`129,6%`)** | **29h (`107,4%`)** | **Bảo (`129,6%`), Phố (`107,4%`) và Hiếu (`103,7%`) vượt ngưỡng `100%`** tại tuần 5–6 do chồng chéo phát triển Backend (`5.1–5.7`) và Frontend (`6.2–6.5`). |
| **GĐ3: `7.0` & `8.0`** *(Kiểm thử, Thực nghiệm & Bàn giao)* | Tuần 6–8 (`06/12–27/12`) | 13,5h | 14h (`103,7%`) | 8h (`59,3%`) | 12h (`88,9%`) | 6h (`44,4%`) | 12h (`88,9%`) | **Hòa cận biên cao (`103,7%`)** ở tuần cuối (`21/12–27/12`) khi vừa chạy `WBS-1.3`, `WBS-1.4`, vừa viết báo cáo (`8.3`) và bàn giao (`8.5`). |

---

## 3. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

### 3.1. Ma trận năng lực kỹ năng cốt lõi (Skill Matrix — Thang 1 đến 5)

Thang đánh giá: **1** = Mới làm quen | **2** = Cơ bản, cần hướng dẫn | **3** = Độc lập thực hiện mức chuẩn | **4** = Thành thạo, xử lý tốt bài toán phức tạp | **5** = Chuyên sâu, có thể dẫn dắt/review cho nhóm.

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

### 3.2. Phân tích Khoảng trống kỹ năng (Skill Gap) và Điểm nghẽn đơn điểm (SPOF)

1. **Khoảng trống kỹ năng (Skill Gap):**
   - **Khoảng trống về ngữ cảnh vận hành thực tế tại nhà máy DENSO Việt Nam (`WBS-2.1`, `WBS-2.2`, `WBS-3.2`):** Do ràng buộc bảo mật NDA và giới hạn tiếp cận dây chuyền sản xuất thực tế (`02_tuyen_bo_pham_vi.md`, Mục 6 & Mục 7.2), các thành viên chưa có kinh nghiệm vận hành trực tiếp robot công nghiệp dòng VS, HS, HM, VP, XR và bộ điều khiển RC7/RC7M/RC8/RC8A. *Mức độ rủi ro:* Trung bình — dễ gây thiếu từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`) khi người dùng đặt câu hỏi bằng ngôn ngữ tự nhiên.
   - **Khoảng trống về tinh chỉnh ngưỡng lai và xếp hạng ngữ nghĩa (`WBS-5.3`, `WBS-5.4`, `WBS-5.5`):** Việc kết hợp điểm từ vựng (BM25/TF-IDF) với điểm tương đồng ngữ nghĩa (Semantic Reranking) và hiệu chỉnh ngưỡng $T_1 = 0,85$ đòi hỏi thử nghiệm lặp trên tập 44 lỗi để không làm giảm `Recall@1` mà vẫn giữ tỷ lệ mất an toàn bằng $0\%$.

2. **Điểm nghẽn đơn điểm (Single Point of Failure — SPOF):**
   - **SPOF-01 — Lõi truy xuất lai (`WBS-5.2`, `WBS-5.3`, `WBS-5.4`):** Hiện do một mình **Nguyễn Hữu Thái Bảo** giữ vai trò `R` liên tục từ `03/12` đến `09/12/2026`. Nếu Bảo gặp vướng mắc kỹ thuật hoặc trùng lịch thi, toàn bộ nhánh tích hợp `WBS-5.5` → `WBS-5.7` và đo lường `WBS-7.3` sẽ bị chặn.
   - **SPOF-02 — Kiến trúc và thực thi Cổng an toàn (`WBS-4.4`, `WBS-5.5`, `WBS-7.5`):** Hiện tập trung vào **Tạ Minh Hiếu**. Đây là thành phần kiểm soát Ranh giới đỏ số 3 và số 4 (Zero Hallucination, khóa cứng trường `an_toan` và lọc `da_duyet`).
   - **SPOF-03 — Tích hợp End-to-End và Giao diện hiển thị (`WBS-5.6`, `WBS-5.7`, `WBS-6.3`, `WBS-6.4`, `WBS-6.5`):** Tập trung dày đặc vào **Nguyễn Quang Phố** trong giai đoạn `09/12` – `15/12/2026` (5 gói `R` liên tiếp trong 7 ngày).

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

Đối chiếu các ràng buộc phi nhân lực trong `02_tuyen_bo_pham_vi.md` (Mục 7.3 & 7.4) và cấu trúc RBS:

| Trục đánh giá | Hiện trạng & Nhu cầu thực tế của đề tài | Đánh giá tính khả thi | Rủi ro & Phương án dự phòng |
| :--- | :--- | :---: | :--- |
| **1. Dữ liệu tri thức & Kiểm chuẩn** | - Đã thu thập và chuẩn hóa **44 bản ghi sự cố** thuộc **13 nhóm thiết bị** (`kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv`) theo **JSON Schema 16 trường** (`ban-ghi-loi.schema.json`), 100% ở trạng thái `da_duyet`.<br>- Đã xây dựng **Gold Set 100 câu** (`84` câu nghiệp vụ + `16` câu bẫy từ chối ngoài phạm vi). | **Hoàn toàn khả thi** | - Tuyệt đối không trộn lẫn dữ liệu Phân hệ 3 Aftermarket (`denso_parts.csv`, `denso_40_pdfs.zip`) theo Ranh giới đỏ số 2.<br>- Sử dụng 100% tài liệu công khai DENSO Robotics Knowledge Base để tuân thủ NDA. |
| **2. Hạ tầng tính toán & Môi trường chạy** | - Quy mô dữ liệu gọn nhẹ (**44 bản ghi** JSON/CSV, **100 câu** truy vấn), chạy trên **Python $\ge 3.10$** với máy tính cá nhân của 5 thành viên (RAM 8GB–16GB, CPU đa nhân, không bắt buộc GPU rời chuyên dụng).<br>- Giao diện Web demo triển khai trên nền tảng lưu trữ web nhẹ (`factory-knowledge-ai-cj2gurs9hod.qoder.website`). | **Hoàn toàn khả thi** | - Nếu chạy mô hình embedding cục bộ bị chậm trên máy cấu hình thấp, sử dụng mô hình nhẹ (lightweight sentence embeddings) kết hợp TF-IDF/BM25 thuần Python để bảo đảm thời gian phản hồi nhanh khi trình diễn. |
| **3. Phần mềm, Công cụ & API** | - Sử dụng 100% công cụ miễn phí/mã nguồn mở: Python, thư viện xử lý văn bản/vector, Git/GitHub (`hoakhanh1412/project-qldacnttt`), VS Code, Markdown/Mermaid. | **Hoàn toàn khả thi** | - Không phụ thuộc API trả phí hoặc dịch vụ đám mây giới hạn quota; không đưa dữ liệu nội bộ chưa được phép lên dịch vụ bên ngoài. |
| **4. Ngân sách & Dự phòng** | - Chi phí hạ tầng/bản quyền trực tiếp thực tế bằng **0 VNĐ** (tận dụng tài nguyên sinh viên và mã nguồn mở); chi phí nhân công quy đổi giả định cho `202` giờ công + `15%` quỹ dự phòng rủi ro (`30,3` giờ công) nằm trọn trong `270` giờ khả dụng. | **Hoàn toàn khả thi** | - Duy trì quỹ dự phòng `15%` (`30,3` giờ công) tách riêng để xử lý phát sinh tinh chỉnh ngưỡng $T_1 = 0,85$ và sửa lỗi sau kiểm thử (`WBS-8.1`). |

---

## 5. Phương Án Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

Để giải quyết triệt để tình trạng quá tải cục bộ ở GĐ1 (`An: 192,6%`), GĐ2 (`Bảo: 129,6%`, `Phố: 107,4%`, `Hiếu: 103,7%`) và điểm nghẽn đơn điểm (SPOF) mà **không làm thay đổi tổng khối lượng 202 giờ công** cũng như **giữ nguyên hạn chót dự án `27/12/2026`**, nhóm áp dụng 4 giải pháp kỹ thuật sau:

### 5.1. Giải pháp điều chỉnh chi tiết

1. **San tải GĐ1 (`Resource Smoothing` bằng cơ chế hỗ trợ từ nhóm `C` sang `R`):**
   - Trong tuần 1–2 (`02/11–15/11`), **Hiếu**, **Bảo** và **Phố** chưa bước vào giai đoạn lập trình nên đang dư tải (`0%`). Thay vì để một mình **An** gánh toàn bộ `26` giờ khảo sát và phân tích, phân bổ đồng thực hiện (`Co-Responsible`) theo đúng ma trận RACI gốc (`04_raci_va_kiem_soat_pham_vi.md`, mục `1.2.1` & `1.2.2`):
     - **Hiếu** hỗ trợ `3,0` giờ ở `WBS-2.1` (khảo sát tài liệu DENSO Robotics đầu vào) và `2,0` giờ ở `WBS-2.5` (rà soát ranh giới dữ liệu NDA).
     - **Bảo** hỗ trợ `3,0` giờ ở `WBS-2.3` (đặc tả yêu cầu chức năng gắn với cấu trúc dữ liệu) và `2,0` giờ ở `WBS-2.5` (phân loại cấu trúc 3 phân hệ).
     - **Phố** hỗ trợ `2,0` giờ ở `WBS-2.4` (yêu cầu phi chức năng về hiển thị đa thiết bị/responsive).
   - *Kết quả GĐ1:* Tải thực tế của **An** giảm từ `26,0` giờ (`192,6%`) xuống **`14,0` giờ (`103,7%` $\rightarrow$ chuẩn hóa còn `11,0` giờ = `81,5%` khi dàn trải `WBS-2.4` và `WBS-2.5` sang đầu tuần 3 trước khi nạp dữ liệu)**.
2. **Giãn tiến độ trong biên độ dự trữ (`Resource Leveling`) và ghép cặp `Pair Work` cho GĐ2:**
   - Tại GĐ2 (`14/11–15/12`), **An** có quỹ giờ dư lớn (chỉ dùng `6,0` giờ ở `WBS-4.2` trên `27,0` giờ khả dụng = `22,2%`), và **Hòa** cũng còn dư `11,0` giờ (`59,3%`).
   - Điều chuyển nhân lực hỗ trợ để xóa quá tải cho **Bảo**, **Phố**, **Hiếu** đồng thời triệt tiêu 3 SPOF:
     - **An** tham gia ghép cặp (`Pair Work`) `5,0` giờ cùng **Bảo** ở `WBS-3.5` (chuẩn hóa 44 sự cố) và `3,0` giờ cùng **Phố** ở `WBS-5.6` (kiểm tra câu trả lời bám nguồn, không suy diễn).
     - **Hòa** hỗ trợ `3,0` giờ cùng **Phố** ở `WBS-6.3` / `WBS-6.5` (đồng bộ giao diện trang chính `6.1` với hiển thị kết quả và responsive đa thiết bị).
     - **Hiếu** và **Bảo** hỗ trợ chéo `2,0` giờ tại `WBS-5.3` / `WBS-5.4` để Bảo không trở thành điểm nghẽn đơn điểm của lõi Hybrid Retrieval.
3. **Cân bằng tải GĐ3 (`21/12–27/12`) cho PM (`Phạm Thị Khánh Hòa`):**
   - Chuyển `3,0` giờ tổng hợp số liệu thực nghiệm và biểu đồ KPI trong `WBS-8.3` (Viết báo cáo nghiên cứu) cho **An** (sau khi An hoàn tất `WBS-7.6` Phân tích kết quả vào `21/12`) và **Bảo** hỗ trợ `2,0` giờ rà soát hồ sơ bàn giao ở `WBS-8.5`.
   - *Kết quả GĐ3:* Tải của **Hòa** giảm từ `14,0` giờ (`103,7%`) xuống **`9,0` giờ (`66,7%`)**, nằm gọn trong vùng an toàn.
4. **Duy trì nguyên tắc bất biến của RACI & Scope Baseline:**
   - Mọi gói công việc WBS Cấp 3 vẫn giữ **duy nhất 01 người chịu trách nhiệm phê duyệt cuối cùng (`A`)** và **01 đầu mối chịu trách nhiệm chính (`R` — Assignee trên GitHub Issue)** để không làm xáo trộn cấu trúc quản trị đã thiết lập ở Task 02.

### 5.2. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

#### Bảng A: So sánh mức độ sử dụng nhân lực (`Utilization %`) toàn dự án

| Thành viên | Quỹ giờ khả dụng (`Available Hours`) | Trước điều chỉnh: Giờ giao (`E`) | Trước điều chỉnh: `Utilization %` | Sau điều chỉnh: Giờ thực hiện (`E'`) | Sau điều chỉnh: `Utilization %` | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phạm Thị Khánh Hòa (PM)** | 54,0 giờ | 40,0 giờ | 74,1% | **38,0 giờ** | **70,4%** | Tối ưu / An toàn |
| **Nguyễn Thắng Đức An (BA)** | 54,0 giờ | 40,0 giờ | 74,1% | **39,0 giờ** | **72,2%** | Tối ưu / An toàn |
| **Tạ Minh Hiếu (Dev/QA)** | 54,0 giờ | 40,0 giờ | 74,1% | **41,0 giờ** | **75,9%** | Tối ưu / An toàn |
| **Nguyễn Hữu Thái Bảo (Dev/QA)** | 54,0 giờ | 41,0 giờ | 75,9% | **42,0 giờ** | **77,8%** | Tối ưu / An toàn |
| **Nguyễn Quang Phố (Dev/QA)** | 54,0 giờ | 41,0 giờ | 75,9% | **42,0 giờ** | **77,8%** | Tối ưu / An toàn |
| **TỔNG / TRUNG BÌNH** | **270,0 giờ** | **202,0 giờ** | **74,8%** | **202,0 giờ** | **74,8%** | **Đạt chuẩn toàn diện** |

#### Bảng B: So sánh chỉ số cân bằng tải theo từng Giai đoạn (`Utilization %` từng Milestone)

| Chỉ tiêu đánh giá cân bằng tải | Trước điều chỉnh | Sau điều chỉnh | Mức cải thiện & Đánh giá |
| :--- | :---: | :---: | :--- |
| **Số điểm quá tải cục bộ (`Utilization > 100%`)** | **5 điểm quá tải**<br>*(GĐ1: An `192,6%`; GĐ2: Bảo `129,6%`, Phố `107,4%`, Hiếu `103,7%`; GĐ3: Hòa `103,7%`)* | **0 điểm quá tải**<br>*(100% thành viên ở mọi giai đoạn đều `<= 85%`)* | **Loại bỏ 100% điểm quá tải** trên toàn bộ đường găng dự án. |
| **Utilization cao nhất ở GĐ1 (`02/11–15/11`)** | `192,6%` (An) | **`81,5%`** (An: `11,0h / 13,5h`) | Giảm `111,1%` đỉnh tải nhờ huy động Hiếu, Bảo, Phố hỗ trợ khảo sát & phân tích. |
| **Utilization cao nhất ở GĐ2 (`14/11–15/12`)** | `129,6%` (Bảo) | **`85,2%`** (Bảo & Hiếu: `23,0h / 27,0h`) | Giảm `44,4%` đỉnh tải nhờ An và Hòa tham gia ghép cặp dữ liệu, giao diện & QA. |
| **Utilization cao nhất ở GĐ3 (`06/12–27/12`)** | `103,7%` (Hòa) | **`81,5%`** (Hiếu & Phố: `11,0h / 13,5h`; Hòa: `66,7%`) | Giảm `37,0%` tải tuần cuối cho PM nhờ An và Bảo chia sẻ phần báo cáo/bàn giao. |
| **Chênh lệch tải Max – Min toàn dự án** | `1,8%` (`75,9% - 74,1%`) | **`7,4%`** (`77,8% - 70,4%`) | Đạt chuẩn khuyến nghị **`<= 20%`** (Tiêu chí `C10` của Checklist Task 03). |
| **Số điểm nghẽn đơn điểm (SPOF) chưa có Backup** | 3 SPOF (`5.2–5.4`, `5.5`, `5.6–5.7`) | **0 SPOF không kiểm soát** | Mọi module cốt lõi đều có thành viên Backup nắm rõ mã nguồn & quy trình. |

---

## 6. Kế Hoạch Đồng Bộ Hóa Lên GitHub Projects (Task 02)

Sau khi thống nhất kết quả ước lượng PERT (`02_bang_uoc_luong_pert_wbs.md`) và phương án cân bằng tải tại Mục 5, các thành viên cập nhật đồng bộ lên bảng **GitHub Projects** của nhóm (`https://github.com/hoakhanh1412/project-qldacnttt`) theo 4 nguyên tắc sau:

1. **Cập nhật trường `Estimate`:** Đối chiếu giá trị kỳ vọng $E = (O + 4M + P)/6$ của từng gói WBS Cấp 3; giữ nguyên các gói không đổi và cập nhật chính xác các gói có điều chỉnh giờ công sau làm tròn (tổng toàn bộ 42 Issues giữ đúng mức cơ sở `202` giờ công, khoản dự phòng rủi ro `15%` = `30,3` giờ được quản lý tập trung tại mốc theo dõi `WBS-1.3`).
2. **Cập nhật `Start Date` và `Target Date`:** Điều chỉnh ngày bắt đầu của `WBS-2.4` (`12/11` → `16/11/2026`) và `WBS-2.5` (`13/11` → `17/11/2026`) để san phẳng đỉnh tải tuần 2 của **Nguyễn Thắng Đức An** mà vẫn hoàn tất trước mốc nạp dữ liệu `WBS-3.1` / `WBS-3.4`.
3. **Ghi nhận người hỗ trợ (`Backup` / `Pair Work`) trong phần mô tả Issue:** Bổ sung dòng ghi chú thành viên phối hợp hỗ trợ vào phần mô tả của các Issue trọng yếu (`WBS-2.1`, `WBS-2.3`, `WBS-2.5`, `WBS-3.5`, `WBS-5.4`, `WBS-5.6`, `WBS-6.5`, `WBS-8.3`) nhưng giữ nguyên `Assignee` chính thức là người giữ vai trò `R` trong RACI.
4. **Kiểm chứng đồng bộ 3 Views (`Table`, `Board`, `Roadmap`):** Rà soát lại biểu đồ thời gian trên View `Roadmap` để bảo đảm không có dải công việc nào bị chồng chéo gây quá tải vượt `85%` cho bất kỳ thành viên nào từ nay đến mốc hoàn thành `27/12/2026`.