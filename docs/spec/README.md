# Spec Satpamku MVP

- Versi: 1.0 (2026-12-08)
- Disusun dengan skill `to-spec` dari sesi tanya-jawab (`grill-with-docs`), lalu dipecah per area.
- Istilah mengikuti [GLOSSARY.md](../../GLOSSARY.md). Aturan bisnis ada di [PRD.md](../PRD.md). Kontrak HTTP ada di [openapi.yaml](../api/openapi.yaml). Keputusan besar ada di [adr/](../adr/).
- Prototipe HTML di repo ini sudah disamakan dengan spec ini (2026-12-08).

## Daftar spec

| Spec | Isi | Aktor |
|---|---|---|
| [01 Akun](01-akun.md) | Daftar, masuk, verifikasi email, reset kata sandi, profil | Pemilik |
| [02 Tambah Kamera](02-tambah-kamera.md) | Alur 5 langkah: kamera → model → ringkasan → bayar → aktif | Pemilik |
| [03 Daftar CCTV](03-daftar-cctv.md) | Live view, edit kamera, Privasi, Zona Terlarang, saklar Perilaku, Permintaan Bantuan | Pemilik, Penerima |
| [04 Alarm & Riwayat](04-alarm-riwayat.md) | Push Alarm, riwayat, klip, Umpan Balik, Laporan | Pemilik, Penerima |
| [05 Berbagi](05-berbagi.md) | Undangan, kuota, cabut, keluar | Pemilik, Penerima |
| [06 Tagihan](06-tagihan.md) | Langganan, Tagihan, Prorata, pembayaran, telat bayar | Pemilik |
| [07 Tamu](07-tamu.md) | Peta CCTV Publik tanpa login | Tamu |
| [08 Admin](08-admin.md) | Ringkasan, CCTV Terdaftar, Server, Pengguna, harga, Audit Log | Admin |

## Masalah (ringkas)

- CCTV biasa hanya merekam. Pemilik baru tahu ada kejadian setelah memutar ulang rekaman.
- Produk CCTV pintar dijual dalam paket, jadi Pemilik membayar fitur yang tidak dipakai.
- Pemilik khawatir staf penyedia layanan bisa mengintip kameranya kapan saja.

## Keputusan bersama

Bagian ini berlaku untuk semua spec di folder ini.

### Modul

| Modul | Tanggung jawab | Spec utama |
|---|---|---|
| Auth & Akun | Daftar, masuk (email/Google), token, verifikasi email, reset kata sandi, profil | 01 |
| Katalog | Model AI, harga berlaku, riwayat harga | 02, 08 |
| Kamera | CRUD kamera, kredensial terenkripsi, tes koneksi, Privasi, Zona Terlarang, saklar Perilaku, Permintaan Bantuan | 02, 03 |
| Billing | Pesanan, hitung Prorata, Tagihan, pembayaran, webhook gateway, telat bayar | 02, 06 |
| Berbagi | Undangan, kuota 5 per kamera, cabut, keluar | 05 |
| Alarm | Konsumsi event worker, simpan, push FCM, klip (presigned URL), Umpan Balik, Laporan | 04 |
| Publik | Daftar kamera Publik, URL live resolusi rendah | 07 |
| Admin | Ringkasan, kamera, server, pengguna, harga | 08 |
| Audit | Tulis-saja; dipanggil modul lain | 08 |
| Scheduler & Worker (Python) | Penempatan kamera ke worker, lease/heartbeat, inference, rekam klip | 03, 08 |

### Arsitektur

- Frontend: Vite + React + TS untuk admin dan Tamu; Flutter untuk aplikasi Pemilik/Penerima.
- Backend: Node/TS (Express) + PostgreSQL + MinIO.
- Model: NATS JetStream di antara Node dan Python; worker GPU memakai NVDEC + TensorRT; video lewat MediaMTX.
- Video tidak lewat API:
  - live view memakai URL bertoken pendek ke MediaMTX (WebRTC untuk Pemilik, Penerima, dan Admin; HLS resolusi rendah untuk Tamu);
  - klip memakai presigned URL MinIO.
- Penempatan kamera ke worker otomatis ([ADR 0004](../adr/0004-satu-kamera-satu-worker-gpu.md)). Server tidak pernah ditampilkan per kamera.

### Skema data inti

Bentuk konseptual, bukan DDL. Tiap spec menyebut tabel yang dipakainya.

