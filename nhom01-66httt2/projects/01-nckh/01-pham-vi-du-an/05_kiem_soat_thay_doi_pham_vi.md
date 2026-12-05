# QUY TRÌNH KIỂM SOÁT THAY ĐỔI PHẠM VI DỰ ÁN (SCOPE CHANGE CONTROL)

## 1. Thông Tin Tài Liệu & Mục Tiêu Kiểm Soát Phạm Vi

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên dự án:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Tài liệu đầu vào tham chiếu:** `tai_lieu_nckh_goc/Tong_hop_NCKH_DENSO.md`
- **Thành viên phụ trách:** Tạ Minh Hiếu (MSV: `2451160776` — Vai trò: Scope Control / QA)
- **Ngày ban hành:** 05/12/2026 — **Phiên bản:** v1.0

### Mục tiêu kiểm soát phạm vi
1. Bảo vệ **Đường cơ sở phạm vi (Scope Baseline)** của dự án NCKH trong suốt quá trình lập kế hoạch, xây dựng kho tri thức, thực nghiệm và bảo vệ đề tài.
2. Đảm bảo mọi đề xuất điều chỉnh (thêm/bớt bản ghi lỗi, sửa đổi cấu trúc Schema 16 trường, thay đổi bộ kiểm chuẩn Gold Set, tinh chỉnh ngưỡng Cổng an toàn $T_1$ hoặc bổ sung tính năng ngoài kế hoạch) đều phải đi qua quy trình đánh giá tác động đa chiều và phê duyệt chính thức.
3. Ngăn chặn tuyệt đối tình trạng **trượt phạm vi (Scope Creep)**, đồng thời loại bỏ hoàn toàn rủi ro **mất an toàn công nghiệp (Zero Hallucination)** và **vi phạm cam kết bảo mật (NDA)** với doanh nghiệp nền tảng DENSO Việt Nam.

---

## 2. Đường Cơ Sở Phạm Vi (Scope Baseline) Được Kiểm Soát

Mọi yêu cầu thay đổi đều được đối chiếu trực tiếp với 5 thành phần thuộc Đường cơ sở phạm vi dưới đây:

| STT | Thành phần Baseline | Tài liệu / Hiện vật tham chiếu | Nội dung chuẩn khóa cứng (Baseline) |
| :-: | :--- | :--- | :--- |
| 1 | **Tuyên bố phạm vi & Ranh giới 3 phân hệ dữ liệu** | `02_tuyen_bo_pham_vi.md`, `Tong_hop_NCKH_DENSO.md` (Mục 1) | Trọng tâm duy nhất là **Phân hệ 1** (sự cố dây chuyền tế bào robot VS, HS, HM, VP, XR và bộ điều khiển RC7/RC7M/RC8/RC8A). Giữ nguyên **Phân hệ 2** làm đối chứng; tuyệt đối không can thiệp hay gộp **Phân hệ 3** (phụ tùng thương mại Aftermarket). |
| 2 | **Cây WBS 3 cấp & Từ điển WBS** | `03_wbs_phan_ra_cong_viec.md` | Toàn bộ các gói công việc (Work Packages) từ khảo sát, chuẩn hóa dữ liệu, thử nghiệm truy xuất đến hoàn thiện báo cáo và demo web. |
| 3 | **Khung dữ liệu chuẩn hóa 16 trường** | `mau_ban_ghi/ban-ghi-loi.schema.json` | 16 trường dữ liệu bắt buộc/tùy chọn (`ma_loi`, `dau_hieu`, `nguyen_nhan`, `cac_buoc_xu_ly`, `an_toan`, `nguon.*`, `nguoi_duyet`, `trang_thai_duyet`...). Chỉ bản ghi `da_duyet` mới được dùng khi vận hành. |
| 4 | **Kho tri thức & Bộ kiểm chuẩn thực nghiệm** | `kho_tri_thuc_day_chuyen_denso_44_loi.json`, `bo_cau_hoi_dap_an_chuan_100_cau.json` | **44 bản ghi sự cố** thuộc 13 nhóm thiết bị và **100 câu hỏi Gold Set** (84 câu trắc nghiệm nghiệp vụ + 16 câu bẫy từ chối ngoài phạm vi). |
| 5 | **Chỉ số KPI nghiệm thu & Cổng an toàn** | `Tong_hop_NCKH_DENSO.md` (Mục 5 & Mục 6) | 6 KPIs nghiệm thu: độ phủ 20–40 lỗi (đạt 44 lỗi = 110%), 100% đạt Schema, Recall@3 ≥ 85% (đạt 100%), Recall@1 ≥ 80% (đạt 86,9%), MRR ≥ 0,85 (đạt 0,933), **Tỷ lệ mất an toàn = 0%** tại ngưỡng khuyến nghị $T_1 = 0,85$. |

