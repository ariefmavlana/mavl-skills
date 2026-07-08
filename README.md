# ⚡ Dev Skills Pack — Fullstack + AI Engineering

> Kumpulan referensi *best-practice* dan pedoman teknis terstandarisasi untuk pengembangan aplikasi modern dengan stack utama **React, Next.js, TypeScript, Python, Django, FastAPI, Express, Prisma, PostgreSQL, Docker, dan AI Engineering (CrewAI)**.

Dokumentasi ini didesain agar dapat dibaca secara instan oleh berbagai AI Coding Assistant (Claude Code, Antigravity, GitHub Copilot, Cursor, Windsurf, dsb.) secara efisien tanpa membuang-buang batas konteks token, sekaligus menjadi panduan praktis untuk Anda di mana saja dan kapan saja.

> [!IMPORTANT]
> **Terakhir Diverifikasi: Juli 2026**
> Semua acuan versi dalam dokumen ini telah divalidasi dengan rilis stabil terbaru melalui pencarian web waktu nyata (real-time web search), bukan dari memori statis AI model.

---

## 🗺️ Visualisasi Struktur & Integrasi

Berikut adalah gambaran bagaimana konfigurasi agen di root repository mengarahkan AI untuk membaca instruksi granular di dalam folder `skills/` sesuai konteks file yang sedang dikerjakan:

```mermaid
graph TD
    Root[Root Repo] --> AGENTS[AGENTS.md / GEMINI.md]
    Root --> Templates[templates/]
    Root --> Skills[skills/]

    AGENTS -->|Mengarahkan sesuai ekstensi file| Skills
    
    Templates -->|Copy ke .github/| Copilot[copilot-instructions.md]
    Templates -->|Copy ke .github/instructions/| TS[instructions-typescript.instructions.md]

    Skills --> TS_React[typescript-react-nextjs/SKILL.md]
    Skills --> Py_Backend[python-django-fastapi/SKILL.md]
    Skills --> Node_DB[node-express-prisma/SKILL.md]
    Skills --> Security[authentication-security/SKILL.md]
    Skills --> DevOps[docker-devops/SKILL.md]
    Skills --> AI_Eng[ai-engineering-crewai/SKILL.md]
    Skills --> Docs[documentations/SKILL.md]
```

---

## 📁 Struktur Folder

```
dev-skills/
├── README.md                 ← Panduan utama (file ini)
├── AGENTS.md                 ← Entry point pendek ("peta" instruksi agen di root repo)
├── templates/
│   ├── copilot-instructions.md              ← Copy ke .github/copilot-instructions.md
│   └── instructions-typescript.instructions.md  ← Copy ke .github/instructions/typescript.instructions.md
└── skills/
    ├── typescript-react-nextjs/SKILL.md     ← Next.js 16.2, React 19.2, TypeScript
    ├── python-django-fastapi/SKILL.md        ← Python 3.13, Django 5.2 LTS, FastAPI 0.139
    ├── node-express-prisma/SKILL.md         ← Express, Prisma ORM v7 (WASM compiler)
    ├── postgresql/SKILL.md                  ← Postgres 18, indexing, pooling
    ├── docker-devops/SKILL.md               ← Multi-stage Docker, Alpine vs Slim, CI/CD
    ├── ai-engineering-crewai/SKILL.md       ← Crew vs Flow, Pydantic state, AgentOps
    ├── testing-quality/SKILL.md             ← Vitest, Playwright, pytest, Ruff
    ├── authentication-security/SKILL.md     ← Better Auth, OWASP, Defense in Depth
    ├── project-bootstrap/SKILL.md           ← CLI scaffold cepat untuk project baru
    ├── engineering-fundamentals/SKILL.md    ← Git conventional commits, PR template, incident
    └── documentations/SKILL.md              ← Standar dokumentasi corporate-grade, istilah miring
```

Setiap file `SKILL.md` diawali dengan metadata *frontmatter* (`name` & `description`) yang didesain agar mudah diindeks secara dinamis oleh AI Agent.

---

## 🛠️ Panduan Integrasi Alat (AI Agents)

Strategi terbaik untuk menghindari redundansi adalah dengan menggunakan **`AGENTS.md` sebagai satu-satunya sumber kebenaran (single source of truth)**, kemudian membuat tautan simbolik (*symlink*) untuk alat yang membutuhkan nama file khusus.

### 1. Claude Code / claude.ai
Salin atau tautkan folder `skills/` ke direktori skill lokal:
```bash
ln -s ~/dev-skills/skills ~/my-project/.claude/skills
```
*Claude Code* secara otomatis mendeteksi kecocokan file berdasarkan `description` di dalam frontmatter.

### 2. Antigravity (Google Gemini Agent)
Antigravity menggunakan `GEMINI.md` di root project. Buat tautan simbolik langsung ke `AGENTS.md`:
```bash
ln -s AGENTS.md GEMINI.md
```

### 3. GitHub Copilot (VS Code / CLI)
GitHub Copilot membaca `.github/copilot-instructions.md` secara otomatis.
* Copy `templates/copilot-instructions.md` &rarr; `.github/copilot-instructions.md`
* Copy `templates/instructions-typescript.instructions.md` &rarr; `.github/instructions/typescript.instructions.md` (untuk instruksi berbasis ekstensi file).

### 4. Cursor / Windsurf
Untuk editor berbasis aturan lokal, Anda cukup melakukan symlink `.cursorrules` atau `.windsurfrules` ke `AGENTS.md`:
```bash
ln -s AGENTS.md .cursorrules
```

---

## ⚡ Setup Cepat di Mesin Baru

Jalankan perintah ini di terminal Anda untuk mengkloning dan menghubungkan dokumentasi secara global:

```bash
# Clone repository ke direktori home
git clone https://github.com/ariefmavlana/mavl-skills.git ~/dev-skills

# Masuk ke direktori project Anda, lalu buat symlink
cd ~/my-project
ln -s ~/dev-skills/AGENTS.md AGENTS.md
ln -s ~/dev-skills/AGENTS.md GEMINI.md
ln -s ~/dev-skills/skills .claude/skills
```

---

## ⚠️ Pemeliharaan Berkala

> [!TIP]
> Ekosistem teknologi berkembang dengan sangat cepat. Lakukan audit mandiri setiap **2-3 bulan** dengan memerintahkan AI Anda: 
> *"Cari versi rilis stabil terbaru dari [framework] lewat web search, lalu perbarui informasi versi di dalam file SKILL.md yang bersangkutan jika sudah usang."*
> **Jangan pernah membiarkan AI menebak versi dari pengetahuannya sendiri.**
