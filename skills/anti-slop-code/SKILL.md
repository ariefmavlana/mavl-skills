---
name: anti-slop-code
description: Gunakan skill ini saat menulis, mereview, atau membersihkan kode agar tidak menjadi "AI code slop" — komentar berlebihan, defensive check yang tidak perlu, try/catch penelan error, cast `any`, abstraksi spekulatif, gaya yang tidak sesuai file sekitarnya, atau kode yang terlihat benar tapi tidak diverifikasi. Juga untuk perintah "deslop" pada diff sebuah branch.
---

# 🧹 *Anti-Slop Code*

*Code slop* adalah kode yang lolos compile tapi terasa ditulis mesin: lebih panjang dari perlu, berisik, tidak cocok dengan kode sekitarnya, dan menyembunyikan masalah alih-alih menyelesaikannya. Ukurannya sederhana: **apakah engineer senior di tim ini akan menulis baris ini?** Kalau tidak, baris itu slop.

## 🚫 Pola Slop yang Dilarang

**Komentar**
-   Komentar yang mengulang kode (`// increment counter`, `# loop over users`).
-   Komentar naratif tentang proses pembuatan (`// Added this to fix the bug`, `// Updated per request`, `// NEW:`).
-   Docstring/JSDoc panjang untuk fungsi privat yang namanya sudah jelas.
-   Komentar hanya untuk *mengapa* yang tidak terlihat dari kode: batasan bisnis, workaround bug eksternal (dengan link), alasan performa.

**Error handling palsu**
-   `try/catch`/`try/except` yang menelan error, hanya me-log lalu melanjutkan, atau membungkus kode yang tidak bisa gagal.
-   Pengecekan null/undefined/tipe pada nilai yang sudah dijamin oleh tipe, validasi di boundary, atau kode pemanggil.
-   Fallback diam-diam (`?? []`, `or {}`, `default: return null`) yang menyembunyikan kondisi yang seharusnya mustahil. Lebih baik gagal keras.
-   Validasi dilakukan **di boundary** (Zod, Pydantic, Form Request), bukan diulang di setiap lapisan.

**Tipe**
-   `any`, `as unknown as X`, `# type: ignore`, `@ts-ignore`, `@phpstan-ignore` untuk membungkam error. Perbaiki tipenya.
-   Tipe yang menduplikasi tipe yang sudah ada (pakai `z.infer`, tipe hasil generator, model ORM).

**Struktur**
-   Abstraksi untuk satu pemakaian: interface dengan satu implementasi, factory, *manager*/*helper*/*utils* generik, wrapper tipis di atas library.
-   Parameter/opsi konfigurasi yang tidak diminta, *feature flag* spekulatif, kode "untuk nanti".
-   Fungsi yang mengembalikan objek besar padahal pemanggil butuh satu nilai; pemecahan file berlebihan untuk kode kecil.
-   Duplikasi utilitas yang sudah ada di proyek atau di standard library. Cari dulu (Grep) sebelum menulis helper baru.

**Konsistensi**
-   Gaya berbeda dari file sekitar: penamaan, urutan import, pola error, gaya async, quote, struktur folder.
-   Library baru untuk hal yang sudah ditangani library proyek.
-   Log debug yang tertinggal (`console.log`, `print`, `dd()`, `dbg!`), kode yang dikomentari, TODO tanpa pemilik.

**Kejujuran**
-   Test yang hanya mengecek mock dipanggil, test tanpa assert yang berarti, atau test yang diubah agar lulus.
-   Nama fungsi yang menjanjikan lebih dari isinya (`validateAndSave` yang tidak memvalidasi).
-   API, flag, atau versi yang ditebak. Cek dokumentasi (Context7) atau registry.

## ✍️ Cara Menulis Kode yang Bersih

1.  Baca dulu 1–2 file tetangga dan tiru polanya sebelum menulis.
2.  Tulis jalur utama paling sederhana yang lolos test; tambah penanganan error hanya untuk kegagalan yang **nyata** (I/O, jaringan, input pengguna, race).
3.  Setelah selesai, baca diff sendiri dan hapus: komentar yang tidak menjelaskan *mengapa*, cabang yang tidak bisa terjadi, variabel sekali pakai yang tidak menambah kejelasan, import yatim.
4.  Kalau diff lebih dari ~2× ukuran yang diperkirakan, berhenti dan sederhanakan.

## 🔁 Prosedur *Deslop* (untuk diff branch)

```bash
git diff main...HEAD          # atau base branch proyek
```
1.  Telusuri setiap hunk dengan daftar pola di atas.
2.  Hapus atau sederhanakan hanya baris yang **diperkenalkan branch ini**. Kode lama dilaporkan, tidak disentuh.
3.  Jangan mengubah perilaku. Jalankan lint, typecheck, dan test setelahnya.
4.  Laporkan 1–3 kalimat: apa yang dihapus dan mengapa.

## ✅ Verifikasi

-   [ ] Tidak ada komentar yang sekadar mengulang kode atau menceritakan proses.
-   [ ] Tidak ada catch yang menelan error; tidak ada fallback diam-diam untuk kondisi mustahil.
-   [ ] Tidak ada `any`/ignore baru tanpa alasan tertulis.
-   [ ] Tidak ada abstraksi, opsi, atau dependency yang tidak diminta.
-   [ ] Gaya identik dengan file sekitarnya; lint, typecheck, dan test lulus.

Sumber yang disintesis: prinsip *Simplicity First* dan *Surgical Changes* dari [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), pola *deslop* dari [brianlovin](https://www.skills.sh/brianlovin/claude-config/deslop) dan komunitas Claude Code.
