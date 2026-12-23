# 01. Quan Hệ Phụ Thuộc (PDM) Và Quy Đổi Thời Lượng (Duration) — 42/42 Gói WBS Cấp 3

| Thuộc tính tài liệu | Nội dung |
| :--- | :--- |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`) |
| **Nhóm thực hiện** | `nhom01-66httt2` — GVHD: `TS. Đỗ Oanh Cường` |
| **Tên đề tài NCKH** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (DENSO Việt Nam) |
| **Phiên bản** | `v2.0 - Task 04` *(chuẩn hóa đúng công thức slide thầy: `D = ⌈(E / ∑Giờ khả dụng/tuần) × 7⌉` với `9,00h/tuần/người`)* |
| **Giai đoạn thực hiện** | `2026-11-02` → `2026-12-27` (`8` tuần = `56` ngày lịch) |
| **Người lập (`R`)** | Nguyễn Thắng Đức An (`@Anduc2608`, MSV: `2451160740` — `BA`) |
| **Người phê duyệt (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM`) |
| **Đồng bộ Chặng 2–4** | [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md) · [03_bieu_do_gantt_va_toi_uu_tien_do.md](03_bieu_do_gantt_va_toi_uu_tien_do.md) · [04_checklist_kiem_tra_lich_bieu.md](04_checklist_kiem_tra_lich_bieu.md) |
| **GitHub Project (Public)** | `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`, nhánh `nhom01-66httt2`) |

---

## 1. Quy Ước Lịch Làm Việc Và Công Thức Quy Đổi `Effort E → Duration D` (Đúng Slide Thầy)

### 1.1. Quy ước lịch làm việc toàn dự án
- **Ngày khởi động (`t = 0`):** `2026-11-02` (Thứ Hai, Tuần 1) → **Kết thúc kế hoạch:** `2026-12-27` (Chủ Nhật, Tuần 8).
- **Tổng thời lượng khung:** `8` tuần = **`56` ngày lịch liên tục** (tính cả Thứ Bảy/Chủ Nhật vì sinh viên học chính khóa ban ngày và phân bổ giờ làm đều 7 ngày/tuần; **không** dùng `excludes weekends`).
- **Quy ước đếm ngày Inclusive:** `Start Date = 2026-11-02 + ES`, `Target Date = 2026-11-02 + EF - 1`.
- **Năng lực khả dụng thực tế (kế thừa Task 03):**
  - Quỹ giờ rảnh đã trừ lịch học chính khóa & lịch thi ĐH Thủy Lợi: `12,00h/tuần/người`.
  - `Focus Factor = 0,75` → **`9,00 giờ khả dụng/tuần/người`** *(nằm đúng dải `6–10h/tuần/người` trên slide thầy; trung bình **`~1,29h/người/ngày`**, không bao giờ ép `8h/ngày`!)*.
  - Tổng nỗ lực cơ sở (PERT v3.0): **`294,65` giờ công** (quy tròn GitHub Projects: **`295` giờ** trên `42/42` Issues `#3`–`#46`).

### 1.2. Công thức quy đổi chuẩn theo slide lý thuyết TH4

$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các TV})}$$

$$\text{Duration (ngày lịch)} = \left\lceil \text{Duration (tuần)} \times 7 \right\rceil \qquad \sigma_{D,i} = \frac{\sigma_{E,i}}{\sum (\text{Giờ khả dụng/tuần của các TV})} \times 7$$

