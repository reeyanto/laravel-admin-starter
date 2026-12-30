## Laravel Admin Starter  
  
Laravel Admin Starter merupakan sebuah project sederhana yang berguna untuk menyediakan sebuah starter kit bagi pengembang aplikasi web berbasis Laravel. Pada project ini, pengembang sudah disediakan sebuah template awal untuk halaman administrator, sehingga pengembang tinggal melanjutkan proses pengembangan halaman administrator.  
  
## Teknologi Sistem  
  
Teknologi yang digunakan di dalam project ini adalah:  
1. Laravel 13.50  
2. PHP ^8.3  
3. Vite 8.4 (build aset frontend)  
4. CSS Framework Bootstrap 5.3  (Template Sneat)  
  
Seluruh dokumentasi dalam pengembangan aplikasi web menggunakan starter kit ini merujuk kepada teknologi-teknologi tersebut.  
  
## Sistem Minimum  
1. PHP 8.3  
2. Composer 2  
3. Node.js 20+ dan npm (untuk build aset)  
  
## Cara Instalasi  
1. Jalankan `composer create-project reeyanto/laravel-admin-starter nama-project-kamu`  
2. Duduk manis :)  
  
Setelah selesai, langkah lanjutan:  
```bash
cp .env.example .env
php artisan key:generate
# sesuaikan konfigurasi database pada file .env, lalu:
php artisan migrate --seed
npm install && npm run build
php artisan serve
```
  
## Riwayat Versi  
- **1.0.0** — Upgrade framework Laravel 10.10 → 13.50 (beserta seluruh dependensi: Sanctum 4, Tinker 3, Guzzle 8, PHPUnit 12) dan Vite 5 → 8.4.6. Migrasi skeleton ke struktur Laravel 13 (`bootstrap/app.php`, penghapusan HTTP/Console Kernel, Handler, dan provider klasik). Fungsi utama starter kit tidak berubah.  
- **0.0.2** — Perbaikan minor.  
- **0.0.1** — Rilis awal dengan Laravel 10.10.  
  
## Pengembang Project  
1. Riyanto ([github.com/@reeyanto](https://github.com/reeyanto))
