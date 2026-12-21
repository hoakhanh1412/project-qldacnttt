# 01. QUAN HỆ PHỤ THUỘC (PDM), QUY ĐỔI EFFORT – DURATION VÀ THỜI LƯỢNG WBS CẤP 3

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm:** `nhom01-66httt2` — **GVHD:** TS. Đỗ Oanh Cường
- **Dự án:** `01-nckh` — Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (DENSO Việt Nam)
- **Người thực hiện (`R`):** Nguyễn Thắng Đức An (`@Anduc2608` — BA)
- **Nhánh làm việc:** `nhom01-66httt2` (trên kho Fork `https://github.com/hoakhanh1412/project-qldacnttt`)
- **GitHub Project:** `https://github.com/users/hoakhanh1412/projects/3`
- **Phạm vi:** 42/42 gói WBS Cấp 3 In-Scope (`#3`–`#46`), **không** thêm/xóa gói, **không** đưa Out-of-Scope vào lịch biểu.

---

## 1. Quy Ước Lịch Làm Việc & Công Thức Quy Đổi

- **Ngày bắt đầu dự án:** `02/11/2026` (Thứ Hai, Tuần 1).
- **Ngày kết thúc kế hoạch:** `27/12/2026` (Chủ Nhật, Tuần 8 — tổng `8` tuần / `56` ngày lịch).
- **Phân kỳ giai đoạn:**
  - `GĐ1`: `02/11/2026` – `15/11/2026` (`2` tuần)
  - `GĐ2`: `16/11/2026` – `13/12/2026` (`4` tuần)
  - `GĐ3`: `14/12/2026` – `27/12/2026` (`2` tuần)
- **Lịch tuần thi / giảm giờ:** Giữ đồng nhất quỹ khả dụng theo quy ước Task 04 (`12,00h` rảnh/tuần × `Focus Factor 0,75` = **`9,00 giờ khả dụng/tuần`**, tương đương `1,29h/ngày lịch` hoặc `1,80h/ngày làm việc 5 ngày/tuần`; tổng `72,00h/người`, `360,00h` toàn nhóm). Nếu có tuần thi/giảm giờ cục bộ, xử lý bằng *Resource Leveling* ở Chặng 3 mà không đổi `Effort E`.
- **Công thức quy đổi `Effort E → Duration D` (ngày lịch, làm tròn lên `ceil` tối thiểu `1` ngày):**
  - Tốc độ quy đổi chuẩn theo năng lực khả dụng/tuần: `D_lich = ceil((E / 9,00) * 7)` (làm tròn `0,5` hoặc số nguyên ngày lịch phục vụ tính CPM ở Chặng 2).
  - Trong bảng dưới đây, `Duration D (ngày)` ghi theo **ngày lịch** (để đồng bộ trực tiếp với bảng CPM/Gantt của Chặng 2–3), đồng thời giữ nguyên `Effort E (h)` đối chiếu `294,65h` (quy tròn `295h` trên GitHub).

---

## 2. Ánh Xạ 42/42 Gói WBS Cấp 3, Quy Đổi Duration & Phụ Thuộc PDM

> Ghi chú: `Effort E (h)` kế thừa đường cơ sở từ `02_bang_uoc_luong_pert_wbs.md` (tổng `202,00h` ở bản v1.2; khi đồng bộ trọn bộ PERT v3.0 `294,65h` / `295h` trên GitHub `#3`–`#46`, nhóm đối chiếu cột `Issue` tương ứng trước khi chốt CPM).

