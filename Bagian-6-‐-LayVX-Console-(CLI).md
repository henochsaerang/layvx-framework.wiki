LayVX Console adalah antarmuka baris perintah (*Command Line Interface*) yang menjadi pusat kendali pengembangan aplikasi Anda. Tool ini tidak hanya mempercepat pembuatan file, tetapi juga memegang kendali penuh atas arsitektur proyek Anda melalui fitur *Dynamic Scaffolding*.



## 1\. Cara Penggunaan



Anda dapat menjalankan perintah langsung dari terminal (Command Prompt, PowerShell, atau Git Bash) di dalam folder root proyek Anda.



**Sintaks Dasar:**



```bash

layvx <perintah> [argumen]

```



> **Catatan:** Tidak perlu mengetik `php` di depannya. Cukup ketik `layvx` diikuti nama perintah.



Untuk melihat daftar bantuan semua perintah yang tersedia:



```bash

layvx help

```



## 2\. Manajemen Struktur Proyek (Dynamic Scaffolding)



Ini adalah fitur *flagship* LayVX. Sekumpulan perintah ini memungkinkan Anda membangun atau menghapus fondasi arsitektur aplikasi secara instan.



### Membangun Struktur (Install)



Gunakan perintah ini saat inisialisasi proyek baru untuk membuat folder dan file *boilerplate* (`index.php`, `routes`, dll).



| Perintah | Arsitektur | Keterangan |

| :--- | :--- | :--- |

| `layvx buat:mvc` | **MVC** | Struktur standar (Controllers, Models, Views). |

| `layvx buat:adr` | **ADR** | Struktur modern (Actions, Domain, Responders). |

| `layvx buat:ddd` | **DDD** | Struktur kompleks (Domain, Application, Infrastructure). |

| `layvx buat:minimal` | **Minimal** | Struktur dasar tanpa folder tambahan (Microservices). |



### Menghapus Struktur (Uninstall)



Jika Anda ingin berganti arsitektur atau mereset proyek, gunakan perintah hapus yang sesuai.



> **PERINGATAN:** Perintah ini **MENGHAPUS** folder kode (`app/Controllers`, `views`, dll) dan file utama (`index.php`). Gunakan dengan hati-hati\!



  * `layvx buat:hapus_mvc`

  * `layvx buat:hapus_adr`

  * `layvx buat:hapus_ddd`

  * `layvx buat:hapus_minimal`



**Contoh Skenario Ganti Arsitektur:**

*"Saya ingin ganti dari MVC ke ADR."*



1.  Jalankan `layvx buat:hapus_mvc` (Membersihkan MVC).

2.  Jalankan `layvx buat:adr` (Menginstal ADR).



## 3\. Generator Kode



Perintah untuk membuat file baru secara otomatis sesuai standar penamaan LayVX.



### Controller & Logika



  * **`layvx buat:controller <Nama>`**

    Membuat file Controller baru.



      * *Lokasi:* `app/Controllers/`

      * *Catatan:* Terutama digunakan dalam struktur MVC.



  * **`layvx buat:middleware <Nama>`**

    Membuat file Middleware baru.



      * *Lokasi:* `app/Middleware/`



### Database & Model



  * **`layvx buat:model <Nama> [-t]`**

    Membuat file Model. Gunakan opsi `-t` untuk membuat file migrasi tabelnya sekaligus.



      * *Lokasi Default:* `app/Models/` (Bisa dipindahkan manual ke `Domain` jika pakai ADR/DDD).



  * **`layvx buat:tabel <nama_tabel>`**

    Membuat file migrasi untuk membuat tabel baru.



      * *Lokasi:* `database/tabel/`



  * **`layvx buat:hapus_tabel <nama_tabel>`**

    Membuat file migrasi untuk menghapus (*drop*) tabel.



### Tampilan (View)



  * **`layvx buat:view <nama.view>`**

    Membuat file view baru dengan dukungan notasi titik.

      * *Contoh:* `layvx buat:view auth.login` -\> `views/auth/login.php`



## 4\. Utilitas & Server



Perintah pendukung operasional aplikasi.



### Menjalankan Server



Menjalankan server pengembangan internal PHP. Tidak perlu konfigurasi Apache/Nginx untuk pengembangan lokal.



```bash

layvx serve



# Opsi Port Khusus

layvx serve --port=9000

```



*Akses default: [http://127.0.0.1:8000](http://127.0.0.1:8000)*



### Database Migrasi



Menjalankan (*execute*) file migrasi yang tertunda (*pending*) ke database.



```bash

layvx migrasi

```



### Pembersihan Cache



Menghapus seluruh file *cache* view yang telah dikompilasi untuk mengatasi masalah tampilan yang tidak terupdate.



```bash

layvx cache:clear

```



-----



*Lanjut ke [Bagian 7: Keamanan & Utilities]...*