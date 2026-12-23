# 04. CHECKLIST TỰ KIỂM TRA LỊCH BIỂU, MẠNG CPM VÀ ĐƯỜNG GĂNG (`S01–S15`)

## 1. Thông Tin Chung

| Nội dung | Thông tin |
| :--- | :--- |
| **Học phần** | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`) |
| **Bài thực hành** | TH4 — Lập lịch biểu dự án, mạng công việc PDM và Đường găng (CPM) |
| **Nhiệm vụ** | TASK 04 |
| **Nhóm thực hiện** | `nhom01-66httt2` — GVHD: `TS. Đỗ Oanh Cường` |
| **Tên đề tài NCKH** | Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam) |
| **Người thực hiện (`R`)** | Nguyễn Quang Phố (`@quangpho09`, MSV: `2251172448` — `Dev/QA`) |
| **Người phê duyệt (`A`)** | Phạm Thị Khánh Hòa (`@hoakhanh1412`, MSV: `2451160778` — `PM`) |
| **Ngày cập nhật** | `22/12/2026` — **Phiên bản:** `v1.0` |
| **Kho Fork & Nhánh** | `https://github.com/hoakhanh1412/project-qldacnttt` — nhánh `nhom01-66httt2` |
| **GitHub Project (Public)** | `https://github.com/users/hoakhanh1412/projects/3` *(Roadmap View: `/views/4`)* |

### Quy ước đánh dấu

| Ký hiệu | Ý nghĩa |
| :---: | :--- |
| `[x]` | Đã hoàn thành và có minh chứng đối chiếu cụ thể |
| `[~]` | Đã hoàn thành phần lớn, đang chờ bước xác nhận cuối |
| `[ ]` | Chưa thực hiện hoặc chưa có minh chứng |

---

