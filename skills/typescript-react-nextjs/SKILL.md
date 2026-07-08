---
name: typescript-react-nextjs
description: Gunakan skill ini untuk semua pekerjaan yang menyentuh React, Next.js (App Router), atau TypeScript — membuat komponen, routing, data fetching/caching, server actions, state management, forms, performance, atau konfigurasi tsconfig/build. Trigger juga saat membahas migrasi Pages Router ke App Router atau upgrade versi Next.js/React.
---

# ⚡ React, Next.js & TypeScript

## 📅 Versi Acuan Utama (Juli 2026)

*   **Next.js:** `16.2.10` Stable (App Router default)
*   **React:** `19.2.7` Stable
*   **Node.js Runtime:** `22.0+` Minimum (`24 LTS` Direkomendasikan)

> [!IMPORTANT]
> Next.js sering merilis *security patches* untuk App Router/Server Components/Proxy. Selalu periksa dan gunakan versi stabil terbaru sebelum melakukan instalasi. Gunakan `npm show next version` untuk mendapatkan versi terbaru.

---

## 🚀 Perubahan Besar Next.js 16 (Wajib Diikuti)

*   **Turbopack Bundler:** Default untuk `next dev` dan `next build`. Konfigurasi custom Webpack lama harus ditinjau ulang sebelum migrasi.
*   **Proxy System (`proxy.ts`):** File `middleware.ts` kini diubah namanya menjadi `proxy.ts`. Konsepnya difokuskan sebagai *network boundary*. File ini harus mengekspor fungsi `proxy` (atau export default).
*   **Async Request APIs:** Fungsi `cookies()`, `headers()`, `params`, dan `searchParams` bersifat **async** (wajib di-`await`).
*   **Opt-In Cache (`"use cache"`):** Secara default, semua kode dinamis akan dieksekusi saat request time. Caching kini bersifat opt-in eksplisit dengan menaruh direktif `"use cache"` di atas modul/fungsi.
*   **ESLint/Biome Native:** Perintah `next lint` dan sistem bawaannya telah dideprecated. Gunakan Biome atau ESLint langsung pada root repository.

---

## 📁 Struktur Folder Proyek yang Direkomendasikan

```
src/
├── app/
│   ├── (marketing)/           # Route groups (tidak memengaruhi path URL)
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   └── settings/page.tsx
│   ├── api/                   # Route handler khusus webhook/caller eksternal
│   ├── proxy.ts               # Network boundary (pengganti middleware.ts)
│   └── layout.tsx
├── components/
│   ├── ui/                    # Komponen primitif/reusable (Button, Input, dsb)
│   └── features/              # Komponen spesifik untuk fitur tertentu
├── lib/                       # Instansiasi client library (Prisma, Auth, dsb)
├── hooks/                     # Custom react hooks
├── types/                     # TypeScript types/interfaces global
└── actions/                   # Server Actions dikelompokkan per domain/modul
```

---

## 💡 Pola Implementasi Terbaik

### 1. Server Components vs Client Components
Secara default, buat semua komponen sebagai **Server Components**. Tambahkan direktif `"use client"` hanya di ujung hierarki pohon komponen (*leaf components*) yang benar-benar membutuhkan browser API, hooks state, atau event listeners.

### 2. Server Actions & Zod Validation
Validasi data dari form secara ketat menggunakan library **Zod** di dalam Server Actions sebelum menyimpan ke database. Jangan pernah mempercayai data mentah dari `FormData`.

```ts
"use server";
import { z } from "zod";

const UserSchema = z.object({
  email: z.string().email("Format email tidak valid"),
  name: z.string().min(1, "Nama tidak boleh kosong"),
});

export async function createUser(formData: FormData) {
  const parsed = UserSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) {
    return { error: parsed.error.flatten() };
  }
  // Lakukan query database dengan parsed.data
}
```

### 3. Data Fetching & Caching
* Gunakan native `fetch()` dengan direktif cache yang eksplisit atau fungsi server component async.
* Gunakan **TanStack Query** untuk data yang membutuhkan interaktivitas dinamis client (seperti pencarian *live*, polling, infinite scroll, dsb.).
* Gunakan **Zustand** untuk manajemen state client global yang kompleks. Hindari Redux kecuali dibutuhkan untuk kebutuhan legacy.

---

## 🛡️ Aturan Strict TypeScript (Non-Negotiable)

> [!WARNING]
> Penggunaan type `any` sangat dilarang. Selalu gunakan tipe data yang tepat atau gunakan `unknown` diikuti dengan *type narrowing*.

Konfigurasi minimal `tsconfig.json` yang wajib digunakan:

```json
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

*   **Named Exports:** Gunakan *named exports* secara default (mis. `export const MyComponent = ...`) karena mempermudah refactoring dan pelacakan oleh tooling. Gunakan *default export* hanya jika diwajibkan oleh konvensi framework (seperti file `page.tsx` atau `layout.tsx`).

---

## ❌ Hal yang Harus Dihindari

*   **Create React App (CRA):** Gunakan Vite untuk SPA murni atau Next.js untuk aplikasi SSR/Fullstack.
*   **Class Components:** Selalu gunakan *function components* dengan *React Hooks*.
*   **useEffect Data Fetching:** Menggunakan `useEffect` untuk fetch data yang seharusnya bisa diambil langsung di tingkat server component.
*   **Duplicate Server State:** Menyimpan salinan data database ke dalam state manager client (seperti Zustand) yang mengakibatkan tidak sinkronnya sumber kebenaran data (*source of truth*).
*   **Direct Google Fonts CDN:** Menggunakan link Google Fonts langsung. Gunakan modul `next/font` untuk mengunduh secara lokal saat build time.
