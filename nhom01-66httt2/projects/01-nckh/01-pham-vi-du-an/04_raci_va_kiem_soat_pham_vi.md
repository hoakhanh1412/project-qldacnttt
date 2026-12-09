# Phân Công Trách Nhiệm (RACI) Và Kiểm Soát Phạm Vi Dự Án.

- **Nhóm thực hiện:** `nhom01-66httt2`
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Dự án:** Dự án 01 — Đề tài Nghiên cứu khoa học (NCKH) *(cập nhật tên đề tài chính thức theo `danhsachnhom.md` và `01_tong_quan_va_muc_tieu.md`)*
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - `danhsachnhom.md`
  - `02_tuyen_bo_pham_vi.md`
  - `03_wbs_phan_ra_cong_viec.md`

---

## 1. Thành Phần Nhân Sự Tham Gia Dự Án

Thông tin thành viên được ánh xạ trực tiếp từ tệp `danhsachnhom.md` của nhóm `nhom01-66httt2`:

| STT | Họ và Tên | Mã Sinh Viên | Ký Hiệu Trong RACI | Vai Trò Dự Án | Phạm Vi Trách Nhiệm Chính |
| :-: | :--- | :---: | :---: | :--- | :--- |
| 1 | Phạm Thị Khánh Hòa | `2451160778` | **Hòa (PM)** | Nhóm trưởng (Project Manager) | Điều phối chung, lập kế hoạch/WBS, theo dõi tiến độ, phê duyệt thay đổi nội bộ và tổng hợp bàn giao |
| 2 | Nguyễn Thắng Đức An | `2451160740` | **An (BA)** | Thành viên (Business Analyst) | Phân tích yêu cầu, quản lý và kiểm soát phạm vi, chủ trì quy trình Change Request, xây dựng đặc tả |
| 3 | Tạ Minh Hiếu | `2451160776` | **Hiếu (Dev/QA)** | Thành viên (Dev/QA) | Tham gia nghiên cứu/xây dựng sản phẩm thử nghiệm, ước lượng, kiểm thử và hỗ trợ quản lý rủi ro |
| 4 | Nguyễn Hữu Thái Bảo | `2251172248` | **Bảo (Dev/QA)** | Thành viên (Dev/QA) | Tham gia nghiên cứu/xây dựng sản phẩm thử nghiệm, kiểm thử và đảm bảo chất lượng đầu ra |
| 5 | Nguyễn Quang Phố | `2251172448` | **Phố (Dev/QA)** | Thành viên (Dev/QA) | Tham gia nghiên cứu/xây dựng sản phẩm thử nghiệm, kiểm thử, đóng gói tài liệu và demo |

> **Lưu ý đồng bộ:** Khi tệp `danhsachnhom.md` cập nhật lại thông tin còn thiếu (tên đề tài, lớp học phần, email, mã sinh viên nếu có điều chỉnh), bảng nhân sự trên cần được đối chiếu giữ đồng bộ.

---

## 2. Quy Ước Vai Trò Trong Ma Trận RACI

Mỗi gói công việc (Work Package) trong WBS được gán vai trò theo 4 mức trách nhiệm chuẩn:

| Ký hiệu | Vai trò (Tiếng Anh) | Ý nghĩa và quy tắc áp dụng |
| :---: | :--- | :--- |
| **R** | **Responsible** (Người thực hiện) | Trực tiếp thực hiện công việc để tạo ra sản phẩm/đầu ra của gói công việc. Mỗi gói công việc phải có ít nhất **01 `R`**. |
| **A** | **Accountable** (Người chịu trách nhiệm cuối cùng) | Chịu trách nhiệm phê duyệt và nghiệm thu kết quả của gói công việc trước nhóm/GVHD. Mỗi gói công việc **chỉ có duy nhất 01 `A`**. |
| **C** | **Consulted** (Người được tham vấn) | Đóng góp ý kiến chuyên môn, cung cấp dữ liệu đầu vào hoặc phản biện trước khi hoàn tất công việc (giao tiếp hai chiều). |
| **I** | **Informed** (Người được thông báo) | Được cập nhật tiến độ, quyết định hoặc kết quả sau khi gói công việc hoàn thành hoặc có thay đổi (giao tiếp một chiều). |

