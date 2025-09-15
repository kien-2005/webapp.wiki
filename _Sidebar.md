> 1. Miêu tả

> Trong Laravel, migration dùng để tạo hoặc chỉnh sửa cấu trúc bảng trong database.


> 🔹 2. Code

> Tạo migration mới:

> php artisan make:migration add_phone_to_users_table --table=users


> Laravel sẽ tạo file trong database/migrations/. Nội dung mẫu như sau:

> <?php

> use Illuminate\Database\Migrations\Migration;
> use Illuminate\Database\Schema\Blueprint;
> use Illuminate\Support\Facades\Schema;

> return new class extends Migration {
>     public function up(): void
>     {
>         Schema::table('users', function (Blueprint $table) {
>             $table->string('phone')->nullable()->after('email');
>         });
>     }

>     public function down(): void
>     {
>         Schema::table('users', function (Blueprint $table) {
>             $table->dropColumn('phone');
>         });
>     }
> };


> up() → thêm cột phone sau cột email.

> nullable() → cho phép giá trị null (người dùng chưa nhập số).

> down() → rollback thì xóa cột phone.

> Chạy migration:

> php artisan migrate


> Rollback (nếu cần undo):

> php artisan migrate:rollback

> 🔹 3. Nhận xét

> ✔️ Ưu điểm:

> Dễ mở rộng bảng mà không phải viết SQL thủ công.

> Có thể rollback nếu làm sai.

> Giúp đồng bộ cấu trúc database giữa các môi trường (dev, test, production).

> ⚠️ Nhược điểm:

> Nếu migration quá nhiều, việc rollback dễ ảnh hưởng dữ liệu thật.

> Cần cẩn thận khi migrate trên môi trường production (có thể gây mất dữ liệu nếu drop bảng/column).