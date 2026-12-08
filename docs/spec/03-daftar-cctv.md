# Spec 03 · Daftar CCTV

Bagian dari [Spec Satpamku MVP](README.md).

## Masalah

Setelah kamera aktif, Pemilik perlu memantau, mengubah pengaturan, dan menentukan siapa yang boleh melihat. Pemilik juga kadang butuh bantuan staf, tapi tidak mau staf bisa mengintip kamera pribadinya kapan saja.

## Solusi

- Satu daftar berisi kamera milik sendiri dan kamera yang dibagikan.
- Pemilik bisa membuka live view, mengubah nama/lokasi/RTSP/Model AI, memilih Privasi, menggambar Zona Terlarang, mengatur saklar Perilaku, dan menghapus kamera.
- Untuk bantuan Admin, Pemilik mengirim **Permintaan Bantuan** sekali pakai ([ADR 0003](../adr/0003-akses-admin-ke-kamera-privat.md)).

## User Stories

1. Sebagai Pemilik, saya ingin melihat semua kamera saya beserta status koneksi (Online atau Offline), Model AI aktif, dan Privasi, agar tahu keadaannya sekilas.
2. Sebagai Pemilik atau Penerima, saya ingin memfilter daftar "Semua", "Kamera saya", atau "Dibagikan ke saya", agar cepat menemukan kamera.
3. Sebagai Pemilik, saya ingin membuka live view kamera saya, agar bisa melihat langsung.
4. Sebagai Penerima, saya ingin membuka live view kamera yang dibagikan ke saya, agar bisa ikut memantau.
5. Sebagai Pemilik, saya ingin mengubah nama, lokasi, dan Privasi kamera, agar data dan akses sesuai keadaan.
6. Sebagai Pemilik, saya ingin mengganti URL RTSP dan kredensial yang diuji ulang sebelum disimpan, agar kamera tidak putus karena salah ketik.
7. Sebagai Pemilik, saya ingin menambah Model AI ke kamera aktif dengan tagihan Prorata, agar fitur baru langsung jalan.
8. Sebagai Pemilik, saya ingin menghapus Model AI dan melihat bahwa model itu tetap jalan sampai akhir periode, agar tahu kapan tagihan turun.
9. Sebagai Pemilik, saya ingin dicegah menghapus model terakhir di sebuah kamera, agar setiap kamera tetap punya minimal satu model.
10. Sebagai Pemilik, saya ingin menggambar poligon Zona Terlarang di gambar kamera, agar alarm zona sesuai area yang saya maksud.
11. Sebagai Pemilik tanpa model Zona Terlarang, saya ingin diarahkan menambah model itu dulu, agar tidak menggambar zona yang tidak dipakai.
12. Sebagai Pemilik, saya ingin menyalakan atau mematikan Berlari, Berkeliaran, dan Kerumunan di model Perilaku, agar alarm sesuai kebutuhan tempat saya.
13. Sebagai Pemilik, saya ingin menghapus kamera dengan konfirmasi dan tahu bahwa semua Berbagi-nya ikut dicabut, agar tidak ada akses tersisa.
14. Sebagai Pemilik kamera Privat, saya ingin mengirim Permintaan Bantuan *Live view* dengan catatan, agar Admin bisa memeriksa tanpa saya buka akses permanen.
15. Sebagai Pemilik, saya ingin mengirim Permintaan Bantuan *Atur zona* (semua Privasi), agar Admin bisa menggambarkan zona untuk saya.
16. Sebagai Pemilik kamera Terbatas atau Publik, saya ingin diberi tahu bahwa izin live view tidak perlu, agar tidak bingung.
17. Sebagai Pemilik, saya ingin membatalkan Permintaan Bantuan yang belum dipakai, agar bisa menarik izin kapan saja.
18. Sebagai Pemilik, saya ingin melihat bahwa Permintaan Bantuan sudah dipakai, kapan, dan oleh siapa, agar tahu Admin sudah membantu.
19. Sebagai Penerima, saya ingin tidak melihat tombol edit, hapus, atau bantuan admin di kamera yang dibagikan, agar jelas batas hak saya.

## Keputusan implementasi

- Modul **Kamera**. Tabel: `kamera`, `kamera_model`, `permintaan_bantuan`.
- `GET /cameras?ownership=all|mine|shared`; setiap kamera membawa `role` (pemilik | penerima). Field Pemilik-saja (`monthlyTotal`, `openHelpRequests`) tidak dikirim ke Penerima.
- `PATCH /cameras/{id}` untuk nama, lokasi, Privasi (+ `publicInfo` bila Publik), RTSP (wajib `testToken`), dan `behaviorSwitches`. Perubahan konfigurasi dipublikasikan sebagai `kamera.config` ke worker.
- `PUT /cameras/{id}/zone`: poligon ternormalisasi 0..1, minimal 3 titik; ditolak 409 bila kamera tidak punya model `zona`.
- `POST /cameras/{id}/live` untuk Pemilik dan Penerima: URL WebRTC bertoken pendek. Ditolak 409 bila kamera `dijeda` atau offline.
- `POST /cameras/{id}/models` menerbitkan Tagihan Prorata; model aktif setelah lunas. `DELETE /cameras/{id}/models/{kode}` mengisi `berakhir_pada` = akhir periode; ditolak 409 bila model terakhir.
- `DELETE /cameras/{id}`: kamera berhenti di akhir periode tagihan secara biaya, tetapi pemantauan dan semua Berbagi berhenti saat itu juga; publish `kamera.dihapus`.
- **Permintaan Bantuan:**
  - `POST /cameras/{id}/help-requests` dengan `type` live|zona dan catatan opsional; satu permintaan terbuka per jenis (409 bila ganda).
  - Jenis `live` hanya berguna untuk kamera Privat; UI tidak menawarkannya untuk Terbatas/Publik.
  - State `terbuka → dipakai | dibatalkan`. Dipakai otomatis oleh endpoint admin (lihat [08 Admin](08-admin.md)).
- Matriks akses live view:

| Siapa | Publik | Terbatas | Privat |
|---|---|---|---|
| Pemilik | ✓ | ✓ | ✓ |
| Penerima | ✓ | ✓ | ✓ |
| Admin | ✓ | ✓ | Hanya lewat Permintaan Bantuan |
| Tamu | ✓ (tanpa AI, resolusi rendah) | – | – |

## Keputusan pengujian

- Penerima tidak bisa `PATCH`, `DELETE`, mengatur zona, atau membuat Permintaan Bantuan (403).
- Ganti RTSP tanpa `testToken` ditolak 422.
- Simpan zona di kamera tanpa model `zona` ditolak 409.
- Hapus model → masih tampil sampai `endsAt`, dan tidak ada di Tagihan Bulanan berikutnya.
- Hapus model terakhir ditolak 409.
- Hapus kamera → semua Berbagi berstatus `dicabut`.
- Permintaan Bantuan ganda per jenis ditolak 409; pembatalan setelah dipakai ditolak 409.

## Di luar lingkup

- Jadwal aktif kamera per jam diatur oleh Pemilik (admin hanya menampilkan).
- Ambang sensitivitas per model oleh Pemilik.
- Rekaman 24 jam (hanya klip Alarm yang disimpan).

## Catatan lanjutan

- Prototipe: `user-cctv.html` (modal `#edit-*`, `#detail-*`, `#bantuan-*`, `#hapus-*`).
