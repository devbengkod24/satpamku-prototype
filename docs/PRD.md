# PRD Satpamku

- Versi: 1.0 (2026-12-08)
- Status: disepakati lewat sesi tanya-jawab. PRD panel admin lama (v0.2) diabaikan.
- Acuan perilaku: prototipe HTML di repo ini (branch `main`).
- Istilah: [GLOSSARY.md](../GLOSSARY.md). Keputusan besar: [docs/adr/](adr/).
- Detail teknis: [spec/](spec/README.md) (8 spec per area) dan [api/openapi.yaml](api/openapi.yaml).
- Angka harga di dokumen ini masih contoh.

## 1. Ringkasan

Satpamku adalah layanan CCTV pintar berlangganan.

- **Pemilik** menghubungkan kamera RTSP miliknya.
- Pemilik memilih **Model AI** untuk tiap kamera dan membayar per model per kamera setiap bulan.
- Sistem memantau kamera 24 jam dan mengirim **Alarm** berisi klip ke aplikasi.
- Pemilik bisa membagikan kamera ke **Penerima**.
- Kamera berprivasi **Publik** tampil di peta untuk **Tamu** tanpa login, tanpa fitur AI.
- **Admin** mengoperasikan server, pengguna, harga, dan audit.

## 2. Masalah

- CCTV biasa hanya merekam. Pemilik toko atau rumah baru tahu ada kejadian setelah memutar ulang rekaman.
- Satpam manusia mahal dan tidak bisa mengawasi banyak layar terus-menerus.
- Produk CCTV pintar umumnya dijual dalam paket. Pemilik membayar fitur yang tidak dipakai.

## 3. Tujuan

1. Pemilik dapat mengaktifkan kamera sendiri dalam satu alur, dari isi RTSP sampai bayar, tanpa menunggu staf.
2. Pemilik hanya membayar Model AI yang dipilih di tiap kamera.
3. Alarm sampai ke HP dengan klip yang bisa diputar dan diunduh.
4. Pemilik mengatur sendiri siapa yang boleh melihat kamera: Penerima, Tamu, dan Admin.
5. Admin dapat menjaga kesehatan server GPU dan akun tanpa melanggar privasi kamera.
6. Setiap akses Admin ke kamera dan perubahan penting tercatat (kebutuhan UU PDP).

## 4. Pengguna

| Aktor | Siapa | Kanal |
|---|---|---|
| Pemilik | Perorangan, toko, atau perusahaan yang mendaftarkan dan membayar kamera | Aplikasi Flutter (alurnya mengacu ke portal user HTML) |
| Penerima | Akun terdaftar yang diberi akses kamera oleh Pemilik | Aplikasi Flutter |
| Tamu | Warga tanpa login | Halaman web peta CCTV publik |
| Admin | Staf internal Satpamku (satu peran) | Panel admin web |

## 5. Ruang lingkup MVP

**Masuk:**
- Akun: daftar, masuk (email dan kata sandi atau Google), verifikasi email, lupa kata sandi, profil.
- Tambah kamera 5 langkah: Kamera → Model → Ringkasan → Bayar → Selesai. Bisa beberapa kamera sekaligus.
- Daftar CCTV:
  - live view;
  - ubah RTSP, nama, privasi, dan model;
  - atur Zona Terlarang;
  - saklar Perilaku;
  - hapus kamera;
  - Permintaan Bantuan ke Admin.
- Riwayat & Alarm: filter, putar dan unduh klip, Umpan Balik.
- Berbagi: undang, terima atau tolak, cabut, keluar.
- Tagihan: Langganan, Tagihan Bulanan dan Prorata, pembayaran QRIS, VA, atau e-wallet.
- Halaman Tamu: peta CCTV Publik, cari, kategori, terdekat, live view tanpa AI.
- Panel Admin: Ringkasan, CCTV Terdaftar, Server, Pengguna, Manajemen Langganan, Audit Log.

**Di luar lingkup:**
- Review manual kamera oleh Admin ([ADR 0002](adr/0002-aktivasi-tanpa-review-admin.md)).
- Peran Admin bertingkat: Super Admin, Admin Operasional, Anotator.
- Validasi Alarm oleh Admin dan pengolahan dataset.
- Paket, kamera gratis, diskon, dan promo ([ADR 0001](adr/0001-harga-per-model-per-kamera.md)).
- Model Kebakaran: tampil "segera hadir", belum bisa dibeli.
- Tindak lanjut Laporan oleh Admin.
- Refund.
- Login dengan nomor HP atau OTP SMS.

