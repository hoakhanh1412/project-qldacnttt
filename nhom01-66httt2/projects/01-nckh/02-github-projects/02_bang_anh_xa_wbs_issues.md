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
- **Ngày lập:** 07/12/2026 — **Phiên bản:** v1.0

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
| `WBS-1.1` | `[WBS-1.1] Khởi động đề tài` | `[#id]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 4 | 2026-11-02 | 2026-11-06 | Không có phụ thuộc | `Done` |
| `WBS-1.2` | `[WBS-1.2] Lập kế hoạch` | `[#id]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:high` (`High`) | 6 | 2026-11-07 | 2026-11-12 | `Depends on WBS-1.1` | `Done` |
| `WBS-1.3` | `[WBS-1.3] Theo dõi và kiểm soát` | `[#id]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:medium` (`Medium`) | 6 | 2026-11-13 | 2026-12-20 | `Depends on WBS-1.2` | `In Progress` |
| `WBS-1.4` | `[WBS-1.4] Tổng kết` | `[#id]` | `GĐ1 - 1.0 Quản lý đề tài` | Phạm Thị Khánh Hòa (`@hoakhanh1412`) | `type:docs`, `priority:medium` (`Medium`) | 4 | 2026-12-21 | 2026-12-27 | `Depends on WBS-8.5` | `Todo` |
