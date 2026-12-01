---
name: vercel-cloudflare
description: Gunakan skill ini untuk deploy dan konfigurasi di Vercel atau Cloudflare (Workers, Pages, D1, KV, R2, Hyperdrive) — environment variable dan secret, preview vs production, wrangler, serta memilih platform untuk Next.js/Nuxt/API. Melengkapi plugin resmi vercel dan cloudflare.
---

# ▲ *Vercel* & ☁️ *Cloudflare*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **vercel CLI:** `68.0.0`
2.  **wrangler:** `4.169.1`
3.  **@opennextjs/cloudflare:** `1.20.19` (adapter Next.js untuk Workers)

Plugin resmi `vercel` dan `cloudflare` dipasang **per proyek** yang memakai platform tersebut:

```bash
claude plugin install vercel@claude-plugins-official --scope project       # hook plugin ini butuh Node.js
claude plugin install cloudflare@claude-plugins-official --scope project
```

## 📁 Struktur Folder

```
vercel.json          ← hanya bila perlu override (headers, redirects, crons); default framework sudah cukup
wrangler.jsonc       ← konfigurasi Worker: name, main, compatibility_date, bindings
.dev.vars            ← secret lokal Wrangler (di .gitignore)
.vercel/ .wrangler/  ← state lokal CLI (di .gitignore)
```

## ✍️ Konvensi Penulisan Kode

-   Konfigurasi Wrangler dalam format `wrangler.jsonc` (mendukung komentar).
-   Nama binding `SCREAMING_SNAKE_CASE` (`DB`, `CACHE_KV`, `UPLOADS_BUCKET`); tipe dibuat dengan `wrangler types`.
-   Nama env var sama di semua environment; hanya nilainya yang berbeda.

## 🧭 Memilih Platform

| Kebutuhan | Pilihan |
| :--- | :--- |
| Next.js dengan fitur penuh, setup minimal | Vercel |
| Edge global murah, Workers/API ringan, R2/KV/D1 | Cloudflare |
| Next.js di Cloudflare | Workers + `@opennextjs/cloudflare` (cek fitur yang didukung di dokumentasinya) |
| Nuxt | Keduanya didukung lewat preset Nitro (`vercel`, `cloudflare_module`) |
| PostgreSQL dari Workers | Hyperdrive (connection pooling) ke Postgres Anda |

## 🔐 Keamanan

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

1.  Deploy berjalan lewat integrasi Git: setiap PR menghasilkan preview; merge ke `main` menghasilkan production (alur lengkap di skill `ci-cd`).
2.  Verifikasi preview (smoke test, log, error rate) sebelum merge.
3.  Deploy manual dari CLI (`vercel --prod`, `wrangler deploy`) hanya untuk keadaan darurat; perintah ini meminta konfirmasi pengguna (diatur di `settings.json`).
4.  Siapkan rollback: `vercel rollback` / `wrangler rollback`.
5.  Migrasi database dijalankan terpisah dan kompatibel dengan versi kode lama selama rollout.

## 🧪 Testing

-   Smoke test di URL preview (health endpoint, login, satu alur utama) sebelum merge.
-   Worker dites dengan `@cloudflare/vitest-pool-workers` atau `wrangler dev` lokal.

## ✅ Verifikasi

-   Build lokal sukses dengan preset target (`pnpm build`, `wrangler deploy --dry-run`).
-   Tidak ada secret di output build/bundle klien (cari nama key di folder hasil build).
