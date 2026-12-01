---
name: python-django-fastapi
description: Gunakan skill ini untuk pekerjaan Python backend — membuat atau mengubah endpoint FastAPI, model/view Django, schema Pydantic, dependency injection, background task, autentikasi, tooling (uv/Ruff), atau memutuskan Django vs FastAPI untuk sebuah service baru.
---

# 🐍 *Python Backend* — *Django* & *FastAPI*

## 📅 Versi Acuan (diverifikasi dari PyPI & endoflife.date, Desember 2026)

1.  **Python:** `3.13` *Baseline* minimum, `3.14` direkomendasikan untuk proyek baru (`3.15` sudah rilis; pakai setelah dependency utama mendukungnya)
2.  **FastAPI:** `0.165.0` (Masih 0.x: kunci versi minor, misalnya `>=0.165,<0.166`, dan baca *release notes* sebelum naik minor)
3.  **Django:** `5.2.19 LTS` *Baseline* untuk proyek jangka panjang (dukungan hingga April 2028); `6.1.3` terbaru bila siap mengikuti siklus non-LTS (memerlukan Python `>=3.12`)

### 🛠️ Standar Perkakas Pengembangan Modern

Gunakan perkakas modern berbasis bahasa pemrograman *Rust* untuk menjamin performa tinggi dan reproduktibilitas:

1.  **Package & Environment Manager:** Menggunakan `uv` (menggantikan kombinasi `pip`, `venv`, `poetry`, dan `pip-tools` secara terintegrasi).
2.  **Linter & Formatter:** Menggunakan `Ruff` (menggantikan `black`, `flake8`, `isort`, dan `pyupgrade` secara instan).
3.  **Type Checker:** Menggunakan `mypy` atau `pyright` untuk melakukan verifikasi tipe data statis.

```toml
# pyproject.toml — Baseline Tooling Configuration
[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.mypy]
strict = true
python_version = "3.13"
```

---

## 📊 Kriteria Pemilihan: *Django* vs *FastAPI*

| Fitur / Parameter | *Django* | *FastAPI* |
| :--- | :--- | :--- |
| **Pola Arsitektur** | Menyediakan fitur lengkap langsung (*batteries included* seperti *Auth*, *Admin*, dan *ORM* bawaan) | Kerangka kerja mikro (*microframework* yang minimalis dan modular) |
| **Model Eksekusi** | Sinkron (*sync*) secara default dengan dukungan asinkron parsial | Asinkron (*async* / *await*) secara bawaan (*native async*) |
| **Validasi Data** | Menggunakan *Django Forms* atau *DRF Serializers* | Menggunakan *Pydantic v2* (*fast & type-safe*) |
| **Kasus Penggunaan** | Aplikasi monolitik, panel admin kompleks, aplikasi *SaaS* relasional | Layanan *API* murni, layanan mikro (*microservices*), alur kerja agen (*agentic workflow*) |

> [!TIP]
> **Rekomendasi Pemilihan:** Gunakan *FastAPI* apabila Anda membangun layanan berbasis kecerdasan buatan (*AI-heavy services* seperti *streaming token* LLM atau orkestrasi agen). Gunakan *Django* (atau *Django Ninja* untuk sintaksis mirip *FastAPI* di atas *Django ORM*) apabila Anda membutuhkan panel admin dan manajemen relasi data kompleks secara instan.

---

## 📁 Struktur Folder

**FastAPI** (pengembangan dari [Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/): satu `APIRouter` per modul, di-*include* di `main.py`):

```
app/
├── main.py            # Instansiasi FastAPI, include routers, lifespan
├── api/
│   ├── deps.py        # Shared Depends() — db session, current_user, dsb
│   └── v1/
│       ├── users.py
│       └── items.py
├── models/            # SQLAlchemy models (Database Layer)
├── schemas/           # Pydantic models (Request/Response Layer)
├── services/          # Business logic terisolasi (dipanggil dari route handler)
├── core/
│   ├── config.py      # Pydantic Settings (konfigurasi env var)
│   └── security.py    # Helper JWT & password hashing
└── tests/             # Pytest integration & unit tests
```

