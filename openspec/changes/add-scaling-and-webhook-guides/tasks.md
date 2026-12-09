# Tasks

## 1. Panduan Flash Sale / Load Balancing (`LOAD_BALANCING.md`)

- [x] 1.1 Buat dan verifikasi secara visual dua gambar PNG bersih berbahasa Indonesia tanpa salah ketik: `docs/images/tanpa-lb-vs-dengan-lb.png` (perbandingan 1 Container vs Nginx + 5 Container Backend) dan `docs/images/arsitektur-nginx-5-container.png` (arsitektur Nginx -> 5 Container Go -> PostgreSQL dengan catatan `5 x 25 = 125` koneksi), lalu pastikan kedua file PNG ada di `docs/images/`.
- [x] 1.2 Buat file `LOAD_BALANCING.md` di root repository dengan struktur 6 bagian seragam `CONCURRENCY.md` (bahasa Indonesia ramah junior, minim simbol tanpa emoji, menyematkan kedua gambar PNG, contoh referensi `nginx.conf` dan `docker-compose.yml` 5 replika, kaitan langsung dengan `docker-compose.yml`, `internal/repository/db.go`, `cmd/server/main.go`, dan `internal/repository/reservation_repository.go`, cara pengujian, serta tabel perbandingan), lalu verifikasi semua referensi file kode, tautan gambar, dan tidak ada karakter non-ASCII atau emoji.

## 2. Panduan Payment Webhook (`PAYMENT_WEBHOOK.md`)

- [x] 2.1 Buat dan verifikasi secara visual dua gambar PNG bersih berbahasa Indonesia tanpa salah ketik: `docs/images/alur-payment-webhook.png` (perbandingan penanganan webhook tanpa pengamanan vs dengan 5 lapis pengamanan) dan `docs/images/late-webhook-flow.png` (skenario *Late Webhook* saat reservasi keburu `EXPIRED` oleh `CleanupWorker` beserta opsi re-reserve atau auto-refund), lalu pastikan kedua file PNG ada di `docs/images/`.
- [x] 2.2 Buat file `PAYMENT_WEBHOOK.md` di root repository dengan struktur 6 bagian seragam `CONCURRENCY.md` (bahasa Indonesia ramah junior, minim simbol tanpa emoji, menyematkan kedua gambar PNG, contoh referensi kode Go dan skema tabel `webhook_events`, kaitan langsung dengan `ConfirmReservation` di `internal/service/inventory_service.go` dan `Confirm` di `internal/handler/inventory_handler.go`, cara simulasi pengujian, serta tabel perbandingan endpoint `Confirm` saat ini vs `Payment Webhook`), lalu verifikasi semua referensi file kode, tautan gambar, dan tidak ada karakter non-ASCII atau emoji.

## 3. Integrasi Referensi di README Utama dan Verifikasi Akhir

- [x] 3.1 Perbarui `README.md` untuk menambahkan tautan ke `LOAD_BALANCING.md` dan `PAYMENT_WEBHOOK.md` sejajar dengan `CONCURRENCY.md` tanpa mengubah struktur bahasa Inggris yang ada, lalu verifikasi tautan relatif di `README.md` valid.
- [x] 3.2 Verifikasi akhir lewat `git status` bahwa tidak ada file kode Go, `docker-compose.yml`, migrasi SQL, atau file test yang ikut berubah.
