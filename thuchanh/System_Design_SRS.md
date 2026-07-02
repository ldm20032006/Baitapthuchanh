# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ KHÁCH SẠN & RESORT (LUXURY STAY MANAGEMENT SYSTEM)

---

### 1. GIỚI THIỆU HỆ THỐNG

#### 1.1 Mục tiêu dự án
Hệ thống **Luxury Stay Management System** được thiết kế nhằm tối ưu hóa toàn bộ quy trình vận hành của mô hình Khách sạn và Resort cao cấp. Hệ thống giúp kết nối liền mạch giữa trải nghiệm đặt phòng của khách hàng, hoạt động nghiệp vụ của nhân viên lễ tân, và năng lực giám sát tối cao của ban quản lý khách sạn.

#### 1.2 Phạm vi hệ thống
Hệ thống bao gồm ứng dụng Web-app dành cho khách hàng tự phục vụ (đặt phòng, đặt dịch vụ), cổng thông tin vận hành thời gian thực dành cho nhân viên lễ tân và các bộ phận nghiệp vụ liên quan, cùng hệ thống quản trị chuyên sâu (Dashboard & Analytics) dành cho ban giám đốc.

---

### 2. PHÂN HỆ CỐT LÕI & ACTORS HỆ THỐNG

#### 2.1 Các đối tượng sử dụng (Actors)
1. **Khách hàng (Customer):** Đặt phòng, tìm kiếm thông tin, yêu cầu các dịch vụ tiện ích như spa, nhà hàng, giặt là trong quá trình lưu trú.
2. **Nhân viên lễ tân (Receptionist):** Quản lý buồng phòng trực quan, tiếp nhận check-in/check-out, ghi nhận chi phí phát sinh, thanh toán hóa đơn.
3. **Quản trị viên / Ban giám đốc (System Admin / Manager):** Cấu hình phòng, định giá linh hoạt, quản lý phân quyền và xem hệ thống báo cáo tài chính chi tiết.

#### 2.2 Các phân hệ (Modules) cốt lõi
1. **Phân hệ Phòng & Đặt phòng (Room Booking Module):** Quản lý tình trạng phòng trống theo thời gian thực (Sơ đồ buồng phòng thông minh), cho phép tìm kiếm, đặt phòng trực tiếp, thực hiện thủ tục check-in/check-out.
2. **Phân hệ Dịch vụ & POS (Service & POS Module):** Quản lý toàn bộ danh mục dịch vụ tiện ích (Spa, Nhà hàng, Gym, Tour du lịch). Cho phép ghi nhận nhanh chi phí dịch vụ vào số phòng của khách đang lưu trú để tính tiền một lần khi trả phòng.
3. **Phân hệ Quản trị & Báo cáo (Admin & Financial Reporting Module):** Quản lý danh mục phòng, thiết lập giá phòng linh hoạt theo mùa vụ/ngày lễ, báo cáo doanh thu chi tiết theo ngày, tháng, năm và thống kê công suất sử dụng phòng.

---

### 3. SƠ ĐỒ USE CASE HỆ THỐNG

Dưới đây là sơ đồ Use Case tổng quan thể hiện sự tương tác của các Actor chính với 3 phân hệ cốt lõi:

![Sơ đồ Use Case](anh/usecase.png)

---

### 4. YÊU CẦU CHỨC NĂNG CHI TIẾT (USER STORIES)

#### 4.1 Phân hệ Phòng & Đặt phòng
*   **User Story 1:** Là một **Khách hàng**, tôi muốn xem danh sách phòng còn trống và mức giá tương ứng để chọn phòng phù hợp với nhu cầu của mình.
*   **User Story 2:** Là một **Nhân viên lễ tân**, tôi muốn xem sơ đồ trực quan trạng thái của tất cả các phòng (Trống, Đang ở, Đang dọn dẹp, Bảo trì) để sắp xếp phòng cho khách nhanh chóng.
*   **User Story 3:** Là một **Nhân viên lễ tân**, tôi muốn thực hiện Check-in cho khách và ghi nhận thông tin chứng minh nhân dân/hộ chiếu trực tiếp trên hệ thống để quản lý lưu trú theo quy định pháp luật.

