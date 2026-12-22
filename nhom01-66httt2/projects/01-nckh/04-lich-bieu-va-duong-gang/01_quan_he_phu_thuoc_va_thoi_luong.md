# 01. Quan Hệ Phụ Thuộc (PDM) Và Quy Đổi Thời Lượng (Duration) — 42/42 Gói WBS Cấp 3

| Thuộc tính tài liệu | Nội dung |
| :--- | :--- |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`) |
| **Nhóm thực hiện** | `nhom01-66httt2` — GVHD: `TS. Đỗ Oanh Cường` |
| **Tên đề tài NCKH** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam) |
| **Phiên bản** | `v1.0 - Task 04 (Chặng 1: PDM & Duration)` |
| **Giai đoạn thực hiện** | `2026-11-02` → `2026-12-27` (`8` tuần = `56` ngày lịch) |
| **Người lập (`R`)** | Nguyễn Thắng Đức An (`@Anduc2608`, MSV: `2451160740` — `BA`) |
| **Người phê duyệt (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM`) |
| **Đồng bộ Chặng 2–3** | [02_mang_cong_viec_va_duong_gang_cpm.md](02_mang_cong_viec_va_duong_gang_cpm.md) (Bảo) · [03_bieu_do_gantt_va_toi_uu_tien_do.md](03_bieu_do_gantt_va_toi_uu_tien_do.md) (Hiếu) |
| **Tài liệu nguồn tham chiếu** | [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) · [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) · [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md) · [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) (v3.0) · [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) |
| **GitHub Project (Public)** | `https://github.com/users/hoakhanh1412/projects/3` (Kho Fork: `https://github.com/hoakhanh1412/project-qldacnttt`, nhánh `nhom01-66httt2`) |

> *Ghi chú phối hợp vai trò:* Các tệp Task 01/03/04 ghi chi tiết vai trò chuyên môn mở rộng (`Dev/QA & Scope Control` cho Hiếu, `Dev/QA & Planning` cho Bảo), trong khi `danhsachnhom.md` ghi nhãn chung `Thành viên (Dev/QA)` cho cả 3 thành viên khối kỹ thuật; bản chất phân công không thay đổi.

---

## 1. Quy Ước Lịch Làm Việc Và Công Thức Quy Đổi `Effort E → Duration D`

### 1.1. Quy ước lịch làm việc toàn dự án
- **Ngày khởi động (`Day 0`):** `2026-11-02` (Thứ Hai, Tuần 1).
- **Ngày kết thúc mục tiêu:** `2026-12-27` (Chủ Nhật, Tuần 8).
- **Tổng thời lượng khung:** `8` tuần = **`56` ngày lịch liên tục** (tính cả Thứ Bảy/Chủ Nhật vì nhóm sinh viên học chính khóa ban ngày các ngày trong tuần và bố trí thời gian làm đồ án trải đều cả 7 ngày/tuần, không áp dụng `excludes weekends`).
- **Quy ước đếm ngày (Inclusive):** Mỗi gói công việc có thời lượng $D$ ngày lịch bắt đầu từ `Start Date` và kết thúc vào hết ngày `Target Date = Start Date + D - 1`.
- **Năng lực làm việc thực tế (từ Task 03):**
  - Quỹ giờ rảnh đã trừ lịch học chính khóa, lịch ôn/thi giữa kỳ và cuối kỳ tại Trường Đại học Thủy Lợi: `12,00` giờ/tuần/người.
  - `Focus Factor = 0,75` → Quỹ giờ khả dụng thực tế: **`9,00` giờ/tuần/người** (`72,00` giờ/người/8 tuần; **`360,00` giờ toàn nhóm**).
  - Tổng nỗ lực kỳ vọng cơ sở (PERT v3.0): **`294,65` giờ công** (quy tròn đồng bộ GitHub Projects: **`295` giờ** trên `42/42` Issues `#3`–`#46`).
