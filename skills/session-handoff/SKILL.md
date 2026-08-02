---
name: session-handoff
description: Use when the user says "session handoff", "wrap up session", "hand off", "handoff summary", "summarize before I clear", or wants a structured end-of-session summary before clearing context. Produces a handoff covering decisions, shipped changes, key files, running state, verification steps, deferrals, and open questions — output in chat AND saved as a dated note in a sessions/ folder, wikilinked to the project/topic notes it touched so each topic accumulates a session log over time.
---

# Session Handoff

Produce a repeatable end-of-session summary so the user can `/clear` and start a fresh agent without losing continuity. The next agent should be able to pick up by reading this summary alone.

This is a **context-handoff artifact**, not a status report. The audience is a future instance of you, not a stakeholder. It is ALSO a **memory record**: the same content is saved as a dated note in the user's notes vault (e.g. Obsidian) so the workspace accumulates a searchable, linked history of what changed and why.

## When to invoke

User says: "session handoff", "wrap up session", "hand off", "handoff summary", "let's wrap up", "summarize before I clear", or any near-equivalent. Also invoke proactively if the user says they're about to `/clear` without having run it yet.

## How to produce the summary

1. **Review the full conversation**, not just the last few turns. Handoffs miss things when they only summarize recent context.
2. **Pull state from these sources (in order):**
   - Plan files referenced this session (check the project's plans/planning folder if a plan was mentioned).
   - Todo-list state — any in-progress or pending tasks.
   - Background processes started with `run_in_background` — shell IDs are load-bearing for the next agent.
   - Files created or modified this session — you know what you touched; don't grep to re-discover.
   - Memory files written or updated (if the setup keeps a project memory folder).
   - Unresolved questions — things you asked the user that never got a clear answer, or things the user asked that got deflected.
3. **Do NOT audit the filesystem.** This is synthesis of what happened in THIS session. No `git log`, no broad codebase sweeps. If you didn't touch it this session, it doesn't belong here.
4. **Produce the output twice — file first, then chat:**
   a. **Write the note** to `sessions/YYYY-MM-DD <slug>.md` (see "File output" below).
   b. **Print the same handoff in chat** so the user can copy it into a fresh session immediately.

## Output template — use exactly this structure, every time

```
# Session Handoff — <one-line title of what this session was about>

## Where it started
<2-3 sentences: what the user asked for, key framing or constraints that emerged>

## Decisions locked + what shipped
- <decision or change> — <why, and where it lives (absolute path if a file)>
- ...

## Key files for next session
- `<absolute path>` — <why the next agent should read this first>
- Plan file: `<path>` (if a plan drove the session)
- Memory files touched: `<paths>` (if any)

## Running state
- Background processes: <shell IDs + what they are + how to kill> — or "none"
- Dev servers / ports: <url + port> — or "none"
- Open worktrees / branches: <paths> — or "none"

## Verification — how to confirm things still work
- `<command>` — <expected outcome>
- ...

## Deferred + open questions
- Deferred: <item> — <why pushed to later>
- Open: <question needing the user's input> — <context>

## Pick up here
<1-2 sentences: the single most likely next action for a fresh agent>
```

## File output — the memory record (sessions/)

Every handoff is saved as **one markdown note** in the user's notes vault or project root:

- **Path:** `sessions/YYYY-MM-DD <slug>.md` (relative to the vault/project root, e.g. `sessions/2026-07-06 billing-migration.md`). The slug is 2-4 lowercase words naming the session's main topic. Two sessions on the same day get different slugs; same topic twice in a day gets `-2`.
- **Content:** YAML frontmatter + the exact handoff template above + a `## Related` section.

Frontmatter:

```yaml
---
tags:
  - session
  - area/work        # light tag for whichever area(s) this touched, e.g. area/work · area/personal · project/<name>
date: YYYY-MM-DD
topics: [billing, stripe-webhook]   # short topic keys, used for cross-session search
---
```

**Wikilink rule (this is the point of the file) — only applies if the user's setup uses a linked-notes vault (e.g. Obsidian):**

1. Inside the note body, reference every note it concerns as a `[[wikilink]]`, not a backtick path — e.g. `[[client-acme]]`, `[[billing-system]]`. For notes whose basename is ambiguous (like a project folder's `README.md`), use a path link with alias: `[[projects/acme-app/README|acme-app]]`.
2. End the note with `## Related` listing every related note as a wikilink — this guarantees graph edges even when inline links are sparse.
3. **Update the hubs:** for each project/topic note that this session materially touched, append one line to that note under a `## Session Log` section (create the section at the bottom if missing):
   `- [[YYYY-MM-DD <slug>]] — <one-line summary of what changed>`
   This is what makes a topic's history readable in one place: open the project note, see every session that moved it.
4. If the user isn't using a linked-notes vault, skip wikilinks and just use relative paths — the folder + frontmatter convention still stands.

## Hard rules

1. **File + chat, always both.** The note in `sessions/` is the durable memory; the chat copy is for immediate continuation. Never skip either.
2. **Never invent state.** If a section has nothing to report, write "none" — do not omit the section. Structure stability is the whole point.
3. **Absolute paths in the chat copy; wikilinks (or relative paths) in the file copy.** The next agent may have a different working directory; the vault wants graph edges where applicable. In the file, give absolute paths in code spans where a command needs them, but reference notes as wikilinks when the vault supports it.
4. **If a plan file drove the session, name it first** in "Key files" so the next agent reads it before anything else.
5. **No emojis, no hype, no "great job" summaries.** Terse and concrete — paths, commands, shell IDs, decisions. Match the tone of a seasoned engineer handing off at end-of-shift.
6. **Background process IDs are critical.** If any `run_in_background` shells were started, their IDs must appear in "Running state" with the kill command — the next agent cannot find them otherwise.
7. **Session Log lines are one line each.** The detail lives in the session note; the hub gets a link + a clause, nothing more.

## Anti-patterns — do not do these

- Summarizing the last 3 turns and calling it a handoff.
- Listing files by relative path in the chat copy.
- Skipping the "Running state" section because "nothing is running" — write "none" instead.
- Mixing session notes into a separate knowledge base meant for durable reference material — operational memory and durable knowledge are different things; keep session notes in `sessions/`.
- Backtick paths where a wikilink belongs (in the file copy, if the vault supports wikilinks).
- Adding a "what went well / what went poorly" retrospective. This isn't a retro.
- Recommending next steps beyond the single "Pick up here" line. The next agent decides; you just hand off.
- Forgetting the hub-update step — a session note nothing links TO is an orphan; the `## Session Log` line on the touched project/topic note is mandatory whenever the vault uses linked notes.
