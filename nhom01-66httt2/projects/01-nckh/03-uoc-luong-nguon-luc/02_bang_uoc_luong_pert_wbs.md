# 02. Báo Cáo Ước Lượng PERT Ba Điểm Và Phân Tích Thống Kê Rủi Ro (WBS Cấp 3)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Link GitHub Project (Public):** `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`)
- **Tài liệu đầu vào & đồng bộ:**
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md`
  - `01_co_cau_va_nang_luc_nguon_luc.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `05_du_toan_chi_phi_va_ha_tang.md`, `06_phan_tich_skill_matrix_gap_spof.md`, `co_cau_phan_ra_nguon_luc.md`
- **Ngày chuẩn hóa:** 21/12/2026 — **Phiên bản:** v3.0 *(cập nhật theo Hướng A: nâng quỹ giờ thực tế `12,00h/tuần` → `Available Hours = 360,00h`, điều chỉnh `O/M/P` sát việc thật đưa `E_tổng = 294,65h` vào đúng vùng chuẩn Loại B `280–550h`)*

---

## Phần 1: Quy Ước Tính Toán, Kiểm Soát Công Việc Ẩn Và Ngưỡng Cảnh Báo

### 1.1. Công thức và quy tắc chuẩn hóa thống kê

Với mỗi gói công việc WBS Cấp 3 thuộc phạm vi **In-Scope** (đơn vị: **giờ công — `person-hours`**):

1. **Ràng buộc cận (không dùng gán đối xứng `M ± 20%`):**
   $$0 < O_i \le M_i \le P_i$$
   Các gói kỹ thuật, chuẩn hóa dữ liệu, tích hợp, kiểm thử an toàn và viết báo cáo đều có phân phối **lệch phải (right-skewed: $P_i - M_i > M_i - O_i$)** phản ánh đúng rủi ro thực tế nên $E_i > M_i$.
2. **Giá trị kỳ vọng (Expected Effort):**
   $$E_i = \frac{O_i + 4M_i + P_i}{6}$$
3. **Độ lệch chuẩn gói công việc (Standard Deviation):**
   $$\sigma_i = \frac{P_i - O_i}{6}$$
4. **Phương sai gói công việc (Variance):**
   $$V_i = \sigma_i^2 = \left(\frac{P_i - O_i}{6}\right)^2$$
5. **Tổng hợp Bottom-Up theo Milestone (WBS Cấp 2) và toàn dự án:**
   - Tổng nỗ lực kỳ vọng: $E_{\text{tổng}} = \sum_{i=1}^{42} E_i$
   - Độ lệch chuẩn hợp nhất (giả định rủi ro giữa các gói độc lập, **không cộng tuyến tính** $\sum \sigma_i$):
     $$\sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{42} V_i} = \sqrt{\sum_{i=1}^{42} \sigma_i^2}$$
6. **Quy tắc chữ số thập phân & làm tròn đồng bộ GitHub Projects:**
   - Mọi giá trị $E_i$, $\sigma_i$, $V_i$ trong bảng tính giữ **02 chữ số thập phân** (`72,00`, `294,65`, `57,22`...).
   - Khi cập nhật trường `Estimate` (kiểu `Number`) trên GitHub Projects, quy tròn có kiểm soát về **số nguyên giờ gần nhất (`round(E_i)`)**, đồng thời giữ nguyên giá trị $E_i$ chính xác trong tài liệu PERT và bảng đánh giá tải (`03_danh_gia_va_can_bang_nguon_luc.md`).

### 1.2. Ngưỡng cảnh báo rủi ro (`sigma` & biên độ `P - O`)

| Mức cảnh báo | Điều kiện phân loại | Ý nghĩa & Hành động yêu cầu |
| :---: | :--- | :--- |
| **Cao** | $\sigma_i \ge 1,50$ giờ **hoặc** $(P_i - O_i) \ge 9$ giờ | Gói bất định lớn, bắt buộc liệt kê tại **Phần 5**, bố trí `Pair Work` / `Backup` và theo dõi sát trên Board. |
| **Trung bình** | $0,83 \le \sigma_i < 1,50$ giờ | Có rủi ro kỹ thuật/phối hợp ở mức vừa; rà soát định kỳ tại buổi họp tuần (`WBS-1.3`). |
| **Thấp** | $\sigma_i < 0,83$ giờ | Công việc ổn định, có biểu mẫu/tài liệu rõ ràng. |

