---
name: vue-nuxt
description: Gunakan skill ini untuk pekerjaan Vue 3 dan Nuxt 4 — komponen dengan script setup, composable, Pinia, data fetching (useFetch/useAsyncData), server routes Nitro, runtimeConfig, middleware, SSR/hydration, atau upgrade Nuxt 3 ke 4.
---

# 💚 *Vue* & *Nuxt*

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **Nuxt:** `4.7.1`
2.  **Vue:** `3.5.46`
3.  **Pinia:** `4.1.0`
4.  **@nuxt/ui:** `4.13.1` (opsional)
5.  **vue-tsc:** `3.3.14` (typecheck SFC)

## 🏗️ Struktur Nuxt 4

```
app/            ← kode aplikasi (alias ~ menunjuk ke sini)
  components/  composables/  layouts/  middleware/  pages/  plugins/  utils/
  app.vue  app.config.ts
server/         ← API & logika server (tetap di root)
  api/  middleware/  utils/
shared/         ← kode yang dipakai app dan server
public/
nuxt.config.ts
```
Proyek Nuxt 3 dengan struktur lama tetap terdeteksi otomatis. Migrasi: `npx nuxt upgrade --dedupe`, lalu codemod `npx codemod@latest nuxt/4/file-structure` di branch terpisah dan review diff-nya.

## 🧭 Komponen Vue

```vue
<script setup lang="ts">
const props = defineProps<{ title: string; count?: number }>();
const emit = defineEmits<{ select: [id: string] }>();
const model = defineModel<string>({ required: true });
const doubled = computed(() => (props.count ?? 0) * 2);
</script>
```
-   Selalu `<script setup lang="ts">`; props dan emits bertipe.
-   `computed` untuk turunan state; `watch` hanya untuk efek samping.
-   Logika yang dipakai ulang jadi composable `useXxx()` di `app/composables/`.
-   Pinia untuk state global lintas halaman; state lokal tetap di komponen. Di Nuxt, state SSR-safe sederhana bisa memakai `useState`.

## 🔄 Data Fetching (SSR-aware)

-   Saat render (setup): `useFetch` / `useAsyncData` — data di-fetch sekali di server lalu diteruskan ke klien tanpa fetch ganda.
-   Di event handler (klik, submit): `$fetch`, bukan `useFetch`.
-   Tangani `error` dan `status` dari `useFetch`; jangan anggap data selalu ada.
-   Hindari mismatch hydration: jangan pakai `Date.now()`, `Math.random()`, atau `window` saat render; bungkus kode khusus browser dengan `<ClientOnly>` atau `onMounted`.

## 🖥️ Server Routes (Nitro)

```ts
// server/api/users.post.ts
import { z } from "zod";
const Body = z.object({ email: z.email(), name: z.string().min(1) });

export default defineEventHandler(async (event) => {
  const session = await requireUserSession(event); // contoh util auth proyek; selalu cek auth di server
  const body = await readValidatedBody(event, Body.parse);
  return createUser(session.user.id, body);
});
```

## 🔐 Keamanan

-   **runtimeConfig:** secret hanya di `runtimeConfig` (server-only); `runtimeConfig.public` dan env `NUXT_PUBLIC_*` terlihat oleh klien.
-   **Otorisasi di server route**, bukan hanya di route middleware (middleware halaman berjalan di klien juga dan bisa dilewati).
-   **XSS:** jangan `v-html` dengan data pengguna; kalau terpaksa, sanitasi (DOMPurify).
-   Validasi semua body/query di server route (`readValidatedBody`, `getValidatedQuery`).
-   Header keamanan dan CSP: pertimbangkan modul `nuxt-security`.

## ✅ Verifikasi

```bash
pnpm exec nuxi typecheck     # Vue murni: pnpm exec vue-tsc --noEmit
pnpm exec vitest run
pnpm build
```
