---
name: docker-devops
description: Gunakan skill ini untuk membuat/mengoptimasi Dockerfile, docker-compose, pipeline CI/CD, atau konfigurasi deployment untuk aplikasi fullstack (Next.js, FastAPI, Django, Express, Postgres).
---

# 🐳 *Docker* & *DevOps*

## 🏛️ Prinsip Penulisan *Dockerfile* yang Efisien

1.  **Multi-Stage Build:** Pisahkan tahap kompilasi (*build stage* seperti menginstal dependensi dan melakukan kompilasi) dari tahap eksekusi (*runtime stage* yang hanya memuat *artifacts* dan dependensi produksi). Image akhir wajib dibuat sekecil mungkin demi keamanan dan kecepatan distribusi.
2.  **Pemilihan Base Image:** Gunakan citra dasar (*base image*) versi `-slim` atau `-alpine` (misalnya `node:24-slim` atau `python:3.13-slim-bookworm`). Gunakan citra berbasis Debian (*Debian-based*) seperti `-slim` apabila aplikasi Python membutuhkan kompilasi ekstensi C (*C extension compile*), karena citra berbasis Alpine (*Alpine-based*) sering memicu masalah ketidakcocokan biner pustaka *musl*.
3.  **Docker Layer Caching:** Salin berkas definisi paket (seperti `package.json`, `pnpm-lock.yaml`, atau `pyproject.toml`) **sebelum** menyalin seluruh kode sumber program. Langkah ini memastikan tembolok lapisan Docker (*Docker layer cache*) untuk dependensi tidak menjadi tidak valid (*invalidated*) setiap kali ada perubahan baris kode.
4.  **Non-Root User:** Selalu jalankan kontainer menggunakan akun pengguna tanpa hak akses administrator (*non-root user* seperti `USER node` atau `USER appuser`) di lingkungan produksi demi meminimalkan celah eskalasi hak akses.
5.  **Environment Variables:** Setel variabel lingkungan `NODE_ENV=production` atau `ENV=production` secara eksplisit pada tahap eksekusi (*runtime stage*).

### Contoh Pola Multi-Stage untuk *Next.js 16* (`output: "standalone"`)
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

### Contoh Pola untuk *FastAPI*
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

---

## 🛠️ Penggunaan *Docker Compose* untuk Lingkungan Pengembangan

1.  **Named Volume untuk Database:** Selalu kaitkan direktori data basis data menggunakan volume bernama (*named volume*), bukan menggunakan pengaitan langsung (*bind mount*) ke folder lokal sistem operasi induk. Langkah ini untuk menghindari kendala hak akses berkas (*file permissions*) lintas sistem operasi.
2.  **Verifikasi Kesiapan Layanan:** Sematkan blok pengujian kesehatan (*healthcheck*) pada kontainer basis data. Gunakan parameter `depends_on: condition: service_healthy` pada layanan yang bergantung padanya agar kontainer aplikasi hanya berjalan saat database benar-benar telah siap menerima koneksi.
3.  **Pemisahan Berkas Konfigurasi:** Pisahkan berkas utama `docker-compose.yml` (sebagai basis umum) dengan berkas `docker-compose.override.yml` untuk lingkungan pengembangan lokal (misalnya untuk fitur *hot-reload* atau pembukaan port).
4.  **Manajemen Variabel Rahasia:** Simpan data rahasia (*secrets*) di dalam berkas `.env` lokal yang didaftarkan pada `.gitignore`. Panggil variabel tersebut melalui parameter `env_file` atau sintaksis `${VAR}` di dalam berkas komposisi Docker.

---

## 🚀 Standar Alur Kerja *CI/CD*

1.  **Strategi Gagal Cepat (*Fail-Fast*):** Urutkan langkah pipa pekerjaan (*pipeline*) dengan runutan: *lint* ➔ *type-check* ➔ *unit test* ➔ *build image* ➔ *integration test* ➔ *push* ➔ *deploy*. Hentikan pipa pekerjaan sesegera mungkin pada tahap awal apabila terjadi kegagalan untuk menghemat waktu kompilasi.
2.  **Caching Dependensi:** Aktifkan penyimpanan tembolok (*caching*) untuk direktori dependensi dan tembolok lapisan Docker (*Docker layer cache*) pada mesin pelaksana *CI/CD* untuk mempercepat eksekusi build berkala.
3.  **Pemberian Label Versi Eksplisit:** Berikan tag citra menggunakan identitas komitmen Git (*git SHA*), bukan hanya menggunakan tag `latest`. Hal ini krusial agar proses pengembalian versi (*rollback*) ke kondisi spesifik dapat dilakukan secara presisi jika terjadi malafungsi sistem.

---

## 📈 Pemantauan Kesehatan Aplikasi (*Observability & Health Checks*)

1.  **Endpoint Pemantauan Khusus:** Sediakan antarmuka `/health` (*liveness* untuk mendeteksi proses hidup) dan `/ready` (*readiness* untuk mendeteksi kesiapan koneksi eksternal seperti basis data) yang terpisah.
2.  **Structured Logging:** Format log keluaran aplikasi dalam bentuk objek *JSON* (*structured logging*) agar dapat dipindai secara otomatis oleh pengumpul log (*log aggregator*) seperti *Loki* atau *Datadog*. Sertakan ID jejak (*trace_id* atau *request_id*) pada setiap baris log untuk mempermudah pelacakan transaksi lintas layanan mikro.
3.  **Batasan Sumber Daya Kontainer:** Selalu deklarasikan batasan kapasitas memori dan CPU (*resource limit*) secara eksplisit di lingkungan produksi menggunakan parameter `mem_limit` atau `cpus` untuk mencegah satu kontainer menghabiskan seluruh sumber daya server induk (*host*).

---

## 🔑 Manajemen Data Rahasia (*Secrets Management*)

1.  **Produksi:** Gunakan layanan pengelola data rahasia terkelola (*managed secret manager* seperti *AWS Secrets Manager* atau *Doppler*) untuk menyuntikkan kredensial secara aman. Jangan pernah menyimpan data rahasia produksi dalam variabel lingkungan berupa teks biasa (*plaintext*) di repositori kode.
2.  **Injeksi Runtime:** Pastikan proses rotasi kunci rahasia (*secret rotation*) dapat dilakukan tanpa perlu membangun ulang citra kontainer (*rebuild image*). Suntikkan kredensial saat waktu eksekusi kontainer dimulai (*runtime injection*).

---

## ❌ Hal yang Harus Dihindari dalam DevOps

*   **Penyalinan Kode Sebelum Dependensi:** Melakukan perintah `COPY . .` sebelum menginstal dependensi yang menyebabkan tembolok lapisan Docker selalu menjadi tidak valid pada setiap modifikasi kecil berkas program.
*   **Kehilangan Data Akibat Bind Mount:** Mengaktifkan *bind mount* langsung dari folder lokal ke dalam kontainer database di server produksi tanpa penanganan volume terisolasi.
*   **Mengabaikan Hak Akses Administrator:** Membiarkan proses aplikasi berjalan di dalam kontainer produksi menggunakan hak akses `root`.
*   **Penggunaan Perintah ADD untuk Penyalinan Biasa:** Menggunakan instruksi `ADD` untuk tugas penyalinan file lokal sederhana. Gunakan instruksi `COPY` secara konsisten, dan simpan `ADD` hanya untuk kasus ekstraksi berkas arsip atau penarikan URL eksternal secara instan.