| Chế độ nhân lực | Ký hiệu | Số TV trực tiếp | Tổng công suất tuần ($\sum\text{cap}$) | TB mỗi người/ngày | Điều kiện áp dụng |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Solo** | `S` | `1` TV | **`9,00 h/tuần`** | `~1,29 h/ngày` | Gói kỹ thuật độc lập, gọn (`≤ 6,5h`). |
| **Pair Work** | `P` | `2` TV | **`18,00 h/tuần`** | `~1,29 h/ngày/người` | Gói phối hợp 2 người (`Pair Work` / `Backup` từ Task 03). |
| **Team (3 TV)** | `T` | `3` TV | **`27,00 h/tuần`** | `~1,29 h/ngày/người` | 4 gói lớn cần chia module/phần việc song song (`2.5`, `3.5`, `5.7`, `8.3`). |
| **Hammock / LOE** | `H` | Theo dõi | `9,00 h/tuần` | `~0,22 h/ngày` | Duy nhất `WBS-1.3` (*Theo dõi và kiểm soát*, `#9`): `44` ngày xuyên suốt. |

> **Cam kết thực tế sinh viên:** Toàn bộ `42/42` gói đều có **`Duration ≥ 2 ngày`** (`0` gói `D = 1` ngày), mỗi sinh viên chỉ làm trung bình **`~1,1–1,3 giờ/ngày`**! Để vẫn hoàn thành trong **`56` ngày lịch (`8` tuần)** mà không ép tăng giờ làm, nhóm áp dụng **gối đầu song song có kiểm soát (`SS + Lag`)** ở các cặp thực tế làm song song được.

---

## 2. Bảng Quy Đổi Thời Lượng & Quan Hệ Phụ Thuộc PDM (42/42 Gói WBS Cấp 3)

