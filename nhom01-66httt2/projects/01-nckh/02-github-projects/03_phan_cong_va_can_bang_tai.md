# 02. Tuyên bố phạm vi — WBS-2.2: Xác định người dùng mục tiêu

- **Người thực hiện (R):** Nguyễn Thắng Đức An
- **Người phê duyệt (A):** Khánh Hòa
- **Nhánh làm việc:** nhom01-66httt2
- **Issue tham chiếu:** #12 (Phụ thuộc WBS-2.1)
- **Link Issue:** `https://github.com/hoakhanh1412/project-qldacnttt/issues/12`
## 1. Nhóm người dùng mục tiêu và nhu cầu tra cứu tri thức xử lý sự cố (DENSO Việt Nam)
1. **Kỹ thuật viên vận hành dây chuyền:**
   - **Nhu cầu tra cứu:** Quy trình thao tác chuẩn (SOP), nhận diện nhanh mã lỗi/cảnh báo bất thường trên máy, các bước xử lý ban đầu an toàn và cách ghi nhận sự cố theo ca.
2. **Nhân viên bảo trì:**
   - **Nhu cầu tra cứu:** Hướng dẫn kiểm tra linh kiện/cơ cấu/cảm biến, lịch sử lỗi lặp lại, checklist thay thế/hiệu chỉnh và quy trình khôi phục trạng thái hoạt động của thiết bị.
3. **Kỹ sư tại dây chuyền:**
   - **Nhu cầu tra cứu:** Phân tích nguyên nhân gốc rễ (Root Cause Analysis), đánh giá tác động đến chất lượng linh kiện ô tô và năng suất dây chuyền, đề xuất cải tiến quy trình và chuẩn hóa tài liệu kỹ thuật.

## 2. Giới hạn tiếp cận thực tế và tình huống giả lập
- **Giới hạn tiếp cận thực tế tại doanh nghiệp:** Nhóm hiện chưa có quyền truy cập trực tiếp vào hệ thống nội bộ, tài liệu bảo mật hoặc dây chuyền sản xuất thực tế của DENSO Việt Nam (các thông tin vận hành/sự cố được tổng hợp từ nguồn tham khảo công khai và kinh nghiệm/quy trình chuẩn ngành sản xuất linh kiện ô tô).
- **Tình huống giả lập áp dụng:** Khi chưa thể thu thập dữ liệu trực tiếp tại nhà máy, nhóm sử dụng bộ kịch bản sự cố và log/quy trình giả lập đại diện cho dây chuyền sản xuất linh kiện ô tô để xây dựng và kiểm thử cơ chế tra cứu tri thức, sau đó sẽ cập nhật đối chiếu khi có dữ liệu thực tế bổ sung.

# Phạm vi dữ liệu — WBS-2.5: Xác định phạm vi dữ liệu

- **Người thực hiện (R):** Nguyễn Thắng Đức An
- **Người phê duyệt (A):** Khánh Hòa
- **Nhánh làm việc:** nhom01-66httt2
- **Issue tham chiếu:** #15
- **Link issue:** `https://github.com/hoakhanh1412/project-qldacnttt/issues/15`
## 1. Dữ liệu trong phạm vi (In-Scope)
- Danh mục người dùng, vai trò và phân quyền truy cập (vận hành, bảo trì, kỹ sư, quản trị)
- Dữ liệu sự cố và tri thức xử lý sự cố (mã lỗi/cảnh báo, triệu chứng, nguyên nhân, bước xử lý, lưu ý an toàn)
- Dữ liệu thiết bị/dây chuyền phục vụ tra cứu và liên kết tài liệu tham chiếu

## 2. Dữ liệu ngoài phạm vi / giới hạn giai đoạn khảo sát (Out-of-Scope)
- Dữ liệu cảm biến/telemetry thời gian thực tốc độ cao từ hệ thống điều khiển nhà máy chưa được cấp quyền kết nối
- Dữ liệu tài chính, nhân sự, lương thưởng và hồ sơ nội bộ bảo mật không liên quan trực tiếp đến tra cứu tri thức sự cố


### (c) Báo cáo xử lý tình huống Thay đổi phạm vi (Change Request `[CR-01]`)

- **Mã & Link Issue:** `[#36](https://github.com/hoakhanh1412/project-qldacnttt/issues/1)` 
- **Tiêu đề:** `[CR-01] Đề xuất nạp danh mục phụ tùng thương mại Aftermarket (Phân hệ 3) vào kho tri thức sự cố dây chuyền`
- **Người tiếp nhận & xử lý:** Tạ Minh Hiếu (`@Maiki3568` — Thư ký CCB)
- **Người phê duyệt:** Phạm Thị Khánh Hòa (`@hoakhanh1412` — PM / Chủ tịch CCB)
- **Nhãn áp dụng:** `type:change-request`, `out-of-scope`
- **Kết quả xử lý:** **Từ chối (`Close as not planned`)**. Yêu cầu bị bác bỏ do vi phạm Ranh giới đỏ số 2 (trộn lẫn dữ liệu phụ tùng bán lẻ Aftermarket vào kho sự cố dây chuyền robot), có nguy cơ gây trượt phạm vi (Scope Creep), trễ tiến độ 10–14 ngày và ảnh hưởng độ an toàn tại ngưỡng $T_1 = 0,85$. Toàn bộ đường cơ sở phạm vi (Scope Baseline) được giữ nguyên vẹn.