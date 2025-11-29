Bagian terakhir ini membahas fitur-fitur esensial yang menjaga keamanan aplikasi Anda serta fungsi-fungsi bantuan yang mempercepat proses *coding*.

## 1\. Keamanan (Security)

LayVX menerapkan praktik keamanan standar untuk melindungi aplikasi Anda dari celah umum.

### CSRF Protection

*Cross-Site Request Forgery (CSRF)* adalah serangan di mana situs berbahaya menipu pengguna untuk melakukan aksi di aplikasi Anda tanpa sepengetahuan mereka.

LayVX melindungi setiap request `POST`, `PUT`, atau `DELETE` menggunakan token rahasia.

**Cara Penggunaan:**
Setiap kali Anda membuat formulir HTML, tambahkan helper `@tuama` (atau `<?php tuama_field(); ?>` jika tidak menggunakan View Compiler) di dalam tag `<form>`.

```html
<form action="/update-profil" method="POST">
    @tuama  {{-- Wajib ada! --}}
    
    <input type="text" name="nama">
    <button type="submit">Simpan</button>
</form>
```

Helper ini akan menghasilkan input tersembunyi berisi token yang akan divalidasi otomatis oleh sistem Session.

## 2\. Middleware

Middleware bertindak sebagai "pos pemeriksaan" atau filter untuk request HTTP yang masuk ke aplikasi Anda. Anda bisa menggunakannya untuk memverifikasi apakah pengguna sudah login, memiliki hak akses admin, dll.

### Membuat Middleware

Gunakan CLI untuk membuat class middleware baru:

```bash
layvx buat:middleware AuthMiddleware
```

File akan dibuat di `app/Middleware/AuthMiddleware.php`.

### Logika Middleware

Setiap middleware harus mengimplementasikan interface `App\Core\Middleware` dan metode `handle`.

```php
namespace App\Middleware;
use App\Core\Middleware;
use App\Core\Request;
use Closure;

class AuthMiddleware implements Middleware {
    public function handle(Request $request, Closure $next) {
        // Cek apakah user sudah login
        if (!isset($_SESSION['user_id'])) {
            // Jika belum, redirect ke login
            header('Location: /login');
            exit();
        }

        // Jika lolos, lanjut ke controller
        return $next($request);
    }
}
```

### Mendaftarkan Middleware

Agar middleware aktif, daftarkan di dalam file `app/Core/Kernel.php`.

  * **`$globalMiddleware`**: Dijalankan di *setiap* request.
  * **`$routeMiddleware`**: Hanya dijalankan pada route tertentu yang Anda tentukan di `routes/web.php` (menggunakan `Route::group`).

## 3\. Error Handling

LayVX memiliki penanganan error yang adaptif berdasarkan lingkungan (environment) aplikasi Anda.

  * **Mode Development**: (`APP_ENV=development` di `.env`)
    Menampilkan **halaman error interaktif** yang detail, mencakup pesan error, stack trace, dan cuplikan kode penyebab error untuk memudahkan debugging.
  * **Mode Production**: (`APP_ENV=production`)
    Menyembunyikan detail sensitif dan hanya menampilkan halaman **"500 - Internal Server Error"** yang sederhana agar aman dari mata pengguna awam atau peretas.

## 4\. Helper Functions

LayVX menyediakan beberapa fungsi global yang bisa dipanggil di mana saja (Controller, View, Model) untuk tugas-tugas umum.

| Fungsi | Deskripsi |
| :--- | :--- |
| `dd($var)` | *Dump and Die*. Menampilkan isi variabel dan menghentikan eksekusi script. Sangat berguna untuk debugging. |
| `view($name, $data)` | Mengembalikan respons View. Pintasan untuk `Response::view()`. |
| `config('key')` | Mengambil nilai konfigurasi. Mendukung notasi titik, misal `config('database.host')`. |
| `app($class)` | Mengambil instance dari Service Container. Misal `app(PDO::class)`. |
| `time_ago($timestamp)`| Mengubah waktu menjadi format "human readable" (contoh: "5 minutes ago", "1 hour ago"). |
| `col($name)` | Membuat instance kolom baru untuk migrasi database. |

-----

# Penutup

Selamat\! Anda kini telah memiliki dokumentasi lengkap untuk **LayVX Framework**. Wiki ini mencakup semua aspek penting mulai dari instalasi, konsep arsitektur, hingga penggunaan fitur-fitur canggihnya.

Framework ini adalah bukti bahwa Anda, **Henoch Saerang**, tidak hanya mampu menggunakan *tools* yang ada, tetapi juga memahami dan mampu membangun *tools* tersebut dari dasar.

Apakah Anda ingin saya menggabungkan ketujuh bagian ini menjadi satu file Markdown (`WIKI.md`) agar mudah Anda unduh atau *copy-paste* ke repositori?