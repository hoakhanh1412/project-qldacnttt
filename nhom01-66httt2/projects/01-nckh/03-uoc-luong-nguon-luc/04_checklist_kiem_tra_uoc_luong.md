# 04_CHECKLIST_KIEM_TRA_UOC_LUONG

## 1. THÔNG TIN CHUNG

| Nội dung | Thông tin |
|---|---|
| Học phần | Quản lý dự án công nghệ thông tin |
| Tên bài thực hành | TH3 - Ước lượng và đánh giá nguồn lực dự án |
| Nhiệm vụ | TASK 03 |
| Nhóm | nhom01-66httt2 |
| Tên dự án | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô DENSO Việt Nam |
| Người thực hiện | Nguyễn Quang Phố |
| Thời gian cập nhật checklist | 21/12/2026 *(cập nhật Hướng A: PERT v3.0 `294,65`h / `360,00`h khả dụng)* |


### 1.1. Mục đích

Tài liệu này được xây dựng nhằm kiểm tra mức độ hoàn thiện của các nội dung trong TASK 03, bao gồm:

- Kiểm tra phạm vi và độ bao phủ của các gói công việc WBS cấp 3.
- Kiểm tra phương pháp ước lượng Bottom-Up và PERT ba điểm.
- Đánh giá năng lực, thời gian khả dụng và mức độ sử dụng nguồn lực của từng thành viên.
- Kiểm tra khả năng đáp ứng về nhân lực, hạ tầng, phần mềm, dữ liệu và ngân sách.
- Kiểm tra việc cân bằng nguồn lực và đồng bộ thông tin lên GitHub Projects.
- Kiểm tra lịch sử commit của các thành viên trong nhóm.

### 1.2. Quy ước đánh dấu

| Ký hiệu | Ý nghĩa |
|---|---|
| [x] | Đã hoàn thành và có minh chứng |
| [~] | Đã thực hiện một phần, cần bổ sung hoặc xác minh |
| [ ] | Chưa thực hiện hoặc chưa có minh chứng |
| N/A | Không áp dụng, phải giải thích lý do |

---

## 2. CHECKLIST NHÓM A - PHẠM VI VÀ ĐỘ BAO PHỦ

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C01 | 100% WBS cấp 3 thuộc phạm vi In-Scope và Issue tương ứng có dòng ước lượng. | [x] | `02_bang_uoc_luong_pert_wbs.md` (Phần 2) và `02_bang_anh_xa_wbs_issues.md`: bao phủ đủ **42/42 gói WBS Cấp 3** (`WBS-1.1`–`8.5`). |
| C02 | Đã tính đến các công việc ẩn như họp, làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo và chuẩn bị slide. | [x] | `02_bang_uoc_luong_pert_wbs.md` (Mục 1.3 & Phần 2): phân bổ rõ `WBS-1.3` (họp/CR), `3.1–3.6`/`7.1` (dữ liệu), `5.7` (tích hợp), `7.2–7.6`/`8.1` (test/fix bug), `8.2–8.3` (báo cáo), `8.4` (slide/demo). |
| C03 | Không đưa các công việc Out-of-Scope vào phạm vi ước lượng. | [x] | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1.1) & `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1.1): loại trừ hoàn toàn 09 hạng mục Out-of-Scope & Phân hệ 3 Aftermarket (`CR-002` / `#36`). |
| C04 | Có phân loại nguồn lực nhân lực và 3 nhóm nguồn lực phi nhân sự: hạ tầng, phần mềm/API/dữ liệu, ngân sách/dự phòng. | [x] | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2 & Mục 5) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 2–4): đủ 4 nhóm RBS với đơn vị thống nhất (`person-hours`, `VNĐ`). |

### Nhận xét nhóm A

Nhóm đã hoàn thiện bao phủ 100% 42 gói WBS Cấp 3 In-Scope (bao gồm cả 6 nhóm công việc ẩn), tách biệt triệt để 09 hạng mục Out-of-Scope và phân loại đầy đủ 4 nhóm nguồn lực RBS.

---

