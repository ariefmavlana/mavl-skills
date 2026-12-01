---
name: php-laravel
description: Gunakan skill ini untuk pekerjaan PHP dan Laravel — route, controller, Eloquent model dan relasi, migration, Form Request, Policy/Gate, job/queue, API Resource, Sanctum, Pest/PHPUnit, Pint, Larastan, Composer, atau deploy aplikasi Laravel.
---

# 🐘 *PHP* & *Laravel*

## 📅 Versi Acuan (diverifikasi dari Packagist & endoflife.date, Desember 2026)

1.  **PHP:** `8.5` direkomendasikan untuk proyek baru (`8.5.13`, dukungan aktif hingga akhir 2027). `8.6.0` sudah rilis 19 Nov 2026 tapi belum masuk rentang yang didukung Laravel 13. **PHP 8.2 EOL 31 Desember 2026**, segera upgrade.
2.  **Laravel:** `13.x` (`laravel/framework v13.44.1`), PHP `^8.3`, didukung PHP 8.3–8.5. Batas 8.3 hanya untuk framework: tooling test terbaru (Pest 5, PHPUnit 13) butuh **PHP 8.4+**, jadi proyek ini memakai minimal 8.4 (rekomendasi 8.5). Bug fix hingga Q3 2027, security fix hingga 17 Maret 2028. Laravel 12 hanya menerima security fix hingga 24 Februari 2027; Laravel 11 ke bawah sudah EOL.
3.  **Composer:** `2.11.3`
4.  **Tooling:** `pestphp/pest v5.3` (butuh PHP `^8.4`), `phpunit/phpunit 13.4` (butuh PHP `>=8.4.1`), `larastan/larastan v3.15`, `laravel/pint v1.32`, `laravel/sanctum v4.5`, `laravel/boost v2.10`, `livewire/livewire v4.4`, `inertiajs/inertia-laravel v3.8`, `rector/rector 2.9`.

## 📁 Struktur Folder

