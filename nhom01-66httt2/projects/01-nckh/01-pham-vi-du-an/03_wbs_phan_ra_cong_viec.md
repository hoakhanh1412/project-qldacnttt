# 03_WBS_PHAN_RA_CONG_VIEC
## Đề tài: Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô DENSO Việt Nam

## 1. Mục đích
Tài liệu này phân rã phạm vi công việc (Work Breakdown Structure – WBS) của đề tài thành các nhóm công việc và gói công việc có thể quản lý, phân công, theo dõi tiến độ và nghiệm thu.

## 2. Nguyên tắc phân rã
- Phạm vi tập trung vào hệ thống số hóa và truy xuất tri thức xử lý sự cố trên dây chuyền robot DENSO.
- Dữ liệu cốt lõi gồm 44 bản ghi sự cố thuộc 13 nhóm thiết bị.
- Bộ kiểm chuẩn gồm 100 câu hỏi: 84 câu nghiệp vụ và 16 câu ngoài phạm vi.
- Hệ thống cần truy xuất bám nguồn và có cổng kiểm soát an toàn; không tự suy đoán khi thiếu căn cứ.
- Dữ liệu phụ tùng thương mại Aftermarket nằm ngoài phạm vi xử lý chính và được giữ nguyên.

## 3. Cấu trúc WBS

### 1.0 Quản lý đề tài
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 1.1 | Khởi động đề tài | Xác định vấn đề, mục tiêu, phạm vi và đối tượng nghiên cứu | Bản xác định đề tài |
| 1.2 | Lập kế hoạch | Xác định tiến độ, nguồn lực, phân công và mốc kiểm tra | Kế hoạch thực hiện |
| 1.3 | Theo dõi và kiểm soát | Theo dõi tiến độ, chất lượng, rủi ro và thay đổi phạm vi | Báo cáo tiến độ |
| 1.4 | Tổng kết | Kiểm tra sản phẩm, hoàn thiện hồ sơ và nghiệm thu nội bộ | Biên bản tổng kết |

### 2.0 Khảo sát và phân tích yêu cầu
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 2.1 | Khảo sát bài toán | Tìm hiểu tình trạng dừng máy, cách tiếp nhận và xử lý sự cố | Báo cáo khảo sát |
| 2.2 | Xác định người dùng | Xác định nhu cầu của công nhân vận hành, kỹ thuật viên và kỹ sư | Danh sách nhóm người dùng |
| 2.3 | Phân tích yêu cầu chức năng | Xác định chức năng tìm kiếm, truy xuất, hiển thị hướng dẫn và từ chối câu hỏi ngoài phạm vi | Tài liệu yêu cầu chức năng |
| 2.4 | Phân tích yêu cầu phi chức năng | Xác định yêu cầu an toàn, độ tin cậy, khả năng sử dụng trên điện thoại/máy tính bảng và máy tính | Tài liệu yêu cầu phi chức năng |
| 2.5 | Xác định phạm vi dữ liệu | Phân biệt dữ liệu sự cố dây chuyền, dữ liệu đối chứng và dữ liệu Aftermarket | Tài liệu phạm vi dữ liệu |

### 3.0 Thu thập và chuẩn hóa tri thức
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 3.1 | Thu thập tài liệu nguồn | Tập hợp tài liệu kỹ thuật công khai và nội dung liên quan đến robot DENSO | Danh mục tài liệu nguồn |
| 3.2 | Trích xuất thông tin sự cố | Trích xuất mã lỗi, dấu hiệu, nguyên nhân, hướng xử lý và lưu ý | Dữ liệu sự cố thô |
| 3.3 | Làm sạch dữ liệu | Loại bỏ nội dung trùng lặp, chuẩn hóa cách viết và kiểm tra tính đầy đủ | Dữ liệu đã làm sạch |
| 3.4 | Thiết kế cấu trúc dữ liệu | Áp dụng schema 16 trường cho mỗi bản ghi sự cố | JSON Schema |
| 3.5 | Chuẩn hóa 44 sự cố | Hoàn thiện các bản ghi JSON/CSV theo cấu trúc thống nhất | Bộ dữ liệu 44 sự cố |
| 3.6 | Kiểm tra và duyệt dữ liệu | Kiểm tra nguồn, trạng thái duyệt và nội dung an toàn | Báo cáo kiểm tra dữ liệu |

### 4.0 Phân tích và thiết kế hệ thống
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 4.1 | Thiết kế kiến trúc tổng thể | Xác định các thành phần giao diện, xử lý truy xuất, kho tri thức và cổng an toàn | Sơ đồ kiến trúc |
| 4.2 | Thiết kế quy trình truy xuất | Xây dựng luồng tiếp nhận câu hỏi, tìm kiếm, xếp hạng và trả kết quả | Sơ đồ luồng xử lý |
| 4.3 | Thiết kế giao diện | Thiết kế màn hình nhập câu hỏi, kết quả và cảnh báo an toàn | Bản thiết kế giao diện |
| 4.4 | Thiết kế cơ chế kiểm soát | Xác định điều kiện chỉ sử dụng bản ghi đã duyệt và ngưỡng từ chối | Đặc tả Safety Gate |

