# Mini Perpus

Aplikasi manajemen perpustakaan berbasis Laravel dengan pengaturan hak akses pengguna (role dan permission).

## Fitur

- Manajemen data perpustakaan: [ISI: buku, anggota, peminjaman, dll.]
- Pengaturan role dan permission menggunakan Spatie Permission
- Autentikasi pengguna
- [ISI: fitur lain, jika ada]

## Role dan Hak Akses

| Role | Hak akses |
|---|---|
| [ISI: contoh Admin] | [ISI] |
| [ISI: contoh Anggota] | [ISI] |

## Teknologi

- PHP, Laravel 13
- Spatie Laravel-Permission
- [ISI: database, contoh MySQL]

## Prasyarat

- PHP (sesuai syarat minimum Laravel 13)
- Composer
- Database [ISI]
- Node.js dan npm (jika memakai Vite)

## Cara Menjalankan

1. Clone repositori:

   ```bash
   git clone https://github.com/NebulaEst/mini-perpus.git
   cd mini-perpus
   ```

2. Pasang dependensi:

   ```bash
   composer install
   ```

3. Siapkan environment:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Atur koneksi database di file `.env`, lalu migrasi:

   ```bash
   php artisan migrate --seed
   ```

   Hapus `--seed` jika tidak ada seeder.

5. Jalankan aplikasi:

   ```bash
   php artisan serve
   ```

   Buka http://127.0.0.1:8000

## Akun Uji Coba

| Role | Email | Password |
|---|---|---|
| [ISI] | [ISI] | [ISI] |

## Pengembang

Rafly Al Razaq, D3 Sistem Informasi, Politeknik Negeri Padang
GitHub: [@NebulaEst](https://github.com/NebulaEst)
