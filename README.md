# Skills and Project Structure for Claude OS

**By OTIUM** (otium.consulting) — untuk kamu yang sudah meng-install **Claude OS by Jack Roberts** dan dashboardnya masih "kosong": paket ini menambahkan **11 skill kerja harian** + **struktur memory yang rapi** ke Claude OS-mu. Kamu tidak perlu paham koding — Claude yang memasang semuanya.

## Apa yang kamu dapat

**11 skill** (terpasang ke `~/.claude/skills/`, aktif di semua sesi Claude Code):

| Skill | Fungsi | Contoh trigger |
|---|---|---|
| onboard | Wawancara profil — Claude jadi kenal kamu | `/onboard` |
| get-to-know-me | 3 pertanyaan sekali jalan, makin lama makin kenal | "tanya aku 3 hal" |
| wiki | Knowledge base yang dirawat AI — pola "LLM Wiki"-nya Karpathy | "ingest this" · "tanya wiki" |
| capture | Rapikan pikiran/file ke tempat yang benar | "capture this" |
| gcal-manager | Event dari obrolan → Google Calendar | "masukin ke calendar" |
| session-handoff | Ringkasan terstruktur akhir sesi | "session handoff" |
| copywriter | Copy dalam suara manusiamu | "tulisin caption" |
| humanizer | Hapus ciri tulisan AI | "humanize" |
| house-style | Brand kit → dokumen branded konsisten | "bikin kop surat" |
| level-up | Satu automasi baru per minggu (3Ms) | "level up" |
| skill-creator | Bikin skill-mu sendiri | "bikin skill" |

**Struktur memory** di folder Claude OS-mu (mengikuti pola *Project's Operating Manual*): `CLAUDE.md` baru (brief folder + aturan kerja + cek koneksi Obsidian) · `wiki/` · `sessions/` · `decisions/` · `tasks/todo.md` · `inbox/` · `about-me.md`. CLAUDE.md lama dari Jack di-backup, tidak hilang.

## Cara install (5 menit, biar Claude yang kerjakan)

1. Buka **Claude Code** di folder Claude OS-mu (folder tempat kamu biasa `bun run dev`).
2. Salin seluruh prompt di bawah, tempel ke chat Claude, Enter, ikuti percakapannya.

```text
Claude: install the OTIUM "Skills and Project Structure for Claude OS" pack
into this Claude OS folder. Execute step by step, verify each step before
the next. On any error, explain in plain language and guide the fix.

1. Clone to a temp folder OUTSIDE this one:
   https://github.com/Otium-ai-consultant/Skills-and-Project-Structure-for-Claude-OS.git
2. Copy every folder from its skills/ into ~/.claude/skills/. Ask before
   overwriting same-name skills. If ~/.claude/skills/ is not writable,
   fall back to .claude/skills/ inside this folder and report which
   location you used.
3. From its templates/, create only what is missing here (never overwrite
   existing data): wiki/, sessions/, decisions/, inbox/, tasks/todo.md,
   about-me.md (from about-me.example.md).
4. Rename the current CLAUDE.md to CLAUDE-jack-original.md, install
   templates/CLAUDE.md as the new CLAUDE.md, ask for my name, fill
   {{NAMA KAMU}} and today's date.
5. Run claude mcp list; if an obsidian server exists, test it. If not,
   note it is optional.
6. Delete the temp clone, then run /onboard.
7. Teach me Claude Code's built-in /goal command in two sentences:
   typing "/goal <outcome>" makes you work autonomously until that
   outcome is met ("/goal clear" stops it). Based on my /onboard answers,
   suggest ONE example goal I could try this week.
8. Close with a checklist: 11 skills installed (state location), memory
   structure in place, new CLAUDE.md + backup, /onboard done, /goal
   explained.

If a step gets stuck: read TROUBLESHOOTING.md in the repo, apply the fix,
then continue. If I seem confused at any point, show me the full guide at
https://fluorescent-gondola-b49.notion.site/OTIUM-Training-Hub-3b1dfe0c142481318099d31486276891
(Panduan Install no. 5).
```

Punya file **zip**-nya (bukan git)? Taruh zip di folder Claude OS-mu dan ganti langkah 1 dengan: "Unzip file zip paket ini ke folder sementara."

## Update di kemudian hari

Bilang saja ke Claude: *"update skill pack OTIUM-ku dari repo-nya"* — Claude akan clone ulang repo ini dan menyalin versi skill terbaru (struktur & datamu tidak disentuh).

## Catatan

- Semua berjalan lokal. Tidak ada data yang dikirim keluar komputermu.
- Skill dipasang ke `~/.claude/skills/` (global) — jadi juga aktif di folder lain.
- Dashboard bawaan Jack tidak dimodifikasi paket ini; fitur dashboard tertentu (kartu profil, to-do UI) hanya ada di produk Second Brain OTIUM versi penuh.

Kendala? **eric@otium.consulting** · otium.consulting — *Get Your Time Back.*
