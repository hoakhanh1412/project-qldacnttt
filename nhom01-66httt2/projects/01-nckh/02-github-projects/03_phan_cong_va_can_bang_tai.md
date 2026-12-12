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


# 03. Báo cáo xử lý thay đổi phạm vi — [CR-01]: Đề xuất nạp danh mục phụ tùng thương mại Aftermarket (Phân hệ 3) vào kho tri thức sự cố dây chuyền

- **Người thực hiện (R):** Tạ Minh Hiếu (`@Maiki3568` — Thư ký CCB)
- **Người phê duyệt (A):** Phạm Thị Khánh Hòa (`@hoakhanh1412` — PM / Chủ tịch CCB)
- **Nhánh làm việc:** nhom01-66httt2
- **Issue tham chiếu:** #36 (Nhãn: `type:change-request`, `out-of-scope`)
- **Link Issue:** `https://github.com/hoakhanh1412/project-qldacnttt/issues/36`

## 1. Nguồn phát sinh & Mô tả yêu cầu mới
- **Nguồn phát sinh:** Đề xuất nội bộ từ thành viên Nguyễn Hữu Thái Bảo (Dev/QA) trong quá trình thu thập và chuẩn hóa dữ liệu tri thức ở Giai đoạn 2 (tương ứng mã `CR-002` trong `05_kiem_soat_thay_doi_pham_vi.md`).
- **Mô tả yêu cầu:** Đề xuất nạp bổ sung toàn bộ bộ dữ liệu danh mục phụ tùng thương mại Aftermarket thuộc Phân hệ 3 (`denso_parts.csv`, `denso_40_pdfs.zip`) vào chung kho tri thức truy xuất sự cố dây chuyền robot DENSO (Phân hệ 1) nhằm tăng quy mô bản ghi.

## 2. Phân tích tác động (Phạm vi WBS – Tiến độ – Nhân lực & An toàn)
- **Tác động đến Phạm vi (WBS):** Vi phạm trực tiếp **Ranh giới đỏ số 2** trong quy trình kiểm soát thay đổi phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`) và danh mục **Ngoài phạm vi (Out-of-Scope)** tại `02_tuyen_bo_pham_vi.md`. Dữ liệu Aftermarket (phụ tùng bán lẻ như bugi, máy phát...) không thuộc phạm vi sự cố tế bào robot dây chuyền (VS, HS, HM, VP, XR; bộ điều khiển RC7/RC8), gây trượt phạm vi (Scope Creep) và làm nhiễu ngữ nghĩa khi truy xuất.
- **Tác động đến Tiến độ:** Phát sinh thêm ước tính **10–14 ngày công** để làm sạch, chuẩn hóa lại theo Schema 16 trường và chạy lại toàn bộ thực nghiệm trên bộ Gold Set 100 câu, đe dọa trực tiếp mốc hoàn thiện và bảo vệ đề tài NCKH.
- **Tác động đến Nhân lực & An toàn:** Gây quá tải cục bộ cho nhóm Dev/QA ở giai đoạn nước rút; làm suy giảm chỉ số `Recall@1` và tăng nguy cơ sinh câu trả lời sai lệch, vi phạm cam kết Zero Hallucination tại ngưỡng Cổng kiểm soát an toàn $T_1 = 0,85$.

## 3. Đề xuất phương án xử lý & Quyết định phê duyệt
- **Đề xuất phương án xử lý:** Từ chối (Reject) việc nạp Phân hệ 3 vào kho tri thức sự cố dây chuyền hiện tại; giữ tách biệt hoàn toàn các tệp Aftermarket làm tài liệu tham chiếu ngoại vi đúng như Đường cơ sở phạm vi (Scope Baseline) đã chốt ở Task 01.
- **Quyết định của PM / Chủ tịch CCB:** Phạm Thị Khánh Hòa (`@hoakhanh1412`) thống nhất **Từ chối (Rejected)** yêu cầu `[CR-01]` thông qua bình luận xác nhận trực tiếp trên Issue `#36`.

## 4. Kết quả thực thi trên GitHub Issues
- Đã gắn đầy đủ 02 nhãn `type:change-request` và `out-of-scope` trên Issue `#36`.
- Đã đóng Issue theo đúng trạng thái **`Close as not planned`**, giữ nguyên 42 gói công việc In-Scope và không làm thay đổi Estimate/Target Date của dự án.
- Toàn bộ minh chứng tiếp nhận, phân tích tác động, bình luận phê duyệt của PM và trạng thái đóng Issue được lưu tại `images/issue_review_sample.png`.
