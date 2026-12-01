# PRODUCT REQUIREMENTS DOCUMENT (PRD)
**Nama Produk:** (Draft) RestoFlow / SmartTable POS & Live Floor Plan  
**Versi:** 1.0 (Final MVP)  
**Target Pengguna:** Restoran & Kafe *Dine-in* (Kapasitas hingga ±30 Meja) dengan opsi reservasi  
**Arsitektur Utama:** Web-based SPA/PWA (Frontend) + Rust Backend API (Axum/Actix) + PostgreSQL  

---

## 1. Tujuan Produk & Ruang Lingkup (Scope)

### 1.1 Tujuan Utama
1. Mempercepat alur pemesanan pelanggan melalui *self-order* QR Code di meja maupun input manual oleh kasir (*walk-in*).
2. Memberikan visibilitas ketersediaan meja secara *real-time* kepada calon pengunjung dari luar restoran melalui halaman publik khusus per restoran.
3. Menyediakan pencatatan transaksi dan rekapitulasi keuangan harian yang akurat bagi pemilik restoran dengan sistem pembayaran langsung (tanpa *open bill* pasca-makan).

### 1.2 Batasan MVP (Out of Scope v1.0 — Ditunda ke v1.5+)
* Manajemen stok bahan baku dan resep (*inventory/BOM*).
* Layar khusus dapur (*Kitchen Display System*) terpisah (di v1.0 dipantau melalui dashboard kasir/cetak struk).
* Pemisahan tagihan (*split bill*), penggabungan meja (*merge table*), dan sistem *open bill* (makan dulu baru bayar).
* Manajemen buka/tutup kasir (*cash drawer shift*) yang kompleks dan integrasi kurir pihak ketiga.

---

## 2. Peran Pengguna (User Roles)
1. **Pelanggan Dine-In:** Pengunjung di meja restoran yang memindai QR Code.
2. **Calon Pengunjung (Publik):** Pengguna dari luar restoran yang membuka halaman profil/denah restoran untuk melihat kursi kosong atau mengajukan reservasi.
3. **Kasir / Staf Operasional:** Staf yang memproses pesanan masuk (QR maupun manual), menerima pembayaran, mengelola reservasi, dan mengatur status meja.
4. **Owner / Admin Restoran:** Pemilik atau manajer yang mengatur tata letak denah meja, daftar menu, ketentuan reservasi, serta memantau laporan keuangan.

---

## 3. Spesifikasi Fitur & Kebutuhan Fungsional

### Modul A: Manajemen Denah Meja Interaktif (Custom Floor Plan)
* **FR-A1 (Canvas Denah Restoran - Admin):** Admin memiliki area kanvas kotak kosong dan dapat menambahkan objek meja (berbentuk kotak) berisi informasi **Nomor Meja** dan **Kapasitas Kursi**.
* **FR-A2 (Drag-and-Drop & Anti-Tabrakan):** Admin dapat menggeser posisi kotak meja sesuai tata letak fisik restoran. Sistem menerapkan *grid-snapping* atau deteksi batas (*collision detection*) agar kotak meja tidak saling bertumpuk dan tetap rapi.
* **FR-A3 (Status Meja Real-Time):** Setiap meja memiliki 3 status warna yang sinkron secara *real-time* (via WebSockets/SSE):
  * **Hijau (Tersedia/Kosong)**
  * **Merah (Terisi)**
  * **Kuning (Dipesan/Reservasi Disetujui)**
* **FR-A4 (Mekanisme Pengosongan Meja Hibrida):**
  * **Akses Cepat Pelayan:** Staf yang sudah *login* dapat memindai QR Code di meja menggunakan HP mereka untuk langsung memunculkan tombol **"Kosongkan Meja"** setelah tamu selesai makan dan meja dibersihkan.
  * **Peringatan Durasi (Idle Alert):** Jika meja berstatus *Terisi* melebihi batas waktu wajar (misal > 90 menit sejak transaksi terakhir), layar kasir menampilkan indikator visual sebagai pengingat agar staf memeriksa meja tersebut.

