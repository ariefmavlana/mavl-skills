---
name: authentication-security
description: Gunakan skill ini untuk implementasi autentikasi/otorisasi (login, session, JWT, OAuth) di Next.js/Express/FastAPI/Django, atau untuk security review umum (OWASP-style checklist, secret handling, rate limiting). Trigger untuk pertanyaan soal NextAuth/Auth.js/Better Auth, JWT vs session, atau hardening endpoint API.
---

# 🔒 *Authentication* & *Security*

## 🚨 Peringatan Penting: *Defense-in-Depth* (Jangan Andalkan *Middleware* Saja!)

> [!CAUTION]
> **Kerentanan Bypass Middleware (CVE-2025-29927)**
> Proteksi sesi (*session*) yang **hanya** mengandalkan *middleware* pada *Next.js* dapat ditembus (*bypass*) dengan memalsukan header bernama `x-middleware-subrequest`.
> 
> **Aturan Wajib:** Selalu lakukan verifikasi otorisasi di dalam komponen penerima data, yaitu *data layer*, *route handler*, atau *server action* itu sendiri. *Middleware* atau *proxy* hanya berfungsi untuk pengalihan navigasi antarmuka (*user experience redirect*), bukan sebagai benteng perlindungan data sensitif utama.

```mermaid
graph TD
    Client([Client Request]) --> Proxy["Next.js Proxy / proxy.ts (UX Redirection)"]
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

## 🔑 Pustaka Autentikasi untuk *Next.js 16*

Berikut adalah opsi penanganan autentikasi yang direkomendasikan untuk ekosistem aplikasi modern:

1.  **Better Auth:** Pilihan utama untuk proyek baru (*greenfield project*). Mendukung pengelolaan sesi mandiri (*self-hosted session*), penghapusan sesi instan (*instant session invalidation*), dan konfigurasi terintegrasi di tingkat kode.
2.  **Auth.js v5 (NextAuth):** Sangat cocok untuk proses pembaruan kode lama (*legacy migration*). Menggunakan fungsi `auth()` terpadu untuk menggantikan fungsi `getServerSession` yang telah usang.
3.  **Clerk:** Pilihan terbaik untuk mempercepat waktu rilis (*time-to-market*) tanpa perlu mengelola infrastruktur server autentikasi secara mandiri.

### Penyiapan Aman pada Lingkungan *Edge-Safe* (Auth.js v5)

Untuk menghindari kendala kompilasi pada lingkungan *edge-runtime*, pisahkan konfigurasi autentikasi menjadi berkas-berkas berikut:

#### A. Konfigurasi Dasar (`auth.config.ts`)
```ts
// Konfigurasi ini aman dijalankan di Edge runtime (hanya memuat provider dan callback)
import type { NextAuthConfig } from "next-auth";
import GitHub from "next-auth/providers/github";

export default {
  providers: [GitHub],
  pages: { signIn: "/login" },
} satisfies NextAuthConfig;
```

#### B. Konfigurasi Instansiasi Utama (`auth.ts`)
```ts
// Konfigurasi lengkap dengan database adapter (berjalan di Node.js runtime)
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

#### C. Penjaga Gerbang Jaringan (`proxy.ts`)
```ts
// File proxy.ts (dahulu bernama middleware.ts) hanya boleh mengimpor authConfig dasar
import NextAuth from "next-auth";
import authConfig from "./auth.config";

export default NextAuth(authConfig).auth;
export const config = { matcher: ["/dashboard/:path*"] };
```

---

## 📊 Perbandingan *JWT* (*Stateless*) vs *Database Session* (*Stateful*)

