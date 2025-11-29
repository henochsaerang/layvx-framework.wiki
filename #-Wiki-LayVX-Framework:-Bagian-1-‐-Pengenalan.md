## Selamat Datang di LayVX

**LayVX** adalah sebuah *framework* PHP modern berbasis arsitektur **MVC (Model-View-Controller)** yang dirancang untuk menjadi ringan, cepat, dan ekspresif. Dibangun dari nol (*from scratch*), framework ini menawarkan keseimbangan antara kemudahan penggunaan dan pemahaman mendalam tentang cara kerja aplikasi web modern, tanpa membebani pengembang dengan dependensi pihak ketiga yang berlebihan.

Framework ini menyediakan alat bantu **CLI (Command Line Interface)** yang kuat, sistem **ORM (Object-Relational Mapping)** yang intuitif, dan manajemen dependensi melalui **Service Container**.

---

## Tentang Pembuat

Framework ini dikembangkan dan dipelihara oleh:

> **Henoch Saerang**
> *Mahasiswa Teknik Informatika*
> **Universitas Negeri Manado (UNIMA)**

Proyek ini merupakan wujud eksplorasi mendalam dalam rekayasa perangkat lunak, menggabungkan konsep-konsep pemrograman tingkat lanjut untuk menciptakan alat pengembangan yang efisien dan edukatif.

---

## Filosofi

LayVX dibangun dengan tiga prinsip utama:

1.  **Kesederhanaan (Simplicity)**: Kode harus mudah dibaca dan dipahami. Tidak ada "sihir" yang tersembunyi terlalu dalam; pengembang memiliki kendali penuh atas aplikasi mereka.
2.  **Kemandirian (Independence)**: Framework ini meminimalkan ketergantungan pada library eksternal yang berat. Fitur inti seperti *Routing*, *Container*, dan *ORM* ditulis menggunakan fitur *native* PHP yang optimal.
3.  **Struktur yang Disiplin (Structured)**: Memaksa pengembang untuk mengikuti pola desain yang baik (MVC) sejak baris kode pertama.

---

## Fitur Unggulan

Meskipun ringan, LayVX dilengkapi dengan fitur-fitur *enterprise-ready* yang Anda harapkan dari framework modern:

### 1. Arsitektur MVC Murni
Memisahkan logika bisnis (Controller/Model) dari tampilan (View) secara tegas, membuat kode lebih rapi dan mudah dipelihara.

### 2. LayVX Console (CLI) yang Kuat
Dilengkapi dengan tool `layvx` untuk mengotomatisasi tugas-tugas membosankan. Fitur uniknya meliputi:
* **Generators**: Membuat Controller, Model, Middleware, dan View dalam hitungan detik.
* **Self-Healing Structure**: Perintah `layvx buat:mvc` mampu membangun ulang seluruh struktur folder framework jika terhapus atau rusak—sebuah fitur yang jarang ditemukan di framework lain.

### 3. Service Container & Dependency Injection
Manajemen dependensi kelas satu. LayVX secara otomatis menyuntikkan (inject) dependensi yang dibutuhkan ke dalam Controller atau class Anda melalui `App\Core\Container`.

### 4. Native ORM (Object-Relational Mapping)
Berinteraksi dengan database tanpa menulis SQL mentah. Model LayVX mendukung relasi kompleks seperti:
* `SatuKeBanyak` (One-to-Many)
* `BanyakKeSatu` (Many-to-One)
* `BanyakKeBanyak` (Many-to-Many)

### 5. View Compiler Engine
Menulis HTML menjadi lebih dinamis dan bersih menggunakan sintaks templating yang familiar (mirip Blade). Mendukung pewarisan layout (`@extends`, `@section`) dan logika tampilan (`@if`, `@foreach`) yang dikompilasi menjadi PHP murni untuk performa tinggi.

### 6. Keamanan Bawaan
* **CSRF Protection**: Perlindungan otomatis terhadap serangan *Cross-Site Request Forgery* menggunakan helper `tuama_field()`.
* **Middleware Pipeline**: Sistem filter HTTP yang fleksibel untuk menangani otentikasi atau manipulasi request sebelum mencapai aplikasi.

---

## Mengapa Memilih LayVX?

Bagi mahasiswa, pengembang pemula, maupun profesional yang ingin memahami "jeroan" sebuah framework tanpa kompleksitas berlebih, LayVX adalah pilihan tepat. Framework ini cukup kuat untuk membangun aplikasi nyata (seperti LMS atau E-Commerce) namun cukup transparan untuk dipelajari baris demi baris.

---
*Lanjut ke [Bagian 2: Instalasi & Konfigurasi]...*