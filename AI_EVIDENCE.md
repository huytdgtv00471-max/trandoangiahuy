# AI_EVIDENCE.md — Test Plan (Y2) & Minh chứng 5 Giai đoạn AI (Y6)


## Phần 1: Test Plan Ngắn gọn (Y2)

### 1. Mục tiêu kiểm thử
- Kiểm tra các chức năng đăng nhập, đăng ký và đăng xuất tài khoản.
- Kiểm tra chức năng quản lý suất chiếu phim và tìm kiếm.
- Kiểm tra tính tổng tiền vé và áp dụng mã khuyến mãi.
- Phát hiện lỗi và đảm bảo hệ thống hoạt động đúng theo BUSINESS_RULES.md.

### 2. Phạm vi kiểm thử
- **JUnit 5:** Kiểm thử AuthService, ShowService và TicketPricingService.
- **TestNG + Mockito:** Kiểm thử LoginServlet, RegisterServlet, LogoutServlet và ShowServlet.
- **Selenium POM:** Kiểm thử giao diện đăng nhập, đăng ký và quản lý suất chiếu trên trình duyệt.
- Kiểm thử các trường hợp hợp lệ, không hợp lệ và giá trị biên.

### 3. Công cụ sử dụng
- Java 17: Ngôn ngữ lập trình.
- Maven: Quản lý thư viện và chạy kiểm thử.
- JUnit 5: Kiểm thử Service.
- TestNG: Kiểm thử Servlet.
- Mockito: Giả lập đối tượng khi kiểm thử.
- Selenium WebDriver: Kiểm thử giao diện web.
- Chrome: Trình duyệt kiểm thử.
- GitHub Actions: Tự động chạy kiểm thử và lưu báo cáo.

### 4. Chiến lược dữ liệu kiểm thử
- Sử dụng tài khoản mẫu: admin/Admin123, staff/Staff123 và locked/Locked123.
- Sử dụng dữ liệu 5 suất chiếu mẫu từ MV-001 đến MV-005.
- Kiểm thử dữ liệu hợp lệ và không hợp lệ như username rỗng, email sai định dạng, mật khẩu không hợp lệ.
- Kiểm thử giá vé tại các giá trị biên: 0, 1 và 5.000.000.
- Kiểm thử số lượng vé tại các mốc 1, 3, 4, 7 và 8.
- Kiểm thử mã khuyến mãi POPCORN20, MEMBER10 và mã không hợp lệ.
- Đối chiếu kết quả thực tế với BUSINESS_RULES.md.

### 5. Tiêu chí Pass/Fail
- **Pass:** Kết quả thực tế đúng với kết quả mong đợi theo BUSINESS_RULES.md.
- **Fail:** Kết quả thực tế khác với kết quả mong đợi hoặc hệ thống không xử lý đúng quy tắc nghiệp vụ.
- Các trường hợp kiểm thử phải có kết quả rõ ràng và được ghi nhận trong testcase.md.
- Mục tiêu hoàn thành tối thiểu 28 Test Case theo yêu cầu.
- Các bộ kiểm thử phải chạy được bằng Maven và có báo cáo kết quả.

---

## Phần 2: Minh chứng 5 Giai đoạn Sử dụng AI (Y6)

### Giai đoạn 1: Phân tích `BUSINESS_RULES.md` & Thiết kế Test Case
- **Prompt đã dùng:** *(Dán prompt của bạn)*
- **Kết quả AI & Hiệu chỉnh của sinh viên:** *(Ghi rõ điểm AI làm tốt / điểm phải sửa)*

### Giai đoạn 2: Sinh code JUnit 5 (Service & Biên)
- **Prompt đã dùng:**
- **Kết quả AI & Hiệu chỉnh của sinh viên:**

### Giai đoạn 3: Sinh code TestNG + Mockito (Servlet & `smoke`)
- **Prompt đã dùng:**
- **Kết quả AI & Hiệu chỉnh của sinh viên:**

### Giai đoạn 4: Sinh code Selenium POM + Screenshot/ExtentReport
- **Prompt đã dùng:**
- **Kết quả AI & Hiệu chỉnh của sinh viên:**

### Giai đoạn 5: Đối soát Bug thực tế & Hoàn thiện CI/CD
- **Các bug phát hiện được (Fail đúng theo `BUSINESS_RULES.md`):**
  1. ...
  2. ...
  3. ...
