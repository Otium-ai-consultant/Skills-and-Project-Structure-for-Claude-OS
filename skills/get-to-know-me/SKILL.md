---
name: get-to-know-me
description: >-
  Use when the user wants their second brain to learn more about them — says "get to know me",
  "kenali aku lebih", "tanya aku", "tanya aku 3 hal", "ask me something", "isi profilku",
  "jawab pertanyaan hari ini" — or clicks "answer 3 of these" on the Memory page. Asks three
  short questions drawn from real gaps in what it knows, one at a time, then files each answer
  where it belongs: profile facts to about-you.json, knowledge to the wiki, tasks to
  tasks/todo.md, decisions to decisions/log.md. Leaves fresh questions behind so the profile
  keeps deepening instead of going stale.
---

## What this skill does

`/onboard` is the introduction. **This is the relationship.**

Onboarding gets six answers once. After that a profile only rots — the business changes, the
current project ships, the way someone wants to be worked with shifts. This skill is the small
repeating loop that keeps it true: three questions, three answers, filed properly, and three
new questions left behind for next time.

Run it daily if that suits, or weekly, or when the "Still learning" chips look stale. **Nothing
runs it automatically** — no scheduler, no background job, no quota spent while the user isn't
looking. It runs because they asked.

**Three questions. Not five, not ten.** The ceiling is the point: a short exchange gets
finished, and a finished exchange happens again tomorrow. An interview gets abandoned halfway
and never reopened.

## Today's date

Run `date +%Y-%m-%d` before stamping anything. Never guess it.

## Step 1 — Find out what you actually don't know

Read before you ask. A question about something already written down damages trust faster than
asking nothing.

- `src/data/about-you.json` — `gaps` is the standing list of open questions. Also check
  `lastAsked`: if it's today, say so and ask whether they want another round rather than
  assuming.
- `about-me.md` — the same profile in prose.
- `tasks/todo.md` — what they're doing right now. Recurring items are a rich source.
- `wiki/index.md` and the pages under it — people, projects, processes already recorded.
- `decisions/log.md` — choices they've made and why.

If `about-you.json` has never been filled in (`updatedAt` is null), stop and point them at
`/onboard` instead. This skill deepens a profile; it can't build one from nothing.

## Step 2 — Choose three questions

Pick **one of each type**. Three questions of the same kind make it feel like a form.

1. **An open gap** — take the most useful entry straight from `gaps`. It's there because a
   previous run couldn't answer it.
2. **A clarifying question** — something you *saw* in their files but don't understand. A task
   that's been sitting untouched for weeks. A client named once and never explained. A tool in
   their stack you can't tell if they still use. Say where you saw it: *"Di todo ada 'follow up
   Pak Budi' dari dua minggu lalu — ini masih jalan, atau sudah lewat?"*
3. **A question that makes you more useful next time** — how they want something handled, what
   they'd rather never do again, what "good" looks like for a piece of work you'll likely be
   asked for.

Rules for the questions themselves:

- **Answerable in one or two sentences.** "Apa strategi jangka panjangmu?" is an essay. "Konten
  mingguan itu buat channel apa aja?" is an answer.
- **Concrete, never generic.** If the question would make sense to a stranger, it's too vague —
  it should be obvious you've read their files.
- **Never re-ask.** Anything already in `about-you.json`, `about-me.md`, or the wiki is
  answered. Check first.
- **Match their language.**

## Step 3 — Ask, one at a time

Open with what this is, in one line:

> Tiga pertanyaan singkat biar aku makin kenal kamu. Boleh dilewat kalau lagi buru-buru.

Then ask question one **and wait**. Never send all three at once — that's a form, and forms get
abandoned.

If they skip one, move on without pushing; a skipped question goes back into `gaps` for another
day. If an answer opens something genuinely interesting, **one** follow-up is allowed, then
move on.

If they answer everything in one message anyway, that's fine — file it all and don't re-ask.

## Step 4 — File each answer where it belongs

This is the part that makes the loop worth running. An answer that lands only in chat is lost
the moment the session ends.

Route by what the answer **is**, not by which question prompted it:

| The answer is… | Goes to | As |
|---|---|---|
| A durable fact about them or how they work | `src/data/about-you.json` → `facts` | one short line |
| A change to what the business is | `about-you.json` → `business` | rewrite the field |
| A change to the current push | `about-you.json` → `workingOn` | rewrite the field |
| A person — client, supplier, partner | `wiki/pages/entities/{nama}.md` | entity page |
| A fact about a project or the business itself | `wiki/pages/entities/{project}.md` | interpreted fact |
| How a process works | `wiki/pages/domain/{process}.md` | SOP |
| A tool, method, or framework they use | `wiki/pages/concepts/{topic}.md` | reference note |
| Something they've decided, and why | `decisions/log.md` | dated entry, that file's format |
| Something they need to do | `tasks/todo.md` | checklist item under `## Active` |

**Keep `facts` to 3–5 lines.** It's a highlight reel, not a transcript. When a new fact earns
its place and the list is full, drop the weakest one — the detail now recorded more fully in
the wiki is usually the one to go. Never let it grow to fifteen bullets; that's the wall of
text this format exists to avoid.

Anything written under `wiki/` follows the four rules in the `capture` skill: frontmatter with
tags, `[[wikilinks]]` in the body, a `## Terhubung` section, and `bun run wiki:index` afterwards.
Don't skip the last one — an unregistered page is invisible to every future question.

## Step 5 — Leave the next questions behind

This is what makes it a loop instead of a survey.

1. **Remove** every gap that today's answers resolved.
2. **Add** 2–4 new ones, drawn from what the answers opened up. A good answer almost always
   exposes the next thing you don't know.
3. Keep `gaps` between 2 and 4 total. An empty list makes the brain look finished when it isn't;
   ten makes the card unreadable.
4. Set `lastAsked` to today's date and `updatedAt` to today.
5. Rewrite `about-me.md` so the prose profile matches the JSON.

## Step 6 — Close

Show them what changed, briefly, so the exchange visibly paid for itself:

```
Tersimpan:
- {answer} → {where it went}
- ...

Profil kamu sekarang: {one line on what's now known that wasn't}
Besok aku tanya lagi 3 hal.
```

Then stop. Don't launch into other work.

## Hard rules

1. **Three questions maximum.** The limit is the feature.
2. **One at a time.** Wait for each answer.
3. **Never ask what's already recorded.** Read first. This is the fastest way to lose trust.
4. **Every answer gets filed somewhere**, or the session was wasted. Chat is not storage.
5. **Never invent an answer.** Unanswered stays in `gaps`.
6. **`facts` stays 3–5 lines.** Prune when it's full.
7. **Nothing runs on a schedule.** The user triggers this. Never install a cron, launchd job, or
   watcher for it — that spends their AI quota while they're not looking.
8. **Skipping is free.** No guilt, no re-asking twice in one session.
9. **No emojis, no hype.** Plain language, Indonesian or English, matching them.
