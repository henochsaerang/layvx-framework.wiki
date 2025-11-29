Bagian terakhir ini membahas fitur-fitur esensial yang menjaga keamanan aplikasi Anda serta fungsi-fungsi bantuan (helpers) yang mempercepat proses coding, terlepas dari arsitektur apa (MVC, ADR, atau DDD) yang Anda gunakan.

1. Keamanan (Security)

LayVX menerapkan praktik keamanan standar untuk melindungi aplikasi Anda dari celah umum.

CSRF Protection

Cross-Site Request Forgery (CSRF) adalah serangan di mana situs berbahaya menipu pengguna untuk melakukan aksi di aplikasi Anda tanpa sepengetahuan mereka.

LayVX melindungi setiap request POST, PUT, atau DELETE menggunakan token rahasia yang tersimpan di sesi.

Cara Penggunaan:

Setiap kali Anda membuat formulir HTML, tambahkan helper @tuama (atau fungsi tuama_field() jika tidak menggunakan View Compiler) di dalam tag <form>.

HTML



<form action="/update-profil" method="POST">

    @tuama  {{-- Wajib ada! --}}

    

    <input type="text" name="nama">

    <button type="submit">Simpan</button></form>

Helper ini akan menghasilkan input tersembunyi: <input type="hidden" name="tuama_token" value="...">. Token ini harus divalidasi oleh Middleware atau logika kontroler Anda.

2. Middleware

Middleware bertindak sebagai "pos pemeriksaan" atau filter untuk request HTTP yang masuk ke aplikasi Anda. Ini adalah tempat terbaik untuk logika seperti:

Verifikasi Login (Auth).

Validasi CSRF.

Logging aktivitas.

Membuat Middleware

Gunakan CLI untuk membuat class middleware baru:

Bash



layvx buat:middleware AuthMiddleware

File akan selalu dibuat di app/Middleware/, tidak peduli arsitektur apa yang Anda gunakan.

Struktur Middleware

Setiap middleware harus mengimplementasikan interface App\Core\Middleware dan metode handle.

PHP



namespace App\Middleware;use App\Core\Middleware;use App\Core\Request;use Closure;class AuthMiddleware implements Middleware {

    public function handle(Request $request, Closure $next) {

        // Cek logika (misal: session user)

        if (!isset($_SESSION['user_id'])) {

            // Jika gagal, redirect atau lempar error

            header('Location: /login');

            exit();

        }



        // Jika lolos, lanjut ke lapisan berikutnya

        return $next($request);

    }

}

Mendaftarkan Middleware

Agar middleware aktif, Anda harus mendaftarkannya di file app/Core/Kernel.php.

Global Middleware ($globalMiddleware): Dijalankan di setiap request HTTP yang masuk.

Route Middleware ($routeMiddleware): Diberi nama alias dan hanya dijalankan pada route tertentu yang Anda pilih.

Contoh Pendaftaran di Kernel:

PHP



protected $routeMiddleware = [

    'auth' => \App\Middleware\AuthMiddleware::class,

];

Penggunaan di Route:

PHP



// Menggunakan middleware 'auth' pada grup rute

Route::group(['middleware' => 'auth'], function($router) {

    $router->get('/dashboard', 'DashboardController@index');

});

3. Error Handling

LayVX memiliki penanganan error cerdas yang beradaptasi dengan lingkungan (environment) aplikasi Anda (diatur di file .env).

Mode Development (APP_ENV=development):

Menampilkan halaman error interaktif yang sangat detail. Anda bisa melihat pesan error, Stack Trace lengkap, hingga cuplikan kode baris demi baris yang menyebabkan error. Ini sangat berguna untuk debugging.

Mode Production (APP_ENV=production):

Menyembunyikan semua detail sensitif. Pengguna hanya akan melihat halaman "500 - Internal Server Error" yang sederhana dan aman. Pastikan selalu menggunakan mode ini saat aplikasi sudah live.

4. Helper Functions

LayVX menyediakan sekumpulan fungsi global yang sangat membantu. Fungsi-fungsi ini dimuat otomatis dan bisa dipanggil di mana saja (Controller, Model, View, Domain).

FungsiDeskripsiapp($abstract)Mengambil instance dari Service Container. Contoh: app(PDO::class) untuk ambil koneksi DB.config('key')Mengambil nilai konfigurasi dari folder config/. Mendukung notasi titik, misal: config('database.host').render($view, $data)Mengompilasi dan menampilkan file view. (Biasanya digunakan internal oleh Response).tuama_field()Menghasilkan input HTML hidden berisi token CSRF. Alternatif dari @tuama.time_ago($time)Mengubah timestamp menjadi format waktu relatif yang mudah dibaca (contoh: "5 minutes ago", "Just Now").col($name)Helper khusus untuk membuat objek kolom saat mendefinisikan migrasi database.timestamps()Helper migrasi untuk membuat kolom created_at dan updated_at otomatis.

Catatan: Untuk mengembalikan View sebagai respon HTTP, gunakan Response::view('nama_view') atau App\Core\Response::json($data) untuk API.

Penutup

Dokumentasi ini mencakup seluruh aspek teknis dari LayVX Framework. Dengan memahami 7 bagian ini, Anda kini memiliki bekal yang cukup untuk:

Membangun aplikasi dengan berbagai arsitektur (MVC, ADR, DDD).

Mengelola database dengan ORM dan Migrasi.

Membuat tampilan dinamis dengan View Compiler.

Mengamankan aplikasi dengan standar modern.

Selamat berkarya dengan LayVX!