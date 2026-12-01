---
name: bun
description: Gunakan skill ini untuk proyek yang memakai Bun sebagai runtime, package manager, atau test runner — bun install/run/test, bunx, Bun.serve, lockfile bun.lock, atau memutuskan Bun vs pnpm/Node.
---

# 🥟 *Bun*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **bun:** `1.4.5`

## 🧭 Kapan Bun vs pnpm/Node

-   **Ikuti lockfile proyek.** `bun.lock` (atau `bun.lockb` lama) → Bun. `pnpm-lock.yaml` → pnpm. Jangan pernah mencampur dua lockfile dalam satu repo.
-   **Bun cocok** untuk: script/CLI cepat, service baru yang Anda kontrol penuh, test runner cepat (`bun test`), monorepo kecil.
-   **Tetap pnpm + Node** bila: platform deploy atau library kritis belum resmi mendukung Bun, atau tim/CI sudah standar pnpm. Untuk proyek baru, cek dulu dukungan Bun di dokumentasi platform deploy (Vercel, Cloudflare) yang dipakai.

## ⚙️ Perintah Inti

```bash
bun install                 # install dari package.json, tulis bun.lock
bun install --frozen-lockfile   # CI: gagal bila lockfile tidak sinkron
bun add zod                 # dependency; -d untuk devDependency
bun run dev                 # jalankan script package.json
bunx <pkg>                  # setara npx
bun test                    # test runner kompatibel Jest (describe/it/expect)
bun build ./src/index.ts --outdir ./dist --target bun
```

## 🖥️ Server Sederhana

```ts
Bun.serve({
  port: Number(process.env.PORT ?? 3000),
  async fetch(req) {
    const url = new URL(req.url);
    if (url.pathname === "/health") return Response.json({ ok: true });
    return new Response("Not found", { status: 404 });
  },
  error(err) {
    console.error(err);
    return new Response("Internal error", { status: 500 });
  },
});
```
Untuk API yang lebih besar pakai framework yang mendukung Bun (mis. Hono, Elysia), tetap dengan validasi Zod di boundary.

## 🔐 Keamanan & Disiplin

-   Bun membaca `.env` otomatis; pastikan `.env*` ada di `.gitignore` dan secret tidak dicetak ke log.
-   Lifecycle script dependency tidak dijalankan kecuali paket ada di `trustedDependencies` package.json; tambahkan hanya paket yang Anda percaya.
-   Commit `bun.lock`; CI memakai `--frozen-lockfile`.
-   TypeScript dijalankan langsung tanpa typecheck; tetap jalankan `bun x tsc --noEmit` di CI.

## ✅ Verifikasi

```bash
bun x tsc --noEmit && bun test
```