| Mã WBS | Issue | MS | Tên gói công việc | Phụ trách (`R`) | `E` (h) | $\sigma_E$ (h) | Chế độ ($\sum$h/tuần) | `D` (ngày) | $\sigma_D$ (ngày) | Predecessors & Loại | Lý do phụ thuộc kỹ thuật / song song |
| :---: | :---: | :---: | :--- | :--- | ---: | ---: | :---: | :---: | :---: | :--- | :--- |
| `WBS-1.1` | `#10` | `1.0` | Khởi động đề tài | `@hoakhanh1412` | 4,17 | 0,50 | `P` (18) | **2** | 0,19 | — | Nút nguồn (Source); PM & BA chốt đề cương. |
| `WBS-1.2` | `#5` | `1.0` | Lập kế hoạch | `@hoakhanh1412` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `1.1 (FS)` | Lập WBS/RACI/Milestones sau khi khởi động. |
| `WBS-1.3` | `#9` | `1.0` | Theo dõi và kiểm soát | `@hoakhanh1412` | 9,50 | 1,50 | `H` (LOE) | **44** | 0,00 | `1.2 (FS)` | Giám sát tuần, rủi ro & CR suốt GĐ1–GĐ3. |
| `WBS-1.4` | `#11` | `1.0` | Tổng kết | `@hoakhanh1412` | 4,17 | 0,50 | `P` (18) | **2** | 0,19 | `8.5 (FS)`, `1.3 (FS)` | Nút đích (Sink); đóng `42` Issues & tổng kết. |
| `WBS-2.1` | `#37` | `2.0` | Khảo sát bài toán | `@Anduc2608` | 7,50 | 1,17 | `P` (18) | **3** | 0,46 | `1.1 (FS)` | An & Hiếu cùng khảo sát tài liệu DENSO mở. |
| `WBS-2.2` | `#12` | `2.0` | Xác định người dùng | `@Anduc2608` | 4,33 | 0,67 | `P` (18) | **2** | 0,26 | `2.1 (SS+1d)` | Gối đầu sau ngày 1 khảo sát khi đã rõ quy trình. |
| `WBS-2.3` | `#13` | `2.0` | Phân tích YC chức năng | `@Anduc2608` | 6,50 | 1,17 | `P` (18) | **3** | 0,46 | `2.2 (SS+1d)` | An & Bảo đặc tả 6 nhóm chức năng theo vai trò. |
| `WBS-2.4` | `#14` | `2.0` | Phân tích YC phi chức năng | `@Anduc2608` | 4,33 | 0,67 | `P` (18) | **2** | 0,26 | `2.2 (SS+1d)` | An & Phố song song đặc tả NDA, Zero Hallucination. |
| `WBS-2.5` | `#15` | `2.0` | Xác định phạm vi dữ liệu | `@Anduc2608` | 7,50 | 1,17 | `T` (27) | **2** | 0,30 | `2.1 (SS+2d)` | An + Hiếu + Bảo khóa ranh giới 3 phân hệ dữ liệu. |
| `WBS-3.1` | `#7` | `3.0` | Thu thập tài liệu nguồn | `@Maiki3568` | 8,33 | 1,33 | `P` (18) | **4** | 0,52 | `2.5 (FS)` | Chỉ thu thập nguồn mở sau khi khóa phạm vi `2.5`. |
| `WBS-3.2` | `#4` | `3.0` | Trích xuất thông tin sự cố | `@Maiki3568` | 9,50 | 1,50 | `P` (18) | **4** | 0,58 | `3.1 (SS+2d)` | Bắt đầu bóc tách các manual đầu tiên đã thu thập. |
| `WBS-3.3` | `#19` | `3.0` | Làm sạch dữ liệu | `@thaibao138` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `3.2 (SS+2d)` | Khử trùng lặp theo lô ngay khi có bản trích xuất đầu. |
| `WBS-3.4` | `#20` | `3.0` | Thiết kế cấu trúc dữ liệu | `@thaibao138` | 5,17 | 0,83 | `S` (9) | **5** | 0,65 | `2.5 (FS)` | Thiết kế JSON Schema 16 trường song song `3.1–3.2`. |
| `WBS-3.5` | `#21` | `3.0` | Chuẩn hóa 44 sự cố | `@thaibao138` | 14,67 | 2,00 | `T` (27) | **4** | 0,52 | `3.3 (FS)`, `3.4 (FS)` | Bảo + An + Hiếu chia lô chuẩn hóa `704` trường. |
| `WBS-3.6` | `#6` | `3.0` | Kiểm tra và duyệt dữ liệu | `@Maiki3568` | 6,17 | 0,83 | `P` (18) | **3** | 0,32 | `3.5 (SS+2d)` | Hiếu & Hòa kiểm định Schema theo từng lô `da_duyet`. |
| `WBS-4.1` | `#28` | `4.0` | Thiết kế kiến trúc tổng thể | `@hoakhanh1412` | 7,33 | 1,00 | `P` (18) | **3** | 0,39 | `2.3 (FS)`, `2.4 (FS)` | Chốt kiến trúc 4 lớp khi xong YC chức năng & phi CN. |
| `WBS-4.2` | `#16` | `4.0` | Thiết kế quy trình truy xuất | `@Anduc2608` | 6,50 | 1,17 | `P` (18) | **3** | 0,46 | `4.1 (FS)`, `3.2 (FS)` | Xếp tuần tự sau khi trích xuất sự cố `3.2` & chốt kiến trúc `4.1`. |
| `WBS-4.3` | `#38` | `4.0` | Thiết kế giao diện | `@quangpho09` | 5,17 | 0,83 | `S` (9) | **5** | 0,65 | `2.3 (FS)`, `4.2 (FS)` | Xếp tuần tự sau khi chốt luồng truy xuất `4.2` (không chạy song song `3.2`/`4.2`). |
| `WBS-4.4` | `#3` | `4.0` | Thiết kế cơ chế kiểm soát | `@Maiki3568` | 7,50 | 1,17 | `P` (18) | **3** | 0,46 | `3.6 (SS+1d)`, `4.2 (FS)` | Hiếu & An đặc tả Safety Gate $T_1 = 0,85$. |
| `WBS-5.1` | `#32` | `5.0` | Xây dựng chức năng nạp dữ liệu | `@Maiki3568` | 5,17 | 0,83 | `S` (9) | **5** | 0,65 | `3.6 (FS)`, `4.1 (FS)` | Module nạp JSON/CSV 44 lỗi, lọc `da_duyet`. |
| `WBS-5.2` | `#22` | `5.0` | Xây dựng tìm kiếm từ khóa | `@thaibao138` | 6,33 | 1,00 | `S` (9) | **5** | 0,78 | `5.1 (SS+2d)`, `4.2 (FS)` | Cài đặt `rank-bm25` trên schema nạp dữ liệu `5.1`. |
| `WBS-5.3` | `#23` | `5.0` | Xây dựng tìm kiếm ngữ nghĩa | `@thaibao138` | 12,00 | 2,00 | `P` (18) | **5** | 0,78 | `5.1 (SS+2d)`, `4.2 (FS)` | Bảo & Hiếu (`Pair Work`, xóa `SPOF-01`) embedding. |
| `WBS-5.4` | `#24` | `5.0` | Kết hợp và xếp hạng kết quả | `@thaibao138` | 8,50 | 1,50 | `P` (18) | **4** | 0,58 | `5.2 (SS+3d)`, `5.3 (FS)` | Hybrid Reranking sau khi hoàn tất module ngữ nghĩa. |
| `WBS-5.5` | `#33` | `5.0` | Xây dựng Safety Gate | `@Maiki3568` | 9,50 | 1,50 | `P` (18) | **4** | 0,58 | `4.4 (FS)`, `5.4 (SS+2d)` | Hiếu & An cài cổng $T_1 = 0,85$ theo JSON contract. |
| `WBS-5.6` | `#39` | `5.0` | Xây dựng chức năng trả lời | `@quangpho09` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `5.5 (FS)` | Phải qua Safety Gate hoàn chỉnh trước khi sinh trả lời. |
| `WBS-5.7` | `#40` | `5.0` | Tích hợp các thành phần | `@quangpho09` | 10,83 | 1,83 | `T` (27) | **3** | 0,47 | `5.6 (FS)`, `6.5 (FS)` | Phố + Bảo + Hiếu ghép end-to-end 6 module + UI. |
| `WBS-6.1` | `#29` | `6.0` | Thiết kế trang chính | `@hoakhanh1412` | 4,33 | 0,67 | `S` (9) | **4** | 0,52 | `4.3 (FS)` | Dựng layout trang chính theo mockup `4.3`. |
| `WBS-6.2` | `#25` | `6.0` | Xây dựng ô nhập câu hỏi | `@thaibao138` | 4,33 | 0,67 | `P` (18) | **2** | 0,26 | `6.1 (SS+1d)` | Bảo & Hòa tích hợp ô nhập câu hỏi vào khung trang. |
| `WBS-6.3` | `#41` | `6.0` | Hiển thị kết quả | `@quangpho09` | 5,50 | 0,83 | `S` (9) | **5** | 0,65 | `4.2 (FS)`, `6.2 (FS)` | Dựng thẻ kết quả với mock JSON. |
| `WBS-6.4` | `#42` | `6.0` | Hiển thị cảnh báo | `@quangpho09` | 5,17 | 0,83 | `S` (9) | **5** | 0,65 | `4.4 (FS)`, `6.3 (SS+2d)` | Dựng cảnh báo `an_toan` & từ chối theo `4.4`. |
| `WBS-6.5` | `#43` | `6.0` | Tối ưu hiển thị đa thiết bị | `@quangpho09` | 5,33 | 1,00 | `S` (9) | **5** | 0,78 | `6.4 (SS+2d)` | Tinh chỉnh CSS responsive (`375/768/1440px`). |
| `WBS-7.1` | `#44` | `7.0` | Xây dựng Gold Set | `@quangpho09` | 12,50 | 1,83 | `P` (18) | **5** | 0,71 | `3.6 (FS)` | Phố & An gán nhãn 100 câu Gold Set (84+16 bẫy). |
| `WBS-7.2` | `#26` | `7.0` | Kiểm thử chức năng | `@thaibao138` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `5.7 (FS)` | Chạy 15 test case chức năng trên bản tích hợp. |
| `WBS-7.3` | `#27` | `7.0` | Đo lường Recall@k | `@thaibao138` | 3,17 | 0,50 | `S` (9) | **3** | 0,39 | `5.7 (FS)`, `7.1 (FS)` | Chạy script đo `Recall@1/3/5` trên 84 câu. |
| `WBS-7.4` | `#45` | `7.0` | Đo lường MRR | `@quangpho09` | 3,33 | 0,67 | `P` (18) | **2** | 0,26 | `7.3 (FS)` | Phố & Hiếu tính `MRR` từ bảng xếp hạng `7.3`. |
| `WBS-7.5` | `#34` | `7.0` | Kiểm thử Safety Gate | `@Maiki3568` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `5.7 (FS)`, `7.1 (FS)` | Hiếu & Phố test 16 câu bẫy, đối chiếu `T1`. |
| `WBS-7.6` | `#17` | `7.0` | Phân tích kết quả | `@Anduc2608` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `7.2 (FS)`, `7.4 (FS)`, `7.5 (FS)` | An & Hòa tổng hợp 6 KPIs sau khi xong 3 nhánh test. |
| `WBS-8.1` | `#35` | `8.0` | Sửa lỗi và tối ưu | `@Maiki3568` | 7,67 | 1,33 | `P` (18) | **3** | 0,52 | `7.6 (FS)` | Hiếu & Bảo sửa lỗi và chạy hồi quy 100 câu. |
| `WBS-8.2` | `#18` | `8.0` | Hoàn thiện tài liệu kỹ thuật | `@Anduc2608` | 6,33 | 1,00 | `P` (18) | **3** | 0,39 | `8.1 (SS+1d)` | An & Bảo cập nhật tài liệu song song cuối `8.1`. |
| `WBS-8.3` | `#30` | `8.0` | Viết báo cáo nghiên cứu | `@hoakhanh1412` | 14,67 | 2,00 | `T` (27) | **4** | 0,52 | `7.6 (FS)` | Hòa + An + Hiếu chia chương viết báo cáo NCKH. |
| `WBS-8.4` | `#46` | `8.0` | Chuẩn bị bảo vệ | `@quangpho09` | 8,50 | 1,17 | `P` (18) | **4** | 0,46 | `8.1 (SS+2d)`, `8.3 (SS+2d)` | Phố & Hòa làm slide 15–20 trang song song cuối `8.3`. |
| `WBS-8.5` | `#31` | `8.0` | Bàn giao sản phẩm | `@hoakhanh1412` | 5,17 | 0,83 | `P` (18) | **3** | 0,32 | `8.2 (FS)`, `8.4 (FS)` | Hòa & Bảo rà sạch commit & bàn giao cuối kỳ. |

---

## 3. Kiểm Chứng Đồ Thị DAG & Xác Nhận Phạm Vi

- **Cấu trúc mạng:** `42/42` nút WBS Cấp 3 (`#3`–`#46`), **`61` cạnh** (`42` cạnh `FS`, `19` cạnh `SS + Lag` thực tế có cơ sở gối đầu), duyệt topo Kahn **`42/42` đỉnh**, **`0` vòng lặp**, **`0` nút mồ côi**.
- **Đúng 100% công thức slide thầy (`S02`):** `41/41` gói thực thi thỏa mãn chính xác **`D = ⌈(E / ∑cap_tuần) × 7⌉`** với **`9,00h/tuần/người`** (`0` gói `D = 1` ngày, trung bình **`~1,29h/người/ngày`**).
- **Tổng thời lượng mạng:** **`56` ngày lịch** (`2026-11-02 → 2026-12-27`), khớp khung 8 tuần.
- **Loại trừ Out-of-Scope:** Tuyệt đối không đưa 09 hạng mục Out-of-Scope & Phân hệ 3 (`[CR-01]` `#36`) vào bảng.
