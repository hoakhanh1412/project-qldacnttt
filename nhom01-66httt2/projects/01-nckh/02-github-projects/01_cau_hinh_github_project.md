# Cấu Hình GitHub Project, Bộ Nhãn (Labels), Trường Tùy Chỉnh Và Biểu Mẫu Issue Chuẩn

**Link project:** `https://github.com/users/hoakhanh1412/projects/3`
## 1. Thông Tin Chung & Liên Kết Hạ Tầng GitHub

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Tài liệu đầu vào tham chiếu:**
  - `../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md`
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`
  - `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`
  - `../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`
- **Ngày tạo:** 07/12/2026 — **Phiên bản:** v1.0

### Liên kết hạ tầng bắt buộc trên kho Fork & GitHub Projects

| Hạng mục hạ tầng | Giá trị cấu hình chuẩn của nhóm `nhom01-66httt2` | Trạng thái kiểm tra |
| :--- | :--- | :---: |
| **Tên GitHub Project (cú pháp chuẩn)** | `[QLDACNTT] nhom01-66httt2 - Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô` | Chuẩn hóa tên |
| **URL GitHub Project (chế độ Public)** | `[Cập nhật URL GitHub Project Public sau khi tạo trên tab Projects]` | Chờ cập nhật URL |
| **URL kho Fork của nhóm** | `https://github.com/hoakhanh1412/project-qldacnttt` | Đã xác định |
| **URL tab Issues của kho Fork** | `https://github.com/hoakhanh1412/project-qldacnttt/issues` | Bật `Settings → General → Features → Issues` |
| **Nhánh làm việc chuẩn** | `nhom01-66httt2` (tuyệt đối không commit vào `main`) | Đang hoạt động |
| **Phân quyền thành viên Project** | 5/5 thành viên có tên trong `danhsachnhom.md` được cấp quyền **Write** | Kiểm tra trên `Manage access` |

> **Lưu ý bắt buộc khi tạo Project:**
> 1. Trên kho Fork `hoakhanh1412/project-qldacnttt`, phải vào **Settings → General → Features** và tích chọn **Issues**.
> 2. Trong GitHub Project → **`...` → Settings → Manage access**, phải chuyển **Visibility** sang **Public** để giảng viên có thể truy cập chấm điểm trực tuyến.

---

## 2. Danh Sách Milestones (Ánh Xạ Theo Hạng Mục WBS Cấp 2)

Theo cấu trúc phân rã công việc tại `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`, các hạng mục cấp 2 (`1.0` đến `8.0`) được thiết lập thành **Milestones** trên GitHub Issues và đồng bộ với Custom Field `Phase`:

| STT | Mã WBS Cấp 2 | Tên Milestone trên GitHub | Giá trị Custom Field `Phase` | Ngày hoàn thành dự kiến (Due Date) | Mô tả phạm vi mốc |
| :-: | :---: | :--- | :--- | :---: | :--- |
| 1 | `1.0` | `GĐ1 - 1.0 Quản lý đề tài` | `1.0 Quản lý đề tài` | `2026-12-27` | Khởi động, lập kế hoạch, kiểm soát thay đổi và tổng kết dự án. |
| 2 | `2.0` | `GĐ1 - 2.0 Khảo sát và phân tích yêu cầu` | `2.0 Khảo sát & Yêu cầu` | `2026-11-15` | Khảo sát bài toán dừng máy DENSO, người dùng, yêu cầu chức năng/phi chức năng & phạm vi 3 phân hệ dữ liệu. |
| 3 | `3.0` | `GĐ2 - 3.0 Thu thập và chuẩn hóa tri thức` | `3.0 Dữ liệu & Tri thức` | `2026-11-26` | Thu thập nguồn công khai, trích xuất, làm sạch, áp dụng Schema 16 trường và chuẩn hóa 44 bản ghi sự cố (`da_duyet`). |
| 4 | `4.0` | `GĐ2 - 4.0 Phân tích và thiết kế hệ thống` | `4.0 Thiết kế hệ thống` | `2026-12-02` | Thiết kế kiến trúc tổng thể, luồng truy xuất lai, giao diện prototype và đặc tả Safety Gate ($T_1 = 0,85$). |
| 5 | `5.0` | `GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức` | `5.0 Xây dựng truy xuất AI` | `2026-12-12` | Nạp dữ liệu, tìm kiếm BM25/TF-IDF, ngữ nghĩa, Hybrid Reranking, Safety Gate và tích hợp thành phần. |
| 6 | `6.0` | `GĐ2 - 6.0 Xây dựng giao diện người dùng` | `6.0 Giao diện người dùng` | `2026-12-15` | Trang chính, ô nhập câu hỏi, hiển thị kết quả bám nguồn, cảnh báo an toàn và giao diện responsive. |
| 7 | `7.0` | `GĐ3 - 7.0 Kiểm thử và thực nghiệm` | `7.0 Kiểm thử & Thực nghiệm` | `2026-12-21` | Bộ Gold Set 100 câu (84 nghiệp vụ + 16 ngoài phạm vi), kiểm thử chức năng, đo `Recall@k`, `MRR` và Safety Gate. |
| 8 | `8.0` | `GĐ3 - 8.0 Hoàn thiện và bàn giao` | `8.0 Hoàn thiện & Bàn giao` | `2026-12-27` | Tối ưu hệ thống, tài liệu kỹ thuật, báo cáo NCKH, slide/kịch bản demo và bàn giao hồ sơ. |

