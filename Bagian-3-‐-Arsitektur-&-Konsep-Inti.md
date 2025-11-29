Memahami bagaimana LayVX bekerja di balik layar akan membuat Anda menjadi pengembang yang lebih efektif. Meskipun framework ini ringkas, arsitekturnya mengikuti standar industri yang kuat.

## 1\. Siklus Hidup Request (Request Lifecycle)

Setiap kali seseorang membuka aplikasi Anda di browser, serangkaian langkah sistematis terjadi. Inilah perjalanan sebuah *Request* di LayVX:

1.  **Entry Point (`public/index.php`)**: Semua request diarahkan ke file ini oleh server (via `.htaccess`). File ini memuat *autoloader* dan memulai aplikasi.
2.  **Bootstrapping**:
      * Memuat variabel lingkungan dari `.env` menggunakan `App\Core\Env`.
      * Membuat `Service Container` dan mendaftarkan `Service Providers` (seperti koneksi Database).
      * Mendaftarkan *Error Handler* global.
3.  **Kernel Handling**:
      * `Request` ditangkap dan dikirim ke `App\Core\Kernel`.
      * Kernel memeriksa rute yang cocok melalui `Router`.
4.  **Middleware Pipeline**: Jika rute memiliki middleware (misal: pengecekan login), request akan disaring terlebih dahulu.
5.  **Controller Action**: Jika lolos, method di Controller yang sesuai akan dijalankan.
6.  **Response**: Controller mengembalikan objek `Response` (biasanya berupa View HTML atau JSON), yang kemudian dikirim kembali ke browser pengguna.

## 2\. Service Container

LayVX menggunakan pola **Dependency Injection Container** yang kuat di `App\Core\Container`. Ini adalah "kotak ajaib" yang mengelola dependensi kelas Anda.

### Cara Kerja

Anda tidak perlu repot membuat objek secara manual dengan `new ClassName()`. Jika Controller Anda membutuhkan class lain (misalnya `Request` atau `PDO`), cukup tuliskan di konstruktor atau method, dan LayVX akan menyuntikkannya otomatis (*Auto-wiring*).

**Contoh Manual Binding (di ServiceProvider):**

```php
// Mengikat interface ke implementasi konkret
$this->container->bind('App\Core\UserInterface', 'App\Core\UserRepository');

// Mengikat Singleton (hanya dibuat satu kali)
$this->container->singleton(PDO::class, function() {
    return new PDO(...);
});
```

**Cara Mengakses Container:**
Anda bisa mengakses container dari mana saja menggunakan facade statis:

```php
$container = \App\Core\App::getContainer();
$db = $container->resolve(PDO::class);
```

## 3\. Service Providers

Service Provider adalah tempat sentral untuk melakukan konfigurasi aplikasi saat *booting*. File utamanya adalah `App\Providers\AppServiceProvider.php`.

Di sinilah Anda mendaftarkan binding ke Service Container. Framework LayVX secara otomatis memuat provider yang terdaftar di `config/app.php`.

## 4\. Routing System

Routing di LayVX bertugas menghubungkan URL dengan logika kode Anda. Definisi rute disimpan di `routes/web.php`.

### Definisi Dasar

Gunakan class `Route` untuk mendefinisikan rute:

```php
use App\Core\Route;

// GET Request
Route::get('/', function() {
    return 'Halo Dunia!';
});

// Mengarah ke Controller
Route::get('/profil', ['ProfilController', 'index']);

// POST Request
Route::post('/simpan', ['ProfilController', 'store']);
```

### Parameter Rute

Anda bisa menangkap segmen URL dinamis menggunakan kurung kurawal `{}`. Nilai ini akan diteruskan ke parameter fungsi Anda.

```php
// URL: /user/42
Route::get('/user/{id}', function($id) {
    return "User ID: " . $id;
});
```

### Route Groups & Middleware

Anda dapat mengelompokkan rute untuk menerapkan atribut yang sama, seperti middleware:

```php
Route::group(['middleware' => 'auth'], function($router) {
    $router->get('/dashboard', ['DashboardController', 'index']);
    $router->get('/settings', ['SettingsController', 'index']);
});
```

Dalam contoh di atas, `/dashboard` dan `/settings` hanya bisa diakses jika melewati middleware `auth`.

-----

*Lanjut ke [Bagian 4: Database & ORM]...*