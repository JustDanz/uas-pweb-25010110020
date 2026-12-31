# SukiGameStore — Website Top Up Game

SukiGameStore adalah website top up game berbasis web. Pengguna dapat memilih game, memilih nominal top up, mengisi data akun, lalu membayar secara online melalui payment gateway Xendit. Project ini dibuat untuk memenuhi Ujian Akhir Semester (UAS) mata kuliah Pemrograman Web, Semester Ganjil 2026/2027.

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Fitur](#fitur)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Direktori](#struktur-direktori)
- [Instalasi](#instalasi)
- [Konfigurasi Xendit](#konfigurasi-xendit)
- [Cara Menjalankan](#cara-menjalankan)
- [Kelompok](#kelompok)
- [Lisensi](#lisensi)

---

## Tentang Project

SukiGameStore melayani top up game populer seperti Mobile Legends, Free Fire, PUBG Mobile, dan game lainnya. Setiap game memiliki daftar nominal (diamond, voucher, dan lain-lain) dengan harga masing-masing. Aplikasi dibangun dengan CodeIgniter 3.1.13 dan pola arsitektur MVC (Model-View-Controller). Pembayaran diproses oleh Xendit.

## Fitur

**Pengguna**

- Registrasi, login, dan logout.
- Melihat daftar game dan produk top up.
- Memilih nominal top up dan mengisi data akun game (user ID dan server).
- Checkout dan membayar lewat Xendit (Virtual Account, e-wallet, QRIS, gerai retail, dan kartu).
- Status pesanan berubah otomatis setelah Xendit mengirim callback pembayaran.
- Melihat status pesanan dan riwayat transaksi.

**Admin**

- Login khusus admin.
- Mengelola data game.
- Mengelola produk dan nominal top up (tambah, ubah, hapus).
- Memantau pembayaran dan transaksi masuk.
- Mengubah status pesanan (diproses, selesai, gagal).
- Melihat laporan transaksi dan ringkasan dashboard.

## Teknologi yang Digunakan

| Komponen        | Teknologi                        |
|-----------------|----------------------------------|
| Framework       | CodeIgniter 3.1.13               |
| Bahasa          | PHP 7.4+ (kompatibel PHP 8.x)    |
| Database        | MySQL / MariaDB                  |
| Frontend        | HTML, CSS, Bootstrap, JavaScript |
| Payment Gateway | Xendit (Invoice API)             |
| Server Lokal    | XAMPP / Laragon                  |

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

## Konfigurasi Xendit

1. Buat akun di [Xendit Dashboard](https://dashboard.xendit.co/) lalu masuk ke mode **Test** untuk pengembangan.
2. Buka menu **Settings → Developers → API Keys**, lalu salin **Secret Key**. Jangan pakai secret key di kode yang di-push ke GitHub.
3. Salin **Callback Token** di menu yang sama.
4. Isi kredensial di environment atau file konfigurasi project.

   ```php
   define('XENDIT_SECRET_KEY', 'xnd_development_...');
   define('XENDIT_CALLBACK_TOKEN', '...');
   ```

5. Buat invoice dari server dengan Basic Auth memakai secret key.

   ```php
   $payload = [
       'external_id'  => 'INV-' . $id_pesanan,
       'amount'       => $total_harga,
       'description'  => 'Top up ' . $nama_produk,
       'invoice_duration' => 86400,
       'success_redirect_url' => base_url('pesanan/' . $id_pesanan),
       'failure_redirect_url' => base_url('pesanan/' . $id_pesanan),
   ];
   ```

   Endpoint: `POST https://api.xendit.co/v2/invoices` dengan header
   `Authorization: Basic base64(secret_key:)`.

6. Daftarkan URL callback di Xendit Dashboard, misalnya:

   ```
   https://domain-kamu/pembayaran/callback
   ```

   Untuk pengujian di localhost, pakai tunnel seperti ngrok atau Cloudflare Tunnel agar Xendit bisa mengirim callback. Cocokkan header `x-callback-token` dengan callback token sebelum memproses status pembayaran.

7. Saat callback masuk, ubah status pesanan sesuai status invoice:
   - `PAID` → pesanan dibayar dan siap diproses.
   - `EXPIRED` → pesanan kedaluwarsa.
   - `PENDING` → menunggu pembayaran.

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
| 1  | Muhammad Dani Setiawan        | 25010110020 | Ketua   |
| 2  | I Gusti Bagus Indra Adhiswara | 25010110013 | Anggota |
| 3  | Muhammad Ragil Al Ma'arij     | 25010110030 | Anggota |

## Lisensi

Project ini dibuat untuk keperluan akademik (UAS Pemrograman Web).
