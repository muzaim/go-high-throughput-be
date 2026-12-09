# Tasks

## 1. Pembuatan Dokumen Panduan Concurrency

- [x] 1.1 Buat file `CONCURRENCY.md` di root repository dengan bahasa Indonesia yang ramah untuk developer junior, minim simbol (tanpa emoji atau simbol hiasan), mencakup pengenalan concurrency pada skenario flash sale, dampak jika concurrency tidak ditangani beserta diagram ASCII perbandingan Tanpa Lock vs Dengan Lock, serta konsep stok dan diagram ASCII siklus hidup reservasi (`Reserve`, `Confirm`, `Expired`), lalu verifikasi semua bagian dan diagram ASCII tampil rapi tanpa karakter non-ASCII pada blok diagram.
- [x] 1.2 Lengkapi `CONCURRENCY.md` dengan diagram ASCII arsitektur 6 lapis dan penjelasan rinci setiap lapisan beserta referensi path file dan nama fungsi yang akurat (`ExecTx` di `internal/repository/db.go`, `FindByIDWithLock` di `internal/repository/item_repository.go` dan `internal/repository/reservation_repository.go`, `ReserveStock` dan `ConfirmReservation` di `internal/service/inventory_service.go`, `ExpireBatch` dan `CleanupWorker` di `internal/worker/cleanup_worker.go`, connection pool di `internal/repository/db.go`, check constraints di `migrations/000001_create_items.up.sql` dan `migrations/000002_create_reservations.up.sql`, serta graceful shutdown di `cmd/server/main.go`), lalu verifikasi seluruh path file dan nama fungsi yang dirujuk memang ada di repository.
- [x] 1.3 Tambahkan bagian penjelasan concurrency test (`TestReserveStock_HighConcurrency` di `tests/inventory_test.go`) beserta perintah menjalankan test (`make test` / `make test-race`) dan bagian catatan temuan perilaku aktual kode saat ini (rollback lazy expiration di `ConfirmReservation` dan nilai `RowsAffected` di `ExpireBatch`) ke `CONCURRENCY.md`, lalu verifikasi semua tautan internal dan referensi simbol kode akurat.

## 2. Integrasi Referensi di README Utama

- [x] 2.1 Perbarui `README.md` untuk menambahkan tautan ke `CONCURRENCY.md` pada bagian Project Layout dan/atau bagian dokumentasi terkait tanpa mengubah struktur bahasa Inggris yang ada, lalu verifikasi file `README.md` tetap rapi dan tautan relatif ke `CONCURRENCY.md` valid.
- [x] 2.2 Verifikasi akhir bahwa tidak ada file kode Go, migrasi SQL, atau file test yang ikut berubah (`git status` hanya menunjukkan `CONCURRENCY.md`, `README.md`, dan folder change OpenSpec).
