# Spec Satpamku MVP

- Versi: 1.0 (2026-12-08)
- Disusun dengan skill `to-spec` dari sesi tanya-jawab (`grill-with-docs`).
- Istilah mengikuti [GLOSSARY.md](../GLOSSARY.md). Aturan bisnis lengkap ada di [PRD.md](PRD.md). Kontrak HTTP ada di [api/openapi.yaml](api/openapi.yaml).

## Masalah

- Pemilik toko atau rumah punya CCTV yang hanya merekam. Mereka baru tahu ada pencurian, perkelahian, atau orang masuk area terlarang setelah memutar ulang rekaman, dan sering sudah terlambat.
- Layanan CCTV pintar yang ada dijual dalam paket, jadi Pemilik membayar fitur yang tidak dipakai.
- Pemilik juga khawatir staf penyedia layanan bisa mengintip kameranya kapan saja.

## Solusi

- Pemilik menghubungkan kamera RTSP miliknya, memilih Model AI per kamera, lalu bayar lewat QRIS, VA, atau e-wallet. Kamera aktif dalam beberapa menit tanpa menunggu staf.
- Saat Model AI menemukan kejadian, Alarm berisi klip dikirim ke HP Pemilik dan Penerima.
- Pemilik memilih Privasi tiap kamera:
  - Publik tampil di peta Tamu.
  - Terbatas bisa dilihat Admin.
  - Privat hanya bisa dilihat Admin lewat Permintaan Bantuan sekali pakai.
- Tagihan per Model AI per kamera, satu Tanggal Tagihan per akun, dengan Prorata untuk tambahan di tengah periode.

## User Stories

### Akun

1. Sebagai calon Pemilik, saya ingin mendaftar dengan nama, email, kata sandi, nama tempat, dan tipe akun, agar bisa mulai memasang kamera.
2. Sebagai calon Pemilik, saya ingin mendaftar atau masuk dengan Google, agar tidak perlu mengingat kata sandi baru.
3. Sebagai Pemilik baru lewat Google, saya ingin melengkapi nama tempat dan tipe akun setelah masuk pertama kali, agar profil saya lengkap.
4. Sebagai Pemilik, saya ingin memverifikasi email lewat tautan, agar kamera saya bisa diaktifkan.
5. Sebagai Pemilik, saya ingin mengirim ulang email verifikasi, agar tidak macet kalau email pertama hilang.
6. Sebagai Pemilik, saya ingin mereset kata sandi dengan kode yang dikirim ke email, agar bisa masuk lagi saat lupa.
7. Sebagai Pemilik, saya ingin mengubah nama, nama tempat, dan kata sandi di Profil, agar data saya tetap benar.
8. Sebagai Pemilik, saya ingin menautkan atau melepas akun Google, agar bisa memilih cara masuk.
9. Sebagai Pemilik, saya ingin email akun tidak bisa diubah sendiri, agar akun tidak mudah diambil alih.

### Tambah kamera