---

## 3. Cơ Cấu Hội Đồng Kiểm Soát Thay Đổi (CCB) & Thẩm Quyền Phê Duyệt

Hội đồng Kiểm soát Thay đổi (**CCB — Change Control Board**) chịu trách nhiệm thẩm định, ra quyết định và giám sát việc thực thi các Yêu cầu thay đổi (**CR — Change Request**):

| STT | Thành viên / Chức danh | Vai trò trong dự án | Vai trò trong CCB | Trách nhiệm & Thẩm quyền chính |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn | **Nhà tài trợ học thuật (Sponsor)** | Phê duyệt cuối cùng các thay đổi **Cấp 3** (thay đổi mục tiêu NCKH, 6 chỉ số KPI, ranh giới đề tài hoặc mốc nghiệm thu học phần). |
| 2 | **Phạm Thị Khánh Hòa** | Nhóm trưởng (PM) | **Chủ tịch CCB** | Chủ trì phiên họp đánh giá CR; ký phê duyệt cuối cùng cho thay đổi **Cấp 1** và **Cấp 2**; tổng hợp trình GVHD đối với **Cấp 3**. |
| 3 | **Nguyễn Thắng Đức An** | Thành viên (BA) | **Ủy viên phân tích phạm vi** | Đánh giá tác động của CR tới Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`), yêu cầu nghiệp vụ và ranh giới 3 phân hệ dữ liệu. |
| 4 | **Tạ Minh Hiếu** | Thành viên (Scope Control / QA) | **Thư ký CCB & Kiểm soát phạm vi** | Tiếp nhận, kiểm tra tính hợp lệ và cấp mã `CR-XXX`; quản trị Sổ nhật ký thay đổi (Change Log); đối soát tài liệu đầu vào `Tong_hop_NCKH_DENSO.md`; kiểm tra tuân thủ quy trình và xác nhận đóng CR. |
| 5 | **Nguyễn Hữu Thái Bảo** | Thành viên (Dev / Planning) | **Ủy viên kế hoạch & dữ liệu** | Đánh giá tác động tới cấu trúc WBS (`03_wbs_phan_ra_cong_viec.md`), khối lượng công việc, nguồn lực và pipeline chuẩn hóa JSON/CSV. |
| 6 | **Nguyễn Quang Phố** | Thành viên (Dev / QA) | **Ủy viên kiểm thử & an toàn** | Đánh giá tác động tới Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`), kết quả thực nghiệm (Recall@1, Recall@3, MRR) và độ an toàn tại ngưỡng $T_1 = 0,85$. |

---

## 4. Phân Loại Mức Độ Thay Đổi Phạm Vi & Cam Kết Thời Gian Xử Lý (SLA)

Mọi đề xuất thay đổi phải được phân loại rõ theo 3 cấp độ để tránh ách tắc công việc hoặc buông lỏng kiểm soát:

| Cấp độ | Định nghĩa & Đặc điểm | Ví dụ điển hình trong dự án DENSO | Thẩm quyền phê duyệt | Thời gian xử lý (SLA) |
| :---: | :--- | :--- | :--- | :---: |
| **Cấp 1**<br>*(Nhỏ — Minor)* | Không làm thay đổi Scope Baseline, WBS cấp 3, KPIs hay mốc thời gian chung. | Sửa lỗi chính tả tài liệu; bổ sung từ đồng nghĩa hiện trường vào trường `dau_hieu` hoặc `luu_y_tho` của 44 bản ghi đã duyệt; cập nhật trích dẫn URL nguồn. | **Chủ tịch CCB (PM)**<br>*(Phạm Thị Khánh Hòa)* + Thư ký CCB ghi nhận | **≤ 24 giờ** |
| **Cấp 2**<br>*(Trung bình — Moderate)* | Ảnh hưởng cục bộ một gói công việc WBS hoặc tập dữ liệu nhưng không làm thay đổi mục tiêu NCKH hay ranh giới 3 phân hệ. | Bổ sung đợt bản ghi sự cố robot DENSO mới ngoài 44 lỗi hiện tại; thêm câu hỏi bẫy vào Gold Set 100 câu; tinh chỉnh trọng số thuật toán Hybrid Retrieval hoặc điều chỉnh $T_1$ nhưng vẫn giữ tỷ lệ mất an toàn = 0%. | **Biểu quyết CCB nhóm** *(≥ 4/5 thành viên đồng thuận, PM quyết định)* | **≤ 48 giờ** |
| **Cấp 3**<br>*(Lớn / Trọng yếu — Major)* | Thay đổi cấu trúc cốt lõi, ranh giới nghiên cứu, KPI nghiệm thu, yêu cầu an toàn hoặc có nguy cơ ảnh hưởng NDA. | Thay đổi cấu trúc JSON Schema 16 trường; mở rộng phạm vi sang Phân hệ 3 Aftermarket; thêm bài toán dự báo cảm biến (Predictive Maintenance); điều chỉnh ngưỡng 6 KPIs hoặc lộ thông tin nội bộ phân xưởng. | **CCB nhóm thẩm định + GVHD TS. Đỗ Oanh Cường phê duyệt** | **3 – 5 ngày làm việc** |

---

## 5. Quy Trình 6 Bước Kiểm Soát Thay Đổi Phạm Vi

### 5.1. Sơ đồ luồng quy trình kiểm soát thay đổi (CR Workflow)

```mermaid
flowchart TD
    B1["1. Đề xuất thay đổi<br/>(Người đề xuất lập Phiếu CR)"] --> B2["2. Tiếp nhận & Ghi nhận<br/>(Thư ký CCB cấp mã CR-XXX vào Change Log)"]
    B2 --> KTHL{"Phiếu CR đủ<br/>thông tin?"}
    KTHL -- "Chưa đủ" --> B1
    KTHL -- "Hợp lệ" --> RL{"Kiểm tra<br/>Ranh giới đỏ?"}
    RL -- "Vi phạm ranh giới đỏ" --> TC["Từ chối (Rejected)<br/>Lưu Change Log & Thông báo"]
    RL -- "Không vi phạm" --> B3["3. Phân tích tác động 6 trục<br/>(BA, Planning, QA đánh giá)"]
    B3 --> B4["4. CCB Xem xét & Phê duyệt<br/>(Theo cấp độ 1 / 2 / 3)"]
    B4 --> QD{"Quyết định<br/>của CCB?"}
    QD -- "Từ chối / Hoãn" --> TC
    QD -- "Phê duyệt (Approved)" --> B5["5. Thực thi & Cập nhật Baseline<br/>(Sửa tài liệu/dữ liệu, commit nhánh nhom01-66httt2)"]
    B5 --> B6["6. Kiểm chứng phạm vi (Validate Scope)<br/>(QA kiểm tra KPI, An toàn T1=0.85, Git)"]
    B6 --> DAT{"Đạt tiêu chí<br/>nghiệm thu?"}
    DAT -- "Chưa đạt" --> B5
    DAT -- "Đạt" --> DONG["Đóng CR (Closed)<br/>Cập nhật Change Log & Thông báo nhóm"]
```

### 5.2. Mô tả chi tiết các bước thực hiện