- **Phân chia 3 giai đoạn không chồng chéo (`03_danh_gia_va_can_bang_nguon_luc.md`):**
  - `GĐ1` (`02/11 – 15/11/2026`, `2` tuần): Khởi động, lập kế hoạch, khảo sát và phân tích yêu cầu.
  - `GĐ2` (`16/11 – 13/12/2026`, `4` tuần): Dữ liệu & tri thức, thiết kế hệ thống, xây dựng truy xuất AI và giao diện.
  - `GĐ3` (`14/12 – 27/12/2026`, `2` tuần): Kiểm thử thực nghiệm, sửa lỗi, báo cáo NCKH, bảo vệ và bàn giao.

### 1.2. Công thức quy đổi `Effort E (giờ công) → Duration D (ngày lịch)` và độ lệch chuẩn $\sigma_D$

Vì các gói công việc được thực hiện tập trung theo từng cửa sổ ngắn (không dàn đều `9h/7 ngày` mà dồn giờ trong các ngày triển khai chính của gói), nhóm chuẩn hóa **3 bậc năng suất $r$** minh bạch, tái lập 100%:

| Bậc chế độ | Ký hiệu | Năng suất quy đổi $r$ (giờ/ngày lịch) | Công thức thời lượng $D_i$ (ngày lịch) | Công thức độ lệch chuẩn $\sigma_{D,i}$ | Điều kiện áp dụng |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Solo tập trung** | `S` | **`2,50` giờ/ngày** | $D_i = \max\!\left(1,\; \text{round\_half\_up}\!\left(\dfrac{E_i}{2,50}\right)\right)$ | $\sigma_{D,i} = \dfrac{\sigma_{E,i}}{2,50}$ | `1` thành viên phụ trách chính triển khai tập trung trong cửa sổ gói (kể cả gói chỉ có `≤ 3h` review/hỗ trợ nhẹ như `WBS-5.3`, `WBS-5.7`). |
| **Pair Work (Cộng tác 2 người)** | `P` | **`3,50` giờ/ngày** *(hệ số cộng hưởng Brooks `1,4×`)* | $D_i = \max\!\left(1,\; \text{round\_half\_up}\!\left(\dfrac{E_i}{3,50}\right)\right)$ | $\sigma_{D,i} = \dfrac{\sigma_{E,i}}{3,50}$ | Áp dụng cho các gói đã chốt **`Pair Work` / hỗ trợ chéo rõ rệt** tại `03_danh_gia_va_can_bang_nguon_luc.md` (`2` thành viên cùng đẩy tiến độ, trừ chi phí giao tiếp theo quy luật Brooks nên tốc độ là `1,4 × 2,50 = 3,50` chứ không nhân đôi `5,00`). |
| **Hammock / LOE** | `H` | Theo dõi xuyên suốt | $D = \mathbf{44}$ ngày lịch | $\sigma_D = \mathbf{0,00}$ | Duy nhất gói `WBS-1.3` (*Theo dõi và kiểm soát*, `#9`): hoạt động định kỳ `8` buổi họp tuần, rủi ro & CR trải dài từ sau `WBS-1.2` (`2026-11-07`) đến trước khi tổng kết (`2026-12-20`), không quyết định độ dài đường găng. |

*Ghi chú làm tròn:* Quy tắc `round_half_up` làm tròn `≥ 0,5` lên số nguyên kế tiếp (ví dụ `WBS-2.1`: `7,50 / 3,50 = 2,14 → 2` ngày; `WBS-5.3`: `12,00 / 2,50 = 4,80 → 5` ngày; `WBS-5.7`: `10,83 / 2,50 = 4,33 → 4` ngày; `WBS-8.3`: `14,67 / 3,50 = 4,19 → 4` ngày).

---

## 2. Bảng Quy Đổi Thời Lượng & Quan Hệ Phụ Thuộc PDM (42/42 Gói WBS Cấp 3)

