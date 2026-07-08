---
name: authentication-security
description: Gunakan skill ini untuk implementasi autentikasi/otorisasi (login, session, JWT, OAuth) di Next.js/Express/FastAPI/Django, atau untuk security review umum (OWASP-style checklist, secret handling, rate limiting). Trigger untuk pertanyaan soal NextAuth/Auth.js/Better Auth, JWT vs session, atau hardening endpoint API.
---

# 🔒 Authentication & Security

## 🚨 Peringatan Penting: Defense-in-Depth (Jangan Andalkan Middleware Saja!)

> [!CAUTION]
> **Kerentanan Bypass Middleware (CVE-2025-29927)**
> Proteksi session yang **hanya** mengandalkan middleware Next.js dapat di-bypass dengan memalsukan header `x-middleware-subrequest`. 
> 
> **Aturan Wajib:** Selalu verifikasi otorisasi di layer data/route handler/server action itu sendiri (cek session di dalam Server Component/Route Handler/Server Action). Middleware/proxy hanya untuk redirect UX cepat (navigasi), bukan pertahanan data sensitif satu-satunya.

```mermaid
graph TD
    Client([Client Request]) --> Proxy["Next.js Proxy / middleware.ts (UX Redirection)"]
    Proxy -->|Pass| RouteHandler["Route Handler / Server Action (Edge / Node)"]
    
    subgraph Data Layer Protection
        RouteHandler --> SessionCheck{"Session / Auth Verification?"}
        SessionCheck -->|No Session / Guest| Reject["401 Unauthorized / Access Denied"]
        SessionCheck -->|Valid Session| ResourceCheck{"Check Owner ID (IDOR Prevention)?"}
        ResourceCheck -->|Mismatch| Reject
        ResourceCheck -->|Match| Database[("Query Database / Resource")]
    end
```

---

## 🔑 Pilihan Library Auth untuk Next.js (Juli 2026)

*   **Better Auth:** Pilihan yang sangat direkomendasikan untuk **project baru** yang menginginkan kepemilikan data penuh (*self-hosted session*, invalidasi instan, konfigurasi terpadu di tingkat kode).
*   **Auth.js v5 (NextAuth):** Tulis ulang besar-besaran dari v4 (menggunakan fungsi `auth()` terpadu menggantikan `getServerSession`, prefix env `AUTH_*`). Cocok untuk **migrasi codebase existing**.
*   **Clerk:** Pilihan terbaik jika Anda mengutamakan *time-to-production* cepat dan ingin menyerahkan seluruh infrastruktur auth ke pihak ketiga terkelola.

### Pola Auth.js v5 dengan Next.js 16 (Edge-Safe Setup)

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

> [!NOTE]
> Pemisahan file `auth.config.ts` dan `auth.ts` sengaja dilakukan karena database adapter (mis. Prisma) membutuhkan Node.js runtime API yang tidak tersedia di edge-runtime/middleware.

---

## 📊 JWT (Stateless) vs Database Session (Stateful)

| Parameter | JWT (Stateless) | Database Session (Stateful) |
| :--- | :--- | :--- |
| **Penyimpanan** | Client-side (Cookie/Local Storage) | Server-side (Database/Redis) |
| **Performa** | Sangat cepat (tanpa round-trip DB) | Membutuhkan query DB setiap request |
| **Invalidasi Sesi**| Sulit (harus menunggu token kedaluwarsa) | Instan dan mudah (hapus record di DB/Redis) |
| **Usecase** | Deployment serverless / Edge | Dashboard admin, sistem finansial ketat |

> [!TIP]
> **Rekomendasi Hibrida:** Gunakan JWT dengan masa hidup pendek (*Access Token*) dikombinasikan dengan *Refresh Token* yang disimpan di database/Redis untuk kemudahan pencabutan sesi (*revoking sessions*).

---

## 🔒 Password & Kredensial Hashing

*   **Algoritma Kuat:** Gunakan algoritma khusus password hashing seperti `argon2` atau `bcrypt`. **Jangan pernah** menggunakan hash standar (`sha256`, `md5`) tanpa salt dan iterasi lambat.
*   **Rate Limiting Khusus:** Terapkan rate limit yang ketat di endpoint `/login` dan `/reset-password` untuk mencegah serangan *brute force*.
*   **Generic Error Messages:** Gunakan pesan error umum seperti *"Email atau password salah"* di endpoint login untuk mencegah *user enumeration* (menebak keberadaan email terdaftar).

---

## 📝 Checklist Keamanan API (OWASP Guidelines)

- [ ] **SQL Injection:** Selalu gunakan parameterized queries (Prisma `$queryRaw` tagged templates, Django ORM, prepared statements). Hindari string concatenation.
- [ ] **Insecure Direct Object Reference (IDOR):** Selalu cek kepemilikan resource di server. Pastikan `resource.userId === currentUser.id` sebelum memproses data.
- [ ] **Broken Access Control:** Lakukan pemeriksaan otorisasi di sisi server pada setiap request, bukan sekadar menyembunyikan tombol UI di sisi frontend.
- [ ] **Security Misconfiguration:** CORS origin harus diatur secara eksplisit di environment produksi (jangan gunakan `*` jika menyertakan cookies/credentials). Matikan mode debug (`DEBUG = False` di Django).
- [ ] **Sensitive Data Exposure:** Gunakan response models/serializers untuk menyaring output API. Jangan pernah mengembalikan mentah-mentah model database yang berisi hash password atau token internal.

---

## ❌ Hal yang Harus Dihindari

*   **Edge Adapters di Middleware:** Mengimpor file konfigurasi database di dalam middleware Next.js yang dapat merusak build pada Edge runtime.
*   **Plaintext Secrets:** Memasukkan secret keys ke dalam file Git. Jika secret terlanjur masuk commit history, segera lakukan rotasi secret key tersebut.
*   **NextAuth v4 Legacy Patterns:** Menyarankan penggunaan helper lawas seperti `getServerSession` untuk proyek Next.js 16 baru.
