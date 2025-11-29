Dalam LayVX, **View** bertanggung jawab untuk memisahkan logika aplikasi dari presentasi (HTML). Framework ini dilengkapi dengan **View Compiler** bawaan yang ringan namun ekspresif, terinspirasi dari sintaks Blade, yang mengubah kode template menjadi PHP murni yang dioptimalkan.

## 1\. Lokasi & Struktur View

Lokasi penyimpanan file view Anda bergantung pada arsitektur yang Anda pilih saat instalasi:

  * **MVC & ADR**: Folder `views/` dibuat secara otomatis. Ini adalah tempat standar untuk semua template HTML Anda.
  * **DDD & Minimal**: Secara default, folder `views/` **tidak dibuat** karena arsitektur ini sering digunakan untuk API (JSON only). Jika Anda ingin menyajikan HTML, silakan buat folder `views/` secara manual di *root* proyek.

Semua file view harus menggunakan ekstensi `.php`.

## 2\. Membuat View

Cara tercepat dan paling rapi untuk membuat view adalah menggunakan CLI.

### Perintah CLI

```bash
layvx buat:view profil.index
```

Perintah ini mendukung **notasi titik (dot notation)**.

  * Input: `profil.index`
  * Output: File `views/profil/index.php`

### Boilerplate Otomatis

File yang dihasilkan akan langsung berisi struktur pewarisan layout agar Anda tidak perlu mengetik ulang kerangka HTML dasar:

```php
@extends('layouts.app')

@section('content')
    <h1>Halaman Baru</h1>
    {{-- Konten Anda di sini --}}
@endsection
```

## 3\. Menampilkan View

Untuk merender view ke browser, kembalikan objek `Response` dari *Controller*, *Action*, atau *Route* Anda.

```php
use App\Core\Response;

// Cara 1: Menggunakan Class Response
return Response::view('home', ['nama' => 'LayVX User']);

// Cara 2: Menggunakan Helper Global (Lebih Ringkas)
return view('home', ['nama' => 'LayVX User']);
```

Data yang dikirim dalam array (parameter kedua) akan diekstrak menjadi variabel. Contoh di atas membuat variabel `$nama` tersedia di dalam view.

## 4\. Sintaks Templating (View Compiler)

LayVX menyediakan sintaks pintas (*syntactic sugar*) agar kode view Anda bersih dari tag PHP yang berantakan.

### Menampilkan Data (Echo)

  * **Aman (Escaped)**: Mencegah serangan XSS. Sama dengan `htmlspecialchars()`.

    ```html
    Halo, {{ $nama }}
    ```

  * **Mentah (Raw)**: Merender HTML apa adanya. Hati-hati menggunakan ini dengan input user\!

    ```html
    {!! $konten_html_artikel !!}
    ```

### Struktur Kontrol

Gunakan direktif `@` untuk logika alur, tanpa perlu membuka tag `<?php`.

**Kondisional:**

```html
@if ($role == 'admin')
    <button>Hapus</button>
@elseif ($role == 'editor')
    <button>Edit</button>
@else
    <span>Hanya Lihat</span>
@endif
```

**Perulangan:**

```html
<ul>
    @foreach ($users as $user)
        <li>{{ $user->username }}</li>
    @endforeach
</ul>
```

*(Tersedia juga `@for`, `@while`, dan `@end...`)*

### Komentar

Komentar ini tidak akan dirender ke HTML akhir (klien tidak bisa melihatnya lewat "View Source").

```html
{{-- Ini komentar rahasia untuk developer --}}
```

## 5\. Layout & Inheritance (Pewarisan)

Fitur ini memungkinkan Anda mendefinisikan kerangka halaman utama (Master Layout) dan menyuntikkan konten yang berbeda-beda dari setiap halaman (Child View).

### Langkah 1: Buat Master Layout

Buat file `views/layouts/app.php`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Aplikasi LayVX</title>
</head>
<body>
    <nav>Menu...</nav>

    <div class="container">
        {{-- Tempat konten halaman akan muncul --}}
        @yield('content')
    </div>

    <footer>Footer...</footer>
</body>
</html>
```

### Langkah 2: Gunakan di Halaman

Di file view halaman (misal `views/dashboard.php`):

```php
@extends('layouts.app')

@section('content')
    <h2>Dashboard</h2>
    <p>Selamat datang!</p>
@endsection
```

## 6\. Fitur Keamanan Khusus

### CSRF Protection (`@tuama`)

Setiap form HTML dengan metode `POST`, `PUT`, atau `DELETE` **wajib** memiliki token keamanan untuk mencegah serangan *Cross-Site Request Forgery*.

Gunakan direktif `@tuama` di dalam form Anda:

```html
<form method="POST" action="/update">
    @tuama  {{-- Wajib ada! --}}
    
    <input type="text" name="data">
    <button type="submit">Kirim</button>
</form>
```

*Compiler akan mengubahnya menjadi input hidden berisi token rahasia.*

## 7\. Caching & Performa

Untuk performa maksimal, LayVX mengompilasi file view `.php` Anda menjadi kode PHP murni dan menyimpannya di folder `storage/framework/views`.

Jika Anda mengubah logika View Compiler atau merasa tampilan tidak berubah meski kode sudah diedit, bersihkan cache dengan perintah:

```bash
layvx cache:clear
```

-----

*Lanjut ke [Bagian 6: LayVX Console (CLI)]...*