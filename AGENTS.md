# 🧠 AGENTS.md — Konteks Fullstack Developer

> **Tingkat Pengalaman:** Fullstack Developer (~3 tahun pengalaman)
> **Fokus Utama:** AI Engineering (CrewAI, Flows, Agentic Workflows)
> 
> *Gunakan dokumen ini sebagai peta instruksi utama untuk seluruh proyek Anda. Aturan lokal yang didefinisikan secara khusus di tingkat folder selalu memiliki prioritas lebih tinggi.*

---

## 🛠️ Stack Utama & Versi Acuan (Juli 2026)

* **Frontend:** React 19, Next.js 16 (App Router, Turbopack, Cache Components), TypeScript (strict mode)
* **Backend Python:** Django 5.2 (LTS) untuk full-stack/admin, FastAPI untuk API murni & async AI services
* **Backend Node:** Express, Prisma ORM v7 (WASM engine) sebagai ORM utama
* **Database:** PostgreSQL (versi stabil terbaru, hindari versi EOL)
* **Containerization:** Docker + Docker Compose untuk dev & staging
* **AI Engineering:** CrewAI (Crews untuk kolaborasi otonom, Flows untuk orkestrasi event-driven deterministik)

---

## 🚨 Prinsip Kerja AI (Zero Tolerance)

> [!IMPORTANT]
> **1. Versi Stabil Terbaru**
> Selalu gunakan pola API versi terbaru yang stabil. Hindari pola deprecated (mis. gunakan `proxy.ts` bukan `middleware.ts` di Next.js 16; gunakan `prisma.config.ts` untuk driver adapter di Prisma v7).
> 
> **2. Strict Type System**
> TypeScript & Python harus selalu ter-type secara ketat (`strict: true` di `tsconfig.json` dan type hints lengkap di Python dengan validasi Pydantic di boundary).
> 
> **3. Clean Housekeeping**
> Gunakan formatter & linter standar (`Ruff` untuk Python, `Biome` atau `ESLint/Prettier` untuk TypeScript) daripada membuang token menjelaskan gaya penulisan kode.
> 
> **4. Keamanan & Database Layer**
> Sebelum melakukan migrasi database atau memodifikasi auth, jelaskan trade-off secara singkat. Verifikasi ulang otorisasi di server/data layer — **jangan pernah mengandalkan proxy/middleware saja**.
> 
> **5. Production-Ready Code**
> Kode wajib bersih dari dead code, *console.log*, atau *print* debug. Penanganan error harus dilakukan secara eksplisit (tidak boleh ada silent catch).
> 
> **6. AI Workflows**
> Untuk tugas AI Engineering (CrewAI dkk), utamakan pola produksi (state persistence via Pydantic model, checkpointing, observability/AgentOps) dibanding demo stateless sederhana.

---

## 🗺️ Peta Panduan Granular (Skills Pack)

Bacalah file panduan berikut yang relevan sebelum menulis kode:

| Kategori | File Panduan | Fokus Utama |
| :--- | :--- | :--- |
| **Frontend** | [skills/typescript-react-nextjs/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/typescript-react-nextjs/SKILL.md) | Next.js App Router, React 19, Server Actions, Zustand |
| **Python** | [skills/python-django-fastapi/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/python-django-fastapi/SKILL.md) | Django 5.2, FastAPI, Pydantic, SQLAlchemy 2.0 async |
| **Node.js** | [skills/node-express-prisma/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/node-express-prisma/SKILL.md) | Express API, Prisma v7 ESM generator, Client Extensions |
| **Database** | [skills/postgresql/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/postgresql/SKILL.md) | Schema design, indexing strategy, transaction isolation |
| **DevOps** | [skills/docker-devops/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/docker-devops/SKILL.md) | Multi-stage slim builds, Compose, secrets, health checks |
| **AI Eng** | [skills/ai-engineering-crewai/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/ai-engineering-crewai/SKILL.md) | CrewAI Flows, state management, tracing & evaluation |
| **Quality** | [skills/testing-quality/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/testing-quality/SKILL.md) | Vitest, Playwright, pytest, Ruff target-version py313 |
| **Security** | [skills/authentication-security/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/authentication-security/SKILL.md) | Better Auth, session security, OWASP defense |
| **Bootstrap**| [skills/project-bootstrap/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/project-bootstrap/SKILL.md) | Inisialisasi cepat project baru, pnpm workspaces, uv init |
| **Process** | [skills/engineering-fundamentals/SKILL.md](file:///d:/MAVLANA/SOURCE/CODE/mavl-skills/skills/engineering-fundamentals/SKILL.md) | Conventional Commits, PR templates, post-mortems |

---

## ⚙️ Tooling Default 2026

* **Python Toolchain:** `uv` (package/project manager) & `Ruff` (linter/formatter).
* **JS/TS Toolchain:** `pnpm` (package manager), `Vitest` (unit testing), `Playwright` (E2E testing).
* **Next.js Auth:** `Better Auth` (default untuk project baru), `Auth.js v5` (hanya untuk migrasi).

---

## 💻 Perintah Umum (Referensi Cepat)

```bash
# Frontend Next.js Development
pnpm install && pnpm dev

# Backend FastAPI Development
uv run fastapi dev app/main.py

# Docker Services (Postgres, Redis, dsb.)
docker compose up -d
```