10. Sebagai Pemilik, saya ingin menambah beberapa kamera dalam satu pesanan, agar tidak perlu bayar berulang kali.
11. Sebagai Pemilik, saya ingin mengisi nama, lokasi, URL RTSP, username, dan kata sandi kamera, agar sistem bisa menarik videonya.
12. Sebagai Pemilik, saya ingin kredensial kamera disimpan terenkripsi dan tidak pernah ditampilkan lagi, agar kamera saya aman.
13. Sebagai Pemilik, saya ingin menekan "Tes koneksi" dan melihat resolusi serta FPS, agar yakin kamera bisa dipakai sebelum membayar.
14. Sebagai Pemilik, saya ingin tidak bisa lanjut ke pembayaran kalau tes koneksi gagal, agar tidak membayar kamera yang tidak jalan.
15. Sebagai Pemilik, saya ingin memilih Privasi tiap kamera saat menambah (bawaannya Privat), agar sejak awal saya menentukan siapa yang boleh melihat.
16. Sebagai Pemilik, saya ingin memilih minimal satu Model AI per kamera beserta harganya, agar hanya membayar yang saya butuhkan.
17. Sebagai Pemilik, saya ingin melihat Kebakaran sebagai "segera hadir" tanpa bisa dipilih, agar tahu fitur itu akan datang.
18. Sebagai Pemilik, saya ingin melihat ringkasan per kamera, subtotal, dan Prorata sebelum bayar, agar tahu persis jumlah yang ditagih.
19. Sebagai Pemilik baru, saya ingin Tagihan pertama berupa satu bulan penuh dan Tanggal Tagihan saya jatuh di tanggal hari ini, agar siklusnya jelas.
20. Sebagai Pemilik lama, saya ingin kamera tambahan ditagih Prorata sampai Tanggal Tagihan berikutnya, agar tagihan bulanan tetap satu kali.
21. Sebagai Pemilik yang menambah kamera ≤ 7 hari sebelum Tanggal Tagihan, saya ingin Prorata dan bulan berikutnya dibayar sekaligus, agar tidak langsung ditagih lagi beberapa hari kemudian.
22. Sebagai Pemilik, saya ingin membayar lewat QRIS yang berlaku 15 menit dan bisa saya unduh, agar mudah membayar dari aplikasi bank.
23. Sebagai Pemilik, saya ingin bisa membayar lewat VA atau e-wallet juga, agar punya pilihan.
24. Sebagai Pemilik, saya ingin kamera otomatis aktif setelah pembayaran terkonfirmasi, agar tidak perlu menunggu staf.
25. Sebagai Pemilik, saya ingin layar Selesai menampilkan kamera yang aktif dan Tanggal Tagihan berikutnya, lalu mengarahkan saya mengatur zona, agar langkah berikutnya jelas.
26. Sebagai Pemilik yang belum verifikasi email, saya ingin diberi tahu bahwa saya harus verifikasi dulu sebelum checkout, agar tidak bingung kenapa tidak bisa bayar.

### Daftar CCTV

27. Sebagai Pemilik, saya ingin melihat semua kamera saya beserta status koneksi (Online atau Offline), Model AI aktif, dan Privasi, agar tahu keadaannya sekilas.
28. Sebagai Pemilik, saya ingin membuka live view kamera saya, agar bisa melihat langsung.
29. Sebagai Pemilik, saya ingin mengubah nama, lokasi, dan Privasi kamera, agar data dan akses sesuai keadaan.
30. Sebagai Pemilik, saya ingin mengganti URL RTSP dan kredensial yang diuji ulang sebelum disimpan, agar kamera tidak putus karena salah ketik.
31. Sebagai Pemilik, saya ingin menambah Model AI ke kamera aktif dengan tagihan Prorata, agar fitur baru langsung jalan.
32. Sebagai Pemilik, saya ingin menghapus Model AI dan melihat bahwa model itu tetap jalan sampai akhir periode, agar tahu kapan tagihan turun.
33. Sebagai Pemilik, saya ingin menggambar poligon Zona Terlarang di gambar kamera, agar alarm zona sesuai area yang saya maksud.
34. Sebagai Pemilik, saya ingin menyalakan atau mematikan Berlari, Berkeliaran, dan Kerumunan di model Perilaku, agar alarm sesuai kebutuhan tempat saya.
35. Sebagai Pemilik, saya ingin menghapus kamera dengan konfirmasi dan tahu bahwa semua Berbagi-nya ikut dicabut, agar tidak ada akses tersisa.
36. Sebagai Pemilik kamera Privat, saya ingin mengirim Permintaan Bantuan *Live view* atau *Atur zona* dengan catatan, agar Admin bisa membantu tanpa saya buka akses permanen.
37. Sebagai Pemilik, saya ingin membatalkan Permintaan Bantuan yang belum dipakai, agar bisa menarik izin kapan saja.
38. Sebagai Pemilik, saya ingin melihat bahwa Permintaan Bantuan sudah dipakai, kapan, dan oleh siapa, agar tahu Admin sudah membantu.

