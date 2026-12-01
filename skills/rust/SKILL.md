---
name: rust
description: Gunakan skill ini untuk pekerjaan Rust — struktur crate, error handling (thiserror/anyhow), async dengan Tokio, web API dengan Axum, akses database dengan SQLx, serta lint/format/test dan audit dependency.
---

# 🦀 *Rust*

## 📅 Versi Acuan (diverifikasi dari static.rust-lang.org & crates.io, Desember 2026)

1.  **Rust stable:** `1.100.1`, edition `2024`
2.  **Crate umum:** `tokio 1.54`, `axum 0.8`, `serde 1.0`, `sqlx 0.9`, `thiserror 2.0`, `anyhow 1.0`, `tracing 0.1`

Pin toolchain per proyek dengan `rust-toolchain.toml` bila tim membutuhkan versi yang sama.

## 📁 Struktur Folder

Mengikuti [Cargo package layout](https://doc.rust-lang.org/cargo/guide/project-layout.html):

```
Cargo.toml  Cargo.lock
src/
  main.rs        ← binary (tipis: parse config, wiring, start)
  lib.rs         ← logika yang bisa dites
  bin/<nama>.rs  ← binary tambahan
  <modul>.rs / <modul>/mod.rs
tests/           ← integration test
benches/  examples/
```
Beberapa crate terkait: Cargo workspace (`[workspace]` di `Cargo.toml` root, satu `Cargo.lock` dan `target/` bersama).

## ✍️ Konvensi Penulisan Kode

Sumber: [Rust API Guidelines — Naming](https://rust-lang.github.io/api-guidelines/naming.html).

-   `snake_case` untuk modul, fungsi, variabel; `UpperCamelCase` untuk tipe, trait, varian enum; `SCREAMING_SNAKE_CASE` untuk konstanta dan static.
-   Akronim dianggap satu kata: `Uuid`, `HttpClient`.
-   Konversi: `as_` (murah, borrow), `to_` (mahal), `into_` (memakan nilai). Getter tanpa prefix `get_`.
-   Nama crate tanpa akhiran `-rs`; file binary/test/example kebab-case, modul snake_case.
-   Format dengan `rustfmt` (default, tanpa konfigurasi kecuali perlu); `clippy` tanpa warning.
-   Doc comment `///` pada item publik, dengan contoh yang menjadi doctest.

## 🧭 Prinsip

1.  **Error handling:** library memakai `thiserror` untuk tipe error yang jelas; aplikasi/binary memakai `anyhow` dengan `.context("...")`. Propagasi dengan `?`.
2.  **Tanpa `unwrap()`/`expect()` di jalur produksi**, kecuali invarian yang benar-benar terjamin, dengan pesan `expect` yang menjelaskan invarian tersebut.
3.  **Hindari `unsafe`.** Kalau terpaksa, bungkus dalam API aman dan tulis komentar `// SAFETY:` yang menjelaskan alasannya.
4.  Ownership dulu, `clone()` seperlunya; `Arc<T>` untuk state bersama lintas task, `Arc<Mutex<T>>`/`RwLock` hanya bila memang perlu mutasi bersama.
5.  Tipe kuat untuk domain (newtype `UserId(i64)`), parsing di boundary (`serde` + validasi), bukan string mentah ke mana-mana.
6.  Async: jangan memblokir runtime Tokio (I/O sinkron atau komputasi berat → `tokio::task::spawn_blocking`).
7.  Logging dengan `tracing`, bukan `println!`.

## 🖥️ Axum + SQLx (Pola Dasar)

```rust
async fn get_user(
    State(state): State<AppState>,
    Path(id): Path<i64>,
) -> Result<Json<User>, AppError> {
    let user = sqlx::query_as!(User, "SELECT id, email FROM users WHERE id = $1", id)
        .fetch_optional(&state.db)
        .await?
        .ok_or(AppError::NotFound)?;
    Ok(Json(user))
}
```
-   Query terparameter (`$1`), makro `query!`/`query_as!` untuk pengecekan saat kompilasi bila database dev tersedia.
-   `AppError` mengimplementasikan `IntoResponse`; pesan error internal tidak dikirim ke klien.
-   Konfigurasi dan secret dari env; batasi ukuran body request dan pasang timeout.

## 🔐 Keamanan

-   `cargo audit` (RustSec) atau `cargo deny check` di CI.
-   Commit `Cargo.lock` untuk aplikasi/binary.
-   Tambah crate baru hanya yang terawat; cek jumlah pengunduh dan aktivitas di crates.io.

## 🧪 Testing

-   Unit test di modul yang sama (`#[cfg(test)] mod tests`); integration test di `tests/` lewat API publik.
-   Async test dengan `#[tokio::test]`.
-   Test database dengan `#[sqlx::test]` (database sementara per test) bila memakai SQLx.

## ✅ Verifikasi

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo audit
```