*(Lưu ý: Thành viên phụ trách cập nhật lại cột **Due Date** khớp đúng với ngày đặt trên tab Milestones của kho Fork sau khi thống nhất lịch nhóm.)*

---

## 3. Bộ Nhãn Phân Loại Chuẩn (Labels)

Nhóm thiết lập đầy đủ **11 nhãn chuẩn** chia theo 3 nhóm trong mục **Issues → Labels** của kho Fork:

### 3.1. Nhóm loại công việc (`type:*`)

| Tên Label | Màu đề xuất | Ý nghĩa và phạm vi áp dụng |
| :--- | :---: | :--- |
| `type:research` | `#1D76DB` | Công việc khảo sát bài toán, nghiên cứu tài liệu, tổng hợp nguồn kỹ thuật DENSO, xây dựng Gold Set. |
| `type:docs` | `#0075CA` | Soạn thảo tài liệu đặc tả, quản lý dự án, báo cáo NCKH, slide bảo vệ và tài liệu hướng dẫn. |
| `type:design` | `#A2EEEF` | Thiết kế kiến trúc hệ thống, luồng xử lý, JSON Schema 16 trường, đặc tả Safety Gate, mockup UI. |
| `type:dev` | `#0E8A16` | Lập trình xử lý dữ liệu, cài đặt mô-đun truy xuất lai, Safety Gate, xây dựng giao diện web prototype. |
| `type:test` | `#FBCA04` | Kiểm thử chức năng, chạy thực nghiệm đo `Recall@1`, `Recall@3`, `MRR`, kiểm thử từ chối an toàn. |
| `type:change-request` | `#D93F0B` | Yêu cầu thay đổi phạm vi (`[CR-01]`...), đánh giá tác động WBS/tiến độ/nguồn lực theo quy trình CCB. |

### 3.2. Nhóm mức độ ưu tiên (`priority:*`)

| Tên Label | Màu đề xuất | Ý nghĩa và phạm vi áp dụng |
| :--- | :---: | :--- |
| `priority:high` | `#B60205` | Công việc thuộc đường găng, điều kiện tiên quyết hoặc liên quan trực tiếp đến an toàn & tiêu chí cốt lõi. |
| `priority:medium` | `#D93F0B` | Công việc quan trọng triển khai theo tiến độ kế hoạch giai đoạn, không làm tắc ngay lập tức các gói khác. |
| `priority:low` | `#0E8A16` | Công việc bổ trợ, tối ưu giao diện hoặc hoàn thiện định dạng sau khi chức năng lõi đã ổn định. |

### 3.3. Nhóm kiểm soát trạng thái / phạm vi

| Tên Label | Màu đề xuất | Ý nghĩa và phạm vi áp dụng |
| :--- | :---: | :--- |
| `blocked` | `#5319E7` | Issue đang bị chặn do phụ thuộc đầu ra từ Issue khác (`Depends on #id`) hoặc thiếu dữ liệu/phê duyệt. |
| `out-of-scope` | `#000000` | Yêu cầu phát sinh nằm ngoài ranh giới In-Scope (ví dụ: trộn Phân hệ 3 Aftermarket hoặc vi phạm 5 Ranh giới đỏ), dùng để từ chối & đóng Issue `Close as not planned`. |

---

## 4. Cấu Hình Trường Tùy Chỉnh (Custom Fields) & Khung Nhìn (Views)

### 4.1. Trường trạng thái (`Status`) và Custom Fields trên GitHub Project

