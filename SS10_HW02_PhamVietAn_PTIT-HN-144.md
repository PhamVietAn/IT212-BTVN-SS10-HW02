# BÀI 2: TỐI ƯU HÓA PROMPT ĐẶC TẢ YÊU CẦU CHỨC NĂNG

### 1. Nội dung Prompt tối ưu (Tuân thủ cấu trúc 5 thành phần)

```markdown
[Vai trò]
Act as a Senior System Analyst specializing in software security and authentication systems.

[Ngữ cảnh]
Dự án Shop AI đang phát triển module Authentication (Xác thực người dùng) sử dụng chuẩn bảo mật JWT (JSON Web Token) để quản lý phiên làm việc và cơ chế phân quyền RBAC (Role-Based Access Control) để kiểm soát truy cập tài nguyên.

[Mục tiêu]
Hãy viết tài liệu Yêu cầu Chức năng (Functional Requirements - FR) chi tiết cho chức năng Đăng nhập (Login) của Shop AI.

[Ràng buộc & Bẫy dữ liệu]
Yêu cầu mô tả chi tiết quy trình xác thực và đặc tả rõ ràng cách hệ thống xử lý các trường hợp ngoại lệ (Edge Cases) sau:
1. Trường hợp 1: Người dùng đăng nhập thất bại (nhập sai mật khẩu) quá 5 lần liên tiếp.
2. Trường hợp 2: Token JWT hết hạn (expired) trong lúc người dùng đang thao tác trên hệ thống.
3. Trường hợp 3: Tài khoản người dùng đang ở trạng thái khóa (Inactive) nhưng vẫn cố tình thực hiện gửi yêu cầu đăng nhập.
Mọi thông báo lỗi trả về cho client phải đảm bảo tính bảo mật (không tiết lộ thông tin nhạy cảm của hệ thống hoặc sự tồn tại của username).

[Định dạng]
Trình bày tài liệu bằng ngôn ngữ Tiếng Việt theo cấu trúc chuẩn SRS bao gồm:
1. Tổng quan tính năng (Feature Overview)
2. Luồng xử lý chính (Main Flow)
3. Luồng xử lý ngoại lệ (Exception Flows / Edge Cases) cho 3 trường hợp trên.
4. Cấu trúc Token JWT mẫu.
Sử dụng định dạng Markdown, các bảng dữ liệu, và các khối mã code block để tăng tính trực quan.
```

---

### 2. Tài liệu Functional Requirements do AI sinh ra

