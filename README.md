# FlipPlay

Aplikasi katalog dan manajemen konten media digital (**Movie**, **Series**, **Anime**, dan **Podcast**) yang dikembangkan selama satu semester Praktikum Pemrograman Web. FlipPlay menggabungkan REST API berbasis **Laravel 12** dengan autentikasi JWT, otorisasi berbasis role (`user` dan `creator`), upload cover thumbnail, serta frontend statis berbasis **HTML, CSS, dan Vanilla JavaScript** (tema *dark metallic purple*, tanpa *build step*).

## Identitas Praktikan

- **Nama:** Rifqi Hakim Asmenta
- **NIM:** 202410370110280
- **Program Studi:** Informatika — Universitas Muhammadiyah Malang (UMM)
- **Mata Kuliah:** Praktikum Pemrograman Web (UAP 2026)

## Teknologi yang Digunakan

- **Backend:** PHP 8.2+, Laravel 12, `php-open-source-saver/jwt-auth`
- **Database:** SQLite (default di `.env.example`) atau MySQL (via Laragon)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API, `FormData`, `localStorage`)
- **Pengujian & Tools:** Postman, VS Code (ekstensi Live Server), Git & GitHub

## Struktur Folder

```text
flipplay_mod5/
├── app/
│   ├── Http/
│   │   ├── Controllers/        # AuthController, MediaController, CreatorMediaController
│   │   ├── Middleware/         # CheckRole (otorisasi role creator)
│   │   ├── Requests/           # LoginRequest, RegisterRequest, StoreMediaRequest
│   │   └── Resources/          # MediaResource
│   └── Models/                 # User, Media
├── config/                     # Konfigurasi auth, cors, jwt, filesystems
├── database/
│   ├── migrations/             # Skema tabel users, role, media, media_user
│   └── seeders/                # CreatorSeeder (menggunakan User::forceCreate)
├── routes/api.php              # Definisi seluruh endpoint REST API
├── frontend/
│   ├── config.js               # Pusat konfigurasi API_BASE_URL
│   ├── api.js                  # Helper apiFetch, auth, anti-XSS, banner, validasi, pagination
│   ├── style.css               # Styling tema dark metallic purple responsif
│   ├── index.html              # Katalog publik, pencarian, pagination, dan Koleksi Saya
│   ├── login.html              # Halaman login JWT & penanganan pesan redirect (?reason=)
│   ├── register.html           # Halaman registrasi akun baru (role default user)
│   └── creator.html            # Creator Studio (CRUD konten + upload thumbnail + route guard)
├── .env.example                # Template environment variable tanpa kredensial sensitif
├── .gitignore
└── README.md
```

## Prasyarat

- PHP 8.2 atau lebih baru
- Composer
- Laragon (opsional jika menggunakan database MySQL)
- Browser modern dengan DevTools
- VS Code dengan ekstensi **Live Server**
- Postman (untuk pengujian endpoint API langsung)

## Langkah Instalasi & Konfigurasi

### 1. Masuk ke Folder Proyek & Install Dependency

Clone repository GitHub ini, lalu masuk ke folder proyek dan install paket PHP:

```bash
cd flipplay_mod5
composer install
```

### 2. Siapkan File Environment (`.env`)

Salin template `.env.example` menjadi `.env`, lalu generate `APP_KEY` dan `JWT_SECRET`:

```bash
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Pastikan variabel berikut di `.env` sudah sesuai:

```env
APP_NAME=FlipPlay
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

FILESYSTEM_DISK=public
JWT_TTL=60
```

> **Penting:** `APP_URL` wajib menyertakan port `:8000` saat dijalankan dengan `php artisan serve`, agar `thumbnail_url` dari `asset('storage/...')` mengarah ke `http://localhost:8000/storage/...` dan tidak error `404` ke port `80`.

### 3. Konfigurasi Database (Pilih Salah Satu)

