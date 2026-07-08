# Dev Skills Pack — Fullstack + AI Engineering

Kumpulan referensi best-practice pribadi untuk stack: **React, Next.js, TypeScript, Python, Django, FastAPI, Express, Prisma, PostgreSQL, Docker, dan AI Engineering (CrewAI)**. Dibuat supaya bisa dipakai ulang di semua tool yang kamu pakai — Claude Code/claude.ai, Antigravity, opencode, GitHub Copilot, Cursor, Windsurf, dll — tanpa perlu menulis ulang instruksi yang sama berkali-kali.

Terakhir diverifikasi versi framework: **Juli 2026**. Semua klaim versi di dalam file skill dicek lewat web search, bukan dari ingatan model — kalau kamu bicara dengan AI di masa depan dan sebuah versi terasa usang, itu wajar; tinggal minta AI itu untuk re-verify versi terbaru sebelum mengikuti angka spesifik.

## Struktur folder

```
dev-skills/
├── README.md                 ← file ini
├── AGENTS.md                 ← entry point pendek, "peta" ke semua skill (taruh di root repo)
├── templates/
│   ├── copilot-instructions.md              ← copy ke .github/copilot-instructions.md
│   └── instructions-typescript.instructions.md  ← copy ke .github/instructions/typescript.instructions.md
└── skills/
    ├── typescript-react-nextjs/SKILL.md
    ├── python-django-fastapi/SKILL.md
    ├── node-express-prisma/SKILL.md
    ├── postgresql/SKILL.md
    ├── docker-devops/SKILL.md
    ├── ai-engineering-crewai/SKILL.md
    ├── testing-quality/SKILL.md          ← Vitest/Playwright/pytest, Ruff/Biome/ESLint
    ├── authentication-security/SKILL.md  ← Better Auth/Auth.js, JWT, OWASP checklist
    ├── project-bootstrap/SKILL.md        ← perintah scaffold cepat untuk project baru
    └── engineering-fundamentals/SKILL.md  ← git, PR template, code review, incident checklist
```

Setiap `SKILL.md` berisi frontmatter `name` + `description` (format yang sudah dipakai Claude Skills, Copilot Agent Skills, dan beberapa agent lain), lalu isi: versi stabil terkini, pola yang direkomendasikan, jebakan umum (gotchas), dan hal yang harus dihindari. Ditulis padat — bukan tutorial, tapi checklist yang bisa langsung dibaca AI sebelum ngoding.

## Cara pakai di tiap tool

**Prinsip umum:** ada satu format terbuka yang sudah didukung hampir semua agent modern, yaitu **`AGENTS.md`** di root repo. GitHub Copilot coding agent, opencode, Codex, Cursor, Windsurf, Zed, Gemini CLI, dan VS Code semuanya membaca file ini secara native. Jadi strategi paling tahan lama: **satu `AGENTS.md` sebagai sumber kebenaran, lalu tool lain di-symlink ke situ** kalau memang butuh nama file berbeda.

- **Claude Code / claude.ai (kamu, sekarang):** taruh folder `skills/` ini di `.claude/skills/` pada tiap repo (atau di `~/.claude/skills/` untuk berlaku global di semua project). Claude Code otomatis mendeteksi `SKILL.md` berdasarkan field `description`-nya.
- **Antigravity (Google):** konvensinya `GEMINI.md`. Cara paling aman: buat `GEMINI.md` sebagai symlink ke `AGENTS.md` (`ln -s AGENTS.md GEMINI.md`) supaya tidak dobel maintenance. Antigravity dan tool berbasis Gemini juga makin banyak yang membaca `AGENTS.md` langsung — cek dokumentasi tool-mu saat ini karena konvensi ini masih berkembang cepat.
- **opencode:** membaca `AGENTS.md` di root repo secara native — tidak perlu setup tambahan.
- **GitHub Copilot (VS Code / Copilot coding agent):** membaca `AGENTS.md` **dan** `.github/copilot-instructions.md`. Tinggal copy `templates/copilot-instructions.md` ke `.github/copilot-instructions.md` di repo kamu — sudah jadi, tidak perlu ditulis ulang. Kalau mau granular per bahasa/folder, copy juga `templates/instructions-typescript.instructions.md` ke `.github/instructions/typescript.instructions.md` (duplikat untuk bahasa lain dengan `applyTo` pattern berbeda).
- **Cursor / Windsurf / lainnya:** umumnya juga sudah bisa membaca `AGENTS.md`; kalau tool spesifikmu masih pakai format lama (`.cursorrules`, `.windsurfrules`), symlink saja ke `AGENTS.md`.
- **Tool baru yang belum kamu coba:** cari dulu apakah dia mendukung `AGENTS.md` (kemungkinan besar iya, karena ini sudah jadi standar de-facto) sebelum bikin file konfigurasi baru.

Cara setup tercepat di komputer baru:

```bash
git clone <repo-tools-kamu> ~/dev-skills
ln -s ~/dev-skills/AGENTS.md ~/my-project/AGENTS.md
ln -s ~/dev-skills/skills ~/my-project/.claude/skills   # untuk Claude Code
ln -s ~/dev-skills/AGENTS.md ~/my-project/GEMINI.md      # untuk Antigravity
```

Atau taruh `dev-skills/` sekali secara global (`~/dev-skills`) dan symlink per-project, supaya update sekali berlaku ke semua repo.

## Kenapa tidak menjejalkan semuanya ke satu file raksasa

Setiap AI agent membaca instruksi ini di **setiap** task — semakin panjang dan tidak relevan, semakin besar context yang terbuang dan semakin besar peluang instruksi penting "tenggelam". `AGENTS.md` sengaja dibuat pendek dan hanya menunjuk ke skill spesifik; detail per-teknologi baru dimuat saat memang relevan dengan file yang sedang dikerjakan.

## Merawat pack ini supaya tetap "zero hallucinate"

Versi framework berubah cepat (lihat catatan versi di tiap `SKILL.md`). Setiap 2–3 bulan, minta AI-mu: *"cek ulang versi stabil terbaru dari [framework] via web search, dan update bagian versi di SKILL.md ini kalau sudah berubah."* Jangan biarkan AI menebak versi dari ingatan — training data model selalu punya cutoff, sementara framework di stackmu (khususnya Next.js, Prisma, CrewAI) rilis versi baru tiap beberapa minggu.
