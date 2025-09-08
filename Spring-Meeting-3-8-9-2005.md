
1. Routing là gì?

Routing là quá trình liên kết URL với logic xử lý trong ứng dụng.
Trong Laravel, tất cả các route được định nghĩa trong thư mục routes/.

web.php: chứa các route cho giao diện web (có session, CSRF).

api.php: chứa các route cho API (stateless, không session).

2. Ví dụ cơ bản với routes/web.php
<?php

use Illuminate\Support\Facades\Route; 
use App\Http\Controllers\UserController;

// 1. Route cơ bản
Route::get('/', function () {
    return "Hello World"; 
});

// 2. Route có tham số động
Route::get('/user/{id}', function ($id) {
    return "User có ID = " . $id;
});

// 3. Route với tham số tùy chọn
Route::get('/hello/{name?}', function ($name = "Guest") {
    return "Xin chào " . $name;
});

// 4. Route trả về view
Route::get('/profile', function () {
    return view('profile'); 
});

// 5. Route gọi Controller
Route::get('/users', [UserController::class, 'index']);

3. View ví dụ

📂 resources/views/profile.blade.php

<!DOCTYPE html>
<html>
<head>
    <title>Profile Page</title>
</head>
<body>
    <h1>Trang Profile</h1>
    <p>Đây là giao diện được load từ profile.blade.php</p>
</body>
</html>

4. Controller ví dụ

📂 app/Http/Controllers/UserController.php

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
class UserController extends Controller
{
    // Hàm xử lý route /users
    public function index()
    {
        return "Danh sách Users sẽ hiển thị ở đây!";
    }
}
hình ảnh

<img width="435" height="556" alt="Ảnh chụp màn hình 2025-09-08 081625" src="https://github.com/user-attachments/assets/e0e8459f-efc0-47cb-8e6a-a0c9d8c939c1" />

