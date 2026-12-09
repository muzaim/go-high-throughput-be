# Implementation Plan & Task Breakdown (`tasks.md`)

> **Instruksi untuk AI Agent:**
> 1. Kerjakan task secara berurutan dari atas ke bawah (**satu sub-phase per eksekusi**).
> 2. Selalu patuhi aturan arsitektur, struktur folder, dan standar response di `@architecture.md`.
> 3. Jangan lanjut ke Phase berikutnya sebelum Unit Test pada Phase saat ini **PASS (Hijau)**.
> 4. Setelah menyelesaikan satu item, ubah `[ ]` menjadi `[x]`.

---

## Phase 1: Project Initialization & Core Infrastructure
Tujuan: Menyiapkan kerangka dasar project, koneksi database, dan sistem error handling terpusat.

- [ ] **1.1 Setup Project & Dependencies**
  - Inisialisasi `package.json`, TypeScript (`tsconfig.json` strict mode), Express/Hono, Zod, Prisma, dan Vitest.
- [ ] **1.2 Database Schema & Migration (`prisma/schema.prisma`)**
  - Buat skema tabel `users`, `products`, `carts`, `cart_items`, `orders`, `order_items` sesuai `@architecture.md`.
  - Pastikan kolom harga menggunakan `Decimal` dan tambahkan index pada `slug` serta foreign keys.
- [ ] **1.3 Global Utilities & Middlewares**
  - Buat `src/utils/app-error.ts` (Custom class `AppError`).
  - Buat `src/utils/response.ts` (Helper format JSON `success` & `error` sesuai kontrak API).
  - Buat `src/middlewares/error.middleware.ts` untuk menangkap `AppError` dan `ZodError`.
- [ ] **1.4 Database Seed (`prisma/seed.ts`)**
  - Buat data dummy: 1 akun Admin, 1 akun Customer, dan 5 Produk awal.

---

## Phase 2: Authentication & Authorization Module (`src/modules/auth`)
Tujuan: Mengamankan endpoint untuk Customer dan Admin.

- [ ] **2.1 Auth Schema & Repository**
  - Buat validasi Zod untuk `RegisterInput` dan `LoginInput` di `auth.schema.ts`.
  - Buat query pencarian dan pembuatan user di `auth.repository.ts`.
- [ ] **2.2 Auth Service & JWT**
  - Implementasi *password hashing* (`bcrypt`) dan pembuatan token JWT di `auth.service.ts`.
- [ ] **2.3 Auth Middleware (`src/middlewares/auth.middleware.ts`)**
  - Buat middleware `requireAuth` (verifikasi JWT dari HttpOnly Cookie / Bearer Header).
  - Buat middleware `requireRole('ADMIN' | 'CUSTOMER')`.
- [ ] **2.4 Auth Controller & Unit Tests**
  - Buat endpoint `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`.
  - Tulis unit test di `auth.test.ts` (test login sukses, password salah, email duplikat).

---

## Phase 3: Product Catalog Module (`src/modules/products`)
Tujuan: Menampilkan daftar produk ke publik dan CRUD produk untuk Admin.

- [ ] **3.1 Product Schema & Repository**
  - Buat validasi Zod untuk filter/pagination (`page`, `limit`, `search`) dan `CreateProductInput`.
  - Buat query Prisma di `product.repository.ts`.
- [ ] **3.2 Product Service & Controller**
  - Endpoint Publik: `GET /api/products` (dengan pagination) dan `GET /api/products/:slug`.
  - Endpoint Admin: `POST /api/products`, `PATCH /api/products/:id`, `DELETE /api/products/:id` (soft delete `is_active = false`).
- [ ] **3.3 Product Unit Tests**
  - Tulis unit test di `product.test.ts` untuk memastikan pagination dan otorisasi Admin berjalan benar.

---

## Phase 4: Shopping Cart Module (`src/modules/cart`)
Tujuan: Memungkinkan Customer menambahkan, mengubah jumlah, dan menghapus barang di keranjang.

- [ ] **4.1 Cart Schema, Repository & Service**
  - Validasi ketersediaan stok produk sebelum barang dimasukkan ke `cart_items`.
  - Jika produk sudah ada di cart user, tambahkan `quantity`-nya (*upsert logic*).
- [ ] **4.2 Cart Endpoints & Tests**
  - Buat endpoint `GET /api/cart`, `POST /api/cart/items`, `PATCH /api/cart/items/:id`, `DELETE /api/cart/items/:id`.
  - Tulis unit test di `cart.test.ts` (termasuk skenario tambah barang melebihi stok).

---

## Phase 5: Checkout & Order Transaction (`src/modules/orders`) — *CRITICAL*
Tujuan: Memproses keranjang belanja menjadi pesanan dengan aman tanpa *race condition*.

- [ ] **5.1 Atomic Checkout Service (`order.service.ts`)**
  - Gunakan `prisma.$transaction` sesuai aturan di `@architecture.md`.
  - Langkah di dalam transaksi:
    1. Ambil semua item dari cart user.
    2. Cek stok terbaru tiap produk di DB (`stock >= quantity`). Jika kurang, *throw* `AppError(400, 'INSUFFICIENT_STOCK')` dan batalkan seluruh transaksi.
    3. Hitung `total_amount` menggunakan harga asli dari tabel `products` (bukan dari input request).
    4. Kurangi `products.stock`.
    5. Buat record di `orders` dan `order_items`.
    6. Kosongkan `cart_items` milik user.
- [ ] **5.2 Payment Webhook Simulation**
  - Buat endpoint `POST /api/orders/webhook` untuk mengubah status order dari `PENDING` menjadi `PAID` atau `CANCELLED` (kembalikan stok jika `CANCELLED`).
- [ ] **5.3 Concurrency & Edge-Case Tests (`order.test.ts`)**
  - Test skenario: Checkout berhasil, Checkout gagal karena stok habis di tengah jalan (pastikan stok produk lain tidak ikut terpotong / *rollback* berhasil).

---

## Phase 6: Frontend UI Integration (Next.js + Stitch/v0 Components)
Tujuan: Menghubungkan komponen hasil generate UI (Stitch/v0) ke Backend API.

- [ ] **6.1 Setup API Client & Auth State**
  - Setup `fetch` / `axios` wrapper dengan `credentials: 'include'` dan TanStack Query provider.
- [ ] **6.2 Halaman Katalog & Detail Produk (`/`, `/products/[slug]`)**
  - Integrasi komponen Card Produk dari Stitch/v0 dengan endpoint `GET /api/products`.
- [ ] **6.3 Cart Drawer & Checkout Flow (`/checkout`, `/orders`)**
  - Hubungkan tombol "Add to Cart" dan "Checkout" ke API disertai *loading state* & *toast notification*.