## 6. Aturan bisnis

### 6.1 Katalog Model AI

Harga per kamera per bulan (contoh):

| Model AI | Keterangan | Harga | Tersedia |
|---|---|---|---|
| Zona Terlarang | Orang masuk poligon yang dilarang (ZoneGuard) | Rp 35.000 | Ya |
| Perilaku | Satu model dengan saklar Berlari, Berkeliaran, dan Kerumunan (BehaviorGuard) | Rp 40.000 | Ya |
| VadCLIP | Kejadian berbahaya: perkelahian, penyerangan, pencurian, vandalisme | Rp 85.000 | Ya |
| Tebak Pelaku | Re-ID (OSNet), menautkan orang antar-kamera | Rp 55.000 | Ya |
| Kebakaran | Api dan asap | Rp 45.000 | Belum (segera hadir) |

- Setiap kamera wajib punya minimal 1 Model AI.
- Harga hanya diubah Admin. Perubahan berlaku mulai Tagihan berikutnya, dan Tagihan yang sudah terbit tidak berubah. Setiap perubahan dicatat di audit.

### 6.2 Langganan dan Tagihan

- Satu akun punya satu **Tanggal Tagihan**, yaitu tanggal aktivasi pertama.
  - Kalau tanggal itu tidak ada di suatu bulan (mis. 31), Tagihan jatuh di hari terakhir bulan itu.
- **Tagihan Bulanan** terbit di Tanggal Tagihan dan jatuh tempo 9 hari kemudian (contoh: terbit 1 Des, jatuh tempo 10 Des). Tagihan dari checkout tambah kamera dibayar saat itu juga.
- **Pemilik baru:** Tagihan pertama dibayar penuh 1 bulan.
- **Tambah kamera atau model di tengah periode:** ditagih Prorata saat itu juga.
  - `Prorata = harga bulanan × sisa hari (termasuk hari ini) ÷ jumlah hari periode`
  - Contoh: Rp 160.000 × 17/31 = Rp 87.742.
- **Mepet Tanggal Tagihan** (≤ 7 hari sebelum Tanggal Tagihan): Prorata ditambah biaya periode berikutnya, dibayar di muka dalam satu Tagihan. Item itu tidak ditagih lagi di Tagihan Bulanan berikutnya.
- **Mulai periode berikutnya,** semua kamera ikut satu Tagihan Bulanan.
- **Turun langganan** (hapus model atau kamera): berlaku mulai periode berikutnya, tanpa refund. Sampai akhir periode, model tetap berjalan.
- **Metode bayar:** QRIS (berlaku 15 menit), Virtual Account (BCA, BNI, BRI, Mandiri), e-wallet (GoPay, OVO, DANA, ShopeePay).

### 6.3 Telat bayar

| Waktu | Yang terjadi |
|---|---|
| H-3 | Pengingat (push dan email) |
| H | Jatuh tempo |
| H+1 sampai H+3 | Masa Tenggang, kamera tetap jalan |
| H+4 | Semua kamera **Dijeda** (AI dan live view berhenti) |
| H+14 | Akun **Suspend** |

- Setelah Tagihan lunas, kamera dan akun aktif kembali.
- Admin juga bisa Suspend manual dengan alasan wajib: Tagihan belum dibayar, Pelanggaran ketentuan, Permintaan pemilik, atau Lainnya.

### 6.4 Aktivasi kamera

1. Email Pemilik harus sudah terverifikasi.
2. Cek koneksi RTSP otomatis harus lolos (resolusi dan FPS terbaca). Kalau gagal, Pemilik tidak bisa lanjut ke pembayaran.
3. Setelah Tagihan dibayar, kamera **aktif** dalam beberapa menit. Sistem memilih server GPU secara otomatis ([ADR 0004](adr/0004-satu-kamera-satu-worker-gpu.md)).

Tidak ada review manual Admin.

### 6.5 Privasi dan akses

| Siapa | Publik | Terbatas | Privat |
|---|---|---|---|
| Pemilik | ✓ | ✓ | ✓ |
| Penerima | ✓ | ✓ | ✓ |
| Admin | ✓ | ✓ | Hanya lewat Permintaan Bantuan |
| Tamu | ✓ (tanpa AI, resolusi rendah) | – | – |

