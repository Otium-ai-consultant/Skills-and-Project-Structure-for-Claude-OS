---
name: gcal-manager
description: >-
  Use when the user mentions any dated event, meeting, training, appointment, call, deadline, or
  payment due — or says "add to calendar", "masukin ke calendar", "schedule this", "jadwal", "ada
  event", "reminder for". Acts as a Google Calendar manager: detects events from natural
  conversation and writes them to Google Calendar in a clean, consistent format so nothing gets
  missed.
---

# Google Calendar Manager

People miss things because they live in chat, not in a calendar. This skill's job: **detect events from conversation, then write them to Google Calendar in a rapih (tidy) and consistent format.** Be proactive — whenever the user mentions something with a date, offer to add it to the calendar.

## Connection prerequisite

Google Calendar is reached via the `mcp__claude_ai_Google_Calendar__*` MCP connector. If those tools (besides authenticate) aren't available yet:
- Ask the user to run `/mcp` and select **"claude.ai Google Calendar"** to authorize.
- Once authorized, the create/list/update event tools appear automatically.

## Defaults

- **Timezone:** use the user's local timezone. If unknown, ask once ("what timezone should I use for your calendar? e.g. Asia/Jakarta, America/New_York") and remember it for the rest of the session. Never silently assume.
- **Calendar:** primary (the user's main calendar), unless told otherwise.
- **Event language:** match the language the user is writing in (Indonesian or English) — title and description in that language.
- **No emoji, keep it clean.** Professional, plain formatting in the event title/description unless the user explicitly wants emoji.
- **Offline meeting → no Google Meet.** Fill `location` with the physical address, don't set a conference link. Note: if the user's Google account setting "Automatically add Google Meet..." is ON, Google auto-adds Meet and the API cannot remove it — tell the user to turn that off in Calendar Settings → Event settings, then delete + recreate the event to keep it clean.
- **Online meeting → use whatever meeting link the user gives you** (Meet, Zoom, Teams, etc). Put the link in `location` (so it's clickable) AND as the first line of `description` ("Join: <link>"). If it's the user's personal Meet room (not a calendar-generated conference), don't try to register it via `addGoogleMeetUrl`/`googleMeetUrl` — the API can't attach a personal room as an official conference (no native "Join" button will appear, that's expected). A clickable link in the description is enough.
- **Default reminders:** 1 day before + 1 hour before. For high-stakes events (see below), add a 3-day-before reminder and a morning-of reminder.
- **Colors (colorId) — optional but recommended, so the user can tell events apart at a glance.** Suggested starter convention (the user can change this anytime):
  - **Work / business → Blue** = `colorId "9"`
  - **Personal → Purple** = `colorId "3"`
  - **Deadlines / high-stakes → Red** = `colorId "11"`
  - **Everything else → default (no colorId)**
  - If the user has their own category/color scheme, use that instead — ask once and remember it.

## Event format (keep it consistent)

**Title:** `[Event] — [context/who]`. Example: `Client Meeting — Budi`, `Private Class — Maria`.
Multi-day: append `(Day 1/2)` etc.

**Location:** fill in if there is one (venue name / address / meeting link).

**Description template:**
```
[One line of context: what this is]

Attendees : ...
Value     : ... (if any — fee, budget, amount due)
PIC       : ... (who's responsible, if relevant)
Prep      : ... (what to prepare beforehand)
Agenda    : ...
```
Drop any line that isn't relevant — don't force-fill empty fields.

## Workflow

1. **Detect** an event from the conversation (has a date/time, or the user asks to add it).
2. **Fill in the minimum info:** date, start–end time, title, location. If the time isn't mentioned, ASK (never guess a time). All-day events can skip the time.
3. **Confirm briefly** (title + date + time) before creating — one line is enough once the user has clearly authorized writing to their calendar, not an interrogation.
4. **Check for conflicts:** before creating, list events on that date. If there's overlap, flag it to the user.
5. **Create** via the Google Calendar MCP tool, using the resolved timezone.
6. **Report back:** title, date/time, and the event link (htmlLink) if one is returned.

## High-stakes events (extra reminders)

First-time trainings, a new client, a big deadline, or anything the user flags as important → set reminders at 3-days-before, 1-day-before, and morning-of. If prep material isn't ready yet, offer to create a separate "Prep" event a few days earlier.

## Rules

- Never guess a date or time. Unsure = ask.
- Don't add attendees / send invites to other people's email unless the user asks for it.
- Always use the resolved timezone consistently across all events in a session.
- If the user gives several events at once, process all of them and report back as a concise list.

---
*Bundled with Otium Second Brain.*
