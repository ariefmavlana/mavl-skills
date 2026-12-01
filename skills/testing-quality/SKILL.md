---
name: testing-quality
description: Gunakan skill ini saat menulis test (unit/integration/E2E) atau mengonfigurasi tooling kualitas kode (linter, formatter, type checker) untuk stack TypeScript/React/Next.js maupun Python/Django/FastAPI. Trigger untuk pertanyaan seputar Vitest, Playwright, pytest, Ruff, ESLint/Biome, atau strategi coverage.
---

# 🧪 *Testing* & *Code Quality Tooling*

## 📅 Perkakas Pengujian yang Direkomendasikan (diverifikasi Desember 2026: Vitest `5.1`, Playwright `1.65`, pytest `9.2`, Ruff `0.17`)

### 1. Ekosistem Frontend & Node.js (*TypeScript*)
*   **Vitest:** Menjadi pilihan utama (*default*) untuk pengujian unit (*unit test*) dan komponen (*component test*) pada proyek baru. Memiliki performa tinggi dan kompatibilitas API yang selaras dengan *Jest* serta terintegrasi langsung dengan konfigurasi *Vite* dan *Next.js*.
*   **Playwright:** Digunakan secara khusus untuk pengujian ujung-ke-ujung (*end-to-end* / E2E) pada peramban asli (*Chromium*, *Firefox*, dan *WebKit*). Wajib digunakan untuk memverifikasi alur kerja krusial seperti proses masuk (*login flow*) atau pembayaran (*checkout flow*).
*   **@testing-library/react:** Digunakan bersama *Vitest* untuk berinteraksi langsung dengan *DOM* menggunakan metode penyaringan yang mirip dengan interaksi pengguna asli (seperti `getByRole` atau `getByText`), bukan berbasis detail implementasi seperti nama kelas (*class name*) atau status internal (*internal state*).

### 2. Ekosistem Python
*   **pytest:** Menjadi pelaksana pengujian (*test runner*) utama menggantikan pustaka bawaan `unittest`. Menyediakan sistem *fixture* yang dinamis serta ekosistem *plugin* yang luas seperti `pytest-asyncio`, `pytest-django`, dan `pytest-cov`.
*   **httpx.AsyncClient:** Digunakan secara khusus untuk melakukan pengujian *endpoint* asinkron pada *FastAPI*. Hindari penggunaan `TestClient` sinkron apabila rute yang diuji dideklarasikan sebagai fungsi asinkron (`async def`).

---

## ✍️ Standar Kerapian Kode (*Linting & Formatting*)

### 1. TypeScript & JavaScript
1.  **ESLint & Prettier:** Tetap menjadi kombinasi paling matang dan didukung luas oleh ekosistem perkakas editor kode. Menjadi rekomendasi utama untuk konsistensi tim.
2.  **Biome:** Alternatif perkakas berbasis bahasa *Rust* yang menyatukan peran *linter* dan *formatter* ke dalam satu biner (*single binary*). Sangat direkomendasikan untuk proyek baru dengan waktu konfigurasi minimal.
3.  **Satu Sumber Kebenaran:** Wajib memilih salah satu dari konfigurasi di atas. Dilarang keras mencampuradukkan *ESLint* dan *Biome* untuk tujuan pemeriksaan yang sama guna menghindari konflik konfigurasi.

### 2. Python
1.  **Ruff:** Menggantikan peran `black`, `flake8`, dan `isort` sekaligus menggunakan satu berkas konfigurasi `pyproject.toml`. Menjadi standar utama untuk proyek baru karena kecepatannya.
2.  **Static Type Checker:** Gunakan `mypy` atau `pyright` secara berdampingan dengan *Ruff*. Perlu dipahami bahwa *Ruff* hanya mendeteksi gaya penulisan dan kesalahan sintaksis, sedangkan validasi kebenaran tipe data (*type correctness*) tetap dikelola oleh pemindai tipe statis (*static type checker*).

---

## 📦 Pengelola Paket (*Package Manager*)

1.  **Node.js:** Gunakan `pnpm` secara bawaan karena efisiensi penyimpanan binarinya (*content-addressable store*) serta resolusi dependensi yang ketat untuk mencegah dependensi siluman (*phantom dependencies*). Alternatif seperti `bun` dapat digunakan jika ingin menyatukan *runtime* dan *test runner*.
2.  **Python:** Gunakan `uv` sebagai pengelola paket utama. Memiliki kecepatan resolusi dependensi yang sangat tinggi serta menghasilkan berkas kunci `uv.lock` untuk menjamin build yang konsisten (*reproducible build*).

---

## 🎯 Strategi Pengujian yang Efektif

1.  **Distribusi Piramida Pengujian:** Prioritaskan jumlah pengujian unit (*unit test*) yang cepat dan terisolasi, diikuti dengan pengujian integrasi (*integration test* dengan basis data lokal), dan batasi pengujian E2E hanya untuk skenario transaksi utama karena biaya eksekusinya yang mahal.
2.  **Pengujian Deterministik:** Pastikan hasil pengujian bersifat konsisten (*deterministic*). Hindari pengujian yang bergantung pada waktu sistem saat ini (gunakan pembekuan waktu atau *mock/freeze time*), urutan eksekusi berkas lain, atau pemanggilan API eksternal secara langsung tanpa menggunakan simulasi (*mock/stub*).
3.  **Isolasi Database:** Untuk pengujian backend, gunakan basis data pengujian terpisah atau terapkan mekanisme pembatalan transaksi (*transaction rollback*) pada akhir setiap fungsi pengujian untuk menghindari kebutuhan pembuatan skema berulang.
4.  **Kualitas Assertions:** Jangan mengejar nilai persentase cakupan kode (*code coverage*) dengan menulis pengujian yang lemah (seperti hanya menggunakan `expect(result).toBeDefined()`). Fokuskan pengujian untuk memverifikasi perilaku sistem (*behavior*) yang diharapkan.
5.  **Pengujian Sistem Multi-Agen (AI):** Pisahkan pengujian struktur luaran (memverifikasi validitas skema *Pydantic*) dengan pengujian kualitas teks hasil generasi LLM (gunakan metode *LLM-as-judge* atau evaluasi berbasis rubrik). Jangan satukan kedua pemeriksaan ini dalam satu fungsi asertif (*assertion*) yang sama.

---

## ❌ Hal yang Harus Dihindari dalam Pengujian

*   **Penyusunan Mock Terlalu Dalam:** Menulis kode simulasi (*mocking*) yang terlalu kompleks sehingga pengujian hanya menguji kode simulasi itu sendiri, bukan logika aplikasi aslinya.
*   **Pengujian E2E yang Flaky:** Menulis pengujian E2E tanpa penanganan waktu tunggu elemen yang dinamis. Gunakan fitur *auto-waiting* bawaan *Playwright*, hindari penggunaan jeda waktu tetap (*sleep/timeout*).
*   **Eksekusi Berurutan pada CI:** Menjalankan kumpulan pengujian (*test suite*) besar secara sekuensial pada server *CI/CD*. Aktifkan eksekusi paralel (*parallel run*) menggunakan fitur bawaan *Vitest* atau *pytest-xdist* untuk meminimalkan waktu tunggu.
*   **Asersi Generik:** Menggunakan asersi tidak spesifik seperti `toBeTruthy()` pada variabel yang seharusnya bisa diverifikasi nilainya secara presisi.
