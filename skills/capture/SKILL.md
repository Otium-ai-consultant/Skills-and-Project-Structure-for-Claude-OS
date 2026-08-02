---
name: capture
description: >-
  Use when the user drops a thought, fact, file, link, or decision and it needs to land in
  the right place — or says "capture this", "file this", "where does this go", "sort my
  inbox", "rapikan inbox", "empty the drop-zone", or drops files into the inbox/ folder.
  Classifies the input, renames it to the naming convention, and routes it to the correct
  home (notes/knowledge vault, tasks/todo.md, a decisions log, reference material, or
  archive), then confirms. Keeps inbox/ empty.
---

## What this skill does

The **inbox router** for your Second Brain. Takes one raw input — a sentence, a fact, a file dropped in `inbox/`, a URL, a decision — figures out where it belongs, turns it into an interpreted note (not a raw dump), writes it to the right place under the right filename, and leaves the inbox empty.

It exists so the habit "organize what lands in the inbox" actually runs instead of staying a good intention.

**Scope is routing — "where does this one thing go, and put it there."** It is NOT a full vault reorganizer and NOT a knowledge generator. Capture handles one input (or one inbox clear-out) at a time and writes interpreted facts.

## Where things live

- **Vault root** — the current working directory (the Second Brain project folder).
- **Drop-zone** — `inbox/`. This is the folder the user drops things into, and the only folder that is supposed to end up empty. Its `README.md` is permanent furniture — never route or delete it.
- If the user's setup uses a different drop-zone name (`Transition/`, `_inbox/`, `00-inbox/`), use theirs. Don't rename their folder, and don't create a second one.

**Today's date:** run `date +%Y-%m-%d` in the shell before writing any dated entry. Never guess the date from memory.

## The routing map

Decide the destination by what the input *is*, not by keyword. These are the real paths in the Second Brain dashboard — if you're running in a differently-shaped vault, map them onto whatever that vault already uses:

| If the input is… | Route to | As |
|---|---|---|
| A task or to-do | `tasks/todo.md` | checklist item under `## Active`, `@due(YYYY-MM-DD)` if dated |
| A fact about the user, their life, or preferences | `wiki/pages/entities/about-me.md` | interpreted fact |
| A fact about their business or a project | `wiki/pages/entities/{project}.md` | interpreted fact |
| A person (client, prospect, partner, contact) | `wiki/pages/entities/{nama-orang}.md` | one page per person — name, contact details, what connects them to the user |
| A reusable framework, method, or idea | `wiki/pages/concepts/{topic}.md` | interpreted reference |
| How a tool / API / app works | `wiki/pages/concepts/{tool}-notes.md` | researched-once guide |
| A repeatable process / SOP | `wiki/pages/domain/{process}.md` | step-by-step SOP |
| How their industry or craft works | `wiki/pages/domain/{topic}.md` | domain knowledge |
| A decision + why it was made | `decisions/log.md` (append-only) | dated entry, in that file's format |
| A reusable doc/prompt scaffold | `templates/{name}.md` | template |
| Old / done / superseded material | `archive/{YYYY}/` | moved, never deleted |
| A whole project or sub-folder of files | its own folder, organized out of the inbox | relocated project |
| **Long-form raw** — article, transcript, PDF, clipped web page, pasted wall of text | hand off to the `/wiki` skill (INGEST) | raw kept in `wiki/raw/`, distilled page in `wiki/pages/` |

`decisions/log.md` ships with its own format at the top; follow it, and append below the existing entries.

## Writing into `wiki/` — the bookkeeping is not optional

Most captures land in the wiki, and a wiki page nobody can find is the same as no page at all. Read `wiki/SCHEMA.md` before writing there.

**Track this as a todo list.** Writing the page is the visible half of the job; registering it is the half that gets skipped when you're finishing up. Put both on the list before you start, so the run isn't over until the index is current.

### Every wiki page has this shape — copy it

```markdown
---
title: Human-readable title
type: entity | concept | source | domain | synthesis
tags: [tag-one, tag-two]
created: YYYY-MM-DD
---

# Human-readable title

The content. Link out to related pages inline with basename [[wikilinks]] as you write.

## Terhubung
- [[related-page]]
- [[another-related-page]]
```

`tags` is what the dashboard's Memory page groups topics by — a page with no tags never shows up there. `## Terhubung` is what guarantees a graph edge even when the body has few links. **An orphan page — nothing linking in, nothing linking out — is a filing failure, not a finished capture.** On a fresh, nearly-empty wiki, link to whatever exists and to the pages you're creating in the same run; two new pages from the same capture usually relate to each other.

### Then register it — one command, always

```bash
bun run wiki:index
```

This rebuilds `wiki/index.md` from the pages actually on disk and prints any orphans. Run it after every wiki write. It's idempotent — running it twice costs nothing, forgetting it means the index says the wiki is empty while pages sit there unreachable.

**If it reports orphans, you're not done.** Open each one, link it to the pages it relates to, add `## Terhubung`, then rerun until the orphan list is empty.

