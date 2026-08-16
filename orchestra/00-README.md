# Cara Pasang di Antigravity IDE

## 1. Salin folder

Salin seluruh folder `.agents/` ini ke root workspace proyekmu (folder yang
sama dengan tempat kamu biasa buka Antigravity IDE untuk proyek itu). Path
resminya:

```
<root-workspace-kamu>/.agents/agents/lead.md
<root-workspace-kamu>/.agents/agents/coder.md
<root-workspace-kamu>/.agents/agents/coder-pro.md
<root-workspace-kamu>/.agents/agents/reviewer.md
<root-workspace-kamu>/.agents/skills/shared-score/SKILL.md
<root-workspace-kamu>/.agents/skills/brief-format/SKILL.md
<root-workspace-kamu>/.agents/skills/taste-corpus/SKILL.md
<root-workspace-kamu>/.agents/skills/thermo-nuclear-review/SKILL.md
<root-workspace-kamu>/.agents/mcp_config.json
```

Kalau kamu mau agent-agent ini tersedia di SEMUA proyek (bukan cuma satu
workspace), taruh `agents/` dan `skills/` di `~/.gemini/config/agents/` dan
`~/.gemini/config/skills/` sebagai gantinya.

## 2. Soal mcp_config.json - baca ini dulu sebelum diisi

Kamu bilang context7, postgres, git, dan graphyfi sudah kepasang. Kemungkinan
besar itu sudah terdaftar di config GLOBAL kamu (`~/.gemini/config/mcp_config.json`),
bukan di workspace ini. Kalau memang begitu, **kamu tidak perlu isi file
`mcp_config.json` di paket ini sama sekali** - hapus saja atau biarkan kosong
`{"mcpServers": {}}`, karena server yang sudah terdaftar global otomatis
kebaca oleh semua workspace.

File `mcp_config.json` di paket ini cuma perlu diisi kalau kamu mau salah satu
dari keempat server itu SCOPED khusus ke proyek ini saja (beda config/koneksi
dari proyek lain). Kalau begitu, isi command/args-nya persis seperti yang ada
di config globalmu sekarang - buka `~/.gemini/config/mcp_config.json` untuk
lihat formatnya, lalu copy entry yang relevan ke sini.

## 3. Yang WAJIB kamu verifikasi manual (aku sengaja tidak menebak ini)

Di tiap file agent (`lead.md`, `coder.md`, `coder-pro.md`, `reviewer.md`),
ada komentar di bagian `tools:` yang bilang "tambahkan nama tool MCP di sini".
Aku sengaja tidak isi nama tool context7/postgres/git/graphyfi secara pasti,
karena format nama tool MCP di frontmatter `tools:` bisa beda tergantung versi
Antigravity yang kamu pakai, dan aku tidak mau menebak lalu ternyata salah.

Cara cek yang benar: buka Agent Manager di Antigravity, lihat Tool Picker
untuk masing-masing MCP server yang sudah kamu pasang, catat nama tool persis
seperti yang muncul di situ, baru masukkan ke `tools:` di file agent yang
relevan. Ini satu-satunya langkah manual yang tersisa - selebihnya sudah siap
pakai.

## 4. Urutan pemakaian

1. Mulai task baru dengan memanggil agent `lead` (bisa langsung sebagai main
   agent karena `mainAgent: true`). LEAD akan baca codebase lewat graphyfi,
   cek context7 kalau perlu, lalu tulis brief ke `docs/shared-score/<nama-task>.md`.
2. Konfirmasi brief itu ke LEAD sebelum lanjut - ini fermata point pertama.
3. Delegasikan ke `coder` untuk implementasi first-pass sesuai brief.
4. Delegasikan ke `coder-pro` untuk harmonisasi taste dan idiom.
5. Delegasikan ke `reviewer` untuk audit tiga lapis (fidelity, korektnes,
   taste). Minta mode `thermo-nuclear-review` eksplisit kalau ini fermata
   besar (menjelang merge/rilis).
6. Isi `taste-corpus` setiap kali kamu meralat hasil CODER PRO karena alasan
   rasa, bukan fungsi - ini yang bikin instrumen makin ngerti fraseering-mu
   dari waktu ke waktu.
