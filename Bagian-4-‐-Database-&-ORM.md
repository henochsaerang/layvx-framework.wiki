LayVX menyediakan lapisan abstraksi database yang kuat namun ringan. Anda tidak perlu menulis query SQL mentah yang panjang dan rentan; cukup gunakan **Query Builder** atau **Model** yang disediakan untuk berinteraksi dengan database secara ekspresif.

## 1\. Koneksi Database

Koneksi database diatur secara terpusat di file `.env`. LayVX menggunakan **PDO (PHP Data Objects)** di balik layar, yang menjamin keamanan dari serangan *SQL Injection*.

Pastikan konfigurasi di `.env` sudah benar:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database_anda
DB_USERNAME=root
DB_PASSWORD=
```

Framework secara otomatis membuat koneksi *singleton* yang bisa diakses via `App\Core\App::getContainer()->resolve(PDO::class)` atau melalui helper model.

## 2\. Migrasi Database (Migrations)

Migrasi adalah seperti "version control" untuk database Anda. Alih-alih membuat tabel secara manual di phpMyAdmin, Anda mendefinisikannya dalam kode PHP.

### Membuat File Migrasi

Gunakan CLI untuk membuat file migrasi baru:

```bash
# Membuat tabel baru
layvx buat:tabel users

# Membuat file untuk menghapus tabel (rollback)
layvx buat:hapus_tabel users
```

File migrasi akan dibuat di direktori `database/tabel/`.

### Schema Builder

LayVX menyediakan helper `col()` yang intuitif untuk mendefinisikan kolom tabel.

**Contoh Migrasi (`CreateUsersTable`):**

```php
public function up() {
    $this->createTable('users', [
        col('id')->id(), // Primary Key Auto Increment
        col('username')->string(100)->notNullable()->unique(),
        col('email')->string(150)->notNullable()->unique(),
        col('password')->string(255)->notNullable(),
        col('role')->enum(['admin', 'user'])->default('user'),
        col('bio')->text()->nullable(),
        timestamps(), // Helper otomatis untuk created_at & updated_at
    ]);
}
```

### Menjalankan Migrasi

Untuk menerapkan perubahan ke database, jalankan:

```bash
layvx migrasi
```

Perintah ini akan mengeksekusi semua file migrasi yang belum pernah dijalankan sebelumnya.

## 3\. Model & ORM

Model adalah representasi PHP dari tabel database Anda.

### Membuat Model

Gunakan perintah generator untuk membuat class Model baru:

```bash
# Membuat Model saja
layvx buat:model Produk

# Membuat Model sekaligus file Migrasinya (-t)
layvx buat:model Produk -t
```

Secara default, file model akan dibuat di `app/Models/Produk.php`.

> **Catatan Arsitektur:** Jika Anda menggunakan struktur **ADR** atau **DDD**, Anda mungkin perlu memindahkan file Model ini ke folder `app/Domain` secara manual dan menyesuaikan *namespace*-nya.

### Konfigurasi Model

Secara default, LayVX menganggap nama tabel adalah bentuk jamak bahasa Inggris (plural) dari nama model (contoh: Model `User` -\> tabel `users`). Anda bisa mengubahnya:

```php
namespace App\Models;
use App\Core\Model;

class Produk extends Model {
    // Override nama tabel jika tidak mengikuti konvensi
    protected static $table = 'daftar_produk'; 

    // Kolom yang boleh diisi (Mass Assignment)
    protected static $fillable = ['nama', 'harga', 'stok'];
}
```

## 4\. Query Builder (CRUD)

Anda tidak perlu menulis `SELECT * FROM ...`. Gunakan metode fasih (*fluent interface*) dari Model.

### Mengambil Data (Read)

```php
// Ambil semua data
$users = User::all();

// Ambil satu data berdasarkan ID
$user = User::find(1);

// Query dengan filter (WHERE)
$admin = User::where('role', 'admin')->get();

// Chaining method kompleks
$activeUsers = User::query()
    ->where('is_active', 1)
    ->orderBy('created_at', 'DESC')
    ->limit(10)
    ->get();
```

### Menambah & Mengubah Data (Create & Update)

```php
// Tambah data baru (Mass Assignment)
User::create([
    'username' => 'henoch',
    'email' => 'henoch@unima.ac.id',
    'password' => password_hash('rahasia', PASSWORD_BCRYPT)
]);

// Update data via static method
User::update(1, ['username' => 'henoch_baru']);

// Update banyak data sekaligus
User::updateWhere('role', 'guest', ['status' => 'inactive']);
```

### Menghapus Data (Delete)

```php
User::delete(1); // Hapus user dengan ID 1
```

## 5\. Relasi Antar Model (Relationships)

Ini adalah fitur unik LayVX. Kami menggunakan istilah **Bahasa Indonesia** untuk mendefinisikan hubungan antar tabel, dan definisinya dilakukan secara statis agar lebih hemat memori.

### Definisi Relasi

Tambahkan method `defineRelationships` di dalam Model Anda.

**1. Satu Ke Banyak (One to Many)**
Contoh: Satu `Dosen` memiliki banyak `Mahasiswa`.

```php
// Di model Dosen.php
protected static function defineRelationships() {
    static::SatuKeBanyak('mahasiswa', Mahasiswa::class);
}
```

**2. Banyak Ke Satu (Many to One)**
Contoh: Banyak `Mahasiswa` dimiliki oleh satu `Dosen` (pembimbing).

```php
// Di model Mahasiswa.php
protected static function defineRelationships() {
    static::BanyakKeSatu('dosen', Dosen::class);
}
```

**3. Banyak Ke Banyak (Many to Many)**
Contoh: `Mahasiswa` mengambil banyak `Matakuliah`.

```php
// Di model Mahasiswa.php
protected static function defineRelationships() {
    // Parameter ke-3 (nama tabel pivot) opsional jika mengikuti konvensi abjad
    static::BanyakKeBanyak('matakuliah', Matakuliah::class, 'mahasiswa_matakuliah');
}
```

### Menggunakan Relasi (Eager Loading)

Untuk menghindari masalah N+1 Query (query berulang-ulang dalam loop), gunakan method `with()`:

```php
// Ambil semua dosen beserta data mahasiswanya dalam satu proses efisien
$dosen = Dosen::with('mahasiswa')->get();

foreach ($dosen as $d) {
    echo $d->nama;
    // Mengakses relasi yang sudah di-load
    // Perhatikan: relasi diakses lewat properti relationships
    foreach ($d->relationships['mahasiswa'] as $mhs) {
        echo " - " . $mhs->nama;
    }
}
```

-----

*Lanjut ke [Bagian 5: Views & Templating]...*