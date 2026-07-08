---
name: python-django-fastapi
description: Gunakan skill ini untuk pekerjaan Python backend — membuat atau mengubah endpoint FastAPI, model/view Django, schema Pydantic, dependency injection, background task, autentikasi, tooling (uv/Ruff), atau memutuskan Django vs FastAPI untuk sebuah service baru.
---

# Python Backend — Django & FastAPI

## Versi & tooling acuan

Per Juli 2026: **Python 3.13/3.14** baseline aman untuk project baru. **FastAPI 0.139.0** (selalu pin range `>=0.139.x,<0.140.0`). **Django 5.2.16 LTS** baseline wajar untuk project baru.

**Tooling standar 2026**: `uv` sudah menggantikan kombinasi `pip` + `venv` + `poetry` di kebanyakan project baru — satu tool untuk dependency resolution, virtualenv, dan menjalankan script (`uv run`, `uv sync`, `uv add`). `Ruff` menggantikan `black` + `flake8` + `isort` sekaligus (linting + formatting dalam satu binary Rust, jauh lebih cepat). `mypy` (atau `pyright`) tetap dipakai untuk static type checking di atas type hint. Jangan sarankan setup lama (`pip install` manual + `black` + `flake8` terpisah) untuk project baru kecuali project existing memang sudah pakai itu.

```toml
# pyproject.toml — baseline tooling
[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.mypy]
strict = true
python_version = "3.13"
```

Cek `pip index versions fastapi` / PyPI langsung sebelum pin versi final di project nyata.

## Kapan pilih Django vs FastAPI

- **Django**: aplikasi full-stack dengan admin panel, banyak model relasional, butuh auth/permission siap pakai, tim butuh "batteries included" dan konsistensi jangka panjang. ORM-nya sinkron secara default — untuk beban I/O-bound berat (banyak panggilan paralel ke API eksternal/LLM), ini jadi limitasi.
- **FastAPI**: API murni, khususnya service I/O-bound (RAG backend, orkestrasi LLM, agentic service) — satu worker bisa handle banyak request concurrent saat menunggu I/O.
- Ragu dan servicenya AI-heavy → **default ke FastAPI**. Butuh admin panel + auth siap pakai → **Django**.
- Untuk API di dalam ekosistem Django yang sudah ada: Django REST Framework tetap pilihan wajar (matang, banyak plugin permission/pagination/throttling siap pakai); untuk API baru yang lebih ringan/typed-first tanpa beban Django penuh, **Django Ninja** (gaya FastAPI di atas Django ORM) adalah alternatif yang makin umum dipakai.

## FastAPI — struktur project

```
app/
├── main.py            # instantiate FastAPI, include routers, lifespan
├── api/
│   ├── deps.py        # shared Depends() — db session, current_user, dsb
│   └── v1/
│       ├── users.py
│       └── items.py
├── models/            # SQLAlchemy models (DB layer)
├── schemas/           # Pydantic models (request/response layer) — TERPISAH dari models/
├── services/          # business logic, dipanggil dari route handler
├── core/
│   ├── config.py      # Pydantic Settings, baca dari env
│   └── security.py    # JWT/password hashing helper
└── tests/
```

## FastAPI — pola yang direkomendasikan

```python
from fastapi import FastAPI, Depends
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup: buka connection pool, load model, dsb
    yield
    # shutdown: tutup koneksi dengan bersih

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
    return await item_service.create(session, item, owner=current_user)
```

- Selalu definisikan request/response body dengan **Pydantic v2** model — jangan terima `dict` mentah untuk payload penting. Response model (`response_model=`) memastikan field internal (password hash, dsb) tidak pernah bocor ke response walau modelnya dipakai ulang.
- Gunakan **dependency injection** (`Depends`) untuk DB session, auth, config — bukan global variable atau import langsung di dalam handler. Gunakan `lifespan` context manager untuk startup/shutdown (bukan event `@app.on_event("startup")` yang deprecated).
- Akses database: **SQLAlchemy 2.0 (async style, `AsyncSession`)** + driver async (`asyncpg`) adalah pasangan paling umum; kombinasikan dengan **Alembic** untuk migration. Definisikan model dengan `Mapped[...]`/`mapped_column()` (gaya SQLAlchemy 2.0), bukan `Column()` gaya 1.x.
- Gunakan `async def` untuk handler yang I/O (DB, HTTP call keluar, LLM call). Untuk kode CPU-bound murni, `def` biasa tetap jalan (FastAPI otomatis run di thread pool) — jangan paksa semua jadi async kalau tidak ada I/O.
- Background task ringan: `BackgroundTasks` bawaan FastAPI. Untuk task berat/butuh retry/scheduling (kirim email massal, proses file besar, job LLM lama) → **Celery** (dengan Redis/RabbitMQ sebagai broker) atau **arq**, jangan jalankan di dalam request-response cycle.
- Streaming response dari LLM: `StreamingResponse` atau dukungan native Server-Sent Events FastAPI.
- Manfaatkan OpenAPI docs otomatis (`/docs`, `/redoc`) — jangan menulis dokumentasi API manual terpisah kalau schema Pydantic sudah mendeskripsikannya.

