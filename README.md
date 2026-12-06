# Velora — Coffee House Management System

**Velora** adalah aplikasi manajemen operasional kafe yang menggabungkan aplikasi desktop dan dashboard web untuk membantu mengelola menu, persediaan, transaksi kasir, pesanan, aktivitas staf, dan pemantauan owner.

> *A little pause in your day.*

Repository ini berfungsi sebagai **showcase dan dokumentasi aplikasi**. File distribusi aplikasi dapat ditempatkan pada halaman **GitHub Releases**.

## Daftar isi

- [Gambaran umum](#gambaran-umum)
- [Fitur utama](#fitur-utama)
- [Alur penggunaan](#alur-penggunaan)
- [Dokumentasi tampilan](#dokumentasi-tampilan)
- [Catatan penggunaan](#catatan-penggunaan)
- [Unduh aplikasi](#unduh-aplikasi)

## Gambaran umum

Velora memiliki tiga area penggunaan yang terlihat pada dokumentasi ini:

1. **Aplikasi desktop** — untuk pengelolaan menu dan stok, transaksi kasir, riwayat pembayaran, antrean, serta laporan owner.
2. **Owner Command Center (web)** — untuk memantau ringkasan bisnis, grafik penjualan, aktivitas staf, dan pengaturan QR meja.
3. **Staff Workspace (web)** — untuk menerima dan memperbarui proses pesanan pelanggan.

## Fitur utama

| Area | Fitur |
|---|---|
| Autentikasi desktop | Login menggunakan username dan password serta pengaturan koneksi database |
| Menu & stok | Menambah, mengubah, menghapus, mencari menu, dan melihat jumlah stok |
| Kasir | Memilih menu, mengatur jumlah pesanan, melihat keranjang, dan menyimpan pesanan |
| Riwayat pesanan | Melihat transaksi, membuka detail, memproses pembayaran, dan mencetak ulang struk |
| Antrean desktop dan owner | Memantau proses pesanan, melihat antrean aktif, dan membuka riwayat pesanan |
| Pengelolaan stok owner | Menambah stok disertai alasan dan riwayat penambahan |
| Laporan owner | Memilih rentang tanggal, melihat ringkasan omzet, memantau tagihan belum dibayar, dan mengekspor CSV |
| Owner Command Center | Melihat ringkasan operasional, grafik penjualan, status staf, dan pengaturan kafe |
| QR meja | Membuat QR pemesanan untuk meja pelanggan dan membuka tautan pemesanan |
| Staff Workspace | Memantau pesanan baru dan memperbarui proses pesanan |

## Alur penggunaan

Urutan berikut disusun berdasarkan fungsi dan status yang terlihat pada antarmuka Velora.

### 1. Membuka aplikasi dan login

Jalankan aplikasi desktop Velora. Masuk menggunakan akun yang telah disiapkan. Jika koneksi database belum tersedia, gunakan menu **Pengaturan koneksi database** sebelum melanjutkan.

![Halaman login desktop Velora](screenshots/Screenshots(152).png)

### 2. Menyiapkan menu dan stok awal

Pada halaman **Menu & stok**, pengguna yang memiliki akses dapat mengelola katalog menu. Form yang tersedia memuat kode, nama menu, kategori, harga, dan stok porsi. Daftar menu dapat dicari dan dipilih untuk diedit.

![Halaman menu dan stok](screenshots/Screenshots(156).png)

Untuk penambahan persediaan, gunakan halaman **Stok owner**. Masukkan jumlah tambahan dan alasan penambahan. Sistem menampilkan jumlah stok setiap menu serta riwayat penambahan stok. Pada tampilan aplikasi, stok sebanyak **5 porsi atau kurang** diberi penanda khusus.

![Penambahan stok oleh owner](screenshots/06-restok-owner.png)

### 3. Menyiapkan QR meja dan pengaturan pembayaran

Buka **Owner Command Center → Pengaturan**. Pada bagian **Kelola QR meja**, masukkan label meja lalu buat QR pemesanan. Setiap QR meja memiliki tautan pelanggan yang dapat dibuka untuk mengakses halaman pemesanan.

QR meja digunakan untuk pemesanan dan **berbeda dari QRIS pembayaran**.

![Pengaturan QR meja dan QRIS](screenshots/10-pengaturan-qr-meja.png)

**Catatan QRIS:** screenshot aplikasi menunjukkan **MODE DEMO**. Mode ini tidak menerima transfer sungguhan. Untuk operasional nyata, gunakan QRIS merchant resmi dan alamat web dengan HTTPS. Verifikasi pembayaran tetap perlu dilakukan dengan mencocokkan transaksi pada aplikasi merchant resmi.

### 4. Menerima pesanan pelanggan melalui web

Setelah QR meja disiapkan, pelanggan dapat membuka tautan pada QR untuk masuk ke halaman pemesanan. Pesanan yang masuk melalui web dapat dipantau dari area pesanan web dan workspace staf.

### 5. Memproses pesanan melalui Staff Workspace

Staf masuk ke **Staff Workspace** untuk memantau pesanan baru dan pesanan yang sedang diproses. Tampilan workspace menunjukkan ringkasan jumlah pesanan dan pembaruan otomatis setiap 10 detik.

![Dashboard staf](screenshots/11-workspace-staf.png)

Pada halaman proses pesanan, staf dapat membuka kartu pesanan dan memulai proses pembuatan melalui tombol **Mulai dibuat**.

Alur status pesanan yang ditampilkan di aplikasi adalah:

**Menunggu → Sedang dibuat → Siap diambil → Selesai**

![Proses pesanan oleh staf](screenshots/12-proses-pesanan-staf.png)

### 6. Memantau antrean pesanan pada aplikasi desktop

Halaman **Antrean** pada aplikasi desktop menampilkan nomor pesanan, pelanggan atau meja, jenis layanan, status proses, status pembayaran, dan catatan. Dari halaman ini pengguna dapat membuka detail atau mengubah proses pesanan, serta membuka layar pelanggan.

![Antrean pesanan desktop](screenshots/13-antrean-pesanan-desktop.png)

### 7. Melayani transaksi langsung melalui Kasir

Untuk pesanan yang dilayani langsung di kasir, buka halaman **Kasir** pada aplikasi desktop. Pilih menu, atur jumlah, tambahkan ke keranjang, lalu simpan pesanan. Tampilan kasir menyediakan estimasi total dan opsi **Simpan pesanan · belum dibayar**.

![Halaman kasir desktop](screenshots/03-kasir.png)

### 8. Memantau antrean owner dan riwayat pesanan

Halaman **Antrean owner** menampilkan pesanan aktif beserta waktu, meja atau pelanggan, menu, jumlah porsi, total, status pembayaran, dan proses pesanan. Tersedia pemisahan antara antrean aktif dan riwayat pesanan.

![Antrean owner desktop](screenshots/05-antrean-owner-desktop.png)

Halaman **Riwayat pesanan** digunakan untuk meninjau transaksi yang tersimpan. Dari halaman ini, pengguna dapat membuka detail pesanan, melanjutkan proses pembayaran, atau mencetak ulang struk.

![Riwayat pesanan desktop](screenshots/04-riwayat-pesanan.png)

**Perhatian:** status pembayaran **Lunas** berbeda dari status proses **Selesai**. Keterangan pada aplikasi menyatakan pembayaran harus lunas sebelum pesanan ditandai selesai.

### 9. Memantau operasional dan laporan owner

Owner dapat menggunakan **Owner Command Center** untuk melihat ringkasan operasional bisnis.

![Owner Command Center](screenshots/08-owner-command-center.png)

Bagian analitik menampilkan grafik penjualan dan status aktivitas staf. Status online staf pada tampilan ini dihitung dari aktivitas website staf dalam 90 detik terakhir; penggunaan aplikasi desktop tidak terdeteksi oleh pemantau web tersebut.

![Grafik penjualan dan status staf](screenshots/09-analitik-penjualan-dan-staf.png)

Pada aplikasi desktop, halaman **Laporan owner** menyediakan filter tanggal, tombol tampilkan, ringkasan omzet penjualan, informasi pesanan belum dibayar, grafik penjualan, dan ekspor CSV.

![Laporan owner desktop](screenshots/07-laporan-owner.png)

## Dokumentasi tampilan

Berikut daftar screenshot yang disertakan dalam folder `screenshots/`:

| No. | File | Keterangan |
|---:|---|---|
| 1 | `01-login-desktop.png` | Login aplikasi desktop |
| 2 | `02-menu-dan-stok.png` | Pengelolaan katalog menu dan stok |
| 3 | `03-kasir.png` | Transaksi melalui kasir |
| 4 | `04-riwayat-pesanan.png` | Riwayat transaksi dan pembayaran |
| 5 | `05-antrean-owner-desktop.png` | Antrean aktif dan riwayat untuk owner |
| 6 | `06-restok-owner.png` | Penambahan stok dan catatan stok |
| 7 | `07-laporan-owner.png` | Laporan penjualan dan ekspor CSV |
| 8 | `08-owner-command-center.png` | Dashboard owner berbasis web |
| 9 | `09-analitik-penjualan-dan-staf.png` | Grafik penjualan dan pemantauan staf |
| 10 | `10-pengaturan-qr-meja.png` | Pengaturan QR meja dan status QRIS demo |
| 11 | `11-workspace-staf.png` | Dashboard staf |
| 12 | `12-proses-pesanan-staf.png` | Proses pembuatan pesanan |
| 13 | `13-antrean-pesanan-desktop.png` | Antrean pesanan pada aplikasi desktop |

## Catatan penggunaan

- Pastikan koneksi database telah dikonfigurasi sebelum menggunakan fitur yang memerlukan data.
- QR meja dan QRIS pembayaran memiliki fungsi yang berbeda.
- QRIS pada dokumentasi ini masih dalam **mode demo**, bukan bukti penerimaan pembayaran nyata.
- Untuk publikasi, jangan sertakan password, kredensial database, file konfigurasi rahasia, token QR, atau data pelanggan.
- Screenshot pengaturan QR pada dokumentasi ini telah disamarkan pada bagian QR dan tautan lokal agar informasi jaringan dan token tidak ikut dipublikasikan.
- Dokumentasi ini menjelaskan fitur yang terlihat pada screenshot. Detail instalasi, versi, dan spesifikasi teknis dapat ditambahkan sesuai build aplikasi yang dirilis.

## Unduh aplikasi

File aplikasi untuk pengguna dapat dibagikan melalui halaman **Releases** repository GitHub. Unggah paket distribusi yang sudah diperiksa ke bagian *Assets* pada release terkait.

Ganti tautan berikut setelah repository dibuat:

**[Unduh Velora — GitHub Releases](https://github.com/USERNAME/REPOSITORY/releases/latest)**

---

<p align="center">
  <strong>Velora Coffee House</strong><br>
  <em>A little pause in your day.</em>
</p>
