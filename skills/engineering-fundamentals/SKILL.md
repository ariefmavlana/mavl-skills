---
name: engineering-fundamentals
description: Gunakan skill ini untuk hal-hal lintas-stack — git workflow & commit convention, PR template, checklist code review, incident/rollback checklist, dan checklist keamanan dasar. Trigger untuk task yang tidak spesifik ke satu framework, atau sebagai lapisan tambahan di atas skill spesifik-teknologi.
---

# Engineering Fundamentals

## Git workflow

- **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `perf:`, `ci:`, `build:` — memudahkan changelog otomatis (semantic-release, dsb) dan memahami histori tanpa buka diff.
  ```
  feat(auth): tambah login lewat Google OAuth
  fix(prisma): perbaiki connection pool exhaustion di serverless
  refactor(api): pisahkan business logic dari route handler
  ```
- **Branch naming**: `feature/`, `fix/`, `chore/` + deskripsi singkat kebab-case (`feature/user-auth-flow`).
- Commit kecil dan fokus satu perubahan logis — jangan campur refactor besar dengan fitur baru di commit yang sama, ini menyulitkan review dan revert.
- **Rebase vs merge**: rebase branch fitur ke `main` terbaru sebelum membuka PR (histori bersih, konflik diselesaikan lebih awal); **squash merge** saat PR di-merge ke `main` supaya histori linear dan mudah di-`bisect` kalau ada regresi. Jangan rebase branch yang sudah dibagikan/di-push ke orang lain tanpa koordinasi — itu mengubah histori dan bikin kolaborator lain konflik.
- **Semantic Versioning** (`MAJOR.MINOR.PATCH`) untuk package/library yang dipublikasikan: MAJOR untuk breaking change, MINOR untuk fitur baru yang backward-compatible, PATCH untuk bug fix.
- Jangan pernah commit `.env`, credential, private key — pastikan `.gitignore` sudah benar **sebelum** commit pertama sebuah project, bukan setelah.

## Template Pull Request

```markdown
## Ringkasan
<!-- Apa yang berubah dan kenapa -->

## Jenis perubahan
- [ ] Fitur baru
- [ ] Bug fix
- [ ] Breaking change
- [ ] Perubahan dokumentasi/tooling saja

## Cara test
<!-- Langkah untuk reviewer memverifikasi perubahan -->

## Checklist
- [ ] Test sudah ditambah/diperbarui dan lulus
- [ ] Tidak ada `console.log`/`print` debug tertinggal
- [ ] Migration (kalau ada) sudah direview dan reversible
- [ ] Tidak ada secret/credential ter-commit
```

## Code review checklist

Sebelum minta review, sebelum approve PR orang lain, atau sebelum AI menyerahkan hasil kerja — cek:

- Tidak ada `console.log`/`print`/debug statement tertinggal.
- Error ditangani eksplisit (tidak ada `catch (e) {}` kosong atau `except: pass` yang menelan error diam-diam).
- Tidak ada credential/secret hardcoded di mana pun, termasuk di test fixture.
- Nama variabel/fungsi jelas menggambarkan maksud, bukan `data`, `temp`, `x2` untuk hal yang penting.
- Perubahan schema database disertai migration yang reversible dan sudah dipikirkan dampaknya ke data existing (lihat `skills/postgresql/SKILL.md`).
- Tidak ada dead code atau kode yang di-comment-out "untuk jaga-jaga" — hapus, git history sudah menyimpan versi lama.
- Dependency baru benar-benar dibutuhkan — jangan tambah library besar untuk fungsi yang bisa ditulis dalam beberapa baris.
- Perubahan yang menyentuh endpoint publik: sudah dicek terhadap checklist keamanan (lihat `skills/authentication-security/SKILL.md`)?
- PR berukuran wajar untuk direview (idealnya di bawah ~400 baris diff) — PR raksasa lebih sering di-approve tanpa dibaca benar-benar daripada direview cermat.

## Incident & rollback checklist

Ketika production bermasalah:

1. **Stabilkan dulu, analisis belakangan** — kalau ada rollback yang jelas aman (deploy sebelumnya diketahui baik), lakukan itu dulu sebelum debugging mendalam di production.
2. Cek dashboard observability (error rate, latency, resource usage) sebelum menebak root cause — jangan mulai mengubah kode secara acak di production untuk "coba-coba".
3. Komunikasikan status ke stakeholder (tim/user) secepat mungkin, bahkan sebelum akar masalah ditemukan — "sedang investigasi, update dalam 15 menit" lebih baik daripada diam.
4. Setelah stabil, tulis **post-mortem blameless**: kronologi kejadian, dampak, akar masalah, dan tindakan pencegahan konkret — fokus pada perbaikan sistem/proses, bukan mencari siapa yang salah.
5. Migration/deploy database yang destruktif harus punya rencana rollback yang sudah dipikirkan **sebelum** dijalankan, bukan setelah masalah terjadi.

## Testing & tooling

Detail lengkap strategi testing dan tooling kualitas kode (Vitest, Playwright, pytest, Ruff, Biome/ESLint) ada di `skills/testing-quality/SKILL.md` — jangan duplikasi di sini, rujuk ke sana.

## Security checklist dasar

(Untuk detail lebih dalam soal auth Next.js, JWT vs session, dan checklist OWASP lengkap, lihat `skills/authentication-security/SKILL.md`.)

- Validasi & sanitasi semua input dari luar (form, query param, body request, bahkan header) — jangan percaya apa pun dari client.
- Parameterized query selalu, tidak pernah string concatenation untuk SQL.
- Autentikasi & otorisasi dicek di **server**, tidak pernah hanya disembunyikan di UI.
- Rate limiting di endpoint publik, terutama endpoint auth dan endpoint yang memanggil LLM.
- Secret & API key selalu lewat environment variable/secret manager — kalau terlanjur ter-commit, anggap bocor dan **rotate**, jangan cuma hapus dari commit terbaru.
- CORS dikonfigurasi eksplisit origin yang diizinkan di production.

## Hindari

- Commit message generik seperti "update" atau "fix bug" tanpa konteks.
- Menulis test yang hanya untuk mengejar angka coverage tanpa memverifikasi behavior nyata.
- Menyimpan checklist ini hanya di kepala — jadikan template PR/CI check supaya konsisten walau capek atau terburu-buru.
- Rollback tanpa rencana yang jelas untuk migration database yang sudah menyentuh data production.
