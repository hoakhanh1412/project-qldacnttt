# 02. MẠNG CÔNG VIỆC VÀ ĐƯỜNG GĂNG CPM

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm:** `nhom01-66httt2` — **GVHD:** TS. Đỗ Oanh Cường
- **Dự án:** `01-nckh` — Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (DENSO Việt Nam)
- **Người thực hiện:** Nguyễn Hữu Thái Bảo (`@thaibao138`)
- **Phạm vi:** 42/42 gói WBS Cấp 3 In-Scope, Issues `#3`–`#44`, kế thừa trực tiếp Duration và Predecessors từ file `01_quan_he_phu_thuoc_va_thoi_luong.md`.
- **Phiên bản:** 1.0 — ngày 21/12/2026.

---

## 1. Mục tiêu và dữ liệu đầu vào

Task04 sử dụng mạng PDM để mô tả quan hệ phụ thuộc giữa các công việc và phương pháp Critical Path Method (CPM) để xác định thời điểm sớm nhất, muộn nhất, độ dự trữ và đường găng.

| Thông số | Giá trị |
|---|---:|
| Ngày bắt đầu kế hoạch | 02/11/2026 |
| Ngày kết thúc kế hoạch | 27/12/2026 |
| Thời lượng kế hoạch | 56 ngày lịch |
| Số gói WBS cấp 3 | 42 |
| Quỹ khả dụng mỗi thành viên | 9 giờ/tuần |
| Quỹ khả dụng toàn nhóm | 360 giờ trong 8 tuần |
| Quy ước thời gian | Ngày lịch, mốc bắt đầu tại thời điểm 0 |

**Nguồn dữ liệu:** Duration D, Predecessors, loại quan hệ FS/SS/FF và Lead/Lag được giữ nguyên theo file 01 của An. Không thêm hoặc xóa gói WBS, không đưa hạng mục Out-of-Scope vào mạng.

### Quy ước tính

- **FS (Finish-to-Start):** công việc sau chỉ bắt đầu khi công việc trước kết thúc.
- **SS (Start-to-Start):** công việc sau bắt đầu sau khi công việc trước bắt đầu một khoảng Lag.
- **FF (Finish-to-Finish):** công việc sau phải kết thúc sau khi công việc trước kết thúc một khoảng Lag.
- Ngày tính là ngày lịch; thời điểm bắt đầu dự án là `t = 0`. Với một công việc có `ES = 0`, `EF = 3`, công việc kéo dài 3 ngày lịch kể từ mốc bắt đầu.

## 2. Phương pháp tính CPM

Ký hiệu:
- `D`: Duration của công việc.
- `ES`, `EF`: thời điểm bắt đầu/kết thúc sớm nhất.
- `LS`, `LF`: thời điểm bắt đầu/kết thúc muộn nhất mà không làm lùi ngày hoàn thành dự án.
- `TF`: Total Float — độ dự trữ toàn phần.
- `FF`: Free Float — độ dự trữ tự do.

### 2.1. Forward Pass — tính chiều thuận

Với mỗi công việc `j`, lấy ràng buộc lớn nhất từ các công việc tiền nhiệm `i`:

- FS: `ES_j ≥ ES_i + D_i + Lag`.
- SS: `ES_j ≥ ES_i + Lag`.
- FF: `ES_j ≥ ES_i + D_i + Lag − D_j`.

Do đó `ES_j` bằng giá trị lớn nhất trong các ràng buộc tiền nhiệm; `EF_j = ES_j + D_j`.

### 2.2. Backward Pass — tính chiều ngược

Lấy mốc hoàn thành dự án tại `EF` của công việc tổng kết `WBS-1.4`. Tính ngược từ công việc cuối về đầu, bảo đảm mọi quan hệ phụ thuộc không bị vi phạm:

- FS: `LS_i ≤ LS_j − D_i − Lag`.
- SS: `LS_i ≤ LS_j − Lag`.
- FF: `LS_i ≤ LS_j − D_i − Lag + D_j`.

Sau đó:
- `LF = LS + D`.
- `TF = LS − ES = LF − EF`.
- `FF_i` là mức dịch chuyển lớn nhất của công việc `i` mà không làm thay đổi ES của bất kỳ công việc kế tiếp nào. Với quan hệ tổng quát, tính bằng giá trị nhỏ nhất của phần dư giữa ES của công việc kế tiếp và ràng buộc cạnh tương ứng.