### 5.0 Xây dựng hệ thống truy xuất tri thức
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 5.1 | Xây dựng chức năng nạp dữ liệu | Đọc và quản lý bộ dữ liệu sự cố đã chuẩn hóa | Module nạp dữ liệu |
| 5.2 | Xây dựng tìm kiếm từ khóa | Triển khai phương pháp tìm kiếm từ khóa như BM25/TF-IDF | Module tìm kiếm từ khóa |
| 5.3 | Xây dựng tìm kiếm ngữ nghĩa | Tìm các bản ghi phù hợp với ý nghĩa câu hỏi | Module tìm kiếm ngữ nghĩa |
| 5.4 | Kết hợp và xếp hạng kết quả | Kết hợp kết quả truy xuất và sắp xếp mức độ phù hợp | Module Hybrid Retrieval/Reranking |
| 5.5 | Xây dựng Safety Gate | Kiểm tra mức độ phù hợp, phạm vi và điều kiện an toàn trước khi trả lời | Module kiểm soát an toàn |
| 5.6 | Xây dựng chức năng trả lời | Hiển thị bản ghi liên quan, nguồn và hướng dẫn đã được duyệt | Chức năng trả kết quả |
| 5.7 | Tích hợp các thành phần | Kết nối giao diện, kho dữ liệu và các module truy xuất | Phiên bản hệ thống tích hợp |

### 6.0 Xây dựng giao diện người dùng
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 6.1 | Thiết kế trang chính | Xây dựng bố cục và giới thiệu mục đích hệ thống | Trang chính |
| 6.2 | Xây dựng ô nhập câu hỏi | Cho phép người dùng nhập mã lỗi hoặc mô tả triệu chứng | Thành phần nhập liệu |
| 6.3 | Hiển thị kết quả | Hiển thị mã lỗi, dấu hiệu, nguyên nhân, hướng xử lý và nguồn | Màn hình kết quả |
| 6.4 | Hiển thị cảnh báo | Làm nổi bật nội dung an toàn và thông báo từ chối khi cần | Thành phần cảnh báo |
| 6.5 | Tối ưu hiển thị đa thiết bị | Kiểm tra giao diện trên máy tính, điện thoại và máy tính bảng | Giao diện responsive |

### 7.0 Kiểm thử và thực nghiệm
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 7.1 | Xây dựng Gold Set | Chuẩn bị 84 câu nghiệp vụ và 16 câu ngoài phạm vi | Bộ câu hỏi chuẩn 100 câu |
| 7.2 | Kiểm thử chức năng | Kiểm tra nhập câu hỏi, truy xuất, hiển thị và từ chối | Báo cáo kiểm thử chức năng |
| 7.3 | Đo lường Recall@k | Đánh giá khả năng đưa bản ghi đúng vào Top-1, Top-3 và Top-5 | Bảng kết quả Recall@k |
| 7.4 | Đo lường MRR | Đánh giá thứ hạng trung bình của kết quả đúng | Kết quả MRR |
| 7.5 | Kiểm thử Safety Gate | Đánh giá khả năng từ chối câu hỏi ngoài phạm vi và câu hỏi không đủ căn cứ | Báo cáo kiểm thử an toàn |
| 7.6 | Phân tích kết quả | So sánh kết quả thực nghiệm với mục tiêu đề tài | Báo cáo đánh giá |

### 8.0 Hoàn thiện và bàn giao
| Mã WBS | Công việc | Nội dung / hoạt động chính | Sản phẩm bàn giao |
|---|---|---|---|
| 8.1 | Sửa lỗi và tối ưu | Khắc phục lỗi phát hiện trong kiểm thử, cải thiện trải nghiệm sử dụng | Phiên bản hoàn thiện |
| 8.2 | Hoàn thiện tài liệu kỹ thuật | Mô tả kiến trúc, dữ liệu, thuật toán và hướng dẫn sử dụng | Tài liệu kỹ thuật |
| 8.3 | Viết báo cáo nghiên cứu | Trình bày cơ sở lý thuyết, phương pháp, triển khai và thực nghiệm | Báo cáo NCKH |
| 8.4 | Chuẩn bị bảo vệ | Chuẩn bị slide, kịch bản demo và câu hỏi minh họa | Slide và kịch bản demo |
| 8.5 | Bàn giao sản phẩm | Bàn giao mã nguồn, dữ liệu được phép sử dụng và tài liệu | Bộ sản phẩm bàn giao |

## 4. Sơ đồ phân rã WBS dạng cây

