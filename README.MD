Dự án này minh họa cách **xác thực người dùng (Authentication)** bằng **session + cookie** trong Node.js với MongoDB.
Cấu trúc dự án:
- Node.js >= 14
- MongoDB đã cài đặt và đang chạy (mặc định `mongodb://127.0.0.1:27017`)
- Công cụ test API: [Postman](https://www.postman.com/)

cd src/cookie_session_auth

//Cài đặt dependencies
npm install

//Khởi động server
node app.js

//Mặc định server sẽ chạy tại:
http://localhost:3000

Cấu hình cơ bản
Database: sessionAuth
Session store: MongoDB (collection sessions)
Cookie: tự động được thiết lập khi login (tên mặc định connect.sid)
Session expiry: 1 giờ (maxAge: 1000 * 60 * 60)

Đăng ký (Register)
Method: POST
URL: http://localhost:3000/auth/register
Body → raw → JSON:
{
  "username": "admin",
  "password": "12345"
}

Đăng nhập (Login)
Method: POST
URL: http://localhost:3000/auth/login
Body → raw → JSON:
{
  "username": "admin",
  "password": "12345"
}
Kiểm tra tab Cookies trong Postman → có cookie connect.sid
Kiểm tra DB → collection sessions có document mới.


Lấy thông tin Profile
Method: GET
URL: http://localhost:3000/auth/profile
Postman sẽ tự động gửi kèm cookie từ lần login trước.
Nếu đã đăng nhập → trả về thông tin user.

Đăng xuất (Logout)
Method: GET
URL: http://localhost:3000/auth/logout
Kết quả:
Cookie bị xóa trong Postman.
Document session trong DB bị xóa.

Kiểm tra dữ liệu trong MongoDB
Dùng MongoDB shell hoặc Compass:
use sessionAuth
show collections
db.users.find()
db.sessions.find()