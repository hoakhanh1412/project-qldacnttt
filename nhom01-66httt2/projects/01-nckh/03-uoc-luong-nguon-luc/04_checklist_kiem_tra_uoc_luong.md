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
| Thời gian lập checklist | 14/12/2026 |
| Thư mục | projects/01-nckh/03-uoc-luong-nguon-luc/ |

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
| C01 | 100% WBS cấp 3 thuộc phạm vi In-Scope và Issue tương ứng có dòng ước lượng. | [~] | WBS của dự án gồm 42 gói công việc cấp 3 thuộc 8 nhóm công việc. Cần đối chiếu bảng ánh xạ WBS - Issue và bảng PERT để xác nhận đủ 42 dòng. |
| C02 | Đã tính đến các công việc ẩn như họp, làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo và chuẩn bị slide. | [~] | Đã xác định các hoạt động chính trong quá trình phát triển hệ thống. Cần kiểm tra lại bảng PERT để bảo đảm các công việc ẩn đã được phân bổ giờ công cụ thể. |
| C03 | Không đưa các công việc Out-of-Scope vào phạm vi ước lượng. | [x] | Tài liệu phạm vi dự án và danh sách Out-of-Scope. Các nội dung ngoài phạm vi, bao gồm dữ liệu Aftermarket, đã được loại khỏi phạm vi thực hiện theo CR-002. |
| C04 | Có phân loại nguồn lực nhân lực và 3 nhóm nguồn lực phi nhân sự: hạ tầng, phần mềm/API/dữ liệu, ngân sách/dự phòng. | [~] | Tài liệu dự toán và hạ tầng của nhóm đã đề cập 5 thành viên, máy tính cá nhân, GPU Colab/Kaggle, công cụ phần mềm, dữ liệu và ngân sách. Cần đối chiếu đầy đủ với tài liệu RBS. |

### Nhận xét nhóm A

Nhóm đã xác định được phạm vi dự án và có danh sách 42 gói công việc WBS cấp 3. Các nội dung ngoài phạm vi đã được phân biệt với công việc cần thực hiện.

Tuy nhiên, cần tiếp tục đối chiếu từng WBS cấp 3 với Issue tương ứng và bảng ước lượng PERT để bảo đảm không bỏ sót công việc. Những hoạt động hỗ trợ như tích hợp, kiểm thử, sửa lỗi và hoàn thiện báo cáo cũng cần được thể hiện rõ trong kế hoạch.

---

## 3. CHECKLIST NHÓM B - PHƯƠNG PHÁP VÀ ĐỘ TIN CẬY ƯỚC LƯỢNG

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C05 | Bảng PERT có đầy đủ O, M, P; bảo đảm O ≤ M ≤ P và tính đúng E, sigma theo công thức. | [ ] | Đối chiếu file `02_bang_uoc_luong_pert_wbs.md`. Chưa có bảng PERT chi tiết đầy đủ để xác nhận toàn bộ các dòng. |
| C06 | Các gói công việc có sigma lớn được nhận diện và cảnh báo rủi ro. | [ ] | Cần bổ sung cột nhận xét rủi ro trong bảng PERT và xác định những gói có độ bất định cao. |
| C07 | Mỗi gói công việc có Basis of Estimates làm căn cứ cho việc ước lượng. | [~] | Nhóm đã xác định quy mô công việc và khối lượng dữ liệu của dự án. Cần bổ sung căn cứ cụ thể cho từng gói WBS, chẳng hạn số tài liệu, số bản ghi, số chức năng hoặc số lần kiểm thử. |
| C08 | Có sử dụng Focus Factor trong khoảng 0.70–0.80 và Contingency Reserve từ 10%–20%. | [~] | Dự toán nhóm đã sử dụng mức dự phòng 15%. Tuy nhiên, cần bổ sung Focus Factor cho từng thành viên và kiểm tra cách tính Available Hours. |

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

Nhóm đã có định hướng sử dụng phương pháp Bottom-Up kết hợp PERT ba điểm. Dự toán hiện tại cũng đã xác định khoản dự phòng 15%.

Các nội dung cần hoàn thiện là bảng O, M, P, E và sigma cho từng gói WBS cấp 3; căn cứ ước lượng cho từng công việc; đồng thời bổ sung Focus Factor để tính chính xác năng lực thực tế của từng thành viên.

---

