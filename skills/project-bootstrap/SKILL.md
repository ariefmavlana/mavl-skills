---
name: project-bootstrap
description: Gunakan skill ini saat memulai project baru dari nol — scaffolding Next.js/FastAPI/Express/Prisma, setup monorepo, struktur folder awal, atau daftar perintah cepat untuk inisialisasi stack fullstack + AI engineering. Trigger untuk permintaan seperti "buatkan project baru", "setup awal", atau "scaffold repo".
---

# Project Bootstrap — Quick Start

Skill ini adalah "resep cepat" untuk memulai project baru dengan stack yang sudah ditentukan di `AGENTS.md`. Tujuannya supaya setiap project baru mulai dari baseline yang konsisten (tooling, struktur folder, konfigurasi) tanpa perlu mengulang keputusan yang sama tiap kali.

## Frontend — Next.js baru

```bash
pnpm create next-app@latest my-app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd my-app
pnpm add zod @tanstack/react-query zustand
pnpm add -D vitest @testing-library/react @testing-library/jest-dom jsdom
pnpm add -D @playwright/test && pnpm exec playwright install
```

Setelah scaffold: cek `next.config.ts` sudah `output: "standalone"` (kalau target deploy Docker), pastikan `tsconfig.json` sudah `strict: true` (default create-next-app modern sudah begini, tapi verifikasi).

## Backend — FastAPI baru

```bash
mkdir my-api && cd my-api
uv init --python 3.13
uv add fastapi "uvicorn[standard]" pydantic-settings sqlalchemy asyncpg alembic
uv add --dev pytest pytest-asyncio httpx ruff mypy
```

Struktur awal (lihat detail lengkap di `skills/python-django-fastapi/SKILL.md`):
```
app/{main.py,api/,models/,schemas/,services/,core/}
tests/
pyproject.toml
```

## Backend — Express + Prisma baru

```bash
mkdir my-service && cd my-service
pnpm init
pnpm add express prisma @prisma/client zod helmet cors express-rate-limit
pnpm add -D typescript tsx @types/express @types/node vitest
pnpm exec prisma init --datasource-provider postgresql
```

Setelah `prisma init`: tambahkan `prisma.config.ts` (driver adapter, lihat `skills/node-express-prisma/SKILL.md`), definisikan schema, lalu `pnpm exec prisma migrate dev --name init`.

## Database — Docker Compose untuk dev

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:18-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app_dev
    ports: ["5432:5432"]
    volumes: [db_data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
volumes:
  db_data:
```

```bash
docker compose up -d
```

## Monorepo (kalau frontend + backend + AI service jadi satu repo)

- **pnpm workspaces** (`pnpm-workspace.yaml`) cukup untuk kebanyakan kasus fullstack tanpa perlu Turborepo/Nx kalau jumlah package masih sedikit (2-5 package).
- Naik ke **Turborepo** begitu build/test antar package mulai lambat dan butuh caching lintas package, atau tim sudah lebih dari beberapa orang yang sering kerja paralel di package berbeda.
- Struktur wajar:
  ```
  apps/
    web/          # Next.js
    api/          # FastAPI atau Express
  packages/
    ui/           # shared component (kalau ada)
    config/       # shared eslint/tsconfig config
  ```

## AI Engineering — project CrewAI baru

```bash
uv add crewai crewai-tools
crewai create crew my_crew   # scaffold via CrewAI CLI kalau tersedia di versi yang dipakai
```

Cek `skills/ai-engineering-crewai/SKILL.md` untuk struktur `agents.yaml`/`tasks.yaml` dan pola Flow production.

## Checklist "hari pertama" project baru

1. Inisialisasi git, tambahkan `.gitignore` yang benar (node_modules, `.env`, `__pycache__`, `generated/`) **sebelum** commit pertama.
2. Setup linter/formatter/type-checker (lihat `skills/testing-quality/SKILL.md`) sejak commit pertama — jauh lebih murah daripada menerapkannya belakangan ke codebase yang sudah besar.
3. Tambahkan `AGENTS.md` (symlink ke skill pack ini) supaya AI assistant apa pun langsung punya konteks stack dan preferensi.
4. Setup CI minimal (lint + type-check + test) sebelum menambah fitur pertama — bukan sesudahnya.
5. `README.md` project berisi minimal: cara install, cara jalankan dev, cara jalankan test, environment variable yang dibutuhkan (tanpa value asli, cukup nama + contoh format).

## Hindari

- Menunda setup linter/CI "sampai project lebih matang" — utang tooling ini semakin mahal dibayar semakin besar codebase-nya.
- Memilih Turborepo/Nx di awal untuk monorepo kecil yang sebenarnya cukup dengan pnpm workspaces biasa.
- Commit pertama tanpa `.gitignore` yang benar — risiko `node_modules`/`.env` ter-commit sebelum sempat diperbaiki.
