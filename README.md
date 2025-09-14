# Libtera - Sistem Manajemen Perpustakaan

Libtera adalah sistem informasi perpustakaan berbasis web yang dirancang untuk mengelola semua aspek operasional perpustakaan sekolah secara efisien. Proyek ini dibuat sebagai bagian dari tugas Rekayasa Perangkat Lunak (RPL).

## ✨ Fitur Utama

Sistem ini memiliki dua dasbor utama dengan fitur yang berbeda untuk setiap peran pengguna: Admin dan Siswa.

### 👨‍💼 Dasbor Admin
- **Manajemen Pengguna:** Mengelola data admin dan siswa (tambah, edit, hapus).
- **Manajemen Katalog Buku:** Mengelola koleksi buku fisik (tambah, edit, hapus, perbarui stok).
- **Manajemen E-book:** Mengelola koleksi buku digital (upload, edit, hapus).
- **Manajemen Kategori:** Mengelola kategori buku untuk mempermudah klasifikasi.
- **Verifikasi Peminjaman:** Menyetujui atau menolak permintaan peminjaman dari siswa.
- **Pengelolaan Pengembalian:** Mencatat pengembalian buku dari siswa.
- **Manajemen Denda:** Mengelola denda untuk buku yang hilang atau terlambat dikembalikan.
- **Notifikasi:** Mengirim notifikasi kepada siswa.
- **Email Sender:** Fitur untuk mengirim email (detail implementasi ada di `Dashboard/Admin/Email_Sender/`).

### 👨‍🎓 Dasbor Siswa
- **Pencarian & Pratinjau Buku:** Mencari buku dan melihat detailnya.
- **Peminjaman Buku:** Mengajukan permintaan untuk meminjam buku fisik.
- **Pembaca E-book:** Membaca e-book secara online dengan fitur flipbook.
- **Tanya AI:** Fitur berbasis AI (menggunakan Gemini API) untuk bertanya tentang e-book yang sedang dibaca.
- **Riwayat Peminjaman:** Melihat riwayat peminjaman buku.
- **Status Denda:** Melihat status denda yang aktif.
- **Rating Buku:** Memberikan rating pada buku yang telah dibaca.
- **Notifikasi:** Menerima notifikasi dari admin.

## 🛠️ Teknologi yang Digunakan

- **Backend:** PHP
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL
- **Server:** Direkomendasikan menggunakan XAMPP (Apache, MySQL)

## 🚀 Panduan Memulai

Untuk menjalankan proyek ini di lingkungan lokal Anda, ikuti langkah-langkah berikut:

### Prasyarat
- Pastikan Anda telah menginstal [XAMPP](https://www.apachefriends.org/index.html) atau server lokal sejenis.
- Web browser (misalnya, Google Chrome, Firefox).
- Editor kode (misalnya, Visual Studio Code).

### Instalasi
1.  **Clone repository ini:**
    ```bash
    git clone https://github.com/username/reponame.git
    ```
2.  **Pindahkan folder proyek:**
    - Pindahkan folder `libtera` (atau nama folder proyek Anda) ke dalam direktori `htdocs` di dalam folder instalasi XAMPP Anda.

3.  **Jalankan Apache & MySQL:**
    - Buka XAMPP Control Panel dan jalankan modul Apache dan MySQL.

4.  **Impor Database:**
    - Buka `phpMyAdmin` (biasanya dapat diakses melalui `http://localhost/phpmyadmin`).
    - Buat database baru dengan nama `libtera`.
    - Pilih database `libtera`, lalu buka tab **Import**.
    - Pilih file `libtera.sql` yang ada di dalam folder proyek dan klik **Go**.

5.  **Konfigurasi Koneksi:**
    - Koneksi database sudah diatur dalam file `connect.php`. Pengaturan defaultnya adalah:
      ```php
      $connect = mysqli_connect("localhost", "root", "", "libtera");
      ```
    - Jika konfigurasi database Anda berbeda, silakan sesuaikan file ini.

6.  **Akses Aplikasi:**
    - Buka browser Anda dan akses `http://localhost/libtera` (sesuaikan `libtera` dengan nama folder proyek Anda).

## 📂 Struktur Proyek

```
/
├── Dashboard/
│   ├── Admin/            # Dasbor dan logika untuk admin
│   └── Siswa/            # Dasbor dan logika untuk siswa
├── assets/               # Aset gambar dan ikon
├── layout/               # Komponen layout (header, footer, dll.)
├── uploads/              # Folder untuk unggahan (cover buku, e-book)
├── connect.php           # File koneksi database
├── index.php             # Halaman utama (landing page atau login)
├── login.php             # Halaman login
├── signup.php            # Halaman pendaftaran siswa
├── libtera.sql           # File dump skema dan data database
└── README.md             # File ini
```

---
Dibuat dengan ❤️ untuk pendidikan.