- `akun` (id, nama, email unik, email_terverifikasi, tipe_akun, nama_tempat, google_terhubung, peran: pemilik|admin, status, tanggal_tagihan)
- `kamera` (id, pemilik_id, nama, lokasi, lat/lng opsional, kategori_publik opsional, rtsp_url_terenkripsi, kredensial_terenkripsi, privasi, state, koneksi, resolusi, fps, zona_poligon)
- `kamera_model` (kamera_id, model_kode, aktif_sejak, berakhir_pada nullable, opsi JSON untuk saklar Perilaku)
- `model_ai` (kode, nama, tersedia, harga_berlaku) + `riwayat_harga`
- `tagihan` (id, pemilik_id, jenis: bulanan|prorata, periode_mulai, periode_akhir, total, state, jatuh_tempo) + `tagihan_item` (kamera_id, model_kode, harga, hari, jumlah)
- `pembayaran` (tagihan_id, metode, ref_gateway, kedaluwarsa, state)
- `berbagi` (id, kamera_id, pemilik_id, penerima_id, state)
- `permintaan_bantuan` (id, kamera_id, jenis: live|zona, catatan, state, dipakai_oleh, dipakai_pada)
- `alarm` (id, kamera_id, model_kode, kategori, waktu, klip_key, crop_key, track_id) + `umpan_balik` (alarm_id unik, putusan: benar|palsu, catatan)
- `server` (id, nama, jenis: gpu|cpu, runtime, kapasitas, state: aktif|drain)
- `audit_log` (waktu, pelaku_id, peran, aksi, objek, keterangan), hanya bisa ditambah

### Kontrak antar-proses (NATS)

- `kamera.aktif` / `kamera.dijeda` / `kamera.dihapus`: API → Scheduler, yang menempatkan atau melepas kamera.
- `kamera.config`: API → worker. Isinya Model AI aktif, saklar Perilaku, poligon zona, dan ambang.
- `worker.heartbeat`: worker → Scheduler dan API. Isinya koneksi, FPS, reconnect, frame terakhir, util GPU, VRAM, dan suhu.
- `alarm.baru`: worker → layanan Alarm. Isinya kamera_id, model, kategori, waktu, klip_key, crop_key, dan track_id.

### Konvensi API

- REST JSON dengan prefix `/api/v1` dan bearer token (JWT akses + refresh, klaim `role` = pemilik | admin).
- Galat memakai satu bentuk `{ "error": { "code", "message" } }`.
- Kode galat bersama: `EMAIL_NOT_VERIFIED`, `CONNECTION_TEST_REQUIRED`, `SHARE_QUOTA_EXCEEDED`, `HELP_REQUEST_REQUIRED`, `MODEL_NOT_AVAILABLE`, `ACCOUNT_SUSPENDED`.
- Daftar panjang memakai pagination `page` / `pageSize`.
- Uang dalam rupiah (integer), waktu ISO 8601 dengan zona waktu.

### Strategi pengujian

- **Satu seam utama: HTTP API** sesuai OpenAPI.
  - Tes berjalan terhadap API yang hidup dengan PostgreSQL sungguhan.
  - Gateway pembayaran, NATS, dan MinIO diganti fake di batas sistem.
  - Webhook pembayaran dan `alarm.baru` disuntikkan lewat fake yang sama dengan jalur produksi.
- **Tes yang baik** hanya memeriksa perilaku luar: status HTTP, isi respons, dan efek yang terlihat lewat endpoint lain. Tes tidak memeriksa tabel atau fungsi internal.
- Waktu (hari ini, jam) disuntikkan, supaya Prorata dan telat bayar bisa diuji tanpa menunggu.
- **Contoh tes sebelumnya:** belum ada. Repo ini masih prototipe HTML statis, jadi tes pertama menjadi acuan.
- Daftar tes wajib ada di bagian "Keputusan pengujian" tiap spec.

### Di luar lingkup MVP

- Review manual kamera oleh Admin ([ADR 0002](../adr/0002-aktivasi-tanpa-review-admin.md)).
- Peran Admin bertingkat dan Anotator.
- Validasi Alarm oleh Admin dan ekspor dataset.
- Paket, kamera gratis, diskon, promo, dan refund ([ADR 0001](../adr/0001-harga-per-model-per-kamera.md)).
- Model Kebakaran (hanya tampil "segera hadir").
- Tindak lanjut Laporan.
- Login nomor HP dan OTP SMS.
- Pemilihan server oleh manusia.

### Asumsi yang perlu dikonfirmasi tim

- Umpan Balik bersifat final (tidak bisa diubah).
- Permintaan Bantuan tidak kedaluwarsa sampai dipakai atau dibatalkan.
- Tipe akun hanya label.
- Masa simpan klip 7 hari.
- Kamera `menunggu_pembayaran` yang tidak dibayar 24 jam menjadi `dibatalkan`.

Keputusan yang masih terbuka ada di [PRD.md §8](../PRD.md#8-keputusan-terbuka).