| Mã WBS | Issue | Tên gói | Phụ trách (`R`) | Effort `E` (h) | Quỹ khả dụng/tuần (h/w) | Duration `D` (ngày) | Predecessors & Loại (Lead/Lag) | Lý do phụ thuộc kỹ thuật |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| WBS-1.1 | #3 | Khởi động đề tài | Phạm Thị Khánh Hòa | 4,00 | 9,00 | 3 | — | Điểm khởi đầu dự án (nút nguồn DAG) |
| WBS-1.2 | #4 | Lập kế hoạch | Phạm Thị Khánh Hòa | 6,00 | 9,00 | 5 | `WBS-1.1` (FS) | Có mục tiêu/điều lệ mới lập kế hoạch chi tiết |
| WBS-1.3 | #5 | Theo dõi và kiểm soát | Phạm Thị Khánh Hòa | 6,00 | 9,00 | 56 | `WBS-1.2` (SS, Lag +3d) | Hoạt động giám sát song hành đến cuối dự án |
| WBS-1.4 | #6 | Tổng kết | Phạm Thị Khánh Hòa | 4,00 | 9,00 | 3 | `WBS-8.5` (FS) | Chỉ tổng kết sau khi bàn giao hoàn tất |
| WBS-2.1 | #7 | Khảo sát bài toán | Nguyễn Thắng Đức An | 6,00 | 9,00 | 5 | `WBS-1.1` (FS) | Khảo sát ngữ cảnh sau khi khởi động |
| WBS-2.2 | #8 | Xác định người dùng | Nguyễn Thắng Đức An | 4,00 | 9,00 | 3 | `WBS-2.1` (FS) | Chân dung người dùng dựa trên khảo sát bài toán |
| WBS-2.3 | #9 | Phân tích yêu cầu chức năng | Nguyễn Thắng Đức An | 6,00 | 9,00 | 5 | `WBS-2.2` (FS) | Chức năng bám theo nhóm người dùng |
| WBS-2.4 | #10 | Phân tích yêu cầu phi chức năng | Nguyễn Thắng Đức An | 4,00 | 9,00 | 3 | `WBS-2.2` (SS, Lag +2d) | Có thể khởi động sớm song song yêu cầu chức năng |
| WBS-2.5 | #11 | Xác định phạm vi dữ liệu | Nguyễn Thắng Đức An | 6,00 | 9,00 | 5 | `WBS-2.3` (FS), `WBS-2.4` (FF) | Chốt phạm vi dữ liệu sau khi đủ cả 2 nhóm yêu cầu |
| WBS-3.1 | #12 | Thu thập tài liệu nguồn | Tạ Minh Hiếu | 6,00 | 9,00 | 5 | `WBS-2.5` (FS) | Thu thập tài liệu theo đúng phạm vi dữ liệu |
| WBS-3.2 | #13 | Trích xuất thông tin sự cố | Tạ Minh Hiếu | 6,00 | 9,00 | 5 | `WBS-3.1` (FS) | Bóc tách sự cố từ nguồn đã thu thập |
| WBS-3.3 | #14 | Làm sạch dữ liệu | Nguyễn Hữu Thái Bảo | 4,00 | 9,00 | 3 | `WBS-3.2` (FS) | Làm sạch dữ liệu thô đã trích xuất |
| WBS-3.4 | #15 | Thiết kế cấu trúc dữ liệu | Nguyễn Hữu Thái Bảo | 4,00 | 9,00 | 3 | `WBS-2.5` (FS) | Schema 16 trường dựa trên phạm vi dữ liệu |
| WBS-3.5 | #16 | Chuẩn hóa 44 sự cố | Nguyễn Hữu Thái Bảo | 8,00 | 9,00 | 6 | `WBS-3.3` (FS), `WBS-3.4` (FS) | Cần cả dữ liệu sạch và schema chuẩn |
| WBS-3.6 | #17 | Kiểm tra và duyệt dữ liệu | Tạ Minh Hiếu | 4,00 | 9,00 | 3 | `WBS-3.5` (FS) | Duyệt trạng thái `da_duyet` sau chuẩn hóa |
| WBS-4.1 | #18 | Thiết kế kiến trúc tổng thể | Phạm Thị Khánh Hòa | 6,00 | 9,00 | 5 | `WBS-2.3` (FS), `WBS-2.4` (FS) | Kiến trúc đáp ứng yêu cầu chức năng & phi chức năng |
| WBS-4.2 | #19 | Thiết kế quy trình truy xuất | Nguyễn Thắng Đức An | 6,00 | 9,00 | 5 | `WBS-3.4` (FS), `WBS-4.1` (SS, Lag +1d) | Luồng truy xuất bám schema và khung kiến trúc |
| WBS-4.3 | #20 | Thiết kế giao diện | Nguyễn Quang Phố | 4,00 | 9,00 | 3 | `WBS-4.1` (FS) | Wireframe/UI dựa trên kiến trúc tổng thể |
| WBS-4.4 | #21 | Thiết kế cơ chế kiểm soát | Tạ Minh Hiếu | 6,00 | 9,00 | 5 | `WBS-4.1` (FS), `WBS-3.6` (SS, Lag +1d) | Safety Gate bám ràng buộc dữ liệu & kiến trúc |
| WBS-5.1 | #22 | Xây dựng chức năng nạp dữ liệu | Tạ Minh Hiếu | 4,00 | 9,00 | 3 | `WBS-3.6` (FS), `WBS-3.4` (FS) | Nạp bản ghi `da_duyet` hợp lệ schema |
| WBS-5.2 | #23 | Xây dựng tìm kiếm từ khóa | Nguyễn Hữu Thái Bảo | 5,00 | 9,00 | 4 | `WBS-5.1` (FS), `WBS-4.2` (FS) | Chỉ mục BM25/TF-IDF sau khi nạp dữ liệu |
| WBS-5.3 | #24 | Xây dựng tìm kiếm ngữ nghĩa | Nguyễn Hữu Thái Bảo | 6,00 | 9,00 | 5 | `WBS-5.1` (FS), `WBS-4.2` (FS) | Embedding/vector chạy song song với tìm kiếm từ khóa |
| WBS-5.4 | #25 | Kết hợp và xếp hạng kết quả | Nguyễn Hữu Thái Bảo | 4,00 | 9,00 | 3 | `WBS-5.2` (FS), `WBS-5.3` (FS) | Hợp nhất điểm hybrid sau khi có 2 nhánh tìm kiếm |
| WBS-5.5 | #26 | Xây dựng Safety Gate | Tạ Minh Hiếu | 6,00 | 9,00 | 5 | `WBS-4.4` (FS), `WBS-5.4` (FS) | Lọc ngưỡng `T1 = 0,85` trên kết quả xếp hạng |
| WBS-5.6 | #27 | Xây dựng chức năng trả lời | Nguyễn Quang Phố | 4,00 | 9,00 | 3 | `WBS-5.5` (FS) | Sinh/trích xuất câu trả lời bám nguồn sau Safety Gate |
| WBS-5.7 | #28 | Tích hợp các thành phần | Nguyễn Quang Phố | 6,00 | 9,00 | 5 | `WBS-5.6` (FS) | Ghép nối pipeline end-to-end |
| WBS-6.1 | #29 | Thiết kế trang chính | Phạm Thị Khánh Hòa | 4,00 | 9,00 | 3 | `WBS-4.3` (FS) | Trang chủ bám thiết kế giao diện |
| WBS-6.2 | #30 | Xây dựng ô nhập câu hỏi | Nguyễn Hữu Thái Bảo | 4,00 | 9,00 | 3 | `WBS-6.1` (FS) | Thành phần nhập truy vấn gắn vào trang chính |
| WBS-6.3 | #31 | Hiển thị kết quả | Nguyễn Quang Phố | 4,00 | 9,00 | 3 | `WBS-5.7` (FS), `WBS-6.2` (FS) | Cần kết quả từ pipeline tích hợp và ô nhập |
| WBS-6.4 | #32 | Hiển thị cảnh báo | Nguyễn Quang Phố | 4,00 | 9,00 | 3 | `WBS-5.5` (FS), `WBS-6.3` (SS, Lag +1d) | Cảnh báo an toàn/từ chối bám luồng kết quả |
| WBS-6.5 | #33 | Tối ưu hiển thị đa thiết bị | Nguyễn Quang Phố | 4,00 | 9,00 | 3 | `WBS-6.3` (FS), `WBS-6.4` (FS) | Responsive sau khi đủ các khối UI cốt lõi |
| WBS-7.1 | #34 | Xây dựng Gold Set | Nguyễn Quang Phố | 7,00 | 9,00 | 5 | `WBS-3.6` (FS) | 100 câu kiểm chuẩn dựa trên kho dữ liệu duyệt |
| WBS-7.2 | #35 | Kiểm thử chức năng | Nguyễn Hữu Thái Bảo | 4,00 | 9,00 | 3 | `WBS-5.7` (FS), `WBS-6.5` (FS) | Test end-to-end sau khi hoàn thiện UI & tích hợp |
| WBS-7.3 | #36 | Đo lường Recall@k | Nguyễn Hữu Thái Bảo | 2,00 | 9,00 | 2 | `WBS-7.1` (FS), `WBS-7.2` (FS) | Đo độ phủ truy xuất trên Gold Set |
| WBS-7.4 | #37 | Đo lường MRR | Nguyễn Quang Phố | 3,00 | 9,00 | 2 | `WBS-7.1` (FS), `WBS-7.2` (FS) | Đo thứ hạng kết quả song song với Recall@k |
| WBS-7.5 | #38 | Kiểm thử Safety Gate | Tạ Minh Hiếu | 4,00 | 9,00 | 3 | `WBS-7.1` (FS), `WBS-7.2` (FS) | Kiểm thử 16 câu bẫy từ chối & Zero Hallucination |
| WBS-7.6 | #39 | Phân tích kết quả | Nguyễn Thắng Đức An | 4,00 | 9,00 | 3 | `WBS-7.3` (FS), `WBS-7.4` (FS), `WBS-7.5` (FS) | Tổng hợp KPIs sau khi đủ cả 3 phép đo |
| WBS-8.1 | #40 | Sửa lỗi và tối ưu | Tạ Minh Hiếu | 4,00 | 9,00 | 3 | `WBS-7.6` (FS) | Khắc phục lỗi/ngưỡng phát hiện qua phân tích |
| WBS-8.2 | #41 | Hoàn thiện tài liệu kỹ thuật | Nguyễn Thắng Đức An | 4,00 | 9,00 | 3 | `WBS-7.6` (FS) | Chốt tài liệu kiến trúc, schema, quy trình |
| WBS-8.3 | #42 | Viết báo cáo nghiên cứu | Phạm Thị Khánh Hòa | 6,00 | 9,00 | 5 | `WBS-8.1` (FS), `WBS-8.2` (FS) | Báo cáo NCKH phản ánh bản tối ưu & tài liệu chuẩn |
| WBS-8.4 | #43 | Chuẩn bị bảo vệ | Nguyễn Quang Phố | 5,00 | 9,00 | 4 | `WBS-8.1` (FS) | Slide & kịch bản demo bám bản đã sửa lỗi |
| WBS-8.5 | #44 | Bàn giao sản phẩm | Phạm Thị Khánh Hòa | 4,00 | 9,00 | 3 | `WBS-8.2` (FS), `WBS-8.3` (FS), `WBS-8.4` (FS) | Bàn giao trọn bộ sau khi đủ báo cáo & bảo vệ |

---

## 3. Kiểm Tra Tính Hợp Lệ Mạng Công Việc (DAG)

- **Không có vòng lặp (Cycle-free):** Chiều phụ thuộc đi một chiều từ `1.1` → `2.x` → `3.x` → `4.x` → `5.x` → `6.x` → `7.x` → `8.x` → `1.4`.
- **Không có nút mồ côi (No orphan nodes):** Mọi gói từ `WBS-1.2` đến `WBS-8.5` đều có ít nhất một predecessor hợp lệ; mọi gói (trừ nút kết thúc `WBS-1.4`) đều dẫn tới bước kế tiếp hoặc mốc bàn giao.
- **Lưu ý bàn giao cho Chặng 2 (Bảo — `02_mang_cong_viec_va_duong_gang_cpm.md`):** Khi tính CPM trên `FS/SS/FF`, quy đổi `SS/FF` có Lead/Lag sang ràng buộc cạnh tương đương và dùng `WBS-1.4` làm nút đích tổng kết (loại trừ `WBS-1.3` giám sát song hành khỏi chuỗi đường găng chính để tránh làm sai lệch `TF = 0`).