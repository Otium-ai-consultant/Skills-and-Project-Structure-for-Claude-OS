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
Halo Claude. Install paket "Skills and Project Structure for Claude OS" dari
OTIUM ke folder Claude OS ini. Kerjakan satu langkah, tunggu hasilnya, baru
lanjut. Kalau ada error, jelaskan dengan bahasa sederhana dan pandu aku.

1. Clone repo ini ke folder sementara (jangan di dalam folder ini):
   https://github.com/Otium-ai-consultant/Skills-and-Project-Structure-for-Claude-OS.git

2. Copy SEMUA folder dari skills/ di repo itu ke ~/.claude/skills/
   Kalau ada skill dengan nama sama yang sudah ada, tanya aku dulu
   sebelum menimpa.
   PREVENTIF: kalau ~/.claude/skills/ tidak bisa ditulis (permission
   denied, folder tidak bisa dibuat, atau akses global dibatasi),
   JANGAN berhenti — pasang ke level project saja: buat .claude/skills/
   di dalam folder ini dan copy semua skill ke situ. Beri tahu aku
   lokasi mana yang akhirnya dipakai dan konsekuensinya (project-level =
   skill hanya aktif di folder ini).

3. Bangun struktur memory di folder ini dari templates/ repo itu —
   HANYA yang belum ada (jangan timpa data): wiki/ · sessions/ ·
   decisions/ · inbox/ · tasks/todo.md · about-me.md (dari
   about-me.example.md).

4. CLAUDE.md: rename CLAUDE.md yang sekarang jadi CLAUDE-jack-original.md,
   lalu pasang templates/CLAUDE.md sebagai CLAUDE.md baru. Tanya namaku,
   isi placeholder {{NAMA KAMU}} dan tanggal hari ini.

5. Cek Obsidian: jalankan claude mcp list. Kalau ada server obsidian,
   tes koneksinya. Kalau tidak ada, cukup beri tahu aku bahwa itu opsional
   dan bisa dipasang nanti.

6. Hapus folder clone sementara, lalu jalankan /onboard supaya kamu
   kenal aku.

7. Tutup dengan checklist: 11 skill terpasang (sebutkan lokasinya) ✓ ·
   struktur folder ada ✓ · CLAUDE.md baru + backup ✓ · /onboard selesai ✓

Kalau ada langkah yang macet: baca TROUBLESHOOTING.md di repo ini —
cocokkan gejalanya, jalankan solusinya, baru lanjut.

Kalau aku (user) kelihatan bingung di langkah mana pun, tunjukkan panduan
lengkap bergambar di OTIUM Training Hub:
https://fluorescent-gondola-b49.notion.site/OTIUM-Training-Hub-3b1dfe0c142481318099d31486276891
(bagian Panduan Install nomor 5)
```

Punya file **zip**-nya (bukan git)? Taruh zip di folder Claude OS-mu dan ganti langkah 1 dengan: "Unzip file zip paket ini ke folder sementara."

## Update di kemudian hari

Bilang saja ke Claude: *"update skill pack OTIUM-ku dari repo-nya"* — Claude akan clone ulang repo ini dan menyalin versi skill terbaru (struktur & datamu tidak disentuh).

## Catatan

- Semua berjalan lokal. Tidak ada data yang dikirim keluar komputermu.
- Skill dipasang ke `~/.claude/skills/` (global) — jadi juga aktif di folder lain.
- Dashboard bawaan Jack tidak dimodifikasi paket ini; fitur dashboard tertentu (kartu profil, to-do UI) hanya ada di produk Second Brain OTIUM versi penuh.

Kendala? **eric@otium.consulting** · otium.consulting — *Get Your Time Back.*
