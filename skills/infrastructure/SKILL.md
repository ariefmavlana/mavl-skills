---
name: infrastructure
description: Gunakan skill ini untuk keputusan dan konfigurasi infrastruktur — memilih tempat menjalankan frontend/backend (Vercel, Cloudflare, container), PostgreSQL terkelola dan connection pooling, Redis/KV/queue, object storage, observability (Sentry, OpenTelemetry), manajemen secret, environment dev/staging/production, backup, dan rollback.
---

# 🏗️ *Infrastructure*

Prinsip: pilih layanan terkelola yang paling sederhana dan cukup; tambah komponen hanya saat ada kebutuhan nyata. Setiap keputusan infrastruktur baru disampaikan ke pengguna beserta biaya dan trade-off-nya.

## 📅 Versi Acuan (diverifikasi dari registry & dokumentasi resmi, Desember 2026)

-   **PostgreSQL:** major yang didukung 17, 18, 19 (19.0 rilis terbaru; 18.7 stabil matang). Samakan major version di dev, CI, dan production.
-   **Node.js LTS:** 24 dan 26 (lihat skill `typescript-react-nextjs`). **PHP:** 8.5 (skill `php-laravel`). **Python:** 3.13/3.14. **Go:** 1.27. **Rust:** 1.100.
-   **Sentry SDK:** `@sentry/nextjs` & `@sentry/nuxt` 11.21, `sentry-sdk` (Python) 3.0, `sentry-go` 0.50, crate `sentry` 0.49, `sentry/sentry-laravel` (cek versi stabil di Packagist).
-   **OpenTelemetry:** trace dan metric stabil untuk Go, Python, JavaScript, PHP; trace Rust masih beta.

## 📁 Struktur Folder

```
.env.example            ← daftar semua variabel yang dibutuhkan, tanpa nilai rahasia
docker-compose.yml      ← layanan lokal (postgres, redis) untuk development
Dockerfile              ← hanya untuk backend yang berjalan sebagai container
docs/infrastructure.md  ← diagram, daftar layanan, environment, prosedur rollback & restore
```

## ✍️ Konvensi Penulisan Kode

-   Nama environment konsisten: `development`, `preview`/`staging`, `production`.
-   Nama env var `SCREAMING_SNAKE_CASE`, prefix per layanan (`DATABASE_URL`, `DATABASE_URL_UNPOOLED`, `REDIS_URL`, `SENTRY_DSN`).
-   Konfigurasi divalidasi saat startup (Zod / Pydantic Settings / config Laravel); aplikasi gagal start bila env wajib hilang.
-   Setiap layanan eksternal diakses lewat satu modul klien (mis. `lib/db.ts`, `app/core/db.py`), bukan dibuat ulang di banyak tempat.

## 🧭 Arsitektur Rujukan per Stack

| Bagian | Pilihan default | Catatan |
| :--- | :--- | :--- |
| Next.js | Vercel | Atau Cloudflare Workers + OpenNext (skill `vercel-cloudflare`) |
| Nuxt / Vue | Vercel atau Cloudflare | Preset Nitro sesuai platform |
| FastAPI / Flask / Django | Vercel Python runtime (ASGI/WSGI) untuk API ringan; container untuk worker, WebSocket, proses panjang | Django admin + Celery → container |
| Go / Rust API | Vercel (Go/Rust runtime) untuk handler sederhana; container untuk service yang berjalan lama | |
| Laravel | Laravel Cloud / Forge, atau container di VPS | Tidak didukung resmi di Vercel/Cloudflare |
| PostgreSQL | Neon atau Supabase (tersedia di Vercel Marketplace); Hyperdrive bila diakses dari Workers | |
| Cache / rate limit | Upstash Redis (Vercel Marketplace) atau Cloudflare KV | |
| Queue / job | Cloudflare Queues, atau worker di container (Celery, Laravel Horizon) | |
| File | Cloudflare R2 atau Vercel Blob | Bucket privat, akses lewat signed URL |
| Error & tracing | Sentry + log bawaan platform | OpenTelemetry bila butuh vendor-neutral |

## 🗄️ PostgreSQL di Lingkungan Serverless

-   **Pooling wajib** untuk serverless (setiap invocation bisa membuka koneksi baru).
-   Pooler mode *transaction* (Neon `-pooler`, Supabase port 6543) **tidak mendukung** state sesi: `SET`, `LISTEN`, advisory lock sesi, dan pada Supabase shared pooler juga prepared statement (`pgbouncer=true` di Prisma, `prepare: false` di Postgres.js/Drizzle).
-   **Migrasi dan `pg_dump` memakai koneksi langsung** (`DATABASE_URL_UNPOOLED`), bukan lewat pooler.
-   Backup: aktifkan point-in-time restore sesuai paket (Neon menyediakan history window; cek durasinya di paket yang dipakai). **Uji restore** minimal sekali sebelum go-live, lalu berkala.
-   Database terpisah untuk preview/staging; preview tidak boleh terhubung ke database production (Neon branching cocok untuk ini).

## 🐳 Container (Backend Non-Serverless)

-   Image multi-stage, base `slim`/distroless, user non-root, `HEALTHCHECK`, tag = commit SHA (detail di skill `docker-devops`).
-   Satu proses per container (web, worker, scheduler terpisah).
-   Graceful shutdown pada SIGTERM; migrasi dijalankan sebagai langkah deploy terpisah, kompatibel mundur dengan versi kode sebelumnya.

## 📈 Observability

-   Sentry di frontend dan backend dengan `environment` dan `release` (commit SHA) diisi, supaya error bisa dilacak ke deploy tertentu.
-   Log terstruktur (JSON) dengan request ID; tanpa PII, token, atau password.
-   Endpoint health (`/health` atau `/up` di Laravel) untuk liveness; cek dependency (DB) di endpoint readiness terpisah.
-   Alert minimal: lonjakan error rate, kegagalan deploy, database mendekati batas koneksi/penyimpanan.

## 🔐 Keamanan

-   Secret hanya di env var platform (Vercel Environment Variables, Cloudflare secrets) atau secret manager (Doppler, Infisical, 1Password); tidak pernah di repo, image, atau log.
-   Secret dipisah per environment; nilai production tidak pernah dipakai di preview atau lokal.
-   Least privilege: user database aplikasi tanpa hak superuser/DDL di production bila migrasi bisa memakai user terpisah.
-   TLS di semua koneksi (`sslmode=require` untuk Postgres terkelola).
-   Rotasi secret terjadwal dan segera setelah ada indikasi bocor.
-   Rujukan kontrol keamanan aplikasi: OWASP Top 10:2025 dan OWASP ASVS 5.0.

## 🧪 Testing

-   Staging/preview meniru production (versi Postgres, env var yang sama namanya, region).
-   Smoke test setelah deploy: health endpoint, login, satu alur utama.
-   Latihan restore database dan rollback deploy dicatat di `docs/infrastructure.md`.

## ✅ Verifikasi

-   `.env.example` lengkap dan sinkron dengan kode (tidak ada env yang dipakai tapi tidak terdaftar).
-   Error percobaan di preview muncul di Sentry dengan `environment` dan `release` yang benar.
-   Rollback (`vercel rollback`, `wrangler rollback`, atau image tag sebelumnya) sudah pernah diuji.
