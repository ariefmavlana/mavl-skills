---
name: docker-devops
description: Gunakan skill ini untuk membuat/mengoptimasi Dockerfile, docker-compose, pipeline CI/CD, atau konfigurasi deployment untuk aplikasi fullstack (Next.js, FastAPI, Django, Express, Postgres).
---

# Docker & DevOps

## Prinsip Dockerfile

- Selalu **multi-stage build**: stage `build` (install dependency, compile) terpisah dari stage `runtime` (hanya artifact + dependency production) — image final harus sekecil mungkin.
- Gunakan base image `-slim` atau `-alpine` untuk runtime (`node:24-slim`, `python:3.13-slim-bookworm`), tapi hati-hati dengan `alpine` untuk Python — beberapa package native (mis. yang butuh compile C extension) lebih mudah lewat `-slim` (Debian-based) daripada `musl` (Alpine) karena masalah kompatibilitas binary.
- Copy `package.json`/`requirements.txt`/`pyproject.toml` **sebelum** copy seluruh source code, supaya Docker layer cache dependency tidak invalidate setiap kali ada perubahan kode.
- Jalankan sebagai **non-root user** di production image (`USER node`/`USER appuser`), jangan biarkan container jalan sebagai root.
- Set `NODE_ENV=production`/`ENV=production` secara eksplisit di stage runtime.

Contoh pola multi-stage untuk Next.js:

```dockerfile
FROM node:24-slim AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:24-slim AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM node:24-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

(Gunakan `output: "standalone"` di `next.config.ts` supaya image hanya berisi file yang benar-benar dibutuhkan.)

Contoh pola untuk FastAPI:

```dockerfile
FROM python:3.13-slim AS base
WORKDIR /app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
COPY pyproject.toml uv.lock ./
RUN pip install --no-cache-dir uv && uv sync --frozen --no-dev
COPY . .
USER 1000
EXPOSE 8000
CMD ["uv", "run", "fastapi", "run", "app/main.py", "--port", "8000"]
```

## Docker Compose untuk dev

- Definisikan service database dengan **named volume**, bukan bind mount ke folder data Postgres — bind mount data Postgres rawan masalah permission lintas OS.
- Gunakan `healthcheck` di service database, dan `depends_on: condition: service_healthy` di service yang bergantung padanya — jangan cuma `depends_on` biasa yang cuma menunggu container start, bukan menunggu database siap menerima koneksi.
- Pisahkan `docker-compose.yml` (baseline) dan `docker-compose.override.yml`/`docker-compose.dev.yml` untuk override khusus development (hot reload, port exposed, dsb) — jangan campur config dev dan prod di satu file.
- Simpan secret lewat `.env` file yang di-gitignore, referensikan lewat `env_file:`/`${VAR}` — jangan hardcode credential di `docker-compose.yml` yang di-commit.

## CI/CD

- Urutan pipeline yang wajar: lint → type-check → unit test → build → integration test (kalau ada) → build image → push → deploy. Gagal di tahap awal harus menghentikan pipeline lebih cepat (fail-fast) supaya tidak buang waktu build image untuk kode yang linting-nya saja gagal.
- Cache dependency (`node_modules`, pip/uv cache, Docker layer cache) di CI untuk mempercepat build berulang.
- Jangan pernah menaruh secret production di file config yang ter-commit — gunakan secret manager platform CI (GitHub Actions secrets, dsb).
- Tag image dengan git SHA (bukan hanya `latest`) supaya rollback ke versi spesifik selalu bisa dilakukan.

## Observability & health check

- Setiap service HTTP harus punya endpoint `/health` (liveness — proses hidup) dan idealnya `/ready` (readiness — siap terima traffic, mis. koneksi DB sudah terbentuk) yang terpisah. Load balancer/orchestrator pakai ini untuk tahu kapan mengarahkan/menghentikan traffic ke instance tertentu.
- Structured logging (JSON, bukan teks bebas) supaya bisa di-parse otomatis oleh log aggregator (Loki, CloudWatch, Datadog) — sertakan `request_id`/`trace_id` di setiap log entry supaya satu request bisa ditelusuri lintas service.
- Untuk sistem yang memanggil LLM (CrewAI dkk), observability lebih krusial dari layanan CRUD biasa — hubungkan ke tracing tool (Langfuse/AgentOps/OpenTelemetry) sebelum ship ke production, karena debugging agent yang gagal tanpa trace nyaris mustahil.
- Resource limit (`mem_limit`, `cpus` di Compose; `resources.limits` di Kubernetes) harus diset eksplisit di production — container tanpa limit bisa menghabiskan resource host dan menjatuhkan service lain.

## Secrets management

- Development: `.env` file (gitignored) + `env_file:` di Compose.
- Production: **secret manager terkelola** (AWS Secrets Manager, GCP Secret Manager, Doppler, Vault) atau secret store platform (GitHub Actions secrets, Kubernetes Secrets terenkripsi) — jangan taruh secret production di environment variable plaintext dalam file yang ter-commit di mana pun.
- Rotasi secret harus memungkinkan tanpa rebuild image — inject saat runtime, bukan di-bake ke dalam image saat build.

## Orkestrasi di luar Compose (kapan naik level)

- Docker Compose cukup untuk single-host deployment, project kecil-menengah, dan semua kebutuhan development.
- Naik ke **Kubernetes** kalau memang butuh: multi-node scaling otomatis, rolling deployment/rollback yang lebih canggih daripada `docker compose up`, atau organisasi sudah punya platform K8s yang mapan. Jangan mulai dengan Kubernetes untuk project baru/tim kecil hanya karena "standar industri" — kompleksitas operasionalnya nyata dan sering tidak sepadan di bawah skala tertentu.
- Alternatif yang lebih ringan dari K8s untuk banyak use case fullstack modern: platform managed seperti Railway, Fly.io, Render, atau Vercel (untuk Next.js) — pertimbangkan ini dulu sebelum lompat ke K8s kalau tim tidak punya kebutuhan orkestrasi kompleks.

## Jebakan umum

- Copy seluruh source code sebelum install dependency → cache layer selalu invalidate, build jadi lambat setiap kali ada perubahan kode sekecil apa pun.
- Container database di-restart tanpa named volume → data hilang.
- Menjalankan `docker compose up` di production sama persis dengan setup dev (tanpa resource limit, tanpa restart policy `unless-stopped`/`always`).
- Image final masih membawa dev dependency (devDependencies, compiler, build tool) — cek ukuran image, harusnya jauh lebih kecil dari image builder stage.

## Hindari

- `latest` tag untuk base image production tanpa pin versi spesifik — ini bikin build tidak reproducible.
- Menjalankan proses sebagai root di container production tanpa alasan kuat.
- `ADD` untuk copy file lokal biasa — pakai `COPY`, simpan `ADD` hanya untuk kasus spesifik (extract tar, fetch URL) yang memang butuh fiturnya.
