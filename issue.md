# [TASK] Initial Setup Project: Laravel 13 + Inertia.js + React.js (TypeScript) + MySQL + Tailwind CSS v4 + shadcn/ui

## 1. Tujuan & Konteks
Dokumen ini adalah **high-level planning** untuk menginisialisasi proyek baru di dalam direktori proyek saat ini (`.`). Proyek ini akan menjadi *admin panel* untuk sistem pakar dalam mendiagnosis penyakit Parkinson menggunakan metode *fuzzy logic*.

Dokumen ini ditujukan sebagai panduan/instruksi bagi **Programmer Junior** atau **AI Agent** dalam melakukan setup awal dari nol hingga aplikasi siap dikembangkan lebih lanjut.

---

## 2. Tech Stack & Deskripsi Singkat
Berikut adalah teknologi utama yang akan digunakan dalam proyek ini beserta fungsinya:

* **Laravel 13**: Framework backend PHP modern untuk mengelola routing, logika bisnis server, autentikasi, dan keamanan aplikasi.
* **Inertia.js**: *Bridge* yang memungkinkan pengembangan SPA (*Single Page Application*) klasik bergaya monolitik tanpa perlu membangun dan memelihara REST API terpisah antara Laravel dan React.
* **React.js (TypeScript `.tsx`)**: Library JavaScript untuk membangun antarmuka pengguna (*User Interface*) yang dinamis dan interaktif, diperkuat dengan **TypeScript** untuk kepastian tipe data (*type safety*) dan meminimalisir error saat pengembangan.
* **Tailwind CSS v4**: *Utility-first CSS framework* versi terbaru untuk mendesain antarmuka secara cepat, modern, dan responsif langsung dari dalam kode komponen.
* **shadcn/ui (Latest Version)**: Koleksi komponen UI modern dan beraksesibilitas tinggi (berbasis Radix UI & Tailwind CSS) yang kodenya dapat disalin langsung ke dalam proyek untuk dikustomisasi secara penuh.
* **Eloquent ORM**: *Object-Relational Mapper* bawaan Laravel untuk mengelola struktur tabel, query, serta relasi antar data secara elegan menggunakan paradigma berorientasi objek (OOP).
* **MySQL**: Sistem manajemen basis data relasional (*Relational Database Management System*) yang digunakan sebagai penyimpanan data utama aplikasi.

---

## 3. High-Level Implementation Steps (Checklist)

### [ ] Langkah 1: Inisialisasi Proyek Laravel (via Composer)
1. Inisialisasi proyek baru Laravel di dalam direktori saat ini (`.`).
   * *Referensi perintah:* `composer create-project laravel/laravel . --prefer-dist` (Pastikan instalasi tidak menimpa atau menghapus konfigurasi Git eksisting seperti `.git` dan `README.md`).
2. Pastikan struktur folder standar Laravel (`app/`, `config/`, `routes/`, `resources/`, dll.) telah terbentuk dengan baik.

### [ ] Langkah 2: Konfigurasi Database (MySQL & Eloquent ORM)
1. Buat database baru di server lokal MySQL (misalnya `fuzzy_parkinson_admin`).
2. Salin `.env.example` menjadi `.env` (jika belum ada) dan sesuaikan parameter koneksi database (`DB_CONNECTION=mysql`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, dll.).
3. Generate *application key* (`php artisan key:generate`).
4. Uji koneksi database dan jalankan migrasi bawaan menggunakan Eloquent ORM: `php artisan migrate`. Pastikan tabel bawaan berhasil terbuat tanpa error.

### [ ] Langkah 3: Setup Frontend Stack (Inertia.js + React + TypeScript + Tailwind CSS v4)
1. Pasang *starter kit* resmi Laravel (misalnya **Laravel Breeze**) atau konfigurasi Inertia + React + TypeScript secara manual.
   * *Rekomendasi high-level:*Gunakan `php artisan breeze:install react --typescript` untuk otomatis menghasilkan struktur boilerplate Inertia React TypeScript.
2. **Setup Tailwind CSS v4:**
   * Pastikan konfigurasi styling menggunakan **Tailwind CSS v4** yang terintegrasi dengan Vite (`@tailwindcss/vite` atau konfigurasi CSS `@import "tailwindcss";`).
3. Verifikasi integrasi **Vite** (`vite.config.ts`) agar memproses file `.tsx` dan `.css` dengan benar.

### [ ] Langkah 4: Setup UI Components (shadcn/ui)
1. Inisialisasi **shadcn/ui** versi terbaru pada lingkungan React + TypeScript + Tailwind yang telah dibuat:
   * *Referensi perintah:* `npx shadcn@latest init` (sesuaikan path `components.json` dengan struktur direktori Laravel di `resources/js/`).
2. Uji instalasi satu atau dua komponen dasar shadcn/ui (misalnya `Button` atau `Card`) ke dalam halaman utama (`resources/js/Pages/Welcome.tsx` atau `Dashboard.tsx`) untuk memastikan *styling* dan komponen berfungsi dengan baik.

### [ ] Langkah 5: Panduan Arsitektur & Aturan Dasar Pengembangan
Agar struktur kode tetap konsisten selama pengembangan fitur berikutnya:
* **Database & Eloquent ORM:**
  * Semua perubahan atau penambahan skema database wajib melalui file *Migration*.
  * Setiap tabel memiliki representasi *Model* Eloquent di folder `app/Models/` dengan penentuan *fillable/guarded* serta relasi yang jelas.
* **Routing & Controller:**
  * Rute halaman Inertia diletakkan pada `routes/web.php`.
  * Gunakan Controller di `app/Http/Controllers/` untuk menangani logika permintaan dari frontend.
* **Frontend Components & Pages:**
  * Halaman utama (Pages) diletakkan di `resources/js/Pages/*.tsx`.
  * Komponen UI shadcn dan komponen pendukung diletakkan di `resources/js/Components/*.tsx` atau `resources/js/components/ui/*.tsx`.
  * Hindari penggunaan tipe data `any` pada TypeScript; selalu gunakan `interface` atau `type` untuk mendefinisikan *props*.

---

## 4. Kriteria Verifikasi (Smoke Test)
Setelah semua langkah di atas selesai dikerjakan, lakukan pengujian berikut:
1. **Server Running:** Jalankan `php artisan serve` untuk backend dan `npm run dev` untuk build asset Vite.
2. **UI Access:** Buka `http://127.0.0.1:8000` di browser. Halaman harus dimuat menggunakan Inertia dan React tanpa *blank screen*.
3. **Tailwind v4 & shadcn/ui Check:** Pastikan komponen uji dari shadcn/ui (seperti tombol) tampil dengan gaya (*styling*) Tailwind CSS yang benar dan responsif saat diklik/hover.
4. **Console & Terminal Check:** Pastikan tidak ada error TypeScript, error kompiler Vite, ataupun error jaringan di Developer Tools browser.
