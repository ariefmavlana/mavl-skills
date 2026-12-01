---
name: anti-slop-frontend
description: Gunakan skill ini setiap kali membuat atau mengubah UI — halaman, landing page, dashboard, komponen, tema, atau copy antarmuka — agar hasilnya punya identitas visual yang disengaja dan UX yang benar, bukan tampilan generik "buatan AI" (gradien ungu, kartu seragam, emoji di heading, eyebrow label di mana-mana, animasi fade di setiap section).
---

# 🎨 *Anti-Slop Frontend & UI/UX*

UI slop adalah antarmuka yang terlihat "rapi" tapi bisa ditukar dengan ribuan situs lain, karena setiap keputusan diambil dari default paling umum. Prinsip utama: **setiap keputusan visual harus berasal dari produk, pengguna, dan konten, bukan dari template.** Kalau brief atau design system proyek sudah menentukan gaya, ikuti itu persis; aturan di sini untuk keputusan yang belum ditentukan.

## 🚫 Tanda UI Slop

**Komposisi**
-   Hero formula: headline besar + subjudul abu + dua tombol + gradien/blob di latar, atau "angka besar + label kecil + statistik".
-   Deretan kartu identik (radius sama, bayangan abu sama, ikon di lingkaran berwarna) untuk semua jenis konten.
-   Setiap section punya struktur sama: eyebrow kecil → heading → paragraf → grid 3 kolom.
-   Dekorasi yang tidak membawa informasi: nomor `01/02/03` untuk hal yang bukan urutan, garis pemisah, badge, blob, *glassmorphism* tanpa alasan.

**Warna & tipografi**
-   Gradien ungu-biru/indigo, aksen neon tunggal di atas hampir-hitam, atau krem + serif + terracotta sebagai "default elegan".
-   Font default tanpa keputusan (Inter/system untuk segalanya) atau tiga+ keluarga font yang saling bersaing.
-   Satu kata di headline diberi warna/italic/gradien; label ALL-CAPS kecil di atas setiap judul; meta "A · B · C".
-   Kontras rendah (teks abu muda di atas putih) demi kesan "minimal".

**Gerak**
-   Fade-and-slide-up di setiap section, hover lift di setiap kartu, parallax tanpa tujuan.
-   Animasi yang tidak menghormati `prefers-reduced-motion`.

**Konten & copy**
-   Emoji di heading dan tombol, ikon dekoratif di setiap bullet.
-   Copy pemasaran generik ("Unlock the power of…", "Seamless", "Revolutionize your workflow"), lorem ipsum, testimoni dan angka palsu.
-   Tombol "Submit"/"Click here"; pesan error yang meminta maaf tanpa memberi solusi.

**UX**
-   Hanya *happy path*: tidak ada state loading, kosong, error, dan konten panjang/pendek ekstrem.
-   Desktop-only; elemen interaktif tanpa fokus terlihat; target sentuh kecil; `div` yang dijadikan tombol.

## ✅ Cara Merancang

1.  **Pahami konteks dulu:** siapa pengguna, tugas utama mereka, dan perasaan apa yang dituju. Cek design system, token, dan komponen yang sudah ada di proyek; gunakan itu sebelum membuat yang baru.
2.  **Tulis rencana token singkat sebelum kode:** 4–6 warna bernama (hex), peran tipografi (display, body, mono bila perlu) dengan skala yang jelas, satu kalimat arah layout, plus wireframe ASCII untuk halaman baru. Review rencana itu terhadap daftar slop di atas, revisi, baru tulis kode.
3.  **Tipografi membawa karakter:** satu keluarga, atau dua yang jelas berbeda peran. Panjang baris body ≤ ~75 karakter; hierarki lewat ukuran, weight, dan spasi, bukan warna-warni.
4.  **Layout dari konten:** bentuk komponen mengikuti data yang ditampilkan (tabel untuk perbandingan, daftar untuk urutan, kartu hanya untuk item yang setara dan bisa diklik). Variasikan ritme antar section.
5.  **Gerak hemat dan bermakna:** satu transisi yang terorkestrasi lebih baik dari banyak efek tersebar; animasi merespons aksi pengguna; durasi 150–300 ms; hormati `prefers-reduced-motion`.
6.  **Copy untuk pengguna:** kalimat aktif, *sentence case*, tombol menyebut aksinya ("Simpan perubahan"), istilah konsisten dalam satu alur, error menjelaskan apa yang terjadi dan cara memperbaikinya, empty state mengajak ke aksi berikutnya.
7.  **Kurangi satu hal:** sebelum selesai, hapus satu aksesori dekoratif yang tidak dibutuhkan.

## ♿ Batas Minimum Kualitas

-   Responsif mulai 360 px; tanpa scroll horizontal.
-   Kontras WCAG 2.2 AA (4.5:1 teks normal, 3:1 teks besar dan komponen UI); fokus keyboard terlihat; target sentuh ≥ 24×24 px.
-   HTML semantik (`button`, `a`, `label`, landmark), `alt` yang bermakna, form dengan label dan pesan error terhubung (`aria-describedby`).
-   Setiap tampilan data punya state loading, kosong, error, dan sukses.
-   Dark mode (bila ada) dirancang, bukan sekadar invert.
-   Gaya ikuti stack proyek: lihat skill `tailwindcss`, `bootstrap`, `web-fundamentals`, `typescript-react-nextjs`, atau `vue-nuxt`.

## 🧪 Verifikasi

-   [ ] Buka hasilnya di browser (desktop dan lebar ~375 px), ambil screenshot, dan kritik sendiri terhadap daftar slop di atas.
-   [ ] Cek dengan keyboard saja (Tab, Enter, Esc) dan dengan `prefers-reduced-motion`.
-   [ ] Jalankan audit aksesibilitas (Lighthouse atau axe) bila tersedia; tidak ada pelanggaran kontras atau label.
-   [ ] Tidak ada lorem ipsum, data palsu, emoji di heading, atau copy pemasaran generik.

Sumber yang disintesis: skill [`frontend-design` Anthropic](https://github.com/anthropics/skills), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), dan katalog anti-pattern desain komunitas Claude Code.
