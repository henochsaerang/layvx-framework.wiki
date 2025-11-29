Dalam arsitektur MVC, **View** bertanggung jawab untuk segala hal yang dilihat oleh pengguna. LayVX memisahkan logika aplikasi (Controller) dari logika presentasi (View) secara tegas. File view Anda disimpan di direktori `views/` dan menggunakan ekstensi `.php`.

LayVX dilengkapi dengan **View Compiler** bawaan yang memungkinkan Anda menulis kode HTML yang bersih, dinamis, dan modular tanpa kerumitan kode PHP native yang berantakan.

## 1\. Membuat View

Cara tercepat untuk membuat file view baru adalah menggunakan CLI LayVX.

### Perintah CLI

```bash
layvx buat:view profil.index
```

Perintah di atas akan membuat file di `views/profil/index.php`. LayVX mendukung **notasi titik (dot notation)**, di mana titik `.` akan diterjemahkan menjadi pemisah folder (garis miring `/`).

### Struktur File

File view yang dibuat secara otomatis akan berisi kerangka dasar yang siap digunakan, termasuk pewarisan layout:

```php
@extends('layouts.app')

@section('content')
    <h1>Halaman Baru</h1>
    <p>Ini adalah konten dari view Anda.</p>
@endsection
```

## 2\. Menampilkan View

Untuk menampilkan view kepada pengguna, Anda biasanya mengembalikannya dari dalam Controller atau Route menggunakan helper `Response::view()`.

```php
use App\Core\Response;

public function index() {
    $data = [
        'nama' => 'Henoch',
        'hobi' => ['Coding', 'Musik']
    ];
    
    // Memuat view 'home' dan mengirimkan array $data
    return Response::view('home', $data);
}
```

Data yang dikirimkan akan diekstrak menjadi variabel. Pada contoh di atas, Anda bisa mengakses `$nama` dan `$hobi` langsung di dalam file view.

## 3\. Sintaks Templating

View Compiler LayVX menyediakan sintaks pintas yang ekspresif untuk struktur kontrol PHP umum.

### Menampilkan Data (Echo)

  * **Aman (Escaped)**: Gunakan kurung kurawal ganda untuk mencegah serangan XSS. Ini setara dengan `htmlspecialchars`.

    ```html
    Halo, {{ $nama }}
    ```

  * **Raw (Unescaped)**: Gunakan tanda seru jika Anda ingin merender HTML mentah (hati-hati dengan input user\!).

    ```html
    {!! $konten_html !!}
    ```

### Struktur Kontrol

Anda dapat menggunakan direktif berikut untuk menggantikan sintaks PHP yang verbose:

**Kondisional (If Statements):**

```html
@if ($nilai > 90)
    <p>Luar Biasa!</p>
@elseif ($nilai > 75)
    <p>Bagus</p>
@else
    <p>Cukup</p>
@endif
```

**Perulangan (Loops):**

```html
<ul>
    @foreach ($users as $user)
        <li>{{ $user->nama }}</li>
    @endforeach
</ul>

{{-- Tersedia juga @for dan @while --}}
```

### Komentar

Komentar ini tidak akan muncul di HTML akhir (berbeda dengan komentar HTML \`\`).

```html
{{-- Ini komentar rahasia yang hanya terlihat di kode sumber --}}
```

## 4\. Layout & Inheritance

Fitur paling kuat dari View Compiler adalah kemampuan mewarisi layout utama. Ini mencegah Anda mengulang kode header/footer di setiap halaman.

### Mendefinisikan Layout Utama

Buat file `views/layouts/app.php` (misalnya):

```html
<!DOCTYPE html>
<html>
<head>
    <title>Aplikasi Saya</title>
</head>
<body>
    <nav>Menu Navigasi...</nav>

    <div class="container">
        {{-- Area ini akan diisi oleh child view --}}
        @yield('content')
    </div>

    <footer>Copyright 2025</footer>
</body>
</html>
```

### Mewarisi Layout (Child View)

Di view halaman spesifik Anda, gunakan `@extends` dan `@section`:

```php
@extends('layouts.app')

@section('content')
    <h2>Halaman Dashboard</h2>
    <p>Selamat datang di dashboard!</p>
@endsection
```

Saat dirender, konten di dalam `@section('content')` akan disuntikkan ke tempat `@yield('content')` berada di layout utama.

## 5\. Keamanan & Helper Khusus

LayVX menyediakan direktif khusus untuk keamanan form.

### CSRF Protection

Setiap form HTML dengan metode POST **wajib** menyertakan token CSRF untuk keamanan. Gunakan direktif `@tuama` di dalam tag `<form>` Anda:

```html
<form method="POST" action="/simpan">
    @tuama
    <input type="text" name="data">
    <button type="submit">Kirim</button>
</form>
```

Direktif `@tuama` akan dikompilasi menjadi input hidden berisi token keamanan: `<input type="hidden" name="tuama_token" value="...">`.

## 6\. Aset (CSS & JS)

Simpan file aset statis Anda (CSS, JavaScript, Gambar) di dalam folder `public/`.
Anda bisa memanggilnya di view menggunakan path absolut atau relatif terhadap root web:

```html
<link rel="stylesheet" href="/assets/css/style.css">
<script src="/assets/js/app.js"></script>
```

-----

*Lanjut ke [Bagian 6: LayVX Console (CLI)]...*