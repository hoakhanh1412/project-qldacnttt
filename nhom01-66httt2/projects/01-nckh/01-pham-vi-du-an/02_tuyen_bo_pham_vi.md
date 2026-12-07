# TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

## 1. Thông tin chung

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (66HTTT2)
- **Nhóm thực hiện:** nhom01-66httt2
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Tên đề tài NCKH:** Hệ thống truy xuất tri thức ứng dụng AI hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô (Doanh nghiệp ứng dụng nền tảng: Công ty TNHH DENSO Việt Nam)
- **Nhóm trưởng / Project Manager:** Phạm Thị Khánh Hòa (MSV: 2451160778)
- **Phiên bản tài liệu:** 1.0
- **Ngày cập nhật:** 07/12/2026

---

## 2. Mục đích và mục tiêu phạm vi

Tài liệu này xác định ranh giới công việc, các sản phẩm bàn giao, tiêu chí nghiệm thu, những nội dung thuộc và không thuộc phạm vi, cùng các giả định và ràng buộc của dự án.

Dự án hướng tới xây dựng **mô hình thử nghiệm (prototype)** hệ thống truy xuất tri thức có ứng dụng AI, hỗ trợ người dùng tra cứu thông tin và tham khảo hướng xử lý khi phát sinh sự cố trên dây chuyền sản xuất linh kiện ô tô. Hệ thống tập trung khai thác kho tri thức kỹ thuật được phép sử dụng, giúp người dùng tìm thông tin liên quan nhanh hơn và có căn cứ đối chiếu.

### 2.1. Mục tiêu dự án

1. Xây dựng kho tri thức thử nghiệm từ tài liệu kỹ thuật, quy trình và dữ liệu sự cố mẫu được phép sử dụng.
2. Cho phép người dùng nhập câu hỏi hoặc mô tả sự cố bằng ngôn ngữ tự nhiên.
3. Ứng dụng kỹ thuật AI để tìm kiếm, truy xuất nội dung liên quan trong kho tri thức và tạo câu trả lời tham khảo.
4. Hiển thị nguồn tài liệu hoặc đoạn thông tin làm căn cứ cho câu trả lời để người dùng kiểm tra lại.
5. Xây dựng giao diện thử nghiệm dễ sử dụng cho các vai trò người dùng dự kiến như kỹ thuật viên vận hành và nhân viên bảo trì.
6. Kiểm thử prototype bằng bộ câu hỏi và tình huống mẫu; ghi nhận kết quả, giới hạn và đề xuất cải tiến.

### 2.2. Kết quả mong đợi

- Có prototype có thể trình diễn luồng tra cứu tri thức và hỗ trợ xử lý sự cố mẫu.
- Có bộ tài liệu mô tả yêu cầu, phạm vi, thiết kế, kiểm thử và hướng dẫn sử dụng ở mức phù hợp với đồ án nghiên cứu.
- Có kết quả đánh giá thử nghiệm dựa trên bộ dữ liệu và tiêu chí được nhóm xác định.

> **Lưu ý về mức độ triển khai:** Sản phẩm trong phạm vi đồ án là prototype/mô hình nghiên cứu. Việc triển khai chính thức trên dây chuyền sản xuất thực tế của Công ty TNHH DENSO Việt Nam chỉ được thực hiện khi có chấp thuận, dữ liệu, hạ tầng và quy trình an toàn phù hợp; không mặc định là kết quả bàn giao của đồ án.

---

## 3. Sản phẩm bàn giao (Deliverables) và tiêu chí nghiệm thu (Acceptance Criteria)

