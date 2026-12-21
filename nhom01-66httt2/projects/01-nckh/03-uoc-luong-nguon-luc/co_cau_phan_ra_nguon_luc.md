# Cơ Cấu Phân Rã Nguồn Lực (RBS — 4 Nhóm Bắt Buộc)

## 1. Thông Tin Chung

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom01-66httt2`
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Thời gian thực hiện kế hoạch:** `08` tuần (`02/11/2026` – `27/12/2026`)
- **Liên kết hạ tầng chính thức:**
  - Kho Fork & nhánh làm việc: `https://github.com/hoakhanh1412/project-qldacnttt` (nhánh `nhom01-66httt2`)
  - GitHub Project (Public): `https://github.com/users/hoakhanh1412/projects/3`
  - Web Demo trực tuyến: `https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`
- **Tài liệu Task 03 đồng bộ:**
  - `01_co_cau_va_nang_luc_nguon_luc.md`
  - `02_bang_uoc_luong_pert_wbs.md` (v3.0 — **`294,65` giờ công PERT**, `42/42` mã Issue thật)
  - `03_danh_gia_va_can_bang_nguon_luc.md` (`Available Hours = 360,00` giờ công)
  - `04_checklist_kiem_tra_uoc_luong.md`
  - `05_du_toan_chi_phi_va_ha_tang.md` (v1.2 — **`BAC = 36.315.160 VNĐ`**)
- **Ngày cập nhật:** 21/12/2026 — **Phiên bản:** v1.1

---

## 2. Sơ Đồ Tổng Quan RBS (Resource Breakdown Structure — 4 Nhóm Bắt Buộc)

Toàn bộ nguồn lực của dự án được phân rã theo đúng **4 nhóm bắt buộc** để không bỏ sót nguồn lực nhân sự, kỹ thuật hay tài chính (đã loại trừ tuyệt đối 09 hạng mục Out-of-Scope và dữ liệu Phân hệ 3 Aftermarket):

```mermaid
flowchart TD
    RBS["CƠ CẤU PHÂN RÃ NGUỒN LỰC (RBS)<br/>nhom01-66httt2 — Đề tài NCKH DENSO Việt Nam"]
    RBS --> N1["1. Nhân lực<br/>(Human Resources)"]
    RBS --> N2["2. Hạ tầng và Thiết bị<br/>(Hardware, Cloud & Storage)"]
    RBS --> N3["3. Phần mềm, API và Dữ liệu<br/>(Software, APIs & Dataset)"]
    RBS --> N4["4. Ngân sách và Dự phòng<br/>(Budget & Contingency)"]

    N1 --> N1A["5 thành viên (PM, BA, 3 Dev/QA)<br/>Kỹ năng 1–5 | 12,00h/tuần/người"]
    N1 --> N1B["Focus Factor: 0,75 (0,70–0,80)<br/>Available Hours: 360,00 giờ"]

    N2 --> N2A["5 Laptop cá nhân (CPU, RAM, GPU/VRAM)<br/>2–3 thiết bị di động test UI"]
    N2 --> N2B["Cloud thử nghiệm: Google Colab Free<br/>Dự phòng: Kaggle Free | Không thuê VPS"]
    N2 --> N2C["Lưu trữ: JSON/CSV + JSON Schema + Git<br/>(Không dùng DBMS nặng cho 44 lỗi)"]

    N3 --> N3A["VS Code, Git/GitHub, Python >= 3.10<br/>rank-bm25, sentence-transformers, pandas"]
    N3 --> N3B["API LLM Free Tier (tùy chọn so sánh)<br/>Ghi rõ RPM/TPM/RPD & fallback cục bộ"]
    N3 --> N3C["Dataset: 44 lỗi (<5 MB) + 100 Gold Set (<2 MB)<br/>Nguồn công khai hợp pháp, tuân thủ NDA"]

    N4 --> N4A["Nhân công quy đổi: 30.578.400 VNĐ<br/>Phi nhân sự: 1.000.000 VNĐ"]
    N4 --> N4B["Contingency Reserve 15%: 4.736.760 VNĐ<br/>BAC: 36.315.160 VNĐ (Thực chi ≤ 575.000 VNĐ)"]
```