Struktur default Laravel 13 ([laravel.com/docs/13.x/structure](https://laravel.com/docs/13.x/structure)):

```
app/
  Http/Controllers/  Http/Requests/  Http/Resources/  Http/Middleware/
  Models/  Policies/  Providers/
  Jobs/  Events/  Listeners/  Mail/  Notifications/
  Actions/           ← konvensi komunitas (bukan default) untuk logika bisnis per aksi
bootstrap/app.php    ← konfigurasi routing, middleware, exception (gaya fluent)
config/  database/{migrations,factories,seeders}/
public/  resources/{views,js,css}/  routes/{web.php,console.php}
storage/  tests/{Feature,Unit}/
```
-   `routes/api.php` dibuat dengan `php artisan install:api`, bukan ditulis manual.
-   Folder di `app/` dibuat oleh `php artisan make:*` agar namespace dan lokasi selalu benar.
-   Logika bisnis yang dipakai ulang diletakkan di `app/Actions` (satu kelas per aksi, method `handle`) atau `app/Services`. Pilih satu konvensi per proyek dan konsisten.

## ✍️ Konvensi Penulisan Kode

-   **Format:** Laravel Pint dengan preset default `laravel` (dibangun di atas PHP CS Fixer). Gunakan `--preset per` hanya bila proyek mengikuti PER Coding Style. Konfigurasi di `pint.json`.
-   **Autoload:** PSR-4 (`App\` → `app/`). Satu kelas per file, nama file = nama kelas.
-   **`declare(strict_types=1);`** bukan default Laravel. Kalau dipakai, terapkan di seluruh proyek lewat aturan Pint, jangan setengah-setengah.
-   **Penamaan** (mengikuti generator `make:*`):
    -   Model singular PascalCase (`Flight`), tabel plural snake_case (`flights`), pivot alfabetis singular (`flight_user`).
    -   `FlightController`, `StoreFlightRequest`, `FlightPolicy`, `FlightResource`, `ProcessFlightJob`.
    -   Method dan variabel camelCase, kolom database snake_case, route name dot (`flights.show`).
-   Type declaration untuk parameter, return, dan properti. Hindari array asosiatif sebagai "objek"; pakai DTO/Resource.
-   Controller tipis: validasi di Form Request, otorisasi di Policy, logika di Action/Service.

## 💡 Pola Inti

```php
// app/Http/Requests/StoreFlightRequest.php
public function authorize(): bool
{
    return $this->user()->can('create', Flight::class);
}

public function rules(): array
{
    return [
        'name' => ['required', 'string', 'max:255'],
        'departs_at' => ['required', 'date', 'after:now'],
    ];
}

// app/Http/Controllers/FlightController.php
public function store(StoreFlightRequest $request, CreateFlight $createFlight): FlightResource
{
    return new FlightResource($createFlight->handle($request->user(), $request->validated()));
}
```
-   Pakai `$request->validated()`, jangan `$request->all()`.
-   Hindari N+1: eager load (`with()`), dan aktifkan `Model::preventLazyLoading(! app()->isProduction())` di `AppServiceProvider`.
-   Pekerjaan lambat (email, API eksternal) masuk queue; job dibuat idempoten.
-   Migrasi baru untuk setiap perubahan skema; jangan mengedit migrasi yang sudah jalan di production.

## 🔐 Keamanan

-   **Mass assignment:** setiap model terlindungi secara default; deklarasikan `$fillable` secara eksplisit (lebih aman daripada `$guarded = []`).
-   **Otorisasi:** Policy/Gate di setiap aksi yang menyentuh data milik user (cegah IDOR); jangan hanya menyembunyikan tombol di UI.
-   **SQL:** Eloquent/Query Builder dengan binding. `whereRaw`, `DB::raw`, `orderByRaw` hanya dengan parameter binding (`?`), tidak pernah interpolasi input.
-   **CSRF** aktif untuk route web; route API stateless memakai Sanctum token dengan *abilities* minimal.
-   **XSS:** Blade `{{ }}` sudah escape; `{!! !!}` tidak boleh untuk data pengguna.
-   **Konfigurasi production:** `APP_DEBUG=false` (template `.env.example` berisi `true`), `APP_KEY` unik per environment dan tidak di-commit, `APP_ENV=production`.
-   **Upload:** validasi `mimes`/`max`, simpan di disk non-publik, nama file dibuat server.
-   **Rate limiting** pada login, reset password, dan endpoint mahal (`RateLimiter::for`).
-   **Dependency:** Composer memblokir versi dengan advisory keamanan saat `update`/`require` (default aktif). Konfigurasinya kini di blok `config.policy` (menggantikan sebagian besar konfigurasi `audit` lama), termasuk policy *cooldown* (Composer 2.11) untuk menahan versi yang baru rilis. Tetap jalankan `composer audit --locked` di CI (lihat skill `supply-chain-security`).

## 🧪 Testing

-   **Pest** (default `laravel new`) atau PHPUnit; keduanya dijalankan dengan `php artisan test`. Pest 5 dan PHPUnit 13 butuh PHP 8.4+.
-   Feature test untuk HTTP (`$this->actingAs($user)->postJson(...)`), unit test untuk Action/Service.
-   `RefreshDatabase` dengan PostgreSQL test (sama dengan production), factory untuk data uji.
-   **Static analysis:** Larastan mulai level 5, naikkan bertahap; pakai baseline untuk kode lama.

## 🚀 Deploy

-   Laravel tidak didukung secara resmi di Vercel maupun Cloudflare. Target yang dipromosikan Laravel: **Laravel Cloud** (managed) dan **Forge** (manajemen server); alternatif container di VPS (lihat skill `infrastructure`).
-   Production: `php artisan optimize`, queue worker dengan supervisor/Horizon, `php artisan migrate --force` sebagai langkah deploy terpisah.

## 🔌 Plugin Claude Code (per proyek)

```bash
composer require laravel/boost --dev && php artisan boost:install
claude plugin install laravel-boost@claude-plugins-official --scope project
claude plugin install php-lsp@claude-plugins-official --scope project   # butuh intelephense: npm i -g intelephense
```

## ✅ Verifikasi

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
php artisan test
composer audit --locked
```
