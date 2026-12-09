# Panduan Flash Sale dan Traffic Spike: Load Balancer Nginx + 5 Container Backend

Dokumen ini menjelaskan cara menangani lonjakan trafik (traffic spike) saat flash sale dengan menambahkan Nginx sebagai load balancer di depan 5 container backend Go. Penjelasan disusun bertahap agar mudah dipahami oleh developer junior, mulai dari alasan dasarnya, risiko jika tidak memakainya, cara kerjanya, contoh konfigurasi referensi, hingga kaitannya dengan kode project ini saat ini.

Catatan penting: Saat dokumen ini dibuat, setup Nginx dan 5 container backend belum diaktifkan di `docker-compose.yml` project ini (saat ini masih berjalan 1 container `flash_sale_app`). Dokumen ini berfungsi sebagai panduan konsep dan rancangan referensi sebelum kamu menerapkannya.

---

## 1. Apa itu Traffic Spike dan Kenapa 1 Container Tidak Cukup?

Bayangkan kamu membuka kasir di sebuah toko saat hari promo besar. Di hari biasa, mungkin hanya ada 5 orang per menit yang membayar sehingga 1 kasir saja sudah sangat santai. Namun tepat pukul 12.00 saat flash sale dimulai, tiba-tiba 5.000 orang datang di detik yang sama.

Lonjakan trafik mendadak dalam jumlah sangat besar seperti itulah yang disebut traffic spike.

Di project ini, saat ini `docker-compose.yml` hanya menjalankan 1 container backend (`flash_sale_app` di port `8080`). Walaupun bahasa Go sangat cepat dan mampu menangani banyak goroutine secara paralel, 1 container tetap memiliki batas fisik berupa jumlah CPU, kapasitas RAM, dan batas koneksi jaringan.

Ketika 1 container sudah kewalahan, solusinya bukan hanya membesarkan mesin (vertical scaling), melainkan memperbanyak jumlah container backend (horizontal scaling), misalnya menjadi 5 container yang identik. Agar pengguna tidak bingung harus menghubungi container nomor berapa, kita menempatkan **Nginx sebagai Load Balancer** di bagian paling depan untuk membagi trafik secara merata ke 5 container tersebut.

---

## 2. Apa yang Terjadi Jika Tidak Menggunakan Load Balancer?

Jika kamu tetap memaksa menghadapi flash sale hanya dengan 1 container backend tanpa load balancer, beberapa masalah berikut akan muncul:

### a. CPU dan Memori Mentok, Respon Melambat hingga Timeout
Seluruh ribuan permintaan masuk ke satu proses yang sama. Penggunaan CPU menyentuh 100 persen, antrean permintaan menumpuk, dan pengguna mulai melihat error timeout di browser atau aplikasi mobile.

### b. Single Point of Failure (Satu Mati, Semua Mati)
Jika satu-satunya container backend mengalami crash atau kehabisan memori (Out of Memory), maka seluruh layanan langsung lumpuh total sampai container tersebut berhasil restart.

### c. Tidak Bisa Deploy Tanpa Downtime
Setiap kali kamu melakukan pembaruan kode dan merestart container, semua pengguna yang sedang bertransaksi akan terputus karena tidak ada container cadangan yang mengambil alih trafik.

### d. Tidak Ada Tameng Rate Limiting di Pintu Depan
Bot atau pengguna yang menekan tombol refresh ratusan kali per detik langsung menghantam aplikasi Go tanpa disaring terlebih dahulu. Dengan Nginx di depan, batas kecepatan per IP (rate limiting) bisa diterapkan sebelum permintaan menyentuh backend.

### Grafik Perbandingan: 1 Container vs Nginx + 5 Container

![Perbandingan: 1 Container vs Nginx + 5 Container](docs/images/tanpa-lb-vs-dengan-lb.png)

---

## 3. Cara Kerja Nginx Load Balancer dengan 5 Container Backend