### Alarm dan riwayat

39. Sebagai Pemilik atau Penerima, saya ingin menerima push saat ada Alarm, agar bisa segera bertindak.
40. Sebagai Pemilik atau Penerima, saya ingin memfilter riwayat berdasarkan kepemilikan ("milik saya" atau "dibagikan ke saya"), kamera, Model AI, dan tanggal, agar mudah mencari kejadian.
41. Sebagai Pemilik atau Penerima, saya ingin memutar dan mengunduh klip Alarm (.mp4), agar bisa dijadikan bukti.
42. Sebagai Pemilik dengan Tebak Pelaku, saya ingin melihat crop orang dan Track ID di Alarm, agar bisa mengenali pelaku antar-kamera.
43. Sebagai Pemilik, saya ingin memberi Umpan Balik "Benar" atau "Alarm Palsu" dengan catatan, agar sistem belajar dan Admin tahu ada alarm salah.
44. Sebagai Penerima, saya ingin tidak melihat tombol Umpan Balik, agar jelas bahwa itu hak Pemilik.
45. Sebagai Pemilik, saya ingin tahu klip disimpan selama masa simpan yang berlaku, agar sempat mengunduh yang penting.

### Berbagi

46. Sebagai Pemilik, saya ingin mengundang akun terdaftar lewat email ke satu atau beberapa kamera, agar keluarga atau karyawan bisa ikut memantau.
47. Sebagai Pemilik, saya ingin dicegah mengundang lebih dari 5 Penerima per kamera, agar batasnya jelas.
48. Sebagai Pemilik, saya ingin membatalkan Undangan yang belum dijawab, agar kuota kembali.
49. Sebagai calon Penerima, saya ingin menerima atau menolak Undangan, agar hanya kamera yang saya mau yang muncul.
50. Sebagai Pemilik, saya ingin mencabut akses Penerima kapan saja, agar akses berhenti saat tidak diperlukan.
51. Sebagai Penerima, saya ingin keluar dari akses kamera sendiri, agar daftar saya bersih.
52. Sebagai Penerima, saya ingin melihat live view, Alarm, dan riwayat kamera yang dibagikan, tanpa bisa mengubah pengaturannya, agar saya ikut memantau dengan aman.

### Tagihan

53. Sebagai Pemilik, saya ingin melihat Langganan saya: kamera, Model AI, total per bulan, dan Tanggal Tagihan, agar tahu yang saya bayar.
54. Sebagai Pemilik, saya ingin melihat daftar Tagihan (Bulanan dan Prorata) beserta rincian per model per kamera, agar bisa dicek.
55. Sebagai Pemilik, saya ingin pengingat H-3 sebelum jatuh tempo, agar tidak telat bayar.
56. Sebagai Pemilik yang telat, saya ingin kamera tetap jalan selama Masa Tenggang H+1 sampai H+3, agar ada waktu membayar.
57. Sebagai Pemilik yang telat lebih dari 3 hari, saya ingin tahu bahwa kamera Dijeda dan akan aktif lagi setelah bayar, agar mengerti akibatnya.
58. Sebagai Pemilik, saya ingin diberi tahu bahwa akun akan di-Suspend pada H+14, agar segera melunasi.
59. Sebagai Pemilik, saya ingin melihat perubahan yang terjadwal untuk periode berikutnya (model atau kamera yang dihapus), agar tidak kaget dengan tagihan berikutnya.

### Tamu

