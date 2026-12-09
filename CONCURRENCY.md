# Panduan Cara Kerja Concurrency pada Project Flash Sale Inventory

Dokumen ini menjelaskan cara project ini menangani banyak permintaan secara bersamaan (concurrency) mulai dari alasan dasarnya, dampak jika tidak ditangani, alur kerja menyeluruh, letak kode yang berperan, hingga cara mengujinya. Penjelasan disusun secara bertahap agar mudah dipahami oleh developer junior.

Catatan: Panduan ini mencerminkan kondisi kode pada saat dokumen dibuat.

---

## 1. Apa itu Concurrency dan Kenapa Harus Ditangani?

Bayangkan kamu sedang menjalankan toko online yang mengadakan acara flash sale. Stok barang yang tersedia tinggal 1 unit, tetapi pada detik yang sama ada 100 pengguna menekan tombol pesan secara serentak.

Pada aplikasi backend yang ditulis dengan bahasa Go (menggunakan framework Gin di project ini), server HTTP secara bawaan menjalankan setiap permintaan pengguna di goroutine yang terpisah. Artinya, 100 permintaan tadi tidak otomatis mengantre satu per satu, melainkan diproses secara paralel pada waktu yang hampir bersamaan.

Selain permintaan HTTP dari pengguna, project ini juga menjalankan proses latar belakang bernama CleanupWorker setiap 10 detik untuk membersihkan reservasi yang sudah melewati batas waktu 5 menit.

Situasi ketika banyak proses membaca dan mengubah data yang sama pada waktu bersamaan inilah yang disebut concurrency. Concurrency wajib ditangani dengan benar agar:

1. Jumlah barang yang dipesan tidak pernah melebihi stok nyata di gudang.
2. Satu reservasi tidak pernah dikonfirmasi dua kali.
3. Proses pengguna tidak bertabrakan dengan proses pembersihan di latar belakang.
4. Database tetap stabil meskipun terjadi lonjakan trafik secara mendadak.

---

## 2. Apa yang Terjadi Jika Concurrency Tidak Ditangani?

Jika kita hanya menulis alur biasa, yaitu membaca stok, mengecek apakah cukup, lalu memperbarui stok tanpa mekanisme penguncian dan transaksi, maka lima masalah berikut akan muncul:

### a. Race Condition dan Overselling
Stok tersisa 1 unit. Pengguna A dan Pengguna B mengirim permintaan di milidetik yang sama. Keduanya membaca database sebelum ada yang sempat menyimpan perubahan, sehingga keduanya sama-sama melihat stok tersedia adalah 1. Keduanya lolos pengecekan, lalu keduanya berhasil memesan. Hasilnya, 1 barang terjual kepada 2 orang dan angka stok menjadi rusak.

### b. Double Confirm (Konfirmasi Ganda)
Pengguna menekan tombol konfirmasi pembayaran dua kali dengan sangat cepat. Tanpa kunci, dua permintaan sama-sama membaca status reservasi masih `ACTIVE`, lalu keduanya mengurangi stok fisik dua kali untuk satu transaksi yang sama.

### c. Tabrakan antara Konfirmasi Pengguna dan Background Worker
Pengguna menekan tombol konfirmasi tepat di batas waktu 5 menit, bersamaan dengan CleanupWorker yang sedang mengubah reservasi tersebut menjadi kedaluwarsa. Tanpa pengamanan, reservasi bisa dianggap terkonfirmasi sekaligus kedaluwarsa, sehingga angka stok tidak lagi cocok dengan kenyataan.

### d. Data Setengah Jadi (Inkonsistensi)
Saat reservasi dibuat, sistem harus melakukan dua perubahan: menambah `reserved_stock` di tabel `items` dan menambahkan baris baru di tabel `reservations`. Jika langkah pertama berhasil tetapi langkah kedua gagal (misalnya karena koneksi putus atau error), stok akan terkunci selamanya padahal tidak ada catatan reservasinya.