- **Opsi A — SQLite (default di `.env.example`, tanpa perlu menyalakan MySQL):**
  Pastikan di `.env` hanya `DB_CONNECTION=sqlite` yang aktif (hapus atau beri tanda `#` pada `DB_DATABASE` agar Laravel otomatis memakai `database/database.sqlite`). Lalu buat file databasenya jika belum ada:
  ```bash
  # Git Bash / Linux / macOS
  touch database/database.sqlite

  # Windows PowerShell
  New-Item database/database.sqlite
  ```

- **Opsi B — MySQL (Laragon):**
  Nyalakan **MySQL** di Laragon, buat database baru bernama `flipplay_mod5` melalui HeidiSQL / phpMyAdmin, lalu ubah `.env` menjadi:
  ```env
  DB_CONNECTION=mysql
  DB_HOST=127.0.0.1
  DB_PORT=3306
  DB_DATABASE=flipplay_mod5
  DB_USERNAME=root
  DB_PASSWORD=
  ```

### 4. Konfigurasi CORS (`config/cors.php`)

Publish konfigurasi CORS (jika belum ada) dengan `php artisan config:publish cors`, lalu pastikan origin Live Server sudah diizinkan:

```php
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['*'],
'allowed_origins' => [
    '[http://127.0.0.1:5500](http://127.0.0.1:5500)',
    'http://localhost:5500',
    'http://localhost:5173',
],
'allowed_headers' => ['*'],
'supports_credentials' => false,
```

> **Catatan:** `http://127.0.0.1:5500` dan `http://localhost:5500` dianggap dua origin berbeda oleh browser. Pastikan origin yang dipakai di address bar browser terdaftar di `allowed_origins`.

### 5. Migrasi, Seeder, Storage Link & Clear Cache

Jalankan perintah berikut di terminal folder root backend:

```bash
php artisan config:clear
php artisan migrate --seed
php artisan storage:link
```

- Gunakan `php artisan migrate:fresh --seed` jika ingin mengulang database dari awal. `CreatorSeeder` memakai `User::forceCreate()` agar kolom `role` tetap terisi `creator` tanpa harus dibuka di `$fillable` model `User`.
- `php artisan storage:link` wajib dijalankan agar cover thumbnail di `storage/app/public` dapat diakses melalui URL publik `public/storage`.

### 6. Konfigurasi Base URL Frontend

Alamat backend terpusat di satu file `frontend/config.js`:

```js
const API_BASE_URL = 'http://localhost:8000/api';
```

Jika backend berjalan di host atau port lain, cukup ubah satu baris tersebut.

## Cara Menjalankan Proyek

1. **Jalankan Backend (Laravel API):**
   ```bash
   php artisan serve
   ```
   API aktif di `http://localhost:8000/api`.

2. **Jalankan Frontend:**
   Buka folder proyek di VS Code, klik kanan file `frontend/index.html`, lalu pilih **Open with Live Server**.
   - Jika VS Code membuka root `flipplay_mod5/`: akses di `http://127.0.0.1:5500/frontend/index.html`.
   - Jika VS Code membuka langsung folder `frontend/`: akses di `http://127.0.0.1:5500/index.html`.

## Akun Demo

| Role | Email | Password | Keterangan |
| :--- | :--- | :--- | :--- |
| `creator` | `creator@flipplay.test` | `password123` | Tersedia otomatis dari `CreatorSeeder` |
| `user` | `user@flipplay.test` | `password123` | Dibuat melalui halaman **Register** atau `POST /api/auth/register` |

## Daftar Fitur & Cara Penggunaan

### 1. Katalog Publik, Pencarian & Pagination (`index.html`)
- **Fungsi:** Menampilkan seluruh konten FlipPlay dari database (`GET /api/media`) lengkap dengan cover, badge tipe/genre/tahun rilis, deskripsi, dan nama kreator. Mendukung pencarian berdasarkan judul, tombol reset, pagination, dan fallback `No Cover` bila gambar kosong atau gagal dimuat.
- **Cara Menggunakan:**
  1. Buka `index.html` (bisa diakses tanpa login).
  2. Ketik kata kunci pada kolom **Cari judul konten...**, lalu klik **Cari**.
  3. Klik **Reset** untuk kembali menampilkan seluruh katalog.
  4. Jika data lebih dari 1 halaman, gunakan tombol **Sebelumnya** dan **Berikutnya**.

