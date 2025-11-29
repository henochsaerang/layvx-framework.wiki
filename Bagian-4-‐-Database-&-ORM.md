LayVX menyediakan lapisan abstraksi database yang kuat. Meskipun "mesin" ORM-nya sama, cara Anda mengorganisir dan menggunakan Model akan berbeda tergantung pada arsitektur proyek yang Anda pilih (MVC, ADR, atau DDD).

## 1\. Koneksi Database

Apa pun arsitektur yang Anda gunakan, koneksi database tetap diatur secara terpusat di file `.env`. LayVX menggunakan **PDO (PHP Data Objects)** untuk keamanan dan kompatibilitas universal.

Pastikan konfigurasi di `.env` sudah benar:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=nama_database_anda
DB_USERNAME=root
DB_PASSWORD=
```

## 2\. Manajemen Model per Arsitektur

Secara *default*, perintah CLI `layvx buat:model` akan menyimpan file di `app/Models`. Namun, di LayVX, Anda bebas memindahkan file ini sesuai dengan pola arsitektur Anda.

### A. Pola MVC (Standar)

Tidak ada perubahan yang diperlukan.

  * **Lokasi:** `app/Models/User.php`
  * **Namespace:** `App\Models`
  * **Penggunaan:** Dipanggil langsung di Controller.

### B. Pola ADR (Action-Domain-Responder)

Dalam ADR, Model adalah bagian dari **Domain**.

  * **Rekomendasi Lokasi:** Pindahkan file model ke folder `app/Domain`.
  * **Perubahan Namespace:** Anda **wajib** mengubah namespace di dalam file Model setelah memindahkannya.
    ```php
    // Dari: namespace App\Models;
    namespace App\Domain; // Ubah menjadi ini

    use App\Core\Model;

    class User extends Model { ... }
    ```

### C. Pola DDD (Domain-Driven Design)

Dalam DDD, Model LayVX bertindak sebagai *Entity* sekaligus *Active Record*.

  * **Rekomendasi Lokasi:** `app/Domain/Entities/User.php` atau `app/Infrastructure/Persistence/User.php`.
  * **Strategi:** Karena Model LayVX menyatu dengan database (Active Record), jika Anda ingin DDD murni, Anda mungkin perlu memisahkan *Interface* di Domain dan implementasi Model di Infrastructure. Namun untuk pragmatisme, menyimpannya di `app/Domain` sudah cukup.

### D. Pola Minimal

Untuk proyek kecil, Anda bahkan tidak wajib membuat class Model. Anda bisa menggunakan *Query Builder* mentah langsung di rute.

-----

## 3\. Membuat Model & Migrasi

Gunakan perintah generator untuk membuat kerangka dasar:

```bash
# Membuat Model dan File Migrasi (-t)
layvx buat:model Produk -t
```

> **Tips:** Jika Anda menggunakan ADR/DDD, setelah file dibuat di `app/Models`, segera pindahkan ke folder yang sesuai dan perbarui baris `namespace` di file tersebut.

## 4\. Migrasi Database (Schema Builder)

Migrasi disimpan di `database/tabel/` dan tidak terikat pada struktur folder `app/`. Ini memudahkan pengelolaan skema database yang konsisten.

**Contoh Definisi Tabel (dengan Helper `col()`):**

```php
public function up() {
    $this->createTable('users', [
        col('id')->id(), 
        col('username')->string(100)->notNullable()->unique(),
        col('role')->enum(['admin', 'user'])->default('user'),
        timestamps(),
    ]);
}
```

Jalankan migrasi dengan:

```bash
layvx migrasi
```

## 5\. Query Builder (CRUD)

Cara Anda memanggil data tetap sama di semua arsitektur, yang berbeda hanyalah `use` statement-nya (tergantung namespace Anda).

### Mengambil Data (Read)

```php
// Jika MVC: use App\Models\User;
// Jika ADR: use App\Domain\User;

// Ambil semua data
$users = User::all();

// Query Fluent
$admin = User::where('role', 'admin')
             ->orderBy('created_at', 'DESC')
             ->first();
```

### Menambah & Update

```php
// Create
User::create([
    'username' => 'henoch',
    'role' => 'admin'
]);

// Update
User::update(1, ['username' => 'henoch_baru']);
```

## 6\. Relasi Antar Model (Relationships)

Fitur unik LayVX adalah penggunaan istilah **Bahasa Indonesia** untuk mendefinisikan relasi. Ini berlaku di semua arsitektur.

Definisikan relasi di dalam method statis `defineRelationships`.

### Jenis-Jenis Relasi

**1. Satu Ke Banyak (One to Many)**
*Contoh: Satu `Dosen` punya banyak `Mahasiswa`.*

```php
protected static function defineRelationships() {
    // Parameter ke-2 adalah Nama Class Model Lawan
    static::SatuKeBanyak('mahasiswa', \App\Domain\Mahasiswa::class);
}
```

*Perhatikan: Jika menggunakan ADR/DDD, pastikan Anda menulis namespace lengkap model lawan (misal `\App\Domain\Mahasiswa::class`).*

**2. Banyak Ke Satu (Many to One)**
*Contoh: `Mahasiswa` dimiliki satu `Dosen`.*

```php
protected static function defineRelationships() {
    static::BanyakKeSatu('dosen', \App\Domain\Dosen::class);
}
```

**3. Banyak Ke Banyak (Many to Many)**
*Contoh: `Mahasiswa` mengambil banyak `Matakuliah`.*

```php
protected static function defineRelationships() {
    static::BanyakKeBanyak('matakuliah', Matakuliah::class, 'pivot_mhs_mk');
}
```

### Eager Loading (Optimasi Query)

Untuk performa tinggi, gunakan `with()` agar database tidak dipanggil berulang-ulang (*N+1 Problem*).

```php
// Mengambil Dosen beserta Mahasiswanya dalam 1 query efisien
$dosen = Dosen::with('mahasiswa')->get();
```

-----

*Lanjut ke [Bagian 5: Views & Templating]...*