### e. Database Kehabisan Koneksi (Connection Exhaustion)
Jika ratusan permintaan masuk secara serentak dan masing-masing langsung membuka koneksi baru ke PostgreSQL tanpa batas, database bisa kehabisan memori, melambat drastis, atau menolak seluruh permintaan baru.

### Grafik Perbandingan: Tanpa Lock vs Dengan Lock

```text
KONDISI 1: TANPA LOCK (TERJADI OVERSELLING)
Stok awal: total_stock = 1, reserved_stock = 0 (tersedia = 1)

  User A                                User B
    |                                     |
    v                                     v
  Baca stok (lihat tersedia = 1)        Baca stok (lihat tersedia = 1)
    |                                     |
    v                                     v
  Cek: 1 >= 1 (LOLOS)                   Cek: 1 >= 1 (LOLOS)
    |                                     |
    v                                     v
  Update reserved_stock = 0 + 1         Update reserved_stock = 1 + 1
    |                                     |
    v                                     v
  HASIL: SUKSES                         HASIL: SUKSES
                                        (MASALAH: 1 barang dipesan 2 orang)


KONDISI 2: DENGAN LOCK (SELECT ... FOR UPDATE - AMAN)
Stok awal: total_stock = 1, reserved_stock = 0 (tersedia = 1)

  User A                                User B
    |                                     |
    v                                     v
  Mulai transaksi                       Mulai transaksi
  KUNCI baris item di PostgreSQL        Coba kunci baris item yang sama
    |                                     |
    v                                     v
  Baca stok (tersedia = 1)              [MENUNGGU User A selesai...]
    |                                     |
    v                                     |
  Update reserved_stock = 1               |
    |                                     |
    v                                     |
  Simpan reservasi                        |
  COMMIT (kunci otomatis dilepas)         |
    |                                     v
    v                                   Kunci terbuka, User B lanjut
  HASIL: SUKSES                           |
                                          v
                                        Baca stok terbaru (tersedia = 0)
                                          |
                                          v
                                        Cek: 0 >= 1 (GAGAL)
                                          |
                                          v
                                        ROLLBACK transaksi
                                          |
                                          v
                                        HASIL: DITOLAK (Stok Habis - AMAN)
```

---

## 3. Konsep Stok dan Siklus Hidup Reservasi

Sebelum masuk ke kode, pahami dulu cara project ini mencatat stok pada tabel `items` (didefinisikan di `internal/model/item.go` dan `migrations/000001_create_items.up.sql`):

- `total_stock`: Jumlah barang fisik yang ada di gudang.
- `reserved_stock`: Jumlah barang yang sedang ditahan sementara oleh pengguna selama masa tunggu konfirmasi (bawaannya 5 menit).
- `available_stock`: Jumlah barang yang masih bebas dipesan. Nilainya dihitung oleh method `AvailableStock()` di `internal/model/item.go` dengan rumus `total_stock - reserved_stock`.

Setiap reservasi memiliki tiga kemungkinan status (didefinisikan di `internal/model/reservation.go` dan `migrations/000002_create_reservations.up.sql`): `ACTIVE`, `CONFIRMED`, dan `EXPIRED`.

### Grafik Siklus Hidup Reservasi dan Perubahan Stok

```text
  [TAHAP 1: RESERVE / PESAN]
  Endpoint: POST /api/v1/inventory/reserve
  Contoh: User pesan 2 unit barang
    - total_stock    : tetap
    - reserved_stock : naik +2
    - status         : ACTIVE (berlaku 5 menit)
          |
          +------------------------------------+
          |                                    |
          v                                    v
  [TAHAP 2A: CONFIRM / BAYAR]          [TAHAP 2B: EXPIRED / KEDALUWARSA]
  Endpoint: POST /api/v1/inventory/    Diproses oleh CleanupWorker setiap
            confirm                    10 detik jika lewat expires_at
  User konfirmasi sebelum 5 menit        - total_stock    : tetap
    - total_stock    : turun -2          - reserved_stock : turun -2
    - reserved_stock : turun -2            (stok dikembalikan ke tersedia)
    - status         : CONFIRMED         - status         : EXPIRED
```