**Quy ước với WBS-1.3:** đây là công việc giám sát song hành, có Duration 56 ngày và không phải tiền nhiệm của công việc bàn giao. Để tính Float thống nhất theo mốc kết thúc dự án, nhánh giám sát được xem là nhánh kết thúc độc lập có hạn hoàn thành tại mốc dự án. Nó không được đưa vào chuỗi đường găng bàn giao.

## 3. Bảng tính CPM cho 42 gói WBS

Đơn vị của Duration, ES, EF, LS, LF, TF và FF là **ngày lịch**. Giá trị ES/EF/LS/LF được tính từ mốc `t = 0`.

| Mã WBS | D | Predecessors | ES | EF | LS | LF | TF | FF | Critical? |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| WBS-1.1 | 3 | — | 0 | 3 | 0 | 3 | 0 | 0 | Có |
| WBS-1.2 | 5 | WBS-1.1 (FS) | 3 | 8 | 38 | 43 | 35 | 0 | Không |
| WBS-1.3 | 56 | WBS-1.2 (SS, lag 3d) | 6 | 62 | 41 | 97 | 35 | 35 | Không |
| WBS-1.4 | 3 | WBS-8.5 (FS) | 94 | 97 | 94 | 97 | 0 | 0 | Có |
| WBS-2.1 | 5 | WBS-1.1 (FS) | 3 | 8 | 3 | 8 | 0 | 0 | Có |
| WBS-2.2 | 3 | WBS-2.1 (FS) | 8 | 11 | 8 | 11 | 0 | 0 | Có |
| WBS-2.3 | 5 | WBS-2.2 (FS) | 11 | 16 | 11 | 16 | 0 | 0 | Có |
| WBS-2.4 | 3 | WBS-2.2 (SS, lag 2d) | 10 | 13 | 18 | 21 | 8 | 3 | Không |
| WBS-2.5 | 5 | WBS-2.3 (FS), WBS-2.4 (FF) | 16 | 21 | 16 | 21 | 0 | 0 | Có |
| WBS-3.1 | 5 | WBS-2.5 (FS) | 21 | 26 | 21 | 26 | 0 | 0 | Có |
| WBS-3.2 | 5 | WBS-3.1 (FS) | 26 | 31 | 26 | 31 | 0 | 0 | Có |
| WBS-3.3 | 3 | WBS-3.2 (FS) | 31 | 34 | 31 | 34 | 0 | 0 | Có |
| WBS-3.4 | 3 | WBS-2.5 (FS) | 21 | 24 | 31 | 34 | 10 | 0 | Không |
| WBS-3.5 | 6 | WBS-3.3 (FS), WBS-3.4 (FS) | 34 | 40 | 34 | 40 | 0 | 0 | Có |
| WBS-3.6 | 3 | WBS-3.5 (FS) | 40 | 43 | 40 | 43 | 0 | 0 | Có |
| WBS-4.1 | 5 | WBS-2.3 (FS), WBS-2.4 (FS) | 16 | 21 | 40 | 45 | 24 | 0 | Không |
| WBS-4.2 | 5 | WBS-3.4 (FS), WBS-4.1 (SS, lag 1d) | 24 | 29 | 41 | 46 | 17 | 17 | Không |
| WBS-4.3 | 3 | WBS-4.1 (FS) | 21 | 24 | 58 | 61 | 37 | 0 | Không |
| WBS-4.4 | 5 | WBS-4.1 (FS), WBS-3.6 (SS, lag 1d) | 41 | 46 | 49 | 54 | 8 | 8 | Không |
| WBS-5.1 | 3 | WBS-3.6 (FS), WBS-3.4 (FS) | 43 | 46 | 43 | 46 | 0 | 0 | Có |
| WBS-5.2 | 4 | WBS-5.1 (FS), WBS-4.2 (FS) | 46 | 50 | 47 | 51 | 1 | 1 | Không |
| WBS-5.3 | 5 | WBS-5.1 (FS), WBS-4.2 (FS) | 46 | 51 | 46 | 51 | 0 | 0 | Có |
| WBS-5.4 | 3 | WBS-5.2 (FS), WBS-5.3 (FS) | 51 | 54 | 51 | 54 | 0 | 0 | Có |
| WBS-5.5 | 5 | WBS-4.4 (FS), WBS-5.4 (FS) | 54 | 59 | 54 | 59 | 0 | 0 | Có |
| WBS-5.6 | 3 | WBS-5.5 (FS) | 59 | 62 | 59 | 62 | 0 | 0 | Có |
| WBS-5.7 | 5 | WBS-5.6 (FS) | 62 | 67 | 62 | 67 | 0 | 0 | Có |
| WBS-6.1 | 3 | WBS-4.3 (FS) | 24 | 27 | 61 | 64 | 37 | 0 | Không |
| WBS-6.2 | 3 | WBS-6.1 (FS) | 27 | 30 | 64 | 67 | 37 | 37 | Không |
| WBS-6.3 | 3 | WBS-5.7 (FS), WBS-6.2 (FS) | 67 | 70 | 67 | 70 | 0 | 0 | Có |
| WBS-6.4 | 3 | WBS-5.5 (FS), WBS-6.3 (SS, lag 1d) | 68 | 71 | 68 | 71 | 0 | 0 | Có |
| WBS-6.5 | 3 | WBS-6.3 (FS), WBS-6.4 (FS) | 71 | 74 | 71 | 74 | 0 | 0 | Có |
| WBS-7.1 | 5 | WBS-3.6 (FS) | 43 | 48 | 72 | 77 | 29 | 29 | Không |
| WBS-7.2 | 3 | WBS-5.7 (FS), WBS-6.5 (FS) | 74 | 77 | 74 | 77 | 0 | 0 | Có |
| WBS-7.3 | 2 | WBS-7.1 (FS), WBS-7.2 (FS) | 77 | 79 | 78 | 80 | 1 | 1 | Không |
| WBS-7.4 | 2 | WBS-7.1 (FS), WBS-7.2 (FS) | 77 | 79 | 78 | 80 | 1 | 1 | Không |
| WBS-7.5 | 3 | WBS-7.1 (FS), WBS-7.2 (FS) | 77 | 80 | 77 | 80 | 0 | 0 | Có |
| WBS-7.6 | 3 | WBS-7.3 (FS), WBS-7.4 (FS), WBS-7.5 (FS) | 80 | 83 | 80 | 83 | 0 | 0 | Có |
| WBS-8.1 | 3 | WBS-7.6 (FS) | 83 | 86 | 83 | 86 | 0 | 0 | Có |
| WBS-8.2 | 3 | WBS-7.6 (FS) | 83 | 86 | 83 | 86 | 0 | 0 | Có |
| WBS-8.3 | 5 | WBS-8.1 (FS), WBS-8.2 (FS) | 86 | 91 | 86 | 91 | 0 | 0 | Có |
| WBS-8.4 | 4 | WBS-8.1 (FS) | 86 | 90 | 87 | 91 | 1 | 1 | Không |
| WBS-8.5 | 3 | WBS-8.2 (FS), WBS-8.3 (FS), WBS-8.4 (FS) | 91 | 94 | 91 | 94 | 0 | 0 | Có |

