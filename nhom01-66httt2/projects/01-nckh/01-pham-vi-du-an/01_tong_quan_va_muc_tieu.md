# Tổng Quan Và Mục Tiêu Dự Án NCKH

## 1. Thông Tin Chung Về Dự Án

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Thành viên phụ trách chính:** Phạm Thị Khánh Hòa (MSV: `2451160778` — Vai trò: Nhóm trưởng / Project Manager)

---

## 2. Tổng Quan Đề Tài, Bối Cảnh Thực Tiễn Và Nền Tảng Công Nghệ

### 2.1. Bối cảnh và bài toán thực tiễn tại Công ty TNHH DENSO Việt Nam

Trong sản xuất linh kiện ô tô hiện đại tại các doanh nghiệp công nghệ cao như **Công ty TNHH DENSO Việt Nam**, dây chuyền tự động hóa sử dụng mật độ lớn các tế bào robot công nghiệp (dòng **VS, HS, HM, VP, XR**) cùng các bộ điều khiển (**RC7, RC7M, RC8, RC8A**). Khi xảy ra sự cố dừng chuyền (downtime), kỹ thuật viên vận hành và kỹ sư bảo trì đối mặt với 4 thách thức lớn:

1. **Quá tải và phân mảnh tài liệu kỹ thuật:** Tri thức xử lý mã lỗi nằm rải rác trong hàng trăm trang hướng dẫn vận hành (manual), nhật ký bảo trì hiện trường, tài liệu DENSO Robotics Knowledge Base và kinh nghiệm cá nhân của kỹ sư lâu năm, gây mất thời gian tra cứu khi dây chuyền đang dừng.
2. **Rủi ro nhầm lẫn giữa các phân hệ dữ liệu:** Kho tài liệu liên quan đến DENSO tồn tại nhiều phân hệ khác nhau — từ sự cố dây chuyền robot công nghiệp (**Phân hệ 1**), dữ liệu đối chứng (**Phân hệ 2**) đến danh mục phụ tùng thương mại bán lẻ Aftermarket như bugi, máy phát (**Phân hệ 3**). Nếu không tách bạch ranh giới, hệ thống AI thông thường dễ truy xuất chéo gây nhiễu nghiêm trọng.
3. **Yêu cầu tuyệt đối về an toàn công nghiệp (Zero Hallucination):** Một câu trả lời "bịa đặt" (hallucination) từ mô hình ngôn ngữ lớn hoặc việc cắt xén cảnh báo an toàn điện/cơ khí có thể dẫn đến thao tác sai, hư hỏng thiết bị đắt tiền hoặc mất an toàn lao động. Hệ thống phải biết **từ chối an toàn** khi câu hỏi nằm ngoài phạm vi hoặc thiếu căn cứ.
4. **Ràng buộc bảo mật doanh nghiệp (NDA):** Mọi dữ liệu phục vụ nghiên cứu khoa học công khai trên GitHub và giao diện demo phải xuất phát từ tri thức kỹ thuật công khai/mở, ẩn danh hoàn toàn thông tin định danh phân xưởng nội bộ.

### 2.2. Vận dụng phương pháp luận và kiến trúc từ Google Gemini for Science