## 2. Nhóm A — Quy Đổi Duration Và Mạng Phụ Thuộc

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| **`S01`** | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi `Effort → Duration` và bảng CPM; không chứa Out-of-Scope. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2 & Mục 4) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2): đủ **`42/42` gói WBS Cấp 3** (`WBS-1.1`–`WBS-8.5`, khớp 1-1 mã Issue `#3`–`#46`, tổng `294,65h` PERT v3.0); **loại trừ hoàn toàn** 09 hạng mục Out-of-Scope & Phân hệ 3 (`[CR-01]` `#36`). |
| **`S02`** | Công thức quy đổi `Effort E` (Task 03) sang `Duration D` sử dụng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1 & 1.2): kế thừa quỹ giờ khả dụng **`9,00h/tuần/người`** (`12,00h × Focus Factor 0,75`), chuẩn hóa 3 bậc năng suất tập trung: Solo `r = 2,50h/ngày`, Pair Work `r = 3,50h/ngày` (hệ số Brooks `1,4×`), Hammock `WBS-1.3 = 44d` (không chia `8h/ngày`). |
| **`S03`** | Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi `Duration` và xếp lịch. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1) & `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1 & Mục 3.1): quỹ `12,00h/tuần` đã trừ lịch học chính khóa & lịch ôn/thi ĐH Thủy Lợi; `Focus Factor = 0,75` và kịch bản rủi ro mùa thi cuối kỳ được mô hình hóa trực tiếp ở `WBS-5.3`. |
| **`S04`** | Mọi quan hệ phụ thuộc (`FS/SS/FF/SF`, `Lead/Lag`) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi). | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2 cột *Lý do phụ thuộc kỹ thuật* & Mục 3.1–3.2): **`61` cạnh** (`59 FS`, `2 SS+1d`: `2.3→2.4`, `6.4→6.5`), phân rõ phụ thuộc cứng/mềm. Duyệt topo Kahn: **`42/42` đỉnh**, **`0` vòng lặp**, **`0` nút mồ côi** (duy nhất nguồn `WBS-1.1` và đích `WBS-1.4`). |

---

## 3. Nhóm B — Độ Chính Xác Của CPM Và PERT–CPM

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| **`S05`** | Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (`v2.0`, Mục 2 & Mục 2.1): kiểm chứng bằng script trên đủ `42/42` gói, `ES` khởi đầu tại `t = 0` (`WBS-1.1`), mọi cạnh `FS`/`SS+1d` thỏa mãn ràng buộc, **`EF = ES + D` đúng `42/42` dòng**, thời lượng hoàn thành **`T = 56` ngày lịch** (`2026-11-02 → 2026-12-27`). |
| **`S06`** | Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (`v2.0`, Mục 2 & Mục 2.1): duyệt ngược từ `LF(WBS-1.4) = 56`, **`LS = LF - D` đúng `42/42` dòng**, khớp 100% với bảng Schedule Baseline trong `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 4.2). |
| **`S07`** | Tính đúng `Total Float` và `Free Float` (`FF_i ≤ TF_i` ở mọi gói). | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (`v2.0`, Mục 2 & Mục 2.1): kiểm chứng tự động **`0 ≤ FF_i ≤ TF_i` đúng `42/42` gói**; nhận diện rõ 5 gói cận găng `TF = 1d` (`7.2`, `7.3`, `7.4`, `8.1`, `8.2`). |
| **`S08`** | Xác định đúng chuỗi Đường găng (`TF = 0`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 3 & Mục 4.1): chuỗi liên tục **`20/42` gói** (`1.1→2.1→2.5→3.1→3.2→3.3→3.5→3.6→5.1→5.3→5.4→5.5→5.6→5.7→7.5→7.6→8.3→8.4→8.5→1.4`), tô đỏ nổi bật (`#b60205`, mũi tên `==>`) trên sơ đồ `Mermaid flowchart LR`. |
| **`S09`** | Tính đúng `D_CP`, `σ_CP = √(∑σ²_(D,i))` và xác suất hoàn thành đúng hạn `P(X ≤ T)` qua `Z-score`. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 4.1 & 4.2): **`D_CP = 56` ngày**, **`∑σ²_(D,i) = 4,2034`**, **`σ_CP = √4,2034 = 2,05` ngày**; tại `T = 56d`: **`Z = 0,00` → `P(X ≤ 56) = 50,00%`** (`< 85%`, đã nêu cảnh báo & chuyển sang nén tiến độ; `95%` cần `~59,37 ≈ 60` ngày). |

---

## 4. Nhóm C — Biểu Đồ Gantt Và Nén Tiến Độ

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| **`S10`** | Biểu đồ Gantt (`Mermaid`) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2 & Mục 6): đủ **`8` `section` (Milestones `1.0`–`8.0`)**, **`42` task**, **`8` `:milestone`**, đúng **`20/42` thẻ `:crit`** khớp 1-1 với bảng CPM `02_` `v2.0`; cú pháp chuẩn GitHub (không dùng `excludes weekends`, không có dấu `:` trong tên). |
| **`S11`** | Phương án nén tiến độ (`Fast Tracking` & `Crashing`) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 3.1–3.5): giả lập **`WBS-5.3`** ($\sigma_D = 0,80d$ lớn nhất đường găng) trễ `+7d` (`56 → 63d`, vỡ `4/8` Milestones); so sánh **Phương án A (`Fast Tracking`, `-6d`)**, **Phương án B (`Crashing`, `-7d`, `2.440.000 VNĐ`, đỉnh Hiếu `95,38%`)** và chọn **Phương án C (`Hybrid`, `-7d`, `1.090.000 VNĐ` = `23,01%` Quỹ dự phòng, đỉnh `87,04%`)**, có kiểm tra đường găng mới (`7.2`, `7.3`, `7.4`) và thủ tục `CR-004` (CCB). |
| **`S12`** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 4.1 & 4.2): toàn bộ `42/42` gói nằm gọn trong `2026-11-02 → 2026-12-27` (`8` tuần); **`42/42` gói thỏa mãn `Target Date ≤ Due Date` của Milestone cha** (buffer từ `0d` đến `+15d`). |

---

