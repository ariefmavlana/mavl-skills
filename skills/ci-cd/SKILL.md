---
name: ci-cd
description: Gunakan skill ini untuk alur CI/CD — workflow GitHub Actions sebagai quality gate (lint, typecheck, test) untuk pnpm/Bun/uv/Go/Rust/Composer, deploy lewat integrasi Git Vercel atau Cloudflare Workers Builds, preview per PR, Vercel Deployment Checks, branch ruleset, dan hardening keamanan workflow.
---

# 🔁 *CI/CD* — Quality Gate di GitHub Actions, Deploy oleh Platform

## 📅 Versi Acuan (diverifikasi dari tag repo GitHub, Desember 2026)

Action di-pin ke **commit SHA** (bukan tag, karena tag bisa dipindah), versi ditulis sebagai komentar:

| Action | Versi | Commit SHA |
| :--- | :--- | :--- |
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `actions/setup-node` | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` |
| `pnpm/action-setup` | v6.1.1 | `73e46992e05b19abd31f2f3c20e0e7370d762115` |
| `oven-sh/setup-bun` | v2.2.0 | `0c5077e51419868618aeaa5fe8019c62421857d6` |
| `astral-sh/setup-uv` | v10.4.0 | `1db35dd8eee11c5894872e0b383ae6c406cf738d` |
| `actions/setup-go` | v7.1.0 | `d8cbb8045d7f43706b9177cceb36c1f91a6644d5` |
| `shivammathur/setup-php` | 2.40.0 | `eb7c497e18156a6bbabfef1d3a82760b9eda3962` |

Rust memakai `dtolnay/rust-toolchain@stable` (branch dari pemelihara, bukan rilis bertag); bila ingin dipin, ambil SHA dengan `git ls-remote https://github.com/dtolnay/rust-toolchain stable`.
SHA diperbarui otomatis oleh Dependabot (`package-ecosystem: github-actions`, lihat skill `supply-chain-security`). Ambil SHA baru dengan `git ls-remote --tags https://github.com/<owner>/<repo>` dan pakai baris `^{}` bila ada (tag beranotasi).

## 📁 Struktur Folder

```
.github/
├── workflows/
│   └── ci.yml          ← satu workflow quality gate; job bernama tetap "check"
└── dependabot.yml      ← update dependency & action (skill supply-chain-security)
```
Tanpa workflow deploy: deploy dilakukan integrasi Git Vercel/Cloudflare.

Prasyarat di repo JS/TS (dipakai action di bawah): file `.nvmrc` berisi major Node (`26`), dan field `"packageManager": "pnpm@12.25.1"` di `package.json` (dibaca `pnpm/action-setup`; samakan dengan versi pnpm di Dockerfile). Script wajib di `package.json`: `lint`, `typecheck`, `test`, `build` (lihat skill `typescript`).

## ✍️ Konvensi Penulisan Kode

-   Nama file workflow kebab-case; nama job pendek dan **stabil** (`check`), karena Vercel Deployment Checks dan branch ruleset mencocokkan nama job. Mengganti nama job memutus gate.
-   Perintah memakai script proyek (`pnpm lint`, `pnpm typecheck`, `pnpm test`), bukan perintah panjang di YAML, supaya lokal dan CI identik.
-   Install selalu dari lockfile: `pnpm install --frozen-lockfile`, `bun install --frozen-lockfile`, `uv sync --locked`, `composer install`, `go mod download`, `cargo build --locked`.

## 🔁 Alur Kerja

```mermaid
graph LR
    F[branch fitur] --> PR[Pull Request]
    PR --> CI[GitHub Actions: job check]
    PR --> P[Preview deploy<br/>Vercel / Cloudflare]
    CI -->|wajib lulus - ruleset| M[merge ke main]
    M --> PB[Build production oleh platform]
    PB -->|Vercel Deployment Checks| PROD[Production]
```

1.  **Branch ruleset di `main`:** wajib lewat PR, wajib status check `check` lulus, larang force push dan penghapusan. Inilah gate utama untuk kedua platform.
2.  **Vercel:** aktifkan **Deployment Checks** (Project Settings → Build and Deployment → Deployment Checks → GitHub → pilih job `check`). Vercel tetap membangun production, tapi menahan promosi ke domain production sampai check lulus. *Force Promote* melewati gate; jangan dipakai rutin.
3.  **Cloudflare Workers Builds:** belum ada gate berbasis GitHub check yang terdokumentasi. Andalkan ruleset di atas, dan tambahkan pengaman di build command: `pnpm test && pnpm build`.
4.  **Env/secret build vs runtime (Cloudflare):** variabel build hanya ada di container build; Worker membaca secret runtime (`wrangler secret put`). Keduanya diatur terpisah.
5.  **Backend non-serverless** (Laravel, worker Go/Rust/Django yang berjalan lama): build image container dengan tag commit SHA dan deploy ke target container (lihat skill `infrastructure` dan `docker-devops`). Vercel secara resmi menjalankan Python (ASGI/WSGI), Go, Rust, Bun, dan Container; PHP tidak termasuk runtime resmi Vercel.

