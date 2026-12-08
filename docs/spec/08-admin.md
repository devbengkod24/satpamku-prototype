# Spec 08 · Admin

Bagian dari [Spec Satpamku MVP](README.md). Akses kamera Privat: [ADR 0003](../adr/0003-akses-admin-ke-kamera-privat.md).

## Masalah

Tim Satpamku perlu menjaga server GPU, akun, dan harga, serta membantu Pemilik saat ada masalah. Semua itu harus dilakukan tanpa melanggar privasi kamera dan tanpa jejak yang hilang (UU PDP).

## Solusi

- Panel admin web dengan satu peran Admin: Ringkasan, CCTV Terdaftar, Server, Pengguna, Manajemen Langganan, Audit Log.
- Akses live view dan atur zona dibatasi oleh Privasi dan Permintaan Bantuan, diperiksa di server.
- Semua aksi penting tercatat di Audit Log yang tidak bisa diubah.

## User Stories

1. Sebagai Admin, saya ingin melihat Ringkasan: kamera terdaftar, Alarm 24 jam, Laporan masuk, dan beban GPU per server, agar tahu kesehatan sistem.
2. Sebagai Admin, saya ingin melihat daftar Laporan (Alarm Palsu dari Pemilik) beserta klipnya, agar tahu model mana yang sering salah.
3. Sebagai Admin, saya ingin melihat CCTV Terdaftar per Pemilik: Privasi, Model AI, status koneksi, FPS, reconnect, dan frame terakhir, agar bisa membantu saat ada masalah.
4. Sebagai Admin, saya ingin melihat tagihan per kamera, agar bisa menjawab pertanyaan Pemilik.
5. Sebagai Admin, saya ingin membuka live view kamera Publik dan Terbatas, agar bisa memeriksa masalah teknis.
6. Sebagai Admin, saya ingin tombol live view kamera Privat hanya aktif bila ada Permintaan Bantuan *Live view*, agar privasi pelanggan terjaga.
7. Sebagai Admin, saya ingin mengatur Zona Terlarang hanya bila ada Permintaan Bantuan *Atur zona*, agar tidak mengubah kamera tanpa izin.
8. Sebagai Admin, saya ingin Permintaan Bantuan tertutup otomatis setelah saya pakai, agar tidak ada akses tersisa.
9. Sebagai Admin, saya ingin melihat server: utilisasi, VRAM, suhu, kamera/kapasitas, dan latensi, agar tahu kapan perlu menambah server.
10. Sebagai Admin, saya ingin menambah device GPU (TensorRT) atau CPU (OpenVINO) dengan kapasitasnya, agar kapasitas bertambah.
11. Sebagai Admin, saya ingin men-drain server sehingga kamera dipindahkan otomatis, agar bisa merawat server tanpa kamera mati.
12. Sebagai Admin, saya ingin men-Suspend akun dengan alasan wajib dan konfirmasi ulang, agar tidak salah tekan.
13. Sebagai Admin, saya ingin mengaktifkan kembali akun yang di-Suspend, dengan konfirmasi, agar layanan bisa berlanjut.
14. Sebagai Admin, saya ingin mengubah harga per Model AI dengan alasan dan tanggal berlaku, yang berlaku mulai Tagihan berikutnya, agar harga bisa disesuaikan tanpa mengubah Tagihan lama.
15. Sebagai Admin, saya ingin melihat riwayat harga dan mensimulasikan tagihan dengan memilih model dan jumlah kamera, agar tahu dampak perubahan harga.
16. Sebagai Admin, saya ingin semua live view, atur zona, ubah harga, suspend, aktifkan, drain, tambah device, dan pemindahan kamera oleh sistem tercatat di Audit Log, agar ada jejak (UU PDP).
17. Sebagai Admin, saya ingin Audit Log tidak bisa diedit atau dihapus, agar bisa dipercaya.

## Keputusan implementasi

- Modul **Admin**, **Audit**, **Katalog**. Semua endpoint `/admin/*` hanya untuk klaim `role = admin`.
- `GET /admin/summary`, `/admin/reports`, `/admin/users`, `/admin/cameras` (pagination).
- `AdminCamera.canLiveView` dan `canEditZone` dihitung server dari matriks Privasi × Permintaan Bantuan, supaya UI tidak menebak.
- `POST /admin/cameras/{id}/live`:
  - Publik/Terbatas: selalu boleh.
  - Privat: wajib Permintaan Bantuan `live` terbuka (403 `HELP_REQUEST_REQUIRED`); permintaan langsung menjadi `dipakai`.
  - Setiap panggilan berhasil menulis Audit Log.
- `PUT /admin/cameras/{id}/zone`: wajib Permintaan Bantuan `zona` terbuka di semua Privasi; menandai `dipakai` dan menulis Audit Log.
- `POST /admin/users/{id}/suspend` dengan `reason` ∈ {tagihan_belum_dibayar, pelanggaran_ketentuan, permintaan_pemilik, lainnya}; `note` wajib bila `lainnya`. Konfirmasi ulang ada di UI.
- `POST /admin/servers` (tambah device) dan `POST /admin/servers/{id}/drain` (202; Scheduler memindahkan kamera dan menulis audit `pindah_kamera` dengan pelaku sistem).
- **Harga** (`PUT /admin/pricing/{kode}` dengan `price`, `reason`):
  - Harga berlaku tidak langsung berubah; perubahan dicatat dengan tanggal berlaku dan dipakai mulai Tagihan berikutnya tiap akun.
  - Model yang belum tersedia (Kebakaran) tetap punya harga, tetapi tidak bisa dibeli.
- Audit Log: tabel tulis-saja; tidak ada endpoint ubah/hapus. Aksi: `live_view`, `ubah_zona`, `ubah_harga`, `suspend`, `aktifkan`, `drain`, `tambah_device`, `pindah_kamera`.

## Keputusan pengujian

- Matriks akses Privasi × peran untuk live view, termasuk Admin ke Privat dengan dan tanpa Permintaan Bantuan.
- Permintaan Bantuan habis setelah sekali pakai: panggilan kedua 403.
- Atur zona tanpa Permintaan Bantuan 403 di semua Privasi.
- Suspend tanpa alasan 422; `lainnya` tanpa catatan 422.
- Ubah harga → Tagihan yang sudah terbit tidak berubah; Tagihan berikutnya memakai harga baru.
- Setiap aksi di user story 16 menghasilkan tepat satu entri Audit Log.
- Pengguna dengan `role = pemilik` ditolak 403 di semua `/admin/*`.

## Di luar lingkup

- Peran Admin bertingkat (Super Admin, Admin Operasional, Anotator).
- Validasi Alarm dan pengolahan dataset.
- Review pengajuan kamera.
- Konfirmasi bayar manual dan laporan keuangan.
- Memilih server per kamera secara manual.

## Catatan lanjutan

- Prototipe: `admin.html`.