---

## 4. Cara Kerja Keseluruhan dan Lokasi Kode yang Menanganinya

Project ini tidak mengandalkan satu mekanisme saja, melainkan menggabungkan 6 lapisan pengamanan dari sisi aplikasi Go sampai ke dalam database PostgreSQL.

### Grafik Arsitektur Concurrency Secara Keseluruhan

```text
  100 User Bersamaan (HTTP)                 CleanupWorker (Tiap 10 detik)
  POST /reserve atau /confirm               Goroutine di latar belakang
              |                                           |
              v                                           v
  +----------------------------------------------------------------------+
  |        Lapisan 4: Go Connection Pool (MaxOpenConns = 25)             |
  |  Maksimal 25 koneksi aktif ke DB, sisanya antre rapi di memori Go    |
  +----------------------------------------------------------------------+
              |                                           |
              v                                           v
  +----------------------------------------------------------------------+
  |        Lapisan 1: PostgreSQL Transaction (ExecTx)                    |
  |        Semua langkah sukses -> COMMIT | Ada error -> ROLLBACK        |
  +----------------------------------------------------------------------+
              |                                           |
              v                                           v
  +-------------------------------+     +--------------------------------+
  | Lapisan 2: Row Lock           |     | Lapisan 3: Non-Blocking Lock   |
  | SELECT ... FOR UPDATE         |     | FOR UPDATE SKIP LOCKED         |
  | Mengunci baris item / res     |     | Lewati baris yang lagi dikunci |
  | Request lain pada baris sama  |     | user agar worker tidak macet   |
  | mengantre dengan tertib       |     | dan bisa lanjut ke baris lain  |
  +-------------------------------+     +--------------------------------+
              |                                           |
              +---------------------+---------------------+
                                    |
                                    v
  +----------------------------------------------------------------------+
  |        Lapisan 5: Database Check Constraints (Benteng Terakhir)      |
  |  total_stock >= 0 | reserved_stock >= 0 | reserved <= total_stock    |
  +----------------------------------------------------------------------+
```

Berikut penjelasan lengkap untuk masing-masing lapisan beserta letak kodenya:

### Lapisan 1: Database Transaction (Bungkus Atomik)

- **File dan fungsi:** `ExecTx` di `internal/repository/db.go`.
- **Cara kerja:**
  Setiap proses yang mengubah lebih dari satu hal (seperti mengubah stok sekaligus membuat reservasi) dibungkus dengan `ExecTx`. Di dalamnya, Go membuka transaksi lewat `BeginTx`, menjalankan seluruh query menggunakan objek transaksi `tx`, lalu memanggil `tx.Commit()` jika semua langkah berhasil. Jika ada satu langkah saja yang mengembalikan error atau terjadi `panic`, `ExecTx` otomatis memanggil `tx.Rollback()` sehingga seluruh perubahan sebelumnya dibatalkan.
- **Kenapa penting:**
  Mencegah kondisi data setengah jadi, misalnya `reserved_stock` sudah bertambah tetapi data di tabel `reservations` gagal tersimpan.

### Lapisan 2: Pessimistic Row-Level Locking (`SELECT ... FOR UPDATE`)

- **File dan fungsi:**
  - `FindByIDWithLock` di `internal/repository/item_repository.go` (mengunci baris di tabel `items`).
  - `FindByIDWithLock` di `internal/repository/reservation_repository.go` (mengunci baris di tabel `reservations`).
  - `ReserveStock` dan `ConfirmReservation` di `internal/service/inventory_service.go` (alur bisnis yang memanggil kedua fungsi di atas di dalam `ExecTx`).
