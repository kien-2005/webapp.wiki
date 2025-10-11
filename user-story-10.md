# 🧑‍💻 AdminController – Xử lý xác thực đăng nhập quản trị viên

## 📄 Mô tả
Phương thức **`AuthLogin()`** có nhiệm vụ kiểm tra xem **admin** đã đăng nhập hay chưa.  
- Nếu **đã đăng nhập** (`Session` có `admin_id`) → chuyển hướng đến **dashboard**.  
- Nếu **chưa đăng nhập** → chuyển hướng về trang **admin login**.

---

## 💻 Code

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


<img width="192" height="120" alt="Ảnh chụp màn hình (267)" src="https://github.com/user-attachments/assets/de0943c4-364a-4ce4-a029-1022bcb3f2d6" />

