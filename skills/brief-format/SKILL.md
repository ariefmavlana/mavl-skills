---
name: brief-format
description: Template baku yang dipakai LEAD untuk menulis brief sebelum eksekusi dimulai. Dipakai setiap kali LEAD membuat shared score baru.
---

# Format Brief LEAD

Brief bukan spesifikasi teknis penuh - itu tugas coder untuk menerjemahkan ke detail. Brief adalah partitur: cukup detail untuk mencegah salah baca niat, cukup longgar untuk tidak memaksa satu cara eksekusi.

## Pertanyaan yang Wajib Dijawab Brief

1. **Apa hasil akhirnya, dari sudut pandang orkestrator?** Bukan daftar task teknis, tapi outcome yang bisa diverifikasi orkestrator sendiri.
2. **Apa yang tidak boleh berubah?** Interface, kontrak API, kompatibilitas dengan modul lain.
3. **Apa yang boleh diputuskan bebas oleh coder?** Sebutkan eksplisit, jangan biarkan implisit - supaya CODER tidak ragu-ragu atau sebaliknya merasa berhak mengubah hal yang sebenarnya dikunci.
4. **Apa yang belum diketahui LEAD?** Sebutkan asumsi yang diambil untuk mengisi kekosongan requirement, supaya orkestrator bisa koreksi sebelum eksekusi jalan jauh.
5. **Referensi preseden.** Kalau ada bagian codebase lain yang polanya harus diikuti, sebutkan lokasinya eksplisit (hasil dari pembacaan kode), jangan biarkan coder menebak preseden mana yang relevan.

Brief yang tidak bisa menjawab lima pertanyaan ini dianggap belum siap untuk dikirim ke CODER, walau terasa "sudah cukup jelas" bagi LEAD sendiri.

6. **Cara verifikasi.** Perintah lint/typecheck/test atau langkah manual yang membuktikan hasil akhir tercapai. Brief tanpa cara verifikasi belum siap.

Setelah brief ditulis, tunjukkan ringkasannya ke pengguna dan tunggu persetujuan sebelum mendelegasikan ke coder.
