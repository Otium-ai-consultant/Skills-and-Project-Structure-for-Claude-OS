# Troubleshooting

Panduan mengatasi kendala saat install atau memakai paket ini. **Untuk Claude Code:** kalau user melapor gejala di bawah, cocokkan, jalankan solusinya langkah demi langkah, lalu lanjutkan dari langkah yang tadi macet. Jelaskan tanpa istilah teknis.

## Saat install

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| `git: command not found` saat clone | Git belum terpasang | Mac: jalankan `xcode-select --install` (klik Install di popup). Windows: `winget install --id Git.Git`, lalu tutup-buka lagi aplikasi. Alternatif tanpa git: download ZIP repo dari GitHub (tombol Code → Download ZIP), lanjutkan dari file zip |
| Clone gagal / timeout | Jaringan atau proxy | Coba ulang sekali. Masih gagal → pakai jalur ZIP di atas |
| `Permission denied` saat copy ke `~/.claude/skills/` | Folder global tidak bisa ditulis | JANGAN pakai sudo. Pindah ke rencana B: buat `.claude/skills/` di dalam folder Claude OS ini, copy semua skill ke situ. Skill tetap jalan, hanya terbatas di folder ini |
| Folder `~/.claude` tidak ada | Claude Code belum pernah dipakai / beda user | Pastikan Claude Code pernah login & dipakai sekali (`claude --version` lalu buka sesi). Kalau tetap tidak ada, pakai rencana B (project-level) |
| Di Windows `~/.claude` tidak ketemu | Path Windows berbeda | Lokasinya `%USERPROFILE%\.claude\skills` (contoh `C:\Users\NAMA\.claude\skills`). Di PowerShell, `~` biasanya tetap jalan |
| Ada skill dengan nama sama sudah terpasang | Pernah install versi lama / skill lain | Tanya user: timpa (update) atau lewati. Kalau ragu, backup dulu: rename folder lama jadi `NAMA-backup` |
| CLAUDE.md lama tidak ketemu saat mau backup | Install Claude OS-nya tidak standar | Tidak apa-apa — langsung pasang `templates/CLAUDE.md` sebagai CLAUDE.md baru, catat di bagian D (Decisions) bahwa tidak ada file lama |

## Setelah install — skill tidak jalan

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Skill tidak muncul / trigger tidak menyala | Sesi lama belum memuat skill baru | Tutup sesi Claude Code, buka sesi BARU di folder yang sama. Skill dimuat saat sesi dimulai |
| Masih tidak muncul di sesi baru | Salah lokasi copy | Cek isi `~/.claude/skills/` (atau `.claude/skills/` di folder ini): harus ada 11 folder, masing-masing berisi `SKILL.md` langsung di dalamnya (BUKAN `skills/onboard/onboard/SKILL.md` dobel folder) |
| `/onboard` tidak dikenali | Sama seperti di atas | Restart sesi; kalau tetap, cek folder `onboard/SKILL.md` ada dan frontmatter `name: onboard` utuh |
| Skill nyala dobel / bentrok | Terpasang di global DAN project-level | Pilih satu: hapus salinan di `.claude/skills/` project (kalau global sudah jalan), atau sebaliknya |
| Claude tidak mengikuti aturan CLAUDE.md | Sesi dibuka di folder yang salah | Pastikan Claude Code dibuka DI folder Claude OS (yang ada CLAUDE.md barunya), bukan folder induknya |

## Obsidian (opsional)

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Server obsidian terdaftar tapi tidak terjangkau | Aplikasi Obsidian tertutup | Buka aplikasi Obsidian — plugin Local REST API hanya hidup selama aplikasinya jalan |
| Connection refused port 27123 | Server HTTP belum diaktifkan | Settings plugin Local REST API → nyalakan "Enable Non-encrypted (HTTP) Server" |
| Error sertifikat | Terpakai port HTTPS 27124 (self-signed) | Pindah ke HTTP 27123, atau tambah `--env OBSIDIAN_VERIFY_SSL=false` saat `claude mcp add` |
| API key hilang/bocor | — | Settings plugin → regenerate key → daftar ulang MCP dengan key baru |

## Dashboard Claude OS (bawaan Jack)

Masalah dashboard (`bun run dev` error, halaman kosong, tools tidak terdeteksi) **bukan urusan paket ini** — ikuti README Claude OS bawaan (`CLAUDE-jack-original.md` masih ada di folder ini sebagai referensi). Dua yang paling sering: tools tidak terdeteksi = `bun run setup` belum dijalankan; dashboard kosong = jalankan `bun run setup` dulu baru `bun run dev`.

## Masih mentok?

Minta Claude merangkum: gejala + langkah yang sudah dicoba + pesan error persisnya — lalu kirim ke **eric@otium.consulting**. Jangan lanjut menebak-nebak kalau langkahnya menyentuh penghapusan file.
