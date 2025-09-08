1. Routing là gì?

Trong Laravel, routing (định tuyến) là cách framework quyết định URL nào sẽ gọi đến hàm/controller nào.

code 
// routes/web.php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return "Trang chủ";
});
