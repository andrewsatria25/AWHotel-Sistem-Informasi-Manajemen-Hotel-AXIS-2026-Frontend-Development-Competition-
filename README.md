# AWHotel – Sistem Informasi Manajemen Hotel

> AXIS 2026 | Frontend Development Competition | GALAKSI 2026

**Kategori:** B. Organizational Management & Governance

**Tim:** Duo Batak

**Perguruan Tinggi:** Universitas Islam Negeri Sultan Syarif Kasim Riau

**Status proyek:** Siap dinilai

## 1. Ringkasan Proyek

AWHotel merupakan aplikasi web Sistem Informasi Manajemen Hotel yang dirancang untuk membantu proses pengelolaan administrasi dan pelayanan hotel secara lebih terstruktur.

Pengelolaan reservasi, data kamar, pembayaran, serta pelayanan tamu yang dilakukan secara terpisah dapat menyulitkan pemantauan operasional hotel. AWHotel menghadirkan solusi melalui dua sisi pengguna, yaitu customer dan admin. Customer dapat melihat informasi kamar dan melakukan reservasi, sedangkan admin dapat mengelola data kamar, memproses reservasi, mengatur check-in dan check-out, serta memantau pembayaran.

Aplikasi ini dikembangkan sebagai demonstrasi frontend dengan HTML5, CSS3, JavaScript, JSON lokal, dan LocalStorage.

## 2. Kategori Studi Kasus

**Kategori terpilih: B. Organizational Management & Governance**

AWHotel sesuai dengan kategori ini karena berfokus pada pengelolaan administrasi dan alur pelayanan hotel. Sistem menyediakan proses reservasi, konfirmasi oleh admin, penentuan nomor kamar, pengelolaan pembayaran, serta pemantauan status pelayanan tamu.

Melalui sistem ini, aktivitas administrasi hotel dapat ditampilkan dan dikelola secara lebih terorganisasi.

## 3. Fitur Utama

| No. | Fitur | Peran pengguna | Keterangan |
|---|---|---|---|
| 1 | Informasi dan daftar kamar | Customer | Melihat informasi, tipe, harga, dan detail kamar. |
| 2 | Reservasi kamar | Customer | Mengisi data pemesanan dan memilih metode pembayaran. |
| 3 | Dashboard admin | Admin | Melihat ringkasan informasi dan aktivitas operasional hotel. |
| 4 | Manajemen kamar | Admin | Menambah, mengubah, dan menghapus data kamar. |
| 5 | Manajemen reservasi | Admin | Memeriksa dan mengelola data pemesanan. |
| 6 | Pemesanan manual | Admin | Mencatat pemesanan yang dilakukan melalui admin. |
| 7 | Check-in dan check-out | Admin | Mengelola status pelayanan tamu. |
| 8 | Pembayaran | Admin | Melihat dan mengelola informasi pembayaran. |
| 9 | Keluhan dan ulasan | Customer dan Admin | Mendukung pengelolaan keluhan serta ulasan pelanggan. |
| 10 | Laporan | Admin | Melihat ringkasan informasi operasional hotel. |

## 4. Teknologi yang Digunakan

- **Frontend:** HTML5, CSS3, dan JavaScript murni tanpa framework.
- **Sumber data:** JSON lokal sebagai data awal atau simulasi.
- **Penyimpanan:** LocalStorage browser untuk menyimpan perubahan data secara lokal.
- **Hosting:** Netlify.
- **Ikon:** SVG yang ditulis langsung dalam kode.
- **Runtime:** Tidak memerlukan instalasi Node.js atau framework tambahan untuk menjalankan versi frontend statis.

## 5. Alur Pengguna

### Customer

1. Membuka halaman utama AWHotel.
2. Melihat informasi dan daftar kamar.
3. Memilih tipe kamar dan melihat detailnya.
4. Mengisi formulir reservasi.
5. Memilih metode pembayaran, yaitu tunai atau transfer bank.
6. Melihat informasi pemesanan melalui akun customer.

### Admin

