---
name: bootstrap
description: Gunakan skill ini untuk proyek yang memakai Bootstrap 5 — layout grid, komponen, kustomisasi Sass, color mode (dark), komponen JavaScript tanpa jQuery, atau integrasi Bootstrap di Django/Flask templates.
---

# 🅱️ *Bootstrap* 5

## 📅 Versi Acuan (diverifikasi dari npm, Desember 2026)

1.  **bootstrap:** `5.3.9`

## 📁 Struktur Folder

```
scss/custom.scss     ← override variabel lalu import Bootstrap
scss/_components/    ← partial untuk komponen kustom
js/main.js           ← import komponen JS Bootstrap yang dipakai
```
Di Django/Flask: file hasil build ditaruh di `static/`, template dasar memuatnya sekali di `base.html`.

## ⚙️ Setup

-   **Dengan bundler (disarankan):** `pnpm add bootstrap @popperjs/core`, lalu kustomisasi via Sass:
    ```scss
    // custom.scss — override variabel SEBELUM import Bootstrap
    $primary: #2563eb;
    $enable-shadows: true;
    @import "bootstrap/scss/bootstrap";
    ```
    Untuk bundle lebih kecil, import hanya bagian yang dipakai (functions, variables, mixins, lalu komponen terpilih).
-   **Via CDN (template Django/Flask sederhana):** salin tag dari dokumentasi resmi lengkap dengan atribut `integrity` (SRI) dan `crossorigin`. Jangan menulis hash SRI dari ingatan.

## ✍️ Konvensi Penulisan Kode

1.  **Tanpa jQuery.** Bootstrap 5 memakai JavaScript native dan atribut `data-bs-*` (`data-bs-toggle="modal"`). Inisialisasi manual bila perlu: `new bootstrap.Modal(el)`.
2.  Tooltip dan popover wajib diinisialisasi manual (opt-in).
3.  **Color mode:** `data-bs-theme="dark"` pada `<html>` atau pada komponen tertentu. Jangan membuat dark mode dengan override CSS manual.
4.  Utamakan utility class Bootstrap (`d-flex`, `gap-3`, `mb-4`) sebelum menulis CSS sendiri; CSS kustom memakai CSS variable Bootstrap (`var(--bs-primary)`).
5.  Grid: `container` → `row` → `col-*`, mobile-first (`col-12 col-md-6`).
6.  Aksesibilitas: pertahankan atribut ARIA dari contoh resmi (modal, dropdown, collapse), label pada form, `visually-hidden` untuk teks pembaca layar.
7.  Jangan mencampur Bootstrap dan Tailwind dalam satu proyek.

## 🔐 Keamanan

-   Konten dinamis di tooltip/popover: biarkan sanitizer bawaan aktif (`sanitize: true`, default); jangan memasukkan HTML dari pengguna.
-   Di template server (Jinja/Django), tetap andalkan autoescape; jangan `|safe` pada data pengguna.

## 🧪 Testing

-   Playwright untuk interaksi komponen (modal, dropdown) termasuk navigasi keyboard.
-   Pemeriksaan aksesibilitas otomatis dengan `@axe-core/playwright`.

## ✅ Verifikasi

-   Komponen interaktif (modal, dropdown, collapse) bekerja dengan keyboard dan menutup dengan `Esc`.
-   Tidak ada error di console browser; build Sass bersih tanpa peringatan deprecation yang baru.