| Tên trường (Field) | Kiểu dữ liệu (Type) | Giá trị / Quy tắc cấu hình bắt buộc |
| :--- | :--- | :--- |
| `Status` | Single select (mặc định) | Gồm tối thiểu 4 cột theo thứ tự: **`Todo`** → **`In Progress`** → **`In Review`** → **`Done`**. |
| `Phase` | Single select | Ánh xạ 8 hạng mục WBS Cấp 2 (`1.0 Quản lý đề tài` ... `8.0 Hoàn thiện & Bàn giao`). |
| `Priority` | Single select | `High`, `Medium`, `Low` (khớp với nhãn `priority:*` trên Issue). |
| `Estimate` | **Number** | Ước lượng nỗ lực cho 100% Issue (đơn vị: **giờ công** hoặc **ngày công**, ghi thống nhất toàn dự án). |
| `Start Date` | **Date** | Ngày dự kiến bắt đầu gói công việc (`YYYY-MM-DD`). |
| `Target Date` | **Date** | Ngày dự kiến hoàn thành gói công việc (`YYYY-MM-DD`). |

### 4.2. Cấu hình tối thiểu 3 khung nhìn (Views)

| STT | Tên View | Kiểu hiển thị | Quy tắc cấu hình bắt buộc |
| :-: | :--- | :--- | :--- |
| 1 | **View 1 — `Table`** (Danh mục WBS chi tiết) | Table | Hiển thị đầy đủ các cột: `Title`, `Assignees`, `Status`, `Milestone`, `Labels`, `Priority`, `Estimate`, `Start Date`, `Target Date`; bật **Group by** theo `Milestone` hoặc `Phase`. |
| 2 | **View 2 — `Board`** (Bảng Kanban) | Board | Hiển thị thẻ Issue chia theo 4 cột của trường `Status` (`Todo`, `In Progress`, `In Review`, `Done`). |
| 3 | **View 3 — `Roadmap`** (Biểu đồ tiến độ) | Roadmap | Cấu hình trục thời gian theo cặp trường ngày **`Start Date`** và **`Target Date`** để theo dõi tiến độ tổng thể. |

---

## 5. Cấu Hình Biểu Mẫu Mô Tả Issue Chuẩn (Issue Template)

Để thống nhất cách mô tả, theo dõi phụ thuộc và kiểm duyệt kết quả trên toàn bộ dự án NCKH, **mọi thành viên khi tạo mới Issue bắt buộc sử dụng quy ước tiêu đề và biểu mẫu 5 mục chuẩn** dưới đây.

### 5.1. Quy ước đặt tiêu đề Issue

- **Đối với gói công việc WBS:** `[WBS-<mã>] <Tên gói công việc>`
  - *Ví dụ:* `[WBS-3.5] Chuẩn hóa 44 sự cố theo JSON Schema 16 trường`
  - *(Nếu tách nhỏ thêm cấp 3 dạng `x.y.z`, đặt theo `[WBS-x.y.z] <Tên gói công việc>` để khớp 1-1 với `02_bang_anh_xa_wbs_issues.md`.)*
- **Đối với tình huống thay đổi phạm vi:** `[CR-XX] <Tên yêu cầu thay đổi phát sinh>`
  - *Ví dụ:* `[CR-01] Bổ sung bộ từ đồng nghĩa hiện trường cho 44 lỗi robot DENSO`

### 5.2. Nội dung biểu mẫu Issue chuẩn (5 mục bắt buộc — sao chép khi tạo Issue)

```markdown
### 1. Mã WBS
- **Mã WBS:** WBS-x.y (hoặc WBS-x.y.z)
- **Hạng mục / Giai đoạn (Milestone):** [GĐx - Tên hạng mục WBS Cấp 2]
- **Người chịu trách nhiệm thực hiện (R / Assignee):** [@github-username - Họ và tên]
- **Người kiểm duyệt nghiệm thu (A):** [@github-username - Họ và tên]

### 2. Mô tả công việc
- [Mô tả ngắn gọn, rõ ràng phạm vi công việc cần thực hiện, phương pháp/công cụ áp dụng và giới hạn dữ liệu (nếu có).]

### 3. Sản phẩm đầu ra (Deliverable)
- [Liệt kê cụ thể tên tệp, tài liệu, module mã nguồn hoặc bộ dữ liệu bàn giao trong thư mục `nhom01-66httt2/`.]

### 4. Phụ thuộc công việc
- Depends on #[id_issue_lien_quan] *(Ghi rõ mã Issue tiền điều kiện nếu có; nếu là gói công việc khởi đầu không phụ thuộc, ghi: `Không có phụ thuộc tiên quyết`.)*

### 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] [Tiêu chí nghiệm thu cụ thể 1 — kiểm chứng được bằng kết quả hoặc tệp thực tế]
- [ ] [Tiêu chí nghiệm thu cụ thể 2 — kiểm chứng được tính nhất quán, an toàn hoặc KPI]
- [ ] [Tiêu chí nghiệm thu cụ thể 3 — tệp được commit đúng nhánh `nhom01-66httt2` theo chuẩn `[task02]` (hoặc `[task01]`) kèm tham chiếu `Refs #<id>`]
```

> **Quy tắc áp dụng:**
> - **Đủ 5 mục bắt buộc:** Không được bỏ trống bất kỳ mục nào trong 5 mục trên khi mở Issue mới.
> - **Tối thiểu 02 tiêu chí nghiệm thu:** Mục `(5) Tiêu chí nghiệm thu` phải dùng định dạng checklist `- [ ] ...` với tối thiểu **02 gạch đầu dòng** cụ thể, đo lường/kiểm chứng được để người giữ vai trò `A` tích `- [x]` khi kiểm duyệt (`In Review` → `Done`).
> - **Khai báo phụ thuộc tường minh:** Các gói công việc có ràng buộc tuần tự (ví dụ: Thiết kế phụ thuộc Đặc tả, Xây dựng Safety Gate phụ thuộc Thiết kế cơ chế kiểm soát, Kiểm thử phụ thuộc Tích hợp hệ thống) bắt buộc ghi rõ `Depends on #<id>`.

