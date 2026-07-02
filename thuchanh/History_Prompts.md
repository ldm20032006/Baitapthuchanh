LỊCH SỬ CÁC CÂU LỆNH PROMPT (ITERATIVE PROMPTING HISTORY)

1. [Prompt 1 - Thiết lập vai trò & Chọn chủ đề]:
"Đóng vai trò là một IT Consultant & System Analyst. Tôi muốn thiết kế một hệ thống quản lý Khách sạn & Resort cao cấp (Luxury Stay Management System). Hãy đề xuất kiến trúc hệ thống gồm ít nhất 3 phân hệ (Module) cốt lõi và có sự tham gia của ít nhất 3 nhóm người dùng (Actors) khác nhau."

2. [Prompt 2 - Phân tích chi tiết chức năng & User Stories]:
"Tuyệt vời. Hãy chi tiết hóa các User Stories cho 3 phân hệ này. Mỗi phân hệ cần tối thiểu 2-3 câu User Story phản ánh đúng nhu cầu nghiệp vụ thực tế của từng đối tượng khách hàng, lễ tân và ban quản trị."

3. [Prompt 3 - Thiết lập sơ đồ Use Case]:
"Hãy viết mã Mermaid Diagram để mô tả sơ đồ Use Case tổng quan thể hiện rõ ràng các hành động của từng Actor (Khách hàng, Lễ tân, Quản trị viên) tương tác với các phân hệ tương ứng."

4. [Prompt 4 - Thiết lập cơ sở dữ liệu & Cấu trúc thực thể]:
"Tôi cần thiết kế cơ sở dữ liệu cho hệ thống này. Hãy viết mã Mermaid để vẽ sơ đồ ERD mô tả mối quan hệ giữa các thực thể cốt lõi như CUSTOMER, ROOM, BOOKING, SERVICE_CATALOG, SERVICE_ORDER, BILL và PAYMENT."

5. [Prompt 5 - Tinh chỉnh sơ đồ ERD]:
"Sơ đồ ERD đang thiếu bảng ROOM_TYPE để cấu hình mức giá phòng cơ bản theo từng loại phòng, và thiếu bảng trung gian BOOKING_DETAIL để cho phép một Booking đặt nhiều phòng khác nhau cùng lúc. Hãy cập nhật lại sơ đồ ERD."

6. [Prompt 6 - Mô tả chi tiết thuộc tính & Yêu cầu phi chức năng]:
"Hãy đặc tả chi tiết các thuộc tính chính trong mỗi bảng dữ liệu của sơ đồ ERD và bổ sung thêm các yêu cầu phi chức năng quan trọng (Hiệu năng, bảo mật, khả năng mở rộng)."

7. [Prompt 7 - Xuất bản tài liệu Đặc tả hệ thống hoàn chỉnh]:
"Hãy tổng hợp toàn bộ các nội dung trên thành một bản tài liệu Đặc tả Hệ thống (SRS) hoàn chỉnh, định dạng Markdown rõ ràng, khoa học. Thay thế phần mã code Mermaid bằng các đường dẫn ảnh tương ứng (usecase.png và erd.png) để hiển thị trực quan sau khi render."