### 2. Autentikasi JWT — Register, Login & Logout (`register.html`, `login.html`, `api.js`)
- **Fungsi:** Mengelola siklus token JWT di sisi klien menggunakan `localStorage` (`token`, `userRole`, `userName`), melampirkan header `Authorization: Bearer <token>` secara otomatis lewat fungsi terpusat `apiFetch()`, dan mem-blacklist token di server saat logout. Halaman `login.html` memakai `fetch()` langsung agar `401` karena salah password tetap menampilkan pesan error di form tanpa redirect ke `?reason=expired`.
- **Cara Menggunakan:**
  1. Klik **Register**, isi Nama Lengkap, Email, dan Password (minimal 6 karakter), lalu klik **Daftar**. Setelah berhasil, Anda dialihkan ke `login.html?reason=registered`.
  2. Di `login.html`, masukkan email dan password, lalu klik **Login**. Token JWT dan role otomatis tersimpan di `localStorage` dan Anda masuk ke katalog.
  3. Untuk keluar, klik tombol **Logout** di navbar. Sistem memanggil `POST /api/auth/logout`, membersihkan `localStorage`, lalu mengalihkan ke `login.html?reason=logout` sehingga token lama tidak lagi berlaku di server.

### 3. Role-Based Access Control & Route Guard (`api.js`, `creator.html`, middleware `CheckRole`)
- **Fungsi:** Menerapkan pembatasan akses berlapis antara `user` dan `creator`. Di frontend, menu **Creator Studio** disembunyikan dari `user` dan halaman `creator.html` dijaga *route guard*. Di backend, middleware `CheckRole` menolak akses endpoint creator dari non-creator dengan status `403`.
- **Cara Menggunakan:**
  1. Login sebagai `user`: menu **Creator Studio** tidak tampil. Jika URL diubah langsung ke `creator.html`, Anda otomatis dialihkan ke `login.html?reason=forbidden`.
  2. Tanpa login: akses langsung ke `creator.html` mengalihkan Anda ke `login.html?reason=unauth`.
  3. Login sebagai `creator@flipplay.test`: menu **Creator Studio** muncul di navbar dan halaman dapat dibuka.
  4. Untuk memverifikasi proteksi server (`403`), kirim request `GET` atau `POST /api/creator/media` di Postman memakai Bearer token milik `user`.

### 4. Koleksi Pribadi (`index.html`)
- **Fungsi:** Memungkinkan pengguna yang sudah login (`user` maupun `creator`) menyimpan konten favorit ke koleksi pribadi, melihat daftarnya, dan menghapusnya. Backend mencegah duplikasi konten di koleksi (`409`).
- **Cara Menggunakan:**
  1. Pastikan sudah login, lalu di halaman **Katalog** klik tombol **+ Koleksi** pada kartu yang ingin disimpan. Tombol berubah menjadi **Hapus Koleksi**.
  2. Klik menu **Koleksi Saya** di navbar untuk melihat seluruh konten tersimpan.
  3. Klik **Hapus Koleksi** untuk menghapus item dari daftar pribadi.

### 5. Creator Studio — CRUD Konten (`creator.html`)
- **Fungsi:** Dashboard khusus role `creator` untuk mengelola konten milik sendiri (tambah, lihat dengan pagination, ubah menggunakan *method spoofing* `POST` + `_method=PATCH`, dan hapus dengan konfirmasi).
- **Cara Menggunakan:**
  1. Login sebagai `creator`, lalu buka menu **Creator Studio**.
  2. **Tambah:** Isi Judul, Tipe (`Movie`, `Series`, `Anime`, `Podcast`), Genre, Tahun Rilis, Deskripsi, dan cover opsional, lalu klik **Simpan Konten**.
  3. **Edit:** Klik tombol **Edit** pada kartu di bagian **Konten Saya**. Form otomatis terisi dan berubah ke mode edit. Ubah data yang diperlukan, lalu klik **Simpan Perubahan** (atau klik **Batal Edit** untuk membatalkan).
  4. **Hapus:** Klik tombol **Hapus**, lalu pilih **OK** pada dialog konfirmasi untuk menghapus data permanen beserta file thumbnailnya (atau **Cancel** untuk membatalkan).

