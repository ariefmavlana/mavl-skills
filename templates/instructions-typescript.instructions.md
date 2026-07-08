<!--
Cara pakai: copy ke `.github/instructions/typescript.instructions.md`.
Field `applyTo` membuat instruksi ini HANYA berlaku untuk file yang cocok
dengan glob pattern-nya — Copilot mendukung banyak file granular seperti ini
sekaligus, tidak saling menimpa selama pattern-nya tidak identik.
Duplikat file ini untuk bahasa lain, mis. python.instructions.md dengan
applyTo: "**/*.py"
-->
---
applyTo: "**/*.ts,**/*.tsx"
---

Ikuti `skills/typescript-react-nextjs/SKILL.md` dan `skills/testing-quality/SKILL.md` di root repo untuk semua kode TypeScript/React/Next.js.

Poin kritis yang paling sering dilupakan:
- `cookies()`, `headers()`, `params`, `searchParams` di Next.js App Router semuanya **async** — selalu `await`.
- Nama file middleware sekarang `proxy.ts`, bukan `middleware.ts` (Next.js 16).
- `strict: true` di tsconfig tidak boleh dimatikan; jangan gunakan `any` untuk workaround error type.
- Validasi input eksternal (form, API response) dengan Zod, bukan `as Type`.