## Django — pola yang direkomendasikan

- `django-environ`/`python-decouple` untuk config, jangan hardcode secret.
- Model: selalu definisikan `__str__`, gunakan `Meta.indexes` eksplisit untuk kolom yang sering di-filter/order, hindari N+1 dengan `select_related` (relasi FK/OneToOne) dan `prefetch_related` (relasi M2M/reverse FK).
- Django 5.2 punya type stubs resmi yang lebih baik — manfaatkan untuk type checking ORM, jangan matikan type checking di area model.
- Async view didukung, tapi ORM inti tetap sinkron secara default — jangan campur async view dengan ORM call sinkron tanpa `sync_to_async`, ini gotcha paling umum saat tim mulai eksperimen async di Django.
- Gunakan Django REST Framework/Django Ninja hanya kalau memang butuh API di dalam project Django yang sama; untuk API terpisah yang AI-heavy, pertimbangkan FastAPI sebagai service terpisah.
- Migration: selalu review `makemigrations` output sebelum apply — auto-generate kadang salah interpretasi rename vs drop+create kolom.

## Pydantic v2 — hal wajib

- `model_config = ConfigDict(...)`, bukan class `Config` lama (gaya v1).
- Validator: `@field_validator`/`@model_validator`, bukan `@validator` (deprecated).
- Untuk config aplikasi, gunakan `pydantic-settings` (`BaseSettings`) agar env var otomatis divalidasi & typed saat startup, bukan diakses manual lewat `os.environ.get()` tersebar di banyak file.

## Testing

- **pytest** + `pytest-asyncio` untuk test async endpoint FastAPI; gunakan `httpx.AsyncClient` (bukan `TestClient` sinkron lama) untuk memanggil endpoint async secara realistis.
- Test database terpisah dari development database; gunakan transaction rollback per test (fixture `pytest` yang membungkus tiap test dalam transaction lalu rollback) untuk isolasi cepat tanpa perlu recreate schema tiap test.
- Django: `pytest-django` di atas pytest umumnya lebih ergonomis daripada `TestCase` bawaan Django untuk project baru, tapi keduanya valid — ikuti konvensi project yang sudah ada.

## Jebakan umum

- Endpoint FastAPI `async def` yang di dalamnya memanggil driver DB **sinkron** (mis. `psycopg2` biasa) — memblokir event loop dan menghilangkan seluruh manfaat async.
- Lupa pin range versi FastAPI karena masih `0.x` — minor release bisa membawa breaking change.
- Business logic menumpuk di route handler — pisahkan ke service/repository layer begitu logic lebih dari beberapa baris.
- Circular import antara model Pydantic (schema) dan model SQLAlchemy/Django (DB) karena tidak dipisah jelas — selalu dua layer terpisah dengan mapping eksplisit di antaranya.
- Menjalankan task berat (kirim ratusan email, proses file besar) langsung di dalam request handler tanpa background task/queue — bikin request timeout dan blocking worker.

## Hindari

- Menyarankan Flask untuk API baru yang butuh validasi tipe kuat — kecuali requirement memang sesederhana satu webhook.
- `@validator` Pydantic v1 style di project yang sudah pakai Pydantic v2.
- Query Django ORM di dalam loop (classic N+1) — selalu tunjukkan versi `select_related`/`prefetch_related`-nya sebagai alternatif.
- `pip install` + `requirements.txt` manual tanpa lock file untuk project baru — pakai `uv` dengan `uv.lock` supaya build reproducible.
