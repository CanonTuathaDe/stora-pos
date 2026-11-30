# stora — Sistem POS & Inventori Retail

Website POS berbasis PHP, MySQL, HTML5, CSS, dan JavaScript dengan tampilan retail warm-white, sidebar cokelat, dan aksen gold untuk simulasi operasional toko retail kebutuhan sehari-hari.

## Fitur
- Dashboard ringkasan penjualan dan inventori.
- CRUD produk (tambah, lihat, edit, hapus).
- Kategori dan pencarian produk.
- POS / kasir dengan keranjang, diskon, metode pembayaran, uang diterima, dan kembalian.
- Checkout menyimpan transaksi dan detail transaksi.
- Stok otomatis berkurang setelah checkout.
- Barang masuk, barang keluar, dan penyesuaian stok.
- Riwayat pergerakan stok.
- Laporan penjualan 7 hari terakhir.
- Validasi input di sisi browser dan server.
- Query database menggunakan PDO prepared statements.
- Transaksi database untuk checkout dan perubahan stok.

## Teknologi
- HTML5
- CSS3
- JavaScript (Fetch API dan DOM)
- PHP 8+
- MySQL / MariaDB

## Cara menjalankan dengan XAMPP
1. Ekstrak folder `stora-pos` ke `C:\xampp\htdocs\`.
2. Jalankan Apache dan MySQL dari XAMPP Control Panel.
3. Buka `http://localhost/phpmyadmin`.
4. Import file `database.sql`.
5. Jika username/password MySQL berbeda, sesuaikan `config.php`.
6. Buka `http://localhost/stora-pos/`.

## Akun database default XAMPP
- Host: `127.0.0.1`
- Database: `stora_pos`
- Username: `root`
- Password: kosong

## Alur demo praktikum
1. Buka Ringkasan dan tunjukkan metrik inventori.
2. Buka Produk, tambah produk baru, edit data, lalu hapus data uji.
3. Buka Persediaan, catat barang masuk dan barang keluar.
4. Buka Kasir, tambahkan beberapa produk ke keranjang.
5. Terapkan diskon bila diperlukan, pilih metode pembayaran, masukkan uang diterima untuk pembayaran tunai.
6. Proses pembayaran. Sistem membuat invoice, menyimpan transaksi, mengurangi stok, dan mencatat pergerakan stok.
7. Buka Transaksi dan Pergerakan Stok untuk memverifikasi integrasi.
8. Buka Laporan untuk melihat ringkasan penjualan.

## Catatan
- Data harga dan stok awal adalah data simulasi untuk praktikum, bukan harga pasar aktual.
- Sistem ini merupakan fondasi proyek praktikum. Sebelum digunakan untuk operasional bisnis sungguhan, tambahkan autentikasi/otorisasi, audit log, backup, CSRF protection, dan pengujian keamanan.
- Produk yang sudah terkait transaksi tidak dapat dihapus karena relasi foreign key; gunakan produk lain untuk transaksi uji.