### 3.1. Kiểm tra kết quả

- Đã tính đủ **42/42** gói WBS có trong nguồn.
- Mỗi công việc có ES không âm và `EF = ES + D`.
- Với mọi cạnh phụ thuộc, thời điểm sớm của công việc kế tiếp thỏa mãn ràng buộc FS/SS/FF tương ứng.
- Backward Pass được tính ngược từ mốc hoàn thành `WBS-1.4`.
- Kết quả kiểm tra: **FF ≤ TF đối với toàn bộ 42 gói**.
- Các công việc có `TF = 0` được đánh dấu Critical; công việc có `TF > 0` có thể dịch chuyển trong phạm vi Float mà không làm lùi mốc hoàn thành mạng.

## 4. Sơ đồ mạng PDM (Mermaid)

Sơ đồ dưới đây thể hiện đầy đủ 42 nút và các quan hệ phụ thuộc được ghi trong file 01. Cạnh có nhãn thể hiện loại quan hệ; `+1d`, `+2d`, `+3d` là Lag. Các nút màu đỏ là nút có `TF = 0`.

```mermaid
flowchart LR
  WBS-1_1["WBS-1.1<br/>Khởi động đề tài (3d)"]
  WBS-1_2["WBS-1.2<br/>Lập kế hoạch (5d)"]
  WBS-1_3["WBS-1.3<br/>Theo dõi và kiểm soát (56d)"]
  WBS-1_4["WBS-1.4<br/>Tổng kết (3d)"]
  WBS-2_1["WBS-2.1<br/>Khảo sát bài toán (5d)"]
  WBS-2_2["WBS-2.2<br/>Xác định người dùng (3d)"]
  WBS-2_3["WBS-2.3<br/>Phân tích yêu cầu chức năng (5d)"]
  WBS-2_4["WBS-2.4<br/>Phân tích yêu cầu phi chức năng (3d)"]
  WBS-2_5["WBS-2.5<br/>Xác định phạm vi dữ liệu (5d)"]
  WBS-3_1["WBS-3.1<br/>Thu thập tài liệu nguồn (5d)"]
  WBS-3_2["WBS-3.2<br/>Trích xuất thông tin sự cố (5d)"]
  WBS-3_3["WBS-3.3<br/>Làm sạch dữ liệu (3d)"]
  WBS-3_4["WBS-3.4<br/>Thiết kế cấu trúc dữ liệu (3d)"]
  WBS-3_5["WBS-3.5<br/>Chuẩn hóa 44 sự cố (6d)"]
  WBS-3_6["WBS-3.6<br/>Kiểm tra và duyệt dữ liệu (3d)"]
  WBS-4_1["WBS-4.1<br/>Thiết kế kiến trúc tổng thể (5d)"]
  WBS-4_2["WBS-4.2<br/>Thiết kế quy trình truy xuất (5d)"]
  WBS-4_3["WBS-4.3<br/>Thiết kế giao diện (3d)"]
  WBS-4_4["WBS-4.4<br/>Thiết kế cơ chế kiểm soát (5d)"]
  WBS-5_1["WBS-5.1<br/>Xây dựng chức năng nạp dữ liệu (3d)"]
  WBS-5_2["WBS-5.2<br/>Xây dựng tìm kiếm từ khóa (4d)"]
  WBS-5_3["WBS-5.3<br/>Xây dựng tìm kiếm ngữ nghĩa (5d)"]
  WBS-5_4["WBS-5.4<br/>Kết hợp và xếp hạng kết quả (3d)"]
  WBS-5_5["WBS-5.5<br/>Xây dựng Safety Gate (5d)"]
  WBS-5_6["WBS-5.6<br/>Xây dựng chức năng trả lời (3d)"]
  WBS-5_7["WBS-5.7<br/>Tích hợp các thành phần (5d)"]
  WBS-6_1["WBS-6.1<br/>Thiết kế trang chính (3d)"]
  WBS-6_2["WBS-6.2<br/>Xây dựng ô nhập câu hỏi (3d)"]
  WBS-6_3["WBS-6.3<br/>Hiển thị kết quả (3d)"]
  WBS-6_4["WBS-6.4<br/>Hiển thị cảnh báo (3d)"]
  WBS-6_5["WBS-6.5<br/>Tối ưu hiển thị đa thiết bị (3d)"]
  WBS-7_1["WBS-7.1<br/>Xây dựng Gold Set (5d)"]
  WBS-7_2["WBS-7.2<br/>Kiểm thử chức năng (3d)"]
  WBS-7_3["WBS-7.3<br/>Đo lường Recall@k (2d)"]
  WBS-7_4["WBS-7.4<br/>Đo lường MRR (2d)"]
  WBS-7_5["WBS-7.5<br/>Kiểm thử Safety Gate (3d)"]
  WBS-7_6["WBS-7.6<br/>Phân tích kết quả (3d)"]
  WBS-8_1["WBS-8.1<br/>Sửa lỗi và tối ưu (3d)"]
  WBS-8_2["WBS-8.2<br/>Hoàn thiện tài liệu kỹ thuật (3d)"]
  WBS-8_3["WBS-8.3<br/>Viết báo cáo nghiên cứu (5d)"]
  WBS-8_4["WBS-8.4<br/>Chuẩn bị bảo vệ (4d)"]
  WBS-8_5["WBS-8.5<br/>Bàn giao sản phẩm (3d)"]
  WBS-1_1 |FS| WBS-1_2
  WBS-1_2 |SS+3d| WBS-1_3
  WBS-8_5 |FS| WBS-1_4
  WBS-1_1 |FS| WBS-2_1
  WBS-2_1 |FS| WBS-2_2
  WBS-2_2 |FS| WBS-2_3
  WBS-2_2 |SS+2d| WBS-2_4
  WBS-2_3 |FS| WBS-2_5
  WBS-2_4 |FF| WBS-2_5
  WBS-2_5 |FS| WBS-3_1
  WBS-3_1 |FS| WBS-3_2
  WBS-3_2 |FS| WBS-3_3
  WBS-2_5 |FS| WBS-3_4
  WBS-3_3 |FS| WBS-3_5
  WBS-3_4 |FS| WBS-3_5
  WBS-3_5 |FS| WBS-3_6
  WBS-2_3 |FS| WBS-4_1
  WBS-2_4 |FS| WBS-4_1
  WBS-3_4 |FS| WBS-4_2
  WBS-4_1 |SS+1d| WBS-4_2
  WBS-4_1 |FS| WBS-4_3
  WBS-4_1 |FS| WBS-4_4
  WBS-3_6 |SS+1d| WBS-4_4
  WBS-3_6 |FS| WBS-5_1
  WBS-3_4 |FS| WBS-5_1
  WBS-5_1 |FS| WBS-5_2
  WBS-4_2 |FS| WBS-5_2
  WBS-5_1 |FS| WBS-5_3
  WBS-4_2 |FS| WBS-5_3
  WBS-5_2 |FS| WBS-5_4
  WBS-5_3 |FS| WBS-5_4
  WBS-4_4 |FS| WBS-5_5
  WBS-5_4 |FS| WBS-5_5
  WBS-5_5 |FS| WBS-5_6
  WBS-5_6 |FS| WBS-5_7
  WBS-4_3 |FS| WBS-6_1
  WBS-6_1 |FS| WBS-6_2
  WBS-5_7 |FS| WBS-6_3
  WBS-6_2 |FS| WBS-6_3
  WBS-5_5 |FS| WBS-6_4
  WBS-6_3 |SS+1d| WBS-6_4
  WBS-6_3 |FS| WBS-6_5
  WBS-6_4 |FS| WBS-6_5
  WBS-3_6 |FS| WBS-7_1
  WBS-5_7 |FS| WBS-7_2
  WBS-6_5 |FS| WBS-7_2
  WBS-7_1 |FS| WBS-7_3
  WBS-7_2 |FS| WBS-7_3
  WBS-7_1 |FS| WBS-7_4
  WBS-7_2 |FS| WBS-7_4
  WBS-7_1 |FS| WBS-7_5
  WBS-7_2 |FS| WBS-7_5
  WBS-7_3 |FS| WBS-7_6
  WBS-7_4 |FS| WBS-7_6
  WBS-7_5 |FS| WBS-7_6
  WBS-7_6 |FS| WBS-8_1
  WBS-7_6 |FS| WBS-8_2
  WBS-8_1 |FS| WBS-8_3
  WBS-8_2 |FS| WBS-8_3
  WBS-8_1 |FS| WBS-8_4
  WBS-8_2 |FS| WBS-8_5
  WBS-8_3 |FS| WBS-8_5
  WBS-8_4 |FS| WBS-8_5
  classDef critical fill:#ffe0e0,stroke:#c62828,stroke-width:2px,color:#111;
  class WBS-1_1,WBS-1_4,WBS-2_1,WBS-2_2,WBS-2_3,WBS-2_5,WBS-3_1,WBS-3_2,WBS-3_3,WBS-3_5,WBS-3_6,WBS-5_1,WBS-5_3,WBS-5_4,WBS-5_5,WBS-5_6,WBS-5_7,WBS-6_3,WBS-6_4,WBS-6_5,WBS-7_2,WBS-7_5,WBS-7_6,WBS-8_1,WBS-8_2,WBS-8_3,WBS-8_5 critical;
```

