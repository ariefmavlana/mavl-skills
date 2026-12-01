---
name: tailwindcss
description: Gunakan skill ini untuk styling dengan Tailwind CSS v4 — setup di Vite/Next.js/Nuxt, konfigurasi tema berbasis CSS (@theme), dark mode, menyusun class komponen, atau migrasi dari Tailwind v3.
---

# 🌊 *Tailwind CSS* v4

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **tailwindcss:** `4.3.5`
2.  **@tailwindcss/vite:** `4.3.5` (Vite, Nuxt) — untuk Next.js/PostCSS pakai `@tailwindcss/postcss`

## ⚙️ Setup (Konfigurasi Berbasis CSS)

v4 tidak membutuhkan `tailwind.config.js`. Konfigurasi ada di file CSS utama:

```css
/* app.css */
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.19 255);
  --font-sans: "Inter", system-ui, sans-serif;
}

/* dark mode berbasis class .dark (default v4 mengikuti prefers-color-scheme) */
@custom-variant dark (&:where(.dark, .dark *));
```

-   Deteksi file sumber otomatis; tambahkan path di luar proyek dengan `@source "../packages/ui";`.
-   Token di `@theme` otomatis menjadi utility (`bg-brand-500`) sekaligus CSS variable (`var(--color-brand-500)`).
-   Proyek lama dengan `tailwind.config.js` bisa dimuat sementara via `@config "./tailwind.config.js";`, lalu dipindah ke `@theme`.
-   Migrasi v3 → v4: `npx @tailwindcss/upgrade` di branch terpisah, lalu review diff-nya.

## 🧭 Aturan Pemakaian

1.  **Jangan menyusun nama class secara dinamis** (`bg-${color}-500`): scanner tidak bisa mendeteksinya. Petakan ke string lengkap:
    ```ts
    const tone = { danger: "bg-red-600 text-white", info: "bg-sky-600 text-white" } as const;
    ```
2.  Gabungkan class kondisional dengan `clsx`, dan selesaikan konflik dengan `tailwind-merge` (`cn()` helper) untuk komponen yang menerima `className`.
3.  Pengulangan diselesaikan dengan **komponen** (React/Vue), bukan `@apply` massal. `@apply` hanya untuk kasus terbatas (mis. styling konten markdown).
4.  Nilai arbitrer (`w-[37px]`) seperlunya saja; nilai yang berulang jadikan token `@theme`.
5.  Urutan class konsisten dengan `prettier-plugin-tailwindcss` (atau formatter proyek).
6.  Aksesibilitas tetap wajib: `focus-visible:` ring, kontras warna, `sr-only` untuk label tersembunyi, `motion-reduce:`.
7.  Jangan mencampur Tailwind dan Bootstrap dalam satu proyek.

## ✅ Verifikasi

-   Build produksi (`pnpm build`) berhasil dan class yang dipakai muncul di CSS hasil build.
-   Cek tampilan di breakpoint utama (mobile, tablet, desktop) dan di dark mode bila didukung.
