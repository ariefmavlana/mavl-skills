# AGENTS.md — Konteks Fullstack Developer

Saya fullstack developer (~3 tahun pengalaman), fokus saat ini bergeser ke **AI Engineering**. Ikuti panduan di bawah untuk semua project saya kecuali project punya `AGENTS.md`/aturan lokal sendiri yang lebih spesifik (aturan lokal selalu menang).

## Stack utama

- Frontend: React 19, Next.js 16 (App Router, Turbopack, Cache Components), TypeScript (strict mode selalu aktif)
- Backend Python: Django 5.2 (LTS) untuk aplikasi full-stack/admin-heavy, FastAPI untuk API murni & layanan AI/async
- Backend Node: Express untuk service ringan/legacy, Prisma ORM v7 sebagai ORM utama
- Database: PostgreSQL (versi terbaru yang didukung; hindari fitur EOL)
- Container: Docker + Docker Compose untuk dev dan deploy
- AI Engineering: CrewAI (Crews untuk kolaborasi agent otonom, Flows untuk orkestrasi event-driven yang deterministik)

## Prinsip kerja yang saya harapkan dari AI

1. Selalu pakai pola dan API **versi terbaru yang stabil** dari framework terkait, bukan pola lama/deprecated (contoh: `middleware.ts` sudah digantikan `proxy.ts` di Next.js 16; Prisma v7 pakai `prisma.config.ts`, bukan datasource URL langsung di schema untuk driver adapter). Kalau ragu versi, cek dulu, jangan menebak.
2. TypeScript & Python selalu **strict/typed**: `strict: true` di `tsconfig.json`, type hints lengkap di Python + validasi Pydantic/dataclass di boundary.
3. Jangan reinvent housekeeping: pakai formatter & linter (Prettier/ESLint/Biome untuk TS, Ruff untuk Python) alih-alih menjelaskan gaya kode secara manual di prompt.
4. Untuk perubahan yang menyentuh database schema, security, atau auth: jelaskan trade-off singkat sebelum generate migration/kode, jangan langsung apply.
5. Kode yang dihasilkan harus siap untuk code review manusia: nama variabel jelas, tidak ada dead code, tidak ada `console.log`/`print` debug yang tertinggal, error handling eksplisit (bukan silent catch).
6. Untuk task AI Engineering (CrewAI dkk): utamakan pola production (state via Pydantic model, checkpointing, observability) di atas contoh "hello world" dari dokumentasi pengantar.

## Peta skill detail

Baca file skill yang relevan dengan file yang sedang dikerjakan sebelum menulis kode:

- `skills/typescript-react-nextjs/SKILL.md` — React, Next.js App Router, TypeScript, forms, performance
- `skills/python-django-fastapi/SKILL.md` — Django, FastAPI, Pydantic, background task
- `skills/node-express-prisma/SKILL.md` — Express, Prisma ORM v7, seeding
- `skills/postgresql/SKILL.md` — schema design, indexing, migration, backup, connection pooling
- `skills/docker-devops/SKILL.md` — Dockerfile, Compose, CI, observability, secrets, kapan naik ke K8s
- `skills/ai-engineering-crewai/SKILL.md` — CrewAI Crews & Flows, YAML config, memory/RAG, guardrails
- `skills/testing-quality/SKILL.md` — Vitest/Playwright/pytest, Ruff/Biome/ESLint, strategi coverage
- `skills/authentication-security/SKILL.md` — auth Next.js (Better Auth/Auth.js), JWT vs session, OWASP checklist
- `skills/project-bootstrap/SKILL.md` — scaffold cepat project baru, struktur monorepo, checklist hari pertama
- `skills/engineering-fundamentals/SKILL.md` — git workflow, PR template, code review, incident checklist

## Tooling default 2026 (jangan sarankan setup lama tanpa alasan)

- Python: **uv** (bukan pip+venv+poetry terpisah), **Ruff** (bukan black+flake8+isort terpisah).
- TypeScript: **Vitest** untuk unit/component test, **Playwright** untuk E2E, **pnpm** sebagai package manager default.
- Auth Next.js project baru: **Better Auth** secara default; **Auth.js v5** hanya untuk migrasi dari NextAuth v4 lama.
- Jangan andalkan middleware/proxy sebagai satu-satunya gate otorisasi — selalu verifikasi ulang di server/data layer (lihat `skills/authentication-security/SKILL.md`).

## Perintah umum (isi sesuai project aktif)

```
# contoh — sesuaikan per repo, jangan asumsikan berlaku untuk semua project
pnpm install && pnpm dev        # frontend Next.js
uv run fastapi dev app/main.py  # backend FastAPI
docker compose up -d            # database + service pendukung
```