## 5. Nhóm D — Đồng Bộ GitHub Projects Và Kỷ Luật Git

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| **`S13`** | 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`. | `[x]` | Đã xác minh trực tiếp trên `https://github.com/users/hoakhanh1412/projects/3` (commit `4ee48b4`): **`42/42` Issues** khớp `Start Date` / `Target Date`; Milestone `6.0` đã cập nhật Due Date **`2026-12-13`**; label **`critical-path` (`#B60205`)** gắn đủ **`20/20` Issues đường găng**; ảnh **`images/roadmap_baseline.png`** (`1600×950`, zoom `Quarter`, hiển thị Nov–Dec 2026) đã nhúng trong tệp `03_` Mục 5. |
| **`S14`** | 100% thành viên tự tham gia xây dựng/rà soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân. | `[x]` | **5/5 thành viên** có commit `[task04]` trên nhánh `nhom01-66httt2`:<br>- An (`@Anduc2608`): `d69de7a` (`01_quan_he_phu_thuoc_va_thoi_luong.md`)<br>- Bảo (`@thaibao138`): `6f92657` (`02_mang_cong_viec_va_duong_gang_cpm.md`)<br>- Hiếu (`@Maiki3568`): `0a09f77`, `4af33e0` (`03_bieu_do_gantt_va_toi_uu_tien_do.md`)<br>- Hòa (`@hoakhanh1412`): `4ee48b4` (`02_` v2.0 + `images/roadmap_baseline.png` + đồng bộ GitHub Projects)<br>- Phố (`@quangpho09`): commit hoàn thiện tệp `04_checklist_kiem_tra_lich_bieu.md` này. |
| **`S15`** | Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác. | `[x]` | Toàn bộ thay đổi thực hiện trên nhánh `nhom01-66httt2`, đúng cấu trúc `nhom01-66httt2/projects/01-nckh/04-lich-bieu-va-duong-gang/`, không chạm `main`, không sửa `README.md`/`.gitignore`/`_template_nhom/`. |

---

## 6. Tổng Hợp Kết Quả Checklist

| Nhóm tiêu chí | Tổng số | `[x]` Đạt | `[~]` Một phần | `[ ]` Chưa đạt |
| :--- | :---: | :---: | :---: | :---: |
| **A — Quy đổi Duration và Mạng phụ thuộc** | 4 | 4 | 0 | 0 |
| **B — Độ chính xác của CPM và PERT–CPM** | 5 | 5 | 0 | 0 |
| **C — Biểu đồ Gantt và Nén tiến độ** | 3 | 3 | 0 | 0 |
| **D — Đồng bộ GitHub Projects và Kỷ luật Git** | 3 | 3 | 0 | 0 |
| **TỔNG CỘNG (`S01–S15`)** | **15** | **15** | **0** | **0** |

---

## 7. Xác Nhận Hoàn Thành Task 04

Toàn bộ **5 sản phẩm bắt buộc** của Bài thực hành 04 đã đầy đủ, khớp số học và đồng bộ hoàn toàn với GitHub Projects (`projects/3`):
1. `01_quan_he_phu_thuoc_va_thoi_luong.md` (`42/42` gói, `61` cạnh DAG)
2. `02_mang_cong_viec_va_duong_gang_cpm.md` (`v2.0`, `56` ngày lịch, `20` gói găng, `σ_CP = 2,05d`, `Z = 0,00`)
3. `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mermaid Gantt, nén tiến độ `Hybrid`, `CR-004`, Schedule Baseline `42/42` gói)
4. `images/roadmap_baseline.png` (ảnh Roadmap View `1600×950`)
5. `04_checklist_kiem_tra_lich_bieu.md` (`15/15` tiêu chí `S01–S15` đạt)

| Vai trò | Họ và tên | GitHub | Trạng thái |
| :--- | :--- | :---: | :---: |
| **Người lập checklist (`R`)** | Nguyễn Quang Phố | `@quangpho09` | Đã hoàn thành |
| **Người phê duyệt (`A` — PM)** | Phạm Thị Khánh Hòa | `@hoakhanh1412` | Đã kiểm duyệt |
