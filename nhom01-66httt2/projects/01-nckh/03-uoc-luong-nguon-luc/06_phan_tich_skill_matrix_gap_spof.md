# Phân Tích Skill Matrix, Skill Gap Và SPOF (Đồng Bộ Thời Gian Làm Việc Thực Tế)

## 1. Thông Tin Chung

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thời gian thực hiện kế hoạch:** `08` tuần (`02/11/2026` – `27/12/2026`), mốc rà soát hiện tại: **`19/12/2026`** (Tuần 7 — còn `08` ngày đến hạn bàn giao)
- **Tài liệu đầu vào & đồng bộ:**
  - `co_cau_phan_ra_nguon_luc.md` (RBS 4 nhóm bắt buộc)
  - `01_co_cau_va_nang_luc_nguon_luc.md` (`Available Hours = 360,00` giờ)
  - `02_bang_uoc_luong_pert_wbs.md` (v3.0 — **`294,65` giờ công PERT**, `42/42` mã Issue thật `#3`–`#46`)
  - `03_danh_gia_va_can_bang_nguon_luc.md` (Kế hoạch cân bằng tải 3 giai đoạn không chồng chéo)
- **Ngày cập nhật:** 21/12/2026 — **Phiên bản:** v1.1 *(đồng bộ Hướng A)*

---

## 2. Thang Điểm Đánh Giá Skill Matrix (`1–5`) Và Bảng Skill Matrix

### 2.1. Thang điểm chuẩn (theo đúng tài liệu Task 03)

| Mức | Năng lực tương ứng |
| :-: | :--- |
| **1** | Chưa biết hoặc cần hướng dẫn nhiều |
| **2** | Hiểu cơ bản, chưa tự làm trọn vẹn |
| **3** | Làm được công việc cơ bản độc lập |
| **4** | Thành thạo, xử lý được vấn đề phức tạp |
| **5** | Chuyên gia, có thể hỗ trợ người khác |

### 2.2. Bảng Skill Matrix của 5 thành viên nhóm `nhom01-66httt2`