```markdown
# TÀI LIỆU ĐẶC TẢ YÊU CẦU CHỨC NĂNG: MODULE ĐĂNG NHẬP (AUTHENTICATION) - SHOP AI

## 1. Tổng quan tính năng (Feature Overview)
Chức năng đăng nhập cho phép người dùng (khách hàng, quản trị viên, nhân viên) xác thực danh tính vào hệ thống Shop AI bằng thông tin tài khoản (Email/Mật khẩu). Hệ thống sử dụng cơ chế JWT (JSON Web Token) để duy trì phiên làm việc không trạng thái (stateless session) và áp dụng RBAC (Role-Based Access Control) để cấp quyền truy cập tài nguyên dựa trên vai trò của người dùng.

## 2. Luồng xử lý chính (Main Flow)
* **Tác nhân (Actor):** Người dùng (Guest/User muốn đăng nhập).
* **Tiền điều kiện (Pre-conditions):** Người dùng đã có tài khoản trên hệ thống và tài khoản đang ở trạng thái hoạt động (Active).
* **Luồng xử lý chi tiết:**
  1. Người dùng truy cập trang đăng nhập Shop AI.
  2. Người dùng nhập Email và Mật khẩu, sau đó nhấn nút "Đăng nhập".
  3. Client gửi request POST chứa `email` và `password` đến endpoint `/api/v1/auth/login`.
  4. Hệ thống thực hiện kiểm tra tính hợp lệ của dữ liệu đầu vào (Format email, mật khẩu không rỗng).
  5. Hệ thống truy vấn thông tin người dùng từ cơ sở dữ liệu dựa trên email.
  6. Hệ thống mã hóa mật khẩu nhập vào bằng thuật toán Bcrypt và so sánh với mật khẩu đã mã hóa lưu trong Database.
  7. Xác thực thành công:
     * Hệ thống thiết lập lại số lần đăng nhập sai (Login attempts = 0).
     * Hệ thống tạo cặp token: **Access Token** (thời hạn 15 phút) và **Refresh Token** (thời hạn 7 ngày).
     * Hệ thống trả về Response HTTP 200 OK chứa: Access Token, Refresh Token, User Metadata (Id, Name, Email) và Roles.
  8. Client lưu trữ Access Token vào bộ nhớ tạm (Memory/State) và Refresh Token vào Cookie (HttpOnly, Secure, SameSite=Strict).
  9. Người dùng được chuyển hướng đến trang Home/Dashboard tương ứng với quyền hạn của họ.

---

## 3. Luồng xử lý ngoại lệ (Exception Flows / Edge Cases)

### EX-01: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp
* **Ngữ cảnh:** Phòng chống tấn công Brute-Force dò tìm mật khẩu.
* **Luồng xử lý:**
  1. Mỗi lần người dùng nhập sai mật khẩu, hệ thống tăng thuộc tính `failed_login_attempts` của tài khoản đó trong Database lên 1.
  2. Nếu số lần đăng nhập sai `failed_login_attempts` < 5:
     * Hệ thống trả về lỗi HTTP 401 Unauthorized.
     * Thông báo lỗi hiển thị: `"Email hoặc mật khẩu không chính xác. Vui lòng thử lại."` (Không chỉ ra cụ thể sai trường nào để tránh lộ thông tin).
  3. Khi `failed_login_attempts` đạt đến **5**:
     * Hệ thống tự động chuyển trạng thái tài khoản sang khóa tạm thời (`is_temporarily_locked = true`).
     * Ghi nhận thời gian khóa (`locked_until = thời điểm hiện tại + 15 phút`).
     * Gửi email cảnh báo bảo mật tới email của người dùng về việc tài khoản bị khóa do đăng nhập sai nhiều lần.
  4. Nếu người dùng cố gắng đăng nhập trong thời gian khóa:
     * Hệ thống trả về lỗi HTTP 423 Locked.
     * Thông báo lỗi: `"Tài khoản tạm thời bị khóa do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau 15 phút hoặc sử dụng chức năng Quên mật khẩu."`

### EX-02: Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra
* **Ngữ cảnh:** Giảm thiểu thiệt hại khi Access Token bị đánh cắp bằng cách cấu hình thời gian hết hạn ngắn (15 phút). Hệ thống cần tự động làm mới token mà không làm gián đoạn trải nghiệm người dùng (Silent Re-authentication).
* **Luồng xử lý:**
  1. Khi Access Token hết hạn, client gửi request tiếp theo kèm Access Token hết hạn trong Header `Authorization: Bearer <Access_Token>`.
  2. Gateway/Filter kiểm tra và phát hiện token đã hết hạn (JWT expired). Hệ thống trả về HTTP 401 Unauthorized kèm mã lỗi ứng dụng `"TOKEN_EXPIRED"`.
  3. Client interceptor bắt được mã lỗi `"TOKEN_EXPIRED"` và tự động gửi request POST đến endpoint `/api/v1/auth/refresh` (kèm theo Refresh Token trong Cookie HttpOnly).
  4. Hệ thống kiểm tra Refresh Token:
     * **Trường hợp hợp lệ:** Hệ thống tạo một Access Token mới và trả về HTTP 200 OK. Client cập nhật Access Token và thực hiện lại request ban đầu bị lỗi (Retry request). Người dùng không nhận thấy sự gián đoạn.
     * **Trường hợp không hợp lệ hoặc hết hạn:** Refresh Token không còn hiệu lực. Hệ thống xóa Cookie Refresh Token, trả về HTTP 401 Unauthorized kèm thông báo `"Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại."`. Client chuyển hướng người dùng về trang đăng nhập.

### EX-03: Tài khoản ở trạng thái khóa (Inactive) cố gắng đăng nhập
* **Ngữ cảnh:** Admin đã khóa tài khoản của người dùng này do vi phạm điều khoản hoặc lý do bảo mật.
* **Luồng xử lý:**
  1. Người dùng gửi thông tin đăng nhập hợp lệ (Đúng email và mật khẩu).
  2. Hệ thống kiểm tra cột trạng thái tài khoản trong cơ sở dữ liệu (`status = 'INACTIVE'`).
  3. Hệ thống ngay lập tức từ chối yêu cầu đăng nhập.
  4. Hệ thống trả về lỗi HTTP 403 Forbidden.
  5. Thông báo lỗi hiển thị: `"Tài khoản của bạn đã bị khóa hoặc ngừng hoạt động. Vui lòng liên hệ với bộ phận hỗ trợ khách hàng để biết thêm chi tiết."`

---

## 4. Cấu trúc Token JWT mẫu (JWT Payload JSON)
Access Token được mã hóa bằng thuật toán HS256 hoặc RS256, phần Payload chứa thông tin phân quyền tối giản:

```json
{
  "iss": "shop-ai-auth-service",
  "sub": "1234567890",
  "name": "Nguyen Van A",
  "email": "vana@shopai.vn",
  "roles": [
    "ROLE_CUSTOMER"
  ],
  "permissions": [
    "READ_PRODUCT",
    "CREATE_ORDER"
  ],
  "iat": 1782801600,
  "exp": 1782802500
}
```
```
