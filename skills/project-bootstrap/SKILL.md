---
name: project-bootstrap
description: Gunakan skill ini saat memulai project baru dari nol — scaffolding Next.js/FastAPI/Express/Prisma, setup monorepo, struktur folder awal, atau daftar perintah cepat untuk inisialisasi stack fullstack + AI engineering. Trigger untuk permintaan seperti "buatkan project baru", "setup awal", atau "scaffold repo".
---

# 🚀 Inisialisasi Proyek (*Project Bootstrap*)

Dokumen ini menyediakan panduan cepat (*quick start guide*) untuk menginisialisasi proyek baru dengan tumpukan teknologi (*tech stack*) yang disepakati pada `CLAUDE.md`. Tujuannya adalah memastikan setiap proyek baru memiliki fondasi (*baseline*) yang seragam sejak hari pertama.

---

## 💻 Langkah Inisialisasi Tumpukan Teknologi

### 1. Inisialisasi Frontend (*Next.js*)
Jalankan perintah berikut untuk menginisialisasi proyek *Next.js 16* baru dengan tipe data ketat, *Tailwind CSS*, dan perkakas pengujian terintegrasi:

```bash
pnpm create next-app@latest my-app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd my-app
pnpm add zod @tanstack/react-query zustand
pnpm add -D vitest @testing-library/react @testing-library/jest-dom jsdom
pnpm add -D @playwright/test && pnpm exec playwright install
```

> [!IMPORTANT]
> **Verifikasi Berkas Konfigurasi:**
> 1. Pastikan berkas `next.config.ts` telah menyertakan parameter `output: "standalone"` jika citra kontainer (*container image*) akan didistribusikan menggunakan Docker.
> 2. Verifikasi berkas `tsconfig.json` telah mengaktifkan parameter `"strict": true`.

### 2. Inisialisasi Python Backend (*FastAPI*)
Jalankan perintah berikut untuk menginisialisasi proyek *FastAPI* menggunakan pengelola paket *uv*:

```bash
mkdir my-api && cd my-api
uv init --python 3.13
uv add fastapi "uvicorn[standard]" pydantic-settings sqlalchemy asyncpg alembic
uv add --dev pytest pytest-asyncio httpx ruff mypy
```

### 3. Inisialisasi Node.js Backend (*Express & Prisma*)
Jalankan perintah berikut untuk membuat proyek *Express* dengan *Prisma v7*:

```bash
mkdir my-service && cd my-service
pnpm init
pnpm add express prisma@7 @prisma/client@7 zod helmet cors express-rate-limit
pnpm add -D typescript tsx @types/express @types/node vitest
pnpm exec prisma init --datasource-provider postgresql
```

> [!NOTE]
> Setelah inisialisasi selesai, wajib membuat berkas `prisma.config.ts` untuk mengonfigurasi penggerak database (*driver adapter*) secara eksternal sebelum menjalankan proses migrasi basis data pertama.

---

## 🐳 Konfigurasi *Docker Compose* untuk Pengembangan Lokal

Gunakan struktur berkas `docker-compose.yml` berikut sebagai standar pengembangan lokal yang aman:

```yaml
services:
  db:
    image: postgres:18-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app_dev
    ports: ["127.0.0.1:5432:5432"]   # hanya dari mesin lokal
    volumes: [db_data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
volumes:
  db_data:
```

---

## 🏛️ Arsitektur Monorepo (*Monorepo Setup*)

1.  **Penggunaan pnpm workspaces:** Untuk proyek skala kecil hingga menengah (memiliki 2 hingga 5 modul), gunakan konfigurasi *pnpm workspaces* melalui berkas `pnpm-workspace.yaml` untuk mengelola repositori mono (*monorepo*) secara terpusat.
2.  **Transisi ke Turborepo / Nx:** Lakukan migrasi ke *Turborepo* atau *Nx* hanya jika waktu kompilasi antar modul mulai lambat dan membutuhkan sistem penyimpanan tembolok (*build caching*) yang kompleks.
3.  **Struktur Repositori Standar:**
    ```
    apps/
      web/          # Aplikasi Next.js
      api/          # Layanan API FastAPI atau Express
    packages/
      ui/           # Komponen antarmuka bersama (shared components)
      config/       # Konfigurasi linter dan tsconfig bersama
    ```

---

## 📋 Daftar Periksa Hari Pertama Proyek (*Bootstrap Checklist*)

1.  **Inisialisasi Git:** Jalankan perintah `git init` dan pastikan berkas `.gitignore` telah menyertakan direktori sensitif (seperti `node_modules`, `.env`, `__pycache__`, dan berkas hasil kompilasi) sebelum melakukan komitmen (*commit*) pertama.
2.  **Penerapan Linter & Formatter:** Konfigurasikan aturan kerapian kode (*linter/formatter*) sejak awal proyek untuk menghindari utang teknis penataan ulang kode di masa mendatang.
3.  **CLAUDE.md proyek:** Jalankan `/init` di Claude Code untuk membuat `CLAUDE.md` di root repositori, lalu pangkas hingga hanya berisi hal yang tidak bisa dibaca dari kode (perintah build/test, konvensi khusus, keputusan arsitektur). Aturan global tetap di `~/.claude/CLAUDE.md`.
4.  **Konfigurasi CI Awal:** Bangun konfigurasi integrasi kontinu (*CI pipeline*) minimal untuk menjalankan pemeriksaan sintaksis dan pengujian unit pada setiap pengajuan kode baru.

---

## ❌ Hal yang Harus Dihindari saat Memulai Proyek

*   **Menunda Konfigurasi CI/CD:** Mengabaikan pembuatan skrip integrasi kontinu (*CI*) dengan dalih proyek masih dalam fase awal.
*   **Monorepo Kompleks di Awal:** Menggunakan arsitektur *Turborepo* sejak awal untuk tim kecil yang sebenarnya cukup dikelola oleh *workspaces* biasa.
*   **Mengabaikan Berkas gitignore:** Melakukan komitmen (*commit*) kode pertama kali tanpa memverifikasi pengabaian berkas rahasia seperti `.env`, yang memicu kebocoran data penting ke repositori publik.