### 6. Upload & Preview Cover Thumbnail (`creator.html`)
- **Fungsi:** Mengirim file gambar (`jpg`, `jpeg`, `png`, `webp`, maks 10 MB) menggunakan `FormData` tanpa menulis header `Content-Type` manual agar browser otomatis membentuk `multipart/form-data` beserta `boundary`-nya. Gambar ditampilkan memakai `thumbnail_url` dari response API.
- **Cara Menggunakan:**
  1. Pada form di **Creator Studio**, pilih file gambar melalui input **Cover / Thumbnail**.
  2. Preview gambar otomatis tampil sebelum disubmit.
  3. Saat mengedit data tanpa mengganti cover, biarkan input file kosong — field `thumbnail` otomatis dihapus dari `FormData` sehingga cover lama tetap dipertahankan di server.

### 7. Loading State, Penanganan Error & Keamanan Anti-XSS (`api.js`, semua halaman)
- **Fungsi:** Menonaktifkan tombol submit dan mengubah teksnya saat request berjalan (`setButtonLoading`), menampilkan error validasi `422` per field (`novalidate` + `showFieldErrors`), menangani sesi habis `401` secara global (`handleExpiredSession` → `login.html?reason=expired`), menampilkan banner untuk error `403`, `404`, `409`, atau backend mati (`showBanner`), serta menyaring seluruh teks dinamis dengan `escapeHtml()` untuk mencegah XSS.
- **Cara Menggunakan / Menguji:**
  1. Submit form kosong di `register.html`, `login.html`, atau `creator.html` untuk melihat error `422` di bawah masing-masing field.
  2. Hapus key `token` di DevTools (**Application → Local Storage**) tanpa refresh, lalu klik menu **Koleksi Saya** atau submit form untuk menguji pengalihan otomatis `401` ke `login.html?reason=expired`.
  3. Input judul berisi tag HTML/JS (contoh `<img src=x onerror=alert(1)>`) di Creator Studio untuk memastikan output dirender sebagai teks biasa tanpa eksekusi skrip.

## Dokumentasi Endpoint API

Base URL: `http://localhost:8000/api`