**Django** (hasil `startproject` + `startapp`, [tutorial resmi](https://docs.djangoproject.com/en/stable/intro/tutorial01/)):

```
manage.py
config/                # paket project: settings/, urls.py, asgi.py, wsgi.py
  settings/            # base.py, dev.py, prod.py (praktik komunitas; dipilih via DJANGO_SETTINGS_MODULE)
<app>/                 # satu app per domain: models.py, views.py, urls.py, admin.py, apps.py,
                       # services.py, selectors.py, migrations/, tests/
templates/  static/
pyproject.toml  uv.lock
```

## ✍️ Konvensi Penulisan Kode

-   PEP 8, diformat dan di-lint dengan **Ruff** (konfigurasi di atas); `ruff format` menggantikan black/isort.
-   Type hints di semua fungsi publik; mypy/pyright strict di CI.
-   `snake_case` untuk modul, fungsi, variabel, field model; `PascalCase` untuk kelas; `UPPER_SNAKE_CASE` untuk konstanta dan setting.
-   Django: nama app huruf kecil dan pendek (`orders`); model singular (`Order`); argumen pertama view selalu `request`; tabel memakai default Django `<app>_<model>`.
-   Pydantic schema diberi akhiran peran: `UserCreate`, `UserUpdate`, `UserRead`.
-   Import absolut di dalam paket aplikasi, kecuali pola relatif yang sudah dipakai proyek.

---

## 💡 Pola Implementasi *FastAPI* yang Terstandardisasi

```python
from fastapi import FastAPI, Depends
from contextlib import asynccontextmanager
from pydantic import BaseModel
from sqlalchemy.ext.asyncio import AsyncSession

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: Menginisialisasi pool koneksi DB dan memuat model AI ke memori
    yield
    # Shutdown: Menutup seluruh koneksi database secara bersih
```

### Panduan Penulisan Kode *FastAPI*

1.  **Response Model:** Selalu definisikan parameter `response_model` pada dekorator rute untuk mencegah kebocoran data sensitif (seperti hash kata sandi atau status internal) ke publik.
2.  **SQLAlchemy 2.0 Async:** Gunakan tipe data `Mapped[...]` dan `mapped_column()` secara ketat untuk deklarasi model basis data. Lakukan kueri menggunakan metode `select()` asinkron secara konsisten.
3.  **Depends Injection:** Gunakan fungsi `Depends()` untuk melakukan injeksi dependensi sesi database (*database session*) dan token autentikasi (*token authentication*).

---

## 📝 Praktik Terbaik *Django* (Standar ERP / SAK EP 2025)

1.  **Zero N+1 Queries:** Selalu sertakan metode `select_related` (untuk hubungan satu-ke-satu atau kunci asing) atau `prefetch_related` (untuk hubungan banyak-ke-banyak atau kunci asing terbalik) pada kueri relasional. Batasi kueri maksimal **10** pemanggilan per permintaan HTTP (*HTTP request*).
2.  **Atomic Transactions:** Terapkan dekorator `@transaction.atomic` di tingkat lapisan layanan (*service layer*) untuk menjamin integritas transaksi multi-tabel basis data secara atomik.
3.  **Safe Migrations:** Lakukan peninjauan ulang berkas migrasi basis data sebelum dieksekusi di server produksi. Untuk migrasi data (*data migrations*), buatlah skrip pemrosesan Python khusus dan hindari penggunaan berkas mentah *JSON*.

---

## 🔐 Keamanan

-   **Django production:** `DEBUG=False`, `ALLOWED_HOSTS` eksplisit, `SECRET_KEY` dari env, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, HSTS. Jalankan `python manage.py check --deploy`.
-   **ORM dulu:** `.raw()`, `.extra()`, dan `RawSQL` hanya dengan parameter terpisah; jangan f-string ke SQL.
-   **Template:** autoescape aktif; `mark_safe`/`|safe` tidak untuk data pengguna.
-   **FastAPI:** `response_model` di setiap route (mencegah bocornya field sensitif), auth lewat dependency, CORS allowlist eksplisit, docs (`/docs`, `/redoc`) dimatikan atau dilindungi di production.
-   **Otorisasi objek:** cek kepemilikan data di service/query (mis. `filter(owner=request.user)`), bukan hanya status login.
-   Audit dependency dengan `uv audit` (lihat skill `supply-chain-security`).

## 🧪 Testing

-   pytest + `pytest-django` (Django) atau `httpx.AsyncClient`/`TestClient` (FastAPI).
-   Database test PostgreSQL sungguhan (sama major version dengan production), bukan SQLite.
-   Factory (`factory_boy`) untuk data uji; satu perilaku per test.
-   Uji jumlah query pada view kritis (`django_assert_num_queries`) untuk mencegah N+1.

---

## ❌ Hal yang Harus Dihindari dalam Pengembangan Backend Python

*   **Blocking Event Loop:** Menggunakan pustaka basis data atau pemanggil HTTP sinkron di dalam penangan asinkron `async def` *FastAPI* yang dapat mengunci seluruh alur eksekusi thread tunggal (*single-thread event loop*).
*   **Vague Business Logic inside Routes:** Menumpuk seluruh logika bisnis di dalam penangan rute (*route handler*). Penangan rute hanya bertugas menerima permintaan, memverifikasi parameter, memanggil lapisan layanan (*service layer*), dan mengembalikan respon.
*   **Requirements.txt manual:** Menginstal paket (*packages*) secara manual tanpa berkas pengunci versi (*file lock*) yang presisi. Selalu gunakan perintah `uv pip compile` atau berkas `uv.lock`.

## ✅ Verifikasi

```bash
uv run ruff check . && uv run ruff format --check .
uv run mypy .
uv run pytest
uv run python manage.py check --deploy   # Django, dengan settings production
uv audit --locked
```
