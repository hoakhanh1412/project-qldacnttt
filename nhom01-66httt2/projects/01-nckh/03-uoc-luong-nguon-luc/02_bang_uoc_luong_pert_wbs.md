# 02. Bảng ước lượng PERT cho WBS Cấp 3

## 1. Phương pháp ước lượng

- **O (Optimistic):** Thời gian thực hiện trong điều kiện thuận lợi.
- **M (Most Likely):** Thời gian có khả năng xảy ra cao nhất; sử dụng Estimate từ Task02.
- **P (Pessimistic):** Thời gian thực hiện khi gặp trở ngại.
- **E (PERT):** `E = (O + 4M + P) / 6`.
- **Độ lệch chuẩn:** `σ = (P - O) / 6`.

> Lưu ý: Task02 cung cấp Estimate M cho từng Issue. Do chưa có O và P được nhóm xác nhận độc lập, bảng tạm tính O = 0,8M và P = 1,2M. Đây là giả định phục vụ lập kế hoạch sơ bộ, cần được các thành viên rà soát và xác nhận trước khi nộp chính thức.

## 2. Bảng ước lượng PERT chi tiết

| Mã WBS | Tên gói công việc | Người phụ trách | M (giờ) | O (giờ) | P (giờ) | E (giờ) | σ (giờ) | Cơ sở ước lượng |
|---|---|---|---:|---:|---:|---:|---:|---|
| WBS-1.1 | Khởi động đề tài | Phạm Thị Khánh Hòa | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-1.2 | Lập kế hoạch | Phạm Thị Khánh Hòa | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-1.3 | Theo dõi và kiểm soát | Phạm Thị Khánh Hòa | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-1.4 | Tổng kết | Phạm Thị Khánh Hòa | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-2.1 | Khảo sát bài toán | Nguyễn Thắng Đức An | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-2.2 | Xác định người dùng | Nguyễn Thắng Đức An | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-2.3 | Phân tích yêu cầu chức năng | Nguyễn Thắng Đức An | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-2.4 | Phân tích yêu cầu phi chức năng | Nguyễn Thắng Đức An | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-2.5 | Xác định phạm vi dữ liệu | Nguyễn Thắng Đức An | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.1 | Thu thập tài liệu nguồn | Tạ Minh Hiếu | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.2 | Trích xuất thông tin sự cố | Tạ Minh Hiếu | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.3 | Làm sạch dữ liệu | Nguyễn Hữu Thái Bảo | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.4 | Thiết kế cấu trúc dữ liệu | Nguyễn Hữu Thái Bảo | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.5 | Chuẩn hóa 44 sự cố | Nguyễn Hữu Thái Bảo | 8 | 6.4 | 9.6 | 8.00 | 0.53 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-3.6 | Kiểm tra và duyệt dữ liệu | Tạ Minh Hiếu | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-4.1 | Thiết kế kiến trúc tổng thể | Phạm Thị Khánh Hòa | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-4.2 | Thiết kế quy trình truy xuất | Nguyễn Thắng Đức An | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-4.3 | Thiết kế giao diện | Nguyễn Quang Phố | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-4.4 | Thiết kế cơ chế kiểm soát | Tạ Minh Hiếu | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.1 | Xây dựng chức năng nạp dữ liệu | Tạ Minh Hiếu | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.2 | Xây dựng tìm kiếm từ khóa | Nguyễn Hữu Thái Bảo | 5 | 4.0 | 6.0 | 5.00 | 0.33 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.3 | Xây dựng tìm kiếm ngữ nghĩa | Nguyễn Hữu Thái Bảo | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.4 | Kết hợp và xếp hạng kết quả | Nguyễn Hữu Thái Bảo | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.5 | Xây dựng Safety Gate | Tạ Minh Hiếu | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.6 | Xây dựng chức năng trả lời | Nguyễn Quang Phố | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-5.7 | Tích hợp các thành phần | Nguyễn Quang Phố | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-6.1 | Thiết kế trang chính | Phạm Thị Khánh Hòa | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-6.2 | Xây dựng ô nhập câu hỏi | Nguyễn Hữu Thái Bảo | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-6.3 | Hiển thị kết quả | Nguyễn Quang Phố | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-6.4 | Hiển thị cảnh báo | Nguyễn Quang Phố | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-6.5 | Tối ưu hiển thị đa thiết bị | Nguyễn Quang Phố | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.1 | Xây dựng Gold Set | Nguyễn Quang Phố | 7 | 5.6 | 8.4 | 7.00 | 0.47 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.2 | Kiểm thử chức năng | Nguyễn Hữu Thái Bảo | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.3 | Đo lường Recall@k | Nguyễn Hữu Thái Bảo | 2 | 1.6 | 2.4 | 2.00 | 0.13 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.4 | Đo lường MRR | Nguyễn Quang Phố | 3 | 2.4 | 3.6 | 3.00 | 0.20 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.5 | Kiểm thử Safety Gate | Tạ Minh Hiếu | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-7.6 | Phân tích kết quả | Nguyễn Thắng Đức An | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-8.1 | Sửa lỗi và tối ưu | Tạ Minh Hiếu | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-8.2 | Hoàn thiện tài liệu kỹ thuật | Nguyễn Thắng Đức An | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-8.3 | Viết báo cáo nghiên cứu | Phạm Thị Khánh Hòa | 6 | 4.8 | 7.2 | 6.00 | 0.40 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-8.4 | Chuẩn bị bảo vệ | Nguyễn Quang Phố | 5 | 4.0 | 6.0 | 5.00 | 0.33 | M lấy từ Estimate Task02; O/P tạm tính ±20% |
| WBS-8.5 | Bàn giao sản phẩm | Phạm Thị Khánh Hòa | 4 | 3.2 | 4.8 | 4.00 | 0.27 | M lấy từ Estimate Task02; O/P tạm tính ±20% |

## 3. Tổng hợp ước lượng theo nhóm WBS

| Nhóm WBS | Số gói công việc | Tổng Estimate M (giờ) |
|---|---:|---:|
| 1.0 | 4 | 20 |
| 2.0 | 5 | 26 |
| 3.0 | 6 | 32 |
| 4.0 | 4 | 22 |
| 5.0 | 7 | 35 |
| 6.0 | 5 | 20 |
| 7.0 | 6 | 24 |
| 8.0 | 5 | 23 |
| **Tổng cộng** | **42** | **202** |

## 4. Ghi chú

- Tổng Estimate M của 42 gói công việc là **202 giờ**.
- Giá trị E bằng M do O và P được giả định đối xứng quanh M.
- Bảng này phản ánh ước lượng thời gian công việc, không phải lịch ngày bắt đầu/kết thúc.
- Khi nhóm xác nhận O/M/P thực tế, cần cập nhật lại E và σ theo công thức PERT.