### Modul B: Pemesanan Mandiri Pelanggan (QR Self-Order)
* **FR-B1 (QR Code Statis per Meja):** Setiap meja memiliki URL unik (misal: `://domain.com{slug-resto}/table/{id-meja}`). Pelanggan memilih menu, melihat status ketersediaan (Tersedia/Habis), dan menambah catatan per item.
* **FR-B2 (Pemicu Status Meja Terisi):** Begitu pelanggan QR selesai memilih menu dan masuk ke tahap konfirmasi/pembayaran, status meja otomatis berubah menjadi **Terisi (Merah)**.
* **FR-B3 (Alur Pembayaran QR Self-Order — Tanpa Makan Dulu Bayar Nanti):**
  1. **QRIS (Bayar Langsung via HP):** Sistem menghasilkan QRIS dinamis (via *Payment Gateway*). Setelah *webhook* pembayaran sukses diterima, status pembayaran menjadi `PAID` dan status pesanan menjadi `PROCESSING` (masuk dapur).
  2. **Tunai / Cash (Bayar Saat Pengambilan Makanan):** Pesanan langsung dibuat dengan status pembayaran `UNPAID` dan status pesanan `PROCESSING` agar dapur segera memprosesnya. Begitu makanan selesai dibuat dan diserahkan kepada pembeli di konter/kasir, pembeli **wajib langsung membayar tagihan saat itu juga** (kasir mengubah status menjadi `PAID` sebelum makanan diserahkan/dikonsumsi).
* **FR-B4 (Bukti & Referensi Transaksi):** Layar HP pelanggan menampilkan ringkasan pesanan, **Nomor Referensi Transaksi**, serta status pembayaran (`LUNAS` / `BAYAR DI KASIR SAAT AMBIL PESANAN`).
* **FR-B5 (Pesanan Tambahan):** Pelanggan yang ingin menambah pesanan memindai ulang QR meja yang sama untuk membuat transaksi baru dengan nomor referensi baru (mengikuti alur pembayaran yang sama).

### Modul C: Halaman Publik & Reservasi Meja
* **FR-C1 (Halaman Khusus Restoran):** Setiap restoran memiliki halaman publik dengan URL khusus yang menampilkan informasi restoran dan **Live Floor Plan** (*read-only* posisi meja, jumlah kursi, dan warna status saat itu).
* **FR-C2 (Pengajuan Reservasi):** Calon pengunjung mengklik meja berstatus **Hijau (Kosong)** untuk mengisi formulir reservasi (Nama, No. WhatsApp, Jumlah Orang, Jam Kedatangan, dan catatan tambahan).
* **FR-C3 (Ketentuan Dinamis Restoran):** Restoran dapat mengatur aturan reservasi di halaman pengaturan (wajib DP/tidak, nominal DP, dan batas maksimal masa tunggu keterlambatan).
* **FR-C4 (Persetujuan Kasir):** Pengajuan reservasi masuk sebagai status `PENDING`. Halaman web Kasir memunculkan **notifikasi (visual & suara)** serta menyediakan **Halaman Khusus Daftar Reservasi** agar staf dapat menekan tombol **Terima** (status meja berubah menjadi Kuning) atau **Tolak**.

### Modul D: Operasional Kasir, Menu & Keuangan Dasar (Internal Restoran)
* **FR-D1 (Antarmuka Kasir Manual / Walk-in POS):** Kasir memiliki halaman khusus **"Buat Pesanan Baru (POS)"** untuk melayani tamu yang memesan langsung di kasir atau memanggil pelayan tanpa memindai QR Code:
  * **Jenis Layanan & Meja:** Kasir memilih tipe layanan (**Dine-In** atau **Take-Away**). Untuk *Dine-In*, kasir memilih nomor meja (bisa memilih meja Hijau untuk tamu baru, atau meja Merah jika tamu menambah pesanan). Kasir juga dapat mengisi *Nama Pelanggan* (opsional).
  * **Katalog & Keranjang Cepat:** Tampilan grid menu dengan pencarian cepat (*search bar*), filter kategori, pengaturan *quantity*, catatan per item, dan diskon manual (jika diizinkan restoran).
  * **Pembayaran Langsung di Kasir:** Karena tidak ada sistem *open bill* pasca-makan, pesanan yang diinput manual oleh kasir **langsung dibayar di tempat** menggunakan **Tunai** (sistem otomatis menghitung uang kembalian dari nominal uang diterima) atau **QRIS**, sehingga status langsung tercatat `PAID` dan masuk dapur (`PROCESSING`).
  * **Sinkronisasi & Label Sumber:** Menyimpan pesanan *Dine-In* otomatis mengubah meja kosong menjadi **Terisi (Merah)**. Pesanan masuk ke antrean dengan penanda sumber **`[POS Kasir]`** untuk membedakannya dengan **`[QR Meja]`**.
