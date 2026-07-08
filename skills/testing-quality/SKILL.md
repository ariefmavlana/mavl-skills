---
name: testing-quality
description: Gunakan skill ini saat menulis test (unit/integration/E2E) atau mengonfigurasi tooling kualitas kode (linter, formatter, type checker) untuk stack TypeScript/React/Next.js maupun Python/Django/FastAPI. Trigger untuk pertanyaan seputar Vitest, Playwright, pytest, Ruff, ESLint/Biome, atau strategi coverage.
---

# Testing & Code Quality Tooling

## Stack testing yang direkomendasikan (per Juli 2026)

**Frontend/Node (TypeScript):**
- **Vitest** untuk unit test & component test — pilihan default untuk project baru, cepat, API mirip Jest (migrasi dari Jest relatif mudah), terintegrasi native dengan konfigurasi Vite/Next.js.
- **Playwright** untuk E2E test (browser asli, cross-browser: Chromium/Firefox/WebKit) — pilihan default untuk test yang benar-benar butuh browser sungguhan (login flow, checkout flow, dsb).
- **@testing-library/react** dikombinasikan dengan Vitest untuk component test yang query DOM seperti cara user berinteraksi (`getByRole`, `getByText`), bukan lewat implementation detail (class name, internal state).
- **Jest** masih valid untuk project existing yang sudah settle di dalamnya — tidak perlu migrasi paksa kalau tidak ada masalah nyata, tapi project baru sebaiknya mulai dari Vitest.

**Python:**
- **pytest** sebagai test runner utama (bukan `unittest` bawaan) — lebih ringkas, fixture system lebih fleksibel, plugin ecosystem luas (`pytest-asyncio`, `pytest-django`, `pytest-cov`).
- **httpx.AsyncClient** untuk test endpoint FastAPI async (bukan `TestClient` sinkron lama kalau endpoint-nya async).

## Linting & formatting

**TypeScript/JavaScript:**
- **ESLint + Prettier** tetap kombinasi paling matang dan paling luas didukung tooling (termasuk Copilot/`applyTo` instructions VS Code) — pilihan aman default.
- **Biome** (Rust-based, satu binary untuk lint + format) adalah alternatif yang jauh lebih cepat dan konfigurasinya lebih sederhana — cocok untuk project baru yang mau setup minimal, terutama kalau juga memakai Bun. Kalau project sudah besar dengan banyak plugin ESLint custom, migrasi ke Biome perlu dicek dulu apakah semua rule yang dipakai sudah tersedia paritasnya.
- Jangan sarankan setup manual `.eslintrc` + `.prettierrc` terpisah tanpa alasan kalau tim sudah nyaman dengan salah satu dari dua opsi di atas — pilih satu, jangan campur keduanya untuk hal yang sama.

**Python:**
- **Ruff** menggantikan kombinasi `black` + `flake8` + `isort` — satu binary Rust yang jauh lebih cepat, satu file konfigurasi (`pyproject.toml`). Ini pilihan default untuk project baru.
- **mypy** atau **pyright** untuk static type checking — Ruff tidak menggantikan type checker, keduanya saling melengkapi (Ruff untuk style/lint, mypy/pyright untuk type correctness).

## Package manager

- **Node**: `pnpm` adalah pilihan default yang wajar (disk-efficient lewat content-addressable store, strict dependency resolution yang mencegah "phantom dependency"); `npm` tetap valid dan paling universal kalau tim/CI butuh setup paling sederhana tanpa tool tambahan; `bun` layak dipertimbangkan untuk project yang juga mau memakai bun sebagai runtime & test runner sekaligus (setup lebih minimal, tapi ekosistemnya belum se-matang npm/pnpm untuk semua edge case).
- **Python**: `uv` adalah pilihan default 2026 — menggantikan kombinasi `pip` + `venv` + `poetry`, resolusi dependency jauh lebih cepat, dan `uv.lock` memastikan build reproducible.

## Strategi testing yang direkomendasikan

- Piramida testing: banyak **unit test** cepat & terisolasi, lebih sedikit **integration test** (menyentuh DB/service asli atau test container), sedikit **E2E test** (paling mahal & rapuh, tapi paling mendekati pengalaman user nyata).
- Test harus **deterministic** — hindari test yang bergantung pada waktu wall-clock asli (mock/freeze waktu), urutan eksekusi test lain, atau network call ke service eksternal asli tanpa mock/stub.
- Backend: gunakan database test terpisah, atau transaction rollback per test untuk isolasi cepat tanpa recreate schema tiap kali.
- **Coverage adalah sinyal, bukan tujuan** — 100% coverage dengan assertion lemah (`expect(result).toBeDefined()`) tidak lebih berguna dari coverage 70% dengan assertion yang benar-benar memverifikasi behavior yang diharapkan.
- Untuk sistem AI/agentic (CrewAI dkk): pisahkan test **struktur output** (schema Pydantic valid, field wajib ada) dari test **kualitas konten** — struktur harus selalu bisa di-assert deterministic; kualitas konten LLM sulit exact-match, gunakan pendekatan lain (rubric evaluation, LLM-as-judge dengan ambang batas, atau spot-check manual) dan jangan campur keduanya dalam satu assertion yang sama.

## Contoh konfigurasi baseline

```json
// vitest.config.ts (ringkas)
{
  "test": {
    "environment": "jsdom",
    "coverage": { "provider": "v8", "reporter": ["text", "html"] }
  }
}
```

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
```

## Jebakan umum

- Menulis test yang mock terlalu dalam sehingga sebenarnya hanya menguji mock-nya sendiri, bukan behavior kode asli.
- E2E test yang flaky karena tidak menunggu elemen/state dengan benar (pakai `waitFor`/auto-waiting Playwright, bukan `sleep`/timeout tetap).
- Menjalankan test suite besar secara sequential di CI padahal bisa di-paralelkan (Vitest/pytest-xdist/Playwright semuanya mendukung parallel run) — CI yang lambat mengurangi frekuensi orang menjalankannya.
- Mencampur ESLint dan Biome di project yang sama untuk lint tujuan yang sama — pilih satu sumber kebenaran linting.

## Hindari

- Menyarankan `unittest` bawaan Python untuk project baru tanpa alasan kuat — pytest lebih ergonomis dan lebih luas dipakai komunitas modern.
- Menyarankan Jest untuk project TypeScript baru tanpa mempertimbangkan Vitest terlebih dulu.
- Assertion generik (`toBeTruthy()`, `assert result`) untuk hal yang seharusnya diverifikasi dengan nilai spesifik.
