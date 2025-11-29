## Selamat Datang di LayVX

**LayVX** adalah sebuah *framework* PHP modern yang dirancang untuk menjadi fleksibel, cepat, dan ekspresif. Berbeda dengan framework tradisional yang sering memaksakan satu pola arsitektur, LayVX hadir sebagai **Multi-Architecture Framework**.

Dibangun dari nol (*from scratch*) tanpa bergantung pada *library* pihak ketiga yang berat, framework ini memberikan kendali penuh kepada pengembang untuk menentukan struktur aplikasi mereka—mulai dari **MVC** standar, **ADR**, **DDD**, hingga struktur **Minimalis** untuk *microservices*.

---

## Tentang Pembuat

Framework ini dikembangkan dan dipelihara oleh:

> **Henoch Saerang**
> *Mahasiswa Teknik Informatika*
> **Universitas Negeri Manado (UNIMA)**

Proyek ini merupakan wujud eksplorasi mendalam dalam rekayasa perangkat lunak, menggabungkan konsep-konsep pemrograman tingkat lanjut (seperti *Dependency Injection*, *Reflection*, dan *Dynamic Scaffolding*) untuk menciptakan alat pengembangan yang efisien dan edukatif.

---

## Filosofi

LayVX dibangun dengan tiga prinsip utama:

1.  **Fleksibilitas Mutlak (Absolute Flexibility)**: Tidak ada satu ukuran untuk semua. Aplikasi kecil tidak membutuhkan kompleksitas DDD, dan aplikasi besar tidak cukup dengan struktur minimal. LayVX beradaptasi dengan kebutuhan proyek Anda.
2.  **Kemandirian (Independence)**: Framework ini meminimalkan ketergantungan eksternal. Fitur inti seperti *Routing*, *Container*, dan *ORM* ditulis menggunakan fitur *native* PHP yang optimal, menjadikannya sangat ringan dan mudah di-*deploy*.
3.  **Kejelasan Struktur (Structural Clarity)**: Baik Anda memilih MVC atau ADR, LayVX menyediakan struktur direktori yang bersih dan terorganisir secara otomatis melalui CLI.

---

## Fitur Unggulan

LayVX dilengkapi dengan fitur-fitur canggih yang membuatnya siap untuk berbagai skenario pengembangan:

### 1. Dukungan Multi-Arsitektur (Baru & Utama!)
Inilah pembeda utama LayVX. Melalui satu perintah CLI, Anda dapat membangun fondasi proyek dengan paradigma yang berbeda:
* **MVC (Model-View-Controller)**: Standar industri untuk pengembangan web umum.
* **ADR (Action-Domain-Responder)**: Pola modern yang memisahkan logika HTTP lebih spesifik per *endpoint*.
* **DDD (Domain-Driven Design)**: Struktur untuk aplikasi bisnis dengan logika domain yang kompleks.
* **Minimal**: Struktur dasar tanpa folder tambahan, cocok untuk API sederhana atau *learning purpose*.

### 2. LayVX Console (CLI) yang Kuat
Dilengkapi dengan tool `layvx` untuk mengotomatisasi tugas pengembangan:
* **Dynamic Scaffolding**: Perintah seperti `buat:mvc`, `buat:adr`, atau `buat:ddd` menyiapkan seluruh struktur folder dan file *boilerplate* dalam detik.
* **Generators**: Membuat Controller, Model, Middleware, dan Migrasi dengan cepat.

### 3. Service Container & Dependency Injection
Manajemen dependensi kelas satu. LayVX secara otomatis menyuntikkan (inject) dependensi yang dibutuhkan ke dalam class Anda melalui `App\Core\Container`.

### 4. Native ORM (Object-Relational Mapping)
Berinteraksi dengan database tanpa menulis SQL mentah. Model LayVX mendukung relasi intuitif dengan penamaan lokal:
* `SatuKeBanyak` (One-to-Many)
* `BanyakKeSatu` (Many-to-One)
* `BanyakKeBanyak` (Many-to-Many)

### 5. View Compiler Engine
Menulis HTML menjadi lebih dinamis menggunakan sintaks templating yang familiar (mirip Blade). Mendukung pewarisan layout (`@extends`, `@section`) dan logika tampilan (`@if`, `@foreach`) yang dikompilasi menjadi PHP murni untuk performa tinggi.

### 6. Keamanan Bawaan
* **CSRF Protection**: Perlindungan otomatis terhadap serangan *Cross-Site Request Forgery* menggunakan helper `tuama_field()`.
* **Middleware Pipeline**: Sistem filter HTTP yang fleksibel untuk menangani otentikasi sebelum request mencapai logika utama aplikasi.

---

## Mengapa Memilih LayVX?

Bagi mahasiswa, pengembang pemula, maupun profesional yang ingin memahami "jeroan" sebuah framework modern tanpa terhalang oleh "sihir" yang berlebihan, LayVX adalah pilihan tepat. Framework ini mengajarkan Anda bagaimana pola arsitektur seperti MVC atau ADR bekerja dari dasar, sambil tetap menyediakan alat produktivitas yang Anda butuhkan untuk membangun aplikasi nyata.

---
*Lanjut ke [Bagian 2: Instalasi & Konfigurasi]...*