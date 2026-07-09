<!--
Cara pakai: Copy berkas ini ke `.github/instructions/typescript.instructions.md`.
Properti `applyTo` membuat instruksi ini HANYA berlaku untuk berkas yang cocok dengan pola pencarian glob.
-->
---
applyTo: "**/*.ts,**/*.tsx"
---

Ikuti panduan pada berkas `skills/typescript-react-nextjs/SKILL.md` dan `skills/testing-quality/SKILL.md` di root repositori ini untuk semua pengembangan kode *TypeScript*, *React*, dan *Next.js*.

## 🔑 Aturan Kritis yang Wajib Diperhatikan

*   **Fungsi Asinkron App Router:** Pemanggilan fungsi `cookies()`, `headers()`, `params`, dan `searchParams` pada *Next.js App Router* bersifat asinkron (wajib menyertakan perintah `await`).
*   **Batas Jaringan Baru:** Nama berkas penyaring jaringan (*middleware*) kini wajib menggunakan nama `proxy.ts`, bukan lagi `middleware.ts`.
*   **Tipe Data Ketat (*Strict Type Checking*):** Parameter `"strict": true` pada berkas `tsconfig.json` dilarang keras dinonaktifkan. Jangan pernah menggunakan tipe data `any` sebagai jalan pintas (*workaround*) penyelesaian galat tipe data.
*   **Validasi Masukan Luar:** Selalu lakukan verifikasi data masuk (seperti data formulir atau respon *API*) menggunakan pustaka *Zod*. Hindari penggunaan paksa tipe data (*type assertion* seperti `as Type`).
