---
name: typescript-react-nextjs
description: Gunakan skill ini untuk semua pekerjaan yang menyentuh React, Next.js (App Router), atau TypeScript — membuat komponen, routing, data fetching/caching, server actions, state management, forms, performance, atau konfigurasi tsconfig/build. Trigger juga saat membahas migrasi Pages Router ke App Router atau upgrade versi Next.js/React.
---

# React + Next.js + TypeScript

## Versi acuan (cek ulang tiap beberapa bulan — ekosistem ini rilis cepat)

Per Juli 2026: **Next.js 16.2.10** stable (major 16 rilis Oktober 2025), jalan di atas **React 19.2.7**. Node.js minimum **22.0+** (Node 24 LTS direkomendasikan). Next.js merilis patch keamanan cukup sering menyasar App Router/Server Components/Middleware/Proxy — selalu pin versi dan update rutin. Jalankan `npm show next version` untuk konfirmasi angka pasti sebelum pin versi di project nyata — jangan asumsikan angka di atas masih akurat kalau ini dibaca jauh setelah Juli 2026.

## Perubahan besar yang wajib diikuti di Next.js 16

- **Turbopack adalah bundler default** untuk `next dev` maupun `next build`. Custom webpack config lama perlu direview/dimigrasi — jangan asumsikan otomatis kepakai.
- **`middleware.ts` → `proxy.ts`**. Nama file & konsepnya diganti untuk memperjelas ini adalah network boundary, bukan middleware aplikasi biasa. File harus mengekspor fungsi bernama `proxy` atau default export — kalau masih pakai nama/pola lama, Next.js 16 akan error eksplisit, bukan silent fail.
- **Async request APIs**: `cookies()`, `headers()`, `params`, `searchParams` semuanya **async** — selalu `await`. Ini breaking change dari Pages Router lama dan Next.js ≤14.
- **Cache Components (`"use cache"`)**: caching sekarang **opt-in eksplisit**. Semua dynamic code dieksekusi at request time secara default. Butuh caching → tandai eksplisit `"use cache"` di level page/component/function.
- **React Compiler stabil** (opsional, belum default) — auto-memoization tanpa `useMemo`/`useCallback` manual.
- `next lint` dan AMP sudah dihapus di beberapa rilis — jangan sarankan `next lint` untuk project baru, pakai ESLint/Biome langsung.

## Struktur project yang direkomendasikan (App Router)

```
src/
├── app/
│   ├── (marketing)/           # route group, tidak memengaruhi URL
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   └── settings/page.tsx
│   ├── api/                   # route handler untuk webhook/external caller saja
│   ├── proxy.ts                # network boundary (dulu middleware.ts)
│   └── layout.tsx
├── components/
│   ├── ui/                    # primitive/reusable (button, input, dsb)
│   └── features/               # komponen spesifik-fitur
├── lib/                        # utilitas, client instance (prisma, auth)
├── hooks/
├── types/
└── actions/                    # Server Actions dikelompokkan per domain
```

## Pola yang direkomendasikan

- **App Router untuk semua project baru.** Pages Router hanya untuk maintain project lama.
- Default ke **Server Components**; tambahkan `"use client"` hanya pada leaf component yang benar-benar butuh interaktivitas/browser API/hooks state — dorong boundary client sedalam mungkin ke bawah tree, jangan taruh di root layout.
- **Server Actions** untuk mutasi data dari form; validasi input di dalamnya dengan Zod sebelum menyentuh database — jangan percaya `FormData` mentah.
  ```ts
  "use server";
  import { z } from "zod";

  const schema = z.object({ email: z.string().email(), name: z.string().min(1) });

  export async function createUser(formData: FormData) {
    const parsed = schema.safeParse(Object.fromEntries(formData));
    if (!parsed.success) return { error: parsed.error.flatten() };
    // ...simpan ke DB, revalidateTag/revalidatePath setelahnya
  }
  ```
