# 02. Báo Cáo Ước Lượng PERT Ba Điểm Và Phân Tích Thống Kê Rủi Ro (WBS Cấp 3)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Link GitHub Project (Public):** `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`)
- **Tài liệu đầu vào & đồng bộ:**
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md`
  - `01_co_cau_va_nang_luc_nguon_luc.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `05_du_toan_chi_phi_va_ha_tang.md`
- **Ngày chuẩn hóa:** 16/12/2026 — **Phiên bản:** v2.0 *(làm mới toàn bộ theo Nhiệm vụ bổ sung `[task03-pert]`)*

---

## Phần 1: Quy Ước Tính Toán, Kiểm Soát Công Việc Ẩn Và Ngưỡng Cảnh Báo

### 1.1. Công thức và quy tắc chuẩn hóa thống kê

Với mỗi gói công việc WBS Cấp 3 thuộc phạm vi **In-Scope** (đơn vị: **giờ công — `person-hours`**):

1. **Ràng buộc cận (không dùng gán đối xứng `M ± 20%`):**
   $$0 < O_i \le M_i \le P_i$$
   Các gói công việc kỹ thuật, chuẩn hóa dữ liệu, tích hợp và kiểm thử an toàn có phân phối **lệch phải (right-skewed: $P_i - M_i > M_i - O_i$)** phản ánh đúng rủi ro thực tế nên $E_i > M_i$.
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
   - Mọi giá trị $E_i$, $\sigma_i$, $V_i$ trong bảng tính giữ **02 chữ số thập phân** (`54,00`, `220,33`, `34,54`...).
   - Khi cập nhật trường `Estimate` (kiểu `Number`) trên GitHub Projects, quy tròn có kiểm soát về **số nguyên giờ gần nhất (`round(E_i)`)**, đồng thời giữ nguyên giá trị $E_i$ chính xác trong tài liệu PERT và bảng đánh giá tải (`03_danh_gia_va_can_bang_nguon_luc.md`).

### 1.2. Ngưỡng cảnh báo rủi ro (`sigma` & biên độ `P - O`)

| Mức cảnh báo | Điều kiện phân loại | Ý nghĩa & Hành động yêu cầu |
| :---: | :--- | :--- |
| **Cao** | $\sigma_i \ge 1,30$ giờ **hoặc** $(P_i - O_i) \ge 8$ giờ | Gói bất định lớn, bắt buộc liệt kê tại **Phần 5**, bố trí `Pair Work` / `Backup` và theo dõi sát trên Board. |
| **Trung bình** | $0,80 \le \sigma_i < 1,30$ giờ | Có rủi ro kỹ thuật/phối hợp ở mức vừa; rà soát định kỳ tại buổi họp tuần (`WBS-1.3`). |
| **Thấp** | $\sigma_i < 0,80$ giờ | Công việc ổn định, có biểu mẫu/tài liệu rõ ràng. |

### 1.3. Kiểm chứng độ bao phủ 6 nhóm công việc ẩn (`P02`) & loại trừ Out-of-Scope (`P01`)

- **Bao phủ 100% 42/42 gói In-Scope** (`WBS-1.1` đến `WBS-8.5`), trong đó bao gồm đủ **06 nhóm công việc ẩn**:
  1. *Họp định kỳ & quản lý rủi ro/thay đổi:* `WBS-1.3` (`#9`).
  2. *Thu thập, làm sạch & chuẩn hóa dữ liệu:* `WBS-3.1`–`3.6` (`#7`, `#4`, `#19`, `#20`, `#21`, `#6`) và gán nhãn Gold Set `WBS-7.1` (`#44`).
  3. *Tích hợp thành phần:* `WBS-5.7` (`#40`).
  4. *Kiểm thử, bug fixing & sửa tài liệu:* `WBS-7.2`–`7.6` (`#26`, `#27`, `#45`, `#34`, `[#id]`) và `WBS-8.1` (`#35`).
  5. *Viết báo cáo nghiên cứu NCKH & tài liệu kỹ thuật:* `WBS-8.2` (`[#id]`), `WBS-8.3` (`#30`).
  6. *Chuẩn bị slide & kịch bản bảo vệ:* `WBS-8.4` (`#46`).
