---
name: docker-devops
description: Gunakan skill ini untuk membuat/mengoptimasi Dockerfile dan docker-compose, menjalankan layanan lokal (Postgres, Redis), atau mengemas backend sebagai container (Next.js standalone, FastAPI, Django, Laravel, Go, Rust). Untuk pipeline lihat ci-cd, untuk arsitektur lihat infrastructure.
---

# 🐳 *Docker* & *DevOps*

## 📅 Versi Acuan (diverifikasi dari endoflife.date, Desember 2026)

-   **Docker Engine:** `29.x` (28 sudah EOL Mei 2026).
-   **Base image:** pin ke major + varian (`node:26-slim`, `python:3.13-slim`, `golang:1.27`, `rust:1.100`, `php:8.5-fpm`); pertimbangkan pin digest untuk production.
-   **Corepack tidak lagi disertakan sejak Node.js 25** (Node 26 hanya membawa `node`, `npm`, `npx`). Pasang pnpm secara eksplisit (`npm install -g pnpm@12`).

## 📁 Struktur Folder

```
Dockerfile                    ← satu per service yang dikemas
.dockerignore                 ← wajib: .git, node_modules, .venv, .env*, vendor, target, tests
docker-compose.yml            ← layanan pengembangan lokal (postgres, redis, mailpit)
docker-compose.override.yml   ← khusus lokal (port, hot-reload), opsional
```

## ✍️ Konvensi Penulisan Kode

-   Instruksi berurutan dari yang paling jarang berubah (base, dependency) ke yang paling sering (kode).
-   Satu `RUN` per langkah logis; bersihkan cache package manager di `RUN` yang sama.
-   `COPY` untuk file lokal; `ADD` hanya untuk ekstraksi arsip.
-   `CMD` bentuk exec (`["node", "server.js"]`) agar sinyal SIGTERM sampai ke proses.
-   Label OCI (`org.opencontainers.image.source`, `org.opencontainers.image.revision`) untuk image yang dipublikasikan.

## 🏛️ Prinsip Penulisan *Dockerfile* yang Efisien

1.  **Multi-Stage Build:** Pisahkan tahap kompilasi (*build stage* seperti menginstal dependensi dan melakukan kompilasi) dari tahap eksekusi (*runtime stage* yang hanya memuat *artifacts* dan dependensi produksi). Image akhir wajib dibuat sekecil mungkin demi keamanan dan kecepatan distribusi.
2.  **Pemilihan Base Image:** Gunakan citra dasar (*base image*) versi `-slim` atau `-alpine` (misalnya `node:26-slim` atau `python:3.13-slim`). Gunakan citra berbasis Debian (*Debian-based*) seperti `-slim` apabila aplikasi Python membutuhkan kompilasi ekstensi C (*C extension compile*), karena citra berbasis Alpine (*Alpine-based*) sering memicu masalah ketidakcocokan biner pustaka *musl*.
3.  **Docker Layer Caching:** Salin berkas definisi paket (seperti `package.json`, `pnpm-lock.yaml`, atau `pyproject.toml`) **sebelum** menyalin seluruh kode sumber program. Langkah ini memastikan tembolok lapisan Docker (*Docker layer cache*) untuk dependensi tidak menjadi tidak valid (*invalidated*) setiap kali ada perubahan baris kode.
4.  **Non-Root User:** Selalu jalankan kontainer menggunakan akun pengguna tanpa hak akses administrator (*non-root user* seperti `USER node` atau `USER appuser`) di lingkungan produksi demi meminimalkan celah eskalasi hak akses.
5.  **Environment Variables:** Setel variabel lingkungan `NODE_ENV=production` atau `ENV=production` secara eksplisit pada tahap eksekusi (*runtime stage*).

### Contoh Pola Multi-Stage untuk *Next.js 16* (`output: "standalone"`)
```dockerfile
FROM node:26-slim AS base
RUN npm install -g pnpm@12   # corepack tidak tersedia di Node >= 25; pasang pnpm eksplisit

FROM base AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* ./
RUN pnpm install --frozen-lockfile

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM node:26-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
USER node
EXPOSE 3000
# butuh route /api/health yang mengembalikan 200
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "server.js"]
```

### Contoh Pola untuk *FastAPI*
```dockerfile
FROM python:3.13-slim
COPY --from=ghcr.io/astral-sh/uv:0.13 /uv /uvx /bin/
WORKDIR /app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 UV_COMPILE_BYTECODE=1
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-install-project --no-dev
COPY . .
RUN uv sync --locked --no-dev
RUN useradd --create-home --uid 1000 appuser
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"
CMD ["/app/.venv/bin/fastapi", "run", "app/main.py", "--port", "8000"]
```

---

