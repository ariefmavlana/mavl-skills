---
name: typescript-react-nextjs
description: Gunakan skill ini untuk semua pekerjaan yang menyentuh React, Next.js (App Router), atau TypeScript — membuat komponen, routing, data fetching/caching, server actions, state management, forms, performance, atau konfigurasi tsconfig/build. Trigger juga saat membahas migrasi Pages Router ke App Router atau upgrade versi Next.js/React.
---

# ⚡ *React*, *Next.js* & *TypeScript*

## 📅 Versi Acuan (diverifikasi dari npm & endoflife.date, Desember 2026)

1.  **Next.js:** `16.4.6` *Stable* (*App Router default*)
2.  **React:** `19.3.1` *Stable*
3.  **Node.js Runtime:** `24 LTS` *Minimum* untuk proyek baru, `26 LTS` direkomendasikan (Node 22 dan lebih lama tidak dipakai untuk proyek baru)
4.  **TypeScript:** `6.0.x` selama proyek memakai ESLint — `eslint-config-next 16.4.6` bergantung pada `typescript-eslint ^8.56` yang hanya mendukung TypeScript `<6.1`. TypeScript `7.0` hanya bila lint memakai Biome (lihat skill `typescript`).

> [!IMPORTANT]
> *Next.js* sering merilis tambalan keamanan (*security patches*) untuk *Server Components* dan *Proxy*. Selalu periksa dan gunakan versi stabil terbaru sebelum melakukan instalasi. Jalankan perintah `npm show next version` untuk mendapatkan rilis stabil terkini.

---

## 🚀 Perubahan Besar *Next.js 16* (Wajib Diikuti)

1.  **Turbopack Bundler:** Menjadi bundler bawaan (*default*) untuk perintah `next dev` dan `next build`. Seluruh konfigurasi kustom *Webpack* lama harus ditinjau ulang sebelum migrasi dilakukan.
2.  **Proxy System (`proxy.ts`):** Berkas `middleware.ts` kini diubah namanya menjadi `proxy.ts` yang difokuskan sebagai batas jaringan (*network boundary*). Berkas ini wajib mengekspor fungsi `proxy` (atau *export default*).
3.  **Async Request APIs:** Pemanggilan fungsi `cookies()`, `headers()`, `params`, dan `searchParams` bersifat asinkron (wajib menyertakan perintah `await`).
4.  **Opt-In Cache (`"use cache"`):** Secara default, semua kode dinamis akan dieksekusi saat waktu permintaan (*request time*). Mekanisme penyimpanan cache (*caching*) kini bersifat pilihan eksplisit (*opt-in*) dengan menuliskan direktif `"use cache"` di atas modul atau fungsi.
5.  **ESLint/Biome Native:** Perintah bawaan `next lint` telah usang (*deprecated*). Jalankan linter *Biome* atau *ESLint* secara langsung pada root repository.

---

## 📁 Struktur Folder

