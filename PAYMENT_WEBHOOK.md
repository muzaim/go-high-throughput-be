# Panduan Payment Webhook pada Project Flash Sale Inventory

Dokumen ini menjelaskan cara kerja Payment Webhook secara aman pada sistem reservasi stok flash sale. Penjelasan disusun bertahap agar mudah dipahami oleh developer junior, mulai dari alasan dasarnya, risiko jika tidak ditangani dengan benar, skenario krusial saat pembayaran terlambat masuk, arsitektur pengamanan berlapis, contoh referensi kode, hingga cara mengujinya.

Catatan penting: Saat dokumen ini dibuat, endpoint Payment Webhook belum diimplementasikan di codebase project ini (saat ini baru tersedia endpoint konfirmasi langsung `POST /api/v1/inventory/confirm` di `internal/handler/inventory_handler.go` dan `ConfirmReservation` di `internal/service/inventory_service.go`). Dokumen ini berfungsi sebagai panduan konsep dan rancangan referensi sebelum kamu mengintegrasikan payment gateway seperti Midtrans, Xendit, atau Stripe.

---

## 1. Apa itu Payment Webhook dan Kenapa Penting?

Bayangkan kamu membeli barang di toko online dan membayar lewat transfer Virtual Account, QRIS, atau dompet digital. Proses pembayaran itu tidak terjadi di server backend toko, melainkan di sistem pihak ketiga yang disebut Payment Gateway (misalnya Midtrans, Xendit, atau Stripe).

Lalu bagaimana server backend tahu bahwa user benar-benar sudah membayar?

Ada dua cara yang sering dibayangkan pemula, tetapi hanya satu yang aman:

1. **Cara yang keliru (mengandalkan browser user):** Setelah membayar, halaman website memanggil `POST /api/v1/inventory/confirm` langsung dari browser user. Masalahnya, request dari browser bisa dimanipulasi lewat DevTools atau `curl` oleh orang jahil agar seolah-olah sudah bayar, dan sebaliknya jika koneksi HP user putus tepat setelah bayar, browser tidak pernah memanggil endpoint konfirmasi.
2. **Cara yang benar (Payment Webhook):** Payment Gateway sendiri yang mengirim request HTTP `POST` dari server mereka ke server backend kita segera setelah pembayaran berhasil. Notifikasi server-ke-server inilah yang disebut **Payment Webhook** (atau payment callback).

Dengan webhook, keputusan mengubah reservasi menjadi lunas (`CONFIRMED`) dan memotong stok fisik hanya dipercaya jika datang langsung dari Payment Gateway yang terverifikasi, bukan dari pengakuan browser user.

---

## 2. Apa yang Terjadi Jika Payment Webhook Tidak Ditangani dengan Benar?

Menerima webhook terdengar sederhana seperti membuat endpoint `POST` biasa. Namun jika tidak diamankan dengan ketat, lima masalah fatal berikut bisa terjadi:

### a. Webhook Palsu (Tanpa Verifikasi Signature)
Endpoint webhook harus terbuka di internet agar Payment Gateway bisa menghubunginya. Jika backend tidak memeriksa tanda tangan digital (signature) pada header atau payload request, siapa pun bisa mengirim `POST` palsu berisi `"status": "PAID"` dan mendapatkan barang secara gratis tanpa pernah membayar.

### b. Stok Terpotong Berulang Kali (Tanpa Idempotency)
Di jaringan internet, Payment Gateway hampir selalu memiliki mekanisme retry (kirim ulang otomatis). Jika backend kita terlambat membalas atau terjadi gangguan jaringan sesaat, Payment Gateway bisa mengirim webhook yang sama 2 hingga 5 kali. Tanpa pengecekan idempotency, satu pembayaran yang sama bisa diproses berulang kali atau memicu error palsu.

