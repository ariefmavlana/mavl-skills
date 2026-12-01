---
name: flask
description: Gunakan skill ini untuk pekerjaan Flask — membuat atau mengubah route/blueprint, app factory, konfigurasi, Flask-SQLAlchemy, form dan CSRF (Flask-WTF), autentikasi session, testing, atau deploy Flask ke produksi.
---

# 🧪 *Flask*

## 📅 Versi Acuan (diverifikasi dari PyPI, Desember 2026)

1.  **Flask:** `3.1.3` (Python `>=3.9`; ikuti baseline Python di skill `python-django-fastapi`)
2.  **Flask-SQLAlchemy:** `3.1.1` (di atas SQLAlchemy `2.x`)
3.  **Flask-WTF:** `1.3.0`

**Kapan Flask:** aplikasi kecil–menengah, server-rendered Jinja, atau layanan sederhana. Untuk API async/AI pilih FastAPI; untuk aplikasi besar dengan admin pilih Django.

## 📁 Struktur Folder

Berdasarkan [tutorial resmi Flask](https://flask.palletsprojects.com/en/stable/tutorial/layout/), dengan app factory dan blueprint per domain:

```
app/
  __init__.py        ← create_app()
  config.py  extensions.py
  users/             ← satu blueprint per domain
    __init__.py  routes.py  models.py  forms.py  services.py
  templates/<domain>/  static/
migrations/
tests/  conftest.py  test_*.py
pyproject.toml  uv.lock
```
Folder `instance/` (konfigurasi lokal) tidak di-commit.

## ✍️ Konvensi Penulisan Kode

-   PEP 8, diformat dan di-lint dengan Ruff (konfigurasi sama dengan skill `python-django-fastapi`).
-   Type hints pada semua fungsi publik; `snake_case` untuk modul/fungsi, `PascalCase` untuk kelas.
-   Nama blueprint = nama domain (`users`), endpoint dirujuk dengan `url_for("users.detail", ...)`, bukan URL hard-coded.
-   Route tipis; logika bisnis di `services.py` agar bisa dites tanpa request.

## 🏗️ App Factory + Blueprint

```python
# app/__init__.py
from flask import Flask
from .extensions import db, csrf
from .config import Config

def create_app(config: type[Config] = Config) -> Flask:
    app = Flask(__name__)
    app.config.from_object(config)
    db.init_app(app)
    csrf.init_app(app)
    from .users.routes import bp as users_bp
    app.register_blueprint(users_bp, url_prefix="/users")
    return app
```

-   Satu blueprint per domain. Tanpa objek `app` global yang diimpor modul lain (hindari circular import).
-   Konfigurasi dari environment variable; `SECRET_KEY` wajib dari env, aplikasi gagal start bila kosong.

## 🗄️ Database (SQLAlchemy 2.x style)

```python
user = db.session.execute(db.select(User).filter_by(email=email)).scalar_one_or_none()
users = db.paginate(db.select(User).order_by(User.id), per_page=20)
```
-   Hindari gaya lama `User.query...` di kode baru. Jangan menyusun SQL dari string; `text()` hanya dengan parameter bind.
-   Migrasi dengan Flask-Migrate (Alembic); review file migrasi yang di-generate sebelum dijalankan.

## 🔐 Keamanan

-   **CSRF:** `CSRFProtect` aktif global. Endpoint API berbasis token yang dikecualikan harus disebut eksplisit.
-   **Cookie session:** `SESSION_COOKIE_SECURE=True`, `SESSION_COOKIE_HTTPONLY=True`, `SESSION_COOKIE_SAMESITE="Lax"` di produksi.
-   **XSS:** Jinja autoescape aktif; jangan pakai `|safe` atau `Markup()` pada data pengguna.
-   **Validasi input:** WTForms untuk form, Pydantic/marshmallow untuk JSON. Jangan memakai `request.form[...]` mentah ke database.
-   **Password:** `werkzeug.security.generate_password_hash` (atau argon2), tidak pernah disimpan plaintext.
-   **Debug:** `debug=True` / `flask run --debug` hanya untuk lokal; debugger Werkzeug di produksi berarti eksekusi kode jarak jauh.
-   Rate limit pada login/reset (mis. Flask-Limiter).

## 🚀 Produksi

-   Jalankan dengan WSGI server (`gunicorn "app:create_app()"`), bukan `flask run`.
-   Di belakang proxy: `werkzeug.middleware.proxy_fix.ProxyFix` dengan jumlah hop yang benar.

## 🧪 Testing

-   Fixture `app`/`client` dari app factory dengan `TestConfig` (database terpisah, `WTF_CSRF_ENABLED=False` hanya di test).
-   Test route lewat `client.get/post`, test service langsung.

## ✅ Verifikasi

```python
# tests/conftest.py
import pytest
from app import create_app
from app.config import TestConfig

@pytest.fixture
def client():
    app = create_app(TestConfig)
    with app.app_context():
        yield app.test_client()
```
```bash
uv run ruff check . && uv run pytest
```