## 🛠️ Penggunaan *Docker Compose* untuk Lingkungan Pengembangan

1.  **Named Volume untuk Database:** Selalu kaitkan direktori data basis data menggunakan volume bernama (*named volume*), bukan menggunakan pengaitan langsung (*bind mount*) ke folder lokal sistem operasi induk. Langkah ini untuk menghindari kendala hak akses berkas (*file permissions*) lintas sistem operasi.
2.  **Verifikasi Kesiapan Layanan:** Sematkan blok pengujian kesehatan (*healthcheck*) pada kontainer basis data. Gunakan parameter `depends_on: condition: service_healthy` pada layanan yang bergantung padanya agar kontainer aplikasi hanya berjalan saat database benar-benar telah siap menerima koneksi.
3.  **Pemisahan Berkas Konfigurasi:** Pisahkan berkas utama `docker-compose.yml` (sebagai basis umum) dengan berkas `docker-compose.override.yml` untuk lingkungan pengembangan lokal (misalnya untuk fitur *hot-reload* atau pembukaan port).
4.  **Manajemen Variabel Rahasia:** Simpan data rahasia (*secrets*) di dalam berkas `.env` lokal yang didaftarkan pada `.gitignore`. Panggil variabel tersebut melalui parameter `env_file` atau sintaksis `${VAR}` di dalam berkas komposisi Docker.

---

## 🚀 CI/CD

Pipeline quality gate dan alur deploy ada di skill `ci-cd`. Untuk backend yang dikemas sebagai container: build image di CI setelah check lulus, beri tag commit SHA (bukan hanya `latest`) agar rollback presisi, lalu scan image (skill `supply-chain-security`).

---

## 📈 Pemantauan Kesehatan Aplikasi (*Observability & Health Checks*)

1.  **Endpoint Pemantauan Khusus:** Sediakan antarmuka `/health` (*liveness* untuk mendeteksi proses hidup) dan `/ready` (*readiness* untuk mendeteksi kesiapan koneksi eksternal seperti basis data) yang terpisah.
2.  **Structured Logging:** Format log keluaran aplikasi dalam bentuk objek *JSON* (*structured logging*) agar dapat dipindai secara otomatis oleh pengumpul log (*log aggregator*) seperti *Loki* atau *Datadog*. Sertakan ID jejak (*trace_id* atau *request_id*) pada setiap baris log untuk mempermudah pelacakan transaksi lintas layanan mikro.
3.  **Batasan Sumber Daya Kontainer:** Selalu deklarasikan batasan kapasitas memori dan CPU (*resource limit*) secara eksplisit di lingkungan produksi menggunakan parameter `mem_limit` atau `cpus` untuk mencegah satu kontainer menghabiskan seluruh sumber daya server induk (*host*).

---

## 🔐 Keamanan

-   User non-root, image `slim`/distroless, tanpa tool build di image runtime (multi-stage).
-   Secret tidak pernah di `Dockerfile`, `ARG`, atau layer image; disuntikkan saat runtime (env platform/secret manager, skill `infrastructure`). Secret saat build memakai `RUN --mount=type=secret`.
-   `.dockerignore` mencegah `.env` dan `.git` ikut ter-copy.
-   Scan image dan rebuild berkala untuk patch base image.
-   Port database di compose lokal hanya di-bind ke `127.0.0.1`.

## 🧪 Testing

-   `docker build` dijalankan di CI untuk service yang dikemas; container dijalankan dan health endpoint diuji (smoke test).
-   Ukuran image dipantau; kenaikan besar yang tidak terduga diperiksa.

---

## ❌ Hal yang Harus Dihindari dalam DevOps

*   **Penyalinan Kode Sebelum Dependensi:** Melakukan perintah `COPY . .` sebelum menginstal dependensi yang menyebabkan tembolok lapisan Docker selalu menjadi tidak valid pada setiap modifikasi kecil berkas program.
*   **Kehilangan Data Akibat Bind Mount:** Mengaktifkan *bind mount* langsung dari folder lokal ke dalam kontainer database di server produksi tanpa penanganan volume terisolasi.
*   **Mengabaikan Hak Akses Administrator:** Membiarkan proses aplikasi berjalan di dalam kontainer produksi menggunakan hak akses `root`.
*   **Penggunaan Perintah ADD untuk Penyalinan Biasa:** Menggunakan instruksi `ADD` untuk tugas penyalinan file lokal sederhana. Gunakan instruksi `COPY` secara konsisten, dan simpan `ADD` hanya untuk kasus ekstraksi berkas arsip atau penarikan URL eksternal secara instan.

## ✅ Verifikasi

```bash
docker build -t app:test .
docker run --rm -p 8000:8000 app:test   # lalu cek health endpoint
docker compose config                   # validasi file compose
```