Nginx berperan seperti satpam pengatur antrean di depan 5 loket kasir. Pengguna hanya mengenal satu alamat utama (misalnya `http://localhost:80` atau domain toko), lalu Nginx meneruskan setiap permintaan ke salah satu dari 5 container backend di jaringan internal Docker.

Beberapa tugas utama yang dikerjakan Nginx:

1. **Membagi Beban Trafik (Load Balancing Algorithm)**
   - `round-robin` (bawaan Nginx): Permintaan dibagi bergiliran secara berurutan ke App 1, App 2, App 3, App 4, App 5, lalu kembali ke App 1.
   - `least_conn`: Permintaan baru selalu dikirim ke container yang saat ini memiliki jumlah koneksi aktif paling sedikit. Pilihan ini biasanya lebih cocok untuk flash sale karena durasi transaksi reservasi bisa berbeda-beda antar permintaan.

2. **Mendeteksi Container yang Bermasalah (Passive Health Check & Failover)**
   Jika misalnya App 3 tiba-tiba mati atau gagal merespons beberapa kali (`max_fails=3 fail_timeout=15s`), Nginx otomatis menandai App 3 sedang tidak sehat dan sementara hanya membagi trafik ke 4 container lainnya. Endpoint `GET /health` yang sudah tersedia di `internal/routes/routes.go` juga bisa dipakai oleh Docker healthcheck untuk memantau kondisi tiap container.

3. **Menyaring Lonjakan Berlebihan (Rate Limiting)**
   Nginx dapat membatasi jumlah permintaan per detik dari satu alamat IP menggunakan `limit_req_zone`. Jika ada bot mengirim 200 permintaan per detik, Nginx langsung menolak kelebihannya dengan status HTTP `429 Too Many Requests` sebelum membebani aplikasi Go dan PostgreSQL.

4. **Menjaga Koneksi Tetap Efisien (Keepalive)**
   Nginx dapat memakai ulang koneksi TCP ke container backend (`keepalive`) agar tidak boros waktu membuka dan menutup koneksi baru di setiap permintaan.

---

## 4. Arsitektur Menyeluruh, Contoh Konfigurasi, dan Kaitannya dengan Kode Project Ini

### Grafik Arsitektur: Nginx + 5 Container Backend ke PostgreSQL

![Arsitektur Flash Sale: Nginx + 5 Container Backend](docs/images/arsitektur-nginx-5-container.png)

### Contoh Referensi Konfigurasi `nginx.conf`

Berikut contoh referensi konfigurasi Nginx jika ingin membagi trafik ke 5 container backend bernama service `app` pada jaringan internal Docker port `8080`:

```nginx
events {
    worker_connections 4096;
}

http {
    # Batasi maksimal 20 request per detik per IP (boleh lonjakan sesaat hingga 40)
    limit_req_zone $binary_remote_addr zone=flash_sale_limit:10m rate=20r/s;
    limit_req_status 429;

    upstream backend_pool {
        # Pilih container dengan koneksi aktif paling sedikit
        least_conn;

        # Docker DNS otomatis mengarahkan nama service "app" ke 5 container replika
        server app:8080 max_fails=3 fail_timeout=15s;
        keepalive 64;
    }

    server {
        listen 80;

        location / {
            limit_req zone=flash_sale_limit burst=40 nodelay;

            proxy_pass http://backend_pool;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_connect_timeout 5s;
            proxy_read_timeout 10s;
        }
    }
}
```

### Contoh Referensi `docker-compose.yml` untuk 5 Container Backend

Perhatikan dua perubahan penting dibanding `docker-compose.yml` project saat ini:
1. Baris `container_name: flash_sale_app` **harus dihapus** dari service `app` karena Docker tidak mengizinkan 5 container memakai nama statis yang sama.
2. Baris `ports: "8080:8080"` pada service `app` **diganti menjadi `expose: "8080"`** agar port host tidak bentrok, dan hanya Nginx yang membuka port `80` ke luar.

