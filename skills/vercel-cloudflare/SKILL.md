---
name: vercel-cloudflare
description: Gunakan skill ini untuk deploy dan konfigurasi di Vercel atau Cloudflare (Workers, Pages, D1, KV, R2, Hyperdrive) — environment variable dan secret, preview vs production, wrangler, serta memilih platform untuk Next.js/Nuxt/API. Melengkapi plugin resmi vercel dan cloudflare.
---

# ▲ *Vercel* & ☁️ *Cloudflare*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **vercel CLI:** `68.0.0`
2.  **wrangler:** `4.169.1`
3.  **@opennextjs/cloudflare:** `1.20.19` (adapter Next.js untuk Workers)

Plugin resmi `vercel` dan `cloudflare` (marketplace `claude-plugins-official`) aktif lewat `settings.json`; pakai plugin itu untuk status deploy, log, dan dokumentasi platform.

## 🧭 Memilih Platform

| Kebutuhan | Pilihan |
| :--- | :--- |
| Next.js dengan fitur penuh, setup minimal | Vercel |
| Edge global murah, Workers/API ringan, R2/KV/D1 | Cloudflare |
| Next.js di Cloudflare | Workers + `@opennextjs/cloudflare` (cek fitur yang didukung di dokumentasinya) |
| Nuxt | Keduanya didukung lewat preset Nitro (`vercel`, `cloudflare_module`) |
| PostgreSQL dari Workers | Hyperdrive (connection pooling) ke Postgres Anda |

## 🔐 Secret & Environment

-   **Vercel:** kelola dengan `vercel env add/pull`; pisahkan nilai *Development*, *Preview*, dan *Production*. Database production tidak boleh dipakai di Preview.
-   **Cloudflare:** secret via `wrangler secret put NAME`; variabel lokal di `.dev.vars` (wajib di `.gitignore`). Variabel non-rahasia di `vars` pada `wrangler.jsonc`.
-   Prefix publik (`NEXT_PUBLIC_`, `NUXT_PUBLIC_`, `VITE_`) masuk ke bundle klien; jangan pernah untuk secret.
-   `.env*`, `.vercel/`, `.wrangler/` masuk `.gitignore`.

## ⚙️ Cloudflare Workers

```jsonc
// wrangler.jsonc
{
  "name": "my-api",
  "main": "src/index.ts",
  "compatibility_date": "2026-11-01",       // tanggal saat proyek dibuat/di-review; naikkan dengan sengaja
  "compatibility_flags": ["nodejs_compat"],
  "observability": { "enabled": true }
}
```
-   Binding (D1, KV, R2, Hyperdrive) dideklarasikan di `wrangler.jsonc` dan diakses lewat `env`, bukan variabel global.
-   Generate tipe binding dengan `wrangler types`.
-   Workers punya batas CPU time dan memori; pekerjaan berat dipindah ke Queues/Workflows.

## 🚀 Alur Deploy yang Aman

1.  Deploy ke preview dulu (`vercel` tanpa `--prod`; `wrangler versions upload` atau environment staging).
2.  Verifikasi preview (smoke test, log, error rate).
3.  Baru production (`vercel --prod`, `wrangler deploy`). Perintah ini memerlukan konfirmasi Arief (diatur di `settings.json`).
4.  Siapkan rollback: `vercel rollback` / `wrangler rollback`.
5.  Migrasi database dijalankan terpisah dan kompatibel dengan versi kode lama selama rollout.

## ✅ Verifikasi

-   Build lokal sukses dengan preset target (`pnpm build`, `wrangler deploy --dry-run`).
-   Tidak ada secret di output build/bundle klien (cari nama key di folder hasil build).