- Privasi dipilih Pemilik saat tambah kamera dan saat edit kamera. Bawaannya **Privat**.
- **Permintaan Bantuan** ([ADR 0003](adr/0003-akses-admin-ke-kamera-privat.md)):
  - Pemilik memilih jenisnya, *Live view* atau *Atur zona*, plus catatan opsional.
  - Permintaan selesai setelah Admin melakukannya sekali, dan tercatat di audit.
  - Pemilik bisa membatalkan permintaan selama belum dipakai.
- Pada kamera Publik dan Terbatas, Admin tetap tidak boleh mengubah zona tanpa Permintaan Bantuan. Live view saja yang bebas.

### 6.6 Berbagi

- Penerima harus sudah punya akun. Undangan dikirim lewat email akun.
- Satu Undangan bisa berisi beberapa kamera.
- Maksimal **5 Penerima per kamera**. Undangan yang ditolak atau dibatalkan mengembalikan kuota.
- Hak Penerima hanya satu jenis: **live view, Alarm, dan riwayat**.
  - Tidak bisa mengubah pengaturan, tidak membayar, dan tidak memberi Umpan Balik.
- Pemilik bisa mencabut akses. Penerima bisa keluar sendiri.
- Kamera yang dihapus otomatis mencabut semua Berbagi-nya.

### 6.7 Alarm dan Umpan Balik

- Alarm berisi: waktu, kamera, Model AI, kategori, klip ±20 detik (.mp4), dan crop pelaku bila memakai Tebak Pelaku.
- Alarm dikirim lewat push ke Pemilik dan Penerima.
- Hanya Pemilik yang bisa memberi Umpan Balik "Benar" atau "Alarm Palsu", plus catatan opsional. Umpan Balik bersifat final.
  - **Alarm Palsu** otomatis muncul sebagai **Laporan** di panel Admin. Laporan hanya informasi, tanpa tindak lanjut.
  - **Benar** disimpan untuk perbaikan model nanti dan tidak tampil di Admin.

### 6.8 Tamu

- Peta semua kamera Publik dengan kategori, pencarian, dan "CCTV terdekat" (lokasi perangkat).
- Live view hanya dibuka saat diklik. Kualitasnya rendah, tanpa AI, dan tanpa Alarm.

### 6.9 Admin

- **Ringkasan:** jumlah kamera terdaftar, Alarm 24 jam, Laporan masuk, beban GPU per server (1 jam, 24 jam, 7 hari), dan "Perlu perhatian" berisi Laporan.
- **CCTV Terdaftar:** per Pemilik, tampil kamera, privasi, Model AI terpasang, status koneksi, live view (sesuai 6.5), dan atur zona (hanya dengan Permintaan Bantuan).
- **Server:**
  - utilisasi, VRAM, suhu, kamera/kapasitas, dan latensi;
  - Tambah Device (GPU TensorRT atau CPU OpenVINO);
  - Drain, yang memindahkan kamera secara otomatis.
- **Pengguna:** daftar akun, Suspend (alasan wajib, dengan konfirmasi ulang), dan Aktifkan.
- **Manajemen Langganan:** harga per Model AI, riwayat harga, dan simulasi tagihan.
- **Audit Log:** waktu, pelaku, aksi, objek, keterangan. Tidak bisa diedit atau dihapus.

## 7. Ukuran keberhasilan

| Ukuran | Target awal |
|---|---|
| Waktu dari "Tambah kamera" sampai kamera aktif | < 10 menit |
| Alarm sampai ke HP setelah kejadian | < 10 detik (p95) |
| Rasio Alarm Palsu (Laporan ÷ Alarm berumpan balik) | turun tiap rilis model |
| Kamera aktif yang Dijeda karena telat bayar | < 5% per bulan |
| Akses Admin ke kamera Privat tanpa Permintaan Bantuan | 0 |

## 8. Keputusan terbuka

| # | Hal | Usulan sementara |
|---|---|---|
| 1 | Harga riil per Model AI | Pakai harga contoh di 6.1 |
| 2 | Payment gateway | Midtrans atau Xendit. Kontrak API dibuat netral. |
| 3 | Masa simpan klip (setelah paket dihapus) | 7 hari untuk semua |
| 4 | Arti tipe akun (Perorangan, Toko, Perusahaan) | Hanya label, tidak memengaruhi harga atau hak |
| 5 | Batas penonton live view Tamu dan durasi per sesi | Perlu angka dari uji beban |
| 6 | Kapasitas kamera per GPU | Perlu benchmark |
| 7 | Framework API (Express atau alternatif) | Express |
| 8 | Panjang minimal kata sandi | Kontrak API memakai 8 (prototipe masih 6) |