| STT | Sản phẩm bàn giao | Nội dung / mô tả | Tiêu chí nghiệm thu |
| :--: | :--- | :--- | :--- |
| 1 | **Tài liệu khảo sát và xác định yêu cầu** | Mô tả bài toán, nhóm người dùng dự kiến, nhu cầu tra cứu, các yêu cầu chức năng và phi chức năng của prototype. | Có mô tả bài toán và mục tiêu rõ ràng; xác định được nhóm người dùng; yêu cầu được trình bày thành danh sách có mã hoặc có thể đối chiếu; giảng viên/nhóm rà soát được. |
| 2 | **Bộ dữ liệu và kho tri thức thử nghiệm** | Tập hợp tài liệu kỹ thuật, hướng dẫn, quy trình hoặc tình huống sự cố mẫu được phép sử dụng; dữ liệu được phân loại và chuẩn hóa để phục vụ truy xuất. | Có danh mục nguồn dữ liệu; dữ liệu có cấu trúc hoặc quy tắc phân loại rõ; loại bỏ thông tin nhạy cảm/không được phép chia sẻ; có thể nạp hoặc tra cứu trong prototype. |
| 3 | **Mô-đun xử lý và truy xuất tri thức** | Thành phần tiếp nhận câu hỏi, xử lý truy vấn và tìm các đoạn tri thức liên quan từ kho dữ liệu. | Với bộ câu hỏi kiểm thử đã xác định, hệ thống trả về được các tài liệu/đoạn nội dung liên quan; kết quả có thể mở hoặc đối chiếu với nguồn; ghi nhận được trường hợp truy xuất chưa phù hợp. |
| 4 | **Mô-đun AI tạo câu trả lời tham khảo** | Thành phần sử dụng kết quả truy xuất để tạo câu trả lời hỗ trợ người dùng hiểu sự cố và tham khảo hướng xử lý. | Câu trả lời bám theo thông tin có trong nguồn truy xuất; hiển thị nguồn tham chiếu; khi không đủ căn cứ, hệ thống thông báo chưa đủ thông tin thay vì khẳng định chắc chắn; nội dung cảnh báo người dùng xác minh trước khi thao tác thực tế. |
| 5 | **Giao diện prototype** | Giao diện cho phép nhập mô tả sự cố/câu hỏi, xem câu trả lời và nguồn tham khảo; có các màn hình cần thiết để trình diễn luồng sử dụng. | Người thử nghiệm có thể thực hiện được luồng nhập câu hỏi → xem kết quả → kiểm tra nguồn; các thành phần hiển thị rõ ràng; không có lỗi nghiêm trọng cản trở thao tác trong kịch bản trình diễn. |
| 6 | **Bộ kiểm thử và báo cáo đánh giá** | Bộ câu hỏi/tình huống mẫu, kết quả kiểm thử, nhận xét về độ phù hợp của truy xuất và câu trả lời, các hạn chế của prototype. | Có danh sách tình huống kiểm thử và kết quả tương ứng; ghi nhận đạt/không đạt hoặc nhận xét cho từng tình huống; có tổng hợp lỗi, hạn chế và hướng cải tiến. |
| 7 | **Tài liệu hướng dẫn và báo cáo tổng kết** | Hướng dẫn cài đặt/chạy thử, hướng dẫn sử dụng, mô tả kiến trúc ở mức tổng quan và báo cáo kết quả nghiên cứu. | Tài liệu có cấu trúc, có thể làm theo để chạy thử trong môi trường đã chuẩn bị; báo cáo mô tả được mục tiêu, phạm vi, phương pháp, kết quả và hạn chế; các thành viên có thể trình bày sản phẩm. |

### 3.1. Điều kiện nghiệm thu chung

- Các sản phẩm bàn giao phải nằm trong danh mục tại mục 3 và được lưu đúng cấu trúc thư mục của nhóm.
- Nội dung tài liệu phải thống nhất với tên đề tài, mục tiêu và phạm vi đã nêu trong tài liệu này.
- Prototype phải chạy được trong môi trường thử nghiệm mà nhóm đã chuẩn bị và trình diễn được các kịch bản kiểm thử đã chọn.
- Kết quả AI chỉ có giá trị tham khảo trong phạm vi thử nghiệm; không được xem là chỉ dẫn vận hành an toàn hoặc quyết định kỹ thuật thay thế chuyên gia.
- Các nội dung chưa thực hiện được phải được ghi rõ trong báo cáo, kèm nguyên nhân và hướng xử lý/đề xuất.

