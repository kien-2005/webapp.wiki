1. Routing là gì?

Trong Laravel, routing (định tuyến) là cách framework quyết định URL nào sẽ gọi đến hàm/controller nào.

code 
// routes/web.php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return "Trang chủ";
});
2 code
File: routes/web.php
<?php

use Illuminate\Support\Facades\Route; // Import lớp Route

// -------------------------
// 1. Route cơ bản
// -------------------------
Route::get('/', function () {
    // Khi người dùng vào URL: http://localhost:8000/
    // => Laravel sẽ chạy function này và trả về chuỗi "Hello World"
    return "Hello World";
});

// -------------------------
// 2. Route với tham số động
// -------------------------
Route::get('/user/{id}', function ($id) {
    // {id} là tham số trong URL, ví dụ: /user/5
    // Biến $id sẽ nhận giá trị 5
    return "User có ID = " . $id;
});

// -------------------------
// 3. Route với tham số tùy chọn
// -------------------------
Route::get('/hello/{name?}', function ($name = "Guest") {
    // {name?} có dấu ? => nghĩa là tham số tùy chọn
    // Nếu không truyền name, mặc định sẽ là "Guest"
    return "Xin chào " . $name;
});

// -------------------------
// 4. Route trả về view
// -------------------------
Route::get('/profile', function () {
    // Gọi file resources/views/profile.blade.php
    // để hiển thị giao diện
    return view('profile');
});

// -------------------------
// 5. Route gọi Controller
// -------------------------
use App\Http\Controllers\UserController;

Route::get('/users', [UserController::class, 'index']);
// Khi người dùng vào /users
// => Laravel sẽ gọi hàm index() trong UserController


File: resources/views/profile.blade.php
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


File: app/Http/Controllers/UserController.php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserController extends Controller
{
    // Hàm index để xử lý route /users
    public function index()
    {
        // Trả về chuỗi
        return "Danh sách Users sẽ hiển thị ở đây!";
    }
}