| Mã WBS | Issue | MS | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | $\sigma_E$ (h) | Chế độ ($r$, h/d) | Duration `D` (ngày) | $\sigma_D$ (ngày) | Predecessors & Loại (FS/SS, Lag) | Lý do phụ thuộc kỹ thuật / nghiệp vụ |
| :---: | :---: | :---: | :--- | :--- | ---: | ---: | :---: | ---: | ---: | :--- | :--- |
| `WBS-1.1` | `#10` | `1.0` | Khởi động đề tài | `@hoakhanh1412` | 4,17 | 0,50 | `S` (2,50) | **2** | 0,20 | — *(Bắt đầu dự án)* | Gói khởi nguồn (Source node); chốt mục tiêu, ranh giới đề tài và danh sách nhóm. |
| `WBS-1.2` | `#5` | `1.0` | Lập kế hoạch | `@hoakhanh1412` | 6,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `1.1 (FS)` | Phải chốt mục tiêu và phạm vi sơ bộ ở `1.1` trước khi lập WBS, RACI và kế hoạch 8 tuần. |
| `WBS-1.3` | `#9` | `1.0` | Theo dõi và kiểm soát | `@hoakhanh1412` | 9,50 | 1,50 | `H` (LOE) | **44** | 0,00 | `1.2 (FS)` | Chỉ bắt đầu giám sát tiến độ, rủi ro và CR sau khi đã có kế hoạch cơ sở ở `1.2` (trải suốt GĐ1–GĐ3). |
| `WBS-1.4` | `#11` | `1.0` | Tổng kết | `@hoakhanh1412` | 4,17 | 0,50 | `S` (2,50) | **2** | 0,20 | `8.5 (FS)`, `1.3 (FS)` | Nút đích (Sink node); chỉ nghiệm thu nội bộ và đóng dự án sau khi bàn giao sản phẩm (`8.5`) và khép sổ kiểm soát (`1.3`). |
| `WBS-2.1` | `#37` | `2.0` | Khảo sát bài toán | `@Anduc2608` | 7,50 | 1,17 | `P` (3,50) | **2** | 0,33 | `1.1 (FS)` | Cần xác định rõ bài toán dừng máy dây chuyền DENSO sau khi khởi động đề tài; Hiếu ghép cặp hỗ trợ. |
| `WBS-2.2` | `#12` | `2.0` | Xác định người dùng | `@Anduc2608` | 4,33 | 0,67 | `S` (2,50) | **2** | 0,27 | `2.1 (FS)` | Phải hiểu quy trình vận hành/xử lý sự cố ở `2.1` để phân nhóm công nhân, bảo trì và kỹ sư. |
| `WBS-2.3` | `#13` | `2.0` | Phân tích yêu cầu chức năng | `@Anduc2608` | 6,50 | 1,17 | `P` (3,50) | **2** | 0,33 | `2.2 (FS)` | Dựa trên nhu cầu từng nhóm người dùng (`2.2`) để đặc tả 6 chức năng lõi; Bảo ghép cặp hỗ trợ. |
| `WBS-2.4` | `#14` | `2.0` | Phân tích yêu cầu phi chức năng | `@Anduc2608` | 4,33 | 0,67 | `P` (3,50) | **1** | 0,19 | `2.2 (FS)`, `2.3 (SS+1d)` | Phụ thuộc nhóm người dùng (`2.2`), đồng thời chờ 1 ngày sau khi `2.3` mở khung chức năng để đồng bộ ràng buộc Zero Hallucination/responsive; Phố hỗ trợ. |
| `WBS-2.5` | `#15` | `2.0` | Xác định phạm vi dữ liệu | `@Anduc2608` | 7,50 | 1,17 | `P` (3,50) | **2** | 0,33 | `2.1 (FS)` | Cần kết quả khảo sát bài toán (`2.1`) để tách ranh giới 3 phân hệ dữ liệu & NDA; Hiếu/Bảo hỗ trợ. |
| `WBS-3.1` | `#7` | `3.0` | Thu thập tài liệu nguồn | `@Maiki3568` | 8,33 | 1,33 | `S` (2,50) | **3** | 0,53 | `2.5 (FS)` | Chỉ thu thập tài liệu DENSO Robotics công khai sau khi khóa ranh giới phạm vi dữ liệu (`2.5`). |
| `WBS-3.2` | `#4` | `3.0` | Trích xuất thông tin sự cố | `@Maiki3568` | 9,50 | 1,50 | `S` (2,50) | **4** | 0,60 | `3.1 (FS)` | Bóc tách 44 mã lỗi, dấu hiệu, nguyên nhân, cách xử lý từ danh mục tài liệu nguồn đã thu thập ở `3.1`. |
| `WBS-3.3` | `#19` | `3.0` | Làm sạch dữ liệu | `@thaibao138` | 6,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `3.2 (FS)` | Khử trùng lặp và chuẩn hóa thuật ngữ trên tập dữ liệu sự cố thô đầu ra của `3.2`. |
| `WBS-3.4` | `#20` | `3.0` | Thiết kế cấu trúc dữ liệu | `@thaibao138` | 5,17 | 0,83 | `S` (2,50) | **2** | 0,33 | `2.5 (FS)` | Có thể thiết kế JSON Schema 16 trường ngay khi chốt phạm vi dữ liệu (`2.5`), song song với `3.1–3.2`. |
| `WBS-3.5` | `#21` | `3.0` | Chuẩn hóa 44 sự cố | `@thaibao138` | 14,67 | 2,00 | `P` (3,50) | **4** | 0,57 | `3.3 (FS)`, `3.4 (FS)` | Chỉ điền chuẩn hóa `44 × 16 = 704` trường sau khi có dữ liệu sạch (`3.3`) và Schema cố định (`3.4`); An ghép cặp `10h`. |
| `WBS-3.6` | `#6` | `3.0` | Kiểm tra và duyệt dữ liệu | `@Maiki3568` | 6,17 | 0,83 | `P` (3,50) | **2** | 0,24 | `3.5 (FS)` | Chạy `jsonschema` kiểm định đủ 44 bản ghi và cấp `da_duyet` sau khi `3.5` hoàn tất; Hòa hỗ trợ `3,5h`. |
| `WBS-4.1` | `#28` | `4.0` | Thiết kế kiến trúc tổng thể | `@hoakhanh1412` | 7,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `2.3 (FS)`, `2.4 (FS)` | Cần đầy đủ yêu cầu chức năng (`2.3`) và phi chức năng (`2.4`) để chốt kiến trúc 4 lớp. |
| `WBS-4.2` | `#16` | `4.0` | Thiết kế quy trình truy xuất | `@Anduc2608` | 6,50 | 1,17 | `S` (2,50) | **3** | 0,47 | `4.1 (FS)` | Đặc tả chi tiết luồng 5 bước truy vấn/xếp hạng dựa trên kiến trúc tổng thể ở `4.1`. |
| `WBS-4.3` | `#38` | `4.0` | Thiết kế giao diện | `@quangpho09` | 5,17 | 0,83 | `S` (2,50) | **2** | 0,33 | `2.3 (FS)`, `4.1 (FS)` | Dựa trên chức năng cần hiển thị (`2.3`) và hợp đồng thành phần ở kiến trúc (`4.1`) để vẽ mockup 4 màn hình. |
| `WBS-4.4` | `#3` | `4.0` | Thiết kế cơ chế kiểm soát | `@Maiki3568` | 7,50 | 1,17 | `P` (3,50) | **2** | 0,33 | `3.6 (FS)`, `4.2 (FS)` | Cần dữ liệu `da_duyet` (`3.6`) và luồng truy xuất (`4.2`) để đặc tả Safety Gate $T_1 = 0,85$; An hỗ trợ `4,5h`. |
| `WBS-5.1` | `#32` | `5.0` | Xây dựng chức năng nạp dữ liệu | `@Maiki3568` | 5,17 | 0,83 | `S` (2,50) | **2** | 0,33 | `3.6 (FS)`, `4.1 (FS)` | Lập trình module Python nạp JSON/CSV 44 lỗi và lọc `da_duyet` sau khi dữ liệu đã duyệt (`3.6`) và có kiến trúc (`4.1`). |
| `WBS-5.2` | `#22` | `5.0` | Xây dựng tìm kiếm từ khóa | `@thaibao138` | 6,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `5.1 (FS)`, `4.2 (FS)` | Cài đặt `rank-bm25` trên dữ liệu đã nạp (`5.1`) theo luồng truy xuất đã chốt (`4.2`). |
| `WBS-5.3` | `#23` | `5.0` | Xây dựng tìm kiếm ngữ nghĩa | `@thaibao138` | 12,00 | 2,00 | `S` (2,50) | **5** | 0,80 | `5.1 (FS)`, `4.2 (FS)` | Cài đặt `sentence-transformers` trên dữ liệu `5.1` theo đặc tả `4.2`; chạy song song với `5.2` (chủ yếu solo ML, `3h` review). |
| `WBS-5.4` | `#24` | `5.0` | Kết hợp và xếp hạng kết quả | `@thaibao138` | 8,50 | 1,50 | `S` (2,50) | **3** | 0,60 | `5.2 (FS)`, `5.3 (FS)` | Hybrid Retrieval / Reranking bắt buộc có cả đầu ra điểm từ khóa (`5.2`) và ngữ nghĩa (`5.3`). |
| `WBS-5.5` | `#33` | `5.0` | Xây dựng Safety Gate | `@Maiki3568` | 9,50 | 1,50 | `P` (3,50) | **3** | 0,43 | `4.4 (FS)`, `5.4 (FS)` | Cài đặt cổng ngưỡng $T_1 = 0,85$ cần đặc tả kiểm soát (`4.4`) và điểm xếp hạng lai (`5.4`); An hỗ trợ `4,5h`. |
| `WBS-5.6` | `#39` | `5.0` | Xây dựng chức năng trả lời | `@quangpho09` | 6,33 | 1,00 | `P` (3,50) | **2** | 0,29 | `5.5 (FS)` | Chỉ sinh phản hồi bám nguồn và khóa cứng trường `an_toan` sau khi đi qua Safety Gate (`5.5`); An hỗ trợ `4,0h`. |
| `WBS-5.7` | `#40` | `5.0` | Tích hợp các thành phần | `@quangpho09` | 10,83 | 1,83 | `S` (2,50) | **4** | 0,73 | `5.6 (FS)`, `6.5 (FS)` | Ghép nối end-to-end 6 module Python (`5.6`) và giao diện Web responsive hoàn chỉnh (`6.5`). |
| `WBS-6.1` | `#29` | `6.0` | Thiết kế trang chính | `@hoakhanh1412` | 4,33 | 0,67 | `S` (2,50) | **2** | 0,27 | `4.3 (FS)` | Hiện thực hóa bố cục trang chính dựa trên bản thiết kế giao diện (`4.3`). |
| `WBS-6.2` | `#25` | `6.0` | Xây dựng ô nhập câu hỏi | `@thaibao138` | 4,33 | 0,67 | `P` (3,50) | **1** | 0,19 | `6.1 (FS)` | Tích hợp khung nhập truy vấn tự nhiên vào bố cục trang chính (`6.1`); Hòa hỗ trợ đồng bộ UI. |
| `WBS-6.3` | `#41` | `6.0` | Hiển thị kết quả | `@quangpho09` | 5,50 | 0,83 | `S` (2,50) | **2** | 0,33 | `4.2 (FS)`, `6.2 (FS)` | Dựng giao diện kết quả theo cấu trúc luồng truy xuất (`4.2`) bằng mock JSON sau khi có ô nhập liệu (`6.2`). |
| `WBS-6.4` | `#42` | `6.0` | Hiển thị cảnh báo | `@quangpho09` | 5,17 | 0,83 | `S` (2,50) | **2** | 0,33 | `4.4 (FS)`, `6.3 (FS)` | Dựng khối cảnh báo `an_toan` và từ chối ngoài phạm vi theo đặc tả Safety Gate (`4.4`) trên màn hình kết quả (`6.3`). |
| `WBS-6.5` | `#43` | `6.0` | Tối ưu hiển thị đa thiết bị | `@quangpho09` | 5,33 | 1,00 | `S` (2,50) | **2** | 0,40 | `6.4 (SS+1d)` | Bắt đầu chỉnh CSS responsive (`375px`, `768px`, `1440px`) ngay sau ngày đầu dựng khung cảnh báo `6.4` (phụ thuộc mềm hợp lý). |
| `WBS-7.1` | `#44` | `7.0` | Xây dựng Gold Set | `@quangpho09` | 12,50 | 1,83 | `S` (2,50) | **5** | 0,73 | `3.6 (FS)` | Soạn & gán nhãn 100 câu Gold Set (84 nghiệp vụ + 16 bẫy) dựa trên 44 bản ghi đã duyệt ở `3.6`, độc lập với code truy xuất. |
| `WBS-7.2` | `#26` | `7.0` | Kiểm thử chức năng | `@thaibao138` | 6,33 | 1,00 | `P` (3,50) | **2** | 0,29 | `5.7 (FS)` | Chạy 15 test case chức năng đầu-cuối trên phiên bản tích hợp hoàn chỉnh (`5.7`); nhóm hỗ trợ log lỗi. |
| `WBS-7.3` | `#27` | `7.0` | Đo lường Recall@k | `@thaibao138` | 3,17 | 0,50 | `S` (2,50) | **1** | 0,20 | `5.7 (FS)`, `7.1 (FS)` | Bắt buộc có đủ hệ thống tích hợp (`5.7`) và Gold Set chuẩn (`7.1`) mới được đo `Recall@1/3/5`. |
| `WBS-7.4` | `#45` | `7.0` | Đo lường MRR | `@quangpho09` | 3,33 | 0,67 | `P` (3,50) | **1** | 0,19 | `7.3 (FS)` | Tính `MRR` từ cùng đầu ra bảng xếp hạng thực nghiệm của `7.3`; Hiếu hỗ trợ `1,5h`. |
| `WBS-7.5` | `#34` | `7.0` | Kiểm thử Safety Gate | `@Maiki3568` | 6,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `5.7 (FS)`, `7.1 (FS)` | Chạy 16 câu bẫy và đối chiếu ngưỡng $T_1 = 0,70$ vs $T_1 = 0,85$ trên hệ thống tích hợp (`5.7`) và Gold Set (`7.1`). |
| `WBS-7.6` | `#17` | `7.0` | Phân tích kết quả | `@Anduc2608` | 6,33 | 1,00 | `S` (2,50) | **3** | 0,40 | `7.2 (FS)`, `7.4 (FS)`, `7.5 (FS)` | Tổng hợp, đối chiếu 6 KPIs với mục tiêu SMART sau khi xong cả 3 nhánh kiểm thử (`7.2`, `7.4`, `7.5`). |
| `WBS-8.1` | `#35` | `8.0` | Sửa lỗi và tối ưu | `@Maiki3568` | 7,67 | 1,33 | `S` (2,50) | **3** | 0,53 | `7.6 (FS)` | Sửa các lỗi ghi nhận ở kiểm thử và chạy hồi quy lại sau báo cáo phân tích kết quả (`7.6`). |
| `WBS-8.2` | `#18` | `8.0` | Hoàn thiện tài liệu kỹ thuật | `@Anduc2608` | 6,33 | 1,00 | `P` (3,50) | **2** | 0,29 | `8.1 (FS)` | Chốt tài liệu kiến trúc, Schema và hướng dẫn `venv` theo phiên bản mã nguồn cuối sau `8.1`. |
| `WBS-8.3` | `#30` | `8.0` | Viết báo cáo nghiên cứu | `@hoakhanh1412` | 14,67 | 2,00 | `P` (3,50) | **4** | 0,57 | `7.6 (FS)` | Biên tập báo cáo NCKH (30–40 trang) dựa trên số liệu thực nghiệm đã chốt ở `7.6`; An hỗ trợ `4,0h`. |
| `WBS-8.4` | `#46` | `8.0` | Chuẩn bị bảo vệ | `@quangpho09` | 8,50 | 1,17 | `P` (3,50) | **2** | 0,33 | `8.1 (FS)`, `8.3 (FS)` | Soạn 15–20 slide và kịch bản demo 2 luồng sau khi chốt bản sửa lỗi (`8.1`) và báo cáo NCKH (`8.3`); Hòa hỗ trợ `1,5h`. |
| `WBS-8.5` | `#31` | `8.0` | Bàn giao sản phẩm | `@hoakhanh1412` | 5,17 | 0,83 | `P` (3,50) | **1** | 0,24 | `8.2 (FS)`, `8.4 (FS)` | Đóng gói đầy đủ tài liệu kỹ thuật (`8.2`), báo cáo & slide/demo (`8.4`) và kiểm tra commit sạch; Bảo hỗ trợ `3,0h`. |