### 1.3. Kiểm chứng độ bao phủ 6 nhóm công việc ẩn (`P02`) & loại trừ Out-of-Scope (`P01`)

- **Bao phủ 100% 42/42 gói In-Scope** (`WBS-1.1` đến `WBS-8.5`), trong đó bao gồm đủ **06 nhóm công việc ẩn**:
  1. *Họp định kỳ & quản lý rủi ro/thay đổi:* `WBS-1.3` (`#9`).
  2. *Thu thập, làm sạch & chuẩn hóa dữ liệu:* `WBS-3.1`–`3.6` (`#7`, `#4`, `#19`, `#20`, `#21`, `#6`) và gán nhãn Gold Set `WBS-7.1` (`#44`).
  3. *Tích hợp thành phần:* `WBS-5.7` (`#40`).
  4. *Kiểm thử, bug fixing & sửa tài liệu:* `WBS-7.2`–`7.6` (`#26`, `#27`, `#45`, `#34`, `#17`) và `WBS-8.1` (`#35`).
  5. *Viết báo cáo nghiên cứu NCKH & tài liệu kỹ thuật:* `WBS-8.2` (`#18`), `WBS-8.3` (`#30`).
  6. *Chuẩn bị slide & kịch bản bảo vệ:* `WBS-8.4` (`#46`).
- **Tuyệt đối loại trừ 09 hạng mục Out-of-Scope** (không ước lượng, không tính vào bảng dưới; bao gồm Phân hệ 3 Aftermarket đã bác bỏ tại `[CR-01]` Issue `#36`).
- **Đã trích `12,00` giờ đào tạo/tự nghiên cứu Gap/SPOF** từ `01_co_cau_va_nang_luc_nguon_luc.md` & `06_phan_tich_skill_matrix_gap_spof.md` vào **08 gói liên quan** (`WBS-2.1`, `3.1`, `4.4`, `5.3`, `5.6`, `5.7`, `7.5`, `8.3`), phản ánh trực tiếp qua giá trị `M` và biên độ lệch phải `P`.

---

## Phần 2: Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (42/42 Gói Công Việc)

