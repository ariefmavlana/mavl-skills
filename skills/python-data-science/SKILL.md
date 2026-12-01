---
name: python-data-science
description: Gunakan skill ini untuk pekerjaan data science dan analisis di Python — eksplorasi data dengan pandas/Polars/DuckDB, notebook (Jupyter/marimo), visualisasi, machine learning dengan scikit-learn, evaluasi model, dan reproduktibilitas eksperimen.
---

# 📊 *Python Data Science*

## 📅 Versi Acuan (diverifikasi dari PyPI, Desember 2026)

1.  **pandas:** `3.1.2` · **Polars:** `2.2.0` · **NumPy:** `2.5.5` · **DuckDB:** `2.0.1`
2.  **scikit-learn:** `1.9.1` · **matplotlib:** `3.11.2`
3.  **JupyterLab:** `4.6.6` · **marimo:** `0.26.0`
4.  Python mengikuti baseline di skill `python-django-fastapi`; kelola dengan `uv`.

## 📁 Struktur Folder

Diringkas dari [Cookiecutter Data Science v2](https://cookiecutter-data-science.drivendata.org/):

```
data/raw/         ← data asli, read-only, TIDAK di-commit (.gitignore)
data/processed/   ← hasil olahan, bisa dibuat ulang dari script
notebooks/        ← eksplorasi; logika yang stabil dipindah ke src/
src/<paket>/      ← fungsi yang bisa dites
reports/          ← figur & ringkasan final
pyproject.toml + uv.lock
```

## ✍️ Konvensi Penulisan Kode

-   Konvensi Python mengikuti skill `python-django-fastapi` (Ruff, type hints, snake_case).
-   Notebook diberi nomor dan inisial/topik: `01-eda-sales.ipynb`, `02-feature-engineering.ipynb`.
-   Fungsi yang dipakai lebih dari satu notebook dipindah ke `src/<paket>/` (mis. `dataset.py`, `features.py`, `modeling/train.py`).
-   Nama kolom DataFrame snake_case; konstanta (path, seed) di `config.py`.

## 🧭 Prinsip

1.  **Reproduktibel:** dependency terkunci (`uv.lock`), seed acak eksplisit (`random_state=42`), path relatif dari root proyek, data mentah tidak pernah ditimpa.
2.  **Notebook:** jalankan "Restart & Run All" sebelum dibagikan; hapus output sebelum commit (`nbstripout`) atau pakai marimo (file `.py`, diff bersih). Notebook untuk eksplorasi, bukan untuk pipeline produksi.
3.  **pandas 3:** *Copy-on-Write* adalah perilaku default, jadi *chained assignment* (`df[df.a > 0]["b"] = 1`) tidak mengubah `df`. Pakai `df.loc[df.a > 0, "b"] = 1`. Kolom teks default memakai dtype string khusus, bukan `object`.
4.  **Pilih alat sesuai ukuran data:** pandas untuk data yang muat di memori; Polars (`scan_parquet` + lazy) atau DuckDB (SQL langsung di file Parquet) untuk data besar.
5.  **Format:** Parquet untuk data olahan (tipe terjaga, cepat), CSV hanya untuk pertukaran.
6.  **Vektorisasi**, hindari `iterrows()`/loop per baris.

## 🤖 Machine Learning yang Benar

-   **Split dulu, baru preprocessing.** Fit scaler/encoder/imputer hanya pada data train, lewat `Pipeline` + `ColumnTransformer`, untuk mencegah *data leakage*.
-   Data time series: split berdasarkan waktu (`TimeSeriesSplit`), bukan acak.
-   Bandingkan dengan baseline sederhana (`DummyClassifier`/`DummyRegressor`) sebelum mengklaim model bagus.
-   Metrik sesuai masalah: data tidak seimbang → precision/recall/F1/PR-AUC, bukan accuracy saja. Laporkan hasil cross-validation (mean ± std).
-   Test set disentuh sekali di akhir.

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.linear_model import LogisticRegression

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)
pre = ColumnTransformer([("num", StandardScaler(), num_cols),
                         ("cat", OneHotEncoder(handle_unknown="ignore"), cat_cols)])
model = Pipeline([("pre", pre), ("clf", LogisticRegression(max_iter=1000))])
scores = cross_val_score(model, X_train, y_train, cv=5, scoring="f1")
```

## 🔐 Keamanan

-   Jangan commit data berisi PII atau kredensial database; koneksi lewat env var.
-   Anonimkan atau agregasi sebelum membagikan notebook/figur.
-   Jangan `pickle.load` file dari sumber tak tepercaya (eksekusi kode); untuk model sklearn yang dibagikan, pertimbangkan `skops`.

## 🧪 Testing

-   pytest untuk fungsi di `src/` (transformasi data, fitur) dengan DataFrame kecil buatan.
-   Validasi skema data saat load (tipe kolom, rentang nilai, null), mis. dengan pandera atau assertion eksplisit.

## ✅ Verifikasi

```bash
uv run ruff check . && uv run pytest     # fungsi di src/ punya test
uv run jupyter nbconvert --to notebook --execute notebooks/<nama>.ipynb --output /tmp/check.ipynb
```