- **Cara kerja pada `ReserveStock`:**
  1. Memvalidasi bahwa jumlah pesanan lebih dari 0.
  2. Memulai transaksi melalui `ExecTx`.
  3. Memanggil `itemRepo.FindByIDWithLock` yang menjalankan query `SELECT ... FROM items WHERE id = $1 FOR UPDATE`. PostgreSQL langsung mengunci khusus baris barang tersebut.
  4. Mengecek `item.AvailableStock() < req.Quantity`. Jika tidak cukup, mengembalikan `ErrInsufficientStock` dan transaksi di-rollback.
  5. Jika cukup, memanggil `itemRepo.IncrementReservedStock` dan `reservationRepo.Create`.
  6. Menutup transaksi dengan `Commit`, sehingga kunci baris dilepas dan permintaan berikutnya yang mengantre bisa membaca angka stok terbaru.
- **Cara kerja pada `ConfirmReservation`:**
  1. Memulai transaksi melalui `ExecTx`.
  2. Memanggil `reservationRepo.FindByIDWithLock` untuk mengunci baris reservasi agar tidak terjadi konfirmasi ganda.
  3. Memeriksa apakah statusnya sudah `CONFIRMED` atau sudah melewati `expires_at`.
  4. Memanggil `itemRepo.FindByIDWithLock` untuk mengunci baris barang terkait.
  5. Mengubah status reservasi menjadi `CONFIRMED` lewat `reservationRepo.UpdateStatus` dan mengurangi stok fisik serta stok reservasi lewat `itemRepo.CommitPhysicalStock`.
  6. Melakukan `Commit` untuk menyimpan perubahan dan melepas kedua kunci.
- **Kenapa pakai Row-Level Lock (kunci per baris), bukan kunci seluruh tabel?**
  Jika Pengguna A sedang memesan `item_1`, hanya baris `item_1` yang dikunci. Pengguna C yang sedang memesan `item_2` tetap bisa dilayani di waktu bersamaan tanpa perlu menunggu Pengguna A selesai.

### Lapisan 3: Non-Blocking Lock untuk Background Worker (`FOR UPDATE SKIP LOCKED`)

- **File dan fungsi:**
  - `ExpireBatch` di `internal/repository/reservation_repository.go`.
  - `CleanupExpiredReservations` di `internal/service/inventory_service.go`.
  - `CleanupWorker` dan method `Start` di `internal/worker/cleanup_worker.go`.
- **Cara kerja:**
  `CleanupWorker` menggunakan `time.NewTicker` untuk berjalan secara berkala (bawaannya setiap 10 detik, diatur oleh `CLEANUP_INTERVAL_SECONDS`). Setiap kali jalan, worker memanggil `ExpireBatch` dengan batas 100 baris per siklus.
  Di dalam query SQL `ExpireBatch`, PostgreSQL memilih reservasi berstatus `ACTIVE` yang sudah melewati `expires_at` menggunakan klausa `FOR UPDATE SKIP LOCKED`, mengubah statusnya menjadi `EXPIRED`, lalu mengembalikan jumlah `reserved_stock` yang sesuai pada tabel `items` dalam satu query atomik (CTE).
- **Kenapa pakai `SKIP LOCKED`?**
  Berbeda dengan `FOR UPDATE` biasa yang memaksa transaksi menunggu jika baris sedang dikunci, `SKIP LOCKED` memerintahkan PostgreSQL untuk langsung melewati baris yang sedang dikunci proses lain (misalnya pengguna yang sedang melakukan konfirmasi, atau instance worker lain jika aplikasi dijalankan di beberapa server sekaligus). Dengan begitu, worker tidak pernah macet menunggu dan langsung membersihkan reservasi kedaluwarsa lainnya.

### Lapisan 4: Connection Pooling (Membatasi Koneksi Database)

- **File dan fungsi:** `NewDB` di `internal/repository/db.go`.
- **Cara kerja:**
  Saat koneksi ke PostgreSQL dibuka, aplikasi menetapkan dua batas penting:
  - `db.SetMaxOpenConns(25)`: Maksimal 25 koneksi aktif ke PostgreSQL pada saat bersamaan.
  - `db.SetMaxIdleConns(10)`: Maksimal 10 koneksi menganggur yang tetap disimpan agar siap dipakai ulang tanpa biaya membuat koneksi baru.