60. Sebagai Tamu, saya ingin melihat peta semua CCTV Publik tanpa login, agar bisa memantau kondisi jalan atau area.
61. Sebagai Tamu, saya ingin memfilter berdasarkan kategori dan mencari nama lokasi, agar cepat menemukan kamera.
62. Sebagai Tamu, saya ingin melihat CCTV terdekat dari lokasi saya, agar relevan dengan posisi saya.
63. Sebagai Tamu, saya ingin membuka live view hanya saat saya klik, agar halaman ringan.
64. Sebagai Pemilik kamera Publik, saya ingin Tamu tidak melihat Alarm atau fitur AI, agar data deteksi tetap milik saya.

### Admin

65. Sebagai Admin, saya ingin melihat Ringkasan: kamera terdaftar, Alarm 24 jam, Laporan masuk, dan beban GPU per server, agar tahu kesehatan sistem.
66. Sebagai Admin, saya ingin melihat daftar Laporan (Alarm Palsu dari Pemilik) beserta klipnya, agar tahu model mana yang sering salah.
67. Sebagai Admin, saya ingin melihat CCTV Terdaftar per Pemilik: Privasi, Model AI, status koneksi, FPS, reconnect, dan frame terakhir, agar bisa membantu saat ada masalah.
68. Sebagai Admin, saya ingin membuka live view kamera Publik dan Terbatas, agar bisa memeriksa masalah teknis.
69. Sebagai Admin, saya ingin tombol live view kamera Privat hanya aktif bila ada Permintaan Bantuan *Live view*, agar privasi pelanggan terjaga.
70. Sebagai Admin, saya ingin mengatur Zona Terlarang hanya bila ada Permintaan Bantuan *Atur zona*, agar tidak mengubah kamera tanpa izin.
71. Sebagai Admin, saya ingin Permintaan Bantuan tertutup otomatis setelah saya pakai, agar tidak ada akses tersisa.
72. Sebagai Admin, saya ingin melihat server: utilisasi, VRAM, suhu, kamera/kapasitas, dan latensi, agar tahu kapan perlu menambah server.
73. Sebagai Admin, saya ingin menambah device GPU (TensorRT) atau CPU (OpenVINO) dengan kapasitasnya, agar kapasitas bertambah.
74. Sebagai Admin, saya ingin men-drain server sehingga kamera dipindahkan otomatis, agar bisa merawat server tanpa kamera mati.
75. Sebagai Admin, saya ingin men-Suspend akun dengan alasan wajib dan konfirmasi ulang, agar tidak salah tekan.
76. Sebagai Admin, saya ingin mengaktifkan kembali akun yang di-Suspend, dengan konfirmasi, agar layanan bisa berlanjut.
77. Sebagai Admin, saya ingin mengubah harga per Model AI yang berlaku mulai Tagihan berikutnya, agar harga bisa disesuaikan tanpa mengubah Tagihan lama.
78. Sebagai Admin, saya ingin melihat riwayat harga dan mensimulasikan tagihan, agar tahu dampak perubahan harga.
79. Sebagai Admin, saya ingin semua live view, ubah zona, ubah harga, suspend, aktifkan, drain, tambah device, dan pemindahan kamera oleh sistem tercatat di Audit Log, agar ada jejak (UU PDP).
80. Sebagai Admin, saya ingin Audit Log tidak bisa diedit atau dihapus, agar bisa dipercaya.

## Keputusan implementasi

### Modul

| Modul | Tanggung jawab |
|---|---|
| Auth & Akun | Daftar, masuk (email atau Google), token, verifikasi email, reset kata sandi, profil |
| Katalog | Model AI, harga berlaku, riwayat harga |
| Kamera | CRUD kamera, kredensial terenkripsi, tes koneksi, Privasi, Zona Terlarang, saklar Perilaku, Permintaan Bantuan |
| Billing | Pesanan, hitung Prorata, Tagihan, pembayaran, webhook gateway, telat bayar (job harian) |
| Berbagi | Undangan, kuota 5 per kamera, cabut, keluar |
| Alarm | Konsumsi event dari worker, simpan, push FCM, klip lewat presigned URL, Umpan Balik, Laporan |
| Publik | Daftar kamera Publik, URL live resolusi rendah |
| Admin | Ringkasan, kamera, server, pengguna, harga, audit |
| Audit | Tulis-saja; dipanggil modul lain |
| Scheduler & Worker (Python) | Penempatan kamera ke worker, lease/heartbeat, inference, rekam klip |

