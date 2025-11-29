LayVX hadir dengan alat bantu baris perintah (*Command Line Interface*) yang disebut **LayVX Console**. Alat ini dirancang untuk mempercepat alur kerja pengembangan Anda dengan mengotomatisasi tugas-tugas berulang, seperti membuat file, menjalankan server, atau mengelola database.

## 1\. Cara Penggunaan

Jika Anda menggunakan Windows dan telah menginstal LayVX dengan benar, Anda dapat menjalankan perintah langsung dari terminal (Command Prompt, PowerShell, atau Git Bash) di dalam folder proyek Anda.

**Sintaks Dasar:**

```bash
layvx <perintah> [argumen] [opsi]
```

> **Catatan:** Tidak perlu mengetik `php` di depannya. LayVX menyediakan *wrapper* cerdas yang memudahkan pengetikan perintah.

Untuk melihat daftar semua perintah yang tersedia, cukup ketik:

```bash
layvx help
```

## 2\. Generator Code (Membuat File)

Jangan membuang waktu menyalin-tempel file untuk membuat class baru. Gunakan perintah generator berikut:

### Membuat Controller

Membuat file Controller baru di `app/Controllers`.

```bash
layvx buat:controller User
```

*Hasil:* `app/Controllers/UserController.php` (Nama otomatis disesuaikan menjadi PascalCase dan ditambahkan akhiran 'Controller').

### Membuat Model

Membuat file Model baru di `app/Models`.

```bash
# Membuat Model saja
layvx buat:model Produk

# Membuat Model DAN file Migrasi tabelnya (-t)
layvx buat:model Produk -t
```

*Hasil:* `app/Models/Produk.php` (dan file migrasi jika opsi `-t` digunakan).

### Membuat View

Membuat file View kosong di folder `views`. Mendukung notasi titik untuk sub-folder.

```bash
layvx buat:view admin.dashboard
```

*Hasil:* `views/admin/dashboard.php`.

### Membuat Middleware

Membuat kerangka Middleware baru di `app/Middleware`.

```bash
layvx buat:middleware AuthMiddleware
```

*Hasil:* `app/Middleware/AuthMiddleware.php`.

## 3\. Manajemen Database

Perintah untuk mengelola skema database Anda.

### Membuat Migrasi Tabel

Membuat file migrasi baru di `database/tabel` untuk membuat (`create`) atau menghapus (`drop`) tabel.

```bash
# Untuk membuat tabel baru
layvx buat:tabel users

# Untuk membuat migrasi penghapusan tabel
layvx buat:hapus_tabel users
```

### Menjalankan Migrasi

Mengeksekusi file migrasi yang belum dijalankan (pending) ke database.

```bash
layvx migrasi
```

Perintah ini akan membaca folder `database/tabel`, membandingkannya dengan tabel `migrations` di database, dan hanya menjalankan file yang baru.

## 4\. Utilitas Proyek

Perintah unik untuk mengelola siklus hidup dan struktur proyek LayVX.

### Menjalankan Server Lokal

Cara termudah untuk melihat aplikasi Anda tanpa mengonfigurasi Apache/Nginx.

```bash
layvx serve

# Menentukan port khusus
layvx serve --port=9000
```

Aplikasi akan dapat diakses di `http://127.0.0.1:8000` (default).

### Self-Healing Structure (Fitur Unik\!)

Fitur andalan LayVX yang memungkinkan perbaikan struktur folder secara otomatis.

  * **`layvx buat:mvc`**: Memindai folder proyek dan membuat folder/file inti (seperti `routes/web.php`, `public/index.php`) jika hilang.
  * **`layvx buat:reset_mvc`**: **PERINGATAN\!** Perintah ini akan menghapus seluruh folder MVC (`app`, `views`, `routes`, dll) dan membuatnya ulang dari nol. Berguna untuk *factory reset* saat belajar atau memulai proyek bersih.
  * **`layvx buat:hapus_mvc`**: Menghapus seluruh struktur MVC, menyisakan folder proyek yang hampir kosong.

### Membersihkan Cache

LayVX menyimpan file view yang telah dikompilasi untuk performa. Jika Anda mengubah logika View Compiler atau mengalami masalah tampilan yang "nyangkut", bersihkan cache:

```bash
layvx cache:clear
```

-----

*Lanjut ke [Bagian 7: Keamanan & Utilities]...*