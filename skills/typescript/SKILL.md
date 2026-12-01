---
name: typescript
description: Gunakan skill ini untuk TypeScript di luar konteks khusus React/Next.js — konfigurasi tsconfig, desain tipe, validasi boundary dengan Zod, upgrade TypeScript 6 ke 7, atau error typecheck. Untuk React/Next.js lihat juga typescript-react-nextjs, untuk Vue/Nuxt lihat vue-nuxt.
---

# 🔷 *TypeScript*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **TypeScript:** `7.0.2` (tag `latest`; compiler native yang ditulis ulang dalam Go). Rilis 6.x terakhir: `6.0.3`.
2.  **Zod:** `4.6.7`

> [!WARNING]
> **Cek kompatibilitas tooling sebelum naik ke TS 7.** TS 7 tidak menyertakan *compiler API* JavaScript seperti 6.x, jadi tool yang mengimpor paket `typescript` secara programatik bisa belum mendukungnya. Contoh terverifikasi: `typescript-eslint@8.74` mendeklarasikan *peer* `typescript >=4.8.4 <6.1.0`. Proyek yang memakai typescript-eslint tetap di `typescript@6.0.x` sampai tool tersebut mendukung TS 7. Selalu cek `peerDependencies` tool (`npm view <paket> peerDependencies`).

## ⚙️ tsconfig Baseline (Proyek Baru)

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "module": "preserve",          // aplikasi dengan bundler (Vite/Next/Nuxt); untuk library/Node murni pakai "nodenext"
    "moduleResolution": "bundler", // pasangan "nodenext" bila module "nodenext"
    "target": "es2023",
    "skipLibCheck": true
  }
}
```

Framework (Next.js, Nuxt) membuat tsconfig sendiri; ikuti milik framework dan tambahkan opsi strict di atasnya, jangan ditimpa total.

## 🧭 Prinsip Desain Tipe

1.  **`unknown`, bukan `any`.** Data dari luar (request, `JSON.parse`, `localStorage`, env) bertipe `unknown` lalu divalidasi.
2.  **Validasi di boundary dengan Zod**, dan turunkan tipe dari skema, bukan sebaliknya:
    ```ts
    import { z } from "zod";
    export const UserInput = z.object({ email: z.email(), name: z.string().min(1).max(100) });
    export type UserInput = z.infer<typeof UserInput>;
    const parsed = UserInput.safeParse(body);
    if (!parsed.success) return badRequest(z.flattenError(parsed.error));
    ```
3.  **Discriminated union untuk state**, bukan kumpulan boolean:
    ```ts
    type Result<T> = { ok: true; data: T } | { ok: false; error: string };
    ```
4.  **`satisfies`** untuk memeriksa bentuk objek tanpa kehilangan tipe literal; **`as const`** untuk konstanta.
5.  **Hindari** `as` untuk memaksa tipe, non-null assertion `!`, dan `// @ts-ignore`. Kalau terpaksa, pakai `// @ts-expect-error` dengan alasan.
6.  **Exhaustiveness:** `default: { const _exhaustive: never = value; throw new Error(...) }` pada switch union.
7.  **Tipe publik eksplisit** pada fungsi yang diekspor (return type), inferensi untuk variabel lokal.

## 🔐 Keamanan

-   Jangan percaya tipe pada data runtime: tipe hilang saat kompilasi, validasi tetap wajib.
-   Env var divalidasi sekali saat startup dengan Zod; aplikasi gagal start kalau env tidak lengkap.
-   Jangan ekspos secret ke bundle klien (prefix `NEXT_PUBLIC_`, `NUXT_PUBLIC_`, `VITE_` selalu publik).

## ✅ Verifikasi

```bash
pnpm exec tsc --noEmit        # atau: bun x tsc --noEmit
```
Typecheck harus bersih (nol error) sebelum melapor selesai.
