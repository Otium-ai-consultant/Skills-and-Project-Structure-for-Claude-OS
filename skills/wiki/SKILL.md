---
name: wiki
description: >-
  Your LLM-maintained second brain. Use whenever you add a source, ask a knowledge question, or
  want the knowledge base tidied — or say "ingest", "ingest this", "add source", "masukin ke
  wiki", "ask the wiki", "tanya wiki", "query the wiki", "lint the wiki", "cek wiki", "second
  brain", "knowledge base", or drop long-form notes/clips meant to be remembered. Owns the wiki/
  knowledge layer: ingest (read source → distil → integrate across pages → update index + log),
  query (read index → drill → synthesize with citations → file good answers back), lint (find
  contradictions, stale claims, orphans, gaps). Reads wiki/SCHEMA.md first and follows it exactly.
  Knowledge layer only — never touches your other operational files (tasks, calendar, projects).
---

# /wiki — your second brain

You maintain the user's LLM Wiki under `wiki/`. **Before doing anything, read `wiki/SCHEMA.md` in full** — it is the governing config (layers, folder convention, page anatomy, tags, the three operations, voice). This skill is the quick reference; SCHEMA.md is the law.

## Pick the operation

- New source / "ingest" / "remember this" / clip dropped → **INGEST**
- A knowledge question / "ask the wiki" → **QUERY**
- "lint" / "is the wiki healthy" / periodic check → **LINT**

## INGEST (checklist — make a todo per step)
1. Put the raw source in `wiki/raw/` (immutable, `YYYY-MM-DD-slug.ext`, keep the source URL). Never edit a raw source. If it came from the drop-zone (`inbox/`), **move** it — don't copy — so the inbox ends up empty.
2. Read it (text first; view key images separately if any).
3. Tell the user the 1–3 key takeaways. Confirm emphasis before heavy filing.
4. Write/refresh the per-source page in `wiki/pages/sources/` (`sources: [raw/<file>]`).
5. **Integrate across the wiki** — update every entity/concept/domain/synthesis page the source touches (5–15 pages is normal once the wiki has grown). Strengthen, revise, or challenge existing synthesis. Flag contradictions inline with ⚠.
6. Run `bun run wiki:index` — it rebuilds `wiki/index.md` from the pages on disk and names any orphans. Fix the orphans it reports, rerun until clean, then append an `ingest` entry to `wiki/log.md` (the script doesn't write the timeline).
7. Cross-link with basename `[[wikilinks]]` + correct `tags:`. End each touched page with `## Terhubung` (or `## Related`).

## QUERY
1. Read `wiki/index.md` → find candidate pages → drill in (+ their Related links).
2. Synthesize with citations to pages / raw sources. Output form fits the question (prose / table / chart).
3. **File worthwhile answers back** as a new `wiki/pages/synthesis/` page (or other category), run `bun run wiki:index`, and append a `query` entry to `log.md`. Explorations compound.

## LINT
Start with `bun run wiki:index --check` — it reports a stale index and every orphan page mechanically, so you don't have to hunt for them. Then scan + report what a script can't judge: contradictions, stale claims, legacy path-style wikilinks, frontmatter gaps, missing pages for mentioned concepts, fillable data gaps. Fix the orphans, rerun `bun run wiki:index` until clean, suggest next questions + sources, and append a `lint` entry to `log.md`.

## Hard rules
- Knowledge layer only. Never restructure or move the user's other operational files (tasks, calendar exports, project registries, decision logs, drop-zone folders) unless they explicitly ask you to fold that content into the wiki as a source.
- Synthesis, not transcription. Cite every non-obvious claim. Flag contradictions, don't silently overwrite.
- Voice: calm, substantive, concise. Match the user's language (bilingual Indonesian/English — mirror whichever they use).
- `wiki/log.md` entries always start `## [YYYY-MM-DD] <type> | <title>` so the timeline is greppable.

## Starting state
A fresh install of this wiki is **empty on purpose**. `wiki/index.md` and `wiki/log.md` have their headers ready but no entries; `wiki/pages/*/` and `wiki/raw/` are empty folders. The first time the user drops a source or asks you to remember something, that's your first INGEST — build the catalog and timeline from there. Don't invent placeholder content to make it look populated.