| Trụ cột của Gemini for Science | Bản chất trong hệ sinh thái Google | Cách nhóm vận dụng vào đề tài NCKH DENSO Việt Nam |
| :--- | :--- | :--- |
| **Triết lý "Force Multiplier for Human Ingenuity"** | AI đóng vai trò cộng tác viên khuếch đại năng lực tư duy và tốc độ của nhà nghiên cứu, con người giữ quyền kiểm soát cuối cùng. | Xây dựng mô hình **Human-in-the-loop**: AI hỗ trợ truy xuất nhanh nguyên nhân và các bước xử lý sự cố, nhưng chỉ dữ liệu có trạng thái `da_duyet` từ người có thẩm quyền mới được vận hành và trường `an_toan` được khóa cứng để kỹ thuật viên kiểm chứng trước khi thao tác. |
| **Literature Insights (Mô hình NotebookLM)** | Tổ chức khối lượng lớn tài liệu chuyên ngành thành các bảng có cấu trúc, truy vấn bám nguồn chặt chẽ (source-mapping) để chống suy diễn sai. | Chuẩn hóa tri thức sự cố rời rạc thành **JSON Schema 16 trường** (`ban-ghi-loi.schema.json`) gắn chặt trích dẫn nguồn (`nguon.*`), tạo nên kho **44 bản ghi sự cố** thuộc **13 nhóm thiết bị** với độ tin cậy và khả năng truy vết nguồn gốc 100%. |
| **Computational Discovery (AlphaEvolve & Empirical Research Assistance — ERA)** | Tự động hóa vòng lặp thử nghiệm, sinh và chấm điểm nhiều biến thể thuật toán theo bộ chỉ số định lượng tối ưu. | Thiết lập quy trình thực nghiệm định lượng trên bộ kiểm chuẩn **Gold Set 100 câu** (84 câu nghiệp vụ + 16 câu bẫy từ chối), đánh giá và tối ưu thuật toán **Hybrid Retrieval** (kết hợp từ vựng BM25/TF-IDF và xếp hạng ngữ nghĩa Semantic Reranking) cùng ngưỡng **Cổng an toàn $T_1$** để tối ưu `Recall@1`, `Recall@3`, `MRR` mà vẫn giữ tỷ lệ mất an toàn = 0%. |
| **Hypothesis Generation & Provenance (Co-Scientist & Google Antigravity)** | Mô hình đa tác tử/luồng công việc có kiểm chứng chéo, phê bình và loại bỏ giả thuyết thiếu căn cứ dựa trên bằng chứng khoa học. | Tách bạch chặt chẽ **3 phân hệ dữ liệu** (không trộn lẫn Phân hệ 3 Aftermarket vào Phân hệ 1), thiết kế **Cổng kiểm soát an toàn tại ngưỡng $T_1 = 0,85$** tự động chặn các truy vấn mơ hồ hoặc ngoài phạm vi (16/16 câu bẫy), đồng thời tổ chức quy trình cộng tác tài liệu – mã nguồn có kiểm soát trên Git/VS Code. |

```mermaid
flowchart LR
    A["Bối cảnh thực tiễn<br/>Sự cố dây chuyền Robot DENSO<br/>(VS, HS, HM, VP, XR / RC7-RC8A)"] --> B["Chuẩn hóa tri thức bám nguồn<br/>(Cảm hứng NotebookLM)<br/>Schema 16 trường & 44 lỗi"]
    B --> C["Truy xuất lai & Tối ưu thực nghiệm<br/>(Cảm hứng AlphaEvolve / ERA)<br/>Hybrid Retrieval + Gold Set 100 câu"]
    C --> D["Cổng kiểm soát an toàn T1 = 0,85<br/>(Cảm hứng Co-Scientist Provenance)<br/>Zero Hallucination & Từ chối ngoài phạm vi"]
    D --> E["Kỹ sư / Kỹ thuật viên<br/>(Human-in-the-loop)<br/>Tra cứu nhanh, đúng nguồn, an toàn"]
```

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

### 3.1. Mục tiêu tổng quát

Nghiên cứu, chuẩn hóa kho tri thức xử lý sự cố dây chuyền sản xuất robot công nghiệp (nền tảng DENSO) và xây dựng hệ thống truy xuất tri thức ứng dụng AI có kiểm chứng nguồn, tích hợp Cổng kiểm soát an toàn nhằm giảm thời gian tìm kiếm giải pháp xử lý sự cố, loại bỏ hoàn toàn rủi ro sinh thông tin sai lệch (Zero Hallucination) và hoàn thiện đầy đủ hồ sơ quản lý dự án theo chuẩn học phần QLDACNTT.

### 3.2. Các mục tiêu cụ thể (SMART)