---

## 3. Nhóm 1: Nhân Lực (Human Resources)

### 3.1. Danh sách nhân sự, vai trò, quỹ giờ rảnh và `Focus Factor`

- **Thời gian thực hiện kế hoạch:** `08` tuần (`02/11/2026` – `27/12/2026`).
- **Quỹ giờ rảnh/tuần:** `12,00` giờ/tuần/thành viên (~`1,7` giờ/ngày, **đã trừ** lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân tại Trường Đại học Thủy Lợi).
- **Hệ số tập trung (`Focus Factor`):** **`0,75`** (nằm giữa dải chuẩn **`0,70 – 0,80`**, khấu trừ `25%` cho họp nhanh, chuyển ngữ cảnh và xử lý sự cố môi trường).
- **Công thức:** $\text{Available Hours} = \text{Giờ rảnh/tuần} \times \text{Focus Factor} \times \text{Số tuần}$.

| STT | Họ và Tên (MSV — GitHub) | Vai trò dự án | Số gói WBS (`R`) | Giờ rảnh/tuần *(đã trừ học/thi)* | Focus Factor | Số tuần | Available Hours | Nỗ lực PERT `E` (giờ) | `Utilization` (trước → sau cân bằng) |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Phạm Thị Khánh Hòa** (`2451160778` — `@hoakhanh1412`) | **PM** (Nhóm trưởng) | `8` | `12,00` | `0,75` | `8` | **`72,00` giờ** | `55,67` | `77,32%` → **`80,56%`** |
| 2 | **Nguyễn Thắng Đức An** (`2451160740` — `@Anduc2608`) | **BA** (Business Analyst) | `8` | `12,00` | `0,75` | `8` | **`72,00` giờ** | `49,32` | `68,50%` → **`81,69%`** |
| 3 | **Tạ Minh Hiếu** (`2451160776` — `@Maiki3568`) | **Dev/QA** (Scope Control / CCB) | `8` | `12,00` | `0,75` | `8` | **`72,00` giờ** | `60,17` | `83,57%` → **`82,88%`** |
| 4 | **Nguyễn Hữu Thái Bảo** (`2251172248` — `@thaibao138`) | **Dev/QA** (Planning) | `9` | `12,00` | `0,75` | `8` | **`72,00` giờ** | `66,83` | `92,82%` → **`83,33%`** |
| 5 | **Nguyễn Quang Phố** (`2251172448` — `@quangpho09`) | **Dev/QA** | `9` | `12,00` | `0,75` | `8` | **`72,00` giờ** | `62,66` | `87,03%` → **`80,78%`** |
| | **TỔNG TOÀN NHÓM** | **5 thành viên** | **`42`** | **`60,00`** | **`0,75`** | **`8`** | **`360,00` giờ** | **`294,65`** | **`81,85%` (Tối ưu)** |

### 3.2. Ma trận kỹ năng (`Skill Matrix` — thang điểm `1–5`)

*Thang đánh giá:* `1` = Chưa biết / cần hướng dẫn nhiều | `2` = Cơ bản | `3` = Làm độc lập mức chuẩn | `4` = Thành thạo, hỗ trợ được nhóm | `5` = Chuyên gia.

| Thành viên | Python / ML | Xử lý dữ liệu (JSON/CSV) | Hệ thống & Web UI | BA / Tài liệu & NDA | QA / Thử nghiệm (`Safety Gate`, `KPIs`) | Điểm cần `Pair Work` / `Backup` |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phạm Thị Khánh Hòa** (`PM`) | `2` | `3` | `3` | **`4`** | `3` | Hỗ trợ điều phối, báo cáo & UI trang chính (`WBS-6.1`). |
| **Nguyễn Thắng Đức An** (`BA`) | `2` | `3` | `3` | **`4`** | `3` | Ghép cặp chuẩn hóa dữ liệu (`3.5`) & rà soát bám nguồn (`5.6`). |
| **Tạ Minh Hiếu** (`Dev/QA`) | `3` | **`4`** | `3` | `3` | **`4`** | Phụ trách chính Safety Gate (`4.4`, `5.5`, `7.5`); backup `SPOF-01`. |
| **Nguyễn Hữu Thái Bảo** (`Dev/QA`) | **`4`** | **`4`** | `3` | `2` | **`4`** | Phụ trách chính Hybrid Retrieval (`5.2–5.4`); backup bởi Hiếu & Phố. |
| **Nguyễn Quang Phố** (`Dev/QA`) | `3` | `3` | **`4`** | `2` | **`4`** | Phụ trách tích hợp & UI (`5.6–5.7`, `6.3–6.5`); backup bởi Hòa & An. |

