# Spec 06 · Tagihan

Bagian dari [Spec Satpamku MVP](README.md). Model harga: [ADR 0001](../adr/0001-harga-per-model-per-kamera.md).

## Masalah

Pemilik ingin membayar hanya Model AI yang dipakai, dengan satu tagihan per bulan walau kamera ditambah di tengah bulan. Pemilik juga perlu tahu akibat telat bayar.

## Solusi

- Harga per Model AI per kamera per bulan, tanpa paket dan tanpa biaya dasar.
- Satu **Tanggal Tagihan** per akun. Tambahan di tengah periode ditagih **Prorata**.
- Turun langganan berlaku periode berikutnya, tanpa refund.
- Telat bayar: Masa Tenggang 3 hari, kamera Dijeda di H+4, akun Suspend di H+14.

## User Stories

1. Sebagai Pemilik, saya ingin melihat Langganan saya: kamera, Model AI, total per bulan, dan Tanggal Tagihan, agar tahu yang saya bayar.
2. Sebagai Pemilik, saya ingin melihat daftar Tagihan (Bulanan dan Prorata) beserta rincian per model per kamera, agar bisa dicek.
3. Sebagai Pemilik, saya ingin membayar Tagihan Bulanan lewat QRIS, VA, atau e-wallet, agar langganan tetap jalan.
4. Sebagai Pemilik, saya ingin pengingat H-3 sebelum jatuh tempo, agar tidak telat bayar.
5. Sebagai Pemilik yang telat, saya ingin kamera tetap jalan selama Masa Tenggang H+1 sampai H+3, agar ada waktu membayar.
6. Sebagai Pemilik yang telat lebih dari 3 hari, saya ingin tahu bahwa kamera Dijeda dan akan aktif lagi setelah bayar, agar mengerti akibatnya.
7. Sebagai Pemilik, saya ingin diberi tahu bahwa akun akan di-Suspend pada H+14, agar segera melunasi.
8. Sebagai Pemilik, saya ingin melihat perubahan yang terjadwal untuk periode berikutnya (model atau kamera yang dihapus), agar tidak kaget dengan tagihan berikutnya.
9. Sebagai Pemilik, saya ingin Tagihan lama tidak berubah walau Admin mengubah harga, agar tagihan bisa dipercaya.
10. Sebagai Pemilik yang Tanggal Tagihannya 31, saya ingin ditagih di hari terakhir bulan pendek, agar tidak ada bulan yang terlewat.

## Keputusan implementasi

- Modul **Billing**. Tabel: `tagihan`, `tagihan_item`, `pembayaran`, `akun.tanggal_tagihan`.
- **Tagihan Bulanan** terbit di Tanggal Tagihan dan jatuh tempo 9 hari kemudian (contoh: terbit 1 Des, jatuh tempo 10 Des). Item = semua `kamera_model` aktif yang `berakhir_pada` belum lewat, dengan harga berlaku saat terbit.
- **Hitung Prorata** adalah satu fungsi murni:
  - Input: daftar (kamera, model, harga), tanggal aktivasi, Tanggal Tagihan akun, dan status Pemilik baru atau tidak.
  - Output: baris `prorata` dan, bila ≤ 7 hari ke Tanggal Tagihan, baris `periode_berikutnya`.
  - `jumlah = floor(harga × sisa hari termasuk hari ini ÷ jumlah hari periode)`, dibulatkan ke bawah per baris.
  - Pemilik baru: satu baris `bulanan` penuh, Tanggal Tagihan = tanggal aktivasi.
  - Tanggal Tagihan yang tidak ada di suatu bulan (29–31) jatuh di hari terakhir bulan itu.
- Contoh dari prototipe:

```
160.000 × 17/31 = 87.742              (tengah periode, 15 Des)
175.000 × 15/30 = 87.500              (INV-2026-1116, 16 Nov)
160.000 × 3/31  = 15.484 + 160.000    (29 Des, ≤ 7 hari → 175.484)
```

- Item `periode_berikutnya` menandai kamera/model sudah dibayar untuk periode itu, sehingga tidak masuk Tagihan Bulanan berikutnya.
- **Telat bayar** dijalankan job harian dengan jam yang bisa disuntikkan:

| Waktu | Efek |
|---|---|
| H-3 | Push + email pengingat |
| H | Jatuh tempo |
| H+1 sampai H+3 | `subscription.status = tenggang`, Tagihan `terlambat` |
| H+4 | Semua kamera `dijeda`, publish `kamera.dijeda` |
| H+14 | Akun `suspend` dengan `suspendSource = otomatis` |

- Lunas setelah dijeda/suspend otomatis → kamera `aktif` dan akun `aktif` kembali. Suspend oleh Admin tidak dibuka otomatis.
- Endpoint: `/subscription`, `/invoices`, `/invoices/{id}`, `/invoices/{id}/payments`, `/payments/{id}`, `/payments/webhook`.

## Keputusan pengujian

- Fungsi Prorata: tiga contoh di atas, bulan 28/29/30/31 hari, Tanggal Tagihan 31, aktivasi tepat 7 dan 8 hari sebelum Tanggal Tagihan.
- Tagihan Bulanan tidak memuat item yang sudah dibayar lewat `periode_berikutnya`.
- Hapus model → masih ada di Tagihan periode ini, hilang di periode berikutnya.
- Siklus telat bayar H-3 sampai H+14 dengan jam disuntikkan, lalu lunas → kamera dan akun aktif.
- Perubahan harga tidak mengubah Tagihan yang sudah terbit.

## Di luar lingkup

- Refund, diskon, promo, kode voucher.
- Faktur pajak (e-Faktur).
- Konfirmasi bayar manual oleh Admin.
- Harga minimum per kamera (pertanyaan terbuka).

## Catatan lanjutan

- Prototipe: `user-paket.html` (ringkasan Langganan, riwayat Tagihan, modal `#modal-bayar`, `#modal-inv-prorata`, `#modal-inv-nov`).
- Payment gateway masih terbuka (Midtrans atau Xendit).
