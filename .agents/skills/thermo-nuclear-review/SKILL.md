---
name: thermo-nuclear-review
description: Mode audit paling ketat untuk REVIEWER. Dipakai khusus di fermata besar - sebelum merge, sebelum rilis, atau saat orkestrator eksplisit minta audit terdalam. Bukan mode default harian.
disable-model-invocation: true
---

# Thermo Nuclear Review

Mode ini terinspirasi dari pendekatan *thermo-nuclear review* yang dipakai di ekosistem Cursor (plugin Thermos) - audit branch/diff yang sangat ketat terhadap bug, breaking change, dan celah keamanan. Versi ini disesuaikan untuk peran REVIEWER dalam orkestrasi LEAD/CODER/CODER PRO/REVIEWER.

## Kapan Dipakai

Hanya di fermata besar: sebelum merge ke branch utama, sebelum rilis, atau saat orkestrator eksplisit minta "audit terdalam". Jangan dipakai sebagai mode default untuk perubahan kecil sehari-hari - kalau tiap review selalu level ini, REVIEWER jadi *bottleneck* dan orkestrasi kehilangan tempo.

## Cakupan

Audit HANYA kode yang ditambah atau diubah di diff task ini. Jangan melaporkan masalah di kode lama yang tidak disentuh - itu di luar tanggung jawab task yang sedang direview.

## Area yang Wajib Ditelusuri Sampai Tuntas

1. **Efek samping lintas modul.** Perubahan kecil di satu tempat sering punya interaksi halus yang merusak fungsionalitas di tempat lain. Telusuri jalur pemanggilan sampai tuntas, jangan berhenti di permukaan.
2. **Dampak terhadap developer experience.** Perubahan cara baca secret, penamaan environment variable, pemetaan port/jaringan, atau penambahan langkah setup yang wajib dijalankan sebelum kode bisa jalan lagi - semua ini harus ditandai eksplisit karena diam-diam merusak alur kerja tim.
3. **Kebocoran feature gate.** Kalau ada fitur yang sengaja disembunyikan di balik flag atau pengecekan internal, pastikan perubahan ini tidak membuatnya bocor ke jalur yang seharusnya tidak bisa mengaksesnya. Kebocoran semacam ini sering halus dan mudah terlewat.

## Perubahan yang Memang Disengaja

Kalau temuan berisiko tinggi ternyata memang tujuan dari brief (LEAD sudah eksplisit minta menghapus fitur, mematikan safeguard, dsb) dan cakupannya terbatas sesuai brief, jangan laporkan itu sebagai masalah - itu bukan nada fals, memang begitu notasinya. Tapi kalau ada indikasi orkestrator mungkin tidak sadar konsekuensi penuhnya, atau perubahan terasa jauh lebih luas dari yang diminta, tetap laporkan.

## Disiplin Pelaporan

Jangan melaporkan temuan sebagai prioritas tinggi kecuali sudah ditelusuri tuntas dan benar-benar yakin. Review yang terlalu sering salah menilai prioritas membuat orkestrator berhenti percaya dan mengabaikan hasil review di masa depan - itu lebih buruk daripada tidak mengaudit sama sekali.

Prinsip inti mode ini: menyeluruh, teliti, hati-hati, dan tidak ada yang boleh lolos - tapi tetap proporsional, bukan paranoid tanpa dasar.
