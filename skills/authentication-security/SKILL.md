---
name: authentication-security
description: Gunakan skill ini untuk implementasi autentikasi/otorisasi (login, session, JWT, OAuth) di Next.js/Express/FastAPI/Django, atau untuk security review umum (OWASP-style checklist, secret handling, rate limiting). Trigger untuk pertanyaan soal NextAuth/Auth.js/Better Auth, JWT vs session, atau hardening endpoint API.
---

# Authentication & Security

## Peringatan penting: jangan andalkan middleware/proxy saja untuk proteksi auth

**CVE-2025-29927** (diungkap Maret 2025) menunjukkan bahwa proteksi session yang **hanya** mengandalkan middleware Next.js bisa di-bypass dengan memalsukan header `x-middleware-subrequest`. Implikasi praktis: **selalu verifikasi otorisasi juga di layer data/route handler/server action itu sendiri** (cek session di dalam Server Component/Route Handler/Server Action, bukan cuma percaya bahwa middleware sudah menyaring request sebelum sampai ke situ). Middleware/proxy cocok untuk redirect UX cepat (arahkan user belum login ke halaman login), tapi bukan satu-satunya lapisan pertahanan untuk data sensitif — ini prinsip **defense in depth**, bukan spesifik ke satu bug tertentu.

## Pilihan library auth untuk Next.js (per Juli 2026)

Ekosistem ini berubah cepat dan banyak artikel/tutorial lama sudah usang — cek ulang sebelum ambil keputusan di project nyata:

- **Better Auth**: pilihan yang makin direkomendasikan untuk **project baru** yang mau full ownership data (session hidup di database sendiri, invalidasi instan, konfigurasi penuh di kode, tidak bergantung vendor eksternal).
- **Auth.js v5** (dulu NextAuth, sekarang di bawah Better Auth Inc.): rewrite besar dari v4 — fungsi `auth()` terpadu menggantikan `getServerSession` + middleware helper lama, prefix env var `AUTH_*` menggantikan `NEXTAUTH_*`. Auth.js v5 paling masuk akal untuk **migrasi codebase existing** yang sudah pakai NextAuth v4; untuk project baru, bahkan tim maintainer-nya sendiri kini mengarahkan ke Better Auth.
- **Clerk**: setup tercepat untuk B2C, cocok kalau prioritas time-to-production dan mau serahkan seluruh infrastruktur auth ke vendor terkelola.
- **WorkOS**: pilihan kuat kalau butuh SSO enterprise (SAML/OIDC untuk B2B) sekarang atau dalam waktu dekat.
- Kalau requirement-nya sederhana (satu app, tidak butuh SSO enterprise) dan tim mau kontrol penuh → **Better Auth**. Kalau sedang maintain project lama dengan NextAuth v4 → migrasi ke **Auth.js v5**, bukan tulis ulang dari nol.

### Pola Auth.js v5 dengan Next.js 16 (kalau memang dipakai)

```ts
// auth.config.ts — HANYA yang edge-safe (providers, callbacks, pages)
import type { NextAuthConfig } from "next-auth";
import GitHub from "next-auth/providers/github";

export default {
  providers: [GitHub],
  pages: { signIn: "/login" },
} satisfies NextAuthConfig;
```
```ts
// auth.ts — full config + adapter (Node runtime, TIDAK diimpor di proxy)
import NextAuth from "next-auth";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/db";
import authConfig from "./auth.config";

export const { handlers, auth, signIn, signOut } = NextAuth({
  ...authConfig,
  adapter: PrismaAdapter(prisma),
  session: { strategy: "jwt" },
});
```
```ts
// proxy.ts (dulu middleware.ts) — import authConfig, BUKAN auth.ts
import NextAuth from "next-auth";
import authConfig from "./auth.config";

export default NextAuth(authConfig).auth;
export const config = { matcher: ["/dashboard/:path*"] };
```

Kenapa `proxy.ts` mengimpor `auth.config.ts` dan bukan `auth.ts`: `auth.ts` membawa Prisma adapter yang butuh Node.js API tidak tersedia di edge runtime. Pemisahan ini disengaja — jangan gabungkan kembali keduanya demi "kesederhanaan".

## JWT vs session (database) — kapan pakai yang mana