---

## 3. Ma Trận Trách Nhiệm RACI Theo Cấu Trúc WBS

> **Ghi chú đối chiếu với tệp số 3 (`03_wbs_phan_ra_cong_viec.md`):** Tại thời điểm lập tài liệu này, tệp `03_wbs_phan_ra_cong_viec.md` chưa được hợp nhất lên nhánh `nhom01-66httt2`. Bảng dưới đây ánh xạ các thành viên với bộ **mã WBS 3 cấp chuẩn của dự án NCKH**. Ngay sau khi tệp số 3 hoàn tất, BA (`Nguyễn Thắng Đức An`) và PM (`Phạm Thị Khánh Hòa`) sẽ đối chiếu lại mã số và tên gói công việc để khớp 1-1.

| Mã WBS | Giai đoạn (Cấp 2) / Gói công việc (Cấp 3) | Hòa (PM) | An (BA) | Hiếu (Dev/QA) | Bảo (Dev/QA) | Phố (Dev/QA) | Đầu ra dự kiến |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1** | **Khởi tạo & Xác định phạm vi dự án NCKH** | | | | | | |
| 1.1.1 | Xác định tổng quan, mục tiêu SMART & các bên liên quan | **A / R** | **C** | **I** | **I** | **I** | `01_tong_quan_va_muc_tieu.md` |
| 1.1.2 | Xây dựng tuyên bố phạm vi (In-Scope / Out-of-Scope) | **A** | **R** | **C** | **C** | **C** | `02_tuyen_bo_pham_vi.md` |
| 1.1.3 | Lập cây WBS 3 cấp và Từ điển WBS | **A / R** | **C** | **C** | **I** | **I** | `03_wbs_phan_ra_cong_viec.md` |
| 1.1.4 | Thiết lập ma trận RACI & quy trình kiểm soát phạm vi | **A** | **R** | **I** | **I** | **I** | `04_raci_va_kiem_soat_pham_vi.md` |
| 1.1.5 | Thống nhất đề cương NCKH gốc & phân công repo nhóm | **A / R** | **C** | **I** | **I** | **I** | `danhsachnhom.md`, tài liệu NCKH gốc |
| **1.2** | **Nghiên cứu tổng quan & Phân tích bài toán** | | | | | | |
| 1.2.1 | Khảo sát tài liệu khoa học, các nghiên cứu liên quan | **A** | **R** | **R** | **C** | **C** | Báo cáo tổng quan tài liệu (Literature Review) |
| 1.2.2 | Thu thập, phân tích yêu cầu bài toán và dữ liệu đầu vào | **A** | **R** | **C** | **R** | **I** | Tài liệu đặc tả yêu cầu & mô tả dữ liệu |
| 1.2.3 | Xác định tiêu chí đánh giá mô hình/hệ thống NCKH | **C** | **A / R** | **C** | **C** | **C** | Bộ chỉ số và tiêu chí nghiệm thu kỹ thuật |
| **1.3** | **Lập kế hoạch chi tiết & Quản lý rủi ro** | | | | | | |
| 1.3.1 | Lập kế hoạch tiến độ (Gantt), phân bổ nguồn lực | **A / R** | **C** | **I** | **I** | **I** | Bảng kế hoạch tiến độ & nhân lực |
| 1.3.2 | Ước lượng chi phí và dự trù tài nguyên thực hiện | **A** | **C** | **R** | **C** | **I** | Bảng dự toán chi phí/tài nguyên |
| 1.3.3 | Nhận diện, đánh giá rủi ro và lập phương án ứng phó | **A** | **C** | **R** | **R** | **C** | Sổ đăng ký rủi ro (Risk Register) |
| **1.4** | **Thiết kế, Triển khai & Thử nghiệm NCKH** | | | | | | |
| 1.4.1 | Thiết kế kiến trúc giải pháp / mô hình / quy trình thực nghiệm | **A** | **C** | **R** | **R** | **C** | Tài liệu thiết kế giải pháp / kiến trúc |
| 1.4.2 | Xây dựng nguyên mẫu (Prototype) / cài đặt thuật toán | **I** | **C** | **A / R** | **R** | **R** | Mã nguồn / mô hình thử nghiệm |
| 1.4.3 | Kiểm thử chức năng, chạy thực nghiệm & thu thập kết quả | **I** | **C** | **C** | **A / R** | **R** | Nhật ký kiểm thử & bảng kết quả thực nghiệm |
| 1.4.4 | Phân tích kết quả, tối ưu và đối chiếu mục tiêu đề tài | **A** | **R** | **C** | **C** | **R** | Báo cáo đánh giá kết quả thực nghiệm |
| **1.5** | **Tổng kết, Báo cáo & Nghiệm thu** | | | | | | |
| 1.5.1 | Tổng hợp và hoàn thiện báo cáo tổng kết NCKH | **A / R** | **R** | **C** | **C** | **R** | Báo cáo tổng kết đề tài NCKH |
| 1.5.2 | Chuẩn bị slide thuyết trình, kịch bản bảo vệ & demo | **A** | **C** | **C** | **C** | **R** | Slide trình chiếu & kịch bản demo |
| 1.5.3 | Rà soát chất lượng hồ sơ, nộp bài & nghiệm thu với GVHD | **A / R** | **R** | **I** | **I** | **I** | Hồ sơ hoàn chỉnh trên nhánh `nhom01-66httt2` |

