---
name: supply-chain-security
description: Gunakan skill ini untuk keamanan dependency dan supply chain di semua stack — audit kerentanan (pnpm/npm/bun/uv/composer/go/cargo), lockfile, cooldown rilis baru, pemblokiran install script, Dependabot/Renovate, secret scanning, pinning GitHub Actions, SBOM, serta menambah atau meng-upgrade package dengan aman.
---

# 🛡️ *Supply Chain Security*

OWASP Top 10:2025 menempatkan **Software Supply Chain Failures** di peringkat 3. Serangan nyata yang jadi dasar aturan di skill ini:
-   **chalk/debug (Sep 2025):** 18 paket populer diterbitkan ulang setelah maintainer kena phishing → perlu *cooldown* rilis baru.
-   **Shai-Hulud (Sep 2025) dan gelombang lanjutannya:** worm yang mencuri token lewat install script lalu menerbitkan dirinya ke paket lain; varian Mei 2026 juga menyerang PyPI dan Composer → blokir install script, rotasi token.
-   **Trivy / trivy-action (Mar 2026):** kredensial dicuri, rilis berbahaya diterbitkan, dan tag `trivy-action` di-force-push ke commit pencuri kredensial → pin GitHub Actions ke commit SHA.

## 📅 Versi Acuan (diverifikasi dari registry & rilis resmi, Desember 2026)

| Ekosistem | Tool | Versi |
| :--- | :--- | :--- |
| JS | pnpm / npm / Bun | `12.25` / `12.2` / `1.4.5` |
| Python | uv (`uv audit`), pip-audit | `0.13` / `2.10` |
| PHP | Composer (`composer audit`) | `2.11.3` |
| Go | govulncheck (`golang.org/x/vuln`) | `v1.10.0` |
| Rust | cargo-audit / cargo-deny | `0.23` / `0.22` |
| Lintas | osv-scanner / gitleaks / Syft | `v2.7` / `v8.30` / `v1.57` |

## 📁 Struktur Folder

```
pnpm-workspace.yaml   ← setting keamanan pnpm (juga untuk repo non-monorepo)
bunfig.toml           ← setting keamanan Bun
.npmrc                ← hanya bila memakai npm; TANPA token di repo
composer.json         ← blok config.policy
deny.toml             ← cargo-deny (Rust)
.github/dependabot.yml
<lockfile>            ← selalu di-commit: pnpm-lock.yaml, bun.lock, uv.lock, composer.lock, go.sum, Cargo.lock
```

## ✍️ Konvensi Penulisan Kode

-   **Satu package manager per repo**, satu lockfile, selalu di-commit. Install di CI hanya dari lockfile (lihat skill `ci-cd`).
-   **Pin versi** dependency langsung; upgrade lewat PR (Dependabot/Renovate), bukan `latest` diam-diam.
-   Sebelum menambah paket baru, sebutkan ke pengguna: nama, alasan, pemelihara, unduhan mingguan, tanggal rilis terakhir, dan apakah ada install script. Cek nama dengan teliti (*typosquatting*).
-   Commit perubahan lockfile terpisah atau jelas di deskripsi PR, supaya mudah direview.

## ⚙️ Konfigurasi per Ekosistem

**pnpm** (`pnpm-workspace.yaml`):
```yaml
minimumReleaseAge: 4320        # menit; tahan versi yang rilis < 3 hari (default pnpm: 1440)
trustPolicy: no-downgrade      # gagal bila tingkat kepercayaan rilis turun dibanding sebelumnya
strictDepBuilds: true          # default; build script dependency yang belum direview → gagal
allowBuilds:                   # pengganti onlyBuiltDependencies (dihapus sejak pnpm 11)
  esbuild: true
```
Untuk proyek pnpm 10 lama, migrasi dengan `pnpx codemod run pnpm-v10-to-v11`.

**Bun** (`bunfig.toml` dan `package.json`):
```toml
[install]
minimumReleaseAge = 259200     # detik (3 hari)
```
Install script dependency hanya berjalan untuk paket di `trustedDependencies` pada `package.json`.

**npm 12:** install script dependency diblokir secara default; izinkan per paket lewat konfigurasi `allow-scripts`, dan pakai `min-release-age` untuk cooldown. Jangan pakai `dangerously-allow-all-scripts`.

**uv:** `uv lock` + `uv sync --locked`; cooldown dengan `--exclude-newer` (menerima durasi, mis. `"7 days"`).

**Composer:** blok `config.policy` di `composer.json` mengatur pemblokiran versi ber-advisory (aktif secara default) dan *cooldown*. Lihat [getcomposer.org/doc/06-config.md](https://getcomposer.org/doc/06-config.md).

**Rust:** `cargo deny check` dengan `deny.toml` (advisory, lisensi, sumber crate). **Go:** `go.sum` di-commit; `GOFLAGS=-mod=readonly` di CI.

## 🤖 Update Otomatis — Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm          # npm & pnpm; proyek Bun memakai "bun"
    directory: /
    schedule: { interval: weekly }
    cooldown: { default-days: 3 }   # tidak berlaku untuk security update
    groups:
      minor-and-patch:
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
```
Tambahkan entri `uv`, `composer`, `gomod`, atau `cargo` sesuai stack. Renovate adalah alternatif yang setara; pilih salah satu, jangan keduanya.

## 🔐 Keamanan

-   **Secret:** aktifkan GitHub secret scanning + push protection di repo. Jalankan `gitleaks git` sebelum membuka repo publik. Secret yang bocor langsung di-rotate; menghapus commit saja tidak cukup.
-   **Token publish** (npm/PyPI/Packagist): pakai *trusted publishing* (OIDC) dan MFA tahan phishing; jangan simpan token publish jangka panjang di CI.
-   **GitHub Actions:** pin ke commit SHA penuh (lihat skill `ci-cd`). Badge "Immutable" tidak mencegah force-push tag.
-   **Scanner pihak ketiga ikut diperlakukan sebagai dependency:** pin versi/SHA dan pantau advisory-nya (pelajaran insiden Trivy).
-   **Container image:** scan dengan `osv-scanner scan image <image:tag>` atau scanner yang di-pin, dan rebuild berkala untuk patch base image.
-   **SBOM** untuk rilis yang didistribusikan: `syft . -o cyclonedx-json > sbom.json`.

## 🧪 Testing

Perintah audit dijalankan di CI dan sebelum rilis. Gagal pada severity `high`/`critical`; temuan yang diterima didokumentasikan dengan alasan dan tanggal kedaluwarsa (`--ignore-until-fixed` di uv, `--ignore` di Bun/pip-audit).

## ✅ Verifikasi

Perintah **kanonik** per ekosistem (dipakai juga di skill `ci-cd`, skill stack, dan agent `test-runner`):

```bash
pnpm audit --audit-level=high          # npm: npm audit --audit-level=high
bun audit --audit-level=high
uv audit --locked
composer audit --locked
go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 ./...
cargo audit                            # atau: cargo deny check (bila ada deny.toml)
osv-scanner scan -r .                  # lintas ekosistem, membaca lockfile
gitleaks git                           # secret di riwayat git
```
