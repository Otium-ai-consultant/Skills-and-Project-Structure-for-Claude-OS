# Inbox — tempat naruh dulu, rapikan belakangan

Ini drop-zone kamu. Taruh apa saja di sini kalau belum sempat mikir mau disimpan ke mana:

- catatan cepat, ide, hasil rapat
- file dari WhatsApp, email, atau download
- artikel panjang, transkrip, PDF
- satu folder proyek yang masih berantakan

Lalu buka Claude Code di folder ini dan bilang:

```
/capture
```

Claude akan membaca isi inbox satu per satu, memutuskan tiap item pantasnya di mana
(to-do, catatan pengetahuan, kontak, catatan keputusan, atau arsip), menuliskannya
dengan bahasa yang rapi — bukan sekadar copy-paste mentah — lalu memindahkan
filenya. Setiap perpindahan dilaporkan, jadi kamu bisa cek.

## Satu aturan

**Folder ini harus kosong.** Kosong artinya tidak ada yang tertunda. Kalau ada isinya,
itu sinyal ada yang belum dirapikan — bukan tempat penyimpanan permanen.

Yang sudah lama atau sudah tidak dipakai tidak pernah dihapus, hanya dipindah ke
arsip. Tidak ada data yang hilang dari sini.

## Kalau isinya panjang

Untuk artikel, transkrip, atau tulisan panjang yang perlu diringkas dulu sebelum
disimpan, minta:

```
/wiki ingest
```

Sumber aslinya disimpan utuh di `wiki/raw/`, ringkasannya jadi halaman di `wiki/pages/`.

---

*English: this is your drop-zone. Put anything here, then run `/capture` in Claude Code
and it gets read, interpreted, renamed, and filed where it belongs. Keep it empty.*
