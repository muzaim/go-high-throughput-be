# Proposal

## Why

Setelah panduan concurrency (`CONCURRENCY.md`) tersedia, developer junior di project Flash Sale Inventory Reservation ini juga membutuhkan panduan belajar yang setara untuk dua topik produksi krusial yang berkaitan erat dengan flash sale: penskalaan beban tinggi menggunakan Nginx load balancer dengan 5 container backend, serta penanganan Payment Webhook secara aman. Menambahkan kedua panduan ini dalam bahasa Indonesia yang mudah dipahami, minim simbol, dan dilengkapi diagram visual PNG membantu pemahaman konsep serta kesiapan integrasinya terhadap kode project saat ini.

## What Changes

- Menambahkan file dokumentasi baru `LOAD_BALANCING.md` di root repository yang menjelaskan konsep traffic spike / flash sale, peran Nginx load balancer dengan 5 container backend, risiko tanpa load balancer, contoh referensi konfigurasi `nginx.conf` dan `docker-compose.yml`, kaitan langsung dengan kode project saat ini (termasuk connection pool `5 x 25 = 125`, race migrasi saat startup, dan `CleanupWorker` yang sudah aman dengan `FOR UPDATE SKIP LOCKED`), serta cara pengujiannya.
- Menambahkan file dokumentasi baru `PAYMENT_WEBHOOK.md` di root repository yang menjelaskan konsep Payment Webhook, risiko jika tidak ditangani dengan benar (webhook palsu, duplicate delivery, late webhook saat reservasi sudah `EXPIRED`, retry storm), 5 lapis pengamanan webhook, contoh referensi implementasi Go dan tabel `webhook_events`, kaitannya dengan `ConfirmReservation` di kode saat ini, serta cara simulasi pengujiannya.
- Menambahkan gambar diagram visual PNG di `docs/images/` untuk mempermudah pemahaman:
  - `docs/images/tanpa-lb-vs-dengan-lb.png`
  - `docs/images/arsitektur-nginx-5-container.png`
  - `docs/images/alur-payment-webhook.png`
  - `docs/images/late-webhook-flow.png`
- Memperbarui `README.md` untuk menambahkan tautan ke `LOAD_BALANCING.md` dan `PAYMENT_WEBHOOK.md` sejajar dengan `CONCURRENCY.md`.
- Tidak mengubah kode Go, `docker-compose.yml`, skema migrasi SQL, atau test suite project.

## Capabilities

### New Capabilities

_(Tidak ada — change ini murni penambahan dokumentasi pembelajaran dan tidak mengubah perilaku runtime sistem; `skip_specs: true` diatur pada `.openspec.yaml`.)_

### Modified Capabilities

_(Tidak ada.)_

## Impact

- File baru: `LOAD_BALANCING.md`, `PAYMENT_WEBHOOK.md`, dan 4 file gambar PNG di `docs/images/`
- File yang diperbarui: `README.md` (penambahan tautan dokumentasi)
- Tidak ada perubahan pada kode aplikasi Go, container Docker aktif, skema database, API contract, atau dependency.