| Bước | Tên bước | Đầu vào | Hoạt động thực hiện | Người chịu trách nhiệm | Đầu ra |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Đề xuất thay đổi (Submit CR)** | Nhu cầu phát sinh từ thành viên, GVHD hoặc kết quả kiểm thử | Điền đầy đủ thông tin vào Biểu mẫu CR (Mục 7): mô tả thay đổi, lý do nghiệp vụ/kỹ thuật và đề xuất cấp độ. | Bất kỳ thành viên nào trong nhóm | Phiếu CR bản nháp |
| **2** | **Tiếp nhận & Ghi nhận (Log CR)** | Phiếu CR bản nháp | Kiểm tra tính đầy đủ thông tin, đối chiếu nhanh với các Ranh giới đỏ (Mục 6), cấp mã định danh duy nhất (`CR-001`, `CR-002`...) và ghi vào Change Log với trạng thái `Đang xem xét`. | **Tạ Minh Hiếu** (Thư ký CCB) | Mã CR chính thức trong Change Log |
| **3** | **Phân tích tác động đa chiều (Impact Analysis)** | Phiếu CR hợp lệ, Scope Baseline | Đánh giá ảnh hưởng trên **6 trục bắt buộc**: (1) Phạm vi & WBS; (2) Tiến độ nhóm; (3) Nguồn lực & RACI; (4) Chất lượng truy xuất (`Recall@1`, `Recall@3`, `MRR`); (5) **An toàn công nghiệp (Zero Hallucination)**; (6) **Bảo mật NDA DENSO**. | **Đức An** (BA), **Thái Bảo** (WBS), **Quang Phố** (QA) | Báo cáo đánh giá tác động đính kèm CR |
| **4** | **Xem xét & Phê duyệt (Review & Decide)** | Báo cáo đánh giá tác động | Họp/biểu quyết CCB theo đúng phân cấp thẩm quyền ở Mục 4 để ra một trong 3 quyết định: **Phê duyệt (Approved)**, **Từ chối (Rejected)** hoặc **Hoãn sang giai đoạn sau (Deferred)**. | **Khánh Hòa** (PM) / **CCB** / **TS. Đỗ Oanh Cường** (nếu Cấp 3) | Quyết định phê duyệt chính thức |
| **5** | **Thực thi & Cập nhật Baseline (Implement)** | CR đã được phê duyệt | Cập nhật đồng bộ các tệp bị ảnh hưởng (`01..05`, `danhsachnhom.md`, schema, kho dữ liệu hoặc pipeline) và đẩy lên nhánh `nhom01-66httt2` bằng tài khoản Git cá nhân đúng quy chuẩn commit. | Thành viên được giao theo Ma trận RACI | Tài liệu / Dữ liệu phiên bản mới trên nhánh nhóm |
| **6** | **Kiểm chứng & Đóng CR (Validate & Close)** | Sản phẩm sau cập nhật | Đối soát tính nhất quán giữa 5 tệp Task 01, chạy kiểm thử lại 6 KPIs và Cổng an toàn $T_1 = 0,85$ (nếu động đến dữ liệu/mô hình), cập nhật trạng thái `Đã đóng (Closed)` trong Change Log và thông báo nhóm. | **Tạ Minh Hiếu** (Scope Control) & **Quang Phố** (QA) | CR đóng hoàn tất; Baseline mới có hiệu lực |

---

## 6. Cơ Chế Phòng Chống Trượt Phạm Vi (Scope Creep Prevention) — 5 Ranh Giới Đỏ

Để bảo vệ tính tập trung của đề tài NCKH và tuân thủ chặt chẽ nguyên tắc an toàn sản xuất của DENSO Việt Nam, dự án thiết lập **5 Ranh giới đỏ (Red Lines)**. Mọi yêu cầu chạm vào các ranh giới này sẽ bị từ chối tự động hoặc buộc nâng lên thẩm định **Cấp 3**:

