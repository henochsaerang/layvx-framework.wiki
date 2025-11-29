Setelah memahami filosofi di balik LayVX, langkah selanjutnya adalah menyiapkan lingkungan pengembangan Anda agar framework ini dapat berjalan dengan optimal.

## 1\. Persyaratan Sistem

LayVX didesain untuk berjalan di lingkungan PHP standar tanpa memerlukan manajer dependensi yang berat seperti Composer (meskipun kompatibel jika Anda ingin menambahkannya). Pastikan sistem Anda memenuhi syarat berikut:

  * **PHP**: Versi 7.4 atau lebih baru (Disarankan PHP 8.0+).
  * **Ekstensi PHP**:
      * `PDO` (Wajib, untuk koneksi database).
      * `Mbstring` (Disarankan, untuk manipulasi string).
  * **Database**: MySQL atau MariaDB (Driver default yang didukung).

## 2\. Instalasi Framework

Karena LayVX mengusung konsep *Minimal Setup*, proses instalasinya sedikit berbeda dari framework lain. Anda akan memulai dengan kerangka minimal, lalu "membangun" struktur folder menggunakan CLI.

### Langkah 1: Clone Repositori

Unduh kode sumber framework ke komputer lokal Anda menggunakan Git:

```bash
git clone https://github.com/henochsaerang/layvx-framework nama-proyek-anda
cd nama-proyek-anda
```

### Langkah 2: Membangun Struktur MVC (Penting\!)

Saat pertama kali di-*clone*, direktori proyek mungkin terlihat kosong atau hanya berisi folder inti. LayVX memiliki fitur **Self-Healing Structure** untuk membuat semua folder yang diperlukan.

Jalankan perintah berikut di terminal:

```bash
layvx buat:mvc
```

Perintah ini secara otomatis akan membuat:

  * Folder `app/Controllers`, `app/Models`, `app/Middleware`.
  * Folder `views`, `routes`, `public`, dan `database`.
  * File bootstrap penting: `index.php`, `.htaccess`, dan `routes/web.php`.
  * File `AppServiceProvider.php` untuk inisialisasi layanan inti.

> **Catatan:** Jika suatu saat Anda tidak sengaja menghapus folder penting, cukup jalankan perintah ini lagi untuk memulihkannya.

## 3\. Konfigurasi Lingkungan (.env)

LayVX menggunakan file `.env` untuk menyimpan konfigurasi sensitif yang tidak boleh dibagikan ke publik (seperti password database).

### Membuat File .env

Salin file contoh (jika ada) atau buat file baru bernama `.env` di *root* folder proyek Anda.

### Konfigurasi Database

Buka file `.env` dan sesuaikan dengan kredensial database lokal Anda:

```ini
# Application Environment
# Opsi: 'development' (tampilkan error lengkap) atau 'production' (sembunyikan error)
APP_ENV=development

# Database Connection
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database_anda
DB_USERNAME=root
DB_PASSWORD=password_anda
```

Pastikan Anda telah membuat database kosong di MySQL/MariaDB dengan nama yang sesuai (misal: `nama_database_anda`) sebelum melanjutkan.

## 4\. Struktur Direktori

Memahami struktur folder LayVX akan membantu Anda bekerja lebih cepat. Berikut adalah peta navigasi proyek Anda:

  * **`app/`**: Jantung aplikasi Anda.
      * `Commands/`: Berisi perintah CLI kustom (seperti `MakeController`).
      * `Controllers/`: Tempat logika pengendali request (dibuat otomatis).
      * `Core/`: Kode inti framework (Kernel, Router, Container). **Jangan ubah isi folder ini kecuali Anda tahu apa yang Anda lakukan.**
      * `Middleware/`: Filter HTTP (seperti autentikasi).
      * `Models/`: Class representasi tabel database.
  * **`config/`**: File konfigurasi aplikasi (misal: `database.php`, `app.php`).
  * **`database/`**:
      * `tabel/`: Berisi file migrasi untuk skema database.
  * **`public/`**: Folder yang dapat diakses publik. Berisi `index.php` (pintu masuk aplikasi) dan aset seperti CSS/JS/Gambar.
  * **`routes/`**: Definisi URL aplikasi Anda (file `web.php`).
  * **`storage/`**: Tempat penyimpanan file sementara, seperti cache view yang dikompilasi (`storage/framework/views`).
  * **`views/`**: File template HTML (View) aplikasi Anda.

## 5\. Menjalankan Aplikasi

Setelah instalasi dan konfigurasi selesai, Anda bisa menjalankan server pengembangan lokal bawaan LayVX:

```bash
layvx serve
```

Buka browser dan akses alamat yang muncul (biasanya `http://127.0.0.1:8000`). Jika Anda melihat halaman sambutan LayVX, selamat\! Instalasi Anda berhasil.

-----

*Lanjut ke [Bagian 3: Arsitektur & Konsep Inti]...*