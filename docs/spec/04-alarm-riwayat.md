# Spec 04 · Alarm & Riwayat

Bagian dari [Spec Satpamku MVP](README.md).

## Masalah

Pemilik ingin tahu secepatnya saat ada kejadian dan punya bukti video. Alarm yang salah juga mengganggu, dan tim Satpamku perlu tahu model mana yang sering salah.

## Solusi

- Alarm dikirim lewat push ke Pemilik dan Penerima, dengan klip ±20 detik.
- Riwayat bisa difilter, klip bisa diputar dan diunduh selama masa simpan.
- Pemilik memberi **Umpan Balik** Benar atau Alarm Palsu. Alarm Palsu menjadi **Laporan** di panel Admin.

## User Stories

1. Sebagai Pemilik atau Penerima, saya ingin menerima push saat ada Alarm, agar bisa segera bertindak.
2. Sebagai Pemilik atau Penerima, saya ingin memfilter riwayat berdasarkan kepemilikan ("milik saya" atau "dibagikan ke saya"), kamera, Model AI, dan tanggal, agar mudah mencari kejadian.
3. Sebagai Pemilik atau Penerima, saya ingin memutar dan mengunduh klip Alarm (.mp4), agar bisa dijadikan bukti.
4. Sebagai Pemilik dengan Tebak Pelaku, saya ingin melihat crop orang dan Track ID di Alarm, agar bisa mengenali pelaku antar-kamera.
5. Sebagai Pemilik, saya ingin memberi Umpan Balik "Benar" atau "Alarm Palsu" dengan catatan, agar sistem belajar dan Admin tahu ada alarm salah.
6. Sebagai Pemilik, saya ingin tahu bahwa Umpan Balik tidak bisa diubah setelah dikirim, agar saya memeriksa klip dulu.
7. Sebagai Penerima, saya ingin tidak melihat tombol Umpan Balik, agar jelas bahwa itu hak Pemilik.
8. Sebagai Pemilik, saya ingin tahu klip disimpan selama masa simpan yang berlaku, agar sempat mengunduh yang penting.
9. Sebagai Pemilik atau Penerima, saya ingin melihat Alarm lama tetap tercatat walau klipnya sudah dihapus, agar riwayat tetap utuh.

## Keputusan implementasi

- Modul **Alarm**. Tabel: `alarm`, `umpan_balik`.
- Worker mem-publish `alarm.baru` (kamera_id, model, kategori, waktu, klip_key, crop_key, track_id). Layanan Alarm menyimpan lalu mengirim FCM ke Pemilik dan semua Penerima aktif kamera itu (token dari `POST /me/devices`).
- Kamera `dijeda` tidak menghasilkan Alarm (worker sudah dilepas).
- `GET /alarms` dengan filter `ownership`, `cameraId`, `modelCode`, `from`, `to` dan pagination.
- `GET /alarms/{id}/clip` mengembalikan presigned URL MinIO; `download=true` memakai header unduh. Setelah masa simpan, 410.
- Masa simpan klip 7 hari untuk semua (asumsi, keputusan terbuka di PRD §8).
- `POST /alarms/{id}/feedback`:
  - Hanya Pemilik (403 untuk Penerima).
  - Final: kiriman kedua 409.
  - `palsu` langsung muncul di `GET /admin/reports`; `benar` hanya disimpan.
- `Alarm.canGiveFeedback` = true hanya untuk Pemilik yang belum memberi Umpan Balik, supaya klien tidak perlu menebak.
- Kategori VadCLIP: perkelahian, penyerangan, pencurian, vandalisme. Kategori Perilaku: berlari, berkeliaran, kerumunan.

## Keputusan pengujian

- `alarm.baru` yang disuntikkan muncul di `GET /alarms` Pemilik dan Penerima, dan FCM fake menerima satu push per perangkat.
- Penerima yang sudah dicabut tidak menerima push berikutnya.
- Umpan Balik oleh Penerima 403; kiriman kedua oleh Pemilik 409.
- Umpan Balik `palsu` muncul di `/admin/reports`; `benar` tidak.
- Klip yang lewat masa simpan → 410, tetapi Alarm tetap ada di daftar.

## Di luar lingkup

- Validasi Alarm oleh Admin atau Anotator.
- Ekspor dataset dan pelatihan ulang model.
- Tindak lanjut Laporan.
- Notifikasi lewat SMS atau WhatsApp.

## Catatan lanjutan

- Prototipe: `user-riwayat.html` (modal `#detail-e9020` untuk kamera dibagikan, `#detail-e9021` untuk kamera milik sendiri, `#detail-e9010` klip kedaluwarsa).
