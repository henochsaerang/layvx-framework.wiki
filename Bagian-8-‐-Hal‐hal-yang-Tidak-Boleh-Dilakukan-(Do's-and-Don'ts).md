LayVX memberikan kebebasan arsitektur yang luas, namun kebebasan ini datang dengan tanggung jawab. Bagian ini merangkum "Hukum Besi" yang harus dipatuhi untuk menjaga stabilitas sistem, terutama saat menggunakan fitur **Dynamic Scaffolding**.

## A. Manajemen Struktur & Arsitektur (KRITIS\!)

Fitur multi-arsitektur LayVX sangat kuat, tetapi juga destruktif jika disalahgunakan.

### 1\. Jangan Mencampuradukkan Perintah Struktur

  * **Dilarang:** Menjalankan perintah inisialisasi arsitektur baru di atas proyek yang sudah berjalan dengan arsitektur lain.
      * *Contoh Fatal:* Menjalankan `layvx buat:adr` padahal proyek sedang menggunakan struktur **MVC**.
  * **Risiko:** File *boilerplate* vital (seperti `index.php` dan `routes/web.php`) akan tertimpa paksa. Folder Anda akan menjadi "monster" hibrida (campuran `app/Controllers` dan `app/Actions`) yang membingungkan dan rawan error.
  * **Solusi:** Jika ingin berganti arsitektur, **wajib** hapus struktur lama terlebih dahulu menggunakan `layvx buat:hapus_<tipe_lama>`.

### 2\. Jangan Hapus Folder Struktur Secara Manual

  * **Dilarang:** Menghapus folder `app/Controllers` atau `app/Domain` secara manual lewat file explorer jika Anda berniat mereset proyek.
  * **Risiko:** Anda mungkin meninggalkan file konfigurasi atau *cache* yang tidak konsisten.
  * **Solusi:** Selalu gunakan perintah CLI `layvx buat:hapus_<tipe>` (misal: `buat:hapus_mvc`) untuk pembersihan yang aman dan tuntas.

## B. Penulisan Kode (Coding Style)

Kesalahan penulisan kode adalah penyebab utama error di LayVX. Perhatikan perbedaan sintaks framework ini dibandingkan framework lain.

### 3\. Jangan Mewarisi Class Controller (No Controller Inheritance)

Berbeda dengan framework lain, Controller atau Action di LayVX adalah class mandiri (Plain PHP Class).

  * **Dilarang:** Meng-*extend* class parent apa pun pada Controller/Action.
  * **Benar:**
    ```php
    namespace App\Controllers;
    // Tidak ada 'extends Controller'
    class HomeController {
        public function index() { ... }
    }
    ```
  * **Salah:** `class HomeController extends Controller { ... }`

### 4\. Perhatikan Namespace saat Memindahkan Model

Jika Anda menggunakan arsitektur **ADR** atau **DDD**, Anda sering kali memindahkan Model dari `app/Models` ke `app/Domain`.

  * **Dilarang:** Memindahkan file fisik tanpa mengubah baris `namespace` di dalam file tersebut.
  * **Risiko:** *Autoloader* tidak akan menemukan class tersebut (*Class Not Found*).
  * **Aturan:** Jika file ada di `app/Domain`, namespace harus `App\Domain`.

### 5\. Jangan Definisikan Relasi sebagai Method Biasa

Relasi database di LayVX didefinisikan secara statis (static) demi efisiensi memori.

  * **Dilarang:** Membuat method relasi instans (`public function posts() { ... }`).
  * **Benar:** Gunakan method `protected static function defineRelationships()`.

## C. Integritas Sistem (System Integrity)

### 6\. Jangan Menyentuh Folder `app/Core/`

Folder `app/Core` adalah **jantung** framework (Kernel, Router, ORM).

  * **Dilarang:** Mengedit file di folder ini.
  * **Risiko:** Aplikasi mati total. Perubahan Anda akan hilang saat framework di-*update*.

### 7\. Jangan Daftarkan Middleware "Hantu"

  * **Dilarang:** Menulis nama class di `$globalMiddleware` (file `Kernel.php`) padahal file fisiknya tidak ada.
  * **Risiko:** Aplikasi *crash* saat *booting*.

## D. Keamanan (Security)

### 8\. Jangan Gunakan `APP_ENV=development` di Live Server

  * **Dilarang:** Membiarkan mode debug aktif di server produksi.
  * **Risiko:** Menampilkan *Stack Trace* kode asli kepada publik saat terjadi error. Ini celah keamanan fatal.

### 9\. Jangan Lupa Token Form POST

  * **Dilarang:** Membuat form HTML dengan method `POST` tanpa helper `@tuama`.
  * **Risiko:** Request akan ditolak atau rentan serangan CSRF.

-----

Dengan mematuhi panduan ini, Anda memastikan bahwa fleksibilitas LayVX tidak berubah menjadi kerumitan yang tidak perlu. Selamat berkarya\!