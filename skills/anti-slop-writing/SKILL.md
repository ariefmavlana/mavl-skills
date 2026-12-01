---
name: anti-slop-writing
description: Gunakan skill ini saat menulis atau menyunting teks yang dibaca manusia — README, dokumentasi, deskripsi PR, pesan commit, changelog, issue, email, laporan, copy produk, maupun jawaban chat — agar tidak terdengar seperti "AI slop" (kata klise, pola "bukan X tapi Y", triad paksa, bold dan emoji berlebihan, basa-basi chatbot), dalam Bahasa Indonesia maupun Inggris.
---

# ✒️ *Anti-Slop Writing*

Tulisan AI slop muncul karena model memilih kata dan struktur yang paling mungkin untuk pembaca seluas mungkin. Hasilnya datar, penuh hiasan, dan terdengar sama di mana pun. Prinsip utama: **nyatakan, jangan memanggungkan.** Tulis untuk pembaca tertentu, dengan fakta tertentu, sependek yang masih lengkap.

## 🚫 Pola yang Dihindari

**Memanggungkan, bukan menyatakan**
-   "Bukan sekadar X, melainkan Y" / "It's not X, it's Y", termasuk menolak opsi yang tidak pernah disebut siapa pun.
-   Pembuka panggung: "Mari kita selami…", "Jujur saja?", "Let's dive in", "Here's the thing".
-   Penutup satu baris yang dramatis atau aforisme ("Dan itulah kekuatan sesungguhnya.").

**Ritme mekanis**
-   Triad paksa (selalu tiga kata sifat atau tiga poin).
-   Awal kalimat berulang; em dash (—) sebagai penghubung segala hal; tumpukan kualifikasi ("sangat amat penting secara signifikan").

**Inflasi**
-   Kata klise: *delve, leverage, seamless, robust, testament, landscape, tapestry, elevate, unlock, crucial, pivotal*; padanan Indonesia: *menyelami, memanfaatkan kekuatan, mulus, krusial, lanskap, merevolusi, membuka potensi*.
-   Membesar-besarkan signifikansi ("menandai era baru", "game-changer"), bahasa penjualan, otoritas tanpa nama ("para ahli sepakat").
-   Menghindari kata kerja sederhana: "berfungsi sebagai" / "serves as" alih-alih "adalah" / "is".
-   Frasa *-ing* dangkal di ujung kalimat ("…, menunjukkan komitmen terhadap kualitas").

**Format berlebihan**
-   Bold untuk hiasan, label bold di setiap bullet, emoji atau panah di heading, *Title Case* Inggris di heading, garis horizontal di mana-mana.
-   Bullet untuk hal yang lebih jelas sebagai satu kalimat; heading untuk teks tiga paragraf.

**Sisa chatbot**
-   "Pertanyaan bagus!", "Semoga membantu!", "Tentu! Berikut…", "Great question!", "I hope this helps".
-   Disclaimer batas pengetahuan yang tidak relevan; kalimat pertama yang mengulang heading; menjelaskan dokumen ("Dokumen ini akan membahas…") alih-alih langsung membahas isinya.
-   Placeholder tertinggal: `[Nama]`, `example.com`, tanggal dummy.

**Pembaca yang salah**
-   Menjelaskan ulang hal yang pembaca sudah tahu; merangkum apa yang baru saja dikatakan.

## ✍️ Cara Menulis

1.  **Tentukan pembaca dan satu tujuan** sebelum menulis: apa yang harus mereka ketahui atau lakukan setelah membaca.
2.  **Hasil dulu.** Kalimat pertama berisi jawaban, keputusan, atau perubahan terpenting.
3.  **Konkret:** angka, nama file, perintah, versi, tanggal, contoh nyata. Ganti setiap kata sifat yang kabur dengan fakta yang membuktikannya, atau hapus.
4.  **Kalimat aktif, kata kerja sederhana.** "Script ini menghapus cache", bukan "Script ini berfungsi sebagai solusi untuk penghapusan cache".
5.  **Struktur mengikuti isi:** daftar hanya untuk item paralel atau langkah berurutan; tabel untuk perbandingan; prosa untuk penalaran.
6.  **Pertahankan suara penulis.** Saat menyunting tulisan orang lain, jaga opini, istilah, dan gaya khasnya; hapus pola slop saja. Teks informal dibiarkan kecuali beberapa pola muncul bersamaan.
7.  Tulisan teknis dan dokumentasi formal juga mengikuti skill `documentations`.

**Pengecualian:** kutipan, nama diri, kode, path, URL, dan pesan error dibiarkan apa adanya.

## 🧪 Prosedur Menyunting

1.  Tandai pola slop di draf.
2.  Tulis ulang bagian yang ditandai.
3.  Pastikan tidak ada fakta, angka, atau nuansa yang hilang.
4.  Potong 10–30% kata tanpa mengurangi isi.

## ✅ Verifikasi

-   [ ] Kalimat pertama memuat inti; tidak ada pembuka atau penutup basa-basi.
-   [ ] Tidak ada kata klise dari daftar di atas, emoji dekoratif, atau bold hiasan.
-   [ ] Setiap klaim punya fakta konkret atau dihapus.
-   [ ] Bisa dibacakan keras tanpa terdengar seperti iklan atau chatbot.

Sumber yang disintesis: [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup) dan [blader/humanizer](https://github.com/blader/humanizer).