```yaml
services:
  postgres:
    image: postgres:15-alpine
    container_name: flash_sale_postgres
    restart: always
    command: ["postgres", "-c", "max_connections=200"]
    env_file:
      - .env
    environment:
      POSTGRES_USER: ${DB_USER:-postgres}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-postgres}
      POSTGRES_DB: ${DB_NAME:-flash_sale}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-postgres} -d ${DB_NAME:-flash_sale}"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: always
    env_file:
      - .env
    environment:
      DB_HOST: postgres
    expose:
      - "8080"
    deploy:
      replicas: 5
    depends_on:
      postgres:
        condition: service_healthy

  nginx:
    image: nginx:alpine
    container_name: flash_sale_nginx
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app

volumes:
  postgres_data:
```

### Kaitan Langsung dengan Kode Project Ini Saat Ini (Hal Krusial yang Wajib Diperhatikan)

Jika kamu benar-benar menjalankan 5 container backend menggunakan kode project saat ini, ada empat hal penting yang langsung terpengaruh:

1. **Jebakan Perkalian Connection Pool (`internal/repository/db.go`)**
   Di fungsi `NewDB` pada `internal/repository/db.go`, setiap aplikasi Go mengatur `db.SetMaxOpenConns(25)`. Jika kamu menjalankan 5 container, maka total koneksi maksimal yang bisa dibuka ke PostgreSQL adalah `5 x 25 = 125` koneksi.
   Padahal, batas bawaan `max_connections` PostgreSQL adalah **100** (sebagian dicadangkan untuk superuser). Akibatnya, saat puncak flash sale bisa muncul error `pq: sorry, too many clients already`.
   **Solusinya (pilih salah satu atau gabungkan):**
   - Kecilkan batas per container menjadi misalnya `MaxOpenConns(15)` sehingga totalnya `5 x 15 = 75` koneksi.
   - Naikkan `max_connections` di PostgreSQL (misalnya menjadi `200`, sesuai RAM server).
   - Pasang connection pooler eksternal seperti **PgBouncer** di antara 5 container backend dan PostgreSQL.

2. **Balapan Migrasi Database Saat Startup (`cmd/server/main.go`)**
   Di fungsi `main` pada `cmd/server/main.go`, aplikasi memanggil `runDatabaseMigrations(cfg)` setiap kali container menyala. Jika 5 container dinyalakan bersamaan, kelima container akan berlomba menjalankan migrasi di detik yang sama dan sebagian bisa memunculkan error lock migrasi.
   **Solusinya:** Jalankan migrasi sekali saja lewat service khusus (`migrate` one-shot container atau langkah CI/CD) sebelum 5 container backend dinyalakan.

3. **Kabar Baik: `CleanupWorker` Sudah Aman untuk 5 Container (`internal/repository/reservation_repository.go`)**
   Setiap container memang akan menjalankan `CleanupWorker` sendiri setiap 10 detik. Namun karena query `ExpireBatch` di `internal/repository/reservation_repository.go` sudah memakai `FOR UPDATE SKIP LOCKED`, jika App 1 sedang membersihkan 100 baris reservasi kedaluwarsa, App 2 sampai App 5 akan otomatis melewati baris yang sedang dikunci tersebut tanpa saling tabrakan atau melepas stok dua kali.

4. **Kabar Baik: `SELECT ... FOR UPDATE` Tetap Aman Lintas Container (`internal/repository/item_repository.go`)**
   Karena mekanisme kunci stok disimpan di level baris PostgreSQL (bukan di variabel memori / `sync.Mutex` di dalam Go), permintaan yang masuk ke App 1 dan App 4 untuk barang yang sama tetap akan mengantre dengan aman di PostgreSQL tanpa terjadi overselling.

---

## 5. Cara Menguji Load Balancing dan Simulasi Traffic Spike

Jika nanti kamu menerapkan setup Nginx + 5 container backend, berikut cara memverifikasi bahwa beban benar-benar terbagi:

1. **Jalankan 5 replika dan pastikan semua container aktif:**
   ```bash
   docker compose up --build -d --scale app=5
   docker compose ps
   ```
   Pastikan terlihat 5 container `app`, 1 container `nginx`, dan 1 container `postgres` berstatus `Up`.

2. **Uji distribusi trafik ke 5 container:**
   Kirim beberapa permintaan ke endpoint health check lewat Nginx (port `80`):
   ```bash
   for i in $(seq 1 10); do curl -s http://localhost/health; echo ""; done
   ```
   Lalu pantau log gabungan seluruh container backend:
   ```bash
   docker compose logs -f app
   ```
   Jika load balancing bekerja dengan benar, log request akan muncul tersebar di `app-1`, `app-2`, `app-3`, `app-4`, dan `app-5`.

3. **Uji ketahanan (Failover Test):**
   Hentikan paksa 1 container backend (misalnya `app-3`), lalu kirim permintaan lagi ke `http://localhost/api/v1/inventory/items`. Layanan harus tetap merespons `200 OK` karena Nginx otomatis memindahkan trafik ke 4 container yang masih hidup.

4. **Simulasi lonjakan trafik (Load Test):**
   Gunakan alat seperti `hey` atau `k6` untuk menembakkan ratusan permintaan serentak ke `http://localhost/api/v1/inventory/reserve`, lalu pastikan tidak ada overselling di tabel `items` dan `reservations`.

---

## 6. Catatan Penting Sebelum Naik ke Production

- **Aplikasi Harus Stateless:** Jangan pernah menyimpan data sesi pengguna atau status stok di variabel memori lokal Go. Karena request pertama bisa masuk ke App 1 dan request kedua masuk ke App 4, semua data penting harus disimpan di penyimpanan bersama seperti PostgreSQL atau Redis. Project ini sudah mengikuti prinsip stateless dengan menyimpan seluruh state di PostgreSQL.
- **Database Bisa Menjadi Bottleneck Baru:** Menambah container backend dari 1 menjadi 5 memang melipatgandakan kapasitas pengolahan HTTP, tetapi kelimanya tetap bermuara ke 1 PostgreSQL yang sama. Untuk flash sale berskala sangat besar, langkah lanjutan yang umum dipakai adalah menambahkan cache Redis untuk pembacaan stok (`GET /items` dan `GET /stock`) dan PgBouncer untuk mengatur antrean koneksi database.
- **Konfigurasi Resolusi DNS Docker di Nginx:** Pada Docker Compose dengan `deploy.replicas: 5`, Nginx versi open-source kadang hanya me-resolve IP DNS sekali saat startup. Untuk lingkungan dinamis di mana container sering restart dan berganti IP, gunakan `resolver 127.0.0.11 valid=10s;` di konfigurasi Nginx.

### Ringkasan Perbandingan: 1 Container vs Nginx + 5 Container

| Aspek | Kondisi Saat Ini (1 Container) | Rancangan Nginx + 5 Container |
| --- | --- | --- |
| Jumlah container backend | 1 (`flash_sale_app`) | 5 replika (`app-1` sampai `app-5`) |
| Pintu masuk trafik | Langsung ke Go port `8080` | Lewat Nginx port `80` |
| Rate limiting di pintu depan | Belum ada | Ditangani Nginx (`limit_req_zone`) |
| Ketahanan jika 1 container crash | Layanan langsung mati total | 4 container lain tetap melayani |
| Total koneksi maksimal ke PostgreSQL | `1 x 25 = 25` koneksi | `5 x 25 = 125` koneksi (perlu penyesuaian pool / `max_connections`) |
| Keamanan `CleanupWorker` | Aman (`SKIP LOCKED`) | Tetap aman (`SKIP LOCKED`) |
| Keamanan stok (`FOR UPDATE`) | Aman (row lock PostgreSQL) | Tetap aman lintas semua container |
