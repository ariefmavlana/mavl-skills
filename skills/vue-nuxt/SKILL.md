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
6.  **TypeScript:** tetap `6.0.x` (lihat peringatan di skill `typescript`: `@nuxt/eslint` dan vue-tsc bergantung pada compiler API TypeScript).

## 📁 Struktur Folder

Struktur Nuxt 4 ([nuxt.com/docs/4.x/directory-structure](https://nuxt.com/docs/4.x/directory-structure)):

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

## ✍️ Konvensi Penulisan Kode

Sumber: [Vue Style Guide](https://vuejs.org/style-guide/) prioritas A dan B.

-   Nama komponen multi-kata (`UserCard`, bukan `Card`), kecuali root `App`.
-   Satu komponen per file; nama file SFC `PascalCase.vue` (pilihan proyek ini; jangan dicampur kebab-case).
-   Komponen dasar diberi prefix `Base`/`App` (`BaseButton`); komponen anak yang terikat induk memakai nama induk sebagai prefix (`TodoListItem`).
-   Nama dimulai dari kata paling umum (`SearchButtonClear`), kata lengkap tanpa singkatan.
-   Di template SFC: komponen PascalCase dan self-closing bila kosong (`<UserCard />`).
-   Composable `useXxx` di file `useXxx.ts`; store Pinia `useXxxStore`.
-   Lint: `@nuxt/eslint` (Nuxt) atau `eslint-plugin-vue` (Vue murni); format konsisten dengan formatter proyek.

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

## 🧪 Testing

-   Vitest + `@nuxt/test-utils` (Nuxt) atau Vue Test Utils (Vue murni) untuk komponen dan composable.
-   Server route dites lewat `$fetch` di lingkungan test Nuxt; logika bisnis di `server/utils` dites sebagai fungsi biasa.
-   Playwright untuk alur E2E utama.

## ✅ Verifikasi

```bash
pnpm lint
pnpm typecheck        # script: nuxi typecheck (Nuxt) / vue-tsc --noEmit (Vue murni)
pnpm test
pnpm build
pnpm audit --audit-level=high
```
