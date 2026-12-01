---
name: web-fundamentals
description: Gunakan skill ini untuk HTML, CSS, dan JavaScript murni (tanpa framework) — markup semantik, aksesibilitas, layout CSS modern, DOM, fetch, event, serta keamanan sisi klien. Juga dasar yang berlaku di dalam React, Vue, Tailwind, dan Bootstrap.
---

# 🌐 *Web Fundamentals* — HTML, CSS, JavaScript

## 🧱 HTML Semantik & Aksesibilitas (target WCAG 2.2 AA)

1.  Pakai elemen sesuai makna: `header`, `nav`, `main` (satu per halaman), `article`, `section`, `footer`, `button` untuk aksi, `a` untuk navigasi. Jangan `div` yang diberi `onclick`.
2.  Satu `h1` per halaman, heading berurutan tanpa lompat level.
3.  Setiap input punya `<label for>`; error form dihubungkan dengan `aria-describedby`.
4.  Gambar informatif punya `alt` yang bermakna; gambar dekoratif `alt=""`.
5.  Semua interaksi bisa dengan keyboard; fokus terlihat (`:focus-visible`), tanpa `outline: none` tanpa pengganti.
6.  Kontras teks minimal 4.5:1 (3:1 untuk teks besar). ARIA hanya bila elemen native tidak cukup.
7.  `<html lang="id">` (atau bahasa konten), `<meta name="viewport" content="width=device-width, initial-scale=1">`.

## 🎨 CSS Modern

-   Layout: Flexbox untuk satu dimensi, Grid untuk dua dimensi. Hindari float dan posisi absolut untuk layout.
-   *Custom properties* untuk token desain (`--color-primary`), *logical properties* (`margin-inline`, `padding-block`).
-   Responsif *mobile-first*; *container queries* (`@container`) untuk komponen yang bergantung lebar wadah.
-   Fitur yang didukung baseline browser modern dan aman dipakai: nesting CSS, `:has()`, `clamp()` untuk tipografi fluid.
-   Hormati preferensi pengguna: `@media (prefers-reduced-motion: reduce)` dan `prefers-color-scheme`.
-   Hindari `!important` dan selector yang terlalu spesifik; gunakan satu metodologi konsisten (atau utility seperti Tailwind).

## ⚡ JavaScript

-   ES modules (`type="module"`), `const` default, `let` bila perlu, tanpa `var`.
-   `async/await` dengan penanganan error eksplisit; `fetch` tidak melempar error untuk status 4xx/5xx:
    ```js
    const controller = new AbortController();
    const res = await fetch(url, { signal: controller.signal });
    if (!res.ok) throw new Error(`Request failed: ${res.status}`);
    const data = await res.json();
    ```
-   *Event delegation* untuk daftar dinamis; lepaskan listener/timer saat elemen dibuang.
-   Jangan memblokir main thread dengan loop berat; pecah pekerjaan atau pakai Web Worker.

## 🔐 Keamanan Sisi Klien

-   **XSS:** isi data pengguna dengan `textContent`, bukan `innerHTML`. Kalau HTML benar-benar diperlukan, sanitasi dengan DOMPurify.
-   Tanpa inline event handler (`onclick="..."`) dan inline script, supaya *Content Security Policy* bisa ketat.
-   Jangan simpan token sensitif di `localStorage`; pilih cookie `HttpOnly` dari server.
-   Validasi di klien hanya untuk UX; validasi sesungguhnya di server.
-   Script pihak ketiga dari CDN memakai atribut `integrity` (SRI) dan `crossorigin`.

## ✅ Verifikasi

-   Navigasi seluruh alur hanya dengan keyboard.
-   Lighthouse (Chrome DevTools) untuk Accessibility dan Best Practices; perbaiki semua temuan kritis.
-   Validasi HTML (validator.w3.org) untuk halaman statis.
