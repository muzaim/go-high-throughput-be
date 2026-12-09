# Design

## Context

Lihat `proposal.md` bagian Why untuk latar belakang perubahan ini. Saat ini `README.md` di root repository ditulis dalam bahasa Inggris dengan format ringkas (fitur teknis, tech stack, layout, quickstart, daftar endpoint, dan perintah test). Sementara itu, implementasi penanganan concurrency tersebar di beberapa layer Go dan migrasi SQL PostgreSQL (`cmd/server/main.go`, `internal/repository/db.go`, `internal/repository/item_repository.go`, `internal/repository/reservation_repository.go`, `internal/service/inventory_service.go`, `internal/worker/cleanup_worker.go`, `migrations/000001_create_items.up.sql`, `migrations/000002_create_reservations.up.sql`, dan `tests/inventory_test.go`).

## Goals / Non-Goals

**Goals:**
- Menyediakan satu dokumen panduan concurrency yang utuh, runtut, dan mudah dicerna oleh developer junior dalam bahasa Indonesia yang baik dan benar.
- Menjaga gaya penulisan tetap bersih tanpa banyak simbol hiasan (tanpa emoji atau format simbolik berlebihan) serta menggunakan diagram plain ASCII agar selalu rapi di GitHub, IDE, maupun terminal.
- Menautkan setiap konsep concurrency secara langsung ke file dan nama fungsi asli di codebase agar pembaca bisa langsung melacak implementasinya.

**Non-Goals:**
- Tidak mengubah implementasi kode Go, query SQL, maupun test suite (termasuk tidak memperbaiki temuan rollback di `ConfirmReservation` atau nilai `RowsAffected` di `ExpireBatch`).
- Tidak menerjemahkan atau menulis ulang seluruh isi `README.md` yang berbahasa Inggris.

## Decisions

1. **Penempatan di file terpisah `CONCURRENCY.md` dengan tautan dari `README.md`**
   - *Alasan:* Menjaga `README.md` tetap ringkas dan konsisten berbahasa Inggris sebagai panduan quickstart, sementara panduan pembelajaran concurrency yang panjang dan berbahasa Indonesia memiliki ruang baca yang nyaman di `CONCURRENCY.md`.
   - *Alternatif yang dipertimbangkan:* Menaruh seluruh penjelasan langsung di `README.md` atau di bawah folder `docs/`. Menaruh langsung di `README.md` akan mencampur bahasa dan membuat README utama terlalu panjang; menaruh di root sebagai `CONCURRENCY.md` membuatnya langsung terlihat sejajar dengan `README.md` dan `ARCHITECTURE.md`.

2. **Penggunaan diagram plain ASCII alih-alih Mermaid atau gambar statis**
   - *Alasan:* Plain ASCII (karakter `+`, `-`, `|`, `v`, `>`) mudah dirawat di Git, minim simbol khusus, tidak bergantung pada renderer eksternal, dan terbaca konsisten di terminal maupun viewer Markdown mana pun.
   - *Alternatif yang dipertimbangkan:* Diagram Mermaid atau gambar PNG. Mermaid bisa gagal render di beberapa viewer lokal, sedangkan gambar statis sulit diperbarui saat kode berubah.

3. **Struktur enam bagian berurutan dari konsep dasar hingga pembuktian**
   - *Alasan:* Developer junior lebih mudah memahami "kenapa masalahnya ada" sebelum masuk ke kode. Struktur yang dipakai:
     1. Pengenalan concurrency dan konteks flash sale.
     2. Dampak jika concurrency tidak ditangani (race condition, overselling, double confirm, tabrakan dengan worker, data setengah jadi, kehabisan koneksi) lengkap dengan diagram perbandingan Tanpa Lock vs Dengan Lock.
     3. Konsep stok (`total_stock`, `reserved_stock`, `available_stock`) dan siklus hidup reservasi (diagram alur Reserve, Confirm, Expired).
     4. Arsitektur menyeluruh (diagram 6 lapis) dan rincian tiap lapis beserta rujukan file dan fungsi: `ExecTx`, `SELECT ... FOR UPDATE`, `FOR UPDATE SKIP LOCKED`, connection pooling, check constraints, serta goroutine dan graceful shutdown.
     5. Cara pembuktian melalui concurrency test (`TestReserveStock_HighConcurrency`).
     6. Catatan temuan aktual pada kode saat ini (lazy expiration rollback di `ConfirmReservation` dan `RowsAffected` pada `ExpireBatch`) sebagai bahan belajar lanjutan.

## Risks / Trade-offs

- **Dokumentasi bisa tertinggal jika kode berubah di masa depan** -> Mitigasi: merujuk ke nama file dan nama fungsi (bukan hanya nomor baris mentah), serta memberi catatan bahwa panduan ini mencerminkan kondisi kode saat dokumen dibuat.
- **Pembaca bisa bingung dengan temuan perilaku `ConfirmReservation` dan `ExpireBatch`** -> Mitigasi: menempatkan keduanya di bagian khusus "Catatan Tambahan dari Kode Saat Ini" agar terpisah jelas dari alur desain utama.
