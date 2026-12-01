---
name: review-gate
description: Gerbang kualitas setelah menyelesaikan perubahan kode dan sebelum melapor "selesai", atau saat pengguna mengetik /review-gate. Menjalankan test-runner, reviewer, dan (bila relevan) security-auditor secara paralel, memverifikasi temuannya, lalu memberi satu vonis singkat untuk diputuskan pengguna.
---

# Review Gate

Tujuan: pengguna (validator) menerima bukti, bukan klaim, dalam satu laporan singkat.

## Langkah

1. **Tentukan scope.** Jalankan `git status` dan `git diff --stat`. Kalau tidak ada perubahan, katakan itu dan berhenti.
2. **Delegasikan paralel** dalam satu pesan:
   - `test-runner`: lint, typecheck, dan test yang relevan dengan perubahan.
   - `reviewer`: audit diff (fidelity terhadap brief di `docs/shared-score/` bila ada, correctness, taste).
   - `security-auditor`: hanya bila diff menyentuh auth, permission, input pengguna, upload, pembayaran, secret/konfigurasi, CORS/CSRF, raw SQL, atau dependency. Kalau dilewati, sebutkan alasannya.
3. **Verifikasi sebelum diteruskan.** Untuk setiap temuan high/critical, buka kode yang dirujuk dan pastikan temuannya nyata. Buang temuan yang tidak terbukti dan sebutkan bahwa temuan itu dibuang.
4. **Laporkan ke pengguna** (maksimal ~20 baris):
   - Vonis: `SIAP` / `PERLU PERBAIKAN` / `TIDAK BISA DIVERIFIKASI` (beserta alasan).
   - Pemeriksaan: setiap perintah dengan PASS/FAIL.
   - Temuan terkonfirmasi, paling parah dulu: `file:baris - masalah - perbaikan`.
   - Apa yang tidak diperiksa.
5. **Jangan memperbaiki apa pun di skill ini.** Akhiri dengan bertanya temuan mana yang perlu diperbaiki.

Untuk audit menjelang merge atau rilis besar, minta `reviewer` memakai mode `thermo-nuclear-review`.