| Method | Endpoint | Auth | Role | Output (Status HTTP) | Deskripsi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Tidak | Public | `201` (akun dibuat), `422` (validasi gagal / email duplikat) | Mendaftarkan akun baru (role default `user`) |
| `POST` | `/api/auth/login` | Tidak | Public | `200` (berhasil, return `token` & `user`), `401` (email/password salah), `422` (validasi gagal) | Login dan mengembalikan token JWT beserta data user |
| `GET` | `/api/media` | Tidak | Public | `200` (berhasil, return `data` & `meta`) | Menampilkan daftar konten katalog (mendukung `?title=` dan `?page=`) |
| `GET` | `/api/media/{media}` | Tidak | Public | `200` (berhasil), `404` (media tidak ditemukan) | Menampilkan detail satu konten media |
| `GET` | `/api/auth/me` | Ya (Bearer) | `user`, `creator` | `200` (berhasil), `401` (token kosong / tidak valid / expired / blacklist) | Menampilkan profil pengguna yang sedang login |
| `POST` | `/api/auth/logout` | Ya (Bearer) | `user`, `creator` | `200` (berhasil logout), `401` (token kosong / tidak valid / expired / blacklist) | Mengakhiri sesi login dan melakukan blacklist token JWT |
| `GET` | `/api/collection` | Ya (Bearer) | `user`, `creator` | `200` (berhasil), `401` (token kosong / tidak valid / expired / blacklist) | Menampilkan daftar koleksi pribadi pengguna aktif |
| `POST` | `/api/collection` | Ya (Bearer) | `user`, `creator` | `201` (ditambahkan), `401` (token tidak valid), `404` (media tidak ditemukan), `409` (sudah ada di koleksi), `422` (validasi `media_id` gagal) | Menambahkan media ke koleksi pribadi (body JSON: `media_id`) |
| `DELETE` | `/api/collection/{media}` | Ya (Bearer) | `user`, `creator` | `200` (berhasil dihapus), `401` (token tidak valid), `404` (media tidak ditemukan di koleksi) | Menghapus media dari koleksi pribadi |
| `GET` | `/api/creator/media` | Ya (Bearer) | `creator` | `200` (berhasil, pagination), `401` (token tidak valid), `403` (bukan role `creator`) | Menampilkan daftar konten milik creator yang sedang login |
| `POST` | `/api/creator/media` | Ya (Bearer) | `creator` | `201` (konten dibuat), `401` (token tidak valid), `403` (bukan role `creator`), `422` (validasi / file upload gagal) | Menambahkan konten baru (`FormData`, mendukung upload `thumbnail`) |
| `GET` | `/api/creator/media/{media}` | Ya (Bearer) | `creator` | `200` (berhasil), `401` (token tidak valid), `403` (bukan `creator` / bukan pemilik), `404` (konten tidak ditemukan) | Menampilkan detail konten milik creator sendiri |
| `PATCH` | `/api/creator/media/{media}` | Ya (Bearer) | `creator` | `200` (berhasil diubah), `401` (token tidak valid), `403` (bukan `creator` / bukan pemilik), `404` (konten tidak ditemukan), `422` (validasi / file tidak valid) | Mengubah konten milik sendiri (kirim `POST` + `_method=PATCH` untuk `FormData`) |
| `DELETE` | `/api/creator/media/{media}` | Ya (Bearer) | `creator` | `200` (berhasil dihapus), `401` (token tidak valid), `403` (bukan `creator` / bukan pemilik), `404` (konten tidak ditemukan) | Menghapus konten milik sendiri beserta file thumbnail |

### Ringkasan Kode Status HTTP

| Kode | Arti | Keterangan Umum di FlipPlay |
| :--- | :--- | :--- |
| `200` | OK | Request baca, login, update, hapus, atau logout berhasil |
| `201` | Created | Data baru berhasil dibuat (register, konten baru, tambah koleksi) |
| `401` | Unauthorized | Kredensial login salah, belum login, atau token JWT tidak valid / expired / sudah di-blacklist |
| `403` | Forbidden | Token valid, tetapi role bukan `creator` atau mencoba mengakses konten milik creator lain |
| `404` | Not Found | Data atau ID media yang diminta tidak ditemukan di database |
| `409` | Conflict | Duplikasi data (menambahkan media yang sudah tersimpan di koleksi pribadi) |
| `422` | Unprocessable Entity | Validasi input gagal (field wajib kosong, email duplikat, password terlalu pendek, atau file thumbnail tidak valid / melebihi 10 MB) |

## Pengujian API dengan Postman

1. Pastikan `php artisan serve` sedang aktif.
2. Import file koleksi Postman proyek ini (hasil export koleksi pengujian API FlipPlay / `DEMO 5`) ke aplikasi Postman.
3. Atur URL request ke `http://localhost:8000/api/...` dan jalankan login terlebih dahulu untuk mendapatkan Bearer token sesuai role (`user` atau `creator`).
4. Gunakan Postman untuk memverifikasi skenario sisi server yang tidak muncul di UI, seperti akses tanpa token (`401`), akses `user` ke endpoint creator (`403`), duplikat koleksi (`409`), upload file tidak valid (`422`), ID tidak ada (`404`), dan token lama yang ditolak setelah logout (`401`).

## Catatan Keamanan Repository

- Pastikan file `.env` tidak ikut ter-commit ke GitHub (tercantum di `.gitignore`). Gunakan `.env.example` sebagai panduan konfigurasi tanpa kredensial asli.
