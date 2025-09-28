# Token Auth API

## Giới thiệu
Đây là API xác thực người dùng sử dụng Node.js, Express, MongoDB và JWT. Bạn có thể kiểm thử các chức năng bằng Postman theo hướng dẫn dưới đây.

---

## 1. Đăng ký tài khoản
- **URL:** `POST http://localhost:3000/api/auth/register`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "admin@example.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![User registered successfully!](img/image1.png)
![MongoDB users](img/image2.png)
  ```json
  { "message": "User registered successfully!" }
  ```
- **Lỗi:**
  - Email hoặc username đã tồn tại: trả về mã 500 và thông báo lỗi.
  ![username: \"admin\"](img/image3.png)
  ![email: \"admin@example.com\"](img/image4.png)

  - Thiếu trường dữ liệu: trả về mã 500 và thông báo lỗi.
  ![User validation failed : username, email](img/image5.png)
---

## 2. Đăng nhập
- **URL:** `POST http://localhost:3000/api/auth/login`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "admin@example.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![token](img/image6.png)
  ```json
  { "token": "<jwt_token>" }
  ```
- **Lỗi:**
  - Email không tồn tại: `{ "error": "User not found" }`
![User not found](img/image7.png)
  - Sai mật khẩu: `{ "error": "Invalid credentials" }`
![Invalid credentials](img/image8.png)
  - Thiếu trường dữ liệu: trả về mã 500 và thông báo lỗi.
![error500](img/image9.png)
---

## 3. Kiểm tra xác thực token
- **Thêm vào các request cần bảo vệ:** Header `Authorization: Bearer <jwt_token>`
![Authorization](img/image10.png)
- **Lỗi:**
  - Chưa đăng nhập hoặc Không có token: `{ "error": "Access denied" }` (mã 401)
![Access denied](img/image13.png)
![Access denied](img/image11.png)
  - Token tự tạo, token đã hết hạn hoặc token bị sửa `{ "error": "Invalid token" }`
![Invalid token](img/image12.png)

---
## Tác Giả
Nguyễn Hoàng Khánh Duy