| Thành viên (MSV — GitHub) | Vai trò | Python / ML (`BM25`, `Embedding`) | Xử lý dữ liệu (`JSON/CSV`, `Schema 16 trường`) | Hệ thống & Web UI (`Tích hợp`, `Responsive`) | BA / Tài liệu & NDA | QA / Thử nghiệm (`Safety Gate`, `Gold Set`, `KPIs`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phạm Thị Khánh Hòa** (`2451160778` — `@hoakhanh1412`) | **PM** | `2` | `3` | `3` | **`4`** | `3` |
| **Nguyễn Thắng Đức An** (`2451160740` — `@Anduc2608`) | **BA** | `2` | `3` | `3` | **`4`** | `3` |
| **Tạ Minh Hiếu** (`2451160776` — `@Maiki3568`) | **Dev/QA** | `3` | **`4`** | `3` | `3` | **`4`** |
| **Nguyễn Hữu Thái Bảo** (`2251172248` — `@thaibao138`) | **Dev/QA** | **`4`** | **`4`** | `3` | `2` | **`4`** |
| **Nguyễn Quang Phố** (`2251172448` — `@quangpho09`) | **Dev/QA** | `3` | `3` | **`4`** | `2` | **`4`** |
| **Mức WBS cốt lõi yêu cầu** | — | **≥ `4`** | **≥ `4`** | **≥ `3–4`** | **≥ `4`** | **≥ `4`** |

---

## 3. Phân Biệt Rõ 2 Rủi Ro Nhân Sự: `Skill Gap` Và `SPOF`

| Tiêu chí | `Skill Gap` (Khoảng trống kỹ năng) | `SPOF` (Single Point of Failure — Điểm nghẽn đơn điểm) |
| :--- | :--- | :--- |
| **Định nghĩa chuẩn** | Mức kỹ năng của **người phụ trách** thấp hơn mức **gói WBS yêu cầu**. | Gói công việc **quan trọng** chỉ có **1 người làm được**, **không có người dự phòng (`backup`)**. |
| **Dấu hiệu nhận diện trong nhóm** | Ví dụ: gói cần hiểu vận hành robot DENSO (`3–4`) nhưng sinh viên HTTT mới ở mức `2–3`; hoặc khối Dev (`2`) phải viết tài liệu NCKH chuẩn (`4`). | Ví dụ: Bảo đạt mức `4` ở `Python/ML`, Hiếu đạt mức `4` ở `Safety Gate`, Phố đạt mức `4` ở `UI/Tích hợp` — nếu 1 người nghỉ/trùng lịch thi sẽ tắc cả nhánh phụ thuộc. |
| **Rủi ro chính** | Làm chậm tiến độ, phát sinh lỗi kỹ thuật/sai dữ liệu phải làm lại. | Tắc nghẽn toàn bộ đường găng (Critical Path), trễ mốc bảo vệ `27/12/2026`. |

### 3.1. Danh sách `Skill Gap` thực tế của dự án DENSO

| Mã Gap | Gói WBS & Issue liên quan | Mô tả `Skill Gap` | Mức yêu cầu vs Thực tế | Mức độ ảnh hưởng |
| :---: | :--- | :--- | :---: | :---: |
| **`GAP-01`** | `WBS-2.1` (`#37`), `WBS-3.1` (`#7`), `WBS-3.2` (`#4`), `WBS-3.5` (`#21`) | Thiếu kinh nghiệm thực tế vận hành dây chuyền robot DENSO (`VS, HS, HM, VP, XR`; `RC7/RC7M/RC8/RC8A`) nên dễ thiếu từ đồng nghĩa hiện trường (`dau_hieu`, `luu_y_tho`). | Yêu cầu: `3–4`<br>Cả nhóm: `2–3` | **Cao** *(ảnh hưởng trực tiếp độ chính xác truy xuất `Recall@1`)* |
| **`GAP-02`** | `WBS-5.3` (`#23`), `WBS-5.4` (`#24`) | Chênh lệch năng lực `Python/ML` (`sentence-transformers`, `Hybrid Reranking`) giữa `Bảo` (`4`) và các thành viên còn lại (`2–3`). | Yêu cầu: `4`<br>Thành viên hỗ trợ: `2–3` | **Cao** *(thuộc đường găng kỹ thuật)* |
| **`GAP-03`** | `WBS-8.2` (`#18`), `WBS-8.3` (`#30`), `WBS-8.4` (`#46`) | Kỹ năng viết báo cáo NCKH, phân tích tài liệu & chuẩn hóa học thuật của khối Dev (`Bảo`, `Phố`) ở mức `2`. | Yêu cầu: `4`<br>`Bảo`/`Phố`: `2` | **Trung bình** *(dễ kéo dài thời gian biên tập cuối kỳ)* |

### 3.2. Danh sách `SPOF` thực tế của dự án DENSO

| Mã SPOF | Gói WBS & Issue trọng yếu | Người duy nhất hiện nắm sâu | Lý do tạo điểm nghẽn `SPOF` | Hệ quả nếu không có `Backup` |
| :---: | :--- | :--- | :--- | :--- |
| **`SPOF-01`** | `WBS-5.2` (`#22`), `WBS-5.3` (`#23`), `WBS-5.4` (`#24`) | **Nguyễn Hữu Thái Bảo** (`@thaibao138`) | Lõi `Hybrid Retrieval` (`rank-bm25` + `sentence-transformers`) dồn toàn bộ vào 1 người. | Chặn nhánh tích hợp `WBS-5.5` → `5.7` và đo `Recall@k` (`#27`). |
| **`SPOF-02`** | `WBS-4.4` (`#3`), `WBS-5.5` (`#33`), `WBS-7.5` (`#34`) | **Tạ Minh Hiếu** (`@Maiki3568`) | Thiết kế & kiểm thử `Safety Gate` ($T_1 = 0,85$, khóa cứng `an_toan` & `da_duyet`) tập trung vào Hiếu. | Nguy cơ vi phạm Ranh giới đỏ số 3–4 (Zero Hallucination). |
| **`SPOF-03`** | `WBS-5.6` (`#39`), `WBS-5.7` (`#40`), `WBS-6.3–6.5` (`#41–#43`) | **Nguyễn Quang Phố** (`@quangpho09`) | Tích hợp end-to-end và toàn bộ luồng hiển thị UI/Responsive dồn dày vào Phố. | Chậm hoàn thiện Demo Web & kiểm thử chức năng (`#26`). |

---

## 4. Áp Dụng Đủ 5 Biện Pháp Xử Lý `Skill Gap` Và `SPOF` (Gắn Với Thời Gian Thật)

| STT | Biện pháp xử lý (theo slide Task 03) | Áp dụng cụ thể tại nhóm `nhom01-66httt2` | Gói WBS / Issue áp dụng | Thời gian thực tế phân bổ |
| :-: | :--- | :--- | :--- | :---: |
| **1** | **Ghép cặp (`Pair Work`)** | - **Bảo (`4`) kèm Hiếu (`3`) & Phố (`3`)** ở lõi `Hybrid Retrieval` (`SPOF-01`).<br>- **Hòa (`4`) & An (`4`) kèm Bảo (`2`) & Phố (`2`)** khi viết báo cáo & hoàn thiện tài liệu (`GAP-03`).<br>- **An (`4`) ghép cặp cùng Bảo (`4`)** rà soát `704` trường dữ liệu của `44` sự cố (`GAP-01`). | `WBS-3.5` (`#21`), `5.3` (`#23`), `5.4` (`#24`), `8.3` (`#30`) | `10,00h` (An hỗ trợ `3.5`) + `3,00h` (Hiếu hỗ trợ `5.3`) + `4,00h` (An hỗ trợ `8.3`) |
| **2** | **Đào tạo ngắn (`Upskilling`)** | - **Đọc tài liệu DENSO Robotics mở** đầu kỳ để bù kiến thức miền (`GAP-01`).<br>- **Hướng dẫn nội bộ 1 buổi ngắn** cách chạy `venv`, `requirements.txt`, `sentence-transformers` và kiểm thử Responsive trên DevTools trước khi code tích hợp (`GAP-02`, `SPOF-03`). | `WBS-2.1` (`#37`), `3.1` (`#7`), `5.3` (`#23`), `5.7` (`#40`) | `4,00h` (tài liệu DENSO) + `3,00h` (code mẫu embedding) + `2,00h` (contract UI & DevTools) |
| **3** | **Bố trí người dự phòng (`Backup`)** | - `SPOF-01` (**Bảo**): Backup là **Hiếu** (`@Maiki3568`) & **Phố** (`@quangpho09`).<br>- `SPOF-02` (**Hiếu**): Backup là **Phố** (`@quangpho09`) & **An** (`@Anduc2608`).<br>- `SPOF-03` (**Phố**): Backup là **Hòa** (`@hoakhanh1412`) & **An** (`@Anduc2608`). | Toàn bộ `WBS-4.4`, `5.2–5.7`, `6.3–6.5`, `7.5` | `2,00h` review chéo ngưỡng `Safety Gate` (`T1 = 0,85`) trên 100 câu Gold Set |
| **4** | **Cộng giờ học vào `PERT` (`M` và `P`)** | **Không bỏ qua thời gian tự học/nghiên cứu.** Đã cộng trực tiếp **`12,00` giờ học/chuẩn bị** vào cột `M` và biên độ lệch phải `P` trong `02_bang_uoc_luong_pert_wbs.md` v3.0 (chi tiết xem Mục 5.1 dưới đây). | `WBS-2.1`, `3.1`, `4.4`, `5.3`, `5.6`, `5.7`, `7.5`, `8.3` | **`12,00` giờ** (đã nằm trong `E_tổng = 294,65h`) |
| **5** | **Điều chuyển phân công** | Điều chuyển các phần việc phù hợp đúng thế mạnh để giảm quá tải và rủi ro:<br>- Chuyển `4,00h` biên tập báo cáo `WBS-8.3` từ **Hòa** sang **An** (`BA`, mức `4`).<br>- Chuyển `1,50h` đo `MRR` (`WBS-7.4`) sang **Hiếu**, `3,00h` rà soát bàn giao (`WBS-8.5`) sang **Bảo**.<br>- Chuyển `4,33h` hỗ trợ ô nhập UI (`WBS-6.2`) sang **Hòa** (`3`) và `1,50h` rà soát slide (`WBS-8.4`) sang **Hòa**. | `WBS-6.2` (`#25`), `7.4` (`#45`), `8.3` (`#30`), `8.4` (`#46`), `8.5` (`#31`) | Tổng khối lượng dự án giữ nguyên **`294,65h`**, xóa sạch `6/6` điểm quá tải cục bộ |

---

## 5. Kiểm Chứng Thời Gian Làm Việc Thực Tế (Đối Chiếu Với `PERT` Và Lịch Thật)

### 5.1. Chi tiết `12,00` giờ học/chuẩn bị đã cộng trực tiếp vào `M` và `P` trong `PERT`

| Mã Gap / SPOF | Gói WBS được cộng giờ | Giờ học/nghiên cứu cộng thêm | `O` (h) | `M` (h) | `P` (h) | `E` (h) | Lý do thực tế (phản ánh biên độ `P`) |
| :---: | :--- | :---: | ---: | ---: | ---: | ---: | :--- |
| `GAP-01` | `WBS-2.1` (`#37`) & `WBS-3.1` (`#7`) | **`4,00` giờ** | `5,00` / `5,00` | `7,00` / `8,00` | `12,00` / `13,00` | `7,33` / `8,33` | Sinh viên HTTT cần thời gian đọc thuật ngữ robot công nghiệp (`VS/HS/HM/VP/XR`, `RC7–RC8A`) và lọc tài liệu NDA. |
| `GAP-02` / `SPOF-01` | `WBS-5.3` (`#23`) | **`3,00` giờ** | `8,00` | `11,00` | `20,00` | `12,00` | Gồm thời gian thử nghiệm `sentence-transformers` trên CPU/Colab và chia sẻ code mẫu cho `Backup`. |
| `SPOF-02` | `WBS-4.4` (`#3`) & `WBS-7.5` (`#34`) | **`2,00` giờ** | `5,00` / `4,00` | `7,00` / `6,00` | `12,00` / `10,00` | `7,50` / `6,33` | Thời gian đối chiếu chéo hai ngưỡng `T1 = 0,70` và `T1 = 0,85` trên 16 câu bẫy ngoài phạm vi. |
| `SPOF-03` | `WBS-5.6` (`#39`) & `WBS-5.7` (`#40`) | **`2,00` giờ** | `4,00` / `7,00` | `6,00` / `10,00` | `10,00` / `18,00` | `6,33` / `10,83` | Thống nhất định dạng đầu ra bám nguồn & xử lý lệch thư viện `venv` giữa 5 máy. |
| `GAP-03` | `WBS-8.3` (`#30`) | **`1,00` giờ** | `10,00` | `14,00` | `22,00` | `14,67` | Hướng dẫn dùng khung template báo cáo NCKH chuẩn và thống nhất cách trích dẫn nguồn/KPI. |
| **TỔNG** | **8 gói liên quan** | **`12,00` giờ** | — | — | — | — | **100% đã hạch toán trong `E_tổng = 294,65` giờ** |

### 5.2. Khối lượng làm việc thực tế mỗi tuần của từng thành viên (trong `8` tuần)

| Thành viên | Quỹ giờ rảnh/tuần *(đã trừ học/thi)* | `Available Hours` (`× 0,75 × 8 tuần`) | Tổng giờ `E'` sau cân bằng | Trung bình giờ thực làm / tuần | `Utilization` toàn dự án | Đánh giá sát thực tế sinh viên |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** (`@hoakhanh1412`) | `12,00h/tuần` | `72,00h` | **`58,00h`** | `~7,25h/tuần` | `80,56%` | ~`1,04h`/ngày thực làm (khả thi, còn dư biên ôn thi). |
| **Nguyễn Thắng Đức An** (`@Anduc2608`) | `12,00h/tuần` | `72,00h` | **`58,82h`** | `~7,35h/tuần` | `81,69%` | ~`1,05h`/ngày thực làm (cân bằng đều giữa 3 giai đoạn). |
| **Tạ Minh Hiếu** (`@Maiki3568`) | `12,00h/tuần` | `72,00h` | **`59,67h`** | `~7,46h/tuần` | `82,88%` | ~`1,07h`/ngày thực làm (kiêm Safety Gate & CCB). |
| **Nguyễn Hữu Thái Bảo** (`@thaibao138`) | `12,00h/tuần` | `72,00h` | **`60,00h`** | `~7,50h/tuần` | `83,33%` | ~`1,07h`/ngày thực làm (đã giảm từ `92,82%` Cận biên về Tối ưu). |
| **Nguyễn Quang Phố** (`@quangpho09`) | `12,00h/tuần` | `72,00h` | **`58,16h`** | `~7,27h/tuần` | `80,78%` | ~`1,04h`/ngày thực làm (đã giảm từ `87,03%` Cận biên về Tối ưu). |
| **TOÀN NHÓM** | **`60,00h/tuần`** | **`360,00h`** | **`294,65h`** | **`~36,83h/tuần`** | **`81,85%`** | **Chênh lệch Max–Min: `2,77` điểm % (`<= 20%`).** |

### 5.3. Lịch trình thực tế hoàn tất các gói cuối kỳ (`19/12/2026` – `27/12/2026`, còn `08` ngày)

Vì mốc hiện tại là **`19/12/2026`** (gần cuối `GĐ3`), nhóm khóa lịch thực thi thực tế theo từng ngày còn lại để bảo đảm hoàn tất đúng hạn `27/12/2026`:

| Mốc ngày thực tế | Gói WBS & Issue cần chốt | Người chính (`R`) & `Backup` | Đầu ra thực tế kiểm chứng |
| :---: | :--- | :--- | :--- |
| **`19/12 – 21/12/2026`** | `WBS-7.5` (`#34`), `WBS-7.6` (`#17`) | **Hiếu** (`Backup`: Phố) / **An** (`Backup`: Hòa) | Báo cáo kiểm thử `Safety Gate` (`T1 = 0,85`, `0%` vi phạm) & phân tích 6 KPIs. |
| **`21/12 – 23/12/2026`** | `WBS-8.1` (`#35`) | **Hiếu** (`Backup`: Bảo) | Sửa lỗi phát hiện từ kiểm thử & chạy hồi quy lại `100` câu Gold Set. |
| **`22/12 – 25/12/2026`** | `WBS-8.2` (`#18`), `WBS-8.3` (`#30`) | **An** (`Backup`: Bảo) / **Hòa** (`Backup`: An) | Tài liệu kỹ thuật đầy đủ & báo cáo NCKH (`30–40` trang). |
| **`24/12 – 26/12/2026`** | `WBS-8.4` (`#46`) | **Phố** (`Backup`: Hòa) | Slide bảo vệ (`15–20` trang) & kịch bản demo `2` luồng (hợp lệ / từ chối bẫy). |
| **`26/12 – 27/12/2026`** | `WBS-8.5` (`#31`), `WBS-1.4` (`#11`) | **Hòa** (`Backup`: Bảo) | Rà sạch toàn bộ nhánh `nhom01-66httt2`, đóng `42/42` Issues & bàn giao. |

---

## 6. Bảng Tự Kiểm Tra Đủ Yêu Cầu Của Slide `Skill Matrix, Skill Gap & SPOF`

| Yêu cầu trên slide | Trạng thái | Vị trí đối chiếu trong tệp |
| :--- | :---: | :--- |
| Thang điểm `Skill Matrix` chuẩn `1–5` (đúng mô tả 5 mức) | **Đạt** | **Mục 2.1 & 2.2** |
| Phân biệt rõ `Skill Gap` và `SPOF` (không nhầm lẫn) | **Đạt** | **Mục 3 (`3.1` & `3.2`)** |
| Áp dụng đầy đủ **5 biện pháp**: `Pair Work`, `Upskilling`, `Backup`, **cộng giờ học vào `M` & `P` của PERT**, `Điều chuyển phân công` | **Đạt** | **Mục 4** |
| Đồng bộ thời gian làm việc thực tế (`12,00h` học/chuẩn bị trong `294,65h` PERT, lịch trình thực tế đến `27/12/2026`) | **Đạt** | **Mục 5 (`5.1`, `5.2`, `5.3`)** |
