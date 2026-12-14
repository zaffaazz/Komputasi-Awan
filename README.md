# RuangKu - Sistem Pemesanan Ruangan Kampus

**RuangKu** adalah aplikasi web berbasis *client-side* untuk mengelola data ruangan serta peminjaman ruang kelas dan ruang rapat di lingkungan kampus. Aplikasi ini dikembangkan sebagai tugas mata kuliah **Komputasi Awan**.

---

## Anggota Kelompok 09 (Kelas IF-12-04)

Program Studi Informatika, Universitas Telkom Purwokerto:

| Nama Lengkap | NIM |
| :--- | :--- |
| **Boutefhika Nuha Ziydatul Khair** | 2311102316 |
| **Nofia Dewi Fitriana** | 103112400255 |
| **Alya Maghfira Pratiwi** | 103112400240 |
| **Zaffa Azzahra** | 103112400212 |

---

## Fitur Utama

* **Dashboard Administrasi:** Menampilkan ringkasan total ruangan, statistik pemesanan hari ini, pengajuan yang menunggu persetujuan, tingkat kapasitas penggunaan ruangan, serta pencarian cepat daftar pemesanan terbaru.
* **Manajemen Ruangan & Cek Ketersediaan:** 
  * Pencarian ruangan yang tersedia berdasarkan tanggal, jam mulai, dan jam selesai.
  * Fitur CRUD (Tambah, Ubah, Hapus) data ruangan (khusus peran **Admin**).
* **Sistem Pemesanan & Validasi Bentrok:**
  * Pengajuan peminjaman ruangan untuk pengguna yang sudah login (**Mahasiswa**, **Staf**, **Admin**).
  * Validasi otomatis untuk mencegah jadwal bentrok pada ruangan dan waktu yang sama.
  * Persetujuan (*Setujui* / *Tolak*) pemesanan oleh Admin, serta pembatalan oleh pemesan.
* **Manajemen Pengguna & Autentikasi:**
  * Fitur Login dan Registrasi akun baru.
  * Pengelolaan daftar pengguna dan peran oleh Admin.
* **Penyimpanan Lokal:** Menggunakan `localStorage` browser (`ruangku2`) sehingga perubahan data tetap tersimpan selama sesi penggunaan di browser.

---

## Teknologi yang Digunakan

* **HTML5** (Struktur halaman & ikon vektor SVG)
* **CSS3** (Responsive Grid & Flexbox layout, CSS Variables, Google Fonts *Plus Jakarta Sans*)
* **Vanilla JavaScript (ES6+)** (Single-Page Application berbasis *hash routing* `#dashboard`, `#ruangan`, `#pemesanan`, `#pengguna`, `#akun`, `#profil`)

---

## Cara Menjalankan & Akun Demo

1. Clone atau unduh repositori ini.
2. Buka file `index.html` langsung melalui browser, atau jalankan menggunakan server lokal (seperti *Live Server* di VS Code) maupun layanan *static web hosting*.
3. Untuk mencoba fitur penuh sebagai administrator, masuk ke menu **Login / Akun** dan gunakan kredensial demo berikut:
   * **Email Admin:** `admin@kampus.ac.id`
   * **Email Pengguna Lainnya:** `nuha@kampus.ac.id` (Mahasiswa), `hendra@kampus.ac.id` (Staf), `siti@kampus.ac.id` (Mahasiswa)