## 5. Kết quả đường găng CPM

### 5.1. Kết quả tổng thời lượng

- **Thời lượng đường găng/mạng bàn giao:** **97 ngày lịch**.
- **Thời điểm kết thúc sớm nhất:** `t = 97`, tương ứng ngày **07/02/2027** nếu lấy 02/11/2026 làm mốc `t = 0`.
- **Mốc kết thúc kế hoạch:** 27/12/2026 (56 ngày lịch).
- **Chênh lệch:** mạng phụ thuộc hiện tại kết thúc muộn hơn mốc 27/12/2026 **42 ngày lịch** (từ 27/12/2026 đến 07/02/2027). Kế hoạch ghi 56 ngày lịch theo cách tính bao gồm cả ngày đầu và ngày cuối; trong CPM, mốc 27/12 tương ứng `t = 55` khi ngày bắt đầu là `t = 0`.

### 5.2. Các nút găng

Các nút có `TF = 0`:
`WBS-1.1`, `WBS-1.4`, `WBS-2.1`, `WBS-2.2`, `WBS-2.3`, `WBS-2.5`, `WBS-3.1`, `WBS-3.2`, `WBS-3.3`, `WBS-3.5`, `WBS-3.6`, `WBS-5.1`, `WBS-5.3`, `WBS-5.4`, `WBS-5.5`, `WBS-5.6`, `WBS-5.7`, `WBS-6.3`, `WBS-6.4`, `WBS-6.5`, `WBS-7.2`, `WBS-7.5`, `WBS-7.6`, `WBS-8.1`, `WBS-8.2`, `WBS-8.3`, `WBS-8.5`.

