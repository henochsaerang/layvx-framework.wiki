LayVX menawarkan proses instalasi yang unik. Anda tidak mengunduh struktur folder yang "sudah jadi", melainkan membangunnya sendiri sesuai kebutuhan arsitektur aplikasi Anda.

## 1\. Persyaratan Sistem

LayVX didesain agar ringan dan kompatibel dengan sebagian besar lingkungan server modern.

  * **PHP**: Versi 7.4 atau lebih baru (Disarankan PHP 8.0+).
  * **Ekstensi PHP**:
      * `PDO` (Wajib, untuk koneksi database).
  * **Database**: MySQL atau MariaDB (Driver default yang didukung).

## 2\. Instalasi Framework

### Langkah 1: Clone Repositori

Unduh kode sumber (core) framework ke komputer lokal Anda:

```bash
git clone https://github.com/henochsaerang/layvx-framework nama-proyek-anda
cd nama-proyek-anda
```

Saat ini, folder proyek Anda hanya berisi folder `layvx/` (inti framework) dan beberapa file konfigurasi. Struktur aplikasi belum ada.

### Langkah 2: Memilih Arsitektur Proyek (Penting\!)

LayVX menyediakan perintah **Dynamic Scaffolding** untuk membangun struktur folder. Pilih **satu** dari empat opsi arsitektur berikut sesuai kebutuhan proyek Anda:

#### Opsi A: Standar MVC (Disarankan untuk Web Umum)

Struktur klasik Model-View-Controller. Cocok untuk sebagian besar aplikasi web.

```bash
layvx buat:mvc
```

*Membuat folder:* `app/Controllers`, `app/Models`, `views`.

#### Opsi B: Action-Domain-Responder (ADR)

Pola modern yang memisahkan logika per-endpoint HTTP. Cocok untuk API atau aplikasi dengan logika bisnis yang spesifik per rute.

```bash
layvx buat:adr
```

*Membuat folder:* `app/Actions`, `app/Domain`, `app/Responders`, `views`.

#### Opsi C: Domain-Driven Design (DDD)

Untuk aplikasi enterprise dengan logika bisnis yang sangat kompleks.

```bash
layvx buat:ddd
```

*Membuat folder:* `app/Domain`, `app/Application`, `app/Infrastructure`.

#### Opsi D: Minimal (Microservices)

Struktur paling dasar tanpa folder tambahan. Cocok untuk *microservice* sederhana atau kerangka belajar.

```bash
layvx buat:minimal
```

*Hanya membuat folder dasar:* `routes`, `public`, `database`, dll.

> **Catatan:** Setiap perintah di atas juga akan otomatis membuat file *boilerplate* penting seperti `public/index.php`, `routes/web.php`, dan `app/Providers/AppServiceProvider.php` yang disesuaikan dengan arsitektur pilihan Anda.

## 3\. Konfigurasi Lingkungan (.env)

Setelah struktur terbentuk, konfigurasikan koneksi database Anda.

1.  Salin file `.env` (jika belum ada) atau buat baru di *root* folder.
2.  Sesuaikan isinya:

<!-- end list -->

```ini
# Application Environment
# 'development' (Debug mode) atau 'production' (Live)
APP_ENV=development

# Database Connection
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_db_anda
DB_USERNAME=root
DB_PASSWORD=
```

## 4\. Menjalankan Aplikasi

Jalankan server pengembangan lokal bawaan LayVX:

```bash
layvx serve
```

Aplikasi Anda kini dapat diakses di `http://127.0.0.1:8000`.

## 5\. Mengganti Arsitektur (Reset)

Jika Anda salah memilih struktur atau ingin mengubah arsitektur (misal dari MVC ke ADR), Anda **harus menghapus** struktur lama terlebih dahulu.

**Cara Menghapus Struktur Lama:**
Gunakan perintah penghapusan yang sesuai dengan struktur yang sedang aktif:

  * `layvx buat:hapus_mvc`
  * `layvx buat:hapus_adr`
  * `layvx buat:hapus_ddd`
  * `layvx buat:hapus_minimal`

> **PERINGATAN:** Perintah hapus bersifat destruktif\! Perintah ini akan menghapus folder kode aplikasi (`app/Controllers`, `views`, dll) beserta isinya. Pastikan Anda sudah mem-backup kode Anda sebelum menjalankannya.

-----

*Lanjut ke [Bagian 3: Arsitektur & Konsep Inti]...*