### c. Tabrakan dengan Background Worker (Tanpa Row Lock)
Di project ini, `CleanupWorker` berjalan setiap 10 detik untuk membersihkan reservasi yang melewati batas 5 menit. Jika webhook `PAID` tiba di detik yang sama dengan `CleanupWorker` yang sedang mengubah reservasi tersebut menjadi `EXPIRED`, tanpa row lock (`SELECT ... FOR UPDATE`), status reservasi dan angka `reserved_stock` bisa saling menimpa dan menjadi tidak konsisten.

### d. Late Webhook (User Bayar Tepat di Batas Waktu Expired)
Ini adalah skenario klasik di sistem flash sale. User berhasil membayar di aplikasi bank pada menit ke-4 detik ke-59, tetapi notifikasi dari bank ke Payment Gateway baru masuk dan dikirim ke webhook kita pada menit ke-5 detik ke-2. Padahal pada menit ke-5 detik ke-1, `CleanupWorker` sudah menganggap reservasi `EXPIRED` dan mengembalikan stok ke antrean publik. Jika kasus ini tidak disiapkan, uang user sudah terpotong tetapi pesanannya gagal.

### e. Retry Storm (Balasan Lambat atau Selalu Balas 500)
Payment Gateway biasanya menunggu balasan HTTP `200 OK` dalam waktu singkat (misalnya 3 hingga 5 detik). Jika handler webhook melakukan banyak proses berat secara sinkron (seperti membuat PDF invoice atau mengirim email) sebelum membalas `200 OK`, atau membalas `500` untuk error bisnis yang sebenarnya permanen, Payment Gateway akan menganggap pengiriman gagal dan terus membanjiri server dengan pengiriman ulang.

### Grafik Perbandingan: Penanganan Webhook Tanpa Pengamanan vs Aman

![Perbandingan Penanganan Payment Webhook](docs/images/alur-payment-webhook.png)

---

## 3. Siklus Hidup Pembayaran dan Skenario Krusial Late Webhook

Saat Payment Webhook diintegrasikan ke alur project ini, perubahan status reservasi tidak lagi berhenti di `ACTIVE -> CONFIRMED` secara manual, melainkan mengikuti konfirmasi asinkron dari Payment Gateway.

Kondisi paling menantang terjadi pada **Late Webhook**, ketika user membayar tepat sebelum waktu 5 menit habis, tetapi `CleanupWorker` sudah lebih dulu menandai reservasi tersebut sebagai `EXPIRED`.

### Grafik Alur Skenario Late Webhook

![Skenario Krusial: Late Webhook](docs/images/late-webhook-flow.png)

Penjelasan dua pilihan penanganan saat webhook `PAID` datang untuk reservasi yang statusnya sudah `EXPIRED`:

- **Opsi A: Re-Reserve dan Confirm (Jika Stok Tersedia Kembali)**
  Backend mengunci baris barang dengan `SELECT ... FOR UPDATE`, lalu memeriksa apakah `available_stock >= quantity`. Jika barang tersebut kebetulan belum dibeli orang lain, backend langsung mengunci stok itu kembali, mengubah status reservasi menjadi `CONFIRMED`, dan mengurangi stok fisik. User tetap mendapatkan barangnya dengan mulus.
- **Opsi B: Auto-Refund atau Rekonsiliasi Manual (Jika Stok Sudah Habis)**
  Jika saat dicek stok barang sudah habis dibeli pengguna lain, backend dilarang keras memaksa memotong stok hingga minus (check constraint PostgreSQL di `migrations/000001_create_items.up.sql` juga akan menolaknya). Backend harus mencatat status khusus seperti `PAID_LATE_NO_STOCK`, lalu memicu API Refund ke Payment Gateway secara otomatis (atau memasukkan ke antrean tim operasional untuk pengembalian dana) serta memberi tahu user.

Pada kedua cabang di atas, backend **tetap harus membalas `HTTP 200 OK`** ke Payment Gateway karena notifikasi pembayarannya memang sudah valid diterima dan dicatat.

---

## 4. Cara Kerja 5 Lapis Pengamanan, Contoh Referensi, dan Kaitannya dengan Kode Project Ini