- **Kenapa penting:**
  Jika 100 permintaan masuk serentak, maksimal 25 koneksi yang berjalan langsung ke PostgreSQL sementara 75 sisanya mengantre dengan tertib di memori Go sampai ada koneksi yang selesai dipakai. PostgreSQL terlindungi dari kelebihan beban koneksi.

### Lapisan 5: Database Check Constraints (Benteng Pengaman Terakhir)

- **File:**
  - `migrations/000001_create_items.up.sql`
  - `migrations/000002_create_reservations.up.sql`
- **Aturan yang dipasang langsung di tabel database:**
  - `chk_total_stock_non_negative`: `total_stock >= 0`
  - `chk_reserved_stock_non_negative`: `reserved_stock >= 0`
  - `chk_reserved_not_exceed_total`: `reserved_stock <= total_stock`
  - Pada tabel `reservations`: `quantity > 0`
- **Kenapa penting:**
  Ini adalah jaring pengaman terakhir di level database. Seandainya suatu saat ada kesalahan logika di kode aplikasi Go (misalnya ada query baru yang lupa memakai lock), PostgreSQL sendiri akan menolak perubahan yang membuat stok negatif atau `reserved_stock` melampaui `total_stock`.

### Lapisan 6: Manajemen Goroutine dan Graceful Shutdown

- **File dan fungsi:** `main` di `cmd/server/main.go` dan `Start` di `internal/worker/cleanup_worker.go`.
- **Cara kerja:**
  1. Di `cmd/server/main.go`, aplikasi menjalankan `go cleanupWorker.Start(workerCtx)` dan `go srv.ListenAndServe()` pada goroutine terpisah agar server HTTP dan pembersih reservasi berjalan paralel.
  2. Aplikasi mendengarkan sinyal berhenti dari sistem operasi (`SIGINT` dan `SIGTERM`) melalui channel `quit`.
  3. Saat sinyal berhenti diterima, `workerCancel()` dipanggil agar `CleanupWorker` berhenti dengan rapi melalui `case <-ctx.Done()`.
  4. Selanjutnya `srv.Shutdown(ctx)` diberi batas waktu 5 detik untuk menyelesaikan permintaan HTTP dan transaksi database yang sedang aktif sebelum proses benar-benar dimatikan.
- **Kenapa penting:**
  Mencegah transaksi database terputus paksa di tengah jalan saat server di-restart atau di-deploy ulang.

---

## 5. Cara Project Ini Menguji Concurrency

Untuk membuktikan bahwa mekanisme di atas benar-benar mencegah overselling saat lonjakan trafik, project ini menyediakan pengujian otomatis pada fungsi `TestReserveStock_HighConcurrency` di file `tests/inventory_test.go`.

Alur pengujiannya adalah sebagai berikut:

1. Test membuat 1 barang dengan stok awal 10 unit (`initialStock = 10`).
2. Test meluncurkan 100 goroutine (`concurrentRequests = 100`) untuk menyimulasikan 100 pengguna berbeda yang mengincar barang yang sama.
3. Seluruh 100 goroutine ditahan pada satu garis start menggunakan channel `startSignal` (`<-startSignal`).
4. Begitu `close(startSignal)` dipanggil, semua 100 goroutine lepas secara serentak dan langsung menembak endpoint `POST /api/v1/inventory/reserve` pada waktu bersamaan.
5. Penghitungan jumlah permintaan yang berhasil dan gagal menggunakan `atomic.AddInt64` agar penghitungan di dalam kode test sendiri bebas dari race condition, dan `sync.WaitGroup` dipakai untuk menunggu seluruh 100 goroutine selesai.
6. Test memverifikasi bahwa:
   - Tepat 10 permintaan berhasil (`successCount == 10`) dan 90 permintaan gagal (`failureCount == 90`).
   - Di tabel `items`, nilai `total_stock` tetap 10 dan `reserved_stock` tepat 10 (tidak melebihi 10).
   - Di tabel `reservations`, jumlah baris berstatus `ACTIVE` untuk barang tersebut tepat 10.