---

## 4. Phạm vi công việc (In-Scope)

Các công việc sau **thuộc phạm vi** của dự án:

1. **Khảo sát và phân tích bài toán**
   - Mô tả bối cảnh xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô.
   - Xác định nhu cầu tra cứu tri thức và nhóm người dùng dự kiến.
   - Xây dựng yêu cầu chức năng, phi chức năng ở mức prototype.

2. **Chuẩn bị dữ liệu và xây dựng kho tri thức**
   - Thu thập tài liệu công khai, tài liệu mẫu hoặc tài liệu được cung cấp hợp pháp/được cho phép.
   - Phân loại, làm sạch và chuẩn hóa dữ liệu phục vụ truy xuất.
   - Xây dựng kho tri thức thử nghiệm và mô tả nguồn dữ liệu.

3. **Xây dựng chức năng truy xuất và hỗ trợ hỏi đáp**
   - Tiếp nhận câu hỏi hoặc mô tả sự cố từ người dùng.
   - Tìm kiếm nội dung liên quan trong kho tri thức.
   - Tạo câu trả lời tham khảo dựa trên nội dung truy xuất.
   - Hiển thị nguồn tham khảo và thông báo khi dữ liệu chưa đủ căn cứ.

4. **Xây dựng giao diện và luồng sử dụng**
   - Xây dựng giao diện nhập câu hỏi/mô tả sự cố.
   - Hiển thị kết quả truy xuất, câu trả lời và nguồn tham khảo.
   - Hoàn thiện luồng trình diễn prototype theo các tình huống mẫu.

5. **Kiểm thử và đánh giá**
   - Xây dựng bộ câu hỏi/tình huống thử nghiệm.
   - Kiểm tra khả năng truy xuất, tính phù hợp của câu trả lời và tính dễ sử dụng.
   - Tổng hợp kết quả, lỗi, giới hạn và đề xuất cải tiến.

6. **Hoàn thiện hồ sơ dự án**
   - Hoàn thiện tài liệu mô tả, hướng dẫn sử dụng, báo cáo và các sản phẩm được yêu cầu trong học phần.
   - Quản lý phiên bản và lưu trữ sản phẩm trong repository của nhóm.

---

## 5. Ngoài phạm vi (Out-of-Scope)

Các nội dung sau **không thuộc phạm vi cam kết** của prototype trong đồ án, trừ khi được phê duyệt bổ sung bằng yêu cầu thay đổi:

1. Triển khai chính thức hoặc vận hành trực tiếp hệ thống trên dây chuyền sản xuất thực tế của DENSO Việt Nam.
2. Kết nối, điều khiển hoặc gửi lệnh tới robot công nghiệp, PLC, bộ điều khiển RC7, RC7M, RC8, RC8A hay thiết bị sản xuất khác.
3. Tự động dừng, khởi động lại hoặc thay đổi thông số vận hành của dây chuyền.
4. Thay thế vai trò, quyết định chuyên môn hoặc quy trình phê duyệt an toàn của kỹ sư, nhân viên bảo trì và người có thẩm quyền.
5. Cam kết chẩn đoán chính xác mọi loại lỗi hoặc bảo đảm hệ thống loại bỏ hoàn toàn thời gian dừng máy.
6. Thu thập, sử dụng hoặc công bố dữ liệu nội bộ, dữ liệu sản xuất, thông tin khách hàng, bí mật công nghệ hay tài liệu mật của doanh nghiệp khi chưa được cho phép.
7. Xây dựng hạ tầng máy chủ sản xuất quy mô lớn, triển khai diện rộng, trực vận hành 24/7 hoặc cam kết SLA thương mại.
8. Tích hợp với toàn bộ hệ thống ERP, MES, SCADA, CMMS hoặc các hệ thống nội bộ khác của doanh nghiệp.
9. Phát triển ứng dụng thương mại hoàn chỉnh, triển khai đa nhà máy hoặc hỗ trợ mọi ngôn ngữ/thiết bị ngoài phạm vi prototype đã thống nhất.