---

## 3. Kiểm Chứng Đồ Thị Có Hướng Không Chu Trình (DAG) & Phân Loại Phụ Thuộc

### 3.1. Kết quả kiểm chứng cấu trúc mạng PDM
- **Tổng số nút (Nodes):** **`42/42` gói WBS Cấp 3** (`WBS-1.1` đến `WBS-8.5`, khớp 1-1 mã Issue `#3`–`#46`).
- **Tổng số cạnh phụ thuộc (Edges):** **`61` cạnh**, gồm:
  - **`59` cạnh `FS` (`Finish-to-Start`, `Lag = 0`)**.
  - **`02` cạnh `SS + 1 ngày` (`Start-to-Start`)** đều nằm ở nhánh **phi găng**: `WBS-2.3 → WBS-2.4 (SS+1d)` và `WBS-6.4 → WBS-6.5 (SS+1d)`.
- **Kiểm tra vòng lặp (Cycle Detection — Kahn Topological Sort):** Đã duyệt đủ **`42/42` đỉnh** theo thứ tự topo → **`0` vòng lặp** (khẳng định mạng là **DAG hợp lệ**).
- **Kiểm tra nút mồ côi (Orphan Nodes):** **`0` nút mồ côi**.
  - Duy nhất `01` nút nguồn khởi đầu (in-degree = 0): `WBS-1.1` (*Khởi động đề tài*).
  - Duy nhất `01` nút đích kết thúc (out-degree = 0): `WBS-1.4` (*Tổng kết*).