### Lapisan 1: Verifikasi Signature (Keaslian Pengirim)
Setiap Payment Gateway mengirim tanda tangan kriptografi (umumnya HMAC-SHA256 atau SHA-512) yang dihitung menggunakan **Server Key / Webhook Secret** yang hanya diketahui oleh server kita dan Payment Gateway.
- Backend menghitung ulang hash dari payload + secret yang tersimpan di environment variable.
- Perbandingan wajib memakai `hmac.Equal` (constant-time comparison) di Go agar aman dari timing attack.
- Jika signature tidak cocok, langsung tolak dengan `401 Unauthorized` sebelum menyentuh database.

### Lapisan 2: Idempotency Check (Mencegah Proses Ganda)
Simpan catatan setiap event webhook yang sudah diproses pada tabel khusus (misalnya `webhook_events`) dengan kolom `event_id` atau `idempotency_key` bertipe `UNIQUE`.
- Saat webhook masuk di dalam transaksi database, lakukan `INSERT ... ON CONFLICT DO NOTHING` atau cek apakah `event_id` sudah ada.
- Jika sudah pernah diproses sebelumnya, langsung hentikan proses bisnis dengan aman dan balas `200 OK` agar Payment Gateway berhenti melakukan retry.

### Lapisan 3: Database Transaction dan Row-Level Lock (`ExecTx` + `FOR UPDATE`)
Sama seperti yang sudah dijelaskan di `CONCURRENCY.md`:
- Bungkus seluruh pembaruan webhook dalam `ExecTx` (`internal/repository/db.go`).
- Kunci baris reservasi dengan `FindByIDWithLock` (`internal/repository/reservation_repository.go`) lalu kunci baris barang dengan `FindByIDWithLock` (`internal/repository/item_repository.go`).
- Urutan penguncian yang konsisten (selalu kunci `reservations` lebih dulu, baru `items`) penting untuk mencegah deadlock.

### Lapisan 4: Validasi Status dan Penanganan Late Payment
Setelah baris dikunci di dalam transaksi:
- Pastikan nominal pembayaran (`gross_amount`) yang dikirim webhook cocok dengan harga dan `quantity` reservasi.
- Jika status reservasi `CONFIRMED`: artinya sudah pernah lunas, langsung keluar dan balas `200 OK`.
- Jika status `ACTIVE`: jalankan alur konfirmasi normal (ubah jadi `CONFIRMED` dan kurangi `total_stock` serta `reserved_stock`).
- Jika status `EXPIRED`: jalankan logika **Late Webhook** (Opsi A re-reserve jika `AvailableStock() >= quantity`, atau Opsi B catat refund jika stok habis).

### Lapisan 5: Balas `HTTP 200 OK` dengan Cepat
Setelah transaksi database selesai (`Commit`), segera kembalikan respons `200 OK`. Tugas tambahan seperti mengirim email struk atau notifikasi WhatsApp sebaiknya dijalankan secara asinkron (lewat antrean worker atau goroutine terpisah) agar tidak membuat Payment Gateway menunggu terlalu lama.

### Contoh Referensi Skema Tabel `webhook_events` (SQL)

```sql
CREATE TABLE IF NOT EXISTS webhook_events (
    event_id VARCHAR(128) PRIMARY KEY,
    reservation_id VARCHAR(64) NOT NULL,
    provider VARCHAR(32) NOT NULL,
    payment_status VARCHAR(32) NOT NULL,
    raw_payload JSONB NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Contoh Referensi Verifikasi Signature dan Handler Webhook (Go + Gin)

Potongan kode berikut adalah contoh referensi (belum ada di codebase saat ini) yang mengikuti gaya `internal/handler/inventory_handler.go` dan `internal/service/inventory_service.go`:

```go
// Contoh verifikasi signature HMAC-SHA512 di layer handler atau middleware
func verifyWebhookSignature(rawBody []byte, receivedSig string, secretKey string) bool {
	mac := hmac.New(sha512.New, []byte(secretKey))
	mac.Write(rawBody)
	expectedSig := hex.EncodeToString(mac.Sum(nil))
	return hmac.Equal([]byte(expectedSig), []byte(receivedSig))
}

