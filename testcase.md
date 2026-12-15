# Danh sách Test Case — Cinema Ticket Mini (SOF309)

## 1. Bảng tổng hợp
| Bộ kiểm thử | Số lượng yêu cầu | Số lượng thực hiện | Ghi chú |
| :--- | :---: | :---: | :--- |
| JUnit 5 (`com.demo.junit`) | ≥ 12 | ... | Service & Phân vùng/Giá trị biên |
| TestNG (`com.demo.testng`) | ≥ 8 (≥ 3 `smoke`) | ... | Servlet + Mockito |
| Selenium POM (`com.demo.selenium`) | ≥ 8 | ... | E2E UI + Screenshot |
| **Tổng cộng** | **≥ 28** | **...** | |

---

## 2. JUnit 5 Test Cases (`AuthService`, `ShowService`, `TicketPricingService`)

| ID | Tên Test Case | Điều kiện / Input | Expected Result |
|---|---|---|---|
| TC_JU_01 | Đăng nhập thành công | Tài khoản tồn tại, đúng username và password, active = true | Trả về User hợp lệ |
| TC_JU_02 | Đăng nhập sai mật khẩu | Username đúng, password sai | Trả về null |
| TC_JU_03 | Đăng nhập tài khoản bị khóa | Tài khoản đúng mật khẩu, active = false | Ném IllegalStateException |
| TC_JU_04 | Đăng nhập với username rỗng | username = "" | Trả về null |
| TC_JU_05 | Đăng ký tài khoản hợp lệ | Username mới, email hợp lệ, password = Abc123, confirmPassword = Abc123 | Tạo User role = USER, active = true |
| TC_JU_06 | Đăng ký username bị trùng | Username đã tồn tại | Ném IllegalArgumentException |
| TC_JU_07 | Tìm kiếm suất chiếu theo tên phim | keyword là tên phim có trong dữ liệu | Trả về danh sách suất chiếu phù hợp |
| TC_JU_08 | Tìm kiếm với từ khóa rỗng | keyword = "" | Trả về toàn bộ danh sách |
| TC_JU_09 | Tạo suất chiếu hợp lệ | Code = MV-TEST, title = Avatar, giá = 100000, seats = 100, genre = Action | Tạo suất chiếu thành công |
| TC_JU_10 | Tạo suất chiếu với giá bằng 0 | ticketPrice = 0 | Ném IllegalArgumentException |
| TC_JU_11 | Tính tiền mua 4 vé | Giá vé = 100000, số lượng = 4, không có mã giảm giá | Tổng tiền = 360000 |
| TC_JU_12 | Tính tiền với mã POPCORN20 | Giá vé = 250000, số lượng = 2 | Tổng tiền = 400000 |

TC_JU_12 Tính tiền với mã POPCORN20...
---

## 3. TestNG Test Cases (`LoginServlet`, `RegisterServlet`, `LogoutServlet`, `ShowServlet`)
| ID | Group | Tên Test Case | Điều kiện / Mock | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_NG_01 | `smoke` | `LoginServlet.doGet` khi chưa đăng nhập | `session == null` | Forward về `/WEB-INF/views/login.jsp` | ... | ... |

---

## 4. Selenium POM Test Cases (`login.jsp`, `register.jsp`, `shows.jsp`)
| ID | Tên Test Case | Các bước thực hiện | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_SE_01 | Đăng nhập thành công trên trình duyệt | Nhập `admin` / `Admin123` -> bấm `#btn-login` | Chuyển hướng `/shows`, hiển thị `#welcome-user` | ... | ... |
