# Fable 5 Build Prompt — "Cadence"

> Paste everything between the lines below into Fable 5. It's self-contained.
> If you'd rather build a pure-Swift app, see the note at the very bottom.

---

Build me a native **macOS menu-bar app** called **Cadence** — my personal version of
DeskMinder. It's a single-user, local-only work-logging tool. No accounts, no cloud,
no network. Everything stays on my Mac.

## Stack
- **Tauri v2** with a **React + TypeScript** frontend, styled with **Tailwind CSS**.
- **SQLite** for local storage (via the Tauri SQL plugin), stored in the app's
  application-support directory.
- Ship a proper macOS `.app` / `.dmg`. Support Light and Dark mode.

## Visual design — "Warm Paper & Clay"
Match the accompanying `ui-mockup.html` design board exactly — it renders every screen.
Do NOT make this look like a generic AI-generated app. The aesthetic is anchored in a
real-world object: a potter's studio / a worn leather journal on a wooden desk. Warm,
tactile, human, calm.

- **Palette (use as design tokens):** Paper cream `#F4EDE1` (backgrounds), Card `#FBF7EF`
  (raised surfaces), Sand `#E7D9C4` (borders/dividers/chips), **Clay `#C56B4A`** (the one
  primary accent — used sparingly), Ink `#2B2B33` (text), Sage `#8A9A7B` (calm secondary
  accent), Ochre `#C08A3E` (a tag color). Clay-deep `#A9542F` for pressed states.
- **Type:** a serif for headings and the timer numerals (Iowan Old Style / Palatino /
  Georgia stack); the system sans (SF Pro) for all body and UI text.
- **Feel:** rounded cards (12–16px radius), generous spacing, a very subtle paper grain on
  surfaces, soft shadows, a single clay accent. The countdown is a circular ring (clay arc
  on a sand track). The check-in modal has a thin clay→sage gradient strip at the top and
  reads as a calm prompt, never an error/alarm.
- Provide the palette as CSS variables / a theme file so the other three worlds in the
  design notes (Nightshift Brass dark, Herbarium, Coastal Morning) can be swapped in later.

## What the app does (core loop)
1. **Start a work session.** From the menu-bar dropdown I hit "Start Working." A small
   sheet asks for a **start time** (defaults to now, editable) and a **planned end
   time**. On confirm, a repeating **15-minute timer** begins (interval configurable in
   Settings; default 15 minutes).
2. **Every 15 minutes, hard-interrupt me.** A modal window snaps to the **front**,
   is **always-on-top**, and **steals focus**. It has:
   - A required text field: **"What did you do the last 15 minutes?"**
   - An optional text field: **"What will you do next 15 minutes?"** — pre-filled with
     my previous answer's "next" note if there was one.
   - A **category/tag** picker (chips: recent + default categories + free text entry).
   - A **"Save & Continue"** button that is **disabled until the required field has
     text**. There is **no close button, no click-away dismiss, and Escape does
     nothing** — I must answer to proceed. This is intentional.
   On save: persist the completed block, reset the timer to 15:00, continue the loop.
   The countdown **pauses while the modal is open** and the next interval starts only
   after I save.
3. **Pause / Resume.** A "Pause" control stops the timer (lunch, meetings) and records
   a paused span; "Resume" starts a fresh 15-minute block. Paused time must **not**
   count as worked time.
4. **End the day.** "End Working" closes the session and shows today's full log. If the
   **planned end time passes**, don't hard-stop — on the next check-in show a gentle
   prompt: "Planned end reached — End day or extend?"
5. **Review & export.** A day-log window lists every block chronologically
   (time range, what I did, next-intention, category), shows totals (worked time,
   number of blocks, and a **per-category breakdown**), and can **export the day to
   Markdown, CSV, and plain text**.

## Menu-bar behavior
- Menu-bar icon always present. When a session is running, show a **live countdown**
  (MM:SS) to the next check-in, plus my current "next" intention and Pause/End buttons.
- When idle: a "Start Working" button. When paused: a "Resume" button.

## Screens
- **Menu-bar dropdown** (primary control surface, per above).
- **Start Session sheet** (start time + planned end time).
- **Check-in modal** (the hard interrupt, per above).
- **Day log window** (date picker, totals + per-category breakdown, table of blocks,
  export buttons).
- **Settings** (interval minutes default 15, launch-at-login toggle, editable default
  categories, and a toggle to optionally dim the screen behind the check-in modal).

## Data model (SQLite)
- **Session**: id, date (local YYYY-MM-DD), started_at, planned_end_at, ended_at
  (nullable), status (active | paused | ended).
- **Block**: id, session_id, index, started_at, ended_at, did_text (required),
  next_text (nullable), category (nullable), duration_min. duration_min =
  interval minus any paused minutes within it; the final block when I end early is
  trimmed to actual elapsed time.
- **Pause**: id, session_id, started_at, ended_at (nullable while paused).
- **Settings**: interval_minutes (default 15), launch_at_login (bool),
  default_categories (json array), modal_dim_background (bool).

## Important edge cases (handle these)
- If the app quits mid-session, on relaunch detect the unfinished session and offer to
  **Resume** or **End** it (handle the time gap sensibly).
- If the Mac **sleeps/locks** and a check-in becomes overdue, fire the modal immediately
  on wake.
- The 15-minute timer must survive the modal being open (countdown freezes while I type).
- **Launch at login** should be an optional toggle in Settings.

## Explicitly OUT of scope for this v1 (do not build)
Idle/away auto-detection, weekly/monthly charts, editing past blocks, cloud/iCloud sync,
Notion/Calendar export, multiple projects. Keep v1 focused and shippable.

## Definition of done
I can start a session; every 15 minutes an un-ignorable modal asks what I did and what's
next and won't let me continue until I answer; I can pause for lunch and resume without
polluting logged time; I can tag blocks and see a per-category breakdown; at end of day I
can read and export the full log to Markdown; all data is local; the app lives in my menu
bar and can launch at login.

Please build the full app, including the SQLite schema/migrations, the Tauri window and
tray configuration for an always-on-top focus-stealing modal, the React UI for all
screens, and the export logic. Give me clear instructions to build and run it on macOS.

---

### Note: want a pure-Swift version instead?
Replace the Stack section with: "Build a native **SwiftUI** macOS app using
`MenuBarExtra` for the menu-bar presence and **SwiftData** (or SQLite via GRDB) for
local storage. Use an always-on-top, focus-stealing `NSWindow`/`NSPanel` for the
check-in modal." Everything else in this prompt stays the same.
