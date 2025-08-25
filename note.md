# ขั้นตอนการสร้าง About Controller และการกำหนด Route ใน Laravel

## 1. สร้าง Controller
ใช้คำสั่ง Artisan เพื่อสร้าง Controller ชื่อ `AboutController`

```sh
docker compose exec php php artisan make:controller AboutController
```

## 2. เพิ่มเมธอดใน Controller
เปิดไฟล์ `app/Http/Controllers/AboutController.php` แล้วเพิ่มเมธอด `index` ดังนี้:

```php
public function index()
{
    return 'This is the About page.';
}
```

## 3. กำหนด Route
เปิดไฟล์ `routes/web.php` แล้วเพิ่มโค้ดนี้:

```php
use App\Http\Controllers\AboutController;
Route::get('/about', [AboutController::class, 'index']);
```

## 4. ทดสอบ
เปิดเบราว์เซอร์ไปที่ http://localhost:8000/about จะเห็นข้อความ

```
This is the About page.
```