Then append one line to `wiki/log.md` (the script doesn't touch it — the timeline is a record of *what happened*, which only you know):

```
## [YYYY-MM-DD] capture | <what you filed, one line>
```

`templates/` and `archive/` don't exist on a fresh install. They're part of the structure, so create one when you first need it — that's not the same as inventing a junk drawer.

When unsure between two homes, **ask one short question** before writing. Never guess silently on ambiguous routing.

**The long-form handoff matters.** Capture writes short interpreted facts. Anything that needs actual reading and summarizing before it's useful is `/wiki`'s job — say so and hand it over rather than dumping a 3,000-word transcript into a note. Rule of thumb: more than a couple of paragraphs, or it has a source URL worth keeping → `/wiki`.

## Naming what you file

Every file you move out of the inbox gets a real name. Files arrive as `IMG_4821.pdf`, `Untitled 3.md`, `WhatsApp Image 2026-07-29 at 14.02.31.jpeg` — those names are worthless in six months.

- **Dated material** (clips, transcripts, meeting notes, receipts, anything tied to a moment): `YYYY-MM-DD-slug.ext` — e.g. `2026-07-29-rapat-supplier-gula.md`. Use the date the thing happened, not today, when you can tell them apart.
- **Evergreen notes** (a person, a concept, an SOP, a tool): `slug.md` with no date — e.g. `budi-santoso.md`, `cara-bikin-invoice.md`. These get updated over time; a date in the name would be a lie.
- **Slugs:** lowercase, hyphens, no spaces, no emoji, no `#&?%`. Keep the user's own language — `laporan-keuangan-q3.md` is better than a translated `q3-financial-report.md` if that's how they'd search for it.
- **Never overwrite.** If the target name exists, read it first: same subject → merge into the existing note; different thing → add a distinguishing word, not `-2`.
- Preserve the original extension. Don't convert a PDF to markdown unless asked.

## Execution

### Mode A — user hands you a thought/fact/link directly

1. **Classify** using the routing map. Identify the single best destination.
2. **Interpret, don't dump.** Convert the raw input into a clean, contextual line/entry in plain language. Interpreted facts only — never paste raw text walls into a note.
3. **If ambiguous**, ask one clarifying question. Otherwise proceed.
4. **Write** — append to the target file (Edit/Write). For a decisions log, always append with the date and the *why*. For tasks, append to `tasks/todo.md` as a new item with a clear status marker.
5. **If it landed under `wiki/`**, do the four bookkeeping steps above — frontmatter, wikilinks, `## Terhubung`, register in index + log. Not optional.
6. **Confirm** in one line: `Filed → {path}: "{the interpreted entry}"`.

### Mode B — clear the inbox / drop-zone

**Make a todo per step below before you start.** Steps 7 and 8 are the ones that get dropped when the inbox looks empty and the job feels finished — a todo list is what stops that.

1. **List** everything in `inbox/` (`ls -A inbox/`). Ignore `inbox/README.md` — it stays. If there's no `inbox/` at all, say so and offer to create it — one folder, then stop and let them fill it.
2. **Read before you move.** Open each file far enough to know what it actually is. Routing on the filename alone is how things end up in the wrong folder.
3. **For each item**, classify by the routing map:
   - A loose note/thought → interpret + file into the right vault note, then remove from the inbox.
   - Long-form raw → hand to `/wiki` INGEST rather than filing it yourself.
   - A whole sub-project or file bundle → relocate to its own folder (or archive if dead). Confirm the destination name first — these are bigger moves.
   - Genuinely unclear → ask, one item at a time.
4. **Rename as you move**, per the naming convention above.
5. **Move, don't copy-then-delete** — never lose data. If a raw original needs to be preserved after interpreting it, archive the raw copy rather than deleting it.
6. **Verify the inbox is empty** at the end — `ls -A inbox/` should show only `README.md`.
7. **Run `bun run wiki:index`** if anything landed in the wiki. Fix any orphans it names, rerun until clean, then add one `wiki/log.md` line for the batch.
8. **Report** what moved where. Paste the script's actual output line — that's the user's proof the index is current, not your recollection:
   ```
   Inbox cleared. {n} items routed:
   - {original name} → {new path} ({how})
   - ...
   Inbox is now empty.

   {the wiki:index output line, e.g. "wiki/index.md rebuilt — 3 pages (0 sources)."}
   ```

### After any capture

- If the input was a **decision**, confirm it's logged in the decisions log.
- If the input was a **task**, confirm it's in `tasks/todo.md`.

## Hard rules

1. **Interpreted facts only — never raw dumps.** Convert notes/chat/links into clean contextual entries.
2. **Never delete data.** Old things move to an archive folder. Move, don't remove. The only thing that should end up empty is `inbox/` — and its `README.md` is not an item to route, it's the folder's instructions.
3. **One destination per input.** If something genuinely belongs in two places, file it in its primary home and cross-reference — don't duplicate the content.
4. **Don't invent new junk-drawer folders.** Route into the structure that already exists. `templates/` and `archive/` are the only folders you may create, and only when something actually needs them — never `notes/`, `tmp/`, `inbox2/`, `misc/`.
5. **Ask before big moves.** Relocating a whole project out of the inbox or archiving something gets one confirmation first. Small interpreted notes don't need to ask.
6. **A decisions log is append-only.** Never rewrite history. New entry, dated, with the why.
7. **Confirm every write** with the path and the entry, so the user can audit what landed where.
8. **Nothing keeps its junk filename.** Every file leaving the inbox is renamed per the convention. Never overwrite an existing file to do it.
9. **No orphan pages, no stale index.** Anything written under `wiki/` gets tags, `[[wikilinks]]`, and a `## Terhubung` section — then `bun run wiki:index` before you report. A page nobody can find is not filed.
10. **Don't distil long-form yourself.** That's `/wiki`. Hand it over.
11. **No emojis, no hype.** Terse confirmations, plain language, works in Indonesian and English.
