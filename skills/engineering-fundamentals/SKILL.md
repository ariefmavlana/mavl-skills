---
name: engineering-fundamentals
description: Gunakan skill ini untuk hal-hal lintas-stack — git workflow & commit convention, PR template, checklist code review, incident/rollback checklist, dan checklist keamanan dasar. Trigger untuk task yang tidak spesifik ke satu framework, atau sebagai lapisan tambahan di atas skill spesifik-teknologi.
---

# 🏛️ Fondasi Rekayasa Kode (*Engineering Fundamentals*)

## 📦 Alur Kerja Kontrol Versi (*Git Workflow*)

1.  **Conventional Commits:** Gunakan format pesan komitmen yang terstandardisasi (seperti `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, dan `ci:`) untuk mempermudah pembuatan catatan rilis (*changelog*) otomatis dan pelacakan riwayat kode.
    ```
    feat(auth): tambah login lewat Google OAuth
    fix(prisma): perbaiki connection pool exhaustion di serverless
    refactor(api): pisahkan business logic dari route handler
    ```
2.  **Branch & Repository Naming:** Nama cabang (*branch*) wajib berformat `<type>/<deskripsi-kebab-case>`, opsional dengan ID tiket (`feature/PROJ-123-user-auth`). Type yang dipakai: `feature`, `fix`, `hotfix`, `chore`, `docs`, `refactor`, `test`, `release`. Contoh: `feature/user-auth-flow`, `fix/connection-leak`, `release/1.4.0`. Dilarang awalan nama tool/AI (`claude/`, `ai/`), nama orang, hash, atau timestamp acak; branch buatan tool yang tidak sesuai di-rename (`git branch -m`) sebelum push. Nama repository memakai huruf kecil *kebab-case* yang menjelaskan produk/fungsi (`billing-service`, `company-website`), tanpa awalan tool/AI, nama pribadi, tanggal, atau kata `test`/`new`/`final`.
3.  **Komitmen Fokus & Terisolasi:** Setiap komitmen (*commit*) wajib berisi satu perubahan logis tunggal yang terisolasi. Jangan pernah menggabungkan penataan ulang kode (*refactoring*) skala besar dengan penambahan fitur baru dalam satu komitmen yang sama demi mempermudah tinjauan dan pengembalian versi (*revert*).
4.  **Rebase dan Squash Merge:** Lakukan penyelarasan cabang (*rebase*) ke cabang utama (`main`) sebelum mengajukan permintaan tarik (*pull request* / PR). Gunakan penggabungan rangkum (*squash merge*) saat menyatukan PR ke cabang utama agar riwayat komitmen tetap bersih dan mudah dilacak jika terjadi regresi.
5.  **Semantic Versioning:** Gunakan standar penomoran versi `MAJOR.MINOR.PATCH` untuk pustaka (*library*) yang dirilis. Kenaikan *MAJOR* untuk perubahan yang merusak (*breaking changes*), *MINOR* untuk fitur baru yang kompatibel, dan *PATCH* untuk perbaikan bug.

---

## 📋 Templat Pengajuan Kode (*Pull Request Template*)

```markdown
## Ringkasan Perubahan
<!-- Penjelasan mengenai apa yang diubah dan alasan logis di baliknya -->

## Jenis Perubahan
- Fitur baru (Penambahan kapabilitas sistem)
- Perbaikan Bug (Penyelesaian masalah fungsional)
- Breaking Change (Perubahan yang merusak kompatibilitas mundur)
- Pemeliharaan (Pembaruan dokumentasi atau perkakas pendukung)

## Prosedur Pengujian
<!-- Langkah mendetail bagi peninjau untuk memverifikasi fungsionalitas kode -->

## Daftar Periksa Mandiri
- Seluruh pengujian unit telah ditambahkan dan dinyatakan lulus
- Tidak ada baris kode pelacak debug (console.log / print) yang tertinggal
- Skrip migrasi database (jika ada) telah ditinjau dan bersifat reversible
- Tidak ada kredensial atau variabel rahasia yang terikut di dalam repositori
```

---

## 🔍 Daftar Tinjau Kode (*Code Review Checklist*)

Sebelum mengajukan tinjauan kode atau menyetujui pekerjaan tim, verifikasi poin-poin berikut:

1.  **Bebas dari Pelacak Debug:** Pastikan tidak ada fungsi cetak debug seperti `console.log()` atau `print()` yang tertinggal di lingkungan produksi.
2.  **Penanganan Error Eksplisit:** Seluruh pengecualian (*exceptions*) harus ditangkap dan dikelola secara eksplisit. Dilarang keras menggunakan blok kosong seperti `catch (e) {}` atau `except: pass` yang menyembunyikan kesalahan sistem.
3.  **Keamanan Data Rahasia:** Verifikasi tidak ada kunci rahasia (*secret keys*) yang ditulis keras (*hardcoded*) pada berkas program atau data uji simulasi (*test fixture*).
4.  **Kejelasan Identitas:** Nama variabel dan fungsi harus deskriptif menggambarkan kegunaannya. Hindari nama abstrak seperti `data`, `temp`, atau `x2` untuk entitas bisnis utama.
5.  **Kepatuhan Skema Database:** Seluruh migrasi basis data wajib menyertakan skrip pembatalan (*rollback*) dan telah dievaluasi dampaknya terhadap performa tabel berukuran besar.
6.  **Efisiensi Dependensi:** Tambahkan dependensi pustaka eksternal hanya jika benar-benar dibutuhkan. Jangan mengimpor pustaka besar untuk fungsi sederhana yang bisa ditulis sendiri dengan mudah.

---

## 🚨 Penanganan Insiden & Rollback (*Incident Management*)

Jika terjadi kegagalan sistem pada server produksi, ikuti protokol berikut secara berurutan:

1.  **Stabilkan Dahulu, Analisis Belakangan:** Prioritaskan langkah pengembalian ke versi stabil sebelumnya (*rollback*) untuk mengamankan layanan pengguna sebelum memulai proses pencarian akar masalah (*root cause analysis*).
2.  **Analisis Berbasis Data:** Manfaatkan dashboard observabilitas (seperti grafik tingkat kesalahan, latensi, dan penggunaan sumber daya) untuk mengidentifikasi anomali. Hindari melakukan spekulasi perubahan kode secara acak di server produksi.
3.  **Komunikasi Proaktif:** Laporkan status insiden kepada para pemangku kepentingan (*stakeholders*) sesegera mungkin sejak investigasi dimulai.
4.  **Evaluasi Pasca Insiden:** Setelah sistem kembali normal, buat laporan evaluasi (*post-mortem*) secara objektif tanpa mencari kesalahan individu. Fokuskan evaluasi pada peningkatan ketahanan sistem dan prosedur pencegahan jangka panjang.

---

## 🔒 Prinsip Dasar Pengamanan Jaringan

1.  **Sanitasi Input Tanpa Kecuali:** Lakukan verifikasi dan pembersihan (*sanitization*) pada seluruh parameter masukan (seperti kolom formulir, parameter kueri, isi permintaan, dan tajuk/headers). Jangan pernah mempercayai data dari sisi klien.
2.  **Kueri Terparameterisasi:** Gunakan metode kueri terparameterisasi (*parameterized queries*) untuk semua akses basis data untuk menutup celah serangan *SQL injection*.
3.  **Otorisasi Sisi Server:** Seluruh pembatasan hak akses wajib diverifikasi di sisi server. Jangan hanya mengandalkan penyembunyian tombol atau menu di sisi antarmuka pengguna (*user interface*).
4.  **Batasan Laju Akses (*Rate Limiting*):** Sematkan pembatas laju request (*rate limiter*) pada rute-rute sensitif (seperti rute autentikasi dan pemanggilan *large language models*) untuk menghindari eksploitasi dan pembengkakan biaya API.
