# API Contract Satpamku (MVP)

- Versi: 1.0 (2026-12-08)
- Sumber: [openapi.yaml](openapi.yaml) + prototipe HTML di repo ini (`admin.html`, `guest.html`, `user-*.html`).
- Tanda **[proto]** = endpoint/field yang dibutuhkan prototipe tetapi **belum ada di `openapi.yaml`**. Daftar lengkapnya di [Penyesuaian dari prototipe](#16-penyesuaian-dari-prototipe). Selain yang bertanda [proto], isi dokumen ini sama dengan `openapi.yaml`.
- Istilah mengikuti [GLOSSARY.md](../../GLOSSARY.md). Aturan bisnis ada di [PRD.md](../PRD.md) dan [spec/](../spec/README.md).
- Kontrak dibagi **per repo**, lalu **per modul backend**. Satu modul = satu folder di `apps/ronda-api/src/modules/<modul>/` (route, controller, service, repository).

## Pembagian per repo

| Repo | Isi | Peran di kontrak ini |
|---|---|---|
| [ronda-app](https://github.com/devbengkod24/ronda-app) → `apps/ronda-api` | Express 5 + TypeScript (monorepo pnpm) | **Penyedia** semua endpoint HTTP `/api/v1` (Bagian A). Publish perintah kamera ke NATS, consume `alarm.baru` dan `worker.heartbeat` |
| [ronda-app](https://github.com/devbengkod24/ronda-app) → `apps/ronda-web` | Vite + React + TypeScript | **Klien** HTTP: panel Admin (`/admin/*`) dan peta Tamu (`/public/*`) |
| [worker-ronda](https://github.com/devbengkod24/worker-ronda) | Python (repo masih kosong) | **Tidak punya HTTP.** Bicara lewat NATS + MinIO saja (Bagian B) |
| Aplikasi Flutter Pemilik/Penerima | Belum ada repo | **Klien** HTTP untuk modul Pemilik/Penerima. Prototipe sementara: `user-*.html` di repo ini |

```mermaid
flowchart LR
  FL[Flutter app<br/>Pemilik/Penerima] -->|HTTP /api/v1| API
  WEB[ronda-app/apps/ronda-web<br/>Admin + Tamu] -->|HTTP /api/v1| API
  PG[Payment gateway] -->|webhook| API
  API[ronda-app/apps/ronda-api<br/>Express] <-->|NATS| W[worker-ronda<br/>Python]
  W -->|klip + crop| S3[(MinIO)]
  API -->|presigned URL| S3
```

### Matriks modul × repo

| Modul (Bagian A) | Diimplementasi di | Dipakai oleh |
|---|---|---|
| [Auth](#4-modul-auth) | ronda-api | Flutter, ronda-web (login Admin) |
| [Akun](#5-modul-akun) | ronda-api | Flutter; ronda-web hanya `GET /me` |
| [Beranda](#5a-modul-beranda-proto) **[proto]** | ronda-api | Flutter (`user-beranda.html`) |
| [Katalog](#6-modul-katalog) | ronda-api | Flutter |
| [Kamera](#7-modul-kamera) | ronda-api | Flutter |
| [Permintaan Bantuan](#8-modul-permintaan-bantuan) | ronda-api | Flutter |
| [Billing](#9-modul-billing) | ronda-api | Flutter; `/payments/webhook` oleh payment gateway |
| [Berbagi](#10-modul-berbagi) | ronda-api | Flutter |
| [Alarm](#11-modul-alarm) | ronda-api (+ consumer NATS `alarm.baru`) | Flutter |
| [Publik](#12-modul-publik-tamu) | ronda-api | ronda-web (halaman Tamu) |
| [Admin](#13-modul-admin) | ronda-api (+ consumer NATS `worker.heartbeat`) | ronda-web (panel Admin) |
| [Kontrak NATS](#15-kontrak-nats-antar-proses) (Bagian B) | worker-ronda ↔ ronda-api | – |

## Daftar isi

**Bagian A — ronda-api (HTTP)**

1. [Konvensi umum](#1-konvensi-umum)
2. [Peran dan akses](#2-peran-dan-akses)
3. [Kode galat](#3-kode-galat)
4. [Modul Auth](#4-modul-auth)
5. [Modul Akun](#5-modul-akun)
   - [5a. Modul Beranda [proto]](#5a-modul-beranda-proto)
6. [Modul Katalog](#6-modul-katalog)
7. [Modul Kamera](#7-modul-kamera)
8. [Modul Permintaan Bantuan](#8-modul-permintaan-bantuan)
9. [Modul Billing](#9-modul-billing)
10. [Modul Berbagi](#10-modul-berbagi)
11. [Modul Alarm](#11-modul-alarm)
12. [Modul Publik (Tamu)](#12-modul-publik-tamu)
13. [Modul Admin](#13-modul-admin)
14. [Bentuk data (schema)](#14-bentuk-data-schema)

**Bagian B — worker-ronda (NATS + MinIO)**

15. [Kontrak NATS antar-proses](#15-kontrak-nats-antar-proses)
16. [Penyesuaian dari prototipe](#16-penyesuaian-dari-prototipe)

---

# Bagian A — ronda-api (HTTP)

Repo: `ronda-app/apps/ronda-api`. Semua endpoint di bagian ini diimplementasi di sini.

## 1. Konvensi umum

| Hal | Aturan |
|---|---|
| Base URL | `/api/v1` |
| Format | JSON (`Content-Type: application/json`) |
| Auth | `Authorization: Bearer <accessToken>` (JWT). Klaim `role` = `pemilik` \| `admin` |
| Token | Access token + refresh token. Perbarui lewat `POST /auth/refresh` |
| Uang | Rupiah, **integer** (contoh `35000`) |
| Waktu | ISO 8601 dengan zona waktu (`2026-12-08T10:00:00+07:00`) |
| Tanggal | `YYYY-MM-DD` |
| Pagination | Query `page` (mulai 1, default 1) dan `pageSize` (1–100, default 20) |
| Video | **Tidak lewat API.** `/live` mengembalikan URL bertoken pendek ke MediaMTX. `/clip` mengembalikan presigned URL MinIO |

Bentuk respons daftar berhalaman:

```json
{
  "page": 1,
  "pageSize": 20,
  "total": 57,
  "items": [ ... ]
}
```

## 2. Peran dan akses

| Peran | Cara dapat | Keterangan |
|---|---|---|
| Tamu | Tanpa token | Hanya endpoint `security: []` (Auth publik, `/public/*`, webhook) |
| Pemilik | `role=pemilik` | Pemilik kamera. Bisa ubah kamera, bayar, berbagi, beri Umpan Balik |
| Penerima | `role=pemilik` + Share aktif | Bukan peran token terpisah. Peran ditentukan per kamera (`Camera.role`) |
| Admin | `role=admin` | Hanya satu peran admin di MVP. Semua endpoint `/admin/*` |

Aturan:

- Izin diperiksa di **backend** per rute (middleware per rute, bukan global).
- Aksi admin yang penting dicatat ke **Audit Log** (tulis-saja).

Ringkasan akses kamera:

| Aksi | Pemilik | Penerima | Admin |
|---|:-:|:-:|:-:|
| Lihat detail kamera | ✓ | ✓ | lewat `/admin/cameras` |
| Ubah kamera / zona / model | ✓ | – | zona hanya dengan Permintaan Bantuan `zona` |
| Live view | ✓ | ✓ | Publik/Terbatas: ✓. Privat: wajib Permintaan Bantuan `live` |
| Riwayat Alarm + klip | ✓ | ✓ | – |
| Umpan Balik Alarm | ✓ | – | – |

## 3. Kode galat

Semua galat memakai satu bentuk:

```json
{
  "error": {
    "code": "EMAIL_NOT_VERIFIED",
    "message": "Verifikasi email sebelum menambah kamera."
  }
}
```

| Kode | HTTP | Kapan |
|---|---|---|
| `EMAIL_NOT_VERIFIED` | 403 | Checkout pesanan saat email belum terverifikasi |
| `CONNECTION_TEST_REQUIRED` | 422 | `testToken` tidak ada, salah, atau kedaluwarsa (30 menit) |
| `MODEL_NOT_AVAILABLE` | 422 | Memilih model yang `available=false` (mis. Kebakaran) |
| `SHARE_QUOTA_EXCEEDED` | 409 | Kamera sudah punya 5 Penerima |
| `HELP_REQUEST_REQUIRED` | 403 | Admin membuka kamera Privat / mengubah zona tanpa Permintaan Bantuan terbuka |
| `ACCOUNT_SUSPENDED` | 403 | Login ke akun yang disuspend |
| `HELP_REQUEST_NOT_NEEDED` **[proto]** | 409 | Minta bantuan `live` untuk kamera yang bukan Privat (admin sudah bisa melihat) |
| `MODEL_REQUIRED` **[proto]** | 409 | Aksi butuh model yang belum aktif di kamera (mis. zona tanpa model `zona`) |

Status HTTP umum lainnya: `400` input/token salah, `401` belum login atau kredensial salah, `404` tidak ditemukan, `409` konflik state, `410` klip sudah lewat masa simpan, `429` terlalu sering / batas penonton.

---

## 4. Modul Auth

`apps/ronda-api/src/modules/auth/` · Klien: **Flutter**, **ronda-web** (login Admin)

| Method | Path | Auth | Ringkasan |
|---|---|---|---|
| POST | `/auth/register` | – | Daftar akun Pemilik dengan email |
| POST | `/auth/login` | – | Masuk dengan email + kata sandi |
| POST | `/auth/google` | – | Masuk/daftar dengan Google ID token |
| POST | `/auth/refresh` | – | Tukar refresh token dengan access token baru |
| POST | `/auth/logout` | Bearer | Cabut refresh token sesi ini |
| POST | `/auth/verify-email` | – | Verifikasi email dari token di tautan |
| POST | `/auth/verify-email/resend` | Bearer | Kirim ulang email verifikasi |
| POST | `/auth/password/forgot` | – | Kirim kode reset ke email |
| POST | `/auth/password/reset` | – | Setel kata sandi baru dengan kode |

### POST `/auth/register`

Request:

```json
{
  "name": "Ahmad",
  "email": "ahmad@contoh.id",
  "password": "minimal8karakter",
  "placeName": "Toko Ahmad",
  "accountType": "toko"
}
```

- `accountType`: `perorangan` | `toko` | `perusahaan` (hanya label).
- `201` → **Session**. `409` email sudah terdaftar. `422` input tidak valid.

### Respons Session (register, login, google, refresh)

```json
{
  "accessToken": "eyJ...",
  "refreshToken": "rt_...",
  "expiresIn": 900,
  "account": { "...": "lihat Account" }
}
```

### Catatan endpoint lain

- `POST /auth/login` body `{ email, password }`. `200` Session, `401` salah, `403` `ACCOUNT_SUSPENDED`.
- `POST /auth/google` body `{ idToken }`. Akun baru mendapat `profileComplete=false` dan wajib melengkapi lewat `PATCH /me`.
- `POST /auth/refresh` body `{ refreshToken }`. `200` Session, `401` token tidak valid.
- `POST /auth/logout` → `204`.
- `POST /auth/verify-email` body `{ token }` → `204`, atau `400` token salah/kedaluwarsa.
- `POST /auth/verify-email/resend` → `204`, atau `429` terlalu sering.
- `POST /auth/password/forgot` body `{ email }` → **selalu `204`**, walau email tidak terdaftar (mencegah enumerasi akun).
- `POST /auth/password/reset` body `{ email, code, newPassword }` → `204`, atau `400` kode salah.

## 5. Modul Akun

`apps/ronda-api/src/modules/account/` · Klien: **Flutter**; ronda-web hanya `GET /me`

| Method | Path | Auth | Ringkasan |
|---|---|---|---|
| GET | `/me` | Bearer | Profil akun yang sedang masuk |
| PATCH | `/me` | Bearer | Ubah `name`, `placeName`, `accountType` (email tidak bisa diubah) |
| POST | `/me/password` | Bearer | Ganti kata sandi |
| PUT | `/me/google` | Bearer | Tautkan akun Google |
| DELETE | `/me/google` | Bearer | Lepas akun Google |
| POST | `/me/devices` | Bearer | Daftarkan token FCM untuk push Alarm |

- `POST /me/password` body `{ currentPassword?, newPassword }`. `currentPassword` wajib bila akun sudah punya kata sandi. `204` / `401`.
- `PUT /me/google` body `{ idToken }`. `204`, atau `409` Google sudah tertaut ke akun lain.
- `DELETE /me/google` → `204`, atau `409` bila akun belum punya kata sandi (agar tidak terkunci).
- `POST /me/devices` body `{ fcmToken, platform: android|ios|web }` → `204`.

## 5a. Modul Beranda [proto]

`apps/ronda-api/src/modules/dashboard/` · Klien: **Flutter** (`user-beranda.html`)

| Method | Path | Akses | Ringkasan |
|---|---|---|---|
| GET | `/dashboard?range=24h\|7d` | Pemilik/Penerima | Data halaman Beranda dalam satu panggilan |

Respons `200` (usulan):

```json
{
  "cameras": { "online": 2, "total": 3 },
  "alarms24h": 5,
  "monthlyTotal": 375000,
  "activeRecipients": 2,
  "alarmsByModel": [ { "modelCode": "zona", "count": 13 }, { "modelCode": "vadclip", "count": 9 } ],
  "peakHours": { "from": "22:00", "to": "02:00" },
  "alarmsByCamera": [ { "cameraId": "C-101", "cameraName": "Kasir", "role": "pemilik", "count": 15 } ],
  "accuracy": 0.81,
  "attention": [
    { "type": "camera_offline", "cameraId": "C-103" },
    { "type": "alarms_unreviewed", "count": 4 },
    { "type": "share_invite", "count": 1 },
    { "type": "invoice_due", "invoiceId": "INV-2026-1201", "dueDate": "2026-12-10" }
  ]
}
```

- `range` hanya memengaruhi `alarmsByModel` dan `peakHours` (tab "7 Hari / 24 Jam").
- `alarmsByCamera` selalu 7 hari.
- `accuracy` = Umpan Balik `benar` ÷ semua Umpan Balik. Rumus final **[TERBUKA]**.
- `monthlyTotal` dan `activeRecipients` hanya terisi untuk Pemilik.
- Statistik dihitung di database, bukan di klien.
- Badge menu (alarm belum ditinjau, undangan masuk, "H-3" tagihan) diambil dari `attention`.

## 6. Modul Katalog

`apps/ronda-api/src/modules/catalog/` · Klien: **Flutter**

| Method | Path | Auth | Ringkasan |
|---|---|---|---|
| GET | `/models` | Bearer | Katalog Model AI dan harga berlaku |

Respons `200`:

```json
[
  { "code": "zona", "name": "Zona Terlarang", "description": "...", "price": 35000, "available": true },
  { "code": "kebakaran", "name": "Kebakaran", "description": "...", "price": 45000, "available": false }
]
```

- `code`: `zona` | `perilaku` | `vadclip` | `tebak_pelaku` | `kebakaran`.
- `price`: Rp per kamera per bulan (harga contoh, belum final).
- `available=false` ditampilkan sebagai "segera hadir".

## 7. Modul Kamera

`apps/ronda-api/src/modules/camera/` · Klien: **Flutter** · Efek ke worker-ronda: publish `kamera.config` saat zona, saklar Perilaku, atau model berubah

| Method | Path | Akses | Ringkasan |
|---|---|---|---|
| GET | `/cameras?ownership=all\|mine\|shared` | Pemilik/Penerima | Kamera milik saya dan yang dibagikan ke saya |
| POST | `/cameras/test-connection` | Bearer | Tes koneksi RTSP, menghasilkan `testToken` |
| GET | `/cameras/{cameraId}` | Pemilik/Penerima | Detail kamera |
| PATCH | `/cameras/{cameraId}` | Pemilik | Ubah nama, lokasi, Privasi, RTSP, saklar Perilaku |
| DELETE | `/cameras/{cameraId}` | Pemilik | Hapus kamera; semua Berbagi ikut dicabut |
| PUT | `/cameras/{cameraId}/zone` | Pemilik | Simpan poligon Zona Terlarang |
| POST | `/cameras/{cameraId}/live` | Pemilik/Penerima | Minta URL live view |
| GET | `/cameras/{cameraId}/snapshot` **[proto]** | Pemilik/Penerima | Presigned URL snapshot berkala untuk pratinjau kartu kamera |
| POST | `/cameras/{cameraId}/models` | Pemilik | Tambah Model AI; membuat Tagihan Prorata |
| DELETE | `/cameras/{cameraId}/models/{modelCode}` | Pemilik | Jadwalkan penghapusan model di akhir periode |

### POST `/cameras/test-connection`

Request (**RtspInput**):

```json
{ "url": "rtsp://192.168.1.10:554/stream1", "username": "admin", "password": "***" }
```

Respons `200`:

```json
{ "ok": true, "resolution": "1920x1080", "fps": 15, "testToken": "tt_..." }
```

```json
{ "ok": false, "reason": "Tidak bisa terhubung ke kamera (timeout)." }
```

- `testToken` berlaku **30 menit** dan terikat ke URL + kredensial.
- Wajib disertakan saat `POST /orders` dan saat mengganti RTSP lewat `PATCH /cameras/{id}`.
- `password` bersifat **write-only**: tidak pernah dikembalikan di respons mana pun. Disimpan terenkripsi.

### PATCH `/cameras/{cameraId}`

Semua field opsional:

```json
{
  "name": "Pintu Depan",
  "location": "Lantai 1",
  "privacy": "publik",
  "publicInfo": { "category": "usaha", "area": "Semarang Tengah", "lat": -6.98, "lng": 110.41 },
  "rtsp": { "url": "rtsp://...", "username": "admin", "password": "***", "testToken": "tt_..." },
  "behaviorSwitches": { "berlari": true, "berkeliaran": true, "kerumunan": false }
}
```

- `publicInfo` wajib bila `privacy = publik`.
- Ganti `rtsp` tanpa `testToken` valid → `422 CONNECTION_TEST_REQUIRED`.
- Bukan Pemilik → `403`.

### DELETE `/cameras/{cameraId}`

- `204`. Tagihan turun **mulai periode berikutnya**, tanpa refund.

### PUT `/cameras/{cameraId}/zone`

```json
{ "polygon": [[0.1, 0.2], [0.6, 0.2], [0.6, 0.9], [0.1, 0.9]] }
```

- Minimal 3 titik. Koordinat ternormalisasi `0..1` terhadap lebar/tinggi gambar.
- `409 MODEL_REQUIRED` bila kamera tidak punya model `zona`.

### POST `/cameras/{cameraId}/live`

Respons `200` (**LiveUrl**):

```json
{ "url": "https://media.satpamku.id/...?...", "protocol": "webrtc", "expiresAt": "2026-12-08T10:05:00+07:00" }
```

- `409` bila kamera dijeda atau offline.

### GET `/cameras/{cameraId}/snapshot` [proto]

- Halaman Daftar CCTV memakai **snapshot berkala**, bukan live, untuk pratinjau. Live baru dibuka saat "Putar Live".
- `200 { "url", "takenAt", "expiresAt" }`. `404` bila belum ada snapshot (kamera offline sejak awal).
- Snapshot ditulis worker-ronda ke MinIO.

### Alur modal "Edit kamera" (prototipe)

Modal menampilkan nama, lokasi, Privasi, RTSP baru (opsional), dan checkbox Model AI sekaligus. Klien memecahnya menjadi beberapa panggilan:

1. RTSP diisi → `POST /cameras/test-connection`, lalu sertakan `testToken`.
2. `PATCH /cameras/{id}` untuk nama, lokasi, Privasi, RTSP.
3. Model baru dicentang → `POST /cameras/{id}/models` (Tagihan Prorata).
4. Model dihapus centangnya → `DELETE /cameras/{id}/models/{code}` (berlaku periode berikutnya).

### POST `/cameras/{cameraId}/models`

```json
{ "modelCodes": ["vadclip", "tebak_pelaku"] }
```

- `201` → **Invoice** prorata. Model aktif **setelah lunas**.
- `422 MODEL_NOT_AVAILABLE`.

### DELETE `/cameras/{cameraId}/models/{modelCode}`

- `200` → **CameraModel** dengan `endsAt` terisi. Model tetap jalan sampai `endsAt`.
- `409` bila ini satu-satunya model aktif (minimal 1 model per kamera).

## 8. Modul Permintaan Bantuan

`apps/ronda-api/src/modules/help-request/` · Klien: **Flutter** — Pemilik memberi izin **sekali pakai** ke Admin.

| Method | Path | Akses | Ringkasan |
|---|---|---|---|
| GET | `/cameras/{cameraId}/help-requests` | Pemilik | Riwayat Permintaan Bantuan |
| POST | `/cameras/{cameraId}/help-requests` | Pemilik | Buka permintaan (`live` atau `zona`) |
| DELETE | `/cameras/{cameraId}/help-requests/{requestId}` | Pemilik | Batalkan permintaan yang belum dipakai |

- `POST` body `{ "type": "live" | "zona", "note": "maks 500 karakter" }` → `201` **HelpRequest** (`state=terbuka`).
- `409` bila sudah ada permintaan terbuka dengan jenis sama.
- **[proto]** `409 HELP_REQUEST_NOT_NEEDED` bila `type=live` dan kamera bukan Privat (Publik/Terbatas sudah bisa dilihat admin).
- **[proto]** `409 MODEL_REQUIRED` bila `type=zona` dan kamera belum punya model `zona`.
- `DELETE` → `204`, atau `409` bila sudah `dipakai`.
- Siklus state: `terbuka` → `dipakai` (oleh Admin) atau `dibatalkan` (oleh Pemilik).

## 9. Modul Billing

`apps/ronda-api/src/modules/billing/` · Klien: **Flutter**; webhook oleh **payment gateway** · Efek ke worker-ronda: publish `kamera.aktif` saat Tagihan lunas — model harga **per model per kamera**, tanpa biaya dasar ([ADR 0001](../adr/0001-harga-per-model-per-kamera.md)).

| Method | Path | Auth | Ringkasan |
|---|---|---|---|
| POST | `/orders?dryRun=true\|false` | Pemilik | Checkout tambah kamera, hitung Prorata, terbitkan Tagihan |
| GET | `/subscription` | Pemilik | Langganan saya |
| GET | `/invoices` | Pemilik | Daftar Tagihan (berhalaman) |
| GET | `/invoices/{invoiceId}` | Pemilik | Detail Tagihan per kamera per model |
| POST | `/invoices/{invoiceId}/payments` | Pemilik | Buat pembayaran (QRIS, VA, e-wallet) |
| GET | `/payments/{paymentId}` | Pemilik | Cek status pembayaran |
| POST | `/payments/webhook` | – (tanda tangan gateway) | Callback payment gateway |

### POST `/orders`

Request:

```json
{
  "cameras": [
    {
      "name": "Pintu Depan",
      "location": "Lantai 1",
      "privacy": "privat",
      "rtsp": { "url": "rtsp://...", "username": "admin", "password": "***" },
      "testToken": "tt_...",
      "modelCodes": ["zona", "vadclip"]
    }
  ]
}
```

Syarat (dicek berurutan):

1. Email terverifikasi → kalau belum, `403 EMAIL_NOT_VERIFIED`.
2. Setiap kamera punya `testToken` valid → kalau tidak, `422 CONNECTION_TEST_REQUIRED`.
3. Minimal 1 model per kamera.
4. Semua model tersedia → kalau tidak, `422 MODEL_NOT_AVAILABLE`.

Respons:

- `dryRun=true` → `200` **Invoice** simulasi untuk layar Ringkasan. Tidak menyimpan apa pun.
  - **[proto]** Layar Ringkasan juga butuh objek `summary`:

```json
{
  "scenario": "prorata_tengah_periode",
  "newCamerasMonthly": 160000,
  "currentCameras": 3,
  "currentMonthlyTotal": 375000,
  "remainingDays": 17,
  "periodDays": 31,
  "payNow": 87742,
  "nextBillingDate": "2027-01-01",
  "nextMonthlyTotal": 535000,
  "billingDay": 1
}
```

  - `scenario` **[proto]**: `pesanan_pertama` (pelanggan baru, bayar 1 bulan penuh; tanggal tagihan = hari ini), `prorata_tengah_periode`, atau `prorata_plus_bulan_berikut` (dekat akhir periode: prorata sisa hari + periode berikutnya dalam satu Tagihan, memakai item `kind=periode_berikutnya`).
- `dryRun=false` → `201`:

```json
{ "invoice": { "...": "Invoice" }, "cameras": [ { "...": "Camera, state=menunggu_pembayaran" } ] }
```

- Kamera dibuat dengan state `menunggu_pembayaran` dan menjadi `aktif` saat Tagihan lunas. Tidak ada review manual Admin ([ADR 0002](../adr/0002-aktivasi-tanpa-review-admin.md)).

### Rumus Prorata

```
amount = floor(monthlyPrice × days ÷ periodDays)
```

- Satu akun punya satu tanggal tagihan (`billingDay`).
- Tambah kamera/model di tengah periode → Tagihan `prorata` saat itu juga.
- Periode berikutnya semua ikut Tagihan `bulanan`.
- Penurunan (hapus kamera/model) berlaku periode berikutnya, tanpa refund.

### POST `/invoices/{invoiceId}/payments`

```json
{ "method": "va", "channel": "bca" }
```

- `method`: `qris` | `va` | `ewallet`.
- `channel`: `bca` | `bni` | `bri` | `mandiri` (VA) atau `gopay` | `ovo` | `dana` | `shopeepay` (e-wallet).
- `201` → **Payment** berisi `qrString` (QRIS), `vaNumber` (VA), atau `deeplink` (e-wallet). QRIS berlaku 15 menit.
- `409` bila Tagihan sudah lunas.

### GET `/payments/{paymentId}`

- Dipoll oleh tombol "Saya sudah bayar". `state`: `menunggu` | `berhasil` | `gagal` | `kedaluwarsa`.

### POST `/payments/webhook`

- Diverifikasi dengan tanda tangan gateway (Midtrans atau Xendit, **belum dipilih**). `401` bila tanda tangan salah.
- **Idempoten** per referensi gateway: callback ganda tidak boleh melunasi dua kali.

## 10. Modul Berbagi

`apps/ronda-api/src/modules/share/` · Klien: **Flutter**

| Method | Path | Akses | Ringkasan |
|---|---|---|---|
| GET | `/shares?direction=outgoing\|incoming` | Bearer | Berbagi keluar (saya Pemilik) atau masuk (saya Penerima) |
| POST | `/shares` | Pemilik | Kirim Undangan ke akun terdaftar |
| POST | `/shares/{shareId}/accept` | Penerima | Terima Undangan |
| POST | `/shares/{shareId}/decline` | Penerima | Tolak Undangan (kuota kembali) |
| DELETE | `/shares/{shareId}` | Pemilik/Penerima | Akhiri Berbagi |
| PUT | `/shares/recipients/{recipientId}` **[proto]** | Pemilik | "Atur akses": ganti daftar kamera untuk satu Penerima |

- `POST /shares` body `{ "email": "...", "cameraIds": ["C-101", "C-102"] }` → `201` array **Share** (satu per kamera).
  - `404` email belum terdaftar.
  - `409 SHARE_QUOTA_EXCEEDED` (maks **5 Penerima per kamera**).
- `DELETE /shares/{id}` → `204`. State akhir tergantung pelaku:
  - Pemilik sebelum diterima → `dibatalkan`;
  - Pemilik setelah aktif → `dicabut`;
  - Penerima → `keluar`.
- Hak Penerima di MVP selalu `live`, `alarm`, `riwayat`.
- **[proto]** `PUT /shares/recipients/{recipientId}` body `{ "cameraIds": ["C-101", "C-102"] }` → `200` array **Share**. Kamera baru mendapat Undangan, kamera yang dihapus dari daftar menjadi `dicabut`. Kuota 5 tetap berlaku.
- **[proto]** Halaman Berbagi menampilkan tabel **per Penerima** (bukan per Share). Klien mengelompokkan `GET /shares?direction=outgoing` berdasarkan `recipientEmail`.

## 11. Modul Alarm

`apps/ronda-api/src/modules/alarm/` · Klien: **Flutter** — juga berisi consumer NATS `alarm.baru` (dari worker-ronda) dan pengirim push FCM.

| Method | Path | Akses | Ringkasan |
|---|---|---|---|
| GET | `/alarms` | Pemilik/Penerima | Riwayat Alarm (berhalaman) |
| GET | `/alarms/{alarmId}` | Pemilik/Penerima | Detail Alarm |
| GET | `/alarms/{alarmId}/clip?download=false` | Pemilik/Penerima | Presigned URL klip .mp4 |
| POST | `/alarms/{alarmId}/feedback` | Pemilik | Umpan Balik (final) |

- Filter `GET /alarms`: `ownership` (`all|mine|shared`), `cameraId`, `modelCode`, `from`, `to`, `page`, `pageSize`.
- **[proto]** Filter tambahan:
  - `category` (mis. `berlari`, `berkeliaran`, `kerumunan`) untuk pilihan "Perilaku · Berlari" dst.;
  - `reviewed=false` untuk "alarm belum ditinjau" (Alarm milik saya tanpa Umpan Balik).
- `GET /clip` → `200 { "url", "expiresAt" }`. `410` bila klip lewat masa simpan (asumsi 7 hari).
- `POST /feedback` body `{ "verdict": "benar" | "palsu", "note": "maks 500" }` → `201` **Feedback**.
  - `403` bukan Pemilik. `409` Umpan Balik sudah ada (final, tidak bisa diubah).
  - `palsu` otomatis muncul sebagai **Laporan** di Admin.

## 12. Modul Publik (Tamu)

`apps/ronda-api/src/modules/public/` · Klien: **ronda-web** (halaman Tamu) — tanpa login.

| Method | Path | Ringkasan |
|---|---|---|
| GET | `/public/cameras?category=&q=&bbox=` | Kamera Publik untuk peta Tamu |
| POST | `/public/cameras/{cameraId}/live` | URL HLS resolusi rendah tanpa AI |

- `bbox` = `minLng,minLat,maxLng,maxLat`.
- **[proto]** `near=lat,lng` untuk "CCTV terdekat": hasil diurutkan dari yang terdekat dan menambah field `distanceM`. Posisi Tamu tidak disimpan.
- `category`: `jalan` | `usaha` | `kesehatan` | `perumahan` | `gudang` | `ibadah`.
- Live: `404` bila kamera bukan Publik, `429` bila batas penonton tercapai.

## 13. Modul Admin

`apps/ronda-api/src/modules/admin/` · Klien: **ronda-web** (panel Admin) · Data server dari consumer NATS `worker.heartbeat` — semua endpoint wajib `role=admin`. Aksi bertanda **(audit)** ditulis ke Audit Log.

| Method | Path | Ringkasan |
|---|---|---|
| GET | `/admin/summary` | Ringkasan: kamera terdaftar, alarm terkirim 24 jam, Laporan masuk 24 jam, beban GPU per server |
| GET | `/admin/reports` | Laporan (Umpan Balik `palsu`), hanya informasi |
| GET | `/admin/users?q=&status=` | Daftar akun Pemilik |
| POST | `/admin/users/{userId}/suspend` | Suspend akun **(audit)** |
| POST | `/admin/users/{userId}/activate` | Aktifkan kembali akun **(audit)** |
| GET | `/admin/cameras/owners?q=` **[proto]** | CCTV Terdaftar tingkat 1: daftar pengguna yang punya kamera |
| GET | `/admin/cameras?ownerId=&privacy=&connection=` | CCTV Terdaftar tingkat 2: kamera milik satu pengguna |
| POST | `/admin/cameras/{cameraId}/live` | Live view oleh Admin **(audit)** |
| PUT | `/admin/cameras/{cameraId}/zone` | Atur Zona Terlarang atas Permintaan Bantuan `zona` **(audit)** |
| GET | `/admin/servers` | Daftar server + telemetri terakhir |
| POST | `/admin/servers` | Tambah device **(audit)** |
| POST | `/admin/servers/{serverId}/drain` | Drain server; scheduler memindahkan kamera **(audit)** |
| GET | `/admin/pricing` | Harga berlaku per Model AI |
| PUT | `/admin/pricing/{modelCode}` | Ubah harga **(audit)** |
| GET | `/admin/pricing/history` | Riwayat perubahan harga |
| GET | `/admin/audit-logs?action=&actorId=&from=&to=` | Audit Log (hanya baca) |

### Detail penting

- **Suspend** body `{ "reason": "tagihan_belum_dibayar" | "pelanggaran_ketentuan" | "permintaan_pemilik" | "lainnya", "note": "..." }`. `note` wajib bila `reason = lainnya`.
- **Live view Admin**:
  - Privasi Publik/Terbatas: selalu boleh.
  - Privasi Privat: wajib ada Permintaan Bantuan `live` yang `terbuka`, lalu permintaan itu langsung menjadi `dipakai`. Tanpa itu → `403 HELP_REQUEST_REQUIRED`.
- **Zona Admin**: berlaku untuk semua Privasi, tetapi wajib Permintaan Bantuan `zona` terbuka.
- **Tambah device** body `{ "name", "kind": "gpu"|"cpu", "runtime": "tensorrt"|"openvino", "capacity": 8, "autoAccept": true }` → `201` **Server**.
  - **[proto]** Field tambahan dari form: `gpuModel` (mis. `RTX 4090 24 GB`, hanya `kind=gpu`) dan `host` (IP/host internal, mis. `10.0.0.14`).
  - **[proto]** Respons menambah `joinCommand`: perintah join **sekali pakai** untuk dijalankan di node baru. Hanya ditampilkan sekali dan tidak dicatat di Audit Log.
- **Drain** → `202`. Server menjadi `drain` dan kamera dipindah otomatis ([ADR 0004](../adr/0004-satu-kamera-satu-worker-gpu.md)).
- **Ubah harga** body `{ "price": 40000, "reason": "..." }` → `200` **PriceChange**. Berlaku mulai **Tagihan berikutnya** per akun.
  - **[proto]** Form punya input tanggal "Berlaku mulai", jadi body menambah `effectiveFrom` (tanggal). Tagihan yang terbit sebelum tanggal itu tidak berubah.
  - **[proto]** Form menyimpan beberapa model sekaligus dengan satu alasan. Usulan: `PUT /admin/pricing` body `{ "items": [{ "modelCode", "price" }], "effectiveFrom", "reason" }`. Alternatif: klien memanggil `PUT /admin/pricing/{modelCode}` per model.
- **[proto] `GET /admin/summary`** respons:

```json
{
  "registeredCameras": 148,
  "alarmsSent24h": 312,
  "reports24h": 6,
  "latestReports": [ { "...": "Report, maks 4" } ],
  "gpuLoad": [ { "serverId": "gpu-node-01", "hardware": "RTX 4090 · 24 GB", "cameras": 18, "capacity": 24, "avg1h": 75, "avg24h": 68, "avg7d": 64 } ]
}
```

  `alarms24h` → `alarmsSent24h` dan `openReports` → `reports24h` mengikuti label prototipe. Laporan hanya informasi, tanpa status terbuka/selesai.
- **[proto] `GET /admin/cameras/owners`** item: `ownerId`, `placeName`, `ownerName`, `cameraCount`, `privacyCounts` (`{ "publik": 1, "terbatas": 3, "privat": 0 }`), `openHelpRequests` (jumlah), `accountStatus`.
- Nilai `action` di Audit Log: `live_view`, `ubah_zona`, `ubah_harga`, `suspend`, `aktifkan`, `drain`, `tambah_device`, `pindah_kamera`.

---

## 14. Bentuk data (schema)

Ringkasan field utama. Detail lengkap ada di `components.schemas` pada `openapi.yaml`.

### Enum

| Nama | Nilai |
|---|---|
| AccountType | `perorangan`, `toko`, `perusahaan` |
| AccountStatus | `aktif`, `suspend` |
| Privacy | `publik`, `terbatas`, `privat` (default `privat`) |
| ModelCode | `zona`, `perilaku`, `vadclip`, `tebak_pelaku`, `kebakaran` |
| PaymentMethod | `qris`, `va`, `ewallet` |
| HelpRequestType | `live`, `zona` |
| Camera.state | `menunggu_pembayaran`, `aktif`, `dijeda`, `dibatalkan` |
| Invoice.kind | `bulanan`, `prorata` |
| Invoice.state | `terbit`, `terlambat`, `lunas`, `kedaluwarsa` |
| Payment.state | `menunggu`, `berhasil`, `gagal`, `kedaluwarsa` |
| Subscription.status | `aktif`, `tenggang`, `dijeda`, `suspend` |
| Share.state | `terkirim`, `aktif`, `ditolak`, `dibatalkan`, `dicabut`, `keluar` |
| HelpRequest.state | `terbuka`, `dipakai`, `dibatalkan` |
| Server.state | `aktif`, `drain`, `offline` |

### Account

`id`, `name`, `email`, `emailVerified`, `placeName`, `accountType`, `googleLinked`, `hasPassword`, `profileComplete`, `role` (`pemilik`|`admin`), `status`.

### Camera

`id`, `name`, `location`, `role` (peran saya: `pemilik`|`penerima`), `ownerName` (hanya untuk Penerima), `state`, `connection` (`online`|`offline`), `resolution`, `fps`, `privacy`, `publicInfo`, `models[]` (**CameraModel**), `behaviorSwitches`, `zone` (atau `null`), `monthlyTotal` (hanya untuk Pemilik), `openHelpRequests[]`.

- **[proto]** `uptimeHours`, `lastSeenAt` ("Terakhir aktif 27 menit lalu"), `snapshotUrl`.

Kredensial RTSP **tidak pernah** dikembalikan.

### CameraModel

`code`, `price`, `activeSince` (tanggal), `endsAt` (tanggal atau `null`; terisi bila dijadwalkan dihapus).

### Invoice dan InvoiceItem

- Invoice: `id` (mis. `INV-2026-1201`), `kind`, `periodStart`, `periodEnd`, `dueDate`, `state`, `paidAt`, `total`, `items[]`.
  - **[proto]** `issuedAt` ("Terbit 1 Desember") dan `cameraCount` ("Bulanan · 3 kamera").
- InvoiceItem: `cameraId`, `cameraName`, `modelCode`, `monthlyPrice`, `days`, `periodDays`, `amount`, `kind` (`bulanan`|`prorata`|`periode_berikutnya`).

### Payment

`id`, `invoiceId`, `method`, `channel`, `state`, `amount`, `expiresAt`, dan salah satu dari `qrString` / `vaNumber` / `deeplink`.

### Subscription

`billingDay` (1–31), `nextBillingDate`, `monthlyTotal`, `nextMonthlyTotal` (setelah perubahan terjadwal), `status`, `cameras[]`, `unpaidInvoices[]`.

### Alarm

`id` (mis. `E-9020`), `cameraId`, `cameraName`, `role`, `modelCode`, `category` (mis. `perkelahian`, `masuk_zona`, `berkeliaran`), `occurredAt`, `clipSeconds`, `clipExpiresAt`, `thumbnailUrl`, `suspect` (`trackId`, `cropUrl`; hanya bila Tebak Pelaku aktif), `feedback` (atau `null`), `canGiveFeedback`.

### Lainnya

- **Share**: `id`, `cameraId`, `cameraName`, `ownerName`, `recipientEmail`, `recipientName`, `state`, `rights[]`, `createdAt`.
- **HelpRequest**: `id`, `cameraId`, `type`, `note`, `state`, `createdAt`, `usedBy`, `usedAt`.
- **PublicCamera**: `id`, `name`, `ownerName`, `area`, `category`, `lat`, `lng`, `connection`.
- **AdminUser**: `id`, `name`, `email`, `placeName`, `accountType`, `status`, `suspendSource` (`otomatis`|`admin`|`null`), `suspendReason`, `cameraCount`, `monthlyTotal`, `createdAt`.
- **AdminCamera**: `id`, `ownerId`, `ownerName`, `name`, `privacy`, `state`, `connection`, `fps`, `reconnects24h`, `lastFrameAt`, `models[]`, `openHelpRequests[]`, `canLiveView`, `canEditZone`.
  - **[proto]** `location`, `monthlyTotal` ("Tagihan kamera Rp/bulan"), `activeSchedule` ("Jadwal aktif 18:00–07:00"; asal datanya **[TERBUKA]**, belum ada di aplikasi Pemilik).
- **Server**: `id`, `name`, `kind`, `runtime`, `state`, `utilization` (%), `vramUsedGb`, `vramTotalGb`, `temperatureC`, `cameras`, `capacity`, `latencyMs`.
  - **[proto]** `hardware` (mis. `RTX 4090 · 24 GB`), `host`, `lastHeartbeatAt`, `health` (`sehat`|`hampir_penuh`).
- **AiModel (admin) [proto]**: tambah `runsOn` (`cpu`|`gpu`), `cameraCount` ("Dipakai N kamera"), `nextPrice` dan `nextPriceFrom` (harga terjadwal).
- **Report [proto]**: tambah `id` (mis. `R-118`).
- **PriceChange**: `modelCode`, `oldPrice`, `newPrice`, `reason`, `effectiveFrom`, `changedBy`, `changedAt`.
- **AuditEntry**: `id`, `at`, `actorId` (`null` = sistem), `actorName`, `role` (`admin`|`sistem`), `action`, `object`, `note`.

---

# Bagian B — worker-ronda (NATS + MinIO)

Repo: [worker-ronda](https://github.com/devbengkod24/worker-ronda) (Python, masih kosong).

- worker-ronda **tidak membuka endpoint HTTP**. Heartbeat dan telemetri lewat NATS, bukan HTTP.
- Video masuk dari MediaMTX (substream), bukan lewat ronda-api.
- Klip dan crop pelaku ditulis langsung ke MinIO. ronda-api hanya membuat presigned URL dari `klip_key` / `crop_key`.
- **[proto]** Snapshot berkala per kamera juga ditulis worker-ronda ke MinIO (untuk `GET /cameras/{id}/snapshot`). Interval dan kunci objeknya **[TERBUKA]**.

## 15. Kontrak NATS antar-proses

Sumber: [spec/README.md](../spec/README.md#kontrak-antar-proses-nats).

| Subjek | Publisher | Subscriber | Isi | Dipicu oleh |
|---|---|---|---|---|
| `kamera.aktif` | ronda-api (Billing) | worker-ronda (Scheduler) | Tempatkan kamera ke worker | Tagihan lunas (`/payments/webhook`) |
| `kamera.dijeda` | ronda-api (Billing/Admin) | worker-ronda (Scheduler) | Lepas kamera dari worker | Telat bayar, suspend akun |
| `kamera.dihapus` | ronda-api (Kamera) | worker-ronda (Scheduler) | Lepas kamera permanen | `DELETE /cameras/{id}` |
| `kamera.config` | ronda-api (Kamera) | worker-ronda (Worker) | Model AI aktif, saklar Perilaku, poligon zona, ambang | `PATCH /cameras/{id}`, `PUT .../zone`, model aktif/berakhir |
| `worker.heartbeat` | worker-ronda (Worker) | worker-ronda (Scheduler), ronda-api (Admin) | Koneksi, FPS, reconnect, frame terakhir, util GPU, VRAM, suhu | Berkala |
| `alarm.baru` | worker-ronda (Worker) | ronda-api (Alarm) | `kamera_id`, model, kategori, waktu, `klip_key`, `crop_key`, `track_id` | Deteksi kejadian |

Data dari `worker.heartbeat` dipakai ronda-api untuk:

- `GET /admin/summary` (beban GPU);
- `GET /admin/servers` (telemetri server);
- `GET /admin/cameras` dan `Camera.connection` / `fps` (status kamera).

### Celah yang belum ada di kontrak NATS [TERBUKA]

Endpoint berikut butuh kerja sama dengan worker-ronda, tetapi subjek NATS-nya belum didefinisikan di spec:

| Endpoint ronda-api | Butuh dari worker-ronda | Usulan |
|---|---|---|
| `POST /cameras/test-connection` | Siapa yang membuka RTSP dan membaca resolusi/FPS? | ronda-api langsung (ffprobe), atau request-reply NATS ke worker |
| `POST /admin/servers` | Scheduler perlu tahu ada device baru | Simpan di DB; worker baru mendaftar lewat heartbeat |
| `POST /admin/servers/{id}/drain` | Scheduler memindahkan kamera | Subjek baru, mis. `server.drain` |
| Scheduler | Apakah Scheduler ada di repo worker-ronda atau repo terpisah? | Belum diputuskan |

---

## 16. Penyesuaian dari prototipe

Hasil perbandingan kontrak dengan prototipe HTML (2026-12-08). Semua butir **[proto]** di atas masih usulan dan perlu dimasukkan ke `openapi.yaml` setelah disetujui tim.

| Halaman | Kebutuhan di prototipe | Perubahan kontrak |
|---|---|---|
| `user-beranda.html` | Kartu statistik, grafik alarm per model, jam rawan, alarm per kamera, akurasi, "Perlu Perhatian" | Endpoint baru `GET /dashboard` |
| `user-cctv.html` | Pratinjau snapshot berkala, uptime, "terakhir aktif" | `GET /cameras/{id}/snapshot`; field `uptimeHours`, `lastSeenAt`, `snapshotUrl` |
| `user-cctv.html` | Minta bantuan live "Tidak perlu" untuk kamera Terbatas; zona butuh model Zona | Galat `HELP_REQUEST_NOT_NEEDED`, `MODEL_REQUIRED` |
| `user-cctv.html` | Satu modal edit untuk data, RTSP, dan model | Dipetakan ke panggilan yang sudah ada (lihat alur modal) |
| `user-paket.html` | Ringkasan 3 skenario (pesanan pertama, prorata, prorata + bulan berikut) | `summary` + `scenario` di respons `dryRun` |
| `user-paket.html` | "Terbit", "Bulanan · 3 kamera" di riwayat tagihan | Field `issuedAt`, `cameraCount` di Invoice |
| `user-riwayat.html` | Filter "Perilaku · Berlari/Berkeliaran/Kerumunan" | Query `category` |
| `user-beranda.html` | "4 alarm belum ditinjau" | Query `reviewed=false` |
| `user-berbagi.html` | Tabel per Penerima + tombol "Atur akses" | `PUT /shares/recipients/{recipientId}` |
| `guest.html` | "CCTV terdekat" | Query `near=lat,lng` + field `distanceM` |
| `admin.html` Ringkasan | "Alarm terkirim (24 jam)", "Laporan masuk (24 jam)", 4 laporan terbaru | Field `alarmsSent24h`, `reports24h`, `latestReports` |
| `admin.html` CCTV Terdaftar | Tabel pengguna dulu, lalu kamera per pengguna | `GET /admin/cameras/owners` |
| `admin.html` CCTV Terdaftar | Kartu kamera: lokasi, tagihan/bulan, jadwal aktif | Field `location`, `monthlyTotal`, `activeSchedule` |
| `admin.html` Server | Perangkat, heartbeat terakhir, status "Hampir penuh" | Field `hardware`, `host`, `lastHeartbeatAt`, `health` |
| `admin.html` Tambah Device | Model GPU, alamat host, perintah join | Field `gpuModel`, `host`; respons `joinCommand` |
| `admin.html` Langganan | Tanggal "Berlaku mulai", simpan banyak harga sekaligus, "Jalan di", "Dipakai" | `effectiveFrom`, usulan `PUT /admin/pricing`, field `runsOn`, `cameraCount`, `nextPrice` |

Hal di prototipe yang **tidak** butuh API:

- Tombol "Simulasi Alarm" dan "Simulasi periode" (hanya demo).
- Kalkulator "Contoh Tagihan Pemilik" di admin (dihitung di klien dari `GET /admin/pricing`).
- "Unduh QR" (dibuat di klien dari `qrString`).
- Konfirmasi kata sandi di Profil (dicek di klien).

Perbedaan penamaan:

- `admin.html` memakai kode model internal `vad`, `reid`, `api`. Kontrak tetap memakai `vadclip`, `tebak_pelaku`, `kebakaran`.

## Keputusan yang masih terbuka

- Payment gateway: Midtrans atau Xendit (mempengaruhi bentuk webhook).
- Harga riil per model (angka di dokumen ini contoh).
- Nama kategori Alarm VadCLIP final.
- Lihat juga [PRD.md §8](../PRD.md#8-keputusan-terbuka).