## 4. CHECKLIST NHÓM C - CAPACITY VÀ TÍNH KHẢ THI

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C09 | Available Hours đã trừ thời gian học tập, lịch thi và công việc cá nhân của từng thành viên. | [ ] | Cần bổ sung giờ rảnh mỗi tuần, số tuần thực hiện và Focus Factor trong bảng cơ cấu nguồn lực. |
| C10 | Sau khi cân bằng, không còn thành viên có Utilization trên 100%; chênh lệch tải được kiểm soát hợp lý. | [ ] | Cần có bảng Utilization trước và sau cân bằng, ghi rõ số giờ điều chuyển và phương pháp Resource Leveling hoặc Resource Smoothing. |
| C11 | Có Skill Matrix, xác định Skill Gap, SPOF và biện pháp khắc phục. | [ ] | Cần bổ sung bảng đánh giá kỹ năng theo thang điểm 1–5, người hỗ trợ, người dự phòng và kế hoạch đào tạo. |
| C12 | Dữ liệu, phần cứng, Cloud, phần mềm và ngân sách có phương án đáp ứng khả thi. | [~] | Tài liệu dự toán và hạ tầng đã đề cập 44 bản ghi sự cố thuộc 13 nhóm thiết bị, Gold Set 100 câu hỏi, máy tính cá nhân, Colab/Kaggle và công cụ miễn phí. Cần tiếp tục kiểm tra giới hạn sử dụng, giấy phép dữ liệu và phương án thay thế. |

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

Theo bảng phân bổ công việc và dự toán hiện có, tổng khối lượng nhân lực quy đổi là 202 giờ công.

Cần tiếp tục xác định giờ rảnh thực tế của từng thành viên để tính Available Hours và Utilization.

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
| Chi phí nhân công quy đổi | 21.000.000 VNĐ |
| Chi phí phi nhân công | 1.000.000 VNĐ |
| Tổng chi phí cơ sở | 22.000.000 VNĐ |
| Dự phòng 15% | 3.300.000 VNĐ |
| Tổng ngân sách dự kiến (BAC) | 25.300.000 VNĐ |

Đây là giá trị quy đổi phục vụ lập dự toán dự án, không đồng nghĩa với số tiền nhóm thực tế phải chi trả.

### Nhận xét nhóm C

Nhóm đã xác định được các nguồn lực cơ bản để triển khai dự án, bao gồm nhân sự, máy tính cá nhân, môi trường thử nghiệm, dữ liệu và ngân sách.

Tuy nhiên, để kết luận dự án khả thi về mặt năng lực, nhóm cần hoàn thiện bảng thời gian khả dụng, bảng phân bổ tải công việc, Skill Matrix và đánh giá trước/sau cân bằng nguồn lực.

---

## 5. CHECKLIST NHÓM D - GITHUB PROJECTS VÀ QUẢN LÝ GIT

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
|---|---|---|---|
| C13 | Estimate, Start Date và Target Date trên GitHub Projects khớp với bảng PERT sau khi cân bằng. | [ ] | Cần đối chiếu bảng PERT với các trường dữ liệu trong GitHub Projects và cập nhật những Issue có thay đổi. |
| C14 | 100% thành viên tự cập nhật phần việc và có ít nhất một commit với nội dung `[task03]`. | [ ] | Cần kiểm tra lịch sử commit của từng tài khoản GitHub thành viên trong repository nhóm. |
| C15 | Không làm việc trên nhánh main, không sửa tệp gốc và không commit các tệp không liên quan. | [ ] | Kiểm tra nhánh làm việc, lịch sử commit và danh sách tệp thay đổi trong repository. |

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
| A - Phạm vi và độ bao phủ | 4 | 1 | 3 | 0 |
| B - Phương pháp và độ tin cậy | 4 | 0 | 2 | 2 |
| C - Capacity và tính khả thi | 4 | 0 | 1 | 3 |
| D - GitHub Projects và Git | 3 | 0 | 0 | 3 |
| **Tổng cộng** | **15** | **1** | **6** | **8** |

### 6.1. Đánh giá chung

Qua quá trình kiểm tra, nhóm đã có cơ sở ban đầu cho việc ước lượng và đánh giá nguồn lực dự án. Các nội dung đã xác định gồm phạm vi WBS, nguồn lực nhân sự, hạ tầng, dữ liệu và dự toán chi phí.

Tuy nhiên, một số nội dung cần tiếp tục hoàn thiện để đáp ứng đầy đủ yêu cầu của bài thực hành, đặc biệt là:

1. Hoàn thiện bảng PERT cho toàn bộ WBS cấp 3.
2. Bổ sung Basis of Estimates và đánh giá sigma.
3. Tính Available Hours và Utilization cho từng thành viên.
4. Hoàn thiện Skill Matrix, Skill Gap và SPOF.
5. Lập bảng cân bằng nguồn lực trước và sau điều chỉnh.
6. Đồng bộ Estimate, Start Date và Target Date lên GitHub Projects.
7. Kiểm tra commit cá nhân của toàn bộ thành viên.

Các trạng thái trong checklist cần được cập nhật khi nhóm có đủ tài liệu và minh chứng thực tế.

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

## 8. VỊ TRÍ LƯU TRỮ

Tên file:

`04_checklist_kiem_tra_uoc_luong.md`

Đường dẫn:

`projects/01-nckh/03-uoc-luong-nguon-luc/04_checklist_kiem_tra_uoc_luong.md`

Repository:

`nhom01-66httt2`

Nhánh làm việc:

`nhom01-66httt2`
