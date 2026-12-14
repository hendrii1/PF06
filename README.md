# Laravel Database Tahap Lanjut — Pemrograman Framework (Modul 06)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Kelas:** `IS-05-01` — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

Praktikum pengelolaan basis data **Laravel** menggunakan **Eloquent ORM** (`Employee` dan `Position`) serta modularisasi **Blade Template** (`layouts.app`, `layouts.nav`, `default`, dan `employee.actions`) untuk operasi CRUD data pegawai.

- **Eloquent ORM CRUD:** Menggantikan query manual dengan model `Employee` dan `Position` untuk mengambil daftar pegawai (`Employee::all()`), memuat pilihan posisi (`Position::all()`), melihat detail (`Employee::find($id)`), memproses edit, dan menghapus data (`Employee::find($id)->delete()`).
- **Modularisasi Blade:** Memisahkan navigasi ke `resources/views/layouts/nav.blade.php` (dengan penanda rute aktif), menyusun layout utama `resources/views/layouts/app.blade.php` (`@include`, `@yield`, `@vite`), serta membuat komponen `default.blade.php` dan `employee/actions.blade.php`.
- **Halaman Terintegrasi:** Menerapkan `@extends('layouts.app')` dan `@section('content')` pada halaman pegawai, `home.blade.php`, dan `profile.blade.php`.

## Tautan & Teknologi

- **Repository GitHub:** `https://github.com/hendrii1/PF06`
- **Teknologi:** Laravel, PHP, Eloquent ORM, Blade, Bootstrap, Bootstrap Icons, Vite

## Komponen Utama

- **Model:** `Employee.php`, `Position.php`
- **Layout & Komponen Blade:** `layouts/app.blade.php`, `layouts/nav.blade.php`, `default.blade.php`, `employee/actions.blade.php`
- **Halaman View:** `home.blade.php`, `profile.blade.php`, serta tampilan CRUD pegawai

## Cara Menjalankan

1. Pastikan koneksi basis data dan migrasi/data awal sudah siap, lalu pasang dependensi yang diperlukan (`composer install` dan `npm install`).
2. Jalankan *server* Laravel (serta aset *frontend* bila diperlukan):
   ```bash
   php artisan serve