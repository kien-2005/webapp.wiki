🧩 1. Khái niệm

Phương thức GET trong RESTful API được dùng để lấy dữ liệu từ server.

Không làm thay đổi dữ liệu trên server.

Không có body trong request (thường chỉ dùng query parameters).

Trả về dữ liệu dạng JSON (hoặc XML, tùy API).
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Session;
use Illuminate\Support\Facades\Redirect;

class AdminController extends Controller
{
    public function AuthLogin()
    {
        $admin_id = Session::get('admin_id');
        if ($admin_id) {
            return Redirect::to('dashboard');
        } else {
            return Redirect::to('admin')->send();
        }
    }
}
##demo
<img width="1920" height="1200" alt="Ảnh chụp màn hình (267)" src="https://github.com/user-attachments/assets/95e74ad1-f5b5-490c-a075-7efdfda00a60" />