## 3. CHECKLIST NHÓM B - PHƯƠNG PHÁP VÀ ĐỘ TIN CẬY ƯỚC LƯỢNG

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C05 | Bảng PERT có đầy đủ O, M, P; bảo đảm O ≤ M ≤ P và tính đúng E, sigma theo công thức. | [x] | `02_bang_uoc_luong_pert_wbs.md` (v3.0, Phần 2 & Phần 3): bỏ hoàn toàn gán đối xứng `±20%`, 42/42 dòng có $0 < O \le M \le P$ lệch phải thực tế; `E_tổng = 294,65h`, $\sum V_i = 57,22$, $\sigma_{\text{tổng}} = \sqrt{57,22} = 7,56$h (đạt chuẩn `P01–P09`). |
| C06 | Các gói công việc có sigma lớn được nhận diện và cảnh báo rủi ro. | [x] | `02_bang_uoc_luong_pert_wbs.md` (Phần 2 cột Cảnh báo rủi ro & Phần 5): đánh dấu 09 gói rủi ro Cao ($\sigma \ge 1,50$h hoặc $P-O \ge 9$h: `1.3`, `3.2`, `3.5`, `5.3`, `5.4`, `5.5`, `5.7`, `7.1`, `8.3`) kèm biện pháp giảm thiểu. |
| C07 | Mỗi gói công việc có Basis of Estimates làm căn cứ cho việc ước lượng. | [x] | `02_bang_uoc_luong_pert_wbs.md` (Phần 2 cột `Basis of Estimates`): ghi định lượng cụ thể cho cả 42 dòng (`44` lỗi, `16` trường, `100` câu Gold Set, `8` buổi họp, `15` test case...). |
| C08 | Có sử dụng Focus Factor trong khoảng 0.70–0.80 và Contingency Reserve từ 10%–20%. | [x] | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3: `Focus Factor = 0,75`), `02_` (Phần 3) & `05_` (Mục 4.4): tách dòng riêng **Quỹ dự phòng `15%`** = `44,20`h (`4.736.760 VNĐ`). |

### 3.1. Công thức cần kiểm tra

Ước lượng PERT:

E = (O + 4M + P) / 6

Độ lệch chuẩn:

sigma = (P - O) / 6

Trong đó:

- O: Thời gian ước lượng trong điều kiện thuận lợi.
- M: Thời gian ước lượng có khả năng xảy ra cao nhất.
- P: Thời gian ước lượng trong điều kiện bất lợi.
- E: Giá trị kỳ vọng dùng để lập kế hoạch.
- sigma: Mức độ bất định của công việc.

Quỹ giờ khả dụng:

Available Hours = Số tuần thực hiện × Giờ rảnh/tuần × Focus Factor

Tỷ lệ sử dụng nguồn lực:

Utilization = Tổng giờ E được giao / Available Hours × 100%

Dự phòng:

Contingency Reserve = Tổng E × Tỷ lệ dự phòng

Nhóm sử dụng mức dự phòng 15% trong dự toán hiện có. Cần bảo đảm khoản dự phòng được tính riêng, không sử dụng để thay thế cho việc ước lượng thiếu các công việc.

### Nhận xét nhóm B

Nhóm đã hoàn thiện lại toàn bộ bảng PERT (`02_bang_uoc_luong_pert_wbs.md` v3.0) bỏ hoàn toàn ước lượng đối xứng `±20%`, đưa tổng nỗ lực `E_tổng = 294,65`h vào đúng chuẩn đề tài AI/RAG sinh viên IT Việt Nam (`280–550h`), bổ sung phương sai $V_i$, độ lệch chuẩn hợp nhất $\sqrt{\sum V_i} = 7,56$h, khoảng tin cậy `68,26% / 95,45% / 99,73%`, $Z$-score ngân sách giờ công đường găng (`Z = +4,21` với dự phòng 15%) và danh sách 09 gói rủi ro cao.

---