### Cara Menjalankan Test

Pastikan database PostgreSQL untuk test sudah berjalan dan migrasi sudah diterapkan, lalu jalankan salah satu perintah berikut dari root project (didefinisikan di `Makefile`):

```bash
# Menjalankan seluruh integration test termasuk concurrency test
make test

# Menjalankan test dengan Go race detector untuk mendeteksi data race di memori Go
make test-race
```

---

## 6. Catatan Tambahan dari Kode Saat Ini

Saat mempelajari kode aslinya lebih dekat, ada dua perilaku aktual yang penting diketahui sebagai bahan belajar lanjutan:

1. **Rollback pada Lazy Expiration di `ConfirmReservation`**
   Di `internal/service/inventory_service.go`, saat pengguna mencoba mengonfirmasi reservasi yang sudah melewati `expires_at` tetapi statusnya masih `ACTIVE`, kode memanggil `reservationRepo.UpdateStatus` menjadi `EXPIRED` dan `itemRepo.ReleaseReservedStock`, lalu mengembalikan `model.ErrReservationExpired`.
   Namun karena `ExecTx` di `internal/repository/db.go` otomatis memanggil `tx.Rollback()` setiap kali callback mengembalikan error (non-nil), perubahan status dan pengembalian stok di dalam blok tersebut ikut dibatalkan oleh transaksi. Akibatnya, pelepasan stok untuk reservasi yang kedaluwarsa sebenarnya baru benar-benar tersimpan saat `CleanupWorker` menjalankan `ExpireBatch`.

2. **Nilai `RowsAffected` pada Log `ExpireBatch`**
   Di `internal/repository/reservation_repository.go`, query CTE pada `ExpireBatch` diakhiri dengan pernyataan `UPDATE items`. Karena itu, `result.RowsAffected()` mengembalikan jumlah baris `items` yang diperbarui, bukan jumlah baris `reservations` yang diubah menjadi `EXPIRED`. Misalnya jika ada 5 reservasi kedaluwarsa untuk 1 barang yang sama dalam satu siklus, angka yang dicetak oleh log di `internal/worker/cleanup_worker.go` adalah 1, bukan 5.

---

## Ringkasan Peta File Terkait Concurrency

| Bagian | File | Fungsi atau Aturan Utama |
| --- | --- | --- |
| Server dan graceful shutdown | `cmd/server/main.go` | `main`, `workerCancel`, `srv.Shutdown` |
| Connection pool dan transaksi | `internal/repository/db.go` | `NewDB`, `ExecTx` |
| Row lock pada barang | `internal/repository/item_repository.go` | `FindByIDWithLock`, `IncrementReservedStock`, `CommitPhysicalStock`, `ReleaseReservedStock` |
| Row lock dan batch cleanup reservasi | `internal/repository/reservation_repository.go` | `FindByIDWithLock`, `ExpireBatch` |
| Alur bisnis reservasi dan konfirmasi | `internal/service/inventory_service.go` | `ReserveStock`, `ConfirmReservation`, `CleanupExpiredReservations` |
| Worker pembersih berkala | `internal/worker/cleanup_worker.go` | `CleanupWorker`, `Start` |
| Constraint stok di database | `migrations/000001_create_items.up.sql` | `chk_total_stock_non_negative`, `chk_reserved_stock_non_negative`, `chk_reserved_not_exceed_total` |
| Constraint quantity di database | `migrations/000002_create_reservations.up.sql` | `CHECK (quantity > 0)` |
| Pengujian high concurrency | `tests/inventory_test.go` | `TestReserveStock_HighConcurrency` |
