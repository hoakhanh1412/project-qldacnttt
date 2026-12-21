# Bảng Ánh Xạ Phạm Vi Dự Án (WBS, RACI, Timeline) Sang GitHub Issues & Projects

## 1. Thông Tin Chung & Quy Chuẩn Ánh Xạ (Nhiệm Vụ 2.3)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Kho Fork & Tab Issues:** `https://github.com/hoakhanh1412/project-qldacnttt/issues`
- **Tài liệu nguồn ánh xạ:**
  - `01_cau_hinh_github_project.md` (Milestones, Labels, Custom Fields, Biểu mẫu Issue chuẩn 5 mục)
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (Deliverables, Acceptance Criteria, In-Scope / Out-of-Scope)
  - `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (8 hạng mục WBS Cấp 2 và **42 gói công việc** `1.1` – `8.5`)
  - `../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` (Phân công trách nhiệm RACI)
- **Ngày lập:** 07/12/2026 — **Cập nhật đồng bộ PERT v3.0:** 21/12/2026 — **Phiên bản:** v1.1 *(đã quy tròn `round(E)` từ `02_bang_uoc_luong_pert_wbs.md` v3.0)*

### Bảng quy chuẩn chuyển đổi 1-1 từ Task 01 sang GitHub Issues / Projects

| Thành phần từ Task 01 | Đối tượng trên GitHub | Quy tắc cấu hình áp dụng cho `nhom01-66httt2` |
| :--- | :--- | :--- |
| Hạng mục WBS Cấp 2 (`1.0` – `8.0`) | **Milestones** & Custom Field `Phase` | Tạo 08 Milestones tương ứng `1.0`..`8.0` kèm Due Date đồng bộ trong `01_cau_hinh_github_project.md`. |
| Gói công việc WBS (`1.1` – `8.5`) | **GitHub Issues** (liên kết Project) | 100% gói công việc In-Scope (**42/42 gói**) ánh xạ 1-1 thành **42 Issues**, tiêu đề `[WBS-x.y] <Tên gói công việc>`. |
| Deliverables & Acceptance Criteria | **Description of Issue** | Áp dụng đúng biểu mẫu 5 mục chuẩn: Mã WBS, Mô tả, Deliverable, `Depends on #id`, và tối thiểu 02 checklist `- [ ] ...`. |
| Vai trò **R** trong RACI | **Assignees** & **Labels** | Gán Assignee cho tài khoản GitHub của người giữ vai trò **R**; gán đủ nhãn `type:*` và `priority:*`. |
| Trạng thái thực thi | Trường **Status** | 4 cột chuẩn: `Todo` → `In Progress` → `In Review` → `Done`. |
| Tiến độ & Nỗ lực | Custom Fields `Start Date`, `Target Date`, `Estimate`, `Priority` | Khai báo đầy đủ ngày bắt đầu, ngày kết thúc, `Estimate` (đơn vị: giờ công, kiểu `Number`) và `Priority` cho 100% Issue. |
| Phụ thuộc tuần tự | Tham chiếu `Depends on #<id>` | Khai báo tường minh `Depends on` theo mã WBS/Issue tiền điều kiện trong nội dung Issue. |
| Hạng mục **Out-of-Scope** | **Không tạo Issue thực thi** | Tuyệt đối không tạo Issue cho 9 hạng mục Out-of-Scope trong `02_tuyen_bo_pham_vi.md` (xem Mục 4). |

---

## 2. Ma Trận Truy Vết 100% Gói Công Việc WBS Sang GitHub Issues (42/42 Gói In-Scope)

> **Hướng dẫn cập nhật `#id` thực tế:** Sau khi tạo từng Issue trên `https://github.com/hoakhanh1412/project-qldacnttt/issues`, các thành viên thay thế `[#<id>]` và `@<github-...>` bằng mã số Issue thật (`#1`, `#2`...), đường link Issue (`https://github.com/hoakhanh1412/project-qldacnttt/issues/<id>`) và GitHub Username thật của từng thành viên, đồng thời thay thế `Depends on WBS-x.y` bằng `Depends on #<id>` tương ứng.