## 4. CHECKLIST NHÓM C - CAPACITY VÀ TÍNH KHẢ THI

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C09 | Available Hours đã trừ thời gian học tập, lịch thi và công việc cá nhân của từng thành viên. | [x] | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.2) & `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2.1): `12,00h/tuần × 0,75 × 8 tuần = 72,00h/người`, tổng `360,00h` (đã trừ lịch học & thi ĐH Thủy Lợi). |
| C10 | Sau khi cân bằng, không còn thành viên có Utilization trên 100%; chênh lệch tải được kiểm soát hợp lý. | [x] | `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.2 Bảng A, B & C): loại bỏ 6/6 điểm quá tải cục bộ (`0/15` ô vượt `100%`); toàn dự án 5 thành viên đạt `80,56%–83,33%` (chênh lệch `2,77` điểm % `<= 20%`). |
| C11 | Có Skill Matrix, xác định Skill Gap, SPOF và biện pháp khắc phục. | [x] | `01_` (Mục 4.2–4.3) & `03_` (Mục 3.1–3.2): bảng Skill Matrix 1–5, 5 Gap / 3 SPOF, trích `12,00` giờ đào tạo vào PERT và phân công `Pair Work` / `Backup`. |
| C12 | Dữ liệu, phần cứng, Cloud, phần mềm và ngân sách có phương án đáp ứng khả thi. | [x] | `01_` (Mục 5 Bảng 8.3), `03_` (Mục 4) & `05_` (Mục 5): xác nhận nguồn mở hợp pháp DENSO, Laptop + Colab Free, Fallback cục bộ `0 VNĐ`, ngân sách thực chi `<= 575.000 VNĐ/nhóm`. |

### 4.1. Các nội dung cần đối chiếu

**a. Nguồn lực nhân sự**

Nhóm có 5 thành viên tham gia dự án:

| Thành viên | Vai trò |
|---|---|
| Phạm Thị Khánh Hòa | Project Manager |
| Nguyễn Thắng Đức An | Business Analyst |
| Tạ Minh Hiếu | Developer / QA / Scope Control |
| Nguyễn Hữu Thái Bảo | Developer / QA / Planning |
| Nguyễn Quang Phố | Developer / QA |

Theo bảng PERT chuẩn hóa (`02_bang_uoc_luong_pert_wbs.md` v3.0) và dự toán (`05_du_toan_chi_phi_va_ha_tang.md` v1.2), tổng nỗ lực kỳ vọng `E` là **`294,65` giờ công** trên quỹ giờ khả dụng **`360,00` giờ** (`Utilization` toàn dự án `81,85%`; sau cân bằng mọi thành viên đều đạt `80,56%–83,33%`).

**b. Nguồn lực hạ tầng và dữ liệu**

Các nguồn lực đã được đề cập trong kế hoạch của nhóm:

- 5 máy tính cá nhân của các thành viên.
- 2–3 thiết bị di động hoặc máy tính bảng phục vụ kiểm tra giao diện.
- Google Colab hoặc Kaggle Free phục vụ thử nghiệm GPU.
- VS Code, Python, Git và GitHub.
- Bộ dữ liệu 44 bản ghi sự cố thuộc 13 nhóm thiết bị.
- Gold Set gồm 100 câu hỏi, trong đó có 84 câu hỏi nghiệp vụ và 16 câu hỏi ngoài phạm vi.
- Phương án sử dụng BM25/TF-IDF và mô hình embedding mã nguồn mở khi cần hạn chế chi phí API.

**c. Nguồn lực ngân sách**

Theo dự toán hiện có:

| Khoản mục | Giá trị dự kiến |
|---|---:|
| Chi phí nhân công quy đổi (`294,65h` PERT) | 30.578.400 VNĐ |
| Chi phí phi nhân công | 1.000.000 VNĐ |
| Tổng chi phí cơ sở | 31.578.400 VNĐ |
| Dự phòng 15% (`44,20h`) | 4.736.760 VNĐ |
| Tổng ngân sách dự kiến (BAC) | 36.315.160 VNĐ |

Đây là giá trị quy đổi phục vụ lập dự toán dự án, không đồng nghĩa với số tiền nhóm thực tế phải chi trả (thực chi tiền mặt sinh viên tối đa `575.000 VNĐ/nhóm`).

### Nhận xét nhóm C

Nhóm đã chứng minh đầy đủ tính khả thi về năng lực nhân sự (`360,00` giờ khả dụng > `338,85` giờ tổng kế hoạch có dự phòng), cân bằng tải hết 100% điểm quá tải cục bộ, xử lý 3 SPOF bằng `Pair Work` và chuẩn bị phương án dự phòng miễn phí `0 VNĐ` cho hạ tầng/API.

