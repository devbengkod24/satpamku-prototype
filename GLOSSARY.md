# Satpamku

Satpamku adalah layanan CCTV pintar berlangganan: pemilik menghubungkan kamera miliknya, lalu Model AI memantau dan mengirim alarm ke aplikasi.

## Orang

**Pemilik**:
Akun yang mendaftarkan **Kamera**, memilih **Model AI**, dan membayar **Tagihan**.
_Hindari_: pelanggan (di UI), user, owner

**Penerima**:
Akun terdaftar yang diberi akses ke **Kamera** milik orang lain lewat **Berbagi**.
_Hindari_: anggota, member, Share Cam, keluarga

**Tamu**:
Pengunjung tanpa login yang hanya melihat **Kamera** berprivasi **Publik**, tanpa fitur AI.
_Hindari_: guest, publik (untuk orang)

**Admin**:
Staf internal Satpamku yang mengoperasikan sistem. Hanya ada satu peran admin.
_Hindari_: Super Admin, Admin Operasional, Anotator

## Kamera

**Kamera**:
Satu sumber video (RTSP) milik satu **Pemilik**.
_Hindari_: CCTV (untuk entitas), device

**Privasi**:
Tingkat siapa saja yang boleh melihat **Kamera**: **Publik**, **Terbatas**, atau **Privat**. Dipilih oleh **Pemilik**.

**Publik**:
**Privasi** yang membolehkan **Tamu**, **Penerima**, dan **Admin** melihat **Kamera**.

**Terbatas**:
**Privasi** yang membolehkan **Penerima** dan **Admin** melihat **Kamera**, tetapi tidak **Tamu**.
_Hindari_: semi-privat

**Privat**:
**Privasi** yang hanya membolehkan **Pemilik** dan **Penerima**. **Admin** baru boleh membantu lewat **Permintaan Bantuan**.

**Zona Terlarang**:
Area poligon pada gambar **Kamera** yang dipantau oleh **Model AI** Zona.
_Hindari_: Zona Pagar, zona (tanpa konteks)

**Permintaan Bantuan**:
Izin sekali pakai dari **Pemilik** agar **Admin** melihat live view atau mengatur **Zona Terlarang** pada **Kamera** **Privat**.
_Hindari_: request admin, req

## Deteksi

**Model AI**:
Kemampuan deteksi yang dijual per **Kamera** dan punya harga bulanan sendiri.
_Hindari_: detektor, paket, fitur

**Alarm**:
Kejadian yang ditemukan **Model AI** pada sebuah **Kamera**, lengkap dengan klip.
_Hindari_: event (di UI), alert

**Umpan Balik**:
Jawaban **Pemilik** atas sebuah **Alarm**: Benar atau Alarm Palsu.
_Hindari_: validasi, konfirmasi

**Laporan**:
**Umpan Balik** Alarm Palsu yang tampil di panel **Admin** sebagai informasi, tanpa tindak lanjut.
_Hindari_: report, keluhan

## Berbagi

**Berbagi**:
Pemberian akses live view, **Alarm**, dan riwayat sebuah **Kamera** dari **Pemilik** ke **Penerima**.
_Hindari_: share, akses keluarga

**Undangan**:
Tawaran **Berbagi** yang menunggu diterima atau ditolak oleh calon **Penerima**.

## Uang

**Langganan**:
Kumpulan **Kamera** dan **Model AI** aktif milik satu **Pemilik**, ditagih pada satu **Tanggal Tagihan**.
_Hindari_: paket, plan

**Tanggal Tagihan**:
Tanggal bulanan tempat semua **Kamera** milik satu **Pemilik** ditagih bersama.

**Tagihan**:
Permintaan bayar untuk sebuah **Langganan**: Tagihan Bulanan atau Tagihan Prorata.
_Hindari_: invoice (di UI), bill

**Prorata**:
Bagian harga bulanan untuk sisa hari sampai **Tanggal Tagihan** berikutnya.

**Masa Tenggang**:
Hari setelah jatuh tempo **Tagihan** ketika **Kamera** masih berjalan walau belum dibayar.

**Dijeda**:
Keadaan **Kamera** yang berhenti dipantau karena **Tagihan** terlambat dibayar.
_Hindari_: pause, nonaktif

**Suspend**:
Keadaan akun yang dibekukan, baik otomatis karena tunggakan maupun manual oleh **Admin** dengan alasan.
_Hindari_: blokir, banned
