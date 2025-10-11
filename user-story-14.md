🧩 1. Khái niệm

Phương thức POST trong RESTful API dùng để tạo mới dữ liệu trên server.

Dữ liệu được gửi trong body của request (thường ở dạng JSON).

Khi tạo thành công, server trả về HTTP status code 201 (Created).

POST thường đi kèm với xác thực (token, API key, v.v…).
2 code 
Route::post('/admin-dashboard', [AdminController::class, 'dashboard']);
Route::post('/tim-kiem', [HomeController::class, 'search']);
Route::post('/save-category-product', [CategoryProduct::class, 'save_category_product']);
Route::post('/update-category-product/{category_product_id}', [CategoryProduct::class, 'update_category_product']);
Route::post('/save-product', [ProductController::class, 'save_product']);
Route::post('/update-product/{product_id}', [ProductController::class, 'update_product']);

// -------------------- CART --------------------
Route::post('/update-cart-quantity', [CartController::class, 'update_cart_quantity']);
Route::post('/save-cart', [CartController::class, 'save_cart'])