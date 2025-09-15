1. ORM là gì?

ORM (Object Relational Mapping) là kỹ thuật giúp làm việc với database bằng đối tượng thay vì viết SQL thủ công.

Trong Laravel, ORM chính là Eloquent ORM.

Mỗi bảng trong database được ánh xạ thành một class (Model).

Mỗi dòng trong bảng là một object của class đó.

Ví dụ:

Bảng users ↔ Model User

Bảng posts ↔ Model Post

🔹 2. Code mẫu với Eloquent ORM
Tạo Model
php artisan make:model User


Laravel sẽ tạo app/Models/User.php (mặc định đã có sẵn).

* <?php

* namespace App\Models;

* use Illuminate\Database\Eloquent\Model;

* class User extends Model
* {
*     protected $table = 'users'; // tên bảng
*     protected $fillable = ['name', 'email', 'password']; // cột cho phép gán
* }

* Thao tác với ORM

* Lấy tất cả user

* $users = User::all();


* Tìm user theo ID

* $user = User::find(1);


* Thêm user mới

* $user = new User();
* $user->name = "Nguyen Van A";
* $user->email = "a@gmail.com";
* $user->password = bcrypt("123456");
* $user->save();


* Cập nhật user

* $user = User::find(1);
* $user->name = "Nguyen Van B";
* $user->save();


* Xóa user

* $user = User::find(1);
* $user->delete();

🔹 3. Nhận xét

✔️ Ưu điểm của Eloquent ORM

Code ngắn gọn, dễ đọc, không cần viết SQL thủ công.

Hỗ trợ quan hệ giữa các bảng:

One-to-One

One-to-Many

Many-to-Many

Tích hợp tốt với Migration và Query Builder.

⚠️ Nhược điểm

Hiệu năng có thể chậm hơn viết SQL trực tiếp (khi xử lý dữ liệu cực lớn).

Có thể sinh ra nhiều query nếu không tối ưu (N+1 problem).