*(Lưu ý: Toàn bộ `12,00` giờ đào tạo/nghiên cứu bù đắp 5 nhóm Skill Gap/SPOF đã được trích trực tiếp vào **08 gói liên quan** `WBS-2.1`, `3.1`, `4.4`, `5.3`, `5.6`, `5.7`, `7.5`, `8.3` trong `02_bang_uoc_luong_pert_wbs.md` v3.0.)*

---

## 4. Nhóm 2: Hạ Tầng Và Thiết Bị

| Thành phần hạ tầng | Chi tiết cấu hình / Công nghệ chốt sử dụng | Quy mô & Khả năng cung ứng | Mục đích sử dụng theo WBS | Giới hạn kỹ thuật & Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| **Máy tính cá nhân (Laptop/PC)** | **CPU:** Core i5 / Ryzen 5 trở lên (đa nhân).<br>**RAM:** `8 – 16 GB`.<br>**Ổ cứng:** SSD trống `≥ 10 – 20 GB`.<br>**GPU/VRAM:** GPU tích hợp (không bắt buộc GPU rời chuyên dụng; nếu có GPU rời hỗ trợ CUDA càng tốt). | **05 máy × 02 tháng** (`10` máy-tháng, sẵn có từ 5 thành viên). | Lập tài liệu Markdown/Mermaid, chạy `Python ≥ 3.10`, `rank-bm25`, `sentence-transformers` nhẹ, kiểm thử Gold Set (`WBS-3.x`, `5.x`, `7.x`). | Máy `8 GB RAM` không GPU rời có thể chạy chậm nếu nạp mô hình embedding lớn → ưu tiên mô hình nhẹ đa ngôn ngữ hoặc tiền tính vector trên Colab. |
| **Thiết bị kiểm thử giao diện** | Điện thoại thông minh (`~375px`) và máy tính bảng (`~768px`) sẵn có. | **02 – 03 thiết bị** cá nhân. | Kiểm thử hiển thị Responsive (`WBS-6.5`, `WBS-7.2`). | Đủ bao phủ màn hình desktop, tablet và di động (iOS/Android). |
| **Cloud thử nghiệm (Colab / Kaggle / VPS)** | - **Chính:** **Google Colab Free Tier** (GPU T4, RAM `~12–15 GB`, VRAM `~15 GB`).<br>- **Dự phòng:** **Kaggle Notebooks Free Tier** (GPU T4 / P100).<br>- **VPS:** **Không thuê VPS thương mại 24/7** trong giai đoạn prototype (ngoài phạm vi Out-of-Scope).<br>- **Web Demo Hosting:** `https://factory-knowledge-ai-cj2gurs9hod.qoder.website/`. | Tối đa `20 giờ GPU/tháng` (thực dùng dự kiến `0–10 giờ/tháng`); `01` gói Web Demo miễn phí (`02` tháng). | Tính sẵn vector embedding cho 44 lỗi khi máy cá nhân chạy chậm; trình diễn bản demo web trực tuyến (`WBS-5.3`, `5.7`, `8.4`). | Chịu giới hạn thời lượng phiên, quota GPU và uptime nền tảng miễn phí (xem chi tiết Mục 7). |
| **Hệ quản trị cơ sở dữ liệu & Lưu trữ** | - **Lưu trữ chính thức:** **Kho tệp cấu trúc JSON & CSV cục bộ** (`ban-ghi-loi.schema.json` kiểm định 16 trường; `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv`; `bo_cau_hoi_dap_an_chuan_100_cau.json`).<br>- **Lưu trữ phiên bản:** **Git / GitHub Repository** (`nhom01-66httt2`).<br>- **DBMS quan hệ / NoSQL:** **Không triển khai** ở giai đoạn prototype. | Tổng dung lượng `< 17 MB` (Phân hệ 1 `< 5 MB`, Gold Set `< 2 MB`, Phân hệ 2 đối chứng `< 10 MB`). | Đọc/nạp trực tiếp vào bộ nhớ (`WBS-5.1`), kiểm tra tính toàn vẹn 16 trường Schema và truy vết lịch sử thay đổi. | Quy mô 44 bản ghi & 100 câu truy vấn rất nhỏ nên không cần PostgreSQL/MySQL/MongoDB; nếu mở rộng quy mô doanh nghiệp đa nhà máy sau này sẽ nâng cấp lên SQLite hoặc PostgreSQL. |