Next.js tidak memaksakan organisasi folder ([dokumentasi project structure](https://nextjs.org/docs/app/getting-started/project-structure)); pola berikut dipakai konsisten di semua proyek:

```
src/
├── app/
│   ├── (marketing)/           # Route groups (tidak memengaruhi path URL)
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   └── settings/page.tsx
│   ├── api/                   # Route handler khusus webhook/caller eksternal
│   ├── _components/           # Private folder: tidak menjadi route
│   └── layout.tsx
├── proxy.ts                   # Network boundary (pengganti middleware.ts), sejajar dengan app/
├── components/
│   ├── ui/                    # Komponen primitif/reusable (Button, Input, dsb)
│   └── features/              # Komponen spesifik untuk fitur tertentu
├── lib/                       # Instansiasi client library (Prisma, Auth, dsb)
├── hooks/                     # Custom react hooks
├── types/                     # TypeScript types/interfaces global
└── actions/                   # Server Actions dikelompokkan per domain/modul
```
-   File route khusus: `page`, `layout`, `loading`, `error`, `not-found`, `route`, `template`, `default`. Sebuah folder hanya menjadi URL publik bila berisi `page` atau `route`.
-   `(group)` tidak muncul di URL; `_folder` dikecualikan dari routing.
-   Migrasi `middleware.ts` → `proxy.ts`: `npx @next/codemod@canary middleware-to-proxy .` (proxy berjalan di runtime Node.js).

## ✍️ Konvensi Penulisan Kode

-   Komponen `PascalCase`, hook diawali `use`, keduanya mengikuti [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks) (dipanggil di top level, bukan di dalam kondisi/loop).
-   Nama file kebab-case (`user-card.tsx`) yang mengekspor komponen PascalCase; konsisten di seluruh proyek.
-   Lint: `eslint-config-next` (sudah termasuk `eslint-plugin-react-hooks`) atau Biome; format: Prettier atau Biome. Pilih satu kombinasi per proyek.
-   Props bertipe eksplisit (`type UserCardProps = { ... }`), tanpa `React.FC`.
-   Satu komponen utama per file; komponen kecil yang hanya dipakai di satu route ditaruh di `_components` route tersebut (colocation).

---

## 💡 Pola Implementasi Terbaik

### 1. *Server Components* vs *Client Components*
Secara default, buat semua komponen sebagai *Server Components*. Tambahkan direktif `"use client"` hanya di ujung hierarki pohon komponen (*leaf components*) yang benar-benar membutuhkan *browser API*, kait status (*hooks state*), atau pemantau aktivitas (*event listeners*).

### 2. *Server Actions* & *Zod Validation*
Lakukan validasi data dari form secara ketat menggunakan pustaka *Zod* di dalam *Server Actions* sebelum melakukan operasi penyimpanan data ke basis data. Jangan pernah mempercayai data mentah dari objek `FormData`.

```ts
"use server";
import { z } from "zod";

const UserSchema = z.object({
  email: z.email("Format email tidak valid"),
  name: z.string().min(1, "Nama tidak boleh kosong"),
});

export async function createUser(formData: FormData) {
  const parsed = UserSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) {
    return { error: z.flattenError(parsed.error) };
  }
  // Lakukan query database dengan parsed.data
}
```

### 3. Pemrosesan & Penyimpanan Data (*Data Fetching & Caching*)
1. Gunakan fungsi bawaan `fetch()` dengan direktif cache yang eksplisit atau jalankan kueri asinkron langsung di dalam *Server Component*.
2. Manfaatkan pustaka *TanStack Query* untuk data yang membutuhkan interaktivitas dinamis pada sisi klien (seperti pencarian *live*, penarikan data berkala atau *polling*, serta gulir tanpa batas atau *infinite scroll*).
3. Gunakan *Zustand* untuk manajemen status klien global (*global client state*) yang kompleks. Hindari penggunaan *Redux* kecuali untuk memelihara proyek lama (*legacy project*).

---

## 🛡️ Aturan Strict *TypeScript* (Non-Negotiable)

> [!WARNING]
> Penggunaan tipe data `any` sangat dilarang keras. Selalu definisikan tipe data yang spesifik atau gunakan tipe data `unknown` diikuti dengan penyempitan tipe (*type narrowing*).

Pakai tsconfig yang dibuat `create-next-app`, lalu tambahkan opsi strict dari baseline di skill `typescript` (`strict`, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`, dst.).

*   **Named Exports:** Gunakan ekspor bernama (*named exports*) secara bawaan (misalnya: `export const MyComponent = ...`) untuk mempermudah proses penataan ulang kode (*refactoring*) dan pelacakan oleh perkakas kerja (*tooling*). Gunakan *default export* hanya jika diwajibkan oleh konvensi struktur berkas *framework* (seperti pada file `page.tsx` atau `layout.tsx`).

---

## 🔐 Keamanan

-   **Otorisasi di setiap Server Action dan Route Handler**, bukan hanya di `proxy.ts`: Server Action adalah endpoint publik yang bisa dipanggil langsung.
-   Validasi semua input (`FormData`, `params`, `searchParams`, body) dengan Zod.
-   Data ke Client Component hanya field yang diperlukan (DTO); jangan kirim objek database utuh.
-   Secret tanpa prefix `NEXT_PUBLIC_`; tandai modul server dengan `import "server-only"`.
-   Header keamanan (CSP, `X-Frame-Options`/`frame-ancestors`, HSTS) di `next.config` atau `proxy.ts`.
-   `dangerouslySetInnerHTML` hanya dengan HTML yang sudah disanitasi.
-   Upgrade patch Next.js segera saat ada advisory keamanan.

## 🧪 Testing

-   Vitest + Testing Library untuk komponen dan util; Playwright untuk alur E2E (login, checkout).
-   Server Action dan logika domain dites sebagai fungsi biasa, terpisah dari UI.

---

## ❌ Hal yang Harus Dihindari dalam Pengembangan Frontend

*   **Create React App (CRA):** Menggunakan *CRA* yang telah usang. Gunakan *Vite* untuk aplikasi halaman tunggal (*single page application* / SPA) murni, atau *Next.js* untuk aplikasi *fullstack* berbasis SSR.
*   **Class Components:** Menulis komponen berbasis kelas baru. Gunakan komponen fungsi (*function components*) yang dikombinasikan dengan *React Hooks*.
*   **useEffect Data Fetching:** Melakukan penarikan data menggunakan *hook* `useEffect` pada sisi klien untuk data yang seharusnya bisa ditarik langsung di tingkat *Server Component*.
*   **Duplicate Server State:** Menyimpan salinan data basis data ke dalam pengelola status klien (seperti *Zustand*), yang mengakibatkan inkonsistensi data dengan sumber kebenaran utama (*source of truth*).
*   **Direct Google Fonts CDN:** Menggunakan tautan *Google Fonts* secara langsung melalui tag HTML `<link>`. Gunakan modul resmi `next/font` untuk mengunduh dan menyajikan berkas font secara lokal saat waktu kompilasi (*build time*).

## ✅ Verifikasi

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm audit --audit-level=high
```
