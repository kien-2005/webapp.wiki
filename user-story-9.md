Trang Quản Trị Hệ Thống (Admin Dashboard)
Mô tả người dùng

“Là một quản trị viên (Admin), tôi muốn có thể đăng nhập vào trang quản trị để xem thống kê, quản lý sản phẩm, đơn hàng và người dùng, giúp hệ thống hoạt động ổn định và hiệu quả.”

🧩 Mục tiêu chức năng

Tạo trang quản trị riêng cho admin, có đăng nhập bảo mật.

Quản lý các thành phần chính:

🛒 Sản phẩm (products)

📦 Đơn hàng (orders)

👤 Người dùng (users)

Hiển thị biểu đồ thống kê doanh thu, số lượng đơn hàng, sản phẩm bán chạy.

Cho phép thêm, sửa, xóa sản phẩm trực tiếp.

🗺️ Luồng hoạt động (Flow)

Admin đăng nhập bằng tài khoản có role = admin.

Hệ thống chuyển đến trang /admin/dashboard.

Admin có thể:

Xem tổng số đơn hàng, người dùng, doanh thu.

Quản lý danh sách sản phẩm (thêm, sửa, xóa).

Xem chi tiết và thay đổi trạng thái đơn hàng (đang xử lý / hoàn tất).

Dữ liệu hiển thị lấy từ các bảng trong cơ sở dữ liệu (orders, users, products).
Route (web.php)
<img width="797" height="169" alt="image" src="https://github.com/user-attachments/assets/56d4c691-852e-4508-bebb-baef7dac22e4" />

giao diện
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/aa916776-60cf-4259-9a0f-4d039b46eea6" />
