# SIPINLAB API

REST API untuk **SIPINLAB (Sistem Informasi Peminjaman Alat Laboratorium)**.

Backend ini dikembangkan menggunakan Laravel 13, Laravel Sanctum, dan MySQL sebagai bagian dari praktikum Pemrograman Frontend.

## Teknologi yang Digunakan

- PHP 8.3 atau lebih baru
- Laravel 13
- Laravel Sanctum
- MySQL 8 atau MariaDB 10.4+
- Composer 2
- Postman

## Persyaratan Sistem

Pastikan perangkat sudah memiliki:

- PHP dengan ekstensi `pdo_mysql`, `mbstring`, `openssl`, dan `intl`.
- Composer.
- MySQL atau MariaDB.
- Git.
- Web browser dan Postman.

## Instalasi dan Menjalankan Proyek

### 1. Clone Repository

```bash
git clone https://github.com/Faizin-A/sipinlab-api.git
```

Masuk ke direktori proyek:

```bash
cd sipinlab-api
```

### 2. Install Dependencies

```bash
composer install
```

### 3. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

Untuk Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Konfigurasi Database

Buat database baru dengan nama:

```text
sipinlab
```

Kemudian sesuaikan konfigurasi database pada file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sipinlab
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan username dan password dengan konfigurasi MySQL pada komputer masing-masing.

### 6. Migrasi dan Seeder

Jalankan perintah berikut untuk membuat tabel dan mengisi data awal:

```bash
php artisan migrate --seed
```

### 7. Menjalankan Server

```bash
php artisan serve
```

Backend dapat diakses melalui:

```text
http://127.0.0.1:8000
```

Base URL API:

```text
http://127.0.0.1:8000/api
```

## Akun Pengguna Contoh

Akun berikut tersedia sebagai data awal dari seeder:

| Email | Role | Password |
|---|---|---|
| admin@sipinlab.test | Admin | password |
| petugas@sipinlab.test | Petugas | password |

## Daftar Endpoint API

Semua endpoint selain `GET /api` dan `POST /api/login` memerlukan autentikasi menggunakan Bearer Token.

### Autentikasi

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api` | Informasi API |
| POST | `/api/login` | Login pengguna |
| GET | `/api/me` | Informasi pengguna aktif |
| POST | `/api/logout` | Logout pengguna |

### Dashboard

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/dashboard` | Ringkasan data dashboard |

### Kategori

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/kategori` | Menampilkan daftar kategori |
| POST | `/api/kategori` | Menambahkan kategori |
| GET | `/api/kategori/{id}` | Menampilkan detail kategori |
| PUT | `/api/kategori/{id}` | Mengubah kategori |
| DELETE | `/api/kategori/{id}` | Menghapus kategori (Admin) |

### Alat

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/alat` | Menampilkan daftar alat |
| POST | `/api/alat` | Menambahkan alat |
| GET | `/api/alat/{id}` | Menampilkan detail alat |
| PUT | `/api/alat/{id}` | Mengubah data alat |
| DELETE | `/api/alat/{id}` | Menghapus alat (Admin) |

Parameter pencarian dan filter yang tersedia:

- `search`
- `kategori_id`
- `kondisi`
- `tersedia`
- `page`
- `per_page`

### Peminjaman

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/peminjaman` | Menampilkan daftar peminjaman |
| POST | `/api/peminjaman` | Mencatat peminjaman |
| GET | `/api/peminjaman/{id}` | Menampilkan detail peminjaman |
| PATCH | `/api/peminjaman/{id}/kembali` | Mencatat pengembalian |

Parameter pencarian dan filter:

- `status`
- `search`
- `page`

## Kontrak API

Setiap request API menggunakan header:

```http
Accept: application/json
```

Endpoint yang membutuhkan autentikasi menggunakan:

```http
Authorization: Bearer <token>
```

Kode status HTTP yang digunakan:

| Status | Keterangan |
|---|---|
| 200 | Request berhasil |
| 201 | Data berhasil dibuat |
| 401 | Belum terautentikasi |
| 403 | Tidak memiliki hak akses |
| 404 | Data tidak ditemukan |
| 422 | Validasi gagal |
| 429 | Terlalu banyak percobaan request |

Respons API menggunakan format JSON dengan properti `data` dan `meta` sesuai jenis endpoint.

## Pengujian API

Pengujian endpoint dilakukan menggunakan Postman.

Pengujian meliputi:

- Memeriksa koneksi API.
- Login menggunakan akun admin dan petugas.
- Mengakses data kategori.
- Mengakses data alat.
- Mengakses data peminjaman.
- Menguji autentikasi menggunakan Bearer Token.

## Struktur Proyek

```text
sipinlab-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Resources/
│   └── Models/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── factories/
│   └── seeders/
├── public/
├── resources/
├── routes/
│   ├── api.php
│   ├── console.php
│   └── web.php
├── tests/
├── .env.example
├── artisan
├── composer.json
└── README.md
```

## Catatan

- File `.env` tidak disertakan dalam repository karena berisi konfigurasi lokal dan informasi sensitif.
- Folder `vendor/` tidak disertakan karena dependensi dapat diinstal kembali menggunakan Composer.
- Gunakan file `.env.example` sebagai template konfigurasi environment.

## Repository

GitHub: https://github.com/Faizin-A/sipinlab-api

---

**SIPINLAB – Sistem Informasi Peminjaman Alat Laboratorium**

Proyek Praktikum Pemrograman Frontend.