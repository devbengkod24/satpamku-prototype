# Spec 02 · Tambah Kamera

Bagian dari [Spec Satpamku MVP](README.md). Aturan Prorata ada di [06 Tagihan](06-tagihan.md).

## Masalah

Pemilik ingin menghubungkan kamera RTSP miliknya dan langsung dipantau AI, tanpa menunggu staf. Pemilik juga tidak mau membayar kamera yang ternyata tidak bisa tersambung.

## Solusi

Alur 5 langkah dalam satu pesanan (bisa beberapa kamera):

1. **Kamera:** nama, lokasi, Privasi, RTSP, kredensial, lalu tes koneksi.
2. **Model:** minimal satu Model AI per kamera.
3. **Ringkasan:** rincian per kamera per model dan Prorata.
4. **Bayar:** QRIS (15 menit), VA, atau e-wallet.
5. **Selesai:** kamera aktif dalam beberapa menit.

Tidak ada review manual Admin ([ADR 0002](../adr/0002-aktivasi-tanpa-review-admin.md)).

## User Stories

1. Sebagai Pemilik, saya ingin menambah beberapa kamera dalam satu pesanan, agar tidak perlu bayar berulang kali.
2. Sebagai Pemilik, saya ingin mengisi nama, lokasi, URL RTSP, username, dan kata sandi kamera, agar sistem bisa menarik videonya.
3. Sebagai Pemilik, saya ingin kredensial kamera disimpan terenkripsi dan tidak pernah ditampilkan lagi, agar kamera saya aman.
4. Sebagai Pemilik, saya ingin menekan "Tes koneksi" dan melihat resolusi serta FPS, agar yakin kamera bisa dipakai sebelum membayar.
5. Sebagai Pemilik, saya ingin tidak bisa lanjut ke pembayaran kalau tes koneksi gagal, agar tidak membayar kamera yang tidak jalan.
6. Sebagai Pemilik, saya ingin memilih Privasi tiap kamera saat menambah (bawaannya Privat), agar sejak awal saya menentukan siapa yang boleh melihat.
7. Sebagai Pemilik yang memilih Publik, saya ingin mengisi kategori dan titik lokasi, agar kamera tampil benar di peta Tamu.
8. Sebagai Pemilik, saya ingin memilih minimal satu Model AI per kamera beserta harganya, agar hanya membayar yang saya butuhkan.
9. Sebagai Pemilik, saya ingin melihat Kebakaran sebagai "segera hadir" tanpa bisa dipilih, agar tahu fitur itu akan datang.
10. Sebagai Pemilik, saya ingin melihat ringkasan per kamera, subtotal, dan Prorata sebelum bayar, agar tahu persis jumlah yang ditagih.
11. Sebagai Pemilik baru, saya ingin Tagihan pertama berupa satu bulan penuh dan Tanggal Tagihan saya jatuh di tanggal hari ini, agar siklusnya jelas.
12. Sebagai Pemilik lama, saya ingin kamera tambahan ditagih Prorata sampai Tanggal Tagihan berikutnya, agar tagihan bulanan tetap satu kali.
13. Sebagai Pemilik yang menambah kamera ≤ 7 hari sebelum Tanggal Tagihan, saya ingin Prorata dan bulan berikutnya dibayar sekaligus, agar tidak langsung ditagih lagi beberapa hari kemudian.
14. Sebagai Pemilik, saya ingin membayar lewat QRIS yang berlaku 15 menit dan bisa saya unduh, agar mudah membayar dari aplikasi bank.
15. Sebagai Pemilik, saya ingin bisa membayar lewat VA atau e-wallet juga, agar punya pilihan.
16. Sebagai Pemilik, saya ingin kamera otomatis aktif setelah pembayaran terkonfirmasi, agar tidak perlu menunggu staf.
17. Sebagai Pemilik, saya ingin layar Selesai menampilkan kamera yang aktif dan Tanggal Tagihan berikutnya, lalu mengarahkan saya mengatur zona, agar langkah berikutnya jelas.
18. Sebagai Pemilik yang belum verifikasi email, saya ingin diberi tahu bahwa saya harus verifikasi dulu sebelum checkout, agar tidak bingung kenapa tidak bisa bayar.
19. Sebagai Pemilik yang QRIS-nya kedaluwarsa, saya ingin membuat kode bayar baru tanpa mengulang dari awal, agar pesanan tidak hilang.