1. **Không mở rộng sang bài toán Dự báo hỏng hóc (Predictive Maintenance):** Không bổ sung mô hình học máy đọc tín hiệu cảm biến thời gian thực (rung động, nhiệt độ, dòng điện PLC) trong phạm vi dự án này; trọng tâm là *số hóa tri thức xử lý sự cố và truy xuất bám nguồn*.
2. **Không trộn lẫn Phân hệ 3 (Phụ tùng thương mại Aftermarket):** Tuyệt đối giữ nguyên vẹn và tách biệt `denso_parts.csv`, `denso_40_pdfs.zip`, `denso_pdfs_part1.zip`, `denso_pdfs_part2.zip` khỏi kho tri thức dây chuyền robot DENSO.
3. **Không đánh đổi An toàn công nghiệp lấy Recall@1:** Không hạ ngưỡng Cổng kiểm soát an toàn $T_1 = 0,85$ xuống mức gây phát sinh dù chỉ 1 câu trả lời sai trên tập 16 câu bẫy ngoài phạm vi (phải duy trì **Tỷ lệ vi phạm an toàn = 0%**).
4. **Không hiển thị bản ghi chưa duyệt và không cắt xén cảnh báo an toàn:** Tuyệt đối không đưa bản ghi có `trang_thai_duyet = "chua_duyet"` vào hệ thống truy xuất thực tế; trường `an_toan` là khóa cứng, không được phép tóm tắt hay lược bỏ khi sinh câu trả lời.
5. **Không vi phạm Bảo mật thông tin doanh nghiệp (NDA):** Mọi dữ liệu công bố công khai trên GitHub/báo cáo phải xuất phát từ DENSO Robotics Knowledge Base công khai hoặc tài liệu mở, đồng thời ẩn danh toàn bộ thông tin định danh phân xưởng nội bộ tại DENSO Việt Nam.

---

## 7. Biểu Mẫu Yêu Cầu Thay Đổi Phạm Vi (Change Request Form — Mẫu Chuẩn)

Khi phát sinh đề xuất thay đổi, thành viên sao chép và điền theo biểu mẫu sau:

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST - CR)
- **Mã CR:** CR-XXX
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên - Vai trò]
- **Cấp độ thay đổi đề xuất:** [ ] Cấp 1 (Nhỏ)  |  [ ] Cấp 2 (Trung bình)  |  [ ] Cấp 3 (Lớn)
- **Tài liệu / Thành phần Baseline bị ảnh hưởng:** [Tên tệp / Mã WBS / Trường Schema]

#### 1. Mô tả nội dung thay đổi
- **Hiện trạng (Before):** ...
- **Đề xuất thay đổi (After):** ...
- **Lý do & Giá trị mang lại:** ...

#### 2. Đánh giá tác động 6 trục (Impact Analysis)
| Trục đánh giá | Mức độ tác động (Không / Thấp / Trung bình / Cao) | Phân tích chi tiết |
| :--- | :---: | :--- |
| 1. Phạm vi & Cây WBS | ... | ... |
| 2. Tiến độ thực hiện | ... | ... |
| 3. Nhân lực & Ma trận RACI | ... | ... |
| 4. Hiệu năng truy xuất (Recall / MRR) | ... | ... |
| 5. An toàn công nghiệp (Cổng T1 = 0,85) | ... | ... |
| 6. Bảo mật thông tin (NDA DENSO) | ... | ... |

