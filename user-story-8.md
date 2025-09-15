Php programming
1.1 Giới thiệu về PHP

PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình thông dịch chủ yếu được sử dụng để phát triển ứng dụng web phía server (server-side).

Ban đầu PHP được phát triển bởi Rasmus Lerdorf năm 1994.

Đặc điểm:

Dễ học, cú pháp tương tự như C, Java.

Hỗ trợ mạnh mẽ cho xử lý form, cơ sở dữ liệu (đặc biệt là MySQL).

Mã nguồn mở, miễn phí, cộng đồng lớn.

Chạy trên hầu hết các hệ điều hành (Windows, Linux, macOS).

1.2 Cú pháp PHP

Tệp PHP thường có phần mở rộng là .php.

Mọi đoạn mã PHP đều được đặt trong cặp thẻ:

<?php
    // Mã PHP ở đây
    echo "Xin chào!";
?>


Một số cú pháp cơ bản:

In ra màn hình: echo, print.

Khai báo biến: sử dụng ký hiệu $ (ví dụ: $name = "Kien";).

Chú thích: // hoặc /* ... */.

1.3 Cấu trúc điều khiển

Trong PHP có các cấu trúc điều khiển phổ biến:

Cấu trúc rẽ nhánh:

if ($age >= 18) {
    echo "Người lớn";
} else {
    echo "Trẻ em";
}


Ngoài ra còn có if...else if...else, switch...case.

Cấu trúc lặp:

for

while

do...while

foreach (thường dùng cho mảng)

Ví dụ:

for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}

1.4 Hàm

Hàm trong PHP dùng để đóng gói một đoạn mã nhằm tái sử dụng.

Cú pháp:

function sayHello($name) {
    return "Xin chào, $name!";
}

echo sayHello("Kiên");


PHP có hai loại hàm:

Hàm do người dùng định nghĩa.

Hàm dựng sẵn (built-in functions): ví dụ strlen(), strtoupper(), count().

1.5 Vai trò của PHP trong phát triển ứng dụng web

Xử lý logic phía server: kiểm tra form, đăng nhập, đăng ký, xử lý giỏ hàng...

Kết nối và thao tác cơ sở dữ liệu: thêm, sửa, xóa, tìm kiếm dữ liệu.

Tạo nội dung động: hiển thị thông tin cá nhân hóa theo từng người dùng.

Kết hợp với HTML, CSS, JavaScript: để xây dựng ứng dụng web hoàn chỉnh.

Tích hợp với các framework mạnh mẽ: như Laravel, Symfony, CodeIgniter giúp tăng tốc độ phát triển và bảo mật.