Đây là **mạng đường găng có nhánh hội tụ**, không phải một chuỗi đơn duy nhất. Các cạnh ràng buộc đang quyết định thời điểm hoàn thành gồm:

- `WBS-8.5` → `WBS-1.4` (FS)
- `WBS-1.1` → `WBS-2.1` (FS)
- `WBS-2.1` → `WBS-2.2` (FS)
- `WBS-2.2` → `WBS-2.3` (FS)
- `WBS-2.3` → `WBS-2.5` (FS)
- `WBS-2.5` → `WBS-3.1` (FS)
- `WBS-3.1` → `WBS-3.2` (FS)
- `WBS-3.2` → `WBS-3.3` (FS)
- `WBS-3.3` → `WBS-3.5` (FS)
- `WBS-3.5` → `WBS-3.6` (FS)
- `WBS-3.6` → `WBS-5.1` (FS)
- `WBS-5.1` → `WBS-5.3` (FS)
- `WBS-5.3` → `WBS-5.4` (FS)
- `WBS-5.4` → `WBS-5.5` (FS)
- `WBS-5.5` → `WBS-5.6` (FS)
- `WBS-5.6` → `WBS-5.7` (FS)
- `WBS-5.7` → `WBS-6.3` (FS)
- `WBS-6.3` → `WBS-6.4` (SS, Lag +1 ngày)
- `WBS-6.4` → `WBS-6.5` (FS)
- `WBS-6.5` → `WBS-7.2` (FS)
- `WBS-7.2` → `WBS-7.5` (FS)
- `WBS-7.5` → `WBS-7.6` (FS)
- `WBS-7.6` → `WBS-8.1` (FS)
- `WBS-7.6` → `WBS-8.2` (FS)
- `WBS-8.1` → `WBS-8.3` (FS)
- `WBS-8.2` → `WBS-8.3` (FS)
- `WBS-8.3` → `WBS-8.5` (FS)