---

## 6. Giả định (Assumptions)

Dự án được lập kế hoạch dựa trên các giả định sau:

1. Nhóm có thể tiếp cận tài liệu công khai, dữ liệu mẫu hoặc nguồn dữ liệu được giảng viên/doanh nghiệp cho phép sử dụng.
2. Nếu không được cấp quyền truy cập dữ liệu nội bộ của DENSO Việt Nam, nhóm sử dụng dữ liệu mô phỏng, dữ liệu công khai hoặc tình huống giả lập; không tự ý suy diễn đó là dữ liệu thật của doanh nghiệp.
3. Các thành viên có thiết bị cá nhân và kết nối Internet đủ để nghiên cứu, phát triển, kiểm thử và trao đổi công việc.
4. Nhóm có thể sử dụng các công cụ, thư viện và nền tảng AI phù hợp với mục tiêu nghiên cứu, điều kiện kỹ thuật và quy định về bản quyền/dữ liệu.
5. Giảng viên hướng dẫn cung cấp nhận xét theo các mốc học phần; nhóm chủ động cập nhật tài liệu theo góp ý.
6. Các thành viên thực hiện nhiệm vụ theo phân công và thông báo sớm khi có nguy cơ chậm tiến độ.
7. Các kịch bản kiểm thử được xây dựng từ dữ liệu sẵn có và không yêu cầu thử nghiệm trực tiếp trên dây chuyền đang sản xuất.

---

## 7. Ràng buộc (Constraints)

### 7.1. Ràng buộc về thời gian

- Dự án phải hoàn thành trong thời gian của học phần Quản Lý Dự Án Công Nghệ Thông Tin (66HTTT2).
- Các mốc khảo sát, phân tích, thiết kế, phát triển, kiểm thử và nộp báo cáo phải tuân theo lịch do giảng viên và nhóm thống nhất.
- Khi có nguy cơ trễ hạn, Project Manager phải thông báo cho nhóm, đánh giá ảnh hưởng và đề xuất điều chỉnh thứ tự ưu tiên; không tự ý thay đổi hạn nộp của học phần.

### 7.2. Ràng buộc về nhân lực

- Nhân lực thực hiện giới hạn trong 5 thành viên của nhóm 01.
- Mỗi thành viên phải có nhiệm vụ và sản phẩm đầu ra được phân công rõ ràng.
- Các thành viên cần phối hợp, rà soát chéo và cập nhật tiến độ; thay đổi phân công phải được nhóm thống nhất.
- Nhóm không mặc định có chuyên gia vận hành dây chuyền hoặc nhân sự của DENSO tham gia thường xuyên.

### 7.3. Ràng buộc về công nghệ

- Công nghệ và mô hình AI được lựa chọn phải phù hợp năng lực, thời gian và tài nguyên của nhóm.
- Prototype phụ thuộc vào chất lượng, tính đầy đủ và quyền sử dụng của dữ liệu đầu vào.
- Nếu sử dụng dịch vụ AI/API bên ngoài, nhóm phải xem xét giới hạn miễn phí, chi phí, kết nối Internet, điều khoản sử dụng và chính sách dữ liệu.
- Không đưa dữ liệu mật, dữ liệu cá nhân hoặc thông tin nội bộ chưa được phép lên dịch vụ bên ngoài.
- Hệ thống phải có khả năng trình diễn trong môi trường thử nghiệm; không cam kết đáp ứng tải hoặc độ sẵn sàng của môi trường sản xuất thực tế.

### 7.4. Ràng buộc về an toàn và dữ liệu