// Contoh handler webhook di Gin
func (h *WebhookHandler) HandlePaymentWebhook(c *gin.Context) {
	rawBody, err := io.ReadAll(c.Request.Body)
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid body"})
		return
	}

	signature := c.GetHeader("X-Webhook-Signature")
	if !verifyWebhookSignature(rawBody, signature, h.webhookSecret) {
		// Tolak pengirim palsu sebelum menyentuh database
		c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid signature"})
		return
	}

	var payload PaymentWebhookPayload
	if err := json.Unmarshal(rawBody, &payload); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid json"})
		return
	}

	// Proses di service: cek idempotency -> ExecTx -> FindByIDWithLock -> update stok
	if err := h.inventoryService.ProcessPaymentWebhook(c.Request.Context(), &payload, rawBody); err != nil {
		// Error sementara (misalnya DB timeout) boleh balas 500 agar gateway retry
		c.JSON(http.StatusInternalServerError, gin.H{"error": "temporary error"})
		return
	}

	// Balas 200 OK secepat mungkin agar gateway berhenti mengirim ulang
	c.JSON(http.StatusOK, gin.H{"status": "received"})
}
```

### Kaitannya dengan Kode Project Ini Saat Ini

Jika nanti kamu mengubah konfirmasi manual menjadi berbasis Payment Webhook di project ini, bagian kode yang akan bersinggungan langsung adalah:

1. **Endpoint Konfirmasi Saat Ini (`internal/handler/inventory_handler.go` & `internal/routes/routes.go`)**
   Saat ini `POST /api/v1/inventory/confirm` memanggil `Confirm` di `internal/handler/inventory_handler.go`, yang langsung meneruskan ke `ConfirmReservation`. Pada sistem produksi dengan Payment Gateway, endpoint ini tidak lagi dipanggil bebas untuk melunasi pesanan dari frontend; pelunasan dipicu oleh endpoint baru misalnya `POST /api/v1/webhooks/payment`.
2. **Logika Bisnis Konfirmasi (`ConfirmReservation` di `internal/service/inventory_service.go`)**
   Fungsi `ConfirmReservation` sudah memiliki kerangka penguncian yang sangat baik: membuka transaksi lewat `ExecTx`, mengunci reservasi dengan `reservationRepo.FindByIDWithLock`, lalu mengunci item dengan `itemRepo.FindByIDWithLock`, dan memotong stok lewat `itemRepo.CommitPhysicalStock`.
   Perbedaan utamanya saat nanti dipakai untuk webhook adalah: jika reservasi berstatus `EXPIRED` tetapi webhook menyatakan uang sudah berhasil dibayar (`PAID`), sistem tidak boleh sekadar mengembalikan `ErrReservationExpired` dan melakukan rollback, melainkan harus menjalankan cabang penanganan **Late Webhook** (Opsi A re-reserve atau Opsi B catat refund).
3. **Interaksi dengan `CleanupWorker` (`internal/worker/cleanup_worker.go`)**
   Karena `CleanupWorker` memakai `FOR UPDATE SKIP LOCKED` di `ExpireBatch` (`internal/repository/reservation_repository.go`), jika webhook sedang memproses konfirmasi untuk sebuah reservasi, `CleanupWorker` tidak akan menabrak baris yang sama. Sebaliknya, jika `CleanupWorker` selesai lebih dulu sebelum webhook masuk, mekanisme Late Webhook yang akan menyelamatkannya.

---

## 5. Cara Simulasi Pengujian Payment Webhook

Saat kamu nanti mengimplementasikan handler Payment Webhook di project ini, ada 4 skenario uji utama yang wajib diuji (bisa lewat integration test di `tests/` atau lewat `curl` / Postman):

1. **Uji Signature Tidak Valid (Keamanan)**
   Kirim `POST /api/v1/webhooks/payment` dengan header `X-Webhook-Signature` sembarangan. Pastikan server langsung menolak dengan status `401 Unauthorized` dan stok di tabel `items` tidak berubah sama sekali.

2. **Uji Pembayaran Sukses (Happy Path)**
   Buat reservasi lewat `POST /api/v1/inventory/reserve`, lalu kirim webhook `PAID` dengan signature yang valid. Pastikan:
   - Server membalas `200 OK`.
   - Status reservasi berubah dari `ACTIVE` menjadi `CONFIRMED`.
   - Di tabel `items`, `total_stock` dan `reserved_stock` sama-sama berkurang sesuai `quantity`.

3. **Uji Webhook Duplikat (Idempotency)**
   Kirim payload dan `event_id` yang persis sama sebanyak 3 kali berturut-turut (atau secara paralel memakai goroutine seperti pola `TestReserveStock_HighConcurrency` di `tests/inventory_test.go`). Pastikan:
   - Seluruh request membalas `200 OK`.
   - Stok di tabel `items` **hanya berkurang 1 kali**, bukan 3 kali.

4. **Uji Late Webhook (Bayar Saat Sudah Expired)**
   Siapkan baris reservasi dengan status `EXPIRED` (dan `reserved_stock` sudah dikembalikan), lalu kirim webhook `PAID`:
   - Jika `available_stock` masih cukup: pastikan sistem berhasil melakukan re-reserve dan stok terpotong sesuai pesanan.
   - Jika `available_stock` sudah 0: pastikan stok tidak menjadi minus, tidak melanggar check constraint database, dan tercatat status refund untuk user.

---

## 6. Catatan Penting untuk Production

- **Simpan Raw Payload untuk Audit:** Selalu simpan seluruh isi JSON mentah (`raw_payload`) dari webhook ke tabel log seperti `webhook_events`. Saat terjadi sengketa pembayaran dengan pelanggan atau tim keuangan, log mentah ini menjadi bukti paling akurat.
- **Jangan Percaya Status Tanpa Query Verifikasi Opsional:** Pada transaksi bernilai sangat besar, beberapa tim juga melakukan pengecekan ulang ke API status milik Payment Gateway sebelum mengirim barang fisik, sebagai lapisan verifikasi ganda setelah menerima webhook.
- **Pisahkan `200 OK` vs `500` saat Error:** Balas `200 OK` untuk error bisnis yang tidak akan berubah meski diulang (misalnya data reservasi tidak dikenal, status sudah final, atau duplikat). Balas `500 Internal Server Error` hanya untuk gangguan sementara (misalnya database sedang terputus) agar Payment Gateway melakukan retry di waktu berikutnya.

### Ringkasan Perbandingan: Endpoint Confirm Saat Ini vs Payment Webhook

| Aspek | `POST /api/v1/inventory/confirm` (Saat Ini) | Rancangan Payment Webhook |
| --- | --- | --- |
| Pihak pemanggil | Klien / aplikasi frontend langsung | Server Payment Gateway (Midtrans / Xendit / Stripe) |
| Verifikasi pengirim | Belum ada signature khusus | Wajib verifikasi HMAC signature di header |
| Penanganan duplikat | Mengembalikan `409 Conflict` (`ALREADY_CONFIRMED`) | Idempoten via `event_id`, tetap membalas `200 OK` |
| Jika status `EXPIRED` | Mengembalikan `409 Conflict` (`RESERVATION_EXPIRED`) | Jalankan alur Late Webhook (re-reserve atau auto-refund) |
| Keamanan stok & lock | `ExecTx` + `FindByIDWithLock` (`FOR UPDATE`) | Tetap memakai `ExecTx` + `FindByIDWithLock` (`FOR UPDATE`) |
| Audit log event | Belum ada tabel log event webhook | Tercatat di tabel `webhook_events` |