Những gói WBS có Float dương, ví dụ thiết kế giao diện `WBS-4.3`, thiết kế trang chính `WBS-6.1`, ô nhập câu hỏi `WBS-6.2` và Gold Set `WBS-7.1`, có thể được cân nhắc điều phối nguồn lực trong giới hạn TF/FF của bảng CPM. Không được tự ý thay đổi phạm vi hoặc quan hệ kỹ thuật chỉ để làm đẹp kết quả.

## 6. Đánh giá khả năng đáp ứng mốc 27/12/2026

Theo CPM hiện tại, mốc kết thúc sớm nhất là 07/02/2027, muộn hơn mốc kế hoạch. Vì vậy:

1. **Baseline hiện tại không đáp ứng mốc 27/12/2026.**
2. Các công việc có `TF = 0` cần được ưu tiên theo dõi hằng ngày/tuần; chậm một ngày ở nút găng có thể làm chậm ngày bàn giao.
3. Ở Chặng 3, nhóm cần lập phương án rút ngắn tiến độ (*schedule compression*), tập trung vào các gói găng có thể tăng nhân lực, chia nhỏ công việc hoặc thực hiện song song mà không vi phạm đầu vào kỹ thuật.
4. Trước khi rút ngắn, phải rà soát tính đúng đắn của Duration và các quan hệ SS/FF. Đặc biệt, các quan hệ có Lag và các nhánh song hành cần được xác nhận với người lập file 01.
5. Resource Leveling phải kiểm tra giới hạn 9 giờ khả dụng/tuần/người. Tổng effort không thể được xem là thời lượng dự án; nhiều công việc có thể chạy song song nhưng còn phụ thuộc nguồn lực cùng một thành viên.

