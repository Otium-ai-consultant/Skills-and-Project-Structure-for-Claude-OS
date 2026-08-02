---
name: onboard
description: Use the first time someone sets up their Second Brain, or when they say "onboard me", "kenalan dulu", "set me up", "jalankan onboarding", "who am I to you", "perbarui profilku", "update my profile" — or when the dashboard's "What I know about you" card is still empty. Runs a short interview (name, business, current focus, working style), writes a one-paragraph profile plus open questions to src/data/about-you.json so the dashboard can show it, and records the same facts in about-me.md so every future session starts already knowing them.
---

## What this skill does

Turns a blank Second Brain into one that knows who it works for.

You run a **short interview** — six questions, one at a time — then write the answers to two places:

1. `src/data/about-you.json` — what the dashboard's "What I know about you" card renders.
2. `about-me.md` — imported by `CLAUDE.md`, so every future Claude Code session in this folder starts with the same context. Gitignored: it never leaves this machine.

One run is enough. Re-running refreshes the profile rather than starting over.

## Today's context

- **Date:** run `date +%Y-%m-%d` in the shell before stamping `updatedAt`. Never guess it.
- **Project root:** the current working directory

## Before you ask anything

Read what already exists, so you never ask for something you could have found:

- `about-me.md` — a previous run's profile, if there is one. `CLAUDE.md` too, in case an older run left an "About me" section there.
- `src/data/about-you.json` — if `updatedAt` is not null, this is a refresh, not a first run.
- `tasks/todo.md` — what they're actually working on right now.
- `wiki/` or any notes folder, if present.

Open with what you already gathered, then ask only for the gaps. Something like:
"Dari file di folder ini aku sudah tahu kamu pakai Claude Code buat kerjaan toko. Boleh aku tanya 6 hal singkat biar profilnya lengkap?"

## The interview

Ask **one question at a time** and wait for the answer. Never dump all six at once — people
abandon forms, but they finish conversations. Keep each question short and concrete.

1. **Nama** — what should I call you?
2. **Usaha** — what's your business, and what does it actually sell or do?
3. **Skala** — roughly how long has it been running, and how many people work there?
4. **Fokus sekarang** — what are you trying to fix or grow in the next few months?
5. **Cara kerja** — how do you like me to work with you? (language, tone, level of detail)
6. **Kerjaan berulang** — what do you find yourself redoing every week?

If an answer is vague, ask **one** follow-up, then move on. Two unanswered questions are
better than an interview that gets abandoned.

Match the language they answer in. If they write Indonesian, run the whole interview in
Indonesian.

## Writing the profile

Write `src/data/about-you.json` in exactly this shape:

```json
{
  "updatedAt": "YYYY-MM-DD",
  "name": "Budi",
  "business": "One or two sentences: what the business is, how long, what scale.",
  "workingOn": "One or two sentences: the current push, and roughly when.",
  "facts": ["3–5 short specifics", "one line each"],
  "gaps": ["A question you still can't answer about them"],
  "sources": ["about-me.md", "tasks/todo.md", "onboarding interview"]
}
```

Three fields, three different questions. Don't write one long paragraph and split it — that
produces three sentences that all say the same thing.

- **`business`** — what they do for a living. Name it, say how long it's been running, and
  how big. From questions 2 and 3.
- **`workingOn`** — the current push, from question 4. This is the field that goes stale
  fastest, which is exactly why it stands alone: they can see it's wrong and say so.
- **`facts`** — 3–5 lines, each one specific and useful on its own. Good material: how they
  want to be answered (question 5), what repeats every week (question 6), who's on the team,
  what tools they already use, a constraint that shapes advice. One sentence each, no
  sub-clauses stacked up.

Across all three:

- **Same language they used** in the interview.
- **Concrete over flattering.** No adjective that could describe any business owner.
- **Never invent.** Anything you don't actually know belongs in `gaps`, not here. Three
  honest facts beat five with two guesses in them.
- **Leave a field empty rather than padding it.** The card hides empty fields; it renders a
  half-true one.

Rules for `gaps`:

- 2–4 entries, each phrased as a **question you would ask them next**.
- These are what the dashboard shows under "Still learning" — they're the next thing to
  teach the brain, so make them genuinely useful, not filler.
- Skip anything they already answered.

Good:

> **business:** "Toko Sinar Jaya — retail sembako di Bekasi, jalan sejak 2019, sekarang 4 orang staf."
> **workingOn:** "Merapikan pencatatan stok, dan menarik kembali pelanggan lama."
> **facts:** ["Mau dijawab dalam Bahasa Indonesia, langsung ke inti, pakai contoh nyata bukan teori.", "Tiap minggu mengulang hal yang sama: rekap penjualan manual dari buku ke Excel.", "Belum pakai software kasir — semua masih dicatat tangan."]

Bad (vague, invented, and three restatements of one idea):

> **business:** "Budi is a passionate entrepreneur in the retail space."
> **workingOn:** "Growing the business and improving operations."
> **facts:** ["Wants to grow", "Is busy", "Uses technology"]

## Then write `about-me.md`

`CLAUDE.md` imports this file at the top, so writing it is what makes every future session
start already knowing them. Replace the whole file:

```markdown
# About me

**<name>**

## Business
<the business field>

## Working on now
<the workingOn field>

## Facts
- <each fact, one line>

## What Claude still doesn't know
- <each gap, one line>
```

**Write `about-me.md`, never `CLAUDE.md`.** `about-me.md` is gitignored; `CLAUDE.md` ships
with the product. Personal details written into `CLAUDE.md` would travel to whoever gets a
copy next — someone else's name and business in their dashboard. Same reason
`about-you.json` is gitignored. If you find an "About me" section already sitting in
`CLAUDE.md` from an older run, move it into `about-me.md` and delete it from `CLAUDE.md`.

## Finally

Tell them, briefly:

- their profile is now on the **Memory** page of the dashboard,
- they can set their photo and name by clicking their name at the top-left of the sidebar,
- and re-running `/onboard` any time refreshes it.

Then offer **one** next step, and only this one:

> "Kalau nanti kamu bikin dokumen — invoice, penawaran, proposal, kop surat — jalankan
> `/house-style` sekali buat isi brand kit (logo, warna, kontak). Setelah itu semua dokumen
> otomatis pakai identitas usahamu."

This is a separate skill on purpose: brand setup needs logo files and four rounds of
questions, and bolting it onto this interview is how onboarding turns into a form nobody
finishes. `/house-style` reads the profile you just wrote, so it won't ask again for the
business name or what it does.

Don't run `/house-style` for them, and don't launch into other work they didn't ask for.

## Don't

- Don't ask all six questions in one message.
- Don't write anything into `summary` they didn't tell you or you didn't read in a file.
- Don't leave `gaps` empty — a brain that thinks it knows everything stops learning.
- Don't touch `src/data/live-data.json` or `src/data/daily-brief.json`; those belong to
  other tools.