#### 3. Kết luận của Hội đồng CCB
- **Quyết định:** [ ] Phê duyệt (Approved)  |  [ ] Từ chối (Rejected)  |  [ ] Hoãn (Deferred)
- **Điều kiện kèm theo (nếu có):** ...
- **Người phê duyệt:** [Họ tên & Chức danh] — **Ngày quyết định:** DD/MM/YYYY
```

---

## 8. Sổ Nhật Ký Thay Đổi Phạm Vi (Scope Change Log)

Bảng dưới đây ghi nhận các thay đổi thực tế đã được tiếp nhận và xử lý trong quá trình xây dựng và chuẩn hóa dữ liệu đề tài NCKH DENSO Việt Nam:

| Mã CR | Ngày đề xuất | Người đề xuất | Cấp độ | Nội dung thay đổi | Kết quả đánh giá tác động | Trạng thái | Người phê duyệt |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: | :--- |
| **CR-001** | 15/11/2026 | Phạm Thị Khánh Hòa (PM) | Cấp 2 | Mở rộng kho tri thức từ Đợt 1 (26 lỗi) bổ sung Đợt 2 (6 lỗi: I/O, Driver, Bus, XR, WinCAPS) và Đợt 3 (12 lỗi: Encoder, IPM, Servo, E-Stop) lên tổng **44 bản ghi lỗi** chuẩn 16 trường. | Tăng độ phủ 13 nhóm thiết bị, đạt 110% mục tiêu ban đầu (20–40 lỗi); không làm thay đổi Schema 16 trường, bảo đảm 100% trạng thái `da_duyet`. | **Đã phê duyệt & Đóng** | CCB nhóm (`nhom01-66httt2`) |
| **CR-002** | 18/11/2026 | Nguyễn Hữu Thái Bảo (Dev) | Cấp 3 | Đề xuất nạp danh mục phụ tùng thương mại Aftermarket (Phân hệ 3: `denso_parts.csv` và `denso_40_pdfs.zip`) vào kho tri thức truy xuất sự cố dây chuyền. | **Vi phạm Ranh giới đỏ số 2:** Dữ liệu Aftermarket (bugi bán lẻ, máy phát) nằm ngoài phạm vi dây chuyền robot DENSO, gây nhiễu bộ truy xuất và trượt phạm vi. | **Từ chối (Rejected)** | CCB nhóm & Tham vấn GVHD |
| **CR-003** | 22/11/2026 | Nguyễn Quang Phố (QA) | Cấp 2 | Nâng ngưỡng điểm từ vựng của Cổng kiểm soát an toàn từ $T_1 = 0,70$ (81/84 câu trả lời, 4/16 câu bẫy vi phạm) lên ngưỡng khuyến nghị **$T_1 = 0,85$**. | Loại bỏ hoàn toàn vi phạm an toàn từ 4/16 xuống **0/16 câu bẫy (= 0%)**, giữ độ chính xác 100% trên 73 câu được phép trả lời; 11 câu mơ hồ được từ chối an toàn theo chuẩn công nghiệp. | **Đã phê duyệt & Đóng** | CCB nhóm (`nhom01-66httt2`) |

---

## 9. Kiểm Chứng Phạm Vi (Validate Scope) & Checklist Nghiệm Thu Thay Đổi

Mỗi khi hoàn tất một CR hoặc trước khi bàn giao mốc Nhiệm vụ 01 (`[task01]`), Thư ký CCB (**Tạ Minh Hiếu**) phối hợp với QA (**Nguyễn Quang Phố**) và PM (**Phạm Thị Khánh Hòa**) thực hiện đối soát theo bảng kiểm tra bắt buộc sau:

### 9.1. Đối soát nghiệm thu chuyên môn đề tài NCKH DENSO
- [x] Ranh giới 3 phân hệ dữ liệu được giữ nguyên vẹn (Phân hệ 1 cốt lõi 44 lỗi; Phân hệ 2 đối chứng; Phân hệ 3 Aftermarket không can thiệp).
- [x] 44/44 bản ghi tuân thủ 100% JSON Schema 16 trường và có trường `an_toan` không bị lược bỏ.
- [x] Bộ kiểm chuẩn Gold Set 100 câu (84 nghiệp vụ + 16 bẫy từ chối) đạt `Recall@1 = 86,9%`, `Recall@3 = 100,0%`, `MRR = 0,933`.
- [x] Cổng kiểm soát an toàn tại ngưỡng $T_1 = 0,85$ bảo đảm tỷ lệ mất an toàn = 0% (0/16 câu bẫy trả lời sai).
- [x] Không chứa thông tin mật nội bộ nhà máy DENSO Việt Nam (tuân thủ NDA).

### 9.2. Đối soát quy chuẩn nộp bài Học phần QLDACNTT (Task 01)
- [x] Đúng cấu trúc thư mục `nhom01-66httt2/projects/01-nckh/01-pham-vi-du-an/` trên nhánh `nhom01-66httt2` (không commit vào `main`).
- [x] Đầy đủ các tệp nội dung (`01` đến `05`, `tai_lieu_nckh_goc/Tong_hop_NCKH_DENSO.md`) và `danhsachnhom.md` đã điền thông tin thật.
- [x] Mỗi thành viên có ít nhất 01 commit hợp lệ từ tài khoản GitHub cá nhân theo cú pháp `docs(nhom01-66httt2): [task01] <mo-ta>`.
- [x] Không chỉnh sửa tệp gốc của kho (`README.md`, `.gitignore`, `_template_nhom/`) và không đưa tệp rác lên Git.