* **FR-D2 (Dashboard Pesanan Masuk):** Halaman web kasir menampilkan daftar seluruh pesanan aktif *real-time* (gabungan `[QR Meja]` dan `[POS Kasir]`) lengkap dengan nomor meja, nomor referensi, daftar item, status masak (`PROCESSING` / `COMPLETED`), dan status bayar (`PAID` / `UNPAID`).
* **FR-D3 (CRUD Menu & Ketersediaan):** Admin/kasir dapat menambah, mengubah, dan menghapus menu, serta mengubah status menu menjadi "Habis" secara instan.
* **FR-D4 (Rekapitulasi Keuangan Harian - Daily Finance Report):** Halaman laporan keuangan dasar untuk memantau arus kas restoran, meliputi:
  * **Ringkasan Omzet Harian & Rentang Tanggal:** Total pendapatan kotor (*gross sales*), potongan diskon, pajak/biaya layanan (*service/PB1* opsional), dan pendapatan bersih (*net sales*).
  * **Pemisahan Metode Pembayaran:** Total pemasukan **Tunai (Cash)** vs **Non-Tunai (QRIS)** secara terpisah untuk memudahkan kasir mencocokkan uang fisik di laci kasir saat tutup toko.
  * **Rekap Status Tagihan:** Pemantauan total nilai transaksi `PAID` dibandingkan transaksi `UNPAID` (pesanan tunai via QR yang sedang dimasak/menunggu diambil) maupun transaksi batal (`CANCELLED`).
  * **Laporan Menu Terlaris (Top Selling Items):** Daftar menu dengan kuantitas terjual terbanyak dan kontribusi omzet terbesar.
  * **Ekspor Laporan:** Tombol unduh data transaksi ke format **CSV/Excel**.

---

## 4. Aturan Logika Sistem & Edge Cases (Panduan Backend Rust)
1. **Perlindungan Pesanan Tunai Fiktif (QR Order):** Membatasi maksimal pesanan aktif berstatus `UNPAID` per meja (misal maksimal 2 transaksi aktif per meja) untuk mencegah penyalahgunaan pada fitur bayar tunai saat makanan jadi.
2. **Concurrency Control:** Menggunakan *row-level locking* (`SELECT ... FOR UPDATE`) di PostgreSQL saat pengajuan reservasi atau pemilihan meja oleh kasir agar tidak terjadi pemesanan ganda pada meja yang sama di detik yang sama.
3. **Pembatalan Transaksi (Void Order):** Kasir dapat membatalkan pesanan berstatus `UNPAID` (misal jika tamu batal mengambil/membayar pesanan saat makanan jadi) dengan wajib mengisi alasan pembatalan, sehingga transaksi tercatat sebagai `CANCELLED` dan tidak masuk ke hitungan omzet keuangan.

---

## 5. Kebutuhan Non-Fungsional (Teknis)
* **Performa Real-Time:** Perubahan status meja (Hijau/Merah/Kuning), pesanan baru, dan notifikasi reservasi terkirim ke layar kasir dan halaman publik dalam waktu **< 1 detik** via **WebSockets / SSE** di Rust (Axum).
* **Presisi Keuangan:** Seluruh perhitungan harga, uang kembalian, pajak, dan total laporan keuangan wajib menggunakan tipe data `NUMERIC(12,2)` di PostgreSQL dan crate `rust_decimal` di Rust (dilarang menggunakan `f32`/`f64`).