---

## 5. CHECKLIST NHÓM D - GITHUB PROJECTS VÀ QUẢN LÝ GIT

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C13 | Estimate, Start Date và Target Date trên GitHub Projects khớp với bảng PERT sau khi cân bằng. | [x] | Đã cập nhật trực tiếp 34/34 cột `Estimate` trên `https://github.com/users/hoakhanh1412/projects/3` (tổng hiển thị chính xác **`295` giờ**, khớp `round(294,65h)`), đồng thời sửa `Target Date` của `#43` (`WBS-6.5`) từ `15/12/2026` về `13/12/2026` khớp `GĐ2`. |
| C14 | 100% thành viên tự cập nhật phần việc và có ít nhất một commit với nội dung `[task03]`. | [~] | Các thành viên đã có commit `[task03]`; sau khi chuẩn hóa PERT v3.0 (Hướng A), cần đẩy commit xác nhận đồng bộ đầy đủ 5/5 thành viên. |
| C15 | Không làm việc trên nhánh main, không sửa tệp gốc và không commit các tệp không liên quan. | [x] | Toàn bộ thay đổi thực hiện trên nhánh `nhom01-66httt2`, không chạm `main`, không sửa tệp gốc kho lưu trữ. |

### 5.1. Quy định Git cần tuân thủ

- Sử dụng nhánh nhóm `nhom01-66httt2`.
- Không commit trực tiếp lên nhánh `main`.
- Không tự ý chỉnh sửa README.md, .gitignore hoặc các thư mục mẫu không thuộc phạm vi được giao.
- Không đưa tệp tạm, tệp rác hoặc nội dung không liên quan vào repository.
- Mỗi thành viên cần có commit cá nhân thể hiện phần việc TASK 03.

Thông điệp commit đề xuất:

`docs(nhom01-66httt2): [task03] hoan thien checklist uoc luong`

### Nhận xét nhóm D

Nhóm cần hoàn thiện việc đồng bộ dữ liệu giữa bảng ước lượng và GitHub Projects. Đồng thời, cần kiểm tra lịch sử commit để xác nhận mức độ tham gia của tất cả thành viên.

Việc cập nhật Estimate, Start Date và Target Date cần dựa trên kết quả ước lượng và cân bằng nguồn lực, không cập nhật tùy ý.

---

## 6. TỔNG HỢP KẾT QUẢ CHECKLIST

| Nhóm | Tổng tiêu chí | [x] Hoàn thành | [~] Một phần | [ ] Chưa xác nhận |
|---|---:|---:|---:|---:|
| A - Phạm vi và độ bao phủ | 4 | 4 | 0 | 0 |
| B - Phương pháp và độ tin cậy | 4 | 4 | 0 | 0 |
| C - Capacity và tính khả thi | 4 | 4 | 0 | 0 |
| D - GitHub Projects và Git | 3 | 2 | 1 | 0 |
| **Tổng cộng** | **15** | **14** | **1** | **0** |



---

## 7. KẾT LUẬN VÀ XÁC NHẬN

Checklist này là tài liệu kiểm tra chất lượng đầu ra của TASK 03, giúp nhóm theo dõi mức độ hoàn thiện của công việc và phát hiện những nội dung còn thiếu trước khi nghiệm thu.

Nhóm cần bảo đảm các số liệu trong checklist thống nhất với ba tài liệu chính:

- `01_co_cau_va_nang_luc_nguon_luc.md`
- `02_bang_uoc_luong_pert_wbs.md`
- `03_danh_gia_va_can_bang_nguon_luc.md`

Sau khi hoàn thiện, nhóm cần kiểm tra lại GitHub Projects và lịch sử commit trước khi xác nhận hoàn thành TASK 03.

| Người thực hiện | Vai trò | Xác nhận |
|---|---|---|
| Nguyễn Quang Phố | Thành viên thực hiện checklist | Chờ xác nhận |
| Phạm Thị Khánh Hòa | Project Manager | Chờ phê duyệt |

---


