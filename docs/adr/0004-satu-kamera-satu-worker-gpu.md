# Satu Kamera ditempelkan ke satu worker GPU (sharding), bukan antrean per frame

Pemrosesan Kamera bersifat stateful (tracker, galeri Re-ID, timer zona, ring buffer klip), jadi tiap Kamera dijalankan terus-menerus oleh satu worker yang memegang lease di NATS. Scheduler memindahkan Kamera ke worker lain hanya saat failover atau drain. Penempatan ini otomatis, sehingga Admin dan Pemilik tidak pernah memilih server.

## Considered Options

- Antrean frame global yang diambil worker mana pun: lebih mudah diskalakan, tetapi state tracking pecah antar-worker.