- **Tuyệt đối loại trừ 09 hạng mục Out-of-Scope** (không ước lượng, không tính vào bảng dưới; bao gồm Phân hệ 3 Aftermarket đã bác bỏ tại `[CR-01]` Issue `#36`).
- **Đã trích `12,00` giờ đào tạo/tự nghiên cứu Gap/SPOF** từ `01_co_cau_va_nang_luc_nguon_luc.md` Mục 4.3 vào các gói `WBS-2.1`, `3.1`, `4.4`, `5.3`, `5.6`, `8.3` (phản ánh trực tiếp qua giá trị `M` và biên độ lệch phải `P`).

---

## Phần 2: Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (42/42 Gói Công Việc)

*(Ghi chú mã Issue: Các gói của Hòa, Bảo, Hiếu, Phố và `#12`, `#15` của An lấy theo thực tế trong `02_bang_anh_xa_wbs_issues.md` và `03_phan_cong_va_can_bang_tai.md`; các gói còn lại của An đang ký hiệu `[#id]` theo bảng gốc sẽ được điền số Issue thực tế sau khi rà soát đồng bộ.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `WBS-1.1` | `#10` | Khởi động đề tài | `@hoakhanh1412` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Chốt 1 đề cương NCKH, cập nhật `danhsachnhom.md` 5 thành viên & 9 Stakeholders |
| `WBS-1.2` | `#5` | Lập kế hoạch | `@hoakhanh1412` | 4.00 | 6.00 | 9.00 | 6.17 | 0.83 | 0.69 | Trung bình | Lập cây WBS 42 gói, ma trận RACI 5 người & cấu hình 8 Milestones trên GitHub |
| `WBS-1.3` | `#9` | Theo dõi và kiểm soát | `@hoakhanh1412` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | 8 buổi họp tuần (0,5h/buổi) + xử lý 3 CR (`CR-001`..`CR-003`) & rà rủi ro định kỳ |
| `WBS-1.4` | `#11` | Tổng kết | `@hoakhanh1412` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Đối soát 7 sản phẩm bàn giao Task 01–03 & kiểm tra đóng 42 Issues trên Project |
| `WBS-2.1` | `[#id]` | Khảo sát bài toán | `@Anduc2608` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Đọc 5 tài liệu DENSO Robotics mở + trích 4h nghiên cứu ngữ cảnh dòng VS/HS/HM/VP/XR |
| `WBS-2.2` | `#12` | Xác định người dùng | `@Anduc2608` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Phân tích 3 nhóm người dùng (vận hành, bảo trì, kỹ sư) & giới hạn tình huống giả lập |
| `WBS-2.3` | `[#id]` | Phân tích yêu cầu chức năng | `@Anduc2608` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Đặc tả 6 nhóm chức năng lõi (nhập tự nhiên, truy xuất, nguồn, cảnh báo, từ chối) |
| `WBS-2.4` | `[#id]` | Phân tích yêu cầu phi chức năng | `@Anduc2608` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Đặc tả 4 ràng buộc: Zero Hallucination, NDA DENSO, responsive, tốc độ phản hồi |
| `WBS-2.5` | `#15` | Xác định phạm vi dữ liệu | `@Anduc2608` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | Phân tách ranh giới 3 phân hệ (Phân hệ 1 cốt lõi, Phân hệ 2 đối chứng, Phân hệ 3 Aftermarket) |
| `WBS-3.1` | `#7` | Thu thập tài liệu nguồn | `@Maiki3568` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Tổng hợp tài liệu mở DENSO Robotics (13 nhóm thiết bị, RC7/RC7M/RC8/RC8A) + lọc NDA |
| `WBS-3.2` | `#4` | Trích xuất thông tin sự cố | `@Maiki3568` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | Bóc tách 44 mã lỗi, dấu hiệu, nguyên nhân, bước xử lý & lưu ý hiện trường từ manual |
| `WBS-3.3` | `#19` | Làm sạch dữ liệu | `@thaibao138` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Khử trùng lặp 44 bản ghi thô, chuẩn hóa thuật ngữ qua 3 bước làm sạch & 2 lần rà lỗi |
| `WBS-3.4` | `#20` | Thiết kế cấu trúc dữ liệu | `@thaibao138` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Thiết kế JSON Schema 16 trường (`ban-ghi-loi.schema.json`), khóa cứng trường `an_toan` |
| `WBS-3.5` | `#21` | Chuẩn hóa 44 sự cố | `@thaibao138` | 6.00 | 8.00 | 15.00 | 8.83 | 1.50 | 2.25 | **Cao** | Chuẩn hóa 44 bản ghi JSON/CSV (44 × 16 = 704 trường dữ liệu) & gán từ đồng nghĩa hiện trường |
| `WBS-3.6` | `#6` | Kiểm tra và duyệt dữ liệu | `@Maiki3568` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Chạy script kiểm định Schema 44/44 bản ghi & phê duyệt trạng thái `da_duyet` + `an_toan` |
| `WBS-4.1` | `#28` | Thiết kế kiến trúc tổng thể | `@hoakhanh1412` | 4.00 | 6.00 | 9.00 | 6.17 | 0.83 | 0.69 | Trung bình | Thiết kế 4 lớp (UI, Hybrid Retrieval, Kho JSON 44 lỗi, Safety Gate) & sơ đồ luồng |
| `WBS-4.2` | `[#id]` | Thiết kế quy trình truy xuất | `@Anduc2608` | 4.00 | 6.00 | 10.00 | 6.33 | 1.00 | 1.00 | Trung bình | Thiết kế luồng 5 bước truy vấn, kết hợp điểm từ vựng/ngữ nghĩa & nhánh từ chối |
| `WBS-4.3` | `#38` | Thiết kế giao diện | `@quangpho09` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | Thiết kế 4 màn hình/thành phần UI (trang chính, ô nhập, thẻ kết quả, khối cảnh báo) |
| `WBS-4.4` | `#3` | Thiết kế cơ chế kiểm soát | `@Maiki3568` | 4.00 | 6.00 | 11.00 | 6.50 | 1.17 | 1.36 | Trung bình | Đặc tả Safety Gate $T_1 = 0,85$, lọc `da_duyet`, khóa cứng `an_toan` + 2h thử nghiệm ngưỡng |
| `WBS-5.1` | `#32` | Xây dựng chức năng nạp dữ liệu | `@Maiki3568` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | 1 module Python nạp JSON/CSV 44 lỗi, validate 16 trường Schema & lọc `da_duyet` |
| `WBS-5.2` | `#22` | Xây dựng tìm kiếm từ khóa | `@thaibao138` | 4.00 | 5.00 | 9.00 | 5.50 | 0.83 | 0.69 | Trung bình | 1 module BM25/TF-IDF đánh chỉ mục 44 bản ghi (mã lỗi, `dau_hieu`, `luu_y_tho`) |
| `WBS-5.3` | `#23` | Xây dựng tìm kiếm ngữ nghĩa | `@thaibao138` | 5.00 | 7.00 | 15.00 | 8.00 | 1.67 | 2.78 | **Cao** | 1 module Semantic Embedding (chạy thử Colab/CPU + 3h `Pair Work` chia sẻ code mẫu) |
| `WBS-5.4` | `#24` | Kết hợp và xếp hạng kết quả | `@thaibao138` | 3.00 | 5.00 | 11.00 | 5.67 | 1.33 | 1.78 | **Cao** | 1 module Hybrid Retrieval & Semantic Reranking, tinh chỉnh trọng số Top-1/Top-3 |
| `WBS-5.5` | `#33` | Xây dựng Safety Gate | `@Maiki3568` | 4.00 | 6.00 | 13.00 | 6.83 | 1.50 | 2.25 | **Cao** | 1 module Safety Gate ngưỡng $T_1 = 0,85$ chống hallucination & chặn truy vấn ngoài phạm vi |
| `WBS-5.6` | `#39` | Xây dựng chức năng trả lời | `@quangpho09` | 3.00 | 4.00 | 8.00 | 4.50 | 0.83 | 0.69 | Trung bình | 1 module sinh kết quả bám nguồn 100%, đính kèm `nguon.*` & giữ nguyên `an_toan` |
| `WBS-5.7` | `#40` | Tích hợp các thành phần | `@quangpho09` | 4.00 | 6.00 | 12.00 | 6.67 | 1.33 | 1.78 | **Cao** | Tích hợp end-to-end 6 module Python + UI Web & xử lý đồng bộ thư viện trên 5 máy |
| `WBS-6.1` | `#29` | Thiết kế trang chính | `@hoakhanh1412` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | 1 trang chính giới thiệu phạm vi robot DENSO & thông báo lưu ý tham khảo an toàn |
| `WBS-6.2` | `#25` | Xây dựng ô nhập câu hỏi | `@thaibao138` | 3.00 | 4.00 | 6.00 | 4.17 | 0.50 | 0.25 | Thấp | 1 thành phần nhập truy vấn tự nhiên + 3 gợi ý câu hỏi mẫu & xử lý phím Enter |
| `WBS-6.3` | `#41` | Hiển thị kết quả | `@quangpho09` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | 1 màn hình hiển thị mã lỗi, dấu hiệu, nguyên nhân, các bước xử lý & Top ứng viên |
| `WBS-6.4` | `#42` | Hiển thị cảnh báo | `@quangpho09` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | 2 khối UI nổi bật: cảnh báo `an_toan` khóa cứng & thông báo từ chối khi dưới ngưỡng $T_1$ |
| `WBS-6.5` | `#43` | Tối ưu hiển thị đa thiết bị | `@quangpho09` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Kiểm tra & tinh chỉnh CSS responsive trên 3 kích thước màn hình (`375px`, `768px`, `1440px`) |
| `WBS-7.1` | `#44` | Xây dựng Gold Set | `@quangpho09` | 5.00 | 7.00 | 13.00 | 7.67 | 1.33 | 1.78 | **Cao** | Soạn & gán nhãn 100 câu Gold Set (84 câu nghiệp vụ + 16 câu bẫy Aftermarket/mơ hồ) |
| `WBS-7.2` | `#26` | Kiểm thử chức năng | `@thaibao138` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Chạy 15 test case chức năng đầu-cuối trên Web Demo & ghi nhận log lỗi |
| `WBS-7.3` | `#27` | Đo lường Recall@k | `@thaibao138` | 1.00 | 2.00 | 4.00 | 2.17 | 0.50 | 0.25 | Thấp | Chạy script đo tự động `Recall@1`, `Recall@3`, `Recall@5` trên 84 câu nghiệp vụ |
| `WBS-7.4` | `#45` | Đo lường MRR | `@quangpho09` | 2.00 | 3.00 | 5.00 | 3.17 | 0.50 | 0.25 | Thấp | Tính `MRR` trên 84 câu & xuất bảng `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv` |
| `WBS-7.5` | `#34` | Kiểm thử Safety Gate | `@Maiki3568` | 3.00 | 4.00 | 8.00 | 4.50 | 0.83 | 0.69 | Trung bình | Thử nghiệm 16 câu bẫy + đối chiếu ngưỡng $T_1=0,70$ vs $T_1=0,85$ (2h đối chiếu chéo) |
| `WBS-7.6` | `[#id]` | Phân tích kết quả | `@Anduc2608` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Đối chiếu 6 KPIs với mục tiêu SMART & phân tích 11 câu từ chối mơ hồ |
| `WBS-8.1` | `#35` | Sửa lỗi và tối ưu | `@Maiki3568` | 3.00 | 4.00 | 9.00 | 4.67 | 1.00 | 1.00 | Trung bình | Sửa bug phát hiện ở `WBS-7.2` & chạy hồi quy lại toàn bộ 100 câu Gold Set |
| `WBS-8.2` | `[#id]` | Hoàn thiện tài liệu kỹ thuật | `@Anduc2608` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Hoàn thiện tài liệu kiến trúc, Schema 16 trường & hướng dẫn cài đặt `Python venv` |
| `WBS-8.3` | `#30` | Viết báo cáo nghiên cứu | `@hoakhanh1412` | 5.00 | 6.00 | 10.00 | 6.50 | 0.83 | 0.69 | Trung bình | Biên tập báo cáo NCKH (~30–40 trang, 5 chương) + 1h hướng dẫn template cho nhóm |
| `WBS-8.4` | `#46` | Chuẩn bị bảo vệ | `@quangpho09` | 4.00 | 5.00 | 8.00 | 5.33 | 0.67 | 0.44 | Thấp | Soạn 15–20 slide bảo vệ + kịch bản demo 2 luồng (truy vấn hợp lệ & từ chối bẫy) |
| `WBS-8.5` | `#31` | Bàn giao sản phẩm | `@hoakhanh1412` | 3.00 | 4.00 | 7.00 | 4.33 | 0.67 | 0.44 | Thấp | Kiểm tra sạch 100% tệp trong `nhom01-66httt2/`, rà lịch sử commit cá nhân của 5 thành viên |

---

## Phần 3: Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Dự Phòng

*(Lưu ý thống kê: Giá trị `Tổng E` và `Tổng phương sai` $\sum V_i$ được cộng từ từng gói ở Phần 2; độ lệch chuẩn nhóm và toàn dự án tính bằng $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$, **không cộng tuyến tính** $\sum \sigma_i$.)*

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng `E` (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.0` | `GĐ1 - 1.0 Quản lý đề tài` | 4 | 14.00 | 20.00 | 32.00 | **21.01** | 2.55 | 1.60 | Độ bất định vừa ở `1.3` do xử lý Change Request và theo dõi xuyên suốt 8 tuần. |
| `2.0` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | 5 | 18.00 | 26.00 | 44.00 | **27.66** | 4.05 | 2.01 | Tập trung vào phân tích ngữ cảnh robot DENSO & tách ranh giới 3 phân hệ dữ liệu (`2.5`). |
| `3.0` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | 6 | 23.00 | 32.00 | 56.00 | **34.49** | 5.74 | 2.40 | Gói `3.5` (chuẩn hóa 44 sự cố × 16 trường) chiếm rủi ro lớn nhất nhóm này (`V = 2.25`). |
| `4.0` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | 4 | 15.00 | 22.00 | 36.00 | **23.17** | 3.30 | 1.82 | Độ bất định vừa ở thiết kế Safety Gate (`4.4`) và luồng truy xuất (`4.2`). |
| `5.0` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | 7 | 26.00 | 37.00 | 74.00 | **41.34** | **10.22** | **3.20** | **Nhóm rủi ro kỹ thuật cao nhất** ($\sum V = 10.22$) gồm 4 gói cờ Cao (`5.3`, `5.4`, `5.5`, `5.7`). |
| `6.0` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | 5 | 15.00 | 20.00 | 33.00 | **21.33** | 1.82 | 1.35 | Rủi ro thấp nhất toàn dự án vì giao diện prototype gọn nhẹ, công nghệ thuần web quen thuộc. |
| `7.0` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | 6 | 17.00 | 24.00 | 44.00 | **26.17** | 3.85 | 1.96 | Tập trung ở việc thiết kế & gán nhãn đủ 100 câu Gold Set (`7.1`, `V = 1.78`) đúng thực tế. |
| `8.0` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | 5 | 18.00 | 23.00 | 41.00 | **25.16** | 3.01 | 1.73 | Rủi ro vừa ở `8.1` (sửa lỗi & test hồi quy) và áp lực thời gian cận thi cuối kỳ. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **42** | **146.00** | **204.00** | **360.00** | **220.33** | **34.54** | **5.88** | **$\sigma_{\text{tổng}} = \sqrt{34,54} = 5,88$ giờ** (so với $270,00$h khả dụng). |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **33.05** | — | — | **Căn cứ chọn `15%`:** Nằm giữa dải `10%–20%`; phù hợp đề tài NCKH AI có 6 gói rủi ro cao (Embedding, Safety Gate $T_1 = 0,85$, Gold Set 100 câu, lịch thi cuối kỳ) nhưng dữ liệu gọn nhẹ (44 lỗi). |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **42** | — | — | — | **253.38** | — | — | **Vẫn thấp hơn quỹ `Available Hours = 270,00` giờ** (còn biên an toàn **`16,62` giờ**). |

---

## Phần 4: Phân Tích Khoảng Tin Cậy Thống Kê Và Xác Suất Hoàn Thành ($Z$-Score)

### 4.1. Phân tích khoảng tin cậy toàn dự án ($E_{\text{tổng}} = 220,33$ giờ; $\sigma_{\text{tổng}} = 5,88$ giờ)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 270,00` giờ) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :---: |
| **`68,26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[214,45 ; 226,21]`** | Biên trên `226,21`h < `270,00`h (dư `43,79`h) | **Đạt (rất an toàn)** |
| **`95,45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[208,57 ; 232,09]`** | Biên trên `232,09`h < `270,00`h (dư `37,91`h) | **Đạt (an toàn cao)** |
| **`99,73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[202,69 ; 237,97]`** | Biên trên `237,97`h < `270,00`h (dư `32,03`h) và < Tổng kế hoạch `253,38`h | **Đạt (khả thi toàn diện)** |

### 4.2. Phân tích Đường găng (Critical Path) và xác suất hoàn thành đúng hạn ($Z$-score)

Chuỗi gói công việc phụ thuộc tuần tự dài nhất (Đường găng — Critical Path) xác định theo cột `Depends on` trong `02_bang_anh_xa_wbs_issues.md` gồm **21 gói nối tiếp**:

`WBS-1.1` → `WBS-2.1` → `WBS-2.5` → `WBS-3.1` → `WBS-3.2` → `WBS-3.3` → `WBS-3.5` → `WBS-3.6` → `WBS-5.1` → `WBS-5.3` → `WBS-5.4` → `WBS-5.5` → `WBS-5.6` → `WBS-5.7` → `WBS-7.5` → `WBS-7.6` → `WBS-8.1` → `WBS-8.3` → `WBS-8.4` → `WBS-8.5` → `WBS-1.4`

- **Tổng nỗ lực kỳ vọng trên đường găng:** $E_{CP} = \sum_{i \in CP} E_i = \mathbf{116,83}$ **giờ công**
- **Tổng phương sai đường găng:** $\sum_{i \in CP} V_i = \mathbf{21,39}$
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{21,39} = \mathbf{4,62}$ **giờ công**

Đánh giá chỉ số chuẩn hóa $Z = \frac{T - E_{CP}}{\sigma_{CP}}$ với các ngưỡng ngân sách nỗ lực mục tiêu $T$:

| Kịch bản mục tiêu ($T$) | Công thức $Z = (T - E_{CP}) / \sigma_{CP}$ | Giá trị $Z$ | Xác suất hoàn thành $P(X \le T)$ | Kết luận |
| :--- | :--- | :---: | :---: | :--- |
| **Kịch bản 1:** Đường găng kèm dự phòng `10%` ($T = 128,51$h) | $(128,51 - 116,83) / 4,62$ | **`+2,53`** | **`99,43%`** | Rất khả thi nếu kiểm soát tốt tiến độ 6 gói rủi ro cao. |
| **Kịch bản 2:** Đường găng kèm dự phòng chuẩn `15%` ($T = 134,35$h) | $(134,35 - 116,83) / 4,62$ | **`+3,79`** | **`> 99,99%`** | Bảo đảm hoàn thành đúng hạn mốc bảo vệ `27/12/2026`. |
| **Kịch bản 3:** Toàn dự án so với giới hạn tối ưu `85%` quỹ giờ ($T = 229,50$h) | $(229,50 - 220,33) / 5,88$ | **`+1,56`** | **`94,06%`** | Đạt ngưỡng an toàn tải; sau cân bằng, toàn bộ thành viên đều `<= 85%`. |

---

## Phần 5: Danh Sách Gói Rủi Ro Cao (`sigma >= 1,30`h hoặc `P - O >= 8`h) Và Biện Pháp Giảm Thiểu

Có **06 gói công việc** vượt ngưỡng cảnh báo rủi ro Cao cần kiểm soát đặc biệt:

| Mã WBS | Issue | Tên gói công việc | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :--- | ---: | ---: | :--- | :--- |
| `WBS-5.3` | `#23` | Xây dựng tìm kiếm ngữ nghĩa | 10.00 | **1.67** | Máy RAM `8 GB` có thể chạy embedding chậm; cần tinh chỉnh mô hình phù hợp câu hỏi tiếng Việt/mã lỗi kỹ thuật DENSO. | Spike sớm bằng mô hình embedding nhẹ; tính vector trước trên Google Colab Free; `Pair Work` `Bảo ↔ Hiếu` (`2,00h`) xóa SPOF. |
| `WBS-3.5` | `#21` | Chuẩn hóa 44 sự cố | 9.00 | **1.50** | Khối lượng lớn (`44 × 16 = 704` trường), dễ thiếu từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`) hoặc sai Schema. | `An` (`BA`) ghép cặp `Pair Work` `6,00h` cùng `Bảo`; dùng script Python tự kiểm định Schema 16 trường ngay khi nhập liệu. |
| `WBS-5.5` | `#33` | Xây dựng Safety Gate | 9.00 | **1.50** | Hiệu chỉnh ngưỡng $T_1 = 0,85$ đòi hỏi thử nghiệm lặp để đạt `0%` mất an toàn mà không làm tụt mạnh `Recall@1`. | `An` & `Bảo` hỗ trợ rà soát NDA và chạy thử ngưỡng; kiểm chứng khóa cứng `da_duyet` & `an_toan`; `Phố` đóng vai trò `Backup`. |
| `WBS-5.4` | `#24` | Kết hợp và xếp hạng kết quả | 8.00 | **1.33** | Tối ưu trọng số kết hợp BM25/TF-IDF và Semantic Reranking phụ thuộc kết quả `5.2` và `5.3`. | Áp dụng lưới tham số nhỏ chạy tự động trên tập mẫu; `Hiếu` review chéo logic xếp hạng (`Pair Work`). |
| `WBS-5.7` | `#40` | Tích hợp các thành phần | 8.00 | **1.33** | Xung đột phiên bản thư viện Python giữa 5 máy cá nhân hoặc lỗi định dạng dữ liệu giữa Backend và UI. | Khóa cứng `requirements.txt` + dùng `venv`; test tích hợp trước trên ít nhất 02 máy; chuẩn hóa contract JSON đầu ra từ `WBS-5.6`. |
| `WBS-7.1` | `#44` | Xây dựng Gold Set | 8.00 | **1.33** | Thiết kế 16 câu bẫy ngoài phạm vi (Aftermarket, câu hỏi mơ hồ) cần sắc nét để thử được ngưỡng $T_1 = 0,85$. | Kéo sớm bước thu thập câu hỏi thô từ Tuần 2 (`4,67h`); `An` (`BA`) & `Hiếu` rà chéo độ phủ 13 nhóm thiết bị trước khi đóng bộ 100 câu. |

---

## Phần 6: Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

| Mã | Tiêu chí kiểm tra (`NHIỆM VỤ BỔ SUNG PERT`) | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| **`P01`** | Bao phủ 100% gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues; không đưa Out-of-Scope vào bảng. | `[x]` | **Phần 2**: đủ `42/42` gói (`WBS-1.1`–`8.5`) khớp `02_bang_anh_xa_wbs_issues.md`; loại trừ `9` Out-of-Scope tại **Mục 1.3**. |
| **`P02`** | Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ). | `[x]` | **Mục 1.3** & **Phần 2**: `1.3`, `3.1`–`3.6`, `5.7`, `7.1`–`7.6`, `8.1`–`8.4`. |
| **`P03`** | 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng. | `[x]` | **Phần 2**: 42/42 dòng có $O < M < P$ với phân phối lệch phải thực tế ($P - M > M - O$), `0` dòng dùng tỷ lệ đối xứng `±20%`. |
| **`P04`** | 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$. | `[x]` | **Phần 2**: đã kiểm chứng chính xác 2 chữ số thập phân bằng script tính toán. |
| **`P05`** | 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được. | `[x]` | **Phần 2**: cột cuối ghi định lượng cụ thể (`44` lỗi, `16` trường, `100` câu Gold Set, `8` buổi họp, `15` test case, `30–40` trang báo cáo, `15–20` slide...). |
| **`P06`** | Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học. | `[x]` | **Phần 3**: tổng hợp đủ `1.0`–`8.0` cộng đúng bằng `220,33` giờ công cơ sở. |
| **`P07`** | Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$). | `[x]` | **Phần 3**: cộng phương sai $\sum V_i = 34,54 \Rightarrow \sigma_{\text{tổng}} = \sqrt{34,54} = 5,88$ giờ. |
| **`P08`** | Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ. | `[x]` | **Phần 3**: tách riêng dòng `Contingency Reserve 15% = 33,05` giờ kèm giải thích căn cứ (`253,38h` tổng kế hoạch). |
| **`P09`** | Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn. | `[x]` | **Phần 2** (cột `Cảnh báo rủi ro`) & **Phần 5** (6 gói rủi ro Cao + biện pháp chi tiết). |
| **`P10`** | Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`. | `[~]` | Đã đồng bộ số liệu sang `03_danh_gia_va_can_bang_nguon_luc.md` (`220,33h`) và `05_du_toan_chi_phi_va_ha_tang.md`; **cần cập nhật lại `Estimate`** trên GitHub Project (`WBS-3.5` → `9`, `WBS-5.3` → `8`, `WBS-5.4` → `6`, `WBS-5.5` → `7`, `WBS-5.7` → `7`, `WBS-7.1` → `8`, `WBS-8.1` → `5`, `WBS-8.3` → `6`...) ngay khi push. |