| Mã mục tiêu | Nội dung mục tiêu | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Liên quan) | Time-bound (Thời hạn) |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **M1** | **Chuẩn hóa kho tri thức sự cố dây chuyền robot DENSO** | Thu thập, bóc tách và chuẩn hóa các mã lỗi thuộc Phân hệ 1 (robot VS, HS, HM, VP, XR; bộ điều khiển RC7/RC7M/RC8/RC8A) theo khung dữ liệu 16 trường. | Đạt **20–40 bản ghi** theo kế hoạch ban đầu (thực tế mở rộng đạt **44 bản ghi lỗi** thuộc **13 nhóm thiết bị**, bằng **110%** mục tiêu); **100%** bản ghi hợp lệ `ban-ghi-loi.schema.json` và ở trạng thái `da_duyet`. | Dựa trên tài liệu kỹ thuật DENSO Robotics công khai và pipeline Python chuẩn hóa JSON/CSV đã kiểm chứng. | Tạo nguồn tri thức sạch, bám nguồn (tương tự nguyên lý Grounded Synthesis của Gemini for Science) làm lõi cho hệ thống AI. | Hoàn thành trong giai đoạn lập hồ sơ và chuẩn hóa dữ liệu **Task 01 (tháng 11–12/2026)**. |
| **M2** | **Xây dựng bộ kiểm chuẩn thực nghiệm (Gold Set) & đánh giá truy xuất lai** | Xây dựng bộ câu hỏi đánh giá chuẩn và thực nghiệm mô hình **Hybrid Retrieval** (BM25/TF-IDF + Semantic Reranking). | Bộ Gold Set gồm **100 câu** (**84 câu nghiệp vụ** + **16 câu bẫy từ chối**); đạt các KPI: **`Recall@3` ≥ 85%** (thực nghiệm đạt **100,0%**), **`Recall@1` ≥ 80%** (đạt **86,9%**), **`MRR` ≥ 0,85** (đạt **0,933**). | Thực hiện bằng Python ≥ 3.10 với tập dữ liệu 44 lỗi được kiểm soát chặt chẽ về từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`). | Chứng minh hiệu quả khoa học của phương pháp truy xuất lai so với tra cứu thủ công, tương ứng vòng lặp thực nghiệm định lượng kiểu ERA. | Hoàn tất thử nghiệm và chốt kết quả baseline trước khi nộp **Task 01 (12/2026)**. |
| **M3** | **Đảm bảo an toàn công nghiệp tuyệt đối (Zero Hallucination) & tuân thủ NDA** | Thiết lập cơ chế Cổng kiểm soát an toàn theo ngưỡng điểm từ vựng $T_1$, khóa cứng trường `an_toan` và tách biệt Phân hệ 3 (Aftermarket). | Tại ngưỡng khuyến nghị **$T_1 = 0,85$**, đạt **tỷ lệ mất an toàn = 0%** (**0/16 câu bẫy** trả lời sai; 73 câu rõ ràng trả lời chính xác 100%, 11 câu mơ hồ được từ chối an toàn); **0 sự cố rò rỉ dữ liệu NDA**. | Kiểm soát trực tiếp bằng tham số ngưỡng trong pipeline, quy tắc lọc trạng thái `da_duyet` và 5 Ranh giới đỏ trong quy trình kiểm soát phạm vi. | Giải quyết nút thắt lớn nhất khi ứng dụng AI tạo sinh vào môi trường sản xuất công nghiệp nặng. | Duy trì xuyên suốt từ giai đoạn thực nghiệm đến bảo vệ đồ án (**11/2026 – hết học kỳ**). |
| **M4** | **Triển khai giao diện Demo Web phục vụ tra cứu thực tế** | Xây dựng giao diện web minh họa quy trình tra cứu sự cố có hiển thị nguyên nhân, các bước xử lý, cảnh báo an toàn và trích dẫn nguồn. | **01 ứng dụng web demo** hoạt động ổn định trên trình duyệt máy tính/thiết bị di động tại nhà máy (`factory-knowledge-ai`), hỗ trợ tra cứu đầy đủ 44 lỗi và hiển thị cảnh báo từ chối khi vượt ngưỡng $T_1$. | Sử dụng kiến trúc web nhẹ kết nối dữ liệu JSON/pipeline chuẩn hóa của nhóm. | Cụ thể hóa sản phẩm NCKH thành công cụ trực quan, dễ nghiệm thu cho giảng viên và người dùng cuối. | Hoàn thiện bản demo đồng bộ với hồ sơ dự án trong **tháng 12/2026**. |
| **M5** | **Hoàn thiện bộ hồ sơ quản lý dự án & quy chuẩn cộng tác Git** | Lập đầy đủ tài liệu phạm vi (Tổng quan, Scope Statement, WBS 3 cấp, RACI, Scope Control) và vận hành quy trình Git nhóm đúng chuẩn. | **100% thành viên (5/5 người)** tham gia thực hiện, mỗi thành viên có ít nhất **01 commit `[task01]`** hợp lệ từ tài khoản cá nhân trên nhánh `nhom01-66httt2`; **0 xung đột** làm hỏng tệp gốc kho lưu trữ. | Nhóm đã phân công rõ từng tệp độc lập cho 5 thành viên và thống nhất quy ước commit/CCB. | Đáp ứng đầy đủ tiêu chí nghiệm thu bắt buộc của học phần Quản Lý Dự Án CNTT. | Hoàn thành và đẩy toàn bộ lên nhánh `nhom01-66httt2` đúng hạn **Nhiệm vụ 01**. |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Core Deliverables)

Các sản phẩm bàn giao chính của dự án được phân chia rõ ràng theo 2 nhóm: sản phẩm chuyên môn NCKH và hồ sơ quản lý dự án học phần QLDACNTT.

### 4.1. Sản phẩm chuyên môn NCKH

1. **Khung chuẩn hóa dữ liệu sự cố (`ban-ghi-loi.schema.json`):** Định nghĩa JSON Schema **16 trường** chuẩn mực (`ma_loi`, `dau_hieu`, `nguyen_nhan`, `cac_buoc_xu_ly`, `an_toan`, `nguon.*`, `nguoi_duyet`, `trang_thai_duyet`, `luu_y_tho`...) bảo đảm tính nhất quán và khả năng truy vết nguồn gốc.
2. **Kho tri thức dây chuyền robot DENSO (`kho_tri_thuc_day_chuyen_denso_44_loi.json` / `.csv`):** Tập dữ liệu gồm **44 bản ghi sự cố** thuộc **13 nhóm thiết bị** (Phân hệ 1), 100% ở trạng thái `da_duyet`, tách biệt hoàn toàn với Phân hệ 3 (Aftermarket).
3. **Bộ kiểm chuẩn Gold Set & Bảng đánh giá hiệu năng (`bo_cau_hoi_dap_an_chuan_100_cau.json`, `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv`):** Bộ **100 câu hỏi** (84 nghiệp vụ + 16 câu bẫy ngoài phạm vi) phục vụ đo lường khách quan `Recall@1`, `Recall@3`, `MRR` và độ an toàn.
4. **Pipeline truy xuất lai & Cổng an toàn (Python ≥ 3.10):** Mô-đun kết hợp tìm kiếm từ vựng (BM25/TF-IDF), tái xếp hạng ngữ nghĩa (Semantic Reranking) và Cổng an toàn ngưỡng $T_1 = 0,85$.
5. **Giao diện Web Demo giới thiệu và tra cứu tri thức:** Triển khai trực tuyến tại địa chỉ [https://factory-knowledge-ai-cj2gurs9hod.qoder.website/](https://factory-knowledge-ai-cj2gurs9hod.qoder.website/), cho phép kỹ thuật viên và giảng viên kiểm chứng khả năng truy xuất bám nguồn trên máy tính và thiết bị di động.

### 4.2. Hồ sơ quản lý dự án (Nhiệm vụ 01 — Task 01)

1. `danhsachnhom.md`: Hồ sơ thông tin đề tài, giảng viên hướng dẫn, phân công 5 thành viên và hướng dẫn môi trường thực thi.
2. `01_tong_quan_va_muc_tieu.md`: Tổng quan đề tài, vận dụng phương pháp luận từ Gemini for Science, mục tiêu SMART, sản phẩm cốt lõi và Stakeholders.
3. `02_tuyen_bo_pham_vi.md`: Tuyên bố phạm vi dự án (In-Scope / Out-of-Scope, tiêu chí nghiệm thu, giả định và ràng buộc).
4. `03_wbs_phan_ra_cong_viec.md`: Cây WBS tối thiểu 3 cấp và Từ điển WBS chi tiết cho từng gói công việc.
5. `04_raci_va_kiem_soat_pham_vi.md`: Ma trận trách nhiệm RACI ánh xạ 5 thành viên với các gói WBS và luồng kiểm soát thay đổi.
6. `05_kiem_soat_thay_doi_pham_vi.md`: Quy trình 6 bước quản lý Change Request, cơ cấu CCB, 5 Ranh giới đỏ, biểu mẫu CR và Change Log.
7. `tai_lieu_nckh_goc/Tong_hop_NCKH_DENSO.md`: Tài liệu tổng hợp dữ liệu NCKH gốc (bản đồ 3 phân hệ, Schema 16 trường, 44 lỗi, 100 câu Gold Set và 6 KPIs).

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan (Stakeholder) | Nhóm / Vai trò | Mức độ ảnh hưởng & Quan tâm | Kỳ vọng và trách nhiệm chính trong dự án |
| :-: | :--- | :--- | :---: | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn & Nhà tài trợ học thuật (Sponsor) | **Cao / Cao** | Định hướng phương pháp nghiên cứu NCKH và chuẩn mực quản lý dự án; phê duyệt thay đổi Cấp 3; đánh giá và nghiệm thu sản phẩm theo từng mốc (`[task01]` và các giai đoạn sau). |
| 2 | **Phạm Thị Khánh Hòa** (`2451160778`) | Nhóm trưởng (Project Manager / Chủ tịch CCB) | **Cao / Cao** | Điều phối chung tiến độ nhóm `nhom01-66httt2`, chủ trì lập tổng quan – mục tiêu SMART, kế hoạch WBS, phê duyệt CR Cấp 1–2 và tổng hợp hồ sơ bàn giao trên kho Fork. |
| 3 | **Nguyễn Thắng Đức An** (`2451160740`) | Thành viên — Business Analyst (BA) | **Cao / Cao** | Phân tích yêu cầu nghiệp vụ, lập Tuyên bố phạm vi (In-Scope/Out-of-Scope), đánh giá tác động thay đổi phạm vi và kiểm soát ranh giới 3 phân hệ dữ liệu. |
| 4 | **Tạ Minh Hiếu** (`2451160776`) | Thành viên — Dev/QA & Scope Control (Thư ký CCB) | **Cao / Cao** | Biên soạn tài liệu NCKH đầu vào (`Tong_hop_NCKH_DENSO.md`), quản trị quy trình 6 bước Change Request và Change Log, ước lượng chi phí/rủi ro và kiểm thử giải pháp. |
| 5 | **Nguyễn Hữu Thái Bảo** (`2251172248`) | Thành viên — Dev/QA & Planning | **Cao / Cao** | Xây dựng cây WBS 3 cấp & Từ điển WBS, phát triển/chuẩn hóa dữ liệu JSON/CSV 16 trường, tham gia xây dựng và kiểm thử nguyên mẫu kỹ thuật. |
| 6 | **Nguyễn Quang Phố** (`2251172448`) | Thành viên — Dev/QA | **Cao / Cao** | Thiết lập Ma trận trách nhiệm RACI, chạy thực nghiệm đánh giá KPIs (`Recall@1`, `Recall@3`, `MRR`), kiểm chứng Cổng an toàn $T_1 = 0,85$ và hoàn thiện demo/slide. |
| 7 | **Kỹ sư bảo trì & Kỹ thuật viên vận hành tại Công ty TNHH DENSO Việt Nam** | Người dùng cuối / Đối tượng ứng dụng nền tảng | **Trung bình / Cao** | Đối tượng hưởng lợi trực tiếp từ hệ thống: cần công cụ tra cứu mã lỗi robot (VS, HS, HM, VP, XR) nhanh, chính xác, giữ nguyên cảnh báo `an_toan` và không đưa câu trả lời sai gây dừng chuyền kéo dài. |

