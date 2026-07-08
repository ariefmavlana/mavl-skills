---
name: postgresql
description: Gunakan skill ini untuk desain schema PostgreSQL, penulisan query, indexing, migration, tuning performa, atau troubleshooting query lambat/lock/koneksi database.
---

# PostgreSQL

## Prinsip desain schema

- Gunakan `bigint`/`identity` (`GENERATED ALWAYS AS IDENTITY`) untuk primary key auto-increment, bukan `serial` gaya lama, kecuali maintain schema legacy.
- Pertimbangkan `uuid` (idealnya UUIDv7 kalau library/driver mendukung, karena time-ordered sehingga index-friendly) untuk primary key publik yang tidak boleh menebak urutan/jumlah data — tapi sadari trade-off: index lebih besar dan lebih acak dibanding bigint sequential kalau bukan versi time-ordered.
- Selalu definisikan constraint di level database (`NOT NULL`, `CHECK`, `FOREIGN KEY`, `UNIQUE`) — jangan hanya andalkan validasi di application layer (Prisma/Django/Pydantic). Application layer bisa dilewati lewat migration manual/skrip lain.
- Gunakan `timestamptz`, bukan `timestamp` tanpa timezone, untuk semua kolom waktu — ini sumber bug klasik lintas timezone.
- Normalisasi dulu sampai 3NF sebagai default; denormalisasi hanya setelah ada bukti nyata masalah performa (bukan preemptive optimization).

## Indexing

- Index kolom yang sering dipakai di `WHERE`, `JOIN`, `ORDER BY` — tapi jangan index semua kolom; setiap index menambah overhead di `INSERT`/`UPDATE`.
- Gunakan **composite index** yang urutan kolomnya mengikuti pola query paling sering (kolom equality dulu, baru range/sort).
- Untuk kolom yang sering di-filter dengan kondisi parsial (mis. `WHERE deleted_at IS NULL`), pertimbangkan **partial index**.
- Untuk pencarian teks, `GIN` index dengan `pg_trgm` (partial match) atau `tsvector` (full-text search) — jangan `LIKE '%kata%'` di kolom besar tanpa index yang sesuai, itu selalu full table scan.
- Cek index yang tidak terpakai secara berkala lewat `pg_stat_user_indexes` — index yang tidak pernah dipakai hanya membebani write performance.

## Migration

- Migration harus **reversible** (ada `down`/`rollback`) kecuali memang destructive by design (dan itu harus didokumentasikan eksplisit).
- Untuk menambah kolom `NOT NULL` di tabel besar yang sudah ada data: tambahkan dulu sebagai nullable + default, backfill data, baru set `NOT NULL` — migrasi langsung `NOT NULL` di tabel besar bisa mengunci tabel lama.
- Hindari mengubah tipe kolom besar secara langsung di jam sibuk — `ALTER COLUMN TYPE` sering butuh full table rewrite yang mengunci tabel.
- Selalu review migration yang di-generate otomatis (Prisma Migrate, Django migrations, Alembic) sebelum apply ke production — auto-generate kadang salah interpretasi rename vs drop+create.

## Query & performa

- Gunakan `EXPLAIN (ANALYZE, BUFFERS)` untuk query yang lambat sebelum menebak solusinya — jangan tambah index tanpa tahu bottleneck sebenarnya (seq scan? lock wait? nested loop yang salah?).
- Hindari `SELECT *` di kode aplikasi — ambil kolom yang memang dipakai, terutama di tabel dengan kolom besar (JSON, text panjang).
- Untuk pagination data besar, gunakan **keyset pagination** (`WHERE id > :last_id ORDER BY id LIMIT n`), bukan `OFFSET` besar yang linear scan dari awal.
- Batasi koneksi lewat connection pooler (**PgBouncer**, atau pooling bawaan platform managed) kalau aplikasi punya banyak instance/serverless — Postgres punya limit koneksi native yang gampang habis dari banyak worker/serverless function.

## Tipe data lanjutan

- **`jsonb`** (bukan `json` biasa) untuk data semi-terstruktur yang perlu di-query — `jsonb` disimpan dalam bentuk binary yang bisa di-index (`GIN`) dan query-nya jauh lebih cepat daripada `json` teks biasa. Jangan jadikan `jsonb` alasan untuk melewati normalisasi — kalau field-nya sering di-query/di-filter secara individual dan strukturnya stabil, itu lebih baik jadi kolom relasional biasa.
- **Array column** (`text[]`, `int[]`) valid untuk kasus sederhana (tags, dsb), tapi begitu butuh query relasional (join, unique per elemen) → pindah ke tabel junction biasa.
- **Extension** yang umum dipakai: `pgvector` (similarity search untuk embedding — penting kalau kamu juga kerja di RAG/AI engineering), `pg_trgm` (fuzzy text search), `pgcrypto` (generate UUID/hash di level DB). Aktifkan lewat migration (`CREATE EXTENSION IF NOT EXISTS vector;`), jangan asumsikan sudah terpasang di semua environment.

## Backup & reliability

- **`pg_dump`** untuk backup logical (portable antar versi minor, restore lebih lambat untuk database besar); **`pg_basebackup`**/WAL archiving untuk physical backup + point-in-time recovery — pilih physical backup kalau butuh RPO/RTO ketat.
- Test proses **restore** secara berkala, bukan cuma backup — backup yang tidak pernah dicoba restore-nya bukan strategi backup yang bisa diandalkan.
- Untuk high availability, pertimbangkan **streaming replication** (primary + replica); replica juga bisa dipakai untuk read-heavy query supaya tidak membebani primary.

## Connection & pooling

- Aplikasi modern (serverless, banyak instance container) gampang menghabiskan connection limit Postgres (`max_connections` default sering 100). Gunakan **PgBouncer** (mode `transaction` untuk kebanyakan kasus web app) atau connection pooling bawaan platform managed (Supabase, Neon, RDS Proxy).
- Driver adapter Prisma/ORM lain punya pool size default sendiri — jangan biarkan tiap instance aplikasi membuka pool penuh secara independen kalau ada banyak instance; total koneksi bisa melebihi `max_connections` walau tiap instance terlihat wajar sendiri-sendiri.

## Jebakan umum

- N+1 query dari ORM (Prisma/Django/SQLAlchemy) yang tidak eager-load relasi — selalu cek query log saat pertama kali menulis endpoint dengan relasi.
- Menjalankan migration destruktif (`DROP COLUMN`, `TRUNCATE`) langsung di production tanpa backup/dry-run di staging dulu.
- Long-running transaction yang menahan lock dan memblokir migration/vacuum lain berjalan.
- Lupa `VACUUM`/autovacuum ter-tuning dengan baik di tabel dengan write/delete volume tinggi — bloat tabel bikin performa turun pelan-pelan tanpa gejala jelas di awal.
- Menyimpan data yang seharusnya relasional di `jsonb` "karena praktis", lalu kesulitan query/index-nya begitu butuh filter kompleks.
- Tiap instance aplikasi membuka connection pool penuh sendiri-sendiri tanpa pooler terpusat — total koneksi ke Postgres membengkak seiring aplikasi di-scale horizontal.

## Hindari

- Menyarankan `timestamp` tanpa timezone untuk kolom baru.
- Menyarankan index di semua kolom "untuk jaga-jaga" tanpa data pola query nyata.
- `OFFSET`-based pagination untuk dataset yang bisa tumbuh besar (>10rb baris) tanpa menyebutkan trade-off performanya.