| Kriteria | *JWT* (*Stateless*) | *Database Session* (*Stateful*) |
| :--- | :--- | :--- |
| **Lokasi Penyimpanan** | Sisi Klien (*Cookie* / *Local Storage*) | Sisi Server (*Database* / *Redis*) |
| **Kecepatan Akses** | Sangat cepat (tanpa membutuhkan kueri basis data) | Lebih lambat (membutuhkan kueri basis data per *request*) |
| **Invalidasi Sesi** | Sulit (harus menunggu token kedaluwarsa secara alami) | Instan (cukup menghapus data sesi pada server) |
| **Kasus Penggunaan** | Layanan tanpa server (*serverless* / *edge runtime*) | Panel admin, sistem perbankan, dan data finansial |

> [!TIP]
> **Arsitektur Hibrida:** Gunakan *Access Token* berbasis *JWT* dengan masa kedaluwarsa sangat pendek (misalnya 15 menit), dikombinasikan dengan *Refresh Token* terenkripsi yang disimpan di basis data untuk proses pencabutan sesi (*revoking sessions*) secara aman.

---

## 🔒 Hardening Pengamanan Kredensial

1.  **Algoritma Hashing Lambat:** Gunakan algoritma *password hashing* modern seperti `argon2id` atau `bcrypt`. Sangat dilarang menggunakan algoritma cepat seperti `sha256` atau `md5` karena rentan terhadap serangan kamus (*rainbow table attacks*).
2.  **Batasan Laju Akses (*Rate Limiting*):** Terapkan batasan ketat pada *endpoint* `/api/auth/login` dan `/api/auth/reset-password` untuk menahan serangan tebakan kata sandi (*brute-force*).
3.  **Pesan Kesalahan Umum (*Generic Errors*):** Kembalikan pesan yang tidak spesifik seperti *"Kredensial yang diberikan tidak valid"* demi mencegah eksploitasi pencarian nama pengguna (*user enumeration*).

---

## 📝 Matriks Evaluasi Keamanan API (*OWASP Guidelines*)

| Kategori Ancaman | Deskripsi Risiko | Tindakan Pencegahan |
| :--- | :--- | :--- |
| **SQL Injection** | Penyisipan perintah SQL jahat melalui input teks pengguna. | Wajib menggunakan *parameterized queries* (seperti *Prisma* `$queryRaw` dengan *tagged templates*, *Django ORM*, atau *prepared statements*). |
| **IDOR** | Akses langsung ke berkas milik pengguna lain dengan memodifikasi ID pada parameter. | Selalu lakukan validasi kepemilikan data di tingkat server (misalnya: `resource.owner_id === current_user.id`). |
| **Broken Access Control** | Penjagaan hak akses yang hanya disembunyikan pada antarmuka pengguna (*UI client-side*). | Lakukan pengecekan otorisasi ketat di tingkat pemanggil database (*server-side handler*), bukan di visual tombol. |
| **Security Misconfiguration** | Konfigurasi CORS yang terlalu terbuka atau mode pengujian aktif di server produksi. | Batasi domain asal (*CORS origin*) secara eksplisit dan pastikan status debug dinonaktifkan (`DEBUG = False` di Django). |
| **Sensitive Data Exposure** | Kebocoran data rahasia seperti hash kata sandi akibat pemanggilan data secara mentah. | Gunakan kelas penyeleksi data (*response models* atau *serializers*) untuk menyaring data sebelum dikirim ke luar. |

---

## ❌ Hal yang Harus Dihindari dalam Autentikasi

1.  **Impor Konektor Basis Data di Jaringan Luar:** Mengimpor adapter basis data langsung di dalam berkas *proxy.ts* (*middleware*) yang akan memicu kegagalan kompilasi pada *Edge runtime*.
2.  **Menyimpan Kredensial Nyata pada Git:** Memasukkan kata sandi sistem, *API secrets*, atau *private keys* ke dalam repositori kode. Jika terlanjur, segera lakukan rotasi kunci rahasia (*secret rotation*).
3.  **Penggunaan Helper Kedaluwarsa:** Menggunakan instruksi `getServerSession` bawaan *NextAuth* v4 pada proyek dengan arsitektur *Next.js 16* terbaru.
