---
name: postgresql
description: Gunakan skill ini untuk desain schema PostgreSQL, penulisan query, indexing, migration, tuning performa, atau troubleshooting query lambat/lock/koneksi database.
---

# 🐘 *PostgreSQL*

## 📅 Versi Acuan (diverifikasi dari endoflife.date, Desember 2026)

-   Major yang didukung: **19** (19.0, rilis terbaru), **18** (18.7), **17** (17.12). Proyek baru memakai 18 atau 19 sesuai dukungan penyedia terkelola; samakan major di dev, CI, dan production.
-   `uuidv7()` tersedia native sejak PostgreSQL 18.

## 📁 Struktur Folder

Migrasi dikelola oleh tool milik stack, bukan file SQL lepas:
-   Django `<app>/migrations/`, Laravel `database/migrations/`, Prisma `prisma/migrations/`, Alembic `migrations/versions/`, Go `migrations/` (goose/golang-migrate), SQLx `migrations/`.
-   SQL yang ditulis tangan (sqlc, laporan) di `db/queries/`, satu file per domain.

## ✍️ Konvensi Penulisan Kode

-   Identifier `snake_case` huruf kecil tanpa tanda kutip; nama tabel mengikuti konvensi ORM stack (Laravel/Prisma `@@map` plural, Django `<app>_<model>`). Konsisten dalam satu database.
-   Kolom waktu `created_at`, `updated_at` bertipe `timestamptz`; foreign key `<tabel_singular>_id`.
-   Nama index/constraint eksplisit: `idx_<tabel>_<kolom>`, `uq_<tabel>_<kolom>`, `fk_<tabel>_<ref>`.
-   Keyword SQL huruf besar (`SELECT`, `WHERE`) di SQL yang ditulis tangan.

## 🏛️ Prinsip Desain Skema (*Schema Design*)

1.  **Penggunaan Primary Key:** Gunakan tipe data `bigint` dengan penanda `GENERATED ALWAYS AS IDENTITY` untuk kunci utama (*primary key*) otomatis. Hindari penggunaan tipe data `serial` gaya lama kecuali untuk memelihara skema lama (*legacy schema*).
2.  **Kunci Publik Bertipe UUID:** Gunakan format `UUIDv7` untuk kunci utama (*primary key*) yang bersifat publik. Karakteristik `UUIDv7` yang urut waktu (*time-ordered*) membuatnya ramah indeks (*index-friendly*) dibanding versi `UUIDv4` acak.
3.  **Deklarasi Constraint Database:** Selalu deklarasikan batasan data di tingkat basis data secara ketat (seperti `NOT NULL`, `CHECK`, `FOREIGN KEY`, dan `UNIQUE`). Jangan hanya mengandalkan validasi di tingkat aplikasi (*application layer*) karena proses migrasi manual atau skrip eksternal dapat dengan mudah menembus validasi tersebut.
4.  **Tipe Data Waktu:** Gunakan tipe data `timestamptz` untuk menyimpan data waktu. Hindari tipe data `timestamp` tanpa zona waktu (*timezone*) karena memicu bug klasik perbedaan waktu antar wilayah.
5.  **Proses Normalisasi:** Terapkan normalisasi data hingga bentuk normal ketiga (*3NF*) secara bawaan. Proses denormalisasi hanya boleh dilakukan setelah ada bukti kuat penurunan performa dari hasil pengujian nyata.

---

## 📊 Strategi Pengindeksan (*Indexing Strategy*)

1.  **Kolom Target Indeks:** Buat indeks pada kolom yang sering dipanggil di dalam klausul `WHERE`, `JOIN`, dan `ORDER BY`. Batasi pembuatan indeks berlebih karena akan memperlambat operasi penulisan data (`INSERT` / `UPDATE`).
2.  **Composite Index:** Gunakan indeks komposit (*composite index*) dengan urutan kolom yang selaras dengan pola pencarian kueri (letakkan kolom penyaringan presisi atau *equality* di depan, diikuti kolom jangkauan atau *range/sort*).
3.  **Indeks Parsial (*Partial Index*):** Untuk kolom yang sering disaring dengan kondisi tetap (seperti `WHERE deleted_at IS NULL`), gunakan indeks parsial untuk menghemat konsumsi memori server.
4.  **Pencarian Teks:** Gunakan indeks `GIN` yang dikombinasikan dengan ekstensi `pg_trgm` atau `tsvector` untuk pencarian teks skala besar. Hindari penggunaan operator `LIKE '%kata%'` pada kolom teks besar karena memicu pemindaian tabel menyeluruh (*full table scan*).
5.  **Pembersihan Indeks Usang:** Lakukan peninjauan indeks yang tidak pernah digunakan secara berkala melalui tabel sistem `pg_stat_user_indexes` untuk meminimalkan beban tulis basis data.

---

## 🚀 Migrasi Basis Data yang Aman (*Safe Database Migrations*)

