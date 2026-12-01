---
name: node-express-prisma
description: Gunakan skill ini untuk pekerjaan Node.js backend — Express route/middleware, schema Prisma, query Prisma Client, migration database via Prisma, seeding, atau setup driver adapter/koneksi database di ekosistem Node/TypeScript.
---

# 🚀 *Express* & *Prisma ORM*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **Prisma ORM:** `v7` (`7.10.1` stabil terakhir).
    > [!WARNING]
    > Tag npm `latest` untuk `prisma` saat ini menunjuk ke `8.0.0-rc` (*release candidate*). Pasang dengan versi eksplisit, misalnya `pnpm add -D prisma@7 && pnpm add @prisma/client@7`, sampai v8 dinyatakan stabil.
2.  **Express:** `5.3.0` (Express 5 meneruskan promise yang *reject* dari handler async ke error middleware secara otomatis). **helmet:** `8.3.0`. Node.js mengikuti skill `typescript-react-nextjs` (24/26 LTS).
3.  **Arsitektur WASM:** Menggunakan kompilator kueri berbasis *TypeScript* / *WASM* (tanpa ketergantungan mesin *Rust* eksternal), menghasilkan ukuran *bundle* hingga 90% lebih kecil dan eksekusi 3.4x lebih cepat dibanding versi terdahulu.

---

## 📁 Struktur Folder

```
src/
  app.ts               ← buat & konfigurasi app Express (tanpa listen), mudah dites
  server.ts            ← listen + graceful shutdown
  config/env.ts        ← validasi env dengan Zod
  modules/<domain>/    ← <domain>.routes.ts, <domain>.controller.ts, <domain>.service.ts, <domain>.schema.ts
  middlewares/         ← auth, validate, error-handler
  lib/prisma.ts        ← satu instance PrismaClient
prisma/
  schema.prisma  migrations/  seed.ts
prisma.config.ts
tests/
```

## ✍️ Konvensi Penulisan Kode

-   TypeScript strict (skill `typescript`), ESM, named export.
-   Nama file kebab-case dengan akhiran peran (`user.service.ts`); kelas/tipe PascalCase; fungsi/variabel camelCase.
-   Prisma: model PascalCase singular (`User`), field camelCase; petakan ke tabel/kolom snake_case dengan `@@map("users")` dan `@map("created_at")` agar SQL tetap konvensional.
-   Route tipis → controller (HTTP) → service (logika) → Prisma. Service tidak menyentuh `req`/`res`.

---

## 🚀 Perubahan Besar *Prisma v6* ke *v7* (Wajib Diikuti)

1.  **Driver Adapter Wajib:** Konfigurasi koneksi database wajib dideklarasikan melalui berkas `prisma.config.ts`, bukan lagi didefinisikan secara langsung di dalam blok `datasource` berkas skema (*schema*).
2.  **Penghapusan Client Middleware (`$use`):** Fitur ini telah dihapus sepenuhnya. Seluruh logika pencegatan (*intercepting logic*) wajib dimigrasikan ke fitur *Client Extensions* (`$extends`).
3.  **Auto-Seeding Dinonaktifkan:** Perintah `prisma migrate dev` dan `prisma db push` tidak lagi memicu proses pengisian data awal (*seeding*) secara otomatis. Pengisian data wajib dipanggil secara eksplisit menggunakan perintah `prisma db seed`.
4.  **Kompilasi Manual (`prisma generate`):** Generator kode klien tidak lagi berjalan otomatis saat migrasi selesai. Pengembang harus memanggil perintah `prisma generate` secara eksplisit setelah memodifikasi berkas skema.
5.  **Perubahan Connection Pool Bawaan:** Batas pool koneksi (*connection pool*) kini tunduk pada konfigurasi penggerak *Node.js* (*underlying driver*) yang digunakan, bukan lagi dikelola secara otomatis oleh *Prisma engine*.

### Contoh Konfigurasi Penggerak Database (`prisma.config.ts`)
```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: { path: "prisma/migrations" },
  datasource: { url: env("DATABASE_URL") },
});
```