*(Ghi chú mã Issue: Đã đối chiếu trực tiếp từ kho GitHub `https://github.com/hoakhanh1412/project-qldacnttt/issues` — **42/42 gói công việc WBS Cấp 3** đã có đầy đủ mã `#id` thực tế.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `WBS-1.1` | `#10` | Khởi động đề tài | `@hoakhanh1412` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Chốt 1 đề cương NCKH, cập nhật `danhsachnhom.md` 5 thành viên & 9 Stakeholders |
| `WBS-1.2` | `#5` | Lập kế hoạch | `@hoakhanh1412` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Lập cây WBS 42 gói, ma trận RACI 5 người & cấu hình 8 Milestones trên GitHub |
| `WBS-1.3` | `#9` | Theo dõi và kiểm soát | `@hoakhanh1412` | 6.00 | 9.00 | 15.00 | 9.50 | 1.50 | 2.25 | **Cao** | 8 buổi họp tuần (~0,75h/buổi) + xử lý 3 CR (`CR-001`..`CR-003`) & rà rủi ro suốt 8 tuần |
| `WBS-1.4` | `#11` | Tổng kết | `@hoakhanh1412` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Đối soát 7 sản phẩm bàn giao Task 01–03 & kiểm tra đóng 42 Issues trên Project |
| `WBS-2.1` | `#37` | Khảo sát bài toán | `@Anduc2608` | 5.00 | 7.00 | 12.00 | 7.50 | 1.17 | 1.36 | Trung bình | Đọc 5 tài liệu DENSO Robotics mở + trích giờ tìm hiểu ngữ cảnh dòng VS/HS/HM/VP/XR |
| `WBS-2.2` | `#12` | Xác định người dùng | `@Anduc2608` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Phân tích 3 nhóm người dùng (vận hành, bảo trì, kỹ sư) & giới hạn tình huống giả lập |
| `WBS-2.3` | `#13` | Phân tích yêu cầu chức năng | `@Anduc2608` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | Đặc tả 6 nhóm chức năng lõi (nhập tự nhiên, truy xuất, nguồn, cảnh báo, từ chối) |
| `WBS-2.4` | `#14` | Phân tích yêu cầu phi chức năng | `@Anduc2608` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Đặc tả 4 ràng buộc: Zero Hallucination, NDA DENSO, responsive, tốc độ phản hồi |
| `WBS-2.5` | `#15` | Xác định phạm vi dữ liệu | `@Anduc2608` | 5.00 | 7.00 | 12.00 | 7.50 | 1.17 | 1.36 | Trung bình | Phân tách ranh giới 3 phân hệ (Phân hệ 1 cốt lõi, Phân hệ 2 đối chứng, Phân hệ 3 Aftermarket) |
| `WBS-3.1` | `#7` | Thu thập tài liệu nguồn | `@Maiki3568` | 5.00 | 8.00 | 13.00 | 8.33 | 1.33 | 1.78 | Trung bình | Tổng hợp tài liệu mở DENSO Robotics (13 nhóm thiết bị, RC7–RC8A) + lọc NDA |
| `WBS-3.2` | `#4` | Trích xuất thông tin sự cố | `@Maiki3568` | 6.00 | 9.00 | 15.00 | 9.50 | 1.50 | 2.25 | **Cao** | Bóc tách 44 mã lỗi, dấu hiệu, nguyên nhân, bước xử lý & lưu ý hiện trường từ manual |
| `WBS-3.3` | `#19` | Làm sạch dữ liệu | `@thaibao138` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Khử trùng lặp 44 bản ghi thô, chuẩn hóa thuật ngữ qua 3 bước làm sạch & 2 lần rà lỗi |
| `WBS-3.4` | `#20` | Thiết kế cấu trúc dữ liệu | `@thaibao138` | 3.00 | 5.00 | 8.00 | 5.17 | 0.83 | 0.69 | Trung bình | Thiết kế JSON Schema 16 trường (`ban-ghi-loi.schema.json`), khóa cứng trường `an_toan` |
| `WBS-3.5` | `#21` | Chuẩn hóa 44 sự cố | `@thaibao138` | 10.00 | 14.00 | 22.00 | 14.67 | 2.00 | 4.00 | **Cao** | Chuẩn hóa 44 bản ghi JSON/CSV (`44 × 16 = 704` trường, ~20 phút/lỗi) & từ đồng nghĩa |
| `WBS-3.6` | `#6` | Kiểm tra và duyệt dữ liệu | `@Maiki3568` | 4.00 | 6.00 | 9.00 | 6.17 | 0.83 | 0.69 | Trung bình | Chạy script kiểm định Schema 44/44 bản ghi & phê duyệt trạng thái `da_duyet` + `an_toan` |
| `WBS-4.1` | `#28` | Thiết kế kiến trúc tổng thể | `@hoakhanh1412` | 5.00 | 7.00 | 11.00 | 7.33 | 1.00 | 1.00 | Trung bình | Thiết kế 4 lớp (UI, Hybrid Retrieval, Kho JSON 44 lỗi, Safety Gate) & sơ đồ luồng |
| `WBS-4.2` | `#16` | Thiết kế quy trình truy xuất | `@Anduc2608` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | Thiết kế luồng 5 bước truy vấn, kết hợp điểm từ vựng/ngữ nghĩa & nhánh từ chối |
| `WBS-4.3` | `#38` | Thiết kế giao diện | `@quangpho09` | 3.00 | 5.00 | 8.00 | 5.17 | 0.83 | 0.69 | Trung bình | Thiết kế 4 màn hình/thành phần UI (trang chính, ô nhập, thẻ kết quả, khối cảnh báo) |
| `WBS-4.4` | `#3` | Thiết kế cơ chế kiểm soát | `@Maiki3568` | 5.00 | 7.00 | 12.00 | 7.50 | 1.17 | 1.36 | Trung bình | Đặc tả Safety Gate $T_1 = 0,85$, lọc `da_duyet`, khóa cứng `an_toan` + thử nghiệm ngưỡng |
| `WBS-5.1` | `#32` | Xây dựng chức năng nạp dữ liệu | `@Maiki3568` | 3.00 | 5.00 | 8.00 | 5.17 | 0.83 | 0.69 | Trung bình | 1 module Python nạp JSON/CSV 44 lỗi, validate 16 trường Schema & lọc `da_duyet` |
| `WBS-5.2` | `#22` | Xây dựng tìm kiếm từ khóa | `@thaibao138` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | 1 module `rank-bm25` đánh chỉ mục 44 bản ghi (mã lỗi, `dau_hieu`, `luu_y_tho`) |
| `WBS-5.3` | `#23` | Xây dựng tìm kiếm ngữ nghĩa | `@thaibao138` | 8.00 | 11.00 | 20.00 | 12.00 | 2.00 | 4.00 | **Cao** | 1 module `sentence-transformers` (chạy thử CPU/Colab + `3h Pair Work` chia sẻ code) |
| `WBS-5.4` | `#24` | Kết hợp và xếp hạng kết quả | `@thaibao138` | 5.00 | 8.00 | 14.00 | 8.50 | 1.50 | 2.25 | **Cao** | 1 module Hybrid Retrieval & Semantic Reranking, tinh chỉnh trọng số Top-1/Top-3 |
| `WBS-5.5` | `#33` | Xây dựng Safety Gate | `@Maiki3568` | 6.00 | 9.00 | 15.00 | 9.50 | 1.50 | 2.25 | **Cao** | 1 module Safety Gate ngưỡng $T_1 = 0,85$ chống hallucination & chặn ngoài phạm vi |
| `WBS-5.6` | `#39` | Xây dựng chức năng trả lời | `@quangpho09` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | 1 module sinh kết quả bám nguồn 100%, đính kèm `nguon.*` & giữ nguyên `an_toan` |
| `WBS-5.7` | `#40` | Tích hợp các thành phần | `@quangpho09` | 7.00 | 10.00 | 18.00 | 10.83 | 1.83 | 3.36 | **Cao** | Tích hợp end-to-end 6 module Python + UI Web & xử lý đồng bộ `venv` trên 5 máy |
| `WBS-6.1` | `#29` | Thiết kế trang chính | `@hoakhanh1412` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | 1 trang chính giới thiệu phạm vi robot DENSO & thông báo lưu ý tham khảo an toàn |
| `WBS-6.2` | `#25` | Xây dựng ô nhập câu hỏi | `@thaibao138` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | 1 thành phần nhập truy vấn tự nhiên + 3 gợi ý câu hỏi mẫu & xử lý phím Enter |
| `WBS-6.3` | `#41` | Hiển thị kết quả | `@quangpho09` | 4.00 | 5.00 | 9.00 | 5.50 | 0.83 | 0.69 | Trung bình | 1 màn hình hiển thị mã lỗi, dấu hiệu, nguyên nhân, các bước xử lý & Top ứng viên |
| `WBS-6.4` | `#42` | Hiển thị cảnh báo | `@quangpho09` | 3.00 | 5.00 | 8.00 | 5.17 | 0.83 | 0.69 | Trung bình | 2 khối UI nổi bật: cảnh báo `an_toan` khóa cứng & thông báo từ chối dưới ngưỡng $T_1$ |
| `WBS-6.5` | `#43` | Tối ưu hiển thị đa thiết bị | `@quangpho09` | 3.00 | 5.00 | 9.00 | 5.33 | 1.00 | 1.00 | Trung bình | Kiểm tra & tinh chỉnh CSS responsive trên 3 kích thước màn hình (`375px`, `768px`, `1440px`) |
| `WBS-7.1` | `#44` | Xây dựng Gold Set | `@quangpho09` | 8.00 | 12.00 | 19.00 | 12.50 | 1.83 | 3.36 | **Cao** | Soạn & gán nhãn 100 câu Gold Set (84 nghiệp vụ + 16 câu bẫy, ~7,5 phút/câu) |
| `WBS-7.2` | `#26` | Kiểm thử chức năng | `@thaibao138` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Chạy 15 test case chức năng đầu-cuối trên Web Demo & ghi nhận log lỗi |
| `WBS-7.3` | `#27` | Đo lường Recall@k | `@thaibao138` | 2.00 | 3.00 | 5.00 | 3.17 | 0.50 | 0.25 | Thấp | Chạy script đo tự động `Recall@1`, `Recall@3`, `Recall@5` trên 84 câu nghiệp vụ |
| `WBS-7.4` | `#45` | Đo lường MRR | `@quangpho09` | 2.00 | 3.00 | 6.00 | 3.33 | 0.67 | 0.44 | Thấp | Tính `MRR` trên 84 câu & xuất bảng `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv` |
| `WBS-7.5` | `#34` | Kiểm thử Safety Gate | `@Maiki3568` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Thử nghiệm 16 câu bẫy + đối chiếu ngưỡng $T_1=0,70$ vs $T_1=0,85$ (2h đối chiếu chéo) |
| `WBS-7.6` | `#17` | Phân tích kết quả | `@Anduc2608` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Đối chiếu 6 KPIs với mục tiêu SMART & phân tích 11 câu từ chối mơ hồ |
| `WBS-8.1` | `#35` | Sửa lỗi và tối ưu | `@Maiki3568` | 5.00 | 7.00 | 13.00 | 7.67 | 1.33 | 1.78 | Trung bình | Sửa bug phát hiện ở `WBS-7.2` & chạy hồi quy lại toàn bộ 100 câu Gold Set |
| `WBS-8.2` | `#18` | Hoàn thiện tài liệu kỹ thuật | `@Anduc2608` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Hoàn thiện tài liệu kiến trúc, Schema 16 trường & hướng dẫn cài đặt `Python venv` |
| `WBS-8.3` | `#30` | Viết báo cáo nghiên cứu | `@hoakhanh1412` | 10.00 | 14.00 | 22.00 | 14.67 | 2.00 | 4.00 | **Cao** | Biên tập báo cáo NCKH (30–40 trang, 5 chương, ~25 phút/trang) + 1h hướng dẫn template |
| `WBS-8.4` | `#46` | Chuẩn bị bảo vệ | `@quangpho09` | 6.00 | 8.00 | 13.00 | 8.50 | 1.17 | 1.36 | Trung bình | Soạn 15–20 slide bảo vệ + kịch bản demo 2 luồng (truy vấn hợp lệ & từ chối bẫy) |
| `WBS-8.5` | `#31` | Bàn giao sản phẩm | `@hoakhanh1412` | 3.00 | 5.00 | 8.00 | 5.17 | 0.83 | 0.69 | Trung bình | Kiểm tra sạch 100% tệp trong `nhom01-66httt2/`, rà lịch sử commit cá nhân của 5 thành viên |

---

## Phần 3: Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Dự Phòng

*(Lưu ý thống kê: Giá trị `Tổng E` và `Tổng phương sai` $\sum V_i$ được cộng từ từng gói ở Phần 2; độ lệch chuẩn nhóm và toàn dự án tính bằng $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$, **không cộng tuyến tính** $\sum \sigma_i$.)*

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng `E` (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.0` | `GĐ1 - 1.0 Quản lý đề tài` | 4 | 16.00 | 23.00 | 37.00 | **24.17** | 3.75 | 1.94 | Độ bất định chủ yếu ở `1.3` (họp tuần, xử lý CR và rủi ro xuyên suốt 8 tuần). |
| `2.0` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | 5 | 20.00 | 28.00 | 49.00 | **30.16** | 4.96 | 2.23 | Tập trung ở ngữ cảnh robot DENSO & tách ranh giới 3 phân hệ dữ liệu (`2.5`). |
| `3.0` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | 6 | 32.00 | 48.00 | 77.00 | **50.17** | 10.41 | 3.23 | Gói `3.5` (`704` trường dữ liệu, `V = 4.00`) và `3.2` (`V = 2.25`) chiếm rủi ro chính. |
| `4.0` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | 4 | 17.00 | 25.00 | 42.00 | **26.50** | 4.41 | 2.10 | Độ bất định vừa ở thiết kế Safety Gate (`4.4`) và luồng truy xuất (`4.2`). |
| `5.0` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | 7 | 37.00 | 55.00 | 95.00 | **58.66** | **14.55** | **3.81** | **Nhóm rủi ro kỹ thuật cao nhất** gồm 4 gói cờ Cao (`5.3`, `5.4`, `5.5`, `5.7`). |
| `6.0` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | 5 | 16.00 | 23.00 | 40.00 | **24.66** | 3.26 | 1.81 | Rủi ro thấp nhất toàn dự án vì giao diện prototype gọn nhẹ, công nghệ web quen thuộc. |
| `7.0` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | 6 | 24.00 | 36.00 | 60.00 | **37.99** | 7.05 | 2.66 | Tập trung ở việc soạn & gán nhãn 100 câu Gold Set (`7.1`, `V = 3.36`). |
| `8.0` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | 5 | 28.00 | 40.00 | 66.00 | **42.34** | 8.83 | 2.97 | Gói `8.3` (viết báo cáo NCKH 30–40 trang, `V = 4.00`) có độ bất định cao nhất GĐ3. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **42** | **190.00** | **278.00** | **466.00** | **294.65** | **57.22** | **7.56** | **Nằm trong vùng chuẩn Loại B (`280–550h`)**; $\sigma_{\text{tổng}} = \sqrt{57,22} = 7,56$ giờ. |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **44.20** | — | — | **Căn cứ chọn `15%`:** Nằm giữa dải `10%–20%`; phù hợp đề tài NCKH AI có 9 gói rủi ro cao (Embedding, Safety Gate $T_1 = 0,85$, Gold Set 100 câu, báo cáo NCKH & lịch thi cuối kỳ). |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **42** | — | — | — | **338.85** | — | — | **Vẫn thấp hơn quỹ `Available Hours = 360,00` giờ** (còn biên an toàn **`21,15` giờ**). |

---

## Phần 4: Phân Tích Khoảng Tin Cậy Thống Kê Và Xác Suất Hoàn Thành ($Z$-Score)

### 4.1. Phân tích khoảng tin cậy toàn dự án ($E_{\text{tổng}} = 294,65$ giờ; $\sigma_{\text{tổng}} = 7,56$ giờ)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 360,00` giờ) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :---: |
| **`68,26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[287,09 ; 302,21]`** | Biên trên `302,21`h < `360,00`h (dư `57,79`h) | **Đạt (rất an toàn)** |
| **`95,45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[279,52 ; 309,78]`** | Biên trên `309,78`h < `360,00`h (dư `50,22`h) | **Đạt (an toàn cao)** |
| **`99,73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[271,96 ; 317,34]`** | Biên trên `317,34`h < `360,00`h (dư `42,66`h) và < Tổng kế hoạch `338,85`h | **Đạt (khả thi toàn diện)** |

### 4.2. Phân tích Đường găng (Critical Path) theo ngân sách giờ công (`person-hours`) và $Z$-score

Chuỗi gói công việc phụ thuộc tuần tự dài nhất (Đường găng — Critical Path) xác định theo cột `Depends on` trong `02_bang_anh_xa_wbs_issues.md` gồm **21 gói nối tiếp**:

`WBS-1.1` → `WBS-2.1` → `WBS-2.5` → `WBS-3.1` → `WBS-3.2` → `WBS-3.3` → `WBS-3.5` → `WBS-3.6` → `WBS-5.1` → `WBS-5.3` → `WBS-5.4` → `WBS-5.5` → `WBS-5.6` → `WBS-5.7` → `WBS-7.5` → `WBS-7.6` → `WBS-8.1` → `WBS-8.3` → `WBS-8.4` → `WBS-8.5` → `WBS-1.4`

- **Tổng nỗ lực kỳ vọng đường găng:** $E_{CP} = \sum_{i \in CP} E_i = \mathbf{169,34}$ **giờ công**
- **Tổng phương sai đường găng:** $\sum_{i \in CP} V_i = \mathbf{36,32}$
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{36,32} = \mathbf{6,03}$ **giờ công**

*(Lưu ý phương pháp: Chỉ số $Z$ dưới đây đánh giá xác suất **hoàn thành trong ngân sách giờ công đường găng (`person-hours`)**, không đồng nhất trực tiếp với số ngày lịch `calendar days`.)*

| Kịch bản ngân sách nỗ lực ($T$) | Công thức $Z = (T - E_{CP}) / \sigma_{CP}$ | Giá trị $Z$ | Xác suất $P(X \le T)$ | Kết luận |
| :--- | :--- | :---: | :---: | :--- |
| **Kịch bản 1:** Đường găng kèm dự phòng `10%` ($T = 186,27$h) | $(186,27 - 169,34) / 6,03$ | **`+2,81`** | **`99,75%`** | Rất khả thi trong giới hạn giờ công nếu kiểm soát tốt 9 gói rủi ro cao. |
| **Kịch bản 2:** Đường găng kèm dự phòng chuẩn `15%` ($T = 194,74$h) | $(194,74 - 169,34) / 6,03$ | **`+4,21`** | **`> 99,99%`** | Bảo đảm hoàn thành an toàn trong ngân sách nỗ lực đường găng. |
| **Kịch bản 3:** Toàn dự án so với ngưỡng tối ưu `85%` quỹ giờ ($T = 306,00$h) | $(306,00 - 294,65) / 7,56$ | **`+1,50`** | **`93,32%`** | Sau cân bằng tải, 5/5 thành viên đều nằm trong vùng Tối ưu (`80,56%–83,33%`). |

---

## Phần 5: Danh Sách Gói Rủi Ro Cao (`sigma >= 1,50`h hoặc `P - O >= 9`h) Và Biện Pháp Giảm Thiểu

Có **09 gói công việc** vượt ngưỡng cảnh báo rủi ro Cao cần kiểm soát đặc biệt:

| Mã WBS | Issue | Tên gói công việc | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :--- | ---: | ---: | :--- | :--- |
| `WBS-3.5` | `#21` | Chuẩn hóa 44 sự cố | 12.00 | **2.00** | Khối lượng lớn (`44 × 16 = 704` trường JSON/CSV), dễ thiếu từ đồng nghĩa hiện trường hoặc lệch Schema. | `An` ghép cặp `Pair Work` `10,00h` cùng `Bảo`; chạy script tự động kiểm định `jsonschema`. |
| `WBS-5.3` | `#23` | Xây dựng tìm kiếm ngữ nghĩa | 12.00 | **2.00** | Máy RAM `8 GB` có thể chạy `sentence-transformers` chậm; cần tinh chỉnh mô hình đa ngôn ngữ. | Spike sớm bằng mô hình nhẹ / Colab Free; `Pair Work` `Bảo ↔ Hiếu` (`3,00h`) xóa `SPOF-01`. |
| `WBS-8.3` | `#30` | Viết báo cáo nghiên cứu | 12.00 | **2.00** | Báo cáo dài `30–40` trang (5 chương), dễ kéo dài thời gian biên tập cận thi cuối kỳ. | Kéo sớm dàn ý chương 1–2 sang Tuần 6 (`2,00h`); `An` hỗ trợ `4,00h` tổng hợp số liệu & KPI. |
| `WBS-5.7` | `#40` | Tích hợp các thành phần | 11.00 | **1.83** | Xung đột phiên bản thư viện Python giữa 5 máy hoặc lỗi contract JSON giữa Backend & UI. | Khóa `requirements.txt` + `venv`; kiểm thử tích hợp trên tối thiểu 02 máy trước khi chốt. |
| `WBS-7.1` | `#44` | Xây dựng Gold Set | 11.00 | **1.83** | Thiết kế 16 câu bẫy ngoài phạm vi (Aftermarket, câu mơ hồ) cần sắc nét để kiểm chứng $T_1 = 0,85$. | Kéo sớm thu thập câu hỏi thô sang Tuần 2 (`7,00h`); `An` rà soát `0,50h` câu bẫy. |
| `WBS-1.3` | `#9` | Theo dõi và kiểm soát | 9.00 | **1.50** | Phát sinh Change Request đột xuất, rủi ro tiến độ & lịch thi cuối kỳ suốt 8 tuần. | Duy trì họp tuần ngắn & quy trình 6 bước CCB tại `05_kiem_soat_thay_doi_pham_vi.md`. |
| `WBS-3.2` | `#4` | Trích xuất thông tin sự cố | 9.00 | **1.50** | Tài liệu gốc manual dài, thuật ngữ robot DENSO khó phân loại dấu hiệu/nguyên nhân. | Đối chiếu chéo nguồn công khai DENSO Robotics ngay khi bóc tách; tách rõ Phân hệ 3. |
| `WBS-5.4` | `#24` | Kết hợp và xếp hạng kết quả | 9.00 | **1.50** | Tối ưu trọng số kết hợp `rank-bm25` + `sentence-transformers` phụ thuộc kết quả `5.2`, `5.3`. | Chạy lưới tham số tự động nhỏ; giãn `3,50h` tinh chỉnh cuối sang đầu GĐ3 (`14–16/12`). |
| `WBS-5.5` | `#33` | Xây dựng Safety Gate | 9.00 | **1.50** | Hiệu chỉnh ngưỡng $T_1 = 0,85$ cần lặp lại để đạt `0%` vi phạm mà giữ `Recall@1` cao. | `An` hỗ trợ `4,50h` rà soát điều kiện `an_toan` & `da_duyet`; `Phố` làm `Backup`. |

---

## Phần 6: Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

| Mã | Tiêu chí kiểm tra (`NHIỆM VỤ BỔ SUNG PERT`) | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| **`P01`** | Bao phủ 100% gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues; không đưa Out-of-Scope vào bảng. | `[x]` | **Phần 2**: đủ `42/42` gói (`WBS-1.1`–`8.5`) kèm **42/42 mã Issue thật** (`#3`–`#46`); loại trừ `9` Out-of-Scope tại **Mục 1.3**. |
| **`P02`** | Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ). | `[x]` | **Mục 1.3** & **Phần 2**: `1.3`, `3.1`–`3.6`, `5.7`, `7.1`–`7.6`, `8.1`–`8.4`. |
| **`P03`** | 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng. | `[x]` | **Phần 2**: 42/42 dòng có $O < M < P$ với phân phối lệch phải thực tế ($P - M > M - O$), `0` dòng dùng tỷ lệ đối xứng `±20%`. |
| **`P04`** | 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$. | `[x]` | **Phần 2**: kiểm chứng tự động bằng script PowerShell (`0` lỗi sai số). |
| **`P05`** | 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được. | `[x]` | **Phần 2**: cột cuối ghi định lượng cụ thể (`44` lỗi, `704` trường, `100` câu Gold Set, `8` buổi họp, `15` test case, `30–40` trang báo cáo, `15–20` slide...). |
| **`P06`** | Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học. | `[x]` | **Phần 3**: tổng hợp đủ `1.0`–`8.0` cộng đúng bằng **`294,65`** giờ công cơ sở (vùng chuẩn Loại B `280–550h`). |
| **`P07`** | Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$). | `[x]` | **Phần 3**: cộng phương sai $\sum V_i = 57,22 \Rightarrow \sigma_{\text{tổng}} = \sqrt{57,22} = 7,56$ giờ. |
| **`P08`** | Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ. | `[x]` | **Phần 3**: tách riêng dòng `Contingency Reserve 15% = 44,20` giờ (`338,85h` tổng kế hoạch `< 360,00h` khả dụng). |
| **`P09`** | Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn. | `[x]` | **Phần 2** (cột `Cảnh báo rủi ro`) & **Phần 5** (`09` gói rủi ro Cao + biện pháp chi tiết). |
| **`P10`** | Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`. | `[~]` | Đã đồng bộ sang toàn bộ 7 file Task 03 (`294,65h` / `360,00h` / `BAC = 36.315.160 VNĐ`); **cần cập nhật lại trường `Estimate` (`round(E)`) trên GitHub Project** `https://github.com/users/hoakhanh1412/projects/3`. |
