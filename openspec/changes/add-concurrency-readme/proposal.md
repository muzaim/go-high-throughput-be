# Proposal

## Why

Project Flash Sale Inventory Reservation ini menggunakan beberapa lapisan penanganan concurrency di Go dan PostgreSQL, tetapi belum memiliki dokumentasi mendalam berbahasa Indonesia yang ramah untuk developer junior. Menambahkan panduan khusus akan memudahkan pemahaman mengenai alasan concurrency harus ditangani, risiko jika tidak ditangani, letak kode yang berperan, serta alur kerja sistem secara menyeluruh lengkap dengan diagram.

## What Changes

- Menambahkan file dokumentasi baru `CONCURRENCY.md` di root repository yang menjelaskan cara kerja concurrency di project ini secara detail dalam bahasa Indonesia yang mudah dipahami developer junior, minim simbol, dilengkapi gambar ilustrasi perbandingan Tanpa Lock vs Dengan Lock (`docs/images/perbandingan-lock.png`) dan diagram ASCII untuk alur lainnya.
- Menambahkan tautan referensi dari `README.md` menuju `CONCURRENCY.md` agar pembaca mudah menemukannya.
- Mencatat dua temuan perilaku aktual pada kode saat ini (perilaku rollback pada lazy expiration di `ConfirmReservation` dan nilai `RowsAffected` pada `ExpireBatch`) sebagai catatan pembelajaran di dalam dokumentasi, tanpa mengubah kode aplikasi Go pada change ini.

## Capabilities

### New Capabilities

_(Tidak ada — change ini murni penambahan dokumentasi dan tidak mengubah perilaku sistem; `skip_specs: true` diatur pada `.openspec.yaml`.)_

### Modified Capabilities

_(Tidak ada.)_

## Impact

- File baru: `CONCURRENCY.md`, `docs/images/perbandingan-lock.png`
- File yang diperbarui: `README.md` (penambahan tautan ke `CONCURRENCY.md`)
- Tidak ada perubahan pada kode Go, skema database, API contract, atau dependency.