```text
ĐỀ TÀI: HỆ THỐNG TRUY XUẤT TRI THỨC AI HỖ TRỢ XỬ LÝ SỰ CỐ DENSO
|
+-- 1.0 Quản lý đề tài
|   +-- 1.1 Khởi động đề tài
|   +-- 1.2 Lập kế hoạch
|   +-- 1.3 Theo dõi và kiểm soát
|   +-- 1.4 Tổng kết
|
+-- 2.0 Khảo sát và phân tích yêu cầu
|   +-- 2.1 Khảo sát bài toán
|   +-- 2.2 Xác định người dùng
|   +-- 2.3 Phân tích yêu cầu chức năng
|   +-- 2.4 Phân tích yêu cầu phi chức năng
|   +-- 2.5 Xác định phạm vi dữ liệu
|
+-- 3.0 Thu thập và chuẩn hóa tri thức
|   +-- 3.1 Thu thập tài liệu nguồn
|   +-- 3.2 Trích xuất thông tin sự cố
|   +-- 3.3 Làm sạch dữ liệu
|   +-- 3.4 Thiết kế cấu trúc dữ liệu
|   +-- 3.5 Chuẩn hóa 44 sự cố
|   +-- 3.6 Kiểm tra và duyệt dữ liệu
|
+-- 4.0 Phân tích và thiết kế hệ thống
|   +-- 4.1 Thiết kế kiến trúc
|   +-- 4.2 Thiết kế quy trình truy xuất
|   +-- 4.3 Thiết kế giao diện
|   +-- 4.4 Thiết kế cơ chế kiểm soát
|
+-- 5.0 Xây dựng hệ thống truy xuất tri thức
|   +-- 5.1 Nạp dữ liệu
|   +-- 5.2 Tìm kiếm từ khóa
|   +-- 5.3 Tìm kiếm ngữ nghĩa
|   +-- 5.4 Kết hợp và xếp hạng
|   +-- 5.5 Safety Gate
|   +-- 5.6 Trả lời có căn cứ
|   +-- 5.7 Tích hợp hệ thống
|
+-- 6.0 Xây dựng giao diện người dùng
|   +-- 6.1 Trang chính
|   +-- 6.2 Nhập câu hỏi
|   +-- 6.3 Hiển thị kết quả
|   +-- 6.4 Hiển thị cảnh báo
|   +-- 6.5 Responsive
|
+-- 7.0 Kiểm thử và thực nghiệm
|   +-- 7.1 Gold Set 100 câu
|   +-- 7.2 Kiểm thử chức năng
|   +-- 7.3 Đo Recall@k
|   +-- 7.4 Đo MRR
|   +-- 7.5 Kiểm thử Safety Gate
|   +-- 7.6 Phân tích kết quả
|
+-- 8.0 Hoàn thiện và bàn giao
    +-- 8.1 Sửa lỗi và tối ưu
    +-- 8.2 Tài liệu kỹ thuật
    +-- 8.3 Báo cáo NCKH
    +-- 8.4 Slide và demo
    +-- 8.5 Bàn giao sản phẩm
```

## 5. Các mốc nghiệm thu chính

| Mốc | Điều kiện hoàn thành | Minh chứng |
|---|---|---|
| M1 – Hoàn thành khảo sát | Xác định bài toán, người dùng và phạm vi | Báo cáo khảo sát, tài liệu yêu cầu |
| M2 – Hoàn thành kho tri thức | Chuẩn hóa 44 bản ghi theo schema 16 trường | JSON Schema, JSON/CSV |
| M3 – Hoàn thành thiết kế | Có kiến trúc, luồng truy xuất và thiết kế giao diện | Sơ đồ, bản thiết kế |
| M4 – Hoàn thành hệ thống | Các thành phần truy xuất, Safety Gate và giao diện được tích hợp | Phiên bản chạy được |
| M5 – Hoàn thành thực nghiệm | Đánh giá trên Gold Set 100 câu | Bảng đo Recall@k, MRR và an toàn |
| M6 – Hoàn thành bàn giao | Báo cáo, slide, demo và tài liệu hoàn thiện | Bộ hồ sơ bàn giao |

## 6. Lưu ý khi sử dụng WBS
- Mỗi gói công việc nên được giao cho một cá nhân hoặc nhóm chịu trách nhiệm cụ thể.
- Khi lập tiến độ, có thể bổ sung người phụ trách, ngày bắt đầu, ngày kết thúc, thời lượng và trạng thái cho từng mã WBS.
- Không xem các số liệu mục tiêu là kết quả kiểm thử mới; kết quả thực nghiệm phải lấy từ báo cáo và dữ liệu kiểm thử đã thực hiện.
- Các thao tác kỹ thuật trên robot thật phải tuân theo quy trình an toàn của nhà máy và do nhân sự có thẩm quyền thực hiện.
