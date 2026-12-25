# AWHotel – Sistem Informasi Manajemen Hotel

> AXIS 2026 | Frontend Development Competition | GALAKSI 2026

**Kategori:** B. Organizational Management & Governance

**Tim:** Duo Batak

**Perguruan Tinggi:** Universitas Islam Negeri Sultan Syarif Kasim Riau

**Status Proyek:** Siap Dinilai

---

## 1. Ringkasan Proyek

AWHotel merupakan aplikasi web Sistem Informasi Manajemen Hotel yang dirancang untuk membantu pengelolaan administrasi dan pelayanan hotel secara lebih terstruktur, praktis, dan efisien.

Pengelolaan reservasi, data kamar, pembayaran, serta pelayanan tamu yang dilakukan secara terpisah dapat menyulitkan pemantauan operasional hotel. AWHotel menghadirkan solusi melalui dua sisi pengguna, yaitu customer dan admin. Customer dapat melihat informasi kamar dan melakukan reservasi, sedangkan admin dapat mengelola data kamar, memproses reservasi, mengatur check-in dan check-out, serta memantau pembayaran.

Aplikasi ini dikembangkan sebagai demonstrasi frontend menggunakan HTML5, CSS3, JavaScript, JSON lokal, dan LocalStorage.

## 2. Kategori Studi Kasus

**Kategori Terpilih: B. Organizational Management & Governance**

AWHotel sesuai dengan kategori ini karena berfokus pada pengelolaan administrasi dan alur pelayanan hotel. Sistem menyediakan proses reservasi, konfirmasi oleh admin, penentuan nomor kamar, pengelolaan pembayaran, serta pemantauan status pelayanan tamu.

Melalui AWHotel, aktivitas administrasi hotel dapat dikelola dalam satu aplikasi sehingga informasi lebih terorganisasi dan mudah dipantau.

## 3. Fitur Utama

| No. | Fitur | Peran Pengguna | Keterangan |
|---|---|---|---|
| 1 | Halaman utama | Customer | Menampilkan informasi hotel dan layanan yang tersedia. |
| 2 | Daftar dan detail kamar | Customer | Menampilkan pilihan tipe kamar, harga, dan informasi kamar. |
| 3 | Reservasi kamar | Customer | Memungkinkan pelanggan mengisi data pemesanan dan memilih metode pembayaran. |
| 4 | Dashboard admin | Admin | Menampilkan ringkasan informasi dan aktivitas operasional hotel. |
| 5 | Manajemen kamar | Admin | Mengelola data kamar melalui proses tambah, edit, dan hapus. |
| 6 | Manajemen tipe kamar | Admin | Mengelola informasi tipe kamar hotel. |
| 7 | Manajemen fasilitas | Admin | Mengelola fasilitas yang tersedia pada hotel. |
| 8 | Manajemen pelanggan | Admin | Melihat dan mengelola data pelanggan. |
| 9 | Manajemen reservasi | Admin | Memeriksa dan memproses data pemesanan pelanggan. |
| 10 | Pemesanan manual | Admin | Mencatat pemesanan yang dilakukan melalui administrator. |
| 11 | Check-in dan check-out | Admin | Mengelola status pelayanan tamu hotel. |
| 12 | Pembayaran | Admin | Melihat dan mengelola informasi pembayaran. |
| 13 | Keluhan dan ulasan | Customer dan Admin | Mendukung penyampaian keluhan dan pengelolaan ulasan pelanggan. |
| 14 | Laporan | Admin | Menampilkan ringkasan informasi operasional hotel. |

## 4. Teknologi yang Digunakan

- **HTML5:** Membangun struktur halaman aplikasi.
- **CSS3:** Mengatur desain, tata letak, warna, dan tampilan responsif.
- **JavaScript:** Mengatur interaksi pengguna, proses aplikasi, dan pengelolaan data.
- **JSON lokal:** Menyediakan data awal atau data simulasi aplikasi.
- **LocalStorage:** Menyimpan perubahan data pada browser agar tetap tersedia setelah halaman dimuat ulang.
- **Hosting:** Netlify.
- **Ikon:** SVG yang ditulis langsung dalam kode.

Aplikasi dikembangkan menggunakan JavaScript murni tanpa framework frontend tambahan.

## 5. Alur Pengguna

### A. Customer

1. Membuka halaman utama AWHotel.
2. Melihat informasi hotel dan daftar kamar.
3. Memilih tipe kamar dan melihat detail kamar.
4. Mengisi formulir reservasi.
5. Memilih metode pembayaran, yaitu tunai atau transfer bank.
6. Melihat informasi pemesanan melalui akun pelanggan.

### B. Admin

