# Website Top Up — UAS Pemrograman Web

Website layanan top up game / pulsa / e-wallet yang dibangun sebagai project kelompok untuk memenuhi Ujian Akhir Semester (UAS) mata kuliah Pemrograman Web, Semester Ganjil 2026/2027.

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Fitur](#fitur)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Direktori](#struktur-direktori)
- [Instalasi](#instalasi)
- [Konfigurasi](#konfigurasi)
- [Cara Menjalankan](#cara-menjalankan)
- [Kelompok](#kelompok)
- [Lisensi](#lisensi)

---

## Tentang Project

Aplikasi ini merupakan platform top up berbasis web yang memungkinkan pengguna untuk membeli produk digital (diamond game, pulsa, voucher, dll.) secara online. Dibangun menggunakan CodeIgniter 3.1.13 dengan pola arsitektur MVC (Model-View-Controller).

## Fitur

- Autentikasi pengguna (login, register, logout)
- Daftar produk/layanan top up
- Riwayat transaksi pengguna
- Panel admin untuk mengelola produk & transaksi
- Simulasi/metode pembayaran
- Dashboard laporan transaksi (admin)

Catatan: sesuaikan daftar di atas dengan fitur yang benar-benar diimplementasikan pada project ini.

## Teknologi yang Digunakan

| Komponen       | Teknologi            |
|----------------|-----------------------|
| Framework      | CodeIgniter 3.1.13    |
| Bahasa         | PHP                   |
| Database       | MySQL / MariaDB       |
| Frontend       | HTML, CSS, Bootstrap, JavaScript |
| Server Lokal   | XAMPP / Laragon       |

## Struktur Direktori (Rencana)

```
uas-pweb-25010110020/
├── application/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   └── config/
├── assets/
│   ├── css/
│   ├── js/
│   └── img/
├── system/
├── database/
│   └── uas_pweb.sql
└── README.md
```

## Instalasi (Rencana)

1. Clone repository ini
   ```bash
   git clone https://github.com/<username>/uas-pweb-25010110020.git
   cd uas-pweb-25010110020
   ```

2. Siapkan server lokal (XAMPP/Laragon) dan pastikan PHP serta MySQL aktif.

3. Import database
   - Buat database baru di phpMyAdmin, misalnya `uas_pweb`.
   - Import file `database/uas_pweb.sql` ke database tersebut.

4. Konfigurasi koneksi database di `application/config/database.php`:
   ```php
   $db['default']['hostname'] = 'localhost';
   $db['default']['username'] = 'root';
   $db['default']['password'] = '';
   $db['default']['database'] = 'uas_pweb';
   ```

5. Atur base URL di `application/config/config.php`:
   ```php
   $config['base_url'] = 'http://localhost/uas-pweb-25010110020/';
   ```

## Cara Menjalankan

Jalankan project melalui browser:

```
http://localhost/uas-pweb-25010110020/
```

Pastikan folder project sudah berada di dalam direktori `htdocs` (XAMPP) atau `www` (Laragon).

## Kelompok

Project ini dikerjakan oleh:

| No | Nama                              | NIM           | Peran   |
|----|------------------------------------|---------------|---------|
| 1  | Muhammad Dani Setiawan              | 25010110020   | Anggota   |
| 2  | I Gusti Bagus Indra Adhiswara        | 25010110013   | Anggota |
| 3  | Muhammad Ragil Al Ma'arij             | 25010110030   | Anggota |

## Lisensi

Project ini dibuat untuk keperluan akademik (UAS Pemrograman Web).