---

## 5. Nhóm 3: Phần Mềm, API Và Dữ Liệu

### 5.1. IDE, GitHub, thư viện và framework

| Nhóm công cụ | Tên công cụ / Thư viện / Framework | Phiên bản / Giấy phép | Mục đích sử dụng theo WBS | Chi phí |
| :--- | :--- | :--- | :--- | :---: |
| **IDE & Soạn thảo** | **Visual Studio Code** (kèm *Markdown Preview Mermaid Support*), **Draw.io**, **Microsoft Excel** | Miễn phí / Tài khoản học tập | Biên tập tài liệu Task 01–03, vẽ sơ đồ RBS/WBS/kiến trúc, đối soát CSV & KPI. | `0 VNĐ` |
| **Quản lý mã nguồn & dự án** | **Git**, **GitHub** (`hoakhanh1412/project-qldacnttt`), **GitHub Projects (Public)** | GitHub Free (Public) | Quản lý nhánh `nhom01-66httt2`, theo dõi `42/42` Issues WBS + `[CR-01]` `#36`, 3 Views (`Table`, `Board`, `Roadmap`). | `0 VNĐ` |
| **Ngôn ngữ & Môi trường** | **Python** (`venv`, `requirements.txt`) | `Python ≥ 3.10` (PSF License) | Chạy toàn bộ pipeline xử lý dữ liệu, truy xuất lai, Safety Gate và thực nghiệm KPI. | `0 VNĐ` |
| **Thư viện dữ liệu & kiểm định** | **`pandas`**, **`jsonschema`** | Open-source (BSD / MIT) | Đọc/ghi JSON/CSV và kiểm tra tự động `44/44` bản ghi theo Schema 16 trường (`WBS-3.4–3.6`, `5.1`). | `0 VNĐ` |
| **Thư viện truy xuất lai (AI/IR)** | **`rank-bm25`** (tìm kiếm từ khóa BM25 — **chính**), **`sentence-transformers`** (tìm kiếm ngữ nghĩa & reranking đa ngôn ngữ — **chính**) | Open-source (Apache 2.0) | Cài đặt `WBS-5.2` (BM25), `WBS-5.3` (Embedding), `WBS-5.4` (Hybrid Reranking) và đo `Recall@k`, `MRR`. | `0 VNĐ` |
| **Trình duyệt kiểm thử** | **Google Chrome** (DevTools — **chính**), **Microsoft Edge / Safari** (kiểm thử chéo) | Miễn phí | Kiểm thử chức năng và Responsive đa thiết bị (`WBS-6.5`, `7.2`). | `0 VNĐ` |

### 5.2. API bên thứ ba (hạn mức request/token, tốc độ gọi)

| Tên API / Dịch vụ | Vai trò trong dự án | Hạn mức request / token & Tốc độ gọi (tham chiếu Free Tier) | Ràng buộc bảo mật & Chi phí |
| :--- | :--- | :--- | :--- |
| **Pipeline nội bộ (Không dùng API ngoài)** | **Chế độ vận hành chính thức** (`WBS-5.1`–`5.7`) | Không giới hạn RPM/TPM/token; chạy cục bộ 100% trên CPU laptop với 44 bản ghi JSON đã duyệt. | Đảm bảo **100% NDA** & **Zero Hallucination** tại $T_1 = 0,85$. Chi phí: **`0 VNĐ`**. |
| **API LLM bên ngoài (Tùy chọn so sánh mở rộng)** | Chỉ dùng nếu thực nghiệm đối chiếu bổ sung tại `WBS-5.6` *(không bắt buộc cho luồng chính)* | - Dự trù hạn mức kiểm thử: **`< 500.000 token`** cho bộ test.<br>- Gói Free Tier (ví dụ Google Gemini API AI Studio) có giới hạn chặt **RPM** (số request/phút), **TPM** (số token/phút) và **RPD** (số request/ngày), dễ chạm lỗi `429 Too Many Requests` khi chạy hàng loạt 100 câu Gold Set liên tục. | **Nghiêm cấm** gửi dữ liệu nội bộ mật NDA lên API bên thứ ba. Free Tier: **`0 VNĐ`**; dự trù trần tùy chọn: **`200.000 VNĐ`** nếu vượt quota. |

