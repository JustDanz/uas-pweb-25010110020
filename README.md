# SukiGameStore — Website Top Up Game

SukiGameStore adalah website top up game berbasis web. Pengguna dapat memilih game, memilih nominal top up, mengisi data akun, lalu melakukan pemesanan secara online. Project ini dibuat untuk memenuhi Ujian Akhir Semester (UAS) mata kuliah Pemrograman Web, Semester Ganjil 2026/2027.

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Fitur](#fitur)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Direktori](#struktur-direktori)
- [Instalasi](#instalasi)
- [Cara Menjalankan](#cara-menjalankan)
- [Kelompok](#kelompok)
- [Lisensi](#lisensi)

---

## Tentang Project

SukiGameStore melayani top up game populer seperti Mobile Legends, Free Fire, PUBG Mobile, dan game lainnya. Setiap game memiliki daftar nominal (diamond, voucher, dan lain-lain) dengan harga masing-masing. Aplikasi dibangun dengan CodeIgniter 3.1.13 dan pola arsitektur MVC (Model-View-Controller).

## Fitur

**Pengguna**

- Registrasi, login, dan logout.
- Melihat daftar game dan produk top up.
- Memilih nominal top up dan mengisi data akun game (user ID dan server).
- Checkout dengan metode pembayaran.
- Melihat status pesanan dan riwayat transaksi.

**Admin**

- Login khusus admin.
- Mengelola data game.
- Mengelola produk dan nominal top up (tambah, ubah, hapus).
- Mengelola metode pembayaran.
- Mengelola dan memverifikasi transaksi.
- Melihat laporan transaksi dan ringkasan dashboard.

## Teknologi yang Digunakan

| Komponen     | Teknologi                        |
|--------------|----------------------------------|
| Framework    | CodeIgniter 3.1.13               |
| Bahasa       | PHP 7.4+ (kompatibel PHP 8.x)    |
| Database     | MySQL / MariaDB                  |
| Frontend     | HTML, CSS, Bootstrap, JavaScript |
| Server Lokal | XAMPP / Laragon                  |

## Struktur Direktori

```
uas-pweb-25010110020/
├── application/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   └── views/
├── assets/
│   ├── css/
│   ├── js/
│   └── img/
├── database/
│   └── uas_pweb.sql
├── system/
├── .htaccess
├── index.php
└── README.md
```

## Instalasi

1. Clone repository ini ke folder `htdocs` (XAMPP) atau `www` (Laragon).

   ```bash
   git clone https://github.com/JustDanz/uas-pweb-25010110020.git
   ```

2. Pastikan PHP dan MySQL sudah berjalan.

3. Buat database baru, misalnya `uas_pweb`, di phpMyAdmin.

4. Impor file `database/uas_pweb.sql` ke database tersebut.

5. Atur koneksi database di `application/config/database.php`.

   ```php
   $db['default']['hostname'] = 'localhost';
   $db['default']['username'] = 'root';
   $db['default']['password'] = '';
   $db['default']['database'] = 'uas_pweb';
   ```

6. Atur base URL di `application/config/config.php`.

   ```php
   $config['base_url'] = 'http://localhost/uas-pweb-25010110020/';
   $config['index_page'] = '';
   ```

7. Pastikan file `.htaccess` ada di folder utama project agar URL tidak memakai `index.php`.

## Cara Menjalankan

Buka alamat berikut di browser:

```
http://localhost/uas-pweb-25010110020/
```

Akun untuk masuk dapat dilihat pada data awal di `database/uas_pweb.sql`.

## Kelompok

Project ini dikerjakan oleh:

| No | Nama                          | NIM         | Peran   |
|----|-------------------------------|-------------|---------|
| 1  | Muhammad Dani Setiawan        | 25010110020 | Anggota |
| 2  | I Gusti Bagus Indra Adhiswara | 25010110013 | Anggota |
| 3  | Muhammad Ragil Al Ma'arij     | 25010110030 | Anggota |

## Lisensi

Project ini dibuat untuk keperluan akademik (UAS Pemrograman Web).