#### 4.2 Phân hệ Dịch vụ & POS
*   **User Story 4:** Là một **Khách hàng**, tôi muốn đặt dịch vụ Spa hoặc món ăn tại nhà hàng ngay từ điện thoại của mình bằng cách nhập số phòng để hệ thống tự động ghi nhận dịch vụ.
*   **User Story 5:** Là một **Nhân viên lễ tân**, tôi muốn cộng hóa đơn dịch vụ ăn uống/spa vào mã phòng của khách để khách chỉ cần thanh toán một lần duy nhất lúc Check-out.

#### 4.3 Phân hệ Quản trị & Báo cáo
*   **User Story 6:** Là một **Quản trị viên**, tôi muốn cấu hình bảng giá phòng khác nhau cho ngày cuối tuần hoặc dịp lễ tết để tối ưu hóa doanh thu khách sạn.
*   **User Story 7:** Là **Ban giám đốc**, tôi muốn xem biểu đồ doanh thu và biểu đồ tỉ lệ lấp đầy phòng theo tuần/tháng để đưa ra các chiến dịch khuyến mãi phù hợp.

---

### 5. THIẾT KẾ CƠ SỞ DỮ LIỆU (ERD)

Mối quan hệ dữ liệu giữa các thực thể cốt lõi trong hệ thống quản lý khách sạn và resort được thể hiện qua sơ đồ thực thể liên kết (ERD) dưới đây:

![Sơ đồ ERD](anh/erd.png)

#### 5.1 Đặc tả chi tiết các bảng dữ liệu chính

##### Bảng CUSTOMER (Khách hàng)
- `customer_id` (PK): Mã khách hàng định danh duy nhất (UUID).
- `full_name`: Họ và tên khách hàng (Varchar).
- `email`: Địa chỉ email (Varchar, Unique).
- `phone`: Số điện thoại liên lạc (Varchar).
- `citizen_id`: Số CMND/CCCD/Hộ chiếu (Varchar).

##### Bảng ROOM (Phòng)
- `room_id` (PK): Mã phòng (UUID).
- `room_number`: Số phòng (Varchar, ví dụ: "A-302").
- `room_type_id` (FK): Mã loại phòng liên kết tới bảng ROOM_TYPE.
- `status`: Trạng thái phòng (Enum: 'Available', 'Occupied', 'Dirty', 'Maintenance').
- `floor`: Tầng (Varchar).

##### Bảng BOOKING (Thông tin Đặt phòng)
- `booking_id` (PK): Mã giao dịch đặt phòng (UUID).
- `customer_id` (FK): Mã khách hàng liên kết.
- `check_in_date`: Ngày nhận phòng dự kiến (Date).
- `check_out_date`: Ngày trả phòng dự kiến (Date).
- `status`: Trạng thái đặt phòng (Enum: 'Pending', 'Confirmed', 'CheckedIn', 'CheckedOut', 'Cancelled').
- `created_at`: Thời điểm tạo yêu cầu đặt phòng (Timestamp).

##### Bảng SERVICE_ORDER (Yêu cầu Dịch vụ)
- `order_id` (PK): Mã đặt dịch vụ (UUID).
- `booking_id` (FK): Mã đặt phòng tương ứng của khách đang lưu trú.
- `service_id` (FK): Mã dịch vụ trong danh mục.
- `quantity`: Số lượng yêu cầu (Integer).
- `total_price`: Tổng tiền dịch vụ phát sinh (Double).
- `ordered_at`: Thời gian yêu cầu (Timestamp).
- `status`: Trạng thái thực hiện (Enum: 'Requested', 'Completed', 'Cancelled').

---

### 6. YÊU CẦU PHI CHỨC NĂNG

1.  **Hiệu năng (Performance):** Thời gian phản hồi cho các thao tác tra cứu sơ đồ phòng trống không vượt quá 1.5 giây dưới điều kiện 200 người dùng đồng thời.
2.  **Bảo mật (Security):** Toàn bộ dữ liệu thanh toán phải được mã hóa truyền tải qua HTTPS. Phân quyền chặt chẽ giữa Lễ tân và Admin, mật khẩu người dùng phải được băm bằng thuật toán bcrypt.
3.  **Khả năng mở rộng (Scalability):** Hệ thống sẵn sàng cho việc kết nối API với các nền tảng OTA (Booking.com, Agoda) trong tương lai.
