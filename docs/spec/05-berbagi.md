# Spec 05 · Berbagi

Bagian dari [Spec Satpamku MVP](README.md).

## Masalah

Pemilik ingin keluarga atau karyawan ikut memantau kamera, tanpa memberi mereka hak mengubah pengaturan atau membayar.

## Solusi

- Pemilik mengundang akun terdaftar lewat email ke satu atau beberapa kamera.
- Penerima mendapat satu jenis hak: live view, Alarm, dan riwayat.
- Maksimal 5 Penerima per kamera.

## User Stories

1. Sebagai Pemilik, saya ingin mengundang akun terdaftar lewat email ke satu atau beberapa kamera, agar keluarga atau karyawan bisa ikut memantau.
2. Sebagai Pemilik, saya ingin diberi tahu bila email belum terdaftar, agar bisa meminta orang itu mendaftar dulu.
3. Sebagai Pemilik, saya ingin dicegah mengundang lebih dari 5 Penerima per kamera, agar batasnya jelas.
4. Sebagai Pemilik, saya ingin membatalkan Undangan yang belum dijawab, agar kuota kembali.
5. Sebagai calon Penerima, saya ingin menerima atau menolak Undangan, agar hanya kamera yang saya mau yang muncul.
6. Sebagai Pemilik, saya ingin mencabut akses Penerima kapan saja, agar akses berhenti saat tidak diperlukan.
7. Sebagai Penerima, saya ingin keluar dari akses kamera sendiri, agar daftar saya bersih.
8. Sebagai Penerima, saya ingin melihat live view, Alarm, dan riwayat kamera yang dibagikan, tanpa bisa mengubah pengaturannya, agar saya ikut memantau dengan aman.
9. Sebagai Penerima, saya ingin tahu siapa pemilik kamera yang dibagikan, agar tahu harus menghubungi siapa.

## Keputusan implementasi

- Modul **Berbagi**. Tabel: `berbagi`.
- `POST /shares` dengan `email` + `cameraIds[]` membuat satu baris per kamera berstatus `terkirim`.
  - Email tak terdaftar → 404.
  - Kuota dihitung per kamera dari baris `terkirim` + `aktif`; lebih dari 5 → 409 `SHARE_QUOTA_EXCEEDED` (seluruh permintaan ditolak, tidak sebagian).
- `GET /shares?direction=outgoing|incoming`.
- `POST /shares/{id}/accept` / `decline` oleh calon Penerima.
- `DELETE /shares/{id}`: Pemilik → `dibatalkan` (bila belum diterima) atau `dicabut`; Penerima → `keluar`.
- State: `terkirim → aktif | ditolak | dibatalkan`, lalu `aktif → dicabut | keluar`. `ditolak`, `dibatalkan`, `dicabut`, `keluar` mengembalikan kuota.
- `rights` selalu `[live, alarm, riwayat]` di MVP; tidak ada izin per Penerima.
- Privasi kamera tidak membatasi Penerima: Penerima bisa melihat kamera Privat.
- Penerima tidak memberi Umpan Balik (lihat [04 Alarm & Riwayat](04-alarm-riwayat.md)).

## Keputusan pengujian

- Undangan ke kamera yang sudah punya 5 Penerima aktif/terkirim → 409, tidak ada baris baru.
- Tolak atau batalkan → kuota kembali (undangan ke-5 berikutnya berhasil).
- Penerima `aktif` bisa `POST /cameras/{id}/live`; setelah `dicabut` → 403.
- Penerima tidak bisa melihat `monthlyTotal` kamera.
- Undangan ke email tak terdaftar → 404.

## Di luar lingkup

- Hak per Penerima (mis. hanya Alarm tanpa live).
- Undangan ke email yang belum punya akun (tautan daftar).
- Berbagi ke Tamu tanpa akun.

## Catatan lanjutan

- Prototipe: `user-berbagi.html`.
