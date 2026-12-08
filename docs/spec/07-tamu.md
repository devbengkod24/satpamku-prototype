# Spec 07 · Tamu

Bagian dari [Spec Satpamku MVP](README.md).

## Masalah

Warga ingin memantau kondisi jalan atau area umum tanpa membuat akun. Pemilik kamera Publik ingin kameranya membantu warga, tapi data deteksi AI tetap miliknya.

## Solusi

- Halaman web peta semua kamera Publik, tanpa login.
- Cari, filter kategori, dan "CCTV terdekat".
- Live view resolusi rendah hanya saat diklik, tanpa AI dan tanpa Alarm.

## User Stories

1. Sebagai Tamu, saya ingin melihat peta semua CCTV Publik tanpa login, agar bisa memantau kondisi jalan atau area.
2. Sebagai Tamu, saya ingin memfilter berdasarkan kategori dan mencari nama lokasi, agar cepat menemukan kamera.
3. Sebagai Tamu, saya ingin melihat CCTV terdekat dari lokasi saya, agar relevan dengan posisi saya.
4. Sebagai Tamu, saya ingin membuka live view hanya saat saya klik, agar halaman ringan.
5. Sebagai Tamu, saya ingin tahu bila kamera sedang offline sebelum membukanya, agar tidak menunggu sia-sia.
6. Sebagai Pemilik kamera Publik, saya ingin Tamu tidak melihat Alarm atau fitur AI, agar data deteksi tetap milik saya.
7. Sebagai Pemilik, saya ingin kamera saya hilang dari peta begitu saya ubah ke Terbatas atau Privat, agar kontrol tetap di tangan saya.

## Keputusan implementasi

- Modul **Publik**. Tabel: `kamera` (privasi = publik, state = aktif, `kategori_publik`, lat/lng).
- `GET /public/cameras` tanpa auth, filter `category`, `q`, `bbox`. Hanya kamera Publik yang `aktif`; kamera `dijeda` tidak tampil.
- `POST /public/cameras/{id}/live` tanpa auth: URL HLS resolusi rendah bertoken pendek, tanpa overlay AI. 429 bila batas penonton tercapai.
- Respons dapat di-cache di CDN beberapa detik; tidak ada data Alarm atau Model AI di endpoint publik.
- Kategori: `jalan`, `usaha`, `kesehatan`, `perumahan`, `gudang`, `ibadah` (sama dengan prototipe).
- "CCTV terdekat" dihitung di klien dari lokasi perangkat; server tidak menyimpan lokasi Tamu.
- Peta memakai tile OpenStreetMap di prototipe; produksi butuh penyedia tile berbayar atau server sendiri.

## Keputusan pengujian

- Kamera Terbatas/Privat tidak pernah muncul di `/public/cameras`.
- Ubah Publik → Privat → kamera hilang dari daftar dan `/live` publik 404.
- Kamera `dijeda` tidak tampil.
- Respons publik tidak memuat field model, alarm, atau pemilik selain nama akun.
- Batas penonton → 429.

## Di luar lingkup

- Alarm atau notifikasi untuk Tamu.
- Rekaman ulang (playback) untuk Tamu.
- Akun atau favorit untuk Tamu.

## Catatan lanjutan

- Prototipe: `guest.html`.
- Batas penonton bersamaan dan durasi sesi masih terbuka (PRD §8).
