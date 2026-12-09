# Design

## Context

Lihat `proposal.md` bagian Why untuk motivasi perubahan ini. Project saat ini sudah memiliki `CONCURRENCY.md` beserta gambar `docs/images/perbandingan-lock.png` yang ditautkan dari `README.md`. Dari inspeksi codebase saat ini:
- `docker-compose.yml` hanya menjalankan 1 container backend (`flash_sale_app` di port `8080`) dan 1 container PostgreSQL (`flash_sale_postgres`), belum memiliki Nginx maupun konfigurasi multi-replika.
- `internal/repository/db.go` menetapkan `SetMaxOpenConns(25)` dan `SetMaxIdleConns(10)` per proses backend.
- `cmd/server/main.go` menjalankan `runDatabaseMigrations(cfg)` pada saat startup setiap container.
- `internal/repository/reservation_repository.go` sudah memakai `FOR UPDATE SKIP LOCKED` pada `ExpireBatch` sehingga aman dijalankan oleh banyak instance `CleanupWorker`.
- `internal/handler/inventory_handler.go` dan `internal/service/inventory_service.go` baru memiliki konfirmasi langsung (`POST /api/v1/inventory/confirm` -> `ConfirmReservation`) dan belum memiliki endpoint Payment Webhook, verifikasi signature, maupun tabel log idempotency webhook.

## Goals / Non-Goals

**Goals:**
- Menyamakan struktur, nada bahasa Indonesia yang ramah untuk developer junior, dan konsistensi minim simbol (tanpa emoji atau simbol hiasan) dengan `CONCURRENCY.md`.
- Memisahkan dengan tegas antara bagian yang merupakan **kondisi kode project saat ini** dan bagian yang merupakan **contoh referensi arsitektur / implementasi** agar pembaca tidak keliru mengira fitur Nginx atau Payment Webhook sudah terpasang di kode saat ini.
- Menyediakan 4 gambar visual PNG yang jernih, berbahasa Indonesia akurat tanpa salah ketik, dan tersimpan rapi di `docs/images/`.

**Non-Goals:**
- Tidak menambahkan service Nginx ke `docker-compose.yml` dan tidak mengubah jumlah replika container aktif.
- Tidak menambahkan endpoint webhook, middleware verifikasi signature, atau tabel migrasi baru di kode Go / SQL.

## Decisions

1. **Membuat dua file terpisah di root repository (`LOAD_BALANCING.md` dan `PAYMENT_WEBHOOK.md`)**
   - *Alasan:* Sejajar dengan `CONCURRENCY.md`, memudahkan pembaca memilih topik yang ingin dipelajari tanpa harus menggulir satu dokumen raksasa, dan mudah ditautkan dari `README.md`.
   - *Alternatif yang dipertimbangkan:* Menggabungkan semuanya ke `CONCURRENCY.md` atau membuat folder `docs/guides/`. Menggabungkan ke `CONCURRENCY.md` akan membuat file terlalu panjang dan mencampur fokus; menaruh di root konsisten dengan pola `CONCURRENCY.md` dan `ARCHITECTURE.md`.

2. **Menggunakan gambar visual PNG untuk seluruh diagram utama di kedua panduan**
   - *Alasan:* Pengguna menyukai pendekatan gambar visual seperti `docs/images/perbandingan-lock.png` karena jauh lebih mudah dipahami oleh developer junior dibanding diagram teks ASCII. Setiap gambar yang dihasilkan wajib diperiksa secara visual agar teks bahasa Indonesia bebas dari salah ketik dan alur panahnya tepat.
   - *Daftar gambar:*
     - `docs/images/tanpa-lb-vs-dengan-lb.png`: Perbandingan 1 Container Backend vs Nginx Load Balancer + 5 Container Backend saat traffic spike.
     - `docs/images/arsitektur-nginx-5-container.png`: Alur menyeluruh User -> Nginx (Port 80 + Rate Limit) -> 5 Container Go (`App 1` s.d. `App 5`, masing-masing max 25 koneksi) -> PostgreSQL (menyoroti total `5 x 25 = 125` koneksi).
     - `docs/images/alur-payment-webhook.png`: Perbandingan penanganan Payment Webhook tanpa pengamanan vs dengan 5 lapis pengamanan (Signature -> Idempotency -> Transaksi + Row Lock -> Update Status -> HTTP 200 OK).
     - `docs/images/late-webhook-flow.png`: Skenario krusial *Late Webhook* ketika user membayar tepat sebelum batas 5 menit, `CleanupWorker` keburu mengubah status jadi `EXPIRED`, lalu webhook `PAID` masuk belakangan, beserta pilihan penanganannya (re-reserve jika stok masih ada atau auto-refund).

3. **Struktur 6 bagian yang seragam dengan `CONCURRENCY.md`**
   - *`LOAD_BALANCING.md`:*
     1. Apa itu Traffic Spike / Load Balancing dan kenapa 1 container tidak cukup saat flash sale.
     2. Apa yang terjadi jika tidak pakai Load Balancer + gambar `tanpa-lb-vs-dengan-lb.png`.
     3. Cara kerja Nginx Load Balancer dengan 5 container backend (`round-robin`, `least_conn`, health check `/health`, rate limiting, failover saat 1 container mati).
     4. Arsitektur menyeluruh (`arsitektur-nginx-5-container.png`), contoh referensi `nginx.conf` dan `docker-compose.yml` 5 replika, serta kaitan nyata dengan kode project saat ini (`db.go`, `main.go`, `reservation_repository.go`, `docker-compose.yml`).
     5. Cara menguji load balancing dan simulasi traffic spike (uji distribusi request dan load test).
     6. Catatan penting sebelum production dan ringkasan tabel perbandingan 1 Container vs 5 Container + Nginx.
   - *`PAYMENT_WEBHOOK.md`:*
     1. Apa itu Payment Webhook dan kenapa status lunas tidak boleh hanya percaya request dari browser user.
     2. Apa yang terjadi jika Payment Webhook tidak ditangani dengan benar (webhook palsu, duplicate delivery, late webhook, retry storm) + gambar `alur-payment-webhook.png`.
     3. Siklus hidup pembayaran dan skenario krusial *Late Webhook* + gambar `late-webhook-flow.png`.
     4. Cara kerja 5 lapis pengamanan Payment Webhook, contoh referensi kode Go dan skema tabel `webhook_events`, serta kaitannya dengan `ConfirmReservation` di `internal/service/inventory_service.go` dan `internal/handler/inventory_handler.go`.
     5. Cara simulasi pengujian Payment Webhook (signature invalid, duplikat, late webhook).
     6. Catatan best practice production dan ringkasan tabel perbandingan endpoint `Confirm` saat ini vs `Payment Webhook`.

## Risks / Trade-offs

- **Pembaca bisa mengira Nginx 5 container atau Payment Webhook sudah berjalan di project saat ini** -> Mitigasi: memberi catatan jelas di awal setiap dokumen bahwa fitur ini adalah panduan referensi konsep dan rancangan integrasi (belum diimplementasikan di codebase saat ini), serta membedakan label file kode nyata vs contoh referensi.
- **Teks bahasa Indonesia pada gambar hasil generate berisiko salah ketik** -> Mitigasi: memverifikasi setiap file PNG secara visual sebelum menyematkannya, dan mengulang pembuatan gambar jika ada satu pun salah ketik atau panah yang keliru.
