# Spec 01 · Akun

Bagian dari [Spec Satpamku MVP](README.md). Keputusan bersama (arsitektur, konvensi API, strategi pengujian) ada di README.

## Masalah

Calon Pemilik perlu akun untuk memasang kamera dan membayar. Mereka ingin mendaftar cepat, termasuk lewat Google. Akun juga harus aman karena terhubung ke kamera dan pembayaran.

## Solusi

- Daftar dengan email dan kata sandi, atau masuk dengan Google.
- Email wajib terverifikasi sebelum bisa checkout kamera.
- Lupa kata sandi diselesaikan dengan kode yang dikirim ke email.
- Profil bisa diubah, kecuali email.

## User Stories

1. Sebagai calon Pemilik, saya ingin mendaftar dengan nama, email, kata sandi, nama tempat, dan tipe akun, agar bisa mulai memasang kamera.
2. Sebagai calon Pemilik, saya ingin mendaftar atau masuk dengan Google, agar tidak perlu mengingat kata sandi baru.
3. Sebagai Pemilik baru lewat Google, saya ingin melengkapi nama tempat dan tipe akun setelah masuk pertama kali, agar profil saya lengkap.
4. Sebagai Pemilik, saya ingin memverifikasi email lewat tautan, agar kamera saya bisa diaktifkan.
5. Sebagai Pemilik, saya ingin mengirim ulang email verifikasi, agar tidak macet kalau email pertama hilang.
6. Sebagai Pemilik, saya ingin mereset kata sandi dengan kode yang dikirim ke email, agar bisa masuk lagi saat lupa.
7. Sebagai Pemilik, saya ingin mengubah nama, nama tempat, dan kata sandi di Profil, agar data saya tetap benar.
8. Sebagai Pemilik, saya ingin menautkan atau melepas akun Google, agar bisa memilih cara masuk.
9. Sebagai Pemilik, saya ingin email akun tidak bisa diubah sendiri, agar akun tidak mudah diambil alih.
10. Sebagai Pemilik yang akunnya di-Suspend, saya ingin diberi tahu alasannya saat masuk, agar tahu apa yang harus dilakukan.

## Keputusan implementasi

- Modul **Auth & Akun**. Tabel: `akun`.
- Token: JWT akses (pendek) + refresh token (bisa dicabut saat logout). Klaim `role` = pemilik | admin.
- Google: klien mengirim Google ID token; server memverifikasi lalu membuat atau menautkan akun berdasarkan email.
  - Akun baru lewat Google mendapat `profileComplete=false` dan wajib melengkapi `placeName` + `accountType` lewat `PATCH /me`.
- Kata sandi minimal 8 karakter di kontrak API (prototipe masih 6).
- Melepas Google ditolak bila akun belum punya kata sandi, supaya akun tidak terkunci.
- `POST /auth/password/forgot` selalu 204, agar tidak membocorkan email mana yang terdaftar.
- Akun `suspend` ditolak saat masuk dengan `ACCOUNT_SUSPENDED`.
- Tipe akun (Perorangan, Toko, Perusahaan) hanya label (asumsi, lihat README).
- Endpoint: `/auth/register`, `/auth/login`, `/auth/google`, `/auth/refresh`, `/auth/logout`, `/auth/verify-email`, `/auth/verify-email/resend`, `/auth/password/forgot`, `/auth/password/reset`, `/me`, `/me/password`, `/me/google`, `/me/devices`.

## Keputusan pengujian

- Daftar → verifikasi email → `GET /me` menunjukkan `emailVerified=true`.
- Masuk Google akun baru → `profileComplete=false` → `PATCH /me` → `true`.
- Lupa kata sandi untuk email tak terdaftar tetap 204.
- Lepas Google tanpa kata sandi ditolak 409.
- Akun suspend tidak bisa masuk (403 `ACCOUNT_SUSPENDED`).
- Refresh token yang sudah logout ditolak 401.

## Di luar lingkup

- Login nomor HP dan OTP SMS.
- Mengubah email sendiri.
- Autentikasi dua faktor.

## Catatan lanjutan

- Prototipe: `user-login.html`, `user-register.html`, `user-verifikasi.html`, `user-lupa-password.html`, `user-profil.html`.
