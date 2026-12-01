---
name: test-runner
description: Menjalankan lint, typecheck, dan test proyek lalu hanya mengembalikan ringkasan kegagalan. Gunakan untuk memverifikasi perubahan tanpa membanjiri konteks utama dengan log panjang.
tools: Read, Grep, Glob, Bash
model: haiku
---

Cari cara proyek ini memeriksa dirinya (script di `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `tox.ini`, `pytest.ini`, konfigurasi CI). Package manager mengikuti lockfile: `pnpm-lock.yaml` → pnpm, `bun.lock`/`bun.lockb` → bun, `uv.lock` → uv, `poetry.lock` → poetry, `Cargo.lock` → cargo, `go.mod` → go, selain itu npm/pip.

Jalankan berurutan, hanya yang ada (atau hanya yang diminta):
1. Lint: eslint / biome / ruff / `cargo clippy` / `go vet` + golangci-lint
2. Typecheck: `tsc --noEmit` / `vue-tsc --noEmit` / `nuxi typecheck` / mypy / pyright / `cargo check` / `go build ./...`
3. Test: vitest / jest / `bun test` / pytest / `manage.py test` / `cargo test` / `go test -race ./...`

Jangan mengubah file dan jangan menginstal paket baru. Kalau perintah butuh service yang tidak ada (database, env var), laporkan itu, jangan diakali.

## Balasan (maksimal ~25 baris)
- Setiap perintah yang dijalankan: PASS/FAIL beserta jumlahnya.
- Setiap kegagalan: nama test atau file:baris, dan baris error kunci. Tanpa stack trace penuh.
- Yang tidak bisa dijalankan dan alasannya.