1. Membuka halaman login dan masuk menggunakan akun admin.
2. Melihat ringkasan operasional melalui dashboard.
3. Mengelola data kamar, tipe kamar, fasilitas, dan pelanggan.
4. Memeriksa serta mengonfirmasi reservasi.
5. Menentukan nomor kamar berdasarkan ketersediaan.
6. Mengelola pembayaran dan proses check-in/check-out.
7. Melihat keluhan, ulasan, serta laporan operasional.

## 6. Menjalankan Karya

### Persyaratan

- Browser modern seperti Google Chrome, Microsoft Edge, atau Mozilla Firefox.
- Visual Studio Code (disarankan).
- Ekstensi Live Server untuk menjalankan aplikasi secara lokal.

### Langkah menjalankan proyek

1. Unduh atau clone repository AWHotel.
2. Ekstrak proyek apabila diunduh dalam bentuk ZIP.
3. Buka folder proyek menggunakan Visual Studio Code.
4. Pastikan file `index.html` dan folder `data` tersedia.
5. Jalankan `index.html` menggunakan ekstensi Live Server.
6. Aplikasi akan terbuka melalui browser.

**Catatan:** Jalankan melalui server lokal seperti Live Server agar file JSON dapat dibaca oleh browser. Data perubahan disimpan pada LocalStorage browser yang digunakan.

## 7. Pengujian Fungsional

Pengujian dilakukan dengan mencoba alur penggunaan aplikasi dari sisi customer dan admin.

| Skenario | Hasil yang diharapkan | Hasil aktual | Status |
|---|---|---|---|
| Buka halaman utama | Informasi hotel tampil | Diisi berdasarkan pengujian | Lulus/Belum |
| Login admin | Admin dapat masuk ke dashboard | Diisi berdasarkan pengujian | Lulus/Belum |
| Reservasi | Data pemesanan tersimpan | Diisi berdasarkan pengujian | Lulus/Belum |
| Kelola kamar | Tambah, edit, dan hapus berjalan | Diisi berdasarkan pengujian | Lulus/Belum |
| Kelola reservasi | Reservasi dapat diproses | Diisi berdasarkan pengujian | Lulus/Belum |
| Check-in/check-out | Status pelayanan dapat dikelola | Diisi berdasarkan pengujian | Lulus/Belum |
| Pembayaran | Informasi pembayaran dapat dikelola | Diisi berdasarkan pengujian | Lulus/Belum |
| Penyimpanan lokal | Data tetap tersedia setelah halaman dimuat ulang | Diisi berdasarkan pengujian | Lulus/Belum |
| Navigasi papan ketik | Elemen interaktif dapat diakses dengan keyboard | Diisi berdasarkan pengujian | Lulus/Belum |
| Tampilan mobile | Antarmuka menyesuaikan ukuran layar | Diisi berdasarkan pengujian | Lulus/Belum |

## 8. Tautan Karya

- **Website yang sudah di-deploy:** https://awhotelaxis.netlify.app
- **Repository source code:** [Masukkan URL repository GitHub AWHotel]
- **Video demo (maksimal 3 menit):** [Masukkan URL video demo]
- **Dokumen ringkasan PDF (3–5 halaman):** AWHotel – Dokumen Ringkasan Karya.pdf

Pastikan seluruh tautan dapat diakses oleh dewan juri selama proses penjurian.

## 9. Akun Demonstrasi untuk Juri

Aplikasi menyediakan akun demonstrasi untuk membantu proses penilaian.

Kredensial akun admin dan customer disampaikan melalui kanal pengumpulan resmi atau jalur privat panitia, bukan melalui README publik.

## 10. Tim Pengembang

**Duo Batak**

- Andre Satria Wijaya – Ketua Tim
- Wardah Harahap – Anggota

Universitas Islam Negeri Sultan Syarif Kasim Riau.

## 11. Lisensi dan Atribusi

AWHotel dikembangkan sebagai karya frontend untuk AXIS 2026 Frontend Development Competition.

Implementasi menggunakan HTML5, CSS3, dan JavaScript tanpa framework. Ikon SVG ditulis langsung dalam kode. Aset dan sumber pihak ketiga yang digunakan akan dicantumkan sesuai sumber dan ketentuan lisensinya.

---

**AXIS 2026**  
*Where Innovation Meets Web Technology.*