### 3.2. Phân loại phụ thuộc cứng (Mandatory) và phụ thuộc mềm (Discretionary)

| Nhóm phụ thuộc | Ví dụ các cặp tiêu biểu | Lý do phân loại |
| :--- | :--- | :--- |
| **Phụ thuộc cứng (Mandatory / Hard Logic)** | `3.1→3.2→3.3→3.5→3.6`, `5.1→(5.2, 5.3)→5.4→5.5→5.6→5.7`, `(5.7, 7.1)→(7.3, 7.5)`, `7.3→7.4`, `(7.2, 7.4, 7.5)→7.6` | Ràng buộc logic dữ liệu và kỹ thuật bắt buộc (không thể làm sạch khi chưa bóc tách lỗi; không thể đo `Recall@k`, `MRR`, `Safety Gate` khi chưa tích hợp xong pipeline và chưa có Gold Set). |
| **Phụ thuộc mềm (Discretionary / Preferred Logic)** | `2.3→2.4 (SS+1d)`, `6.4→6.5 (SS+1d)`, `4.2→6.3 (FS)` (có thể dùng mock JSON), `7.6→8.3 (FS)` (viết báo cáo chính thức sau thực nghiệm) | Lựa chọn tổ chức nhằm giảm rủi ro rework và giữ tài liệu sạch; một số cặp có thể xem xét chồng lấn (`Fast Tracking`) có kiểm soát khi cần nén tiến độ ở Chặng 3. |

---

## 4. Xác Nhận Phạm Vi In-Scope & Loại Trừ Out-of-Scope

- **Bao phủ 100% In-Scope:** Đủ `8` Milestones WBS Cấp 2 (`1.0`–`8.0`) và `42/42` gói WBS Cấp 3 (`#3`–`#46`), tổng nỗ lực kỳ vọng **`294,65` giờ công** (khớp `02_bang_uoc_luong_pert_wbs.md` v3.0).
- **Tuyệt đối loại trừ 09 hạng mục Out-of-Scope** trong [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) và toàn bộ dữ liệu Phân hệ 3 (đã bác bỏ tại `CR-002` / `#36`): không tạo thời lượng, không đưa vào đồ thị phụ thuộc PDM.