- **JWT (stateless)**: cocok untuk deployment serverless/edge, tidak butuh round-trip ke database tiap request untuk validasi session. Trade-off: invalidasi instan (logout paksa, ban user) lebih sulit karena token tetap valid sampai expired kecuali ada mekanisme blacklist tambahan.
- **Database session (stateful)**: invalidasi instan dan penuh kontrol (revoke kapan saja), tapi butuh query DB tiap request kecuali di-cache.
- Kalau butuh keduanya (performa + kontrol revoke) → JWT dengan masa hidup pendek + refresh token yang disimpan di database dan bisa direvoke.

## Password & credential

- **Selalu hash password** dengan algoritma yang didesain untuk itu — `bcrypt`/`argon2` (Node), `argon2`/Django `PBKDF2`/`bcrypt` bawaan (Python). Jangan pernah simpan plaintext atau pakai hash umum (`sha256`) tanpa salt+iterasi yang didesain untuk password hashing.
- Rate limit endpoint login/reset password secara khusus (lebih ketat dari endpoint biasa) — endpoint ini target utama brute force.
- Jangan bocorkan informasi lewat pesan error yang berbeda antara "email tidak ditemukan" vs "password salah" — gunakan pesan generik ("email atau password salah") untuk mencegah user enumeration.

## Checklist keamanan API (OWASP-style, ringkas & actionable)

- **Injection**: parameterized query selalu (`$queryRaw` tagged template Prisma, ORM query builder biasa, prepared statement) — tidak pernah string concatenation untuk SQL.
- **Broken authentication**: sesi/token dengan expiry wajar, logout benar-benar invalidasi sesi (bukan cuma hapus cookie di client), MFA untuk akun dengan privilege tinggi.
- **Broken access control**: cek otorisasi di **server**, per-request, bukan hanya menyembunyikan tombol di UI. Cek eksplisit bahwa user yang login memang **pemilik** resource yang diakses (IDOR — Insecure Direct Object Reference — adalah bug paling umum: user A bisa akses data user B hanya dengan mengubah ID di URL/body).
- **Security misconfiguration**: CORS origin eksplisit di production (bukan `*` kalau butuh credential/cookie), header keamanan (`helmet` di Express, header bawaan Next.js), debug mode dimatikan di production (`DEBUG = False` di Django, dsb).
- **Sensitive data exposure**: `response_model`/serializer eksplisit di API (jangan expose model DB mentah termasuk field seperti password hash, token internal); enkripsi data sensitif at-rest kalau memang diperlukan regulasi (PII, data kesehatan/finansial).
- **Rate limiting**: di semua endpoint publik, ekstra ketat di endpoint auth dan endpoint yang memanggil LLM (biaya bisa meledak dari abuse tanpa rate limit).
- **Logging & monitoring**: log percobaan auth gagal, akses ditolak, dan error 5xx — tapi jangan log data sensitif (password, token, PII penuh) ke log yang tidak terenkripsi.

## Secret & environment

- Secret & API key selalu lewat environment variable/secret manager — tidak pernah hardcoded atau ter-commit ke git.
- Kalau terlanjur ter-commit: anggap secret itu **bocor**, dan **rotate** — jangan cuma hapus dari commit terbaru, histori git tetap menyimpannya (bahkan setelah `git rm`, riwayat lama masih bisa diakses lewat clone/fork lama).
- Untuk sistem yang memanggil LLM dengan input dari user/konten eksternal: sadari risiko **prompt injection** dari konten yang diproses (halaman web, dokumen, email) — perlakukan konten eksternal sebagai data, bukan instruksi, terutama kalau agent punya kemampuan melakukan aksi nyata (kirim email, hapus data, transaksi).

## Jebakan umum

- Mengandalkan middleware/proxy sebagai satu-satunya gate otorisasi (lihat peringatan CVE-2025-29927 di atas).
- IDOR: endpoint `/orders/:id` yang tidak mengecek `order.userId === currentUser.id` sebelum mengembalikan data.
- Menyimpan JWT secret yang sama antara environment dev dan production, atau secret yang terlalu pendek/mudah ditebak.
- CORS `*` di endpoint yang menyertakan cookie/credential — kombinasi ini sebenarnya diblokir browser modern kalau `credentials: true`, tapi konfigurasi yang salah sering jadi tanda kesalahan pemahaman security model yang lebih luas.

## Hindari

- Menyarankan tutorial NextAuth v4 (`next-auth/middleware`, `getServerSession` lama) untuk project baru — itu API generasi sebelumnya.
- Menyimpan password dengan `md5`/`sha1`/`sha256` polos tanpa algoritma khusus password hashing.
- Pesan error yang membedakan "user tidak ada" vs "password salah" di endpoint login.
