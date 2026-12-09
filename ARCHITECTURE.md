# System Architecture: Mini E-Commerce API & Web

## 1. Project Overview
Aplikasi e-commerce sederhana (B2C) yang memungkinkan user melihat katalog produk, mengelola keranjang belanja (cart), melakukan checkout, dan membayar pesanan menggunakan Payment Gateway (Midtrans/Stripe).

## 2. Tech Stack (Strict)
AI Agent **WAJIB** menggunakan stack berikut dan dilarang menambah library baru tanpa instruksi:
- **Frontend:** Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Zustand (Client State), TanStack Query (Server State).
- **Backend:** Node.js + Express / Hono (TypeScript).
- **Database:** PostgreSQL 16 + Prisma ORM.
- **Validation:** Zod (Frontend & Backend).
- **Authentication:** JWT (HttpOnly Cookie) + bcrypt.
- **Testing:** Vitest (Unit/Integration) & Playwright (E2E).

---

## 3. Directory Structure (Modular / Layered Architecture)
Setiap fitur baru harus mengikuti pola **Feature-Based / Clean Architecture** berikut:

```text
src/
├── config/             # Env variables, DB connection, third-party configs
├── middlewares/        # Auth guard, error handler, rate limiter
├── modules/            # Domain modules (Vertical Slicing)
│   ├── auth/
│   ├── products/
│   │   ├── product.controller.ts   # HTTP Request/Response handling
│   │   ├── product.service.ts      # Business logic (NO direct DB query here)
│   │   ├── product.repository.ts   # Prisma DB queries only
│   │   ├── product.schema.ts       # Zod validation schemas & DTOs
│   │   └── product.test.ts         # Unit tests for service
│   ├── cart/
│   └── orders/
├── utils/              # Shared helpers (logger, response formatter, pagination)
└── app.ts              # Entry point & route registration
```

---

## 4. Database Schema (Core Entities)
Ringkasan relasi utama (detail lengkap ada di `prisma/schema.prisma`):

1. **users**: `id (UUID)`, `email (unique)`, `password_hash`, `role (CUSTOMER | ADMIN)`, `created_at`
2. **products**: `id (UUID)`, `name`, `slug (unique)`, `description`, `price (Decimal)`, `stock (Int)`, `image_url`, `is_active`
3. **carts**: `id (UUID)`, `user_id (FK)`
4. **cart_items**: `id (UUID)`, `cart_id (FK)`, `product_id (FK)`, `quantity (Int)`
5. **orders**: `id (UUID)`, `user_id (FK)`, `total_amount (Decimal)`, `status (PENDING | PAID | SHIPPED | CANCELLED)`, `payment_url`
6. **order_items**: `id (UUID)`, `order_id (FK)`, `product_id (FK)`, `price_at_purchase (Decimal)`, `quantity (Int)`

---

## 5. Core Business Logic & Critical Rules (Guardrails untuk AI)
AI harus mematuhi aturan bisnis berikut saat menulis kode di layer `service`:
- **Stock Concurrency (Sangat Penting):** Saat user melakukan `Checkout`, pengurangan stok (`products.stock`) dan pembuatan `orders` **WAJIB** dibungkus dalam **Database Transaction (`prisma.$transaction`)** dengan pengecekan `stock >= quantity` untuk mencegah *race condition* / *overselling*.
- **Price Integrity:** Harga barang di `order_items.price_at_purchase` harus diambil langsung dari database `products.price` saat checkout berlangsung, **DILARANG** mempercayai harga yang dikirim dari *request body* frontend.
- **Money Calculation:** Jangan gunakan tipe data `Float` untuk uang. Gunakan `Decimal` atau simpan dalam satuan terkecil (Rupiah bulat / Integer).

---

## 6. API Contract & Response Standard
Semua endpoint REST API wajib mengembalikan format JSON standar berikut:

### Success Response (200 / 201)
```json
{
  "success": true,
  "message": "Order created successfully",
  "data": {},
  "meta": { "page": 1, "limit": 10, "total": 50 }
}
```

### Error Response (400 / 401 / 403 / 404 / 500)
```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Stok produk 'Sepatu Lari' tersisa 2",
    "details": []
  }
}
```

---

## 7. Coding Conventions & AI Instructions
1. **No `any` Type:** Gunakan tipe TypeScript yang ketat atau inferensi dari Zod (`z.infer<typeof schema>`).
2. **Controller Tipis (Thin Controllers):** Controller hanya bertugas ekstrak `req.body/params`, panggil `Service`, lalu return `res.json()`. Dilarang menaruh `if-else` bisnis atau panggil `prisma` langsung di Controller.
3. **Centralized Error Handling:** Gunakan custom class `AppError(statusCode, errorCode, message)` dan lempar (`throw`) ke global error middleware. Jangan tulis `try-catch` berulang-ulang di setiap controller jika sudah ada `asyncHandler`.