1.  **Migrasi Reversible:** Pastikan setiap file migrasi dapat dibatalkan kembali (*reversible*) dengan menyediakan fungsi `down` atau `rollback` yang valid.
2.  **Penambahan Kolom NOT NULL:** Untuk menyematkan kolom baru `NOT NULL` pada tabel yang sudah memiliki jutaan data, buatlah kolom tersebut sebagai *nullable* terlebih dahulu dengan nilai bawaan (*default*), lakukan pengisian data bertahap (*data backfill*), lalu ubah kolom menjadi `NOT NULL`. Langkah ini mencegah penguncian tabel (*table lock*) yang lama.
3.  **Modifikasi Tipe Data Kolom:** Hindari memicu perintah `ALTER COLUMN TYPE` secara langsung pada jam sibuk karena perintah ini membutuhkan penulisan ulang seluruh tabel (*full table rewrite*) yang akan mengunci aktivitas baca-tulis pengguna.
4.  **Peninjauan Migrasi Otomatis:** Selalu periksa ulang skrip migrasi yang dihasilkan otomatis oleh ORM (seperti *Prisma Migrate* atau *Django Migrations*) sebelum diaplikasikan ke server produksi guna menghindari salah tafsir perintah hapus (*drop*) kolom.

---

## 📈 Kueri & Optimalisasi Performa (*Query Optimization*)

1.  **Investigasi Bottleneck:** Jalankan perintah `EXPLAIN (ANALYZE, BUFFERS)` untuk menganalisis kueri yang lambat sebelum mengambil keputusan penambahan indeks. Periksa apakah pelambatan disebabkan oleh pemindaian sekuensial (*seq scan*), antrean kunci (*lock wait*), atau penggabungan data yang salah (*nested loop*).
2.  **Hindari SELECT \*:** Ambil kolom yang benar-benar dibutuhkan secara eksplisit untuk menghemat penggunaan memori jaringan, terutama pada kolom bertipe data teks panjang atau `jsonb`.
3.  **Pagination Skala Besar:** Gunakan teknik *keyset pagination* (seperti `WHERE id > :last_id ORDER BY id LIMIT n`) untuk membagi halaman data berukuran besar. Hindari penggunaan parameter `OFFSET` besar karena memaksa sistem memindai data secara linear dari baris pertama.
4.  **Pembatasan Sambungan (*Connection Pooling*):** Gunakan perkakas *connection pooler* terpusat seperti *PgBouncer* atau *RDS Proxy* apabila aplikasi berjalan di atas arsitektur *serverless* dengan jumlah instansi kontainer yang dinamis.

---

## 🛠️ Tipe Data Lanjutan & Ekstensi (*Advanced Data Types*)

1.  **Penggunaan jsonb:** Gunakan tipe data `jsonb` (bukan `json` biasa) untuk menyimpan data semi-terstruktur. Format `jsonb` disimpan dalam bentuk biner yang mendukung indeks `GIN` untuk kueri cepat. Jangan jadikan `jsonb` alasan untuk menghindari normalisasi data relasional yang stabil.
2.  **Kolom Array:** Batasi penggunaan kolom bertipe *array* (`text[]` atau `int[]`) hanya untuk kasus sederhana seperti penyimpanan label (*tags*). Gunakan tabel relasi persimpangan (*junction table*) apabila elemen di dalamnya membutuhkan integritas referensial atau kueri penggabungan (*join*).
3.  **Penerapan Ekstensi:** Aktifkan ekstensi database seperti `pgvector` untuk pencarian kemiripan vektor (*vector similarity search* dalam RAG), `pg_trgm` untuk pencarian teks kabur (*fuzzy search*), dan `pgcrypto` untuk kriptografi tingkat basis data secara terprogram melalui skrip migrasi.

---

## ❌ Hal yang Harus Dihindari dalam PostgreSQL

*   **Penyimpanan Waktu Tanpa Timezone:** Menggunakan tipe data `timestamp` tanpa zona waktu untuk data transaksi keuangan atau catatan audit.
*   **Indeks Prematur Tanpa Pola Kueri:** Membuat indeks di semua kolom secara acak dengan asumsi akan mempercepat seluruh aplikasi.
*   **Penggunaan Offset Pagination pada Dataset Besar:** Menggunakan `OFFSET` untuk membagi halaman data di atas puluhan ribu baris tanpa memikirkan degradasi performa server.
*   **Transaksi Terbuka Terlalu Lama:** Membiarkan transaksi berjalan lama (*long-running transaction*) yang dapat menahan kunci tabel (*lock*) dan memblokir proses pembersihan basis data (*autovacuum*).

## 🔐 Keamanan

-   Query selalu terparameter; tidak ada SQL yang disusun dari string input.
-   User aplikasi dengan hak minimal (tanpa superuser); migrasi memakai user terpisah bila memungkinkan.
-   Koneksi TLS (`sslmode=require` atau lebih ketat) untuk database terkelola.
-   Row Level Security bila data multi-tenant diakses langsung dari klien (mis. Supabase).
-   Backup + point-in-time restore aktif dan pernah diuji restore (skill `infrastructure`).

## 🧪 Testing

-   Test memakai PostgreSQL sungguhan dengan major version yang sama, bukan SQLite.
-   Migrasi diuji di CI pada database kosong; migrasi berisiko diuji pada salinan data yang representatif.
-   Query lambat diperiksa dengan `EXPLAIN (ANALYZE, BUFFERS)` sebelum dan sesudah menambah index.

## ✅ Verifikasi

-   Migrasi berjalan bersih dari nol dan status migrasi sinkron (perintah `migrate status` milik tool stack).
-   Tidak ada sequential scan tak terduga pada query utama (`EXPLAIN`).
-   `CREATE INDEX CONCURRENTLY` dipakai untuk tabel besar di production.