## 7. Phân tích PERT–CPM và xác suất hoàn thành

### 7.1. Công thức PERT

Nếu có ba ước lượng cho từng công việc:
- `O`: thời lượng lạc quan.
- `M`: thời lượng có khả năng nhất.
- `P`: thời lượng bi quan.

Thời lượng kỳ vọng và phương sai:
- `TE = (O + 4M + P) / 6`.
- `σ_i = (P − O) / 6`.
- `Var_i = σ_i²`.

Với đường găng xác định:
- `D_CP = Σ TE_i`.
- `σ_CP = √(Σ σ_i²)`.
- `Z = (T_target − D_CP) / σ_CP`.
- `P(T ≤ T_target) = Φ(Z)`.

### 7.2. Dữ liệu còn thiếu và giới hạn kết luận

File 01 cung cấp Duration D cố định và Effort E, nhưng **không cung cấp đủ O/M/P hoặc σ cho từng công việc găng**. Vì vậy, không thể tính hợp lệ `σ_CP`, Z-score hoặc xác suất hoàn thành theo PERT từ riêng file 01. Không được tự đặt độ lệch chuẩn hay công bố một tỷ lệ xác suất không có dữ liệu.

Tài liệu đầu vào cũng có sai khác tổng effort cần nhóm xác nhận:
- File 01 ghi chú Effort E của bảng ánh xạ có tổng 202,00h ở bản v1.2.
- Cùng tài liệu đề cập đường cơ sở PERT v3.0 là 294,65h (làm tròn 295h trên GitHub).
- Phân công Task04 sử dụng mốc PERT v3.0 294,65h.

Do đó, báo cáo này **giữ nguyên Duration D và quan hệ phụ thuộc của file 01 để tính CPM**, không tự phân bổ lại effort hoặc sửa Duration nhằm ép tổng thành 294,65h. Nhóm cần đối chiếu bảng PERT v3.0 theo Issue #3–#44 và cung cấp O/M/P hoặc σ trước khi chốt xác suất PERT.

### 7.3. Kết luận PERT–CPM

- Kết quả CPM xác định được mốc hoàn thành sớm nhất của mạng phụ thuộc hiện tại: **07/02/2027**.
- Chưa đủ dữ liệu xác suất để kết luận xác suất hoàn thành trước 27/12/2026 có đạt ngưỡng 85% hay không.
- Chặng 3 cần bổ sung dữ liệu PERT cho các công việc găng, sau đó mới tính xác suất và quyết định mức nén tiến độ.

## 8. Bàn giao cho Chặng 3

1. Dùng bảng CPM này làm đầu vào lập Gantt và kiểm tra mốc.
2. Ưu tiên các WBS có `TF = 0`; theo dõi riêng các nhánh hội tụ vào `WBS-8.5` và `WBS-1.4`.
3. Đối chiếu lại Duration D và quan hệ SS/FF có Lag với An trước khi cập nhật GitHub Project.
4. Hiếu sử dụng danh sách công việc găng để đề xuất tối ưu lịch; Hòa cập nhật Roadmap và nhãn `critical-path`.
5. Bổ sung O/M/P hoặc σ cho các gói găng để hoàn tất xác suất PERT–CPM.

---

## 9. Kết luận

Mạng PDM gồm 42 gói WBS đã được chuyển thành bảng CPM với ES, EF, LS, LF, TF và FF. Kết quả cho thấy mạng hiện tại có thời lượng 97 ngày lịch, vượt khung kế hoạch 56 ngày. Do đó, nhóm cần thực hiện kiểm tra dữ liệu và tối ưu tiến độ ở Chặng 3. Phần xác suất PERT được để ở trạng thái chưa đủ dữ liệu, thay vì sử dụng giả định không có căn cứ.
