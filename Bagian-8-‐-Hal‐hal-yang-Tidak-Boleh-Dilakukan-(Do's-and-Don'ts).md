LayVX dirancang dengan filosofi kesederhanaan, namun memiliki aturan ketat yang harus dipatuhi agar aplikasi berjalan stabil. Bagian ini merangkum "Hukum Besi" yang mencakup batasan sistem dan gaya penulisan kode (*coding style*).

## A. Penulisan Kode (Coding Style)

Kesalahan penulisan kode adalah penyebab utama error di LayVX. Perhatikan perbedaan sintaks framework ini dibandingkan framework lain.

### 1\. Jangan Mewarisi Class Controller (No Controller Inheritance)

Berbeda dengan framework lain, Controller di LayVX adalah class mandiri (Plain PHP Class).

  * **Dilarang:** Meng-extend class parent apa pun pada Controller.
  * **Benar:**
    ```php
    namespace App\Controllers;
    // Tidak ada 'extends Controller'
    class HomeController {
        public function index() { ... }
    }
    ```
  * **Salah:**
    ```php
    class HomeController extends Controller { ... } // Error: Class not found
    ```

### 2\. Jangan Definisikan Relasi Model sebagai Method Biasa

Di LayVX, relasi database didefinisikan secara statis di dalam method khusus `defineRelationships`, bukan sebagai method instance yang mengembalikan objek.

  * **Dilarang:** Membuat method relasi seperti gaya Eloquent/Laravel (`return $this->hasMany...`).
  * **Benar:**
    ```php
    // app/Models/Dosen.php
    protected static function defineRelationships() {
        // Definisikan semua relasi di sini menggunakan helper statis
        static::SatuKeBanyak('mahasiswa', Mahasiswa::class);
    }
    ```
  * **Salah:**
    ```php
    public function mahasiswa() {
        return $this->hasMany(Mahasiswa::class); // INI TIDAK AKAN BERJALAN
    }
    ```

### 3\. Jangan Gunakan `@csrf`, Gunakan `@tuama`

View Compiler LayVX menggunakan terminologi lokal.

  * **Dilarang:** Menggunakan syntax `@csrf` di file View.
  * **Benar:** Gunakan `@tuama` di dalam form.
  * **Salah:** `<form> @csrf ... </form>` (Token tidak akan ter-generate).

### 4\. Jangan Lupa `Namespace` yang Tepat

LayVX menggunakan standar PSR-4 sederhana via `autoloader.php`.

  * **Dilarang:** Membuat class di folder `app/` tanpa namespace `App\...`.
  * **Aturan:**
      * File di `app/Controllers` -\> `namespace App\Controllers;`
      * File di `app/Models` -\> `namespace App\Models;`
      * File di `app/Middleware` -\> `namespace App\Middleware;`

## B. Konvensi Penamaan (Naming Conventions)

LayVX mengandalkan pola nama untuk fitur *auto-wiring* dan *auto-discovery*.

### 5\. Taati Suffix dan Casing

  * **Dilarang:**
      * Membuat Controller tanpa akhiran `Controller` (contoh: `Produk.php` salah).
      * Membuat nama tabel sembarangan tanpa konfigurasi Model.
  * **Aturan:**
      * **Controller:** PascalCase + Suffix `Controller` (e.g., `UserController`).
      * **Model:** Singular PascalCase (e.g., `User`).
      * **Tabel Database:** Plural Snake\_case (e.g., `users`).
      * *Tips: Jika nama tabel Anda berbeda, wajib definisikan `protected static $table = 'nama_tabel';` di Model.*

## C. Integritas Sistem (System Integrity)

Aturan ini berkaitan dengan menjaga kestabilan *core* framework.

### 6\. Jangan Menyentuh Folder `app/Core/`

Folder `app/Core` adalah **jantung** dari framework ini (Kernel, Router, ORM, Container).

  * **Dilarang:** Mengedit, menghapus, atau memindahkan file di dalam folder ini.
  * **Risiko:** Aplikasi Anda bisa mati total (*Fatal Error*). Jika framework LayVX mendapat pembaruan, perubahan manual Anda akan tertimpa.

### 7\. Hati-hati dengan Perintah `buat:reset_mvc`

Ini adalah tombol "Self-Destruct".

  * **Dilarang:** Menjalankan `layvx buat:reset_mvc` di proyek yang sudah berisi kode kerja.
  * **Risiko:** Perintah ini **MENGHAPUS** seluruh folder Controllers, Models, Views, Routes, dan Database Migrations, lalu me-reset ke kondisi kosong. Data kode Anda akan hilang permanen.

### 8\. Jangan Daftarkan Middleware "Hantu"

  * **Dilarang:** Menulis nama class di properti `$globalMiddleware` (di `Kernel.php`) padahal file middleware-nya tidak ada.
  * **Risiko:** Aplikasi akan *crash* saat booting karena Kernel gagal memuat class.

## D. Keamanan (Security)

### 9\. Jangan Gunakan `APP_ENV=development` di Live Server

  * **Dilarang:** Membiarkan mode development aktif saat aplikasi sudah online (Production).
  * **Risiko:** LayVX menampilkan **Stack Trace** dan potongan kode asli saat error. Ini informasi vital bagi peretas. Selalu ubah ke `production`.

### 10\. Jangan Lupa Token Form POST

  * **Dilarang:** Membuat form HTML dengan method `POST` tanpa `@tuama`.
  * **Risiko:** Request akan dianggap tidak valid atau rentan serangan CSRF.

-----

Dengan mematuhi panduan "Do's and Don'ts" ini, pengalaman pengembangan Anda dengan LayVX akan jauh lebih mulus dan bebas dari *bug* yang tidak perlu.