### Kiểm tra tính hợp lệ của ma trận RACI
- **Nguyên tắc duy nhất một `A`:** Tất cả các gói công việc từ `1.1.1` đến `1.5.3` đều chỉ có đúng **01** người giữ vai trò `A`.
- **Nguyên tắc có ít nhất một `R`:** Mọi gói công việc đều có người trực tiếp thực hiện (`R` hoặc `A / R`).
- **Cân bằng tải công việc:**
  - `Hòa (PM)` giữ `A` ở các hạng mục điều phối, kế hoạch, phạm vi và tổng hợp báo cáo.
  - `An (BA)` chịu trách nhiệm chính (`R` / `A`) về phạm vi, yêu cầu, kiểm soát thay đổi và phân tích kết quả.
  - `Hiếu`, `Bảo`, `Phố (Dev/QA)` luân phiên giữ `A / R` ở các gói kỹ thuật cốt lõi (cài đặt prototype, kiểm thử thực nghiệm, hoàn thiện demo/báo cáo).

---

## 4. Quy Trình Kiểm Soát Phạm Vi Và Xử Lý Thay Đổi (Scope Control & Change Request)

### 4.1. Đường cơ sở phạm vi (Scope Baseline)
Mọi thay đổi trong quá trình thực hiện đề tài NCKH phải được đối chiếu với **Đường cơ sở phạm vi (Scope Baseline)** gồm 3 thành phần:
1. **Tuyên bố phạm vi dự án** (`02_tuyen_bo_pham_vi.md`): ranh giới Trong phạm vi (In-Scope) và Ngoài phạm vi (Out-of-Scope), tiêu chí nghiệm thu.
2. **Cấu trúc phân rã công việc WBS** (`03_wbs_phan_ra_cong_viec.md`): toàn bộ hạng mục và gói công việc đã thống nhất.
3. **Từ điển WBS** (trong `03_wbs_phan_ra_cong_viec.md`): mô tả chi tiết công việc và đầu ra của từng gói WBS.

> **Nguyên tắc chống trôi phạm vi (Anti-Scope Creep):** Không thành viên nào được tự ý thêm tính năng, thay đổi hướng nghiên cứu, cắt bỏ đầu ra hoặc thay đổi tiêu chí nghiệm thu khi chưa có **Yêu cầu thay đổi (Change Request - CR)** được phê duyệt chính thức.

