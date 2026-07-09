<!--
Cara pakai: Copy file ini ke `.github/copilot-instructions.md` di root repositori Anda.
GitHub Copilot (VS Code & Copilot coding agent) membaca berkas ini secara otomatis.
Isinya sengaja hanya merujuk ke AGENTS.md agar tidak ada duplikasi sumber kebenaran.
-->

# 🤖 Instruksi untuk *GitHub Copilot*

Ikuti seluruh konteks dan aturan yang dideklarasikan pada berkas `AGENTS.md` di root repositori ini sebagai sumber kebenaran utama (*single source of truth*).

## 📊 Ringkasan Cepat Konvensi Pengembangan

*   **Tumpukan Teknologi (*Tech Stack*):** *React 19* / *Next.js 16* (*App Router*) / *TypeScript strict*, *Django 5.2* / *FastAPI* (*Python 3.13+*), *Express* + *Prisma ORM v7*, *PostgreSQL*, *Docker*, dan *CrewAI* untuk rekayasa agen (*AI engineering*).
*   **Perkakas Bawaan (*Default Tooling*):** Menggunakan `uv` dan *Ruff* untuk Python; *pnpm*, *Vitest*, dan *Playwright* untuk TypeScript/Node.js.
*   **Kepatuhan API Versi Terbaru:** Selalu gunakan pola API versi terbaru yang stabil (seperti file `proxy.ts` sebagai pengganti `middleware.ts`, dan *driver adapter* *Prisma* via `prisma.config.ts`).
*   **Keamanan Lapis Ganda (*Defense-in-Depth*):** Jangan pernah mengandalkan *middleware* atau *proxy* sebagai satu-satunya gerbang otorisasi. Selalu verifikasi ulang hak akses di tingkat lapisan data (*server/data layer*).
*   **Kesiapan Tinjau Kode (*Code Review Ready*):** Kode wajib bersih dari baris cetak debug (*debug statements*), memiliki penanganan kesalahan secara eksplisit (*explicit error handling*), dan bebas dari rahasia yang ditulis keras (*hardcoded secrets*).

Untuk pekerjaan yang menyentuh file dengan ekstensi `.tsx` atau `.ts`, wajib membaca berkas panduan `skills/typescript-react-nextjs/SKILL.md`. Untuk file Python, baca `skills/python-django-fastapi/SKILL.md`. Untuk berkas `schema.prisma` atau rute Express, baca `skills/node-express-prisma/SKILL.md`. Untuk orkestrasi agen, baca `skills/ai-engineering-crewai/SKILL.md`.
