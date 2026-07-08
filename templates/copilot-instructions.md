<!--
Cara pakai: copy file ini ke `.github/copilot-instructions.md` di root repo kamu.
GitHub Copilot (VS Code & Copilot coding agent) membaca file ini secara otomatis.
Isinya sengaja hanya me-refer ke AGENTS.md supaya tidak ada dua sumber kebenaran
yang bisa saling tidak sinkron — edit AGENTS.md, file ini otomatis "ikut" karena
isinya identik/menunjuk ke sana.
-->

# Instruksi untuk GitHub Copilot

Ikuti seluruh konteks dan aturan yang ada di `AGENTS.md` pada root repo ini sebagai sumber kebenaran utama.

Ringkasan cepat (detail lengkap ada di `AGENTS.md` dan folder `skills/`):

- Stack: React 19 / Next.js 16 (App Router) / TypeScript strict, Django 5.2 / FastAPI (Python 3.13+), Express + Prisma ORM v7, PostgreSQL, Docker, CrewAI untuk AI engineering.
- Tooling default: `uv` + `Ruff` untuk Python, `pnpm` + `Vitest`/`Playwright` untuk TypeScript.
- Selalu pakai pola versi terbaru yang stabil (`proxy.ts` bukan `middleware.ts`, driver adapter Prisma via `prisma.config.ts`, dsb) — kalau ragu versi API, cek dulu jangan menebak.
- Jangan andalkan middleware/proxy sebagai satu-satunya gate otorisasi — verifikasi ulang di server/data layer.
- Kode harus siap code review: tidak ada debug statement tertinggal, error handling eksplisit, tidak ada secret hardcoded.

Untuk task yang menyentuh file `.tsx`/`.ts`, baca dulu `skills/typescript-react-nextjs/SKILL.md`. Untuk file Python, baca `skills/python-django-fastapi/SKILL.md`. Untuk `schema.prisma`/route Express, baca `skills/node-express-prisma/SKILL.md`. Untuk apa pun terkait CrewAI/agent, baca `skills/ai-engineering-crewai/SKILL.md`.