### 4.2. Phân loại mức độ thay đổi phạm vi

| Mức độ | Mô tả điển hình | Thẩm quyền phê duyệt | Thời hạn xử lý tối đa |
| :--- | :--- | :--- | :---: |
| **Mức 1 — Nhỏ (Minor)** | Điều chỉnh chi tiết nội bộ của 01 gói công việc WBS (đổi công cụ hỗ trợ, điều chỉnh nhỏ bố cục tài liệu), **không** làm thay đổi mục tiêu SMART, **không** trễ mốc bàn giao và **không** đổi In-Scope/Out-of-Scope. | **PM** (`Phạm Thị Khánh Hòa`) sau khi tham vấn **BA** (`Nguyễn Thắng Đức An`) | 24 giờ |
| **Mức 2 — Trung bình (Moderate)** | Bổ sung/điều chỉnh gói công việc cấp 3 trong WBS, thay đổi phương pháp thử nghiệm hoặc phân bổ lại nguồn lực giữa các thành viên, có ảnh hưởng cục bộ đến tiến độ nội bộ (< 3 ngày) nhưng **không** đổi mục tiêu cốt lõi đề tài. | **PM** phê duyệt dựa trên đồng thuận của đa số thành viên nhóm (≥ 3/5 thành viên) | 48 giờ |
| **Mức 3 — Lớn (Major)** | Thay đổi tên/mục tiêu đề tài NCKH, thay đổi ranh giới In-Scope/Out-of-Scope, thay đổi sản phẩm bàn giao chính hoặc làm trễ hạn nộp bài của học phần. | **PM + Toàn bộ nhóm** thống nhất đề xuất, trình **GVHD (TS. Đỗ Oanh Cường)** phê duyệt | 3–5 ngày |

### 4.3. Lưu đồ quy trình xử lý Change Request (CR)

```mermaid
flowchart TD
    A["Bước 1: Thành viên đề xuất thay đổi (Tạo phiếu CR)"] --> B["Bước 2: BA tiếp nhận, ghi nhận vào Change Log & phân loại mức độ"]
    B --> C["Bước 3: Đánh giá tác động (Phạm vi, WBS, Tiến độ, RACI, Rủi ro)"]
    C --> D{"Bước 4: Thẩm quyền phê duyệt?"}
    D -->|"Mức 1 (Nhỏ)"| E1["PM xem xét & quyết định"]
    D -->|"Mức 2 (Trung bình)"| E2["Họp nhóm & PM phê duyệt"]
    D -->|"Mức 3 (Lớn)"| E3["PM & nhóm thống nhất -> Trình GVHD phê duyệt"]
    E1 --> F{"Được phê duyệt?"}
    E2 --> F
    E3 --> F
    F -->|"Từ chối"| G["Ghi lý do từ chối vào Change Log, thông báo người đề xuất & giữ nguyên Baseline"]
    F -->|"Phê duyệt"| H["Bước 5: Cập nhật Scope Baseline (Tệp 02, WBS 03, RACI 04)"]
    H --> I["Commit thay đổi lên nhánh nhom01-66httt2 & thông báo toàn nhóm"]
    I --> J["Bước 6: Thực hiện gói công việc cập nhật, nghiệm thu & đóng CR"]
```

### 4.4. Chi tiết các bước thực hiện quy trình Change Request  

1. **Bước 1 — Đề xuất thay đổi (Initiate CR):**
   - Bất kỳ thành viên nào (hoặc theo góp ý từ GVHD) phát hiện nhu cầu thay đổi phạm vi đều điền **Phiếu yêu cầu thay đổi (mục 4.5)**, nêu rõ phần thay đổi, lý do và mã WBS liên quan.
2. **Bước 2 — Tiếp nhận và phân loại (Log & Classify):**
   - **BA (`Nguyễn Thắng Đức An`)** kiểm tra tính hợp lệ của đề xuất, cấp mã định danh `CR-XX`, ghi nhận vào **Nhật ký thay đổi (Change Log)** và phân loại theo 3 mức (Nhỏ / Trung bình / Lớn).