## Keputusan implementasi

- Modul **Kamera**, **Katalog**, **Billing**. Tabel: `kamera`, `kamera_model`, `model_ai`, `tagihan`, `tagihan_item`, `pembayaran`.
- **Tes koneksi** (`POST /cameras/test-connection`) mengembalikan `testToken` yang berlaku 30 menit dan terikat ke URL + kredensial. Token wajib ada di pesanan.
- **Pesanan** (`POST /orders`):
  - Syarat: email terverifikasi (`EMAIL_NOT_VERIFIED`), `testToken` valid tiap kamera (`CONNECTION_TEST_REQUIRED`), minimal 1 model per kamera, semua model tersedia (`MODEL_NOT_AVAILABLE`).
  - `dryRun=true` dipakai layar Ringkasan: menghitung tanpa membuat apa pun.
  - Tanpa `dryRun`: kamera dibuat dengan state `menunggu_pembayaran` dan Tagihan terbit.
- **Pembayaran** (`POST /invoices/{id}/payments`) membuat instruksi bayar (QRIS `qrString` + `expiresAt`, VA `vaNumber`, e-wallet `deeplink`). Tombol "Saya sudah bayar" mem-poll `GET /payments/{id}`.
- **Webhook** gateway (`POST /payments/webhook`) diverifikasi tanda tangan dan idempoten. Saat lunas:
  - Tagihan → `lunas`, kamera → `aktif`, publish `kamera.aktif` ke Scheduler.
  - Pemilik baru: `tanggal_tagihan` akun di-set ke tanggal aktivasi.
- QRIS kedaluwarsa tidak membatalkan pesanan; Pemilik bisa membuat pembayaran baru untuk Tagihan yang sama. Kamera `menunggu_pembayaran` yang tidak dibayar 24 jam menjadi `dibatalkan` (asumsi).
- Kredensial RTSP dienkripsi saat disimpan dan tidak pernah dikembalikan oleh API (`password` writeOnly).
- State kamera dari prototipe:

```
              bayar lunas              tagihan lewat H+3
menunggu_pembayaran ──────► aktif ─────────────────────► dijeda
        │                    ▲ │                          │
        │ tidak dibayar      │ └──────── lunas ◄──────────┘
        ▼                    │
     dibatalkan              └── (dihapus Pemilik → dihapus, Berbagi dicabut)
```

## Keputusan pengujian

- Checkout ditolak bila email belum terverifikasi, `testToken` hilang/kedaluwarsa, kamera tanpa model, atau memilih `kebakaran`.
- `dryRun` tidak membuat kamera atau Tagihan.
- Tiga skenario hitung dari prototipe cocok dengan hasil `dryRun` (lihat [06 Tagihan](06-tagihan.md)).
- Webhook lunas → `GET /cameras/{id}` berstatus `aktif`, dan Scheduler fake menerima `kamera.aktif`.
- Webhook yang sama dikirim dua kali tidak membuat efek ganda.
- Respons API tidak pernah memuat kata sandi kamera.

## Di luar lingkup

- Review manual Admin.
- Kamera gratis atau masa coba.
- Penemuan kamera otomatis (ONVIF) dan Satpamku Connector di jaringan Pemilik.

## Catatan lanjutan

- Prototipe: `user-paket.html#tambah-kamera` sampai `#tambah-selesai`.
- Payment gateway (Midtrans atau Xendit) masih terbuka; kontrak dibuat netral.
