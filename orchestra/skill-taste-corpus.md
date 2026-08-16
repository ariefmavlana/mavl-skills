---
name: taste-corpus
description: Kumpulan contoh "kode yang terasa pas" vs "kode yang terasa salah walau fungsional benar", beserta alasannya. Dirujuk oleh CODER PRO dan REVIEWER untuk keputusan halus yang tidak tertulis eksplisit di brief. Tumbuh dari feedback orkestrator dari waktu ke waktu.
---

# Taste Corpus

File ini sengaja dimulai kosong sebagai kerangka. Isinya bukan aturan gaya
generik (itu urusan linter) - isinya kalibrasi rasa yang spesifik ke
orkestrator dan proyek ini, yang tidak bisa diturunkan dari spec tertulis.

Cara mengisi: setiap kali orkestrator menolak atau meralat hasil CODER PRO
dengan alasan "ini kerasa nggak pas" (bukan "ini salah secara fungsional"),
tambahkan satu entri baru di bawah dengan format berikut.

## Format Entri

```markdown
### <tanggal> - <konteks singkat>

**Ditolak / diralat:**
<cuplikan singkat atau deskripsi pendekatan yang ditolak>

**Kenapa dianggap tidak pas:**
<alasan dari orkestrator, dikutip sedekat mungkin dengan kata-katanya sendiri>

**Pendekatan yang dianggap benar:**
<cuplikan atau deskripsi pendekatan yang diterima>

**Prinsip umum yang bisa ditarik:**
<generalisasi singkat, kalau ada - kalau belum jelas polanya, tulis "belum jelas, catat dulu">
```

## Entri

_(kosong - mulai isi setelah sesi kerja pertama dengan feedback taste dari orkestrator)_
