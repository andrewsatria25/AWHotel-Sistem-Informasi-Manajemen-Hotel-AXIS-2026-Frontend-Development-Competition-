AWHotel: Sistem Informasi Manajemen Hotel
Dokumen Ringkasan Karya | AXIS 2026 Frontend Development Competition | GALAKSI 2026 |
B. Organizational Management & Governance
1. Identitas Tim
Butir	Keterangan
Nama tim	Duo Batak
Perguruan tinggi	Universitas Islam Negeri Sultan Syarif Kasim Riau
Ketua tim	Andre Satria Wijaya
Anggota	Wardah Harahap
Judul karya	AWHotel: Sistem Informasi Manajemen Hotel
Kategori studi kasus	B. Organizational Management & Governance
2. Masalah yang Diangkat
Pengelolaan hotel yang dilakukan secara terpisah atau masih manual dapat menjadi kurang efisien. Tiga masalah yang ingin diatasi:
•	Reservasi sulit dipantau. Pemesanan yang tidak tercatat rapi rawan menimbulkan kesalahan pengelolaan.
•	Data kamar tidak terorganisasi. Pengelola membutuhkan informasi kamar dan tipe kamar yang jelas.
•	Pelayanan dan transaksi tercecer. Check-in, check-out, dan pembayaran perlu tercatat agar mudah diperiksa.
3. Target Pengguna
•	Customer (tamu hotel): melihat pilihan dan detail kamar, mengisi data reservasi, serta memilih metode pembayaran.
•	Admin (pengelola hotel): memantau dashboard, mengelola kamar dan reservasi, memproses check-in dan check-out, serta memantau pembayaran.
4. Solusi dan Kesesuaian Kategori B
AWHotel menyatukan tampilan customer dan dashboard admin dalam satu aplikasi: reservasi online, konfirmasi reservasi oleh admin, pengelolaan kamar, check-in dan check-out, serta pemantauan pembayaran.
Manfaat yang diharapkan: informasi kamar lebih terstruktur, reservasi dan transaksi mudah dipantau, dan administrasi hotel terintegrasi.
5. Analisis Kebutuhan dan Alur Reservasi
Alur layanan tamu dirancang berurutan:
Reservasi (customer) → Konfirmasi (admin) → Penentuan nomor kamar (admin) → Check-in → Check-out
Status reservasi dan pelayanan tamu dikelola seluruhnya dari sisi admin.
Alur interaksi pengguna
Customer
1.	Buka beranda dan lihat informasi kamar.
2.	Pilih kamar dan lihat detailnya.
3.	Isi formulir pemesanan.
4.	Pilih metode pembayaran: tunai atau transfer bank.
Admin
1.	Masuk melalui halaman login.
2.	Periksa data reservasi di menu administrasi.
3.	Konfirmasi reservasi dan tentukan nomor kamar.
4.	Proses check-in dan check-out, lalu pantau pembayaran.
Kebutuhan fungsional utama
No	Kebutuhan	Penjelasan
1	Informasi kamar	Menampilkan pilihan, tipe, dan detail kamar.
2	Reservasi	Formulir pemesanan beserta pilihan metode pembayaran.
3	Login dan dashboard	Akses admin dan ringkasan operasional hotel.
4	Manajemen kamar	Mengelola data kamar dan tipe kamar.
5	Manajemen reservasi	Memeriksa, mengonfirmasi, serta mencatat check-in dan check-out.
6	Pembayaran dan laporan	Memantau transaksi dan informasi operasional.
Aturan bisnis
Aturan	Keterangan
Pemilihan kamar	Customer memilih tipe kamar, bukan nomor kamar.
Nomor kamar	Ditentukan admin sesuai ketersediaan.
Pembayaran	Tunai atau transfer bank.
Status	Reservasi dan pelayanan tamu dikelola admin.
6. Rancangan Layar: Sisi Customer
Seluruh alur customer dimulai dari beranda, lalu berlanjut ke pemilihan kamar dan reservasi.
Layar 1. Beranda. Informasi hotel dan akses ke pilihan kamar.
[Tempel screenshot beranda]
	Layar 2. Daftar kamar. Pilihan kamar beserta informasinya.
