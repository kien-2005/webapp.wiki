🎯 Mô tả người dùng

“Là một khách hàng, tôi muốn thêm sản phẩm vào giỏ hàng, xem danh sách các sản phẩm đã chọn, điều chỉnh số lượng hoặc xóa sản phẩm, để dễ dàng kiểm tra tổng tiền và tiến hành thanh toán.”

🧩 Mục tiêu chức năng

Cho phép người dùng thêm sản phẩm vào giỏ hàng từ trang sản phẩm hoặc trang chi tiết.

Hiển thị danh sách sản phẩm trong giỏ hàng (tên, hình ảnh, giá, số lượng, tổng).

Hỗ trợ cập nhật số lượng, xóa sản phẩm, tính tổng tiền tự động.

Chuẩn bị dữ liệu để chuyển sang trang Thanh toán (Checkout).

🗺️ Luồng hoạt động (Flow)

Người dùng chọn sản phẩm → nhấn nút "Thêm vào giỏ hàng".

Laravel nhận request → lưu thông tin sản phẩm (id, tên, giá, số lượng) vào Session.

Người dùng có thể truy cập /cart để xem toàn bộ sản phẩm đã chọn.

Trong trang giỏ hàng:

Có thể cập nhật số lượng.

Có thể xóa sản phẩm.

Tự động tính tổng tiền giỏ hàng.

Khi nhấn "Thanh toán", hệ thống chuyển đến trang /checkout.
<img width="883" height="138" alt="image" src="https://github.com/user-attachments/assets/29ea68d5-fd21-4374-8cb6-c715f2683396" />
cartcontroler
<img width="1258" height="919" alt="image" src="https://github.com/user-attachments/assets/eca5d9cf-001f-4d3e-b974-b5f8814ad7e0" />