### Instansiasi Klien Tunggal (`lib/db.ts`)
```ts
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! });

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };
export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

---

## 📄 Skema Generator Klien Terstandardisasi (`prisma/schema.prisma`)

```prisma
generator client {
  provider     = "prisma-client"        // Generator ESM-first, menggantikan "prisma-client-js"
  output       = "../src/generated/prisma"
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

---

## 💡 Pola Kueri (*Query Patterns*) yang Direkomendasikan

1.  **Singleton Pattern:** Selalu gunakan instansi klien tunggal (*singleton*) untuk mencegah kehabisan batas pool koneksi (*connection pool exhaustion*) pada lingkungan *serverless* atau *hot-reload*.
2.  **Atomic Transactions:** Gunakan metode `$transaction` untuk mengeksekusi beberapa langkah operasi basis data yang bersifat atomik:
    ```ts
    await prisma.$transaction(async (tx) => {
      const order = await tx.order.create({ data: {...} });
      await tx.inventory.update({ where: { id }, data: { stock: { decrement: qty } } });
      return order;
    });
    ```
3.  **TypedSQL & Raw Query:** Untuk kueri relasional yang sangat kompleks atau agregasi berat, gunakan fitur *TypedSQL* atau kueri mentah terparameterisasi (`$queryRaw` menggunakan *tagged templates*). Jangan pernah melakukan penggabungan string (*string concatenation*) demi menghindari celah *SQL injection*.
4.  **Eksplisit Select:** Selalu definisikan kolom yang dibutuhkan menggunakan parameter `select` atau `include` secara presisi. Hindari memuat seluruh relasi data tanpa pertimbangan guna meminimalkan latensi jaringan.

---

## 💾 Proses Seeding yang Aman (`prisma/seed.ts`)

```ts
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

---

## 🛡️ Standar Arsitektur *Express* Kelas Korporat

1.  **Pemisahan Tanggung Jawab:** Pisahkan struktur aplikasi secara tegas menjadi beberapa folder khusus: `routes/`, `controllers/`, `services/`, dan `middlewares/`. Logika bisnis tidak boleh ditaruh langsung di dalam *route handler*.
2.  **Penanganan Error Terpusat:** Tangkap seluruh kegagalan program dan salurkan melalui satu rantai penanganan *middleware* akhir (*middleware chain*):
    ```ts
    app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
      const status = err instanceof HttpError ? err.status : 500;
      logger.error({ err, path: req.path }, "request failed"); // detail lengkap hanya di log server
      // klien hanya menerima pesan aman; detail error 500 tidak pernah dikirim
      res.status(status).json({ error: status === 500 ? "Internal Server Error" : err.message });
    });
    ```
3.  **Validasi Input Boundary:** Lakukan verifikasi data masuk menggunakan pustaka *Zod* di tingkat pintu masuk jaringan (*middleware*). Jangan pernah mempercayai data mentah dari objek `req.body`.
4.  **Keamanan Dasar Jaringan:** Wajib menyertakan paket pengamanan standar seperti *helmet*, konfigurasi *CORS origin* yang eksplisit (hindari penggunaan origin `*` pada produksi), serta pembatas laju request (*express-rate-limit*) pada rute autentikasi publik.

---

## 🔐 Keamanan

-   `helmet()`, CORS allowlist eksplisit, `express.json({ limit: "100kb" })`, rate limit di auth.
-   Validasi `req.body`, `req.params`, `req.query` dengan Zod sebelum masuk service.
-   Otorisasi per objek di service (cek `ownerId`), bukan hanya "sudah login".
-   `$queryRaw` dengan tagged template (otomatis terparameter); `$queryRawUnsafe`/`$executeRawUnsafe` dilarang untuk input pengguna.
-   Jangan kirim `err.message` atau stack trace untuk error 500.
-   Audit dependency (skill `supply-chain-security`).

## 🧪 Testing

-   Vitest + Supertest terhadap `app` (tanpa `listen`).
-   Database test PostgreSQL terpisah; `prisma migrate reset --force` hanya di database test.
-   Service dites langsung dengan data dari factory/seed khusus test.

---

## ❌ Hal yang Harus Dihindari dalam Pengembangan Node.js & Prisma

*   **Instansiasi Klien Berulang:** Melakukan deklarasi `new PrismaClient()` di dalam fungsi penangan rute yang berisiko mematikan pool koneksi database.
*   **Kredensial Keras (*Hardcoded Credentials*):** Menuliskan variabel `DATABASE_URL` secara langsung di dalam berkas kode program yang masuk ke repositori *Git*.
*   **Membawa pola Express 4 ke Express 5:** Memakai pembungkus seperti *express-async-errors* di Express 5 (sudah tidak perlu), atau memulai proyek baru dengan Express 4.
*   **Kueri Mentah Tidak Terparameterisasi:** Menggunakan metode `$queryRawUnsafe` yang rentan terhadap serangan manipulasi kueri basis data.

## ✅ Verifikasi

```bash
pnpm lint && pnpm typecheck
pnpm exec prisma validate && pnpm exec prisma migrate status
pnpm test
pnpm audit --audit-level=high
```
