Meskipun LayVX mendukung berbagai struktur folder (MVC, ADR, DDD), "mesin" utama yang menggerakkannya tetap sama. Memahami inti framework ini akan memudahkan Anda beradaptasi dengan arsitektur apa pun yang Anda pilih.

## 1\. Siklus Hidup Request (Request Lifecycle)

Tidak peduli apakah Anda menggunakan MVC atau ADR, setiap *request* yang masuk ke aplikasi LayVX melewati jalur yang konsisten:

1.  **Entry Point (`public/index.php`)**:
    Gerbang utama aplikasi. File ini dibuat secara otomatis saat Anda menjalankan perintah `buat:<struktur>`. File ini memuat *Environment Variables* (`.env`) dan mendaftarkan *Autoloader*.
2.  **Bootstrapping**:
      * **Service Container** diinisialisasi.
      * **Service Providers** (`config/app.php`) dimuat untuk menyiapkan layanan penting seperti Database dan Session.
3.  **Kernel Handling**:
      * Request dikirim ke `App\Core\Kernel`.
      * Kernel memindai **Router** untuk menemukan rute yang cocok dengan URL.
4.  **Middleware Pipeline**:
    Sebelum mencapai logika utama, request disaring melalui lapisan Middleware (misal: CSRF Protection atau Auth).
5.  **Execution (Perbedaan Arsitektur)**:
      * **MVC**: Router memanggil **Controller**.
      * **ADR**: Router memanggil **Action**.
      * **Minimal**: Router mengeksekusi **Closure** (Fungsi anonim).
6.  **Response**:
    Hasil eksekusi dikonversi menjadi objek `Response` dan dikirim kembali ke browser.

## 2\. Service Container

LayVX menggunakan **Dependency Injection Container** (`App\Core\Container`) untuk mengelola ketergantungan class secara otomatis.

### Cara Kerja

Anda tidak perlu melakukan `new Database()` secara manual. Cukup beri *type-hint* pada constructor class Anda, dan LayVX akan menyuntikkannya.

```php
use App\Core\Request;
use PDO;

class UserController {
    protected $db;

    // LayVX otomatis menyuntikkan koneksi Database dan Request saat class ini dipanggil
    public function __construct(PDO $db, Request $request) {
        $this->db = $db;
    }
}
```

## 3\. Routing System

Routing (`routes/web.php`) adalah peta aplikasi Anda. Karena LayVX mendukung multi-arsitektur, cara Anda mendefinisikan rute bisa bervariasi tergantung preferensi yang dihasilkan oleh *scaffolding*.

### Gaya Penulisan Rute

**1. Gaya MVC (Controller String)**
Digunakan saat Anda memilih struktur `buat:mvc`. Menggunakan format `Controller@method`.

```php
use App\Core\Route;

Route::get('/', 'HomeController@index');
Route::post('/user/simpan', 'UserController@store');
```

**2. Gaya ADR (Invokeable Class)**
Digunakan saat Anda memilih struktur `buat:adr`. Karena *Action* biasanya hanya memiliki satu tugas, Anda bisa memanggil nama class-nya saja (asumsi class tersebut memiliki method `__invoke`).

```php
Route::get('/profile', 'ShowProfileAction');
```

**3. Gaya Minimal (Closure)**
Digunakan untuk struktur `buat:minimal` atau logika sederhana.

```php
Route::get('/', function() {
    return "Selamat datang di LayVX!";
});
```

## 4\. Struktur Folder & Peranannya

LayVX mengorganisir kode Anda berdasarkan "Preset Arsitektur" yang Anda pilih saat instalasi. Berikut adalah panduan fungsi folder untuk masing-masing pola:

### A. Pola MVC (Model-View-Controller)

Struktur klasik yang memisahkan data, tampilan, dan logika pengendali.

  * **`app/Controllers`**: Menerima input, memproses logika, dan mengembalikan View.
  * **`app/Models`**: Berinteraksi dengan database.
  * **`views/`**: Template HTML.

### B. Pola ADR (Action-Domain-Responder)

Pola yang lebih modern, memecah Controller yang "gemuk" menjadi unit-unit kecil.

  * **`app/Actions`**: Logika untuk **satu** endpoint HTTP spesifik (misal: `LoginAction`).
  * **`app/Domain`**: Logika bisnis inti dan aturan aplikasi.
  * **`app/Responders`**: Bertugas menyusun respon HTTP (HTML/JSON) agar Action tetap bersih.

### C. Pola DDD (Domain-Driven Design)

Untuk aplikasi kompleks di mana logika bisnis adalah raja.

  * **`app/Domain`**: Entitas, Value Objects, dan logika bisnis murni (bebas dari framework).
  * **`app/Application`**: Service yang menghubungkan dunia luar dengan Domain.
  * **`app/Infrastructure`**: Implementasi teknis (Database, API External).

-----

*Lanjut ke [Bagian 4: Database & ORM]...*