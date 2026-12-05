# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom01-66httt2` 
- **Tên lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Tên đề tài / dự án:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Giảng viên hướng dẫn:** TS.Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | [Phạm Thị Khánh Hòa] | [2451160778] | [66HTTT2] | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ và điều phối nhóm | 100% | 2451160778@e.tlu.edu.vn|
| 2 | [Nguyễn Thắng Đức An] | [2451160740] | [66HTTT2] | Thành viên (BA) | Phân tích yêu cầu, quản lý phạm vi, xây dựng tài liệu đặc tả | 100% | 2451160740@e.tlu.edu.vn|
| 3 | [Tạ Minh Hiếu] | [2451160776] | [66HTTT2] | Thành viên (Dev/QA) | Ước lượng chi phí, quản lý rủi ro, kiểm thử và xây dựng demo | 100% | 2451160776@e.tlu.edu.vn|
| 4 | [Nguyễn Hữu Thái Bảo] | [2251172248] | [66HTTT2] | Thành viên (Dev/QA) | Ước lượng chi phí, quản lý rủi ro, kiểm thử và xây dựng demo | 100% | 2251172248@e.tlu.edu.vn|
| 5 | [Nguyễn Quang Phố] | [2251172448] | [66HTTT2] | Thành viên (Dev/QA) | Ước lượng chi phí, quản lý rủi ro, kiểm thử và xây dựng demo | 100% | 2251172448@e.tlu.edu.vn |
---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án, tài liệu Nhiệm vụ 01 và mã nguồn (nếu có) được đặt trọn vẹn trong thư mục nhóm `nhom01-66httt2/`:

```text
nhom01-66httt2/
├── danhsachnhom.md                                      # Thông tin nhóm và bảng phân công nhiệm vụ
├── projects/                                            # Ngăn chứa các dự án thực hành của học phần
│   └── 01-nckh/                                         # Dự án 01: Đề tài NCKH DENSO Việt Nam
│       └── 01-pham-vi-du-an/                            # Hồ sơ nộp Nhiệm vụ 01 (Task 01)
│           ├── 01_tong_quan_va_muc_tieu.md              # Tổng quan, bài toán thực tiễn & mục tiêu SMART
│           ├── 02_tuyen_bo_pham_vi.md                   # Tuyên bố phạm vi (In-Scope / Out-of-Scope)
│           ├── 03_wbs_phan_ra_cong_viec.md              # Cây WBS >= 3 cấp & Từ điển WBS
│           ├── 04_raci_va_kiem_soat_pham_vi.md          # Ma trận trách nhiệm RACI ánh xạ các gói WBS
│           ├── 05_kiem_soat_thay_doi_pham_vi.md         # Quy trình kiểm soát thay đổi phạm vi & Change Log
│           └── tai_lieu_nckh_goc/                       # Tài liệu tổng hợp dữ liệu NCKH đầu vào
│               └── Tong_hop_NCKH_DENSO.md               # Hồ sơ dữ liệu 44 lỗi, Gold Set 100 câu & KPIs
├── docs/                                                # (Mở rộng giai đoạn sau) Charter, Gantt, Risk Register
└── src/                                                 # (Mở rộng giai đoạn sau) Mã nguồn pipeline & demo web
```

### Danh mục sản phẩm bàn giao Nhiệm vụ 01 (Task 01 Deliverables)

| STT | Tên tệp bàn giao | Nội dung tóm tắt | Thành viên phụ trách |
| :-: | :--- | :--- | :--- |
| 1 | `danhsachnhom.md` | Cập nhật thông tin đề tài, danh sách 5 thành viên chính thức, cấu trúc thư mục và môi trường công cụ | Tạ Minh Hiếu |
| 2 | `01_tong_quan_va_muc_tieu.md` | Tên đề tài, bối cảnh nhà máy DENSO, mục tiêu SMART, sản phẩm cốt lõi và Stakeholders | Phạm Thị Khánh Hòa |
| 3 | `02_tuyen_bo_pham_vi.md` | Sản phẩm bàn giao, tiêu chí nghiệm thu, phân định In-Scope / Out-of-Scope, giả định và ràng buộc | Nguyễn Thắng Đức An |
| 4 | `03_wbs_phan_ra_cong_viec.md` | Sơ đồ WBS tối thiểu 3 cấp và Từ điển WBS cho từng gói công việc | Nguyễn Hữu Thái Bảo |
| 5 | `04_raci_va_kiem_soat_pham_vi.md` | Ma trận RACI gán trách nhiệm từng thành viên theo mã WBS và phối hợp kiểm soát phạm vi | Nguyễn Quang Phố |
| 6 | `05_kiem_soat_thay_doi_pham_vi.md` | Quy trình 6 bước quản lý Change Request, CCB, 5 ranh giới đỏ, biểu mẫu CR và Change Log | Tạ Minh Hiếu |
| 7 | `tai_lieu_nckh_goc/Tong_hop_NCKH_DENSO.md` | Tài liệu NCKH đầu vào: bản đồ 3 phân hệ, Schema 16 trường, 44 lỗi, 100 câu Gold Set và 6 KPIs | Tạ Minh Hiếu |

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- **Công cụ quản lý dự án & tài liệu:** Git & GitHub (làm việc trên kho Fork của nhóm, nhánh `nhom01-66httt2`), Visual Studio Code (cài tiện ích xem trước Markdown & Mermaid Diagram), Microsoft Excel (đọc/đối soát bảng `.csv`, KPI, Change Log), Draw.io / Mermaid (vẽ sơ đồ WBS và luồng quy trình), Trello / GitHub Projects (theo dõi tiến độ và Change Request).
- **Hệ điều hành:** Windows 10/11 (64-bit), Ubuntu 22.04 LTS hoặc macOS.
- **Nền tảng thực thi & xử lý dữ liệu:** Python >= 3.10 (chuẩn hóa JSON Schema 16 trường, thực nghiệm truy xuất lai Hybrid Retrieval BM25/TF-IDF + Semantic Reranking & Cổng an toàn $T_1 = 0,85$); trình duyệt web hiện đại (Chrome / Microsoft Edge / Safari) để truy cập giao diện web đề tài trên máy tính, điện thoại hoặc máy tính bảng tại nhà máy.
- **Dữ liệu & định dạng lưu trữ:** JSON (`kho_tri_thuc_day_chuyen_denso_44_loi.json`, `bo_cau_hoi_dap_an_chuan_100_cau.json`), JSON Schema (`ban-ghi-loi.schema.json`), CSV (`kho_tri_thuc_day_chuyen_denso_44_loi.csv`, `bang_danh_gia_hieu_nang_truy_xuat_100_cau.csv`) và tài liệu Markdown (`.md`).

### 4.2. Các bước cài đặt và khởi chạy
1. **Bước 1 — Đồng bộ kho mã nguồn nhóm:**
   Clone kho Fork của nhóm (`https://github.com/hoakhanh1412/project-qldacnttt.git`) và chuyển sang đúng nhánh nhóm:
   ```powershell
   git clone https://github.com/hoakhanh1412/project-qldacnttt.git
   cd project-qldacnttt
   git checkout nhom01-66httt2
   git pull origin nhom01-66httt2
   ```
2. **Bước 2 — Đọc hồ sơ phạm vi dự án:**
   Mở thư mục `nhom01-66httt2/projects/01-nckh/01-pham-vi-du-an/` trong Visual Studio Code (khuyến nghị cài extension *Markdown Preview Mermaid Support*) hoặc xem trực tiếp trên GitHub để hiển thị đầy đủ bảng biểu và sơ đồ Mermaid.
3. **Bước 3 — Truy cập demo & môi trường thực nghiệm (khi tích hợp mã nguồn ở giai đoạn sau):**
   - Truy cập giao diện web giới thiệu và mô phỏng đề tài tại: https://factory-knowledge-ai-cj2gurs9hod.qoder.website/
- Đối với giai đoạn chạy pipeline/demo cục bộ bằng Python: khởi tạo môi trường ảo (`python -m venv .venv`), kích hoạt môi trường, cài đặt gói phụ thuộc (`pip install -r requirements.txt`) và chạy kịch bản đánh giá truy xuất / giao diện web tương ứng.