[Tempel screenshot daftar kamar]

Layar 3. Detail kamar. Informasi kamar sebelum memesan.
[Tempel screenshot detail kamar]
	Layar 4. Reservasi. Data pemesanan dan metode pembayaran.
[Tempel screenshot formulir reservasi]

Alasan pemilihan desain
•	Sisi customer dan admin dipisahkan agar tiap pengguna hanya berfokus pada tugasnya.
•	Customer cukup memilih tipe kamar, sehingga pemesanan lebih ringkas dan nomor kamar diatur admin.
7. Rancangan Layar: Sisi Admin dan Tampilan Mobile
Layar 5. Dashboard. Ringkasan kegiatan hotel.
[Tempel screenshot dashboard]
	Layar 6. Manajemen kamar. Data dan tipe  kamar.
[Tempel screenshot manajemen kamar]

Layar 7. Reservasi. Data dan status pemesanan.
[Tempel screenshot manajemen reservasi]
	Layar 8. Check-in/out. Pelayanan tamu.
[Tempel screenshot check-in dan check-out]

Layar 9. Pembayaran. Transaksi dan laporan.
[Tempel screenshot pembayaran]
	Tampilan mobile. Tampilan di layar HP.
[Tempel screenshot mobile; hapus jika belum responsif]

8. Implementasi dan Teknologi
Aspek	Keterangan
Frontend	HTML5, CSS3, dan JavaScript. [Framework, atau tulis "tanpa framework"]
Sumber data	JSON lokal sebagai data simulasi; perubahan disimpan di LocalStorage.
Sesi login	[Isi sesuai implementasi]
Hosting dan aksesibilitas	[Isi sesuai implementasi]
9. Hasil Uji
Skenario	Hasil yang diharapkan	Hasil aktual	Status
Beranda dan kamar	Informasi tampil	[Isi hasil]	[Lulus/Belum]
Login admin	Admin dapat masuk	[Isi hasil]	[Lulus/Belum]
Reservasi	Data pemesanan tersimpan	[Isi hasil]	[Lulus/Belum]
Kelola kamar	Tambah, edit, dan hapus berjalan	[Isi hasil]	[Lulus/Belum]
Kelola reservasi	Reservasi dapat diproses	[Isi hasil]	[Lulus/Belum]
Check-in/check-out	Status pelayanan dapat dikelola	[Isi hasil]	[Lulus/Belum]
Pembayaran	Informasi pembayaran dapat dikelola	[Isi hasil]	[Lulus/Belum]
Penyimpanan lokal	Data tetap ada setelah dimuat ulang	[Isi hasil]	[Lulus/Belum]
10. Kelayakan dan Pengembangan Lanjutan
Keterbatasan. Data tersimpan di browser perangkat yang sama dan tidak tersinkron ke perangkat lain. Versi ini ditujukan untuk demonstrasi fitur frontend.
Rencana pengembangan:
1.	Backend dan basis data agar data tersinkron antarperangkat.
2.	Autentikasi dan hak akses pengguna yang lebih lengkap.
3.	Integrasi pembayaran digital dan notifikasi status reservasi.
4.	Laporan operasional hotel yang lebih lengkap.
Penyimpanan lokal dapat menjadi titik awal pengembangan menuju API dan basis data tanpa mengubah tujuan utama alur customer maupun admin.
11. Tautan Karya
Butir	Tautan
Website (live)	https://awhotel.netlify.app

Repositori GitHub	[https://github.com/... repositori AWHotel]
Video demo	[https://... (maksimal 3 menit)]
Akun demo juri	Dikirim melalui formulir pengumpulan resmi.