3. **Bước 3 — Đánh giá tác động (Impact Assessment):**
   - **BA** phối hợp **PM (`Phạm Thị Khánh Hòa`)** và thành viên liên quan đánh giá tác động trên 4 khía cạnh:
     - *Phạm vi & WBS:* Cần thêm, sửa hay loại bỏ gói công việc nào trong `02_tuyen_bo_pham_vi.md` và `03_wbs_phan_ra_cong_viec.md`?
     - *Tiến độ:* Có làm trễ các cột mốc (Milestone) hoặc đường găng (Critical Path) không?
     - *Nhân lực & RACI:* Có cần điều chỉnh lại vai trò `R / A / C / I` trong `04_raci_va_kiem_soat_pham_vi.md` không?
     - *Chất lượng & Rủi ro:* Có phát sinh rủi ro kỹ thuật hoặc ảnh hưởng tiêu chí nghiệm thu không?
4. **Bước 4 — Thẩm định và phê duyệt (Review & Approve):**
   - Trình cấp có thẩm quyền tương ứng với mức độ thay đổi (xem bảng mục 4.2). Quyết định cuối cùng có 3 trạng thái: **Approved (Phê duyệt)**, **Approved with Conditions (Phê duyệt có điều kiện)** hoặc **Rejected (Từ chối)**.
5. **Bước 5 — Cập nhật Đường cơ sở và thông báo (Update Baseline & Communicate):**
   - Nếu được phê duyệt: **BA** và **PM** cập nhật đồng bộ các tệp bị ảnh hưởng (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`), commit lên nhánh `nhom01-66httt2` theo chuẩn và thông báo toàn nhóm.
   - Nếu bị từ chối: Lưu lý do từ chối trong Change Log để làm cơ sở đối chiếu, giữ nguyên đường cơ sở hiện hành.
6. **Bước 6 — Giám sát thực hiện và đóng CR (Track & Close):**
   - **PM** theo dõi việc thực thi thay đổi theo phân công RACI mới; sau khi sản phẩm đầu ra đạt tiêu chí nghiệm thu, **BA** chuyển trạng thái CR sang `Closed`.

### 4.5. Biểu mẫu Phiếu Yêu Cầu Thay Đổi Phạm Vi (Change Request Form)

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST)
- **Mã CR:** CR-01
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ tên - Vai trò]
- **Mức độ thay đổi:** [ ] Mức 1 (Nhỏ)  |  [ ] Mức 2 (Trung bình)  |  [ ] Mức 3 (Lớn)
- **Mã WBS / Tài liệu liên quan:** [Ví dụ: WBS 1.4.2, tệp 02_tuyen_bo_pham_vi.md]

1. **Mô tả nội dung cần thay đổi:**
   - Trạng thái hiện tại (Baseline): ...
   - Nội dung đề xuất thay đổi: ...
2. **Lý do và tính cấp thiết:**
   - ...
3. **Đánh giá tác động (Impact Assessment):**
   - Tác động phạm vi / WBS: ...
   - Tác động tiến độ: ...
   - Tác động nhân lực / RACI: ...
   - Tác động chất lượng / rủi ro: ...
4. **Kết quả phê duyệt:**
   - Trạng thái: [ ] Phê duyệt  |  [ ] Từ chối
   - Người phê duyệt & Ngày duyệt: ...
   - Ghi chú / Điều kiện kèm theo: ...
```

### 4.6. Nhật Ký Theo Dõi Thay Đổi Phạm Vi (Scope Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả tóm tắt thay đổi | Mức độ | Tác động chính | Người phê duyệt | Trạng thái |
| :---: | :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| `CR-00` | *(Khởi tạo)* | Nhóm `nhom01-66httt2` | Thiết lập đường cơ sở phạm vi ban đầu (Task 01) | — | Baseline ban đầu | PM (`Phạm Thị Khánh Hòa`) | `Baseline` |
 