### 5.3. Bộ dữ liệu (Dataset — dung lượng & giấy phép hợp pháp)

| Phân hệ / Tập dữ liệu | Tên tệp tham chiếu | Quy mô & Dung lượng | Nguồn gốc & Giấy phép hợp pháp | Trạng thái phạm vi |
| :--- | :--- | :--- | :--- | :---: |
| **Phân hệ 1** *(Cốt lõi)* | `ban-ghi-loi.schema.json` (16 trường), `kho_tri_thuc_day_chuyen_denso_44_loi.json`/`.csv` | **44 bản ghi lỗi** / `13` nhóm thiết bị (`100%` `da_duyet`), dung lượng **`< 5 MB`** | Tự tổng hợp & chuẩn hóa từ tài liệu kỹ thuật công khai **DENSO Robotics Knowledge Base** (ẩn danh thông tin phân xưởng nội bộ, hợp pháp học tập/NCKH). | **In-Scope** (`0 VNĐ`) |
| **Bộ kiểm chuẩn Gold Set** | `bo_cau_hoi_dap_an_chuan_100_cau.json`, `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv` | **100 câu hỏi** (`84` nghiệp vụ + `16` câu bẫy ngoài phạm vi), dung lượng **`< 2 MB`** | Nhóm tự biên soạn và gán nhãn đáp án chuẩn phục vụ thực nghiệm `WBS-7.1`–`7.6`. | **In-Scope** (`0 VNĐ`) |
| **Phân hệ 2** *(Đối chứng)* | Tập tài liệu đối chứng nghiên cứu | Dung lượng **`< 10 MB`** | Tài liệu mở dùng để đối chiếu độc lập, không nạp trực tiếp vào chỉ mục vận hành chính. | **Đối chứng** (`0 VNĐ`) |
| **Phân hệ 3** *(Aftermarket)* | `denso_parts.csv`, `denso_40_pdfs.zip`... | Lưu trữ tách biệt | Danh mục phụ tùng thương mại bán lẻ — **đã bác bỏ nạp vào kho tri thức** tại `CR-002` / Issue `[CR-01]` `#36`. | **Out-of-Scope** (`0 VNĐ`) |

---

## 6. Nhóm 4: Ngân Sách Và Dự Phòng (Quy Đổi Nhất Quán Sang VNĐ)

Toàn bộ khoản mục dưới đây được **quy đổi nhất quán 100% sang VNĐ** (đồng bộ với `02_bang_uoc_luong_pert_wbs.md` v2.0 và `05_du_toan_chi_phi_va_ha_tang.md` v1.1), tách bạch rõ giữa **Giá trị quy đổi giả định** *(thực hành lập dự toán CNTT)* và **Thực chi tiền mặt sinh viên (`Out-of-Pocket`)**:

| STT | Khoản mục ngân sách | Cơ sở tính toán (`Bottom-Up` từ PERT `294,65` giờ) | Dự toán quy đổi (VNĐ) | Thực chi sinh viên (VNĐ) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Nhân công quy đổi giả định** (`42/42` gói WBS) | - PM (`@hoakhanh1412`): `55,67h × 120.000 VNĐ/h = 6.680.400 VNĐ`<br>- BA (`@Anduc2608`): `49,32h × 100.000 VNĐ/h = 4.932.000 VNĐ`<br>- Dev/QA (`@Maiki3568` `60,17h` + `@thaibao138` `66,83h` + `@quangpho09` `62,66h`): `189,66h × 100.000 VNĐ/h = 18.966.000 VNĐ` | **`30.578.400`** | `0` *(Đồ án sinh viên)* |
| 2 | **Điện năng, Internet & khấu hao thiết bị** | `50.000 VNĐ/máy/tháng × 05 máy × 02 tháng` | `500.000` | `0` *(Sẵn có)* |
| 3 | **Cloud (`Colab Free`), Hosting (`qoder.website`), Dữ liệu & Phần mềm** | `100%` gói miễn phí / mã nguồn mở / tự tổng hợp hợp pháp | `0` | `0` |
| 4 | **Dự trù API LLM thử nghiệm (nếu phát sinh)** | Mặc định `0 VNĐ` (chạy cục bộ); trần dự trù `< 500.000 token` nếu test bổ sung | `200.000` | `0 – 200.000` |
| 5 | **In ấn báo cáo NCKH, đóng quyển & văn phòng phẩm bảo vệ** | `60.000 VNĐ/thành viên × 05 thành viên` | `300.000` | `300.000` |
| **A** | **Tổng chi phí cơ sở (`Base Cost = 1 + 2 + 3 + 4 + 5`)** | **Trước dự phòng (`294,65` giờ công PERT)** | **`31.578.400`** | **`500.000`** *(tối đa)* |
| **B** | **Khoản dự phòng ngân sách (`Contingency Reserve — 15% × A`)** | **Tách dòng riêng** (`15%` nằm trong chuẩn `10%–20%`; tương ứng **`44,20` giờ công** dự phòng). Chỉ sử dụng khi có phê duyệt của PM / CCB. | **`4.736.760`** | **`75.000`** |
| **C** | **TỔNG NGÂN SÁCH DỰ KIẾN (`BAC = A + B`)** | **Tổng kế hoạch = `338,85` giờ công (`< 360,00` giờ khả dụng)** | **`36.315.160`** | **`575.000`** *(~`115.000`/SV)* |

---

## 7. Quy Định Bắt Buộc Đối Với Tài Nguyên Miễn Phí (`0 VNĐ`)

Mọi tài nguyên giá **`0 VNĐ`** được liệt kê rõ **giới hạn hạn mức**, **rủi ro khi hết quota** và **phương án thay thế cụ thể** nếu hết quota hoặc gián đoạn dịch vụ:

| Tài nguyên miễn phí (`0 VNĐ`) | Giới hạn hạn mức & Rủi ro hết quota | Phương án thay thế cụ thể nếu hết quota / sự cố |
| :--- | :--- | :--- |
| **Google Colab Free Tier** *(GPU T4)* | Giới hạn thời lượng phiên tối đa (~`12` giờ), tự ngắt nếu không tương tác, giới hạn quota GPU theo ngày/tuần. | Chuyển sang **Kaggle Notebooks Free Tier** (`30` giờ GPU/tuần theo chính sách tài khoản); hoặc tính sẵn tệp vector embedding một lần và lưu cục bộ để chạy **100% trên CPU laptop**. |
| **API LLM Free Tier** *(tùy chọn so sánh)* | Giới hạn tốc độ gọi (`RPM`, `TPM`), giới hạn lượt gọi/ngày (`RPD`), nguy cơ lỗi `429` hoặc bị thu hồi quota miễn phí. | Ngắt phụ thuộc API bên ngoài; vận hành **100% cục bộ** bằng pipeline chính thức **`rank-bm25` + `sentence-transformers` + trích xuất bám nguồn JSON `da_duyet`** (vẫn giữ `0%` vi phạm an toàn tại $T_1 = 0,85$). |
| **Web Demo Hosting (`qoder.website`)** | Phụ thuộc uptime, băng thông và chính sách gói miễn phí của nền tảng hosting (có thể ngủ đông hoặc gián đoạn lúc bảo vệ). | Chuẩn bị sẵn bản chạy cục bộ **`localhost`** trên máy laptop cá nhân khi bảo vệ trực tiếp; hoặc triển khai dự phòng miễn phí lên **GitHub Pages** / **Streamlit Community Cloud**. |
| **GitHub Free (Repo Public & Projects)** | Gói miễn phí giới hạn dung lượng tệp đơn (`< 100 MB/file`), yêu cầu bật `Issues` trên kho Fork và đặt `Project` ở chế độ **Public** để giảng viên chấm. | Không commit tệp nén/mô hình nặng (đã cấu hình `.gitignore`, toàn bộ dữ liệu In-Scope `< 17 MB`); mọi tài nguyên lớn (nếu có) chia sẻ qua Google Drive/OneDrive và dẫn liên kết trong Markdown. |

