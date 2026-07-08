---
name: python-django-fastapi
description: Gunakan skill ini untuk pekerjaan Python backend — membuat atau mengubah endpoint FastAPI, model/view Django, schema Pydantic, dependency injection, background task, autentikasi, tooling (uv/Ruff), atau memutuskan Django vs FastAPI untuk sebuah service baru.
---

# 🐍 Python Backend — Django & FastAPI

## 📅 Versi & Tooling Acuan (Juli 2026)

*   **Python:** `3.13` / `3.14` Baseline (stabil untuk proyek baru)
*   **FastAPI:** `0.139.0` (selalu pin range `>=0.139.x,<0.140.0`)
*   **Django:** `5.2.16 LTS` Baseline

### 🛠️ Standar Toolchain Modern
Gunakan tool modern berbasis Rust untuk performa dan reproduktibilitas:
*   **Package & Environment Manager:** `uv` (menggantikan kombinasi `pip`, `venv`, `poetry`, dan `pip-tools` secara terpadu).
*   **Linter & Formatter:** `Ruff` (menggantikan `black`, `flake8`, `isort`, dan `pyupgrade` secara instan).
*   **Type Checker:** `mypy` atau `pyright` untuk verifikasi tipe statis.

```toml
# pyproject.toml — Baseline Tooling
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

## 📊 Kapan Memilih Django vs FastAPI?

| Fitur / Parameter | Django | FastAPI |
| :--- | :--- | :--- |
| **Arsitektur** | *Batteries Included* (Auth, Admin, ORM bawaan) | *Microframework* (Minimalis, modular) |
| **Model Eksekusi** | Sinkron (Sync) default (dukungan async parsial) | Asinkron (Async/Await) Native |
| **Validasi Data** | Django Forms / DRF Serializers | Pydantic v2 (Fast & Type-safe) |
| **Cocok Untuk** | Aplikasi monolitik, admin panel berat, SaaS relasional | API murni, AI/LLM microservices, RAG, orkestrasi agent |

> [!TIP]
> **Rekomendasi:** Default ke **FastAPI** jika Anda membuat layanan AI-heavy (mis. agentic workflow, streaming token LLM, microservices). Gunakan **Django** (atau **Django Ninja** untuk sintaks mirip FastAPI di atas Django ORM) jika memerlukan panel admin dan manajemen relasi data kompleks secara instan.

---

## 📁 Struktur Proyek FastAPI yang Direkomendasikan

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

---

## 💡 Pola FastAPI Terbaik

```python
from fastapi import FastAPI, Depends
from contextlib import asynccontextmanager
from pydantic import BaseModel
from sqlalchemy.ext.asyncio import AsyncSession

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: Buka pool koneksi DB, load model AI ke RAM, dsb.
    yield
    # Shutdown: Tutup koneksi secara bersih

app = FastAPI(lifespan=lifespan)

class ItemCreate(BaseModel):
    name: str
    price: float

@app.post("/items", response_model=ItemRead, status_code=201)
async def create_item(
    item: ItemCreate,
    session: AsyncSession = Depends(get_session),
    current_user: User = Depends(get_current_user),
):
    # Logika bisnis diletakkan di service layer
    return await item_service.create(session, item, owner=current_user)
```

> [!IMPORTANT]
> *   **Response Model:** Selalu definisikan `response_model` untuk mencegah kebocoran data sensitif (seperti password hash atau status internal) ke publik.
> *   **SQLAlchemy 2.0 Async:** Gunakan tipe data `Mapped[...]` dan `mapped_column()` untuk deklarasi model. Lakukan query menggunakan `select()` asinkron secara konsisten.
> *   **Depends Injection:** Gunakan `Depends()` untuk injeksi database session dan token authentication.

---

## 📝 Praktik Terbaik Django (SAK EP / ERP Standard)

*   **Zero N+1 Queries:** Selalu sertakan `select_related` (FK/OneToOne) atau `prefetch_related` (M2M/Reverse FK) pada query relasional. Batasi query maksimal **10** per request.
*   **Atomic Transactions:** Gunakan `@transaction.atomic` di tingkat service layer untuk memastikan operasi database multi-tabel bersifat atomik.
*   **Safe Migrations:** Tinjau kembali file migrasi sebelum melakukan apply. Untuk data migrations, buat script python khusus, jangan gunakan data fixtures JSON.

---

## ❌ Hal yang Harus Dihindari

*   **Blocking Event Loop:** Menggunakan library database/HTTP sinkron di dalam handler `async def` FastAPI. Hal ini akan mengunci seluruh event loop single-thread.
*   **Vague Business Logic inside Routes:** Menumpuk seluruh logika bisnis di dalam route handler. Route handler hanya bertugas menerima request, memanggil service layer, dan mengembalikan response.
*   **Requirements.txt manual:** Menginstal package secara manual tanpa file lock yang presisi. Selalu gunakan `uv pip compile` atau `uv.lock`.
