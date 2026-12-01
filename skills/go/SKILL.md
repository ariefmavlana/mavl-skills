---
name: go
description: Gunakan skill ini untuk pekerjaan Go — struktur module, HTTP API dengan net/http atau chi, akses PostgreSQL dengan pgx/sqlc, error handling, context, concurrency (goroutine, channel, errgroup), serta lint/test/vulncheck.
---

# 🐹 *Go*

## 📅 Versi Acuan (diverifikasi dari go.dev & proxy.golang.org, Desember 2026)

1.  **Go:** `1.27.4` (didukung: 1.27 dan 1.26; 1.25 sudah EOL)
2.  **Module umum:** `pgx/v5 v5.13`, `chi/v5 v5.5`, `sqlc v1.31`, `golangci-lint v2.15`, `govulncheck` (`golang.org/x/vuln v1.10`)

Tetapkan versi di `go.mod` (`go 1.27`) dan biarkan `toolchain` mengikuti kebutuhan tim.

## 📁 Struktur Folder

Mengikuti [go.dev/doc/modules/layout](https://go.dev/doc/modules/layout) untuk server:

```
cmd/<app>/main.go    ← wiring: config, dependency, start server
internal/<domain>/   ← logika bisnis, tidak bisa diimpor dari luar module
internal/platform/   ← db, http, config
migrations/
go.mod  go.sum
```
Mulai sederhana; jangan membuat layer/interface sebelum ada kebutuhan nyata. Interface didefinisikan di sisi pemakai, kecil. Mulai di `internal/` dan ekspor paket hanya bila memang dipakai module lain.

## ✍️ Konvensi Penulisan Kode

Sumber: [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) dan Effective Go.

-   Format wajib `gofmt`/`goimports`; tidak ada debat gaya.
-   Penamaan `MixedCaps`/`mixedCaps`, tanpa underscore dan tanpa ALL_CAPS (konstanta privat: `maxRetries`).
-   Initialism konsisten satu kapitalisasi: `ServeHTTP`, `userID`, `apiURL`.
-   Nama paket pendek, huruf kecil, satu kata; hindari `util`, `common`, `misc`, `types`. Hindari *stutter*: `user.Service`, bukan `user.UserService`.
-   Receiver satu–dua huruf dan konsisten (`func (s *Server)`), bukan `this`/`self`.
-   String error huruf kecil tanpa tanda baca di akhir: `errors.New("user not found")`.
-   Doc comment kalimat lengkap yang diawali nama yang didokumentasikan.
-   Nama file `snake_case.go`; test di `xxx_test.go` pada paket yang sama.

## 🧭 Prinsip

1.  **Error:** selalu ditangani, dibungkus dengan konteks `fmt.Errorf("load user %d: %w", id, err)`, diperiksa dengan `errors.Is`/`errors.As`. Tanpa `_ = err` diam-diam, tanpa `panic` untuk alur normal.
2.  **context.Context** sebagai parameter pertama untuk operasi I/O; hormati pembatalan dan timeout. Jangan menyimpan context di struct.
3.  **Concurrency:** setiap goroutine punya cara berhenti (context/close channel). Pakai `errgroup` untuk kumpulan pekerjaan paralel; `sync.Mutex` untuk state bersama. Uji dengan `-race`.
4.  Logging terstruktur dengan `log/slog`.
5.  Tanpa variabel global yang bisa berubah; dependency diteruskan eksplisit.

## 🖥️ HTTP + PostgreSQL

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", h.getUser) // pola method + path bawaan net/http

srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
}
```
-   Selalu set timeout server (tanpa timeout = rentan slowloris). Batasi body dengan `http.MaxBytesReader`.
-   Shutdown rapi dengan `srv.Shutdown(ctx)` saat menerima SIGTERM.
-   Database: `pgxpool` untuk koneksi, query terparameter (`$1`), atau `sqlc` untuk kode type-safe dari SQL. Jangan `fmt.Sprintf` untuk menyusun query.
-   Decode JSON dengan validasi eksplisit; `DisallowUnknownFields()` bila kontraknya ketat.
-   Error internal dicatat di log, klien hanya menerima pesan umum dan status code yang tepat.

## 🔐 Keamanan

-   `govulncheck ./...` di CI.
-   Commit `go.sum`; `go mod tidy` sebelum commit.
-   `crypto/rand` untuk token, bukan `math/rand`. Password dengan `bcrypt`/`argon2` (`golang.org/x/crypto`).

## 🧪 Testing

-   Table-driven test dengan `t.Run` per kasus; `t.Parallel()` bila aman.
-   HTTP handler dites dengan `httptest.NewRecorder`/`httptest.NewServer`.
-   Test integrasi database memakai PostgreSQL sungguhan (service CI atau testcontainers), bukan mock driver.
-   `go test -race` wajib lulus.

## ✅ Verifikasi

```bash
gofmt -l . && go vet ./...
golangci-lint run
go test -race ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 ./...
```