---

## 8. Tổng Hợp Điểm Đã Chuẩn Hóa & Đối Chiếu Đủ 4 Yêu Cầu Của Slide RBS

### 8.1. Những điểm sai / thiếu ở các bản Task 03 cũ đã được chỉnh lại chuẩn trong tệp này

1. **Khắc phục triệt để số liệu cũ (`202`h / `220,33`h biên dưới / `O/P = M ± 20%`):** Cập nhật đồng bộ 100% theo **PERT v3.0** (`294,65` giờ công cơ sở — vùng chuẩn Loại B `280–550h`, `44,20` giờ dự phòng `15%`, tổng kế hoạch `338,85` giờ `< 360,00` giờ khả dụng; `BAC = 36.315.160 VNĐ`).
2. **Bổ sung đầy đủ username GitHub thật của cả 5/5 thành viên & 42/42 mã Issue thật:** Không còn bất kỳ placeholder `@<github-...>` hay `[#id]` nào (`@hoakhanh1412`, `@Anduc2608`, `@Maiki3568`, `@thaibao138`, `@quangpho09`; `#3`–`#46`).
3. **Bổ sung đầy đủ các tiểu mục bị thiếu trong slide RBS:**
   - Tách riêng mục **Hệ quản trị cơ sở dữ liệu và lưu trữ** (JSON/CSV + JSON Schema + Git/GitHub, giải trình rõ vì sao không cần DBMS nặng cho 44 lỗi).
   - Bổ sung rõ **hạn mức request/token và tốc độ gọi (`RPM`/`TPM`/`RPD`)** cho phần API.
   - Bổ sung **bảng riêng về quy định tài nguyên miễn phí `0 VNĐ`** kèm giới hạn hạn mức và phương án thay thế khi hết quota.
4. **Chốt rõ công cụ chính thay vì gộp chung chung:** Chốt `rank-bm25`, `sentence-transformers`, `pandas`, `jsonschema`, `Google Colab Free` (chính) và tách riêng phương án dự phòng (`Kaggle Free`, `localhost`, `GitHub Pages`).

### 8.2. Bảng tự kiểm tra đối chiếu 4 yêu cầu trên slide RBS

| Nhóm RBS (theo slide) | Tiểu mục bắt buộc trên slide | Trạng thái trong tệp này | Vị trí đối chiếu |
| :--- | :--- | :---: | :--- |
| **1. Nhân lực** | Vai trò (`PM`, `BA`, `Dev`, `QA`) & kỹ năng (`1–5`); Quỹ giờ rảnh/tuần (trừ học, thi); `Focus Factor: 0,70–0,80` | **Đạt** | **Mục 3.1 & Mục 3.2** |
| **2. Hạ tầng và Thiết bị** | Máy cá nhân (`CPU`, `RAM`, `GPU/VRAM`); Cloud (`Colab`, `Kaggle`, `VPS`); Hệ quản trị CSDL & lưu trữ | **Đạt** | **Mục 4** |
| **3. Phần mềm, API và Dữ liệu** | IDE, GitHub, thư viện, framework; API (`request`/`token`, tốc độ gọi); Dataset (dung lượng, giấy phép hợp pháp) | **Đạt** | **Mục 5.1, 5.2 & 5.3** |
| **4. Ngân sách và Dự phòng** | Chi phí Cloud, API, dữ liệu, hosting; Quy đổi nhất quán **VNĐ**; Khoản dự phòng **Contingency** | **Đạt** | **Mục 6** |
| **Quy định tài nguyên miễn phí** | Tài nguyên `0 VNĐ` ghi rõ giới hạn hạn mức & phương án thay thế nếu hết quota | **Đạt** | **Mục 7** |