| Mã WBS | Tiêu đề Issue chuẩn trên GitHub | Mã & Link Issue (`#id`) | Milestone | Người thực hiện (`R` - GitHub Username) | Labels & Priority | Estimate (giờ) | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái (`Status`) |
| :---: | :--- | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `WBS-1.1` | `[WBS-1.1] Khởi động đề tài` | `[#10]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 4 | 2026-11-02 | 2026-11-06 | Không có phụ thuộc | `Done` |
| `WBS-1.2` | `[WBS-1.2] Lập kế hoạch` | `[#5]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 6 | 2026-11-07 | 2026-11-12 | `Depends on WBS-1.1` | `Done` |
| `WBS-1.3` | `[WBS-1.3] Theo dõi và kiểm soát` | `[#9]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:medium` (`Medium`) | 10 | 2026-11-13 | 2026-12-20 | `Depends on WBS-1.2` | `In Progress` |
| `WBS-1.4` | `[WBS-1.4] Tổng kết` | `[#11]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:medium` (`Medium`) | 4 | 2026-12-21 | 2026-12-27 | `Depends on WBS-8.5` | `Todo` |
| `WBS-4.1` | `[WBS-4.1] Thiết kế kiến trúc tổng thể` | `[#28]` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:design`, `priority:high` (`High`) | 7 | 2026-11-24 | 2026-11-27 | `Depends on WBS-2.3, WBS-2.4` | `Done` |
| `WBS-6.1` | `[WBS-6.1] Thiết kế trang chính` | `[#29]` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:design`, `priority:medium` (`Medium`) | 4 | 2026-12-05 | 2026-12-07 | `Depends on WBS-4.3` | `In Review` |
| `WBS-8.3` | `[WBS-8.3] Viết báo cáo nghiên cứu` | `[#30]` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 15 | 2026-12-22 | 2026-12-25 | `Depends on WBS-7.6` | `Todo` |
| `WBS-8.5` | `[WBS-8.5] Bàn giao sản phẩm` | `[#31]` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 5 | 2026-12-26 | 2026-12-27 | `Depends on WBS-8.2, WBS-8.4` | `Todo` |
| `WBS-3.3` | `[WBS-3.3] Làm sạch dữ liệu` | `[#19]` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:high` (`High`) | 6 | 2026-11-20 | 2026-11-22 | `Depends on WBS-3.2` | `Done` |
| `WBS-3.4` | `[WBS-3.4] Thiết kế cấu trúc dữ liệu` | `[#20]` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:design`, `priority:high` (`High`) | 5 | 2026-11-16 | 2026-11-19 | `Depends on WBS-2.5` | `Done` |
| `WBS-3.5` | `[WBS-3.5] Chuẩn hóa 44 sự cố` | `[#21]` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:high` (`High`) | 15 | 2026-11-22 | 2026-11-25 | `Depends on WBS-3.3, WBS-3.4` | `Done` |
| `WBS-5.2` | `[WBS-5.2] Xây dựng tìm kiếm từ khóa` | `[#22]` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:high` (`High`) | 6 | 2026-12-03 | 2026-12-05 | `Depends on WBS-5.1, WBS-4.2` | `Done` |
| `WBS-5.3` | `[WBS-5.3] Xây dựng tìm kiếm ngữ nghĩa` | `[#23]` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:medium` (`Medium`) | 12 | 2026-12-04 | 2026-12-07 | `Depends on WBS-5.1, WBS-4.2` | `In Review` |
| `WBS-5.4` | `[WBS-5.4] Kết hợp và xếp hạng kết quả` | `[#24]` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:high` (`High`) | 9 | 2026-12-07 | 2026-12-09 | `Depends on WBS-5.2, WBS-5.3` | `In Progress` |
| `WBS-6.2` | `[WBS-6.2] Xây dựng ô nhập câu hỏi` | `[#25]` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:dev`, `priority:medium` (`Medium`) | 4 | 2026-12-07 | 2026-12-09 | `Depends on WBS-6.1` | `In Progress` |
| `WBS-7.2` | `[WBS-7.2] Kiểm thử chức năng` | `[#26]` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:test`, `priority:medium` (`Medium`) | 6 | 2026-12-14 | 2026-12-15 | `Depends on WBS-5.7, WBS-6.5` | `Todo` |
| `WBS-7.3` | `[WBS-7.3] Đo lường Recall@k` | `[#27]` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Nguyễn Hữu Thái Bảo (`@thaibao138`) | `type:test`, `priority:high` (`High`) | 3 | 2026-12-15 | 2026-12-17 | `Depends on WBS-5.7, WBS-7.1` | `Todo` |
| `WBS-3.1` | `[WBS-3.1] Thu thập tài liệu nguồn` | `#7` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Tạ Minh Hiếu (`@Maiki3568`) | `type:research`, `priority:high` (`High`) | 8 | 2026-11-16 | 2026-11-17 | `Depends on WBS-2.5` | `Done` |
| `WBS-3.2` | `[WBS-3.2] Trích xuất thông tin sự cố` | `#4` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Tạ Minh Hiếu (`@Maiki3568`) | `type:research`, `priority:high` (`High`) | 10 | 2026-11-17 | 2026-11-20 | `Depends on #7` | `Done` |
| `WBS-3.6` | `[WBS-3.6] Kiểm tra và duyệt dữ liệu` | `#6` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | Tạ Minh Hiếu (`@Maiki3568`) | `type:test`, `priority:high` (`High`) | 6 | 2026-11-25 | 2026-11-26 | `Depends on WBS-3.5` | `Done` |
| `WBS-4.4` | `[WBS-4.4] Thiết kế cơ chế kiểm soát` | `#3` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | Tạ Minh Hiếu (`@Maiki3568`) | `type:design`, `priority:high` (`High`) | 8 | 2026-11-28 | 2026-12-02 | `Depends on #6, WBS-4.2` | `Done` |
| `WBS-5.1` | `[WBS-5.1] Xây dựng chức năng nạp dữ liệu` | `#32` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Tạ Minh Hiếu (`@Maiki3568`) | `type:dev`, `priority:high` (`High`) | 5 | 2026-12-01 | 2026-12-03 | `Depends on #6, WBS-4.1` | `Done` |
| `WBS-5.5` | `[WBS-5.5] Xây dựng Safety Gate` | `#33` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Tạ Minh Hiếu (`@Maiki3568`) | `type:dev`, `priority:high` (`High`) | 10 | 2026-12-08 | 2026-12-10 | `Depends on #3, WBS-5.4` | `Todo` |
| `WBS-7.5` | `[WBS-7.5] Kiểm thử Safety Gate` | `#34` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Tạ Minh Hiếu (`@Maiki3568`) | `type:test`, `priority:high` (`High`) | 6 | 2026-12-16 | 2026-12-19 | `Depends on #33, WBS-7.1` | `Todo` |
| `WBS-8.1` | `[WBS-8.1] Sửa lỗi và tối ưu` | `#35` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | Tạ Minh Hiếu (`@Maiki3568`) | `type:dev`, `priority:medium` (`Medium`) | 8 | 2026-12-21 | 2026-12-23 | `Depends on WBS-7.6` | `Todo` |
| `WBS-2.1` | `[WBS-2.1] Khảo sát bài toán` | `[#37]` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:research`, `priority:high` (`High`) | 8 | 2026-11-03 | 2026-11-07 | `Depends on WBS-1.1` | `Done` |
| `WBS-2.2` | `[WBS-2.2] Xác định người dùng` | `[#12]` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:research`, `priority:high` (`High`) | 4 | 2026-11-06 | 2026-11-09 | `Depends on WBS-2.1` | `Done` |
| `WBS-2.3` | `[WBS-2.3] Phân tích yêu cầu chức năng` | `[#13]` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:docs`, `priority:high` (`High`) | 7 | 2026-11-09 | 2026-11-13 | `Depends on WBS-2.2` | `Done` |
| `WBS-2.4` | `[WBS-2.4] Phân tích yêu cầu phi chức năng` | `[#14]` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:docs`, `priority:medium` (`Medium`) | 4 | 2026-11-10 | 2026-11-14 | `Depends on WBS-2.2` | `Done` |
| `WBS-2.5` | `[WBS-2.5] Xác định phạm vi dữ liệu` | `[#15]` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:research`, `priority:high` (`High`) | 8 | 2026-11-11 | 2026-11-15 | `Depends on WBS-2.1` | `Done` |
| `WBS-4.2` | `[WBS-4.2] Thiết kế quy trình truy xuất` | `[#16]` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:design`, `priority:high` (`High`) | 7 | 2026-11-26 | 2026-11-29 | `Depends on WBS-4.1` | `Done` |
| `WBS-7.6` | `[WBS-7.6] Phân tích kết quả` | `[#17]` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:research`, `priority:medium` (`Medium`) | 6 | 2026-12-19 | 2026-12-21 | `Depends on WBS-7.2, WBS-7.4, WBS-7.5` | `Todo` |
| `WBS-8.2` | `[WBS-8.2] Hoàn thiện tài liệu kỹ thuật` | `[#18]` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | Nguyễn Thắng Đức An (`@Anduc2608`) | `type:docs`, `priority:medium` (`Medium`) | 6 | 2026-12-22 | 2026-12-24 | `Depends on WBS-8.1` | `Todo` |
| `WBS-4.3` | `[WBS-4.3] Thiết kế giao diện` | `[#38]` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | Nguyễn Quang Phố (`@quangpho09`) | `type:design`, `priority:medium` (`Medium`) | 5 | 2026-11-28 | 2026-12-01 | `Depends on WBS-2.3, WBS-4.1` | `Done` |
| `WBS-5.6` | `[WBS-5.6] Xây dựng chức năng trả lời` | `[#39]` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Nguyễn Quang Phố (`@quangpho09`) | `type:dev`, `priority:high` (`High`) | 6 | 2026-12-09 | 2026-12-11 | `Depends on WBS-5.5` | `Todo` |
| `WBS-5.7` | `[WBS-5.7] Tích hợp các thành phần` | `[#40]` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | Nguyễn Quang Phố (`@quangpho09`) | `type:dev`, `priority:high` (`High`) | 11 | 2026-12-10 | 2026-12-12 | `Depends on WBS-5.6` | `Todo` |
| `WBS-6.3` | `[WBS-6.3] Hiển thị kết quả` | `[#41]` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | Nguyễn Quang Phố (`@quangpho09`) | `type:dev`, `priority:medium` (`Medium`) | 6 | 2026-12-10 | 2026-12-12 | `Depends on WBS-5.6, WBS-6.2` | `Todo` |
| `WBS-6.4` | `[WBS-6.4] Hiển thị cảnh báo` | `[#42]` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | Nguyễn Quang Phố (`@quangpho09`) | `type:dev`, `priority:high` (`High`) | 5 | 2026-12-11 | 2026-12-12 | `Depends on WBS-5.5, WBS-6.3` | `Todo` |
| `WBS-6.5` | `[WBS-6.5] Tối ưu hiển thị đa thiết bị` | `[#43]` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | Nguyễn Quang Phố (`@quangpho09`) | `type:dev`, `priority:low` (`Low`) | 5 | 2026-12-12 | 2026-12-13 | `Depends on WBS-6.4` | `Todo` |
| `WBS-7.1` | `[WBS-7.1] Xây dựng Gold Set` | `[#44]` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Nguyễn Quang Phố (`@quangpho09`) | `type:research`, `priority:high` (`High`) | 13 | 2026-12-14 | 2026-12-16 | `Depends on WBS-3.6` | `In Progress` |
| `WBS-7.4` | `[WBS-7.4] Đo lường MRR` | `[#45]` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | Nguyễn Quang Phố (`@quangpho09`) | `type:test`, `priority:high` (`High`) | 3 | 2026-12-17 | 2026-12-18 | `Depends on WBS-7.3` | `Todo` |
| `WBS-8.4` | `[WBS-8.4] Chuẩn bị bảo vệ` | `[#46]` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | Nguyễn Quang Phố (`@quangpho09`) | `type:docs`, `priority:medium` (`Medium`) | 9 | 2026-12-24 | 2026-12-26 | `Depends on WBS-8.1, WBS-8.3` | `Todo` |