## 🧩 Template Workflow

```yaml
# .github/workflows/ci.yml — Node/pnpm (Next.js, Nuxt, Vue, React)
name: ci
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1"   # audit mingguan, menangkap advisory baru tanpa menunggu PR
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version-file: .nvmrc
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test

  audit:   # BUKAN required check: advisory baru di dependency tak terkait tidak memblokir semua PR
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1
      - run: pnpm audit --audit-level=high
```

Job `check` dijadikan required di ruleset dan Vercel Deployment Checks; job `audit` dipantau (gagal = buat PR perbaikan), tidak di-require. Perintah audit per stack untuk job `audit` mengikuti daftar kanonik di skill `supply-chain-security`.

Ganti blok `steps` setelah checkout sesuai stack:

```yaml
# Bun
      - uses: oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2.2.0
      - run: bun install --frozen-lockfile
      - run: bun run lint && bun run typecheck && bun test

# Python (uv) — Django/FastAPI/Flask; tambahkan services postgres bila test butuh DB
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          enable-cache: true
      - run: uv sync --locked
      - run: uv run ruff check . && uv run ruff format --check .
      - run: uv run mypy .
      - run: uv run pytest

# Go
      - uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
        with:
          go-version-file: go.mod
      - run: test -z "$(gofmt -l .)" && go vet ./...
      - run: go test -race ./...

# PHP / Laravel
      - uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: "8.5"
          extensions: pdo_pgsql, mbstring, intl
          coverage: none
      - run: composer install --prefer-dist --no-interaction --no-progress
      - run: cp .env.example .env && php artisan key:generate   # DB_* diambil dari env job (blok service Postgres di bawah)
      - run: vendor/bin/pint --test
      - run: vendor/bin/phpstan analyse
      - run: php artisan test

# Rust
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy, rustfmt
      - run: cargo fmt --check
      - run: cargo clippy --all-targets --all-features --locked -- -D warnings
      - run: cargo test --locked
```

Service PostgreSQL untuk test (samakan major version dengan production):

```yaml
    services:
      postgres:
        image: postgres:18
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-timeout 5s --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres   # Node/Python/Go/Rust
      # Laravel membaca variabel DB_* (env job menimpa nilai dari .env):
      DB_CONNECTION: pgsql
      DB_HOST: 127.0.0.1
      DB_PORT: "5432"
      DB_DATABASE: postgres
      DB_USERNAME: postgres
      DB_PASSWORD: postgres
```
Kredensial di atas hanya untuk database sementara di runner CI, bukan secret.

## 🔐 Keamanan

-   `permissions: contents: read` di level workflow; naikkan per job hanya bila perlu.
-   Pin action pihak ketiga ke commit SHA penuh dari repo aslinya.
-   **Script injection:** jangan menaruh `${{ github.event.* }}` (judul PR, nama branch, isi komentar) langsung di `run:`. Masukkan ke `env:` lalu pakai `"$VAR"` yang dikutip.
-   Hindari trigger `pull_request_target` dan `workflow_run`; jangan pernah checkout kode PR tak tepercaya di dalamnya.
-   `persist-credentials: false` pada checkout bila job tidak perlu push.
-   Workflow quality gate tidak membutuhkan secret deploy. Bila suatu saat deploy dari Actions, pakai OIDC (tanpa kredensial jangka panjang) dan environment dengan required reviewer.
-   Secret yang pernah muncul di log langsung di-rotate.

## 🧪 Testing

-   Jalankan perintah yang sama dengan CI di lokal sebelum push (lihat agent `test-runner`).
-   Validasi sintaks workflow dengan [actionlint](https://github.com/rhysd/actionlint) bila tersedia.

## ✅ Verifikasi

-   PR percobaan: job `check` muncul dan lulus, preview deploy terbentuk.
-   Ruleset `main` menolak merge saat `check` gagal.
-   Di Vercel, deployment production tertahan sampai `check` lulus (status Deployment Checks terlihat di dashboard).
