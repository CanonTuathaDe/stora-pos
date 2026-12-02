# stora — Retail POS & Inventory Management

STORA adalah aplikasi berbasis web untuk mengelola operasional toko retail, meliputi produk, persediaan, transaksi penjualan, dan laporan.

## 1. Teknologi

- PHP 8+
- MySQL / MariaDB
- HTML5
- CSS3
- Vanilla JavaScript
- PDO untuk koneksi database

## 2. Persyaratan

- Windows
- XAMPP
- PHP 8 atau lebih baru
- MySQL / MariaDB
- Browser modern

Pastikan ekstensi PHP berikut aktif:
- pdo_mysql
- fileinfo
- mbstring

## 3. Instalasi

1. Ekstrak folder `stora-pos` ke `C:\xampp\htdocs\`.
2. Buka XAMPP Control Panel.
3. Jalankan Apache dan MySQL.
4. Buka `http://localhost/phpmyadmin`.
5. Buat database bernama `stora_pos`, atau import langsung file `database.sql` yang sudah berisi perintah CREATE DATABASE.
6. Sesuaikan konfigurasi database di `config.php` jika diperlukan.
7. Buka aplikasi melalui:

   `http://localhost/storan/stora-pos/`

## 4. Konfigurasi Database

Pengaturan default XAMPP:

- Host: `127.0.0.1`
- Database: `stora_pos`
- Username: `root`
- Password: kosong

Jika konfigurasi MySQL berbeda, ubah nilai host, database, username, dan password di `config.php`.

## 5. Fitur Aplikasi

- Dashboard penjualan dan inventori
- Manajemen produk
- Manajemen kategori
- Pencarian produk
- Upload gambar produk
- Manajemen persediaan
- Pencatatan barang masuk dan keluar
- Kasir / Point of Sale
- Checkout dan metode pembayaran
- Riwayat transaksi
- Pergerakan stok
- Laporan penjualan

## 6. Struktur Folder

```text
stora-pos/
├── assets/
│   ├── images/
│   ├── products/
│   ├── app.js
│   └── style.css
├── api.php
├── config.php
├── database.sql
├── index.php
└── README.md
```

## 7. Catatan

- Data produk dan harga awal merupakan data simulasi.
- Database harus diimpor sebelum aplikasi dijalankan.
- Pastikan folder `assets/products/` dapat ditulisi oleh PHP agar upload gambar berfungsi.
- Proyek ini ditujukan untuk pembelajaran dan pengembangan. Sebelum digunakan dalam operasional bisnis sungguhan, diperlukan penguatan autentikasi, otorisasi, keamanan, dan backup database.