### 5.3. Ví dụ minh họa áp dụng biểu mẫu chuẩn trên dự án DENSO

Dưới đây là mẫu tham khảo khi tạo Issue cho gói công việc **WBS 5.5 — Xây dựng Safety Gate** trong `03_wbs_phan_ra_cong_viec.md`:

```markdown
### 1. Mã WBS
- **Mã WBS:** WBS-5.5
- **Hạng mục / Giai đoạn (Milestone):** GĐ2 - 5.0 Xây dựng hệ thống truy xuất tri thức
- **Người chịu trách nhiệm thực hiện (R / Assignee):** @<github-username-quang-pho> - Nguyễn Quang Phố
- **Người kiểm duyệt nghiệm thu (A):** @hoakhanh1412 - Phạm Thị Khánh Hòa

### 2. Mô tả công việc
- Cài đặt mô-đun Cổng kiểm soát an toàn (Safety Gate) trong pipeline Python (>= 3.10) để kiểm tra mức độ phù hợp điểm truy xuất theo ngưỡng $T_1 = 0,85$, lọc bắt buộc trạng thái `da_duyet` và khóa cứng trường cảnh báo `an_toan`.
- Đảm bảo hệ thống tự động từ chối trả lời các câu hỏi ngoài phạm vi (như Phân hệ 3 Aftermarket) hoặc câu hỏi thiếu căn cứ (Zero Hallucination).

### 3. Sản phẩm đầu ra (Deliverable)
- Mô-đun mã nguồn `safety_gate` trong thư mục mã nguồn dự án và tài liệu mô tả ngưỡng lọc.

### 4. Phụ thuộc công việc
- Depends on #18 (WBS-4.4 Thiết kế cơ chế kiểm soát / Đặc tả Safety Gate)
- Depends on #21 (WBS-5.4 Kết hợp và xếp hạng kết quả Hybrid Retrieval)

### 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Chỉ các bản ghi có `trang_thai_duyet = "da_duyet"` được phép đi qua cổng trả kết quả.
- [ ] Tại ngưỡng $T_1 = 0,85$, hệ thống từ chối an toàn 16/16 câu hỏi ngoài phạm vi trong bộ Gold Set (tỷ lệ mất an toàn = 0%).
- [ ] Trường `an_toan` được giữ nguyên vẹn, không bị cắt xén hoặc tóm tắt sai lệch khi hiển thị.
- [ ] Mã nguồn được commit lên nhánh `nhom01-66httt2` kèm tham chiếu `Refs #<id>`.
```

*(Lưu ý: Số `#18`, `#21` ở ví dụ trên chỉ là mã minh họa; khi tạo Issue thực tế trên GitHub, thay bằng đúng `#id` Issue đã tạo trong kho Fork của nhóm.)*

---

## 6. Ảnh Chụp Màn Hình Minh Chứng Cấu Hình GitHub Project

Sau khi hoàn tất cấu hình trên GitHub Project (chế độ **Public**), nhóm lưu 04 ảnh chụp màn hình rõ nét (dung lượng mỗi ảnh `< 2 MB`) vào thư mục `images/` và hiển thị trực tiếp bên dưới:

### 6.1. View 1 — Table View (Danh mục WBS chi tiết, Group by Milestone/Phase)
![Table View - GitHub Project nhom01-66httt2](images/table_view.png)

### 6.2. View 2 — Board View (Bảng Kanban theo 4 cột Status)
![Board View - GitHub Project nhom01-66httt2](images/board_view.png)

### 6.3. View 3 — Roadmap View (Biểu đồ tiến độ theo Start Date & Target Date)
![Roadmap View - GitHub Project nhom01-66httt2](images/roadmap_view.png)

### 6.4. Mẫu Issue đã review / Tình huống xử lý CR-01
![Issue Review Sample - nhom01-66httt2](images/issue_review_sample.png)
