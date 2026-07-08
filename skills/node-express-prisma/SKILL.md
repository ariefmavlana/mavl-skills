---
name: node-express-prisma
description: Gunakan skill ini untuk pekerjaan Node.js backend — Express route/middleware, schema Prisma, query Prisma Client, migration database via Prisma, seeding, atau setup driver adapter/koneksi database di ekosistem Node/TypeScript.
---

# Express + Prisma ORM

## Versi acuan

Per Juli 2026: **Prisma ORM v7 (v7.8.0+)** adalah major terbaru (v6.16+ sudah production-ready dengan arsitektur "Rust-free" berbasis TypeScript/WASM query compiler — sampai 3.4x lebih cepat dan bundle ~90% lebih kecil dibanding engine Rust lama). Project lama yang masih di v6 tetap valid dan didukung — jangan paksa upgrade tanpa alasan, tapi ketahui perbedaannya karena banyak tutorial online masih menunjukkan pola v6/v5.

## Perubahan besar Prisma v6 → v7 yang wajib diketahui

- **Driver adapter wajib**, bukan opsional. Koneksi database dikonfigurasi lewat `prisma.config.ts`, bukan lewat `url` di `datasource` block schema untuk kasus driver adapter.
  ```ts
  // prisma.config.ts
  import "dotenv/config";
  import { defineConfig, env } from "prisma/config";

  export default defineConfig({
    schema: "prisma/schema.prisma",
    migrations: { path: "prisma/migrations" },
    datasource: { url: env("DATABASE_URL") },
  });
  ```
  ```ts
  // lib/db.ts — instantiate client dengan driver adapter
  import { PrismaClient } from "../generated/prisma/client";
  import { PrismaPg } from "@prisma/adapter-pg";

  const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! });

  const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };
  export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });
  if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
  ```
- **Client middleware (`$use`) dihapus** — migrasi ke **Client Extensions** (`$extends`).
- **Auto-seeding setelah migrate dihapus** — jalankan seed script secara eksplisit (`prisma db seed`), tidak otomatis lagi setelah `prisma migrate dev`/`reset`.
- **`prisma generate` tidak lagi otomatis** dipanggil oleh `migrate dev`/`db push` — jalankan eksplisit setelah ubah schema, sebelum build.
- **Metrics preview feature dihapus** — pakai driver adapter underlying atau Client Extensions kalau butuh metrik.
- Enum TypeScript yang di-generate sekarang **konsisten pakai nama schema**, bukan mapped value — kalau upgrade dari v6, cek ulang kode yang bergantung pada value enum.
- Connection pool default sekarang ikut driver Node.js underlying, bisa beda dari default Prisma v6 (mis. `pg` driver tanpa connection timeout default, sedangkan Prisma v6 pakai default 5 detik) — cek dan set eksplisit kalau perlu perilaku lama.

## Pola generator client yang direkomendasikan

```prisma
generator client {
  provider = "prisma-client"        // generator baru, ESM-first — bukan "prisma-client-js" lama
  output   = "../src/generated/prisma"
  moduleFormat = "esm"
}

datasource db {
  provider = "postgresql"
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([email])
}

model Post {
  id        String   @id @default(uuid())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  String

  @@index([authorId, published])
}
```

## Pola query yang direkomendasikan

- Selalu **satu instance `PrismaClient` per aplikasi** (singleton) — jangan `new PrismaClient()` di setiap request. Di Next.js/serverless, simpan instance di module scope dengan guard `globalThis` (lihat contoh di atas) supaya tidak terlalu banyak koneksi saat hot-reload dev.
- Gunakan `$transaction` untuk operasi multi-step yang harus atomic:
  ```ts
  await prisma.$transaction(async (tx) => {
    const order = await tx.order.create({ data: {...} });
    await tx.inventory.update({ where: { id }, data: { stock: { decrement: qty } } });
    return order;
  });
  ```
- Untuk query kompleks (banyak join/agregasi berat), pertimbangkan **TypedSQL** atau raw query (`$queryRaw` dengan tagged template, bukan string concatenation) daripada memaksakan lewat query builder Prisma yang jadi tidak efisien.
- Gunakan `select`/`include` secara eksplisit sesuai kebutuhan endpoint — jangan `include` seluruh relasi "untuk jaga-jaga", ini membengkakkan payload dan query time.

## Seeding

```ts
// prisma/seed.ts
import { prisma } from "../src/lib/db";

async function main() {
  await prisma.user.upsert({
    where: { email: "admin@example.com" },
    update: {},
    create: { email: "admin@example.com", name: "Admin" },
  });
}

main().finally(() => prisma.$disconnect());
```
Jalankan eksplisit: `prisma db seed` (bukan otomatis, sejak v7). Gunakan `upsert` untuk seed yang aman dijalankan berulang.

## Express — pola yang direkomendasikan

- Struktur: pisahkan `routes/`, `controllers/`, `services/`, `middlewares/` — jangan taruh business logic langsung di route handler.
- Error handling terpusat di akhir middleware chain:
  ```ts
  app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
    console.error(err);
    res.status(err instanceof HttpError ? err.status : 500).json({ error: err.message });
  });
  ```
- Validasi input pakai **Zod** di awal handler/middleware — jangan percaya `req.body` mentah.
- Async route handler: Express 5 sudah native meneruskan rejected promise ke error handler; Express 4 tidak — kalau masih di Express 4, bungkus handler dengan wrapper (`express-async-errors` atau helper manual) supaya error async tidak silent crash.
- Baseline security middleware: `helmet`, `cors` (origin eksplisit, jangan `*` di production kalau butuh credential), `express-rate-limit` di endpoint publik/auth.

## Jebakan umum

- Membuat instance `PrismaClient` baru di setiap fungsi/handler — connection pool exhaustion di production.
- `DATABASE_URL` connection string hardcoded/ter-commit ke git — selalu lewat env var + `.env` yang di-gitignore.
- Lupa jalankan `prisma generate` setelah mengubah schema sebelum build — Prisma v7 tidak lagi auto-generate saat `migrate dev`/`db push`.
- Lupa `prisma db seed` eksplisit setelah migrate di v7, mengira seed otomatis jalan seperti v6.
- Asumsi error async tertangkap otomatis di Express 4 tanpa cek versi project.

## Hindari

- Menyarankan `prisma.$use()` (middleware) untuk project yang sudah di Prisma v7 — sudah dihapus, arahkan ke Client Extensions.
- String interpolation langsung ke `$queryRawUnsafe` dengan input user — risiko SQL injection; gunakan tagged template `$queryRaw` yang otomatis parameterized.
- `include` semua relasi tanpa pertimbangan payload/performance.
