---
name: typescript
description: Gunakan skill ini untuk TypeScript di luar konteks khusus React/Next.js — konfigurasi tsconfig, desain tipe, validasi boundary dengan Zod, upgrade TypeScript 6 ke 7, atau error typecheck. Untuk React/Next.js lihat juga typescript-react-nextjs, untuk Vue/Nuxt lihat vue-nuxt.
---

# 🔷 *TypeScript*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **TypeScript:** `7.0.2` (tag `latest`; compiler native yang ditulis ulang dalam Go). Rilis 6.x terakhir: `6.0.3`.
2.  **Zod:** `4.6.7`

> [!WARNING]
> **Cek kompatibilitas tooling sebelum naik ke TS 7.** TS 7 tidak menyertakan *compiler API* JavaScript seperti 6.x, jadi tool yang mengimpor paket `typescript` secara programatik bisa belum mendukungnya. Contoh terverifikasi: `typescript-eslint@8.74` mendeklarasikan *peer* `typescript >=4.8.4 <6.1.0`, dan `eslint-config-next` bergantung padanya. Jadi **proyek yang memakai ESLint dengan typescript-eslint (termasuk `eslint-config-next` dan `@nuxt/eslint` lewat `@nuxt/eslint-config`) tetap di `typescript@6.0.x`**. Untuk Vue/Nuxt, `vue-tsc` memakai compiler API TypeScript; kompatibilitasnya dengan TS 7 belum terverifikasi, jadi tetap di 6.0.x sampai dinyatakan didukung. TS 7 aman dipakai bila tooling-nya tidak bergantung pada compiler API (mis. lint dengan Biome). Selalu cek `peerDependencies` tool (`npm view <paket> peerDependencies`).

## 📁 Struktur Folder

```
src/
  <domain>/            ← kode dikelompokkan per fitur/domain, tipe diletakkan dekat pemakainya
  lib/                 ← klien & util lintas domain
  env.ts               ← validasi env (Zod) sekali di startup
tests/ atau *.test.ts  ← colocated dengan kode
tsconfig.json
package.json           ← "packageManager": "pnpm@12.25.1" (atau bun), script wajib di bawah
.nvmrc                 ← major Node, mis. 26
```
File deklarasi global (`*.d.ts`) hanya untuk ambient type (mis. augmentasi modul), bukan tempat semua tipe.

## ✍️ Konvensi Penulisan Kode

-   Nama file kebab-case (`user-service.ts`); tipe/interface/kelas `PascalCase` tanpa prefix `I`; fungsi/variabel `camelCase`; konstanta modul `UPPER_SNAKE_CASE` hanya untuk nilai konfigurasi tetap.
-   `type` untuk union/alias dan bentuk data; `interface` untuk kontrak objek yang bisa di-extend. Konsisten per proyek.
-   Named export; default export hanya bila diwajibkan framework.
-   Lint: `typescript-eslint` preset `strict` (membatasi TS ke 6.0.x, lihat peringatan di atas) atau Biome 2; format: Prettier atau Biome. Satu kombinasi per proyek.
-   Indentasi 2 spasi, sesuai default formatter.
-   **Script wajib di `package.json`** agar lokal, agent `test-runner`, dan CI menjalankan perintah yang sama: `lint`, `typecheck`, `test`, `build`. `typecheck` = `tsc --noEmit` (Next.js/Node/Bun), `nuxi typecheck` (Nuxt), atau `vue-tsc --noEmit` (Vue + Vite).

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

## 🧪 Testing

-   Vitest (atau `bun test` di proyek Bun) untuk unit test; uji skema Zod dengan input valid dan tidak valid.
-   Tipe yang kritis diuji dengan `expectTypeOf` (Vitest).

## ✅ Verifikasi

```bash
pnpm typecheck        # atau: bun run typecheck
```
Typecheck harus bersih (nol error) sebelum melapor selesai.