- Data fetching: `fetch()` native dengan cache directive eksplisit, atau server component `async`. Hindari client-side `useEffect` + `fetch` untuk data yang bisa didapat di server.
- Untuk data yang **memang** butuh interaktivitas client (search-as-you-type, infinite scroll, polling) gunakan **TanStack Query** — jangan reimplement cache/retry/dedupe manual dengan `useEffect` mentah.
- State management: mulai dari React state/context bawaan. Baru pertimbangkan **Zustand** untuk state klien global yang kompleks (bukan server state — server state selalu lewat TanStack Query/Server Component, jangan dobel-simpan di client store). Hindari Redux untuk project baru kecuali requirement tim memang menuntutnya.
- Forms: **React Hook Form + Zod** (via `@hookform/resolvers/zod`) untuk form kompleks dengan banyak field/validasi; untuk form sederhana, Server Action + `useActionState` (React 19) sudah cukup tanpa library tambahan.
- Styling: Tailwind CSS sebagai default; kombinasikan `clsx`/`tailwind-merge` untuk conditional class; gunakan `cva` (class-variance-authority) untuk component dengan banyak varian visual.

## Performance checklist

- Gunakan `next/image` untuk semua gambar (bukan `<img>` mentah) — otomatis lazy-load, resize, format modern (AVIF/WebP).
- Gunakan `next/font` untuk font loading (self-hosted, tanpa layout shift) — jangan `<link>` ke Google Fonts CDN langsung.
- Bungkus komponen berat yang tidak dibutuhkan saat initial render dengan `next/dynamic` (code splitting).
- Streaming: manfaatkan `<Suspense>` di sekitar bagian halaman yang datanya lambat, supaya bagian lain tetap render cepat — jangan blokir seluruh halaman menunggu satu query lambat.
- Cek bundle size dengan `@next/bundle-analyzer` sebelum menambah dependency client besar (date library, chart library, dsb) — pertimbangkan alternatif lebih kecil (`date-fns`/`dayjs` vs `moment`).

## TypeScript — non-negotiable

```jsonc
// tsconfig.json — baseline yang wajib
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "moduleResolution": "bundler",
    "target": "ES2022",
    "skipLibCheck": true,
    "verbatimModuleSyntax": true
  }
}
```

- Jangan gunakan `any` untuk "menyelesaikan" error type — cari akar masalahnya atau gunakan `unknown` + narrowing.
- Validasi data dari luar (API response, form input, env var) pakai **Zod** di boundary, jangan cuma `as Type`. Untuk env var, pakai pattern `src/env.ts` yang mem-validasi `process.env` sekali di startup dan export hasil yang sudah typed.
- Gunakan `satisfies` untuk literal object yang butuh type-check tapi juga mau tetap punya inferred narrow type.
- Gunakan **named export** sebagai default (bukan `export default`) kecuali untuk file yang memang konvensinya butuh default export (page/layout Next.js, dynamic import) — named export lebih mudah di-refactor dan di-trace oleh tooling.

## Jebakan umum (gotchas)

- Lupa `await` pada `cookies()`/`headers()`/`params` setelah upgrade ke Next.js 15/16 — sering muncul sebagai warning, bukan crash langsung, gampang lolos review.
- Menaruh secret/API key di komponen yang ternyata ke-bundle ke client karena boundary `"use client"` salah tempat.
- Menduplikasi data fetching yang sama di banyak komponen tanpa memanfaatkan React `cache()` atau request memoization bawaan fetch.
- Import server-only module (Prisma client, secret) tanpa proteksi `import "server-only"` di file tersebut — bisa ke-bundle ke client tanpa error jelas di beberapa kasus.
- Menyimpan server state (data dari API) di Zustand/Redux padahal sudah dipegang TanStack Query — menyebabkan dua sumber kebenaran yang bisa out-of-sync.

## Hindari

- Menyarankan Create React App — sudah deprecated, pakai Vite (SPA murni) atau Next.js (full-stack/SSR).
- Menulis komponen class-based baru — gunakan function component + hooks.
- `getServerSideProps`/`getStaticProps` untuk project baru — itu API Pages Router, tidak dipakai di App Router.
- `useEffect` untuk fetch data yang seharusnya bisa diambil di server component.
