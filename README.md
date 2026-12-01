# ⚡ MAVL Skills — Konfigurasi Claude Code

> Konfigurasi [Claude Code](https://code.claude.com) siap pakai: aturan kerja global, orkestrasi subagent, proteksi keamanan, dan skill per stack (Python, PHP/Laravel, TypeScript, Go, Rust, web, data science) beserta infrastruktur, CI/CD, dan supply-chain security.
> Struktur repo ini meniru folder `~/.claude`, jadi bisa dipakai di device mana pun (Windows, macOS, Linux) dan oleh siapa pun dengan menyalin isinya. Dibuat oleh Arief Maulana ([@ariefmavlana](https://github.com/ariefmavlana)).

> [!IMPORTANT]
> **Versi terakhir diverifikasi: Desember 2026**, langsung dari registry resmi (PyPI, npm, crates.io, go.dev, static.rust-lang.org, endoflife.date), bukan dari ingatan model.

---

## 📁 Struktur

```
mavl-skills/
├── CLAUDE.md            → ~/.claude/CLAUDE.md      aturan global (peran, disiplin, keamanan, verifikasi, hemat token)
├── settings.json        → ~/.claude/settings.json  model, proteksi secret, konfirmasi perintah berbahaya, plugin, atribusi AI dimatikan
├── agents/              → ~/.claude/agents/        subagent orkestrasi
│   ├── coder.md              implementasi sesuai brief (Sonnet)
│   ├── reviewer.md           audit fidelity, correctness, taste (Sonnet)
│   ├── security-auditor.md   audit keamanan (Opus)
│   └── test-runner.md        lint, typecheck, test → ringkasan (Haiku)
└── skills/              → ~/.claude/skills/        dimuat otomatis sesuai konteks
    ├── Orkestrasi:  brief-format, shared-score, taste-corpus, review-gate, thermo-nuclear-review
    ├── Backend:     python-django-fastapi, flask, php-laravel, node-express-prisma, go, rust, postgresql
    ├── Frontend:    web-fundamentals, typescript, typescript-react-nextjs, vue-nuxt, tailwindcss, bootstrap
    ├── Runtime:     bun
    ├── Data & AI:   python-data-science, ai-engineering-crewai
    ├── Platform:    infrastructure, ci-cd, docker-devops, vercel-cloudflare, supply-chain-security
    ├── Kualitas:    anti-slop-code, anti-slop-frontend, anti-slop-writing
    └── Proses:      authentication-security, testing-quality, engineering-fundamentals, project-bootstrap, documentations
```

---

## 🚀 Pasang di Device Baru

Prasyarat: Claude Code sudah terpasang dan `git` tersedia.

> [!WARNING]
> Perintah di bawah **menimpa** `~/.claude/CLAUDE.md` dan `~/.claude/settings.json`. Kalau file itu sudah ada (misalnya berisi API key, model, atau theme khusus device), backup dulu, salin hanya `agents/` dan `skills/`, lalu minta Claude: *"Gabungkan `~/mavl-skills/settings.json` ke `~/.claude/settings.json`: pertahankan nilai yang sudah ada, gabungkan daftar `permissions`, dan tambahkan `enabledPlugins` serta `extraKnownMarketplaces` yang belum ada."*

### Windows (PowerShell)

```powershell
git clone https://github.com/ariefmavlana/mavl-skills.git "$HOME\mavl-skills"
New-Item -ItemType Directory -Force "$HOME\.claude" | Out-Null
Copy-Item "$HOME\mavl-skills\CLAUDE.md", "$HOME\mavl-skills\settings.json" "$HOME\.claude\" -Force
Copy-Item "$HOME\mavl-skills\agents", "$HOME\mavl-skills\skills" "$HOME\.claude\" -Recurse -Force
```

### Linux / macOS

```bash
git clone https://github.com/ariefmavlana/mavl-skills.git ~/mavl-skills
mkdir -p ~/.claude
cp ~/mavl-skills/CLAUDE.md ~/mavl-skills/settings.json ~/.claude/
cp -r ~/mavl-skills/agents ~/mavl-skills/skills ~/.claude/
```

### Pakai untuk diri sendiri (fork)

1. Fork repo ini (atau clone lalu ganti `origin` ke repo Anda).
2. Edit **tiga baris personalisasi** di bagian atas `CLAUDE.md`: identitas, stack, dan bahasa jawaban. Aturan lain bersifat umum dan merujuk ke "pengguna".
3. Sesuaikan `enabledPlugins` di `settings.json` bila perlu, lalu pasang dengan perintah di atas.
4. Pengguna Claude Desktop: ubah **Settings → Claude Code → Branch prefix** dari `claude` ke `feature` agar branch sesi mengikuti konvensi `<type>/<deskripsi>`.

### Memperbarui

Jalankan `git pull` di `~/mavl-skills`, lalu ulangi perintah copy di atas.

### Cek hasilnya

Buka sesi **baru** Claude Code, lalu:
- `/context`: pastikan `CLAUDE.md` dimuat.
- `/agents`: pastikan `coder`, `reviewer`, `security-auditor`, `test-runner` muncul.
- `/plugin`: plugin di bawah terpasang otomatis dari marketplace resmi saat sesi dimulai.

---

## 🔌 Plugin (otomatis dari `settings.json`)

Semua berasal dari marketplace resmi Anthropic `claude-plugins-official`:

| Plugin | Fungsi |
| :--- | :--- |
| `superpowers` | Disiplin kerja: brainstorm → rencana → TDD → debugging sistematis → verifikasi sebelum selesai |
| `context7` | Dokumentasi library terbaru sesuai versi (mengurangi API yang salah/usang) |
| `security-guidance` | Peringatan keamanan saat edit dan review diff |
| `claude-md-management` | Audit dan perawatan `CLAUDE.md` |
| `session-report` | Laporan pemakaian token per sesi (prompt termahal, efisiensi cache) |

Kebijakan: **hanya plugin yang dipakai di semua proyek yang aktif global**, karena setiap plugin menambah konteks di setiap sesi. Plugin khusus stack dipasang per proyek.

### Plugin per proyek

Jalankan di root proyek; pilihan tersimpan di `.claude/settings.json` proyek dan ikut ter-commit.

| Stack / kebutuhan | Perintah | Prasyarat di device |
| :--- | :--- | :--- |
| Python | `claude plugin install pyright-lsp@claude-plugins-official --scope project` | `pyright-langserver` (`npm i -g pyright` atau `uv tool install pyright`) |
| TypeScript/JS | `claude plugin install typescript-lsp@claude-plugins-official --scope project` | `npm i -g typescript-language-server typescript` |
| Go | `claude plugin install gopls-lsp@claude-plugins-official --scope project` | `go install golang.org/x/tools/gopls@latest` |
| Rust | `claude plugin install rust-analyzer-lsp@claude-plugins-official --scope project` | `rustup component add rust-analyzer` |
| PHP/Laravel | `claude plugin install php-lsp@claude-plugins-official --scope project` dan `laravel-boost@claude-plugins-official` | `npm i -g intelephense`; `composer require laravel/boost --dev` |
| Vercel | `claude plugin install vercel@claude-plugins-official --scope project` | Node.js (hook plugin) |
| Cloudflare | `claude plugin install cloudflare@claude-plugins-official --scope project` | — |
| E2E browser | `claude plugin install playwright@claude-plugins-official --scope project` | Node.js (`npx`) |
| Error production | `claude plugin install sentry@claude-plugins-official --scope project` | Akun Sentry |
| Database terkelola | `neon`, `supabase`, atau `prisma` (sesuai yang dipakai) | Akun penyedia |
| Bug bounty / pentest | `claude plugin install claude-bughunter@elementalsouls --scope project` | Claude Code ≥ 2.1.324; lihat [Claude-BugHunter](#claude-bughunter) |

Tidak direkomendasikan: MCP `github` (butuh Personal Access Token; `gh` CLI sudah cukup dan lebih hemat konteks).

### Claude-BugHunter

[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) adalah plugin pihak ketiga (kode MIT, konten skill CC BY 4.0) berisi 85 skill dan 16 slash command untuk bug hunting dan red team eksternal. `settings.json` hanya mendaftarkan marketplace-nya lewat `extraKnownMarketplaces`; plugin tidak aktif sampai dipasang di sebuah proyek.

Di terminal, ambil marketplace sekali per device, lalu pasang dari root proyek:

```bash
claude plugin marketplace add "elementalsouls/Claude-BugHunter#04abf749b2d0d04ef7d5a96e14a88bd1955a721e"
claude plugin install claude-bughunter@elementalsouls --scope project
```

> [!CAUTION]
> Pakai hanya terhadap target yang Anda miliki atau yang memberi izin tertulis (program bug bounty dalam scope, kontrak pentest). Isinya mencakup payload eksploitasi dan teknik serangan.

- **Konteks:** `claude plugin details` memperkirakan sekitar 14,4 ribu token tambahan di setiap sesi. Pasang dengan `--scope project`, jangan global. Sebagian deskripsi bisa terpotong oleh `skillListingBudgetFraction`.
- **MCP HackerOne:** plugin menyertakan server MCP opsional yang butuh `python3`. Token API HackerOne bersifat opsional dan tidak boleh di-commit.
- **Versi:** dipin ke commit `04abf74` (1 Desember 2026). Untuk memperbarui, tinjau perubahan upstream, ganti SHA di `settings.json` dan di perintah di atas, lalu jalankan ulang `marketplace add`.

### Opsional di level device

- **Penghemat output command:** [rtk-ai/rtk](https://github.com/rtk-ai/rtk) memadatkan output git/test/build sebelum masuk konteks.

---

## 🎼 Cara Kerja (Orkestrasi)

```mermaid
graph LR
    A[Pengguna: permintaan] --> L[Sesi utama = LEAD]
    L -->|brief-format + shared-score| B[Brief]
    B -->|disetujui pengguna| C[coder]
    C --> G[review-gate]
    G --> T[test-runner]
    G --> R[reviewer]
    G --> S[security-auditor<br/>bila relevan]
    T & R & S --> V[Vonis + bukti → pengguna memutuskan]
```

1. Sesi utama (LEAD) memahami permintaan dan menulis brief di `docs/shared-score/<nama-task>.md`.
2. Pengguna menyetujui brief. Tidak ada eksekusi sebelum disetujui.
3. `coder` mengimplementasikan sesuai brief.
4. `review-gate` menjalankan `test-runner`, `reviewer`, dan `security-auditor` (bila relevan) secara paralel, memverifikasi temuan, lalu memberi vonis `SIAP` / `PERLU PERBAIKAN` / `TIDAK BISA DIVERIFIKASI`.
5. Untuk merge atau rilis besar, minta mode `thermo-nuclear-review`.

Tugas kecil dikerjakan langsung tanpa subagent, karena delegasi juga memakan token.

---

## 🧭 Uji Pemanggilan

Skill dan agent dipilih Claude dari deskripsinya, jadi tidak terjamin. Uji di sesi baru; kalau yang diharapkan tidak muncul, sebut namanya di prompt (`/nama-skill`) atau perjelas deskripsinya.

| Contoh prompt | Yang diharapkan terpanggil |
| :--- | :--- |
| "Endpoint login saya mengembalikan 500, cari penyebabnya" | `systematic-debugging`, `authentication-security` |
| "Buatkan halaman pricing di Next.js" | `typescript-react-nextjs`, `anti-slop-frontend` |
| "Tambah kolom `status` di tabel orders tanpa downtime" | `postgresql` |
| "Rapikan README ini" | `anti-slop-writing`, `documentations` |
| "Siapkan CI untuk proyek Laravel" | `ci-cd`, `php-laravel` |
| "Tambah package untuk parsing CSV" | `supply-chain-security` |
| "/review-gate" | `test-runner`, `reviewer`, dan `security-auditor` bila relevan |

`/context` dan `/doctor` menunjukkan pemakaian konteks daftar skill. `skillListingBudgetFraction` di `settings.json` diset `0.02` (default `0.01`) agar deskripsi skill tidak terpotong.

---

## 📐 Standar Skill

Setiap skill stack memakai bagian yang sama, sehingga Claude selalu menemukan informasi di tempat yang sama:

`📅 Versi Acuan` → `📁 Struktur Folder` → `✍️ Konvensi Penulisan Kode` → (bagian topik) → `🔐 Keamanan` → `🧪 Testing` → `✅ Verifikasi`

Versi selalu ditulis beserta sumber dan bulan verifikasinya. Aturan yang berlaku lintas stack (CI/CD, infrastruktur, supply chain) hanya ditulis di skill masing-masing dan dirujuk dari skill lain, tidak disalin.

---

## 💡 Kebiasaan Hemat Token & Hasil Tepat

- Mode **opusplan** (diatur di `settings.json`): Opus saat Plan mode, Sonnet saat eksekusi. Ganti kapan saja dengan `/model`.
- **Plan mode** (Shift+Tab) untuk perubahan besar: rencana disetujui dulu, baru kode ditulis.
- `/clear` setiap ganti tugas; `/compact <fokus>` kalau sesi panjang; `/context` dan `/usage` untuk melihat pemakaian.
- Prompt yang efektif menyebut **file mana**, **hasil yang diharapkan**, dan **cara verifikasinya**.
- Setelah dua kali koreksi gagal, `/clear` lalu tulis ulang prompt dengan konteks yang lebih jelas.
- `CLAUDE.md` proyek: jalankan `/init`, lalu pangkas hingga hanya berisi hal yang tidak bisa dibaca dari kode.

---

## 🔐 Keamanan Repo Ini

- Lisensi: [MIT](LICENSE).
- Repo ini **publik**. Jangan pernah meng-commit API key, token, connection string, atau dokumen klien.
- Konfigurasi MCP yang butuh key: simpan di device masing-masing (`claude mcp add ... --scope user`) dan isi key dari environment variable.

---

## ⚠️ Pemeliharaan Berkala

Audit setiap 2–3 bulan dengan meminta Claude: *"Cek versi stabil terbaru [framework] dari registry resmi, lalu perbarui bagian versi acuan di SKILL.md terkait."* Jangan biarkan versi ditebak dari ingatan model.
