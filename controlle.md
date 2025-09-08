Controller là gì?

Controller trong Laravel là nơi chứa logic xử lý cho các route.

Thay vì viết trực tiếp trong routes/web.php, ta đưa logic vào Controller để code gọn gàng, dễ quản lý.

📌 Tạo Controller

Dùng Artisan CLI:

php artisan make:controller UserController


➡ Lệnh này sẽ tạo file:
app/Http/Controllers/UserController.php

📌 Ví dụ: UserController
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserController extends Controller
{
    // Hàm index -> hiển thị danh sách user
    public function index()
    {
        return "Danh sách Users ở đây!";
    }

    // Hàm show -> hiển thị chi tiết 1 user
    public function show($id)
    {
        return "Chi tiết User có ID = " . $id;
    }

    // Hàm create -> form thêm user
    public function create()
    {
        return view('user_create');
    }

    // Hàm store -> lưu user vào database (giả lập)
    public function store(Request $request)
    {
        return "User " . $request->name . " đã được tạo!";
    }
}

📌 Định nghĩa Route cho Controller

Trong routes/web.php:

use App\Http\Controllers\UserController;

// Route gọi hàm index
Route::get('/users', [UserController::class, 'index']);

// Route gọi hàm show với tham số {id}
Route::get('/users/{id}', [UserController::class, 'show']);

// Route hiển thị form tạo user
Route::get('/users/create', [UserController::class, 'create']);

// Route xử lý lưu user (POST)
Route::post('/users', [UserController::class, 'store']);

📌 View ví dụ (form thêm user)

📂 resources/views/user_create.blade.php

<!DOCTYPE html>
<html>
<head>
    <title>Thêm User</title>
</head>
<body>
    <h1>Form thêm User</h1>
    <form method="POST" action="/users">
        @csrf
        <label for="name">Tên User:</label>
        <input type="text" name="name" required>
        <button type="submit">Lưu</button>
    </form>
</body>
</html>