### Arsitektur

Mengikuti Tech-Stack yang sudah disepakati:
- Frontend: Vite + React + TS untuk admin dan Tamu, Flutter untuk aplikasi.
- Backend: Node/TS (Express) + PostgreSQL + MinIO.
- Model: NATS JetStream di antara Node dan Python; worker GPU memakai NVDEC + TensorRT; video lewat MediaMTX.
- Video tidak lewat API:
  - live view memakai URL bertoken pendek ke MediaMTX (WebRTC untuk Pemilik, Penerima, dan Admin; HLS resolusi rendah untuk Tamu);
  - klip memakai presigned URL MinIO.
- Penempatan kamera ke worker otomatis ([ADR 0004](adr/0004-satu-kamera-satu-worker-gpu.md)). Server tidak pernah ditampilkan per kamera.

### State kamera

```
              bayar lunas              tagihan lewat H+3
menunggu_pembayaran ──────► aktif ─────────────────────► dijeda
        │                    ▲ │                          │
        │ QRIS kedaluwarsa   │ └──────── lunas ◄──────────┘
        ▼                    │
     dibatalkan              └── (dihapus Pemilik → dihapus, Berbagi dicabut)
```

`koneksi` (online atau offline) adalah atribut terpisah dari state, dan diisi dari heartbeat worker.

### State lain

- **Tagihan:** `terbit → lunas`, `terbit → kedaluwarsa` (khusus Tagihan checkout yang tidak dibayar), `terbit → terlambat → lunas`.
- **Akun:** `aktif ↔ suspend`. Ada dua sumber suspend: `otomatis` (H+14) dan `admin`, dengan alasan wajib.
- **Undangan / Berbagi:** `terkirim → aktif | ditolak | dibatalkan`, lalu `aktif → dicabut | keluar`.
- **Permintaan Bantuan:** `terbuka → dipakai | dibatalkan`.

### Skema data inti

Bentuk konseptual, bukan DDL:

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

### Hitung Prorata

Aturannya ada di PRD 6.2. Satu fungsi murni menghitung `item[]`:

- Input: daftar (kamera, model, harga), tanggal aktivasi, Tanggal Tagihan akun, dan status Pemilik baru atau tidak.
- Output: baris Prorata dan, kalau ≤ 7 hari ke Tanggal Tagihan, baris periode berikutnya.
- Pembulatan rupiah ke bawah per baris.

Contoh dari prototipe:

```
160.000 × 17/31 = 87.742              (tengah periode)
165.000 × 16/30 = 88.000              (INV-2026-1115)
160.000 × 3/31  = 15.484 + 160.000    (≤ 7 hari ke Tanggal Tagihan → 175.484)
```

### Kontrak antar-proses (NATS)

- `kamera.aktif` / `kamera.dijeda` / `kamera.dihapus`: API → Scheduler, yang menempatkan atau melepas kamera.
- `kamera.config`: API → worker. Isinya Model AI aktif, saklar Perilaku, poligon zona, dan ambang.
- `worker.heartbeat`: worker → Scheduler dan API. Isinya koneksi, FPS, reconnect, frame terakhir, util GPU, VRAM, dan suhu.
- `alarm.baru`: worker → layanan Alarm. Isinya kamera_id, model, kategori, waktu, klip_key, crop_key, dan track_id.

### API

Kontrak lengkap ada di [api/openapi.yaml](api/openapi.yaml).

- REST JSON dengan prefix `/api/v1` dan bearer token (JWT akses + refresh).
- Kelompok endpoint:
  - `/auth/*`, `/me`
  - `/models`
  - `/cameras/*` (termasuk `/test-connection`, `/zone`, `/live`, `/models`, `/help-requests`)
  - `/orders`, `/invoices`, `/subscription`, `/payments/webhook`
  - `/shares/*`
  - `/alarms/*`
  - `/public/cameras`
  - `/admin/*`
- Galat memakai satu bentuk `{ "error": { "code", "message" } }`. Kode yang dipakai antara lain: `EMAIL_NOT_VERIFIED`, `CONNECTION_TEST_REQUIRED`, `SHARE_QUOTA_EXCEEDED`, `HELP_REQUEST_REQUIRED`, `MODEL_NOT_AVAILABLE`, `ACCOUNT_SUSPENDED`.
- Endpoint `/admin/*` hanya untuk peran admin. Akses live dan zona Admin diperiksa di server sesuai tabel Privasi PRD 6.5, bukan hanya di UI.

## Keputusan pengujian

- **Satu seam utama: HTTP API** sesuai OpenAPI.
  - Tes berjalan terhadap API yang hidup dengan PostgreSQL sungguhan.
  - Gateway pembayaran, NATS, dan MinIO diganti fake di batas sistem.
- Webhook pembayaran dan `alarm.baru` disuntikkan lewat fake yang sama dengan jalur produksi.
- **Tes yang baik** hanya memeriksa perilaku luar: status HTTP, isi respons, dan efek yang terlihat lewat endpoint lain (mis. setelah webhook lunas, `GET /cameras/{id}` berstatus `aktif`). Tes tidak memeriksa tabel atau fungsi internal.
- Yang wajib diuji:
  - Hitung Prorata untuk tiga skenario contoh di atas, termasuk bulan 28, 30, dan 31 hari serta Tanggal Tagihan 31.
  - Checkout diblokir karena email belum terverifikasi, tes koneksi gagal, atau model belum tersedia.
  - Siklus telat bayar H-3 sampai H+14, dengan jam yang disuntikkan.
  - Matriks akses Privasi × peran untuk live view, termasuk Admin ke Privat dengan dan tanpa Permintaan Bantuan, dan Permintaan yang habis setelah sekali pakai.
  - Kuota Berbagi 5 per kamera dan pengembalian kuota.
  - Umpan Balik hanya oleh Pemilik, bersifat final, dan "Alarm Palsu" muncul di `/admin/reports`.
  - Perubahan harga tidak mengubah Tagihan yang sudah terbit.
  - Setiap aksi Admin di user story 79 menghasilkan satu entri Audit Log.
- **Contoh tes sebelumnya:** belum ada. Repo ini masih prototipe HTML statis, jadi tes pertama menjadi acuan.

## Di luar lingkup

- Review manual kamera oleh Admin.
- Peran Admin bertingkat dan Anotator.
- Validasi Alarm oleh Admin dan ekspor dataset.
- Paket, kamera gratis, diskon, promo, dan refund.
- Model Kebakaran (hanya tampil "segera hadir").
- Tindak lanjut Laporan.
- Login nomor HP dan OTP SMS.
- Pemilihan server oleh manusia.

## Catatan lanjutan

- **Asumsi yang perlu dikonfirmasi tim:**
  - Umpan Balik bersifat final (tidak bisa diubah).
  - Satu Permintaan Bantuan tidak kedaluwarsa sampai dipakai atau dibatalkan.
  - Tipe akun hanya label.
  - Masa simpan klip 7 hari.
- **Data prototipe yang perlu dirapikan saat implementasi UI:**
  - Admin masih memakai harga rata Rp 25.000, dan daftar modelnya beda dengan katalog.
  - Sisa paket Gratis/Pro/Bisnis masih ada di Beranda, Riwayat, Daftar, dan Masuk.
  - Tanggal contoh di Tagihan tidak konsisten.
  - Belum ada pemilih Privasi dan tombol Permintaan Bantuan di portal user.
- Keputusan yang masih terbuka ada di [PRD.md §8](PRD.md#8-keputusan-terbuka).
