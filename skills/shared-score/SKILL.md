---
name: shared-score
description: Format dan lokasi kanonis untuk brief/keputusan yang harus dibaca sama oleh semua agent (LEAD/sesi utama, coder, reviewer). Dipakai setiap kali mulai task baru atau saat perlu cek keputusan yang sudah diambil sebelumnya.
---

# Shared Score

Shared score adalah satu-satunya sumber kebenaran (*single source of truth*) soal keputusan task yang sedang berjalan. Tanpa ini, tiap agent bisa membaca versi "kebenaran" yang berbeda-beda, dan nada mulai hilang di tengah orkestrasi meski tiap agent individu bekerja benar.

## Lokasi

`docs/shared-score/<nama-task>.md` di root workspace. Satu file per task, bukan satu file besar untuk semua task.

## Struktur Wajib

```markdown
# Shared Score: <nama-task>

## Status
<draft | disetujui-orkestrator | sedang-dieksekusi | selesai>

## Non-negotiable
- Kontrak interface, batasan arsitektur, constraint yang tidak boleh dilanggar.

## Terbuka untuk interpretasi
- Bagian yang sengaja dibiarkan fleksibel untuk coder.

## Asumsi yang diambil LEAD
- Daftar asumsi eksplisit, supaya orkestrator bisa koreksi sebelum eksekusi.

## Log Perubahan
- <tanggal> - <agent> - <apa yang berubah dan kenapa>

## Temuan Di Luar Scope
- Diisi coder kalau menemukan sesuatu di luar brief. Bukan dieksekusi sendiri, tapi dicatat di sini untuk ditinjau LEAD/orkestrator.
```

## Aturan

1. Semua agent WAJIB membaca file ini di awal task sebelum bertindak.
2. Hanya LEAD yang boleh mengubah bagian "Non-negotiable" dan "Terbuka untuk interpretasi". coder hanya menambah entri di "Log Perubahan" dan "Temuan Di Luar Scope".
3. Kalau ada agent yang butuh mengubah keputusan non-negotiable di tengah eksekusi, itu WAJIB dilempar balik ke LEAD/orkestrator dulu - bukan diubah langsung oleh agent yang sedang eksekusi.
4. Status `disetujui-orkestrator` hanya diisi setelah pengguna menyetujui brief. Coder tidak boleh mulai sebelum status itu.