- Mọi khuyến nghị xử lý sự cố do prototype tạo ra chỉ mang tính tham khảo.
- Người dùng phải đối chiếu tài liệu gốc và tuân thủ quy trình an toàn của doanh nghiệp trước khi thực hiện thao tác.
- Không dùng prototype để điều khiển thiết bị hoặc đưa ra quyết định vận hành tự động.
- Dữ liệu sử dụng phải có nguồn gốc rõ ràng và được phép sử dụng cho mục đích học tập/nghiên cứu.

---

## 8. Các bên liên quan chính (Stakeholders)

| STT | Bên liên quan | Vai trò / mối quan tâm |
| :--: | :--- | :--- |
| 1 | TS. Đỗ Oanh Cường – Giảng viên hướng dẫn | Định hướng, góp ý và đánh giá kết quả học phần. |
| 2 | Phạm Thị Khánh Hòa – Project Manager | Điều phối công việc, theo dõi tiến độ, tổng hợp và kiểm soát phạm vi. |
| 3 | Các thành viên nhóm 01 | Phân tích, xây dựng, kiểm thử và hoàn thiện sản phẩm theo phân công. |
| 4 | Kỹ thuật viên vận hành dây chuyền (người dùng dự kiến) | Nhu cầu tra cứu nhanh thông tin liên quan đến sự cố. |
| 5 | Nhân viên bảo trì/kỹ sư kỹ thuật (người dùng dự kiến) | Nhu cầu tham khảo tài liệu, nguyên nhân và hướng xử lý có căn cứ. |
| 6 | Đại diện doanh nghiệp DENSO Việt Nam (nếu được tiếp cận) | Có thể cung cấp góp ý nghiệp vụ hoặc xác nhận tính phù hợp của bài toán; không mặc định là bên nghiệm thu đồ án. |

---

## 9. Kiểm soát thay đổi phạm vi (Scope Change Control)

Mọi đề xuất bổ sung, loại bỏ hoặc thay đổi chức năng/sản phẩm bàn giao phải được ghi nhận và xem xét trước khi thực hiện.

Quy trình kiểm soát thay đổi gồm:

1. **Gửi yêu cầu:** Thành viên nêu nội dung thay đổi, lý do và kết quả mong muốn.
2. **Phân tích ảnh hưởng:** Project Manager cùng nhóm đánh giá ảnh hưởng đến mục tiêu, sản phẩm bàn giao, thời gian, nhân lực, công nghệ và dữ liệu.
3. **Thảo luận và quyết định:** Nhóm thống nhất chấp nhận, hoãn hoặc từ chối thay đổi; nội dung liên quan yêu cầu học phần cần được trao đổi với giảng viên.
4. **Cập nhật tài liệu:** Nếu được chấp nhận, cập nhật tài liệu phạm vi, kế hoạch, phân công và các tài liệu liên quan.
5. **Theo dõi thực hiện:** Project Manager ghi nhận trạng thái và kiểm tra thay đổi đã được triển khai đúng nội dung phê duyệt.

Không tự ý mở rộng phạm vi khiến nhóm không thể hoàn thành các sản phẩm bàn giao cốt lõi trong thời gian học phần.

---

## 10. Xác nhận phạm vi

Tài liệu này là cơ sở để nhóm thống nhất công việc, theo dõi tiến độ và đánh giá mức độ hoàn thành dự án. Các nội dung có thể được cập nhật khi có góp ý hoặc yêu cầu thay đổi được thống nhất.

| Vai trò | Người xác nhận | Trạng thái |
| :--- | :--- | :--- |
| Project Manager | Phạm Thị Khánh Hòa | Chờ xác nhận của nhóm |
| Thành viên nhóm 01 | Các thành viên nhóm | Chờ xác nhận của nhóm |
| Giảng viên hướng dẫn | TS. Đỗ Oanh Cường | Theo quy trình hướng dẫn/đánh giá học phần |