1. Membuka halaman login dan masuk menggunakan akun administrator.
2. Melihat ringkasan aktivitas hotel melalui dashboard.
3. Mengelola data kamar, tipe kamar, fasilitas, dan pelanggan.
4. Memeriksa dan mengonfirmasi reservasi pelanggan.
5. Menentukan nomor kamar berdasarkan ketersediaan.
6. Mengelola informasi pembayaran.
7. Memproses check-in dan check-out tamu.
8. Melihat keluhan, ulasan, serta laporan operasional hotel.

## 6. Menjalankan Karya

### Persyaratan

- Browser modern seperti Google Chrome, Microsoft Edge, atau Mozilla Firefox.
- Visual Studio Code.
- Ekstensi Live Server.

### Langkah menjalankan aplikasi

1. Clone atau unduh repository AWHotel.
2. Ekstrak proyek apabila diunduh dalam bentuk ZIP.
3. Buka folder proyek menggunakan Visual Studio Code.
4. Pastikan file `index.html` dan folder `data` tersedia.
5. Jalankan file `index.html` menggunakan ekstensi Live Server.
6. Aplikasi akan terbuka melalui browser.

**Catatan:** Aplikasi dijalankan melalui server lokal agar browser dapat membaca file JSON. Data perubahan disimpan menggunakan LocalStorage pada browser yang digunakan.

## 7. Pengujian Fungsional

Pengujian fungsional dilakukan dengan mencoba alur penggunaan aplikasi dari sisi customer dan administrator.

| Skenario | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|
| Buka halaman utama | Informasi hotel tampil | Halaman utama berhasil menampilkan informasi hotel dan daftar kamar. | Lulus |
| Login admin | Admin dapat masuk ke dashboard | Admin berhasil login dan diarahkan ke dashboard. | Lulus |
| Reservasi | Data pemesanan tersimpan | Data reservasi berhasil disimpan dan ditampilkan pada sistem. | Lulus |
| Kelola reservasi | Reservasi dapat diproses | Admin berhasil melihat dan memproses data reservasi. | Lulus |
| Check-in/check-out | Status pelayanan dapat dikelola | Admin berhasil mengelola status check-in dan check-out tamu. | Lulus |
| Pembayaran | Informasi pembayaran dapat dikelola | Informasi pembayaran berhasil ditampilkan dan dikelola oleh admin. | Lulus |
| Penyimpanan lokal | Data tetap tersedia setelah halaman dimuat ulang | Data tersimpan di LocalStorage dan tetap tersedia setelah halaman dimuat ulang. | Lulus |
| Navigasi papan ketik | Elemen interaktif dapat diakses dengan keyboard | Elemen interaktif dapat digunakan melalui navigasi keyboard. | Lulus |
| Tampilan mobile | Antarmuka menyesuaikan ukuran layar | Tampilan menyesuaikan ukuran layar perangkat mobile. | Lulus |

## 8. Tautan Karya

- **Website yang sudah di-deploy:** https://awhotelaxis.netlify.app
- **Repository source code:** https://github.com/andrewsatria25/AWHotel-Sistem-Informasi-Manajemen-Hotel-AXIS-2026-Frontend-Development-Competition-.git
- **Video demo:** https://youtu.be/n2EtKtXAxfQ?is=F1w23Bc0vzzUgs1K
- **Dokumen ringkasan karya:** AWHotel-Sistem Informasi Manajemen Hotel.pdf

Seluruh tautan karya disediakan untuk memudahkan dewan juri mengakses dan meninjau aplikasi selama proses penilaian.

## 9. Akun Demonstrasi untuk Juri

AWHotel menyediakan akun demonstrasi untuk membantu proses penilaian aplikasi.

Kredensial akun administrator dan customer disampaikan melalui kanal pengumpulan resmi atau jalur privat panitia. Informasi kata sandi tidak dicantumkan pada repository publik demi menjaga keamanan akun demonstrasi.

## 10. Tim Pengembang

**Nama Tim:** Duo Batak

**Perguruan Tinggi:** Universitas Islam Negeri Sultan Syarif Kasim Riau

**Anggota Tim:**

1. **Andre Satria Wijaya** – Ketua Tim
2. **Wardah Harahap** – Anggota

## 11. Lisensi dan Atribusi

AWHotel dikembangkan sebagai karya frontend untuk AXIS 2026 Frontend Development Competition.

Aplikasi menggunakan HTML5, CSS3, dan JavaScript tanpa framework frontend tambahan. Ikon SVG ditulis langsung dalam kode. Atribusi terhadap aset atau sumber pihak ketiga akan dicantumkan sesuai sumber dan ketentuan lisensi masing-masing apabila digunakan.

---

**AXIS 2026**  
*Where Innovation Meets Web Technology.*
