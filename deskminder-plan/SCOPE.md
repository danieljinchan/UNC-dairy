# Cadence — Project Scope

> Working name: **Cadence** (rename freely). Your personal, native version of DeskMinder:
> a macOS app that bookends your workday with a start/end time and forces a short
> reflection every 15 minutes, so at day's end you have a complete log of what you did.

---

## 1. The one-sentence pitch

A native macOS menu-bar app. You clock in with a planned end time, it runs a repeating
15-minute timer, and every time the timer fires it **hard-interrupts** you with a modal:
"What did you just do?" + "What's next?" At the end of the day you get a clean,
exportable log of your 15-minute blocks.

---

## 2. Core user flow (the loop)

```
1. START DAY
   - You open the app (menu-bar icon) and hit "Start Working".
   - You enter: start time (default = now) + planned end time.
   - The 15-minute timer begins.

2. EVERY 15 MINUTES  (the hard interrupt)
   - A modal window snaps to the front, always-on-top, and takes focus.
   - It shows two fields:
       a. "What did you do the last 15 min?"  -> logs the block that just ended
       b. "What will you do the next 15 min?" -> your intention for the next block
   - You cannot dismiss it until "What did you do" is filled in.
   - On submit: the block is saved, the timer resets to 15:00, loop continues.

3. PAUSE / RESUME  (v1)
   - Hit "Pause" for lunch/meetings. Timer stops, no interrupts.
   - "Resume" restarts the current 15-min block. Paused spans are recorded
     (start/end) so they don't count as work.

4. END DAY
   - Hit "End Working" (or the planned end time passes -> prompt to end or extend).
   - The session closes. You see today's full log.

5. REVIEW & EXPORT  (v1)
   - A day view lists every block: time range, what you did, category/tag.
   - Export the day to Markdown / CSV / plain text.
```

---

## 3. Feature scope

### v1 (build this)
- [x] **Start/End a work session** with a start time and a planned end time.
- [x] **Repeating 15-minute timer** (interval configurable in Settings, default 15).
- [x] **Hard-interrupt check-in modal**: always-on-top, focus-stealing, blocks until
      the "what did you do" field is filled.
- [x] **Two-field capture**: past block (required) + next-block intention (optional).
- [x] **Pause & resume** the session; paused time is excluded from work time.
- [x] **Categories / tags** per block (e.g. `#coding`, `#meeting`, `#email`) with an
      end-of-day summary grouped by category.
- [x] **Daily log view**: chronological list of blocks for the selected day.
- [x] **Export** the day to Markdown, CSV, and plain text.
- [x] **Menu-bar presence**: icon + live countdown to next check-in; quick Start/Pause/End.
- [x] **Local-only storage**: everything stays on the Mac (SQLite). No account, no cloud.
- [x] **Launch at login** (optional toggle) + basic Settings.

### Nice-to-have (explicitly LATER — do not build in v1)
- Idle/away detection (auto-pause when keyboard/mouse idle past a threshold).
- Weekly/monthly rollups and charts.
- Editing/back-filling a block after the fact from the day view.
- iCloud sync or export to Notion/Calendar.
- Reminders/nudges for a missed check-in escalation.
- Multiple named projects with separate logs.

---

## 4. UX / screens

1. **Menu-bar dropdown** (primary control surface)
   - When idle: "Start Working" button.
   - When running: countdown `MM:SS` to next check-in, current block intention,
     Pause and End buttons.
   - When paused: "Paused — Resume" button.

2. **Start Session sheet**
   - Start time (defaults to now, editable), Planned end time. "Start" button.

3. **Check-in modal** (the hard interrupt)
   - Big heading: "What did you do the last 15 minutes?" (required text field).
   - "What's next?" (optional text field, pre-filled with your previous "next" note).
   - Category/tag picker (chips; recent + free entry).
   - "Save & Continue" (disabled until the required field has text).
   - No close button / no click-away. Escape does nothing. This is intentional.

4. **Day log window**
   - Header: date picker, totals (worked time, # blocks, per-category breakdown).
   - Table: `Time range | What you did | Next-intention | Category`.
   - Buttons: Export (Markdown / CSV / TXT).

5. **Settings**
   - Interval minutes (default 15), Launch at login, default categories,
     modal aggressiveness (keep on top vs. also dim the screen behind).

### Look & feel
- Clean, minimal, native-feeling. System font (SF), respects Light/Dark mode.
- Rounded cards, generous spacing, one accent color. No clutter.
- The check-in modal should feel calm, not alarming — a focused prompt, not an error.

---

## 5. Data model

```
Session
  id              (uuid)
  date            (YYYY-MM-DD, local)
  started_at      (timestamp)
  planned_end_at  (timestamp)
  ended_at        (timestamp, nullable while active)
  status          (active | paused | ended)

Block                      # one per completed 15-min interval
  id              (uuid)
  session_id      (fk)
  index           (1,2,3… within the session)
  started_at      (timestamp)
  ended_at        (timestamp)
  did_text        (string, required)   # "what did you do"
  next_text       (string, nullable)   # "what's next"
  category        (string, nullable)
  duration_min    (int)                # usually = interval, less if paused/ended mid-block

Pause
  id              (uuid)
  session_id      (fk)
  started_at      (timestamp)
  ended_at        (timestamp, nullable while paused)

Settings          # single row / key-value
  interval_minutes        (int, default 15)
  launch_at_login         (bool)
  default_categories      (json array of strings)
  modal_dim_background     (bool)
```

Store as **SQLite** in the app's application-support directory. Nothing leaves the device.

---

## 6. Timer & interrupt behavior (the important edge cases)

- The 15-min timer must survive the modal being open: the countdown pauses while you're
  filling in the check-in, and the next interval starts only after you hit Save.
- If the app is closed/quit mid-session, on relaunch: detect the unfinished session and
  offer to **resume** or **end** it (mark the gap appropriately).
- If the Mac sleeps/locks: on wake, if a check-in is overdue, fire it immediately.
- When the **planned end time** passes: don't hard-stop — surface a gentle prompt on the
  next check-in ("Planned end reached — End day or extend?").
- Pause must stop the countdown and record a Pause row; Resume starts a fresh block clock.
- A block's `duration_min` is (interval − any paused minutes inside it), and the final
  block when you End early is trimmed to actual elapsed time.

---

## 7. Recommended tech stack

**Primary recommendation: Tauri v2 + React + TypeScript + SQLite.**
- Genuinely native-feeling, tiny binary, low memory.
- First-class support for: menu-bar/tray icon, always-on-top + focus-stealing windows,
  native notifications, launch-at-login, and local SQLite.
- Frontend is React/TS so the UI is fast to build and easy to style (Tailwind).
- Ships a real `.app` / `.dmg` for macOS.

**Alternative (most "Mac-native"): SwiftUI + `MenuBarExtra` + SwiftData/SQLite.**
- The most native possible; ideal if you're happy opening it in Xcode to build/run.
- Choose this if you value pure-Apple over cross-platform.

**Avoid for v1:** Electron (heavier, less "native" feel for a tiny utility).

> Decision: default to **Tauri v2** unless you specifically want a pure-Swift app.
> The Fable 5 prompt (`PROMPT.md`) is written for the Tauri stack, with a note on how
> to switch it to SwiftUI.

---

## 8. Milestones (suggested build order for Fable 5)

1. **Skeleton**: Tauri app boots, menu-bar icon, empty windows, SQLite wired up.
2. **Session lifecycle**: Start → active state → End; persist Session rows.
3. **The 15-min loop + hard-interrupt modal**: timer, always-on-top modal, required
   field gating, save Block, reset. (This is the heart — get it right.)
4. **Pause/Resume** with Pause rows and correct duration math.
5. **Categories/tags** on the modal + per-category day totals.
6. **Day log view** + **export** (Markdown/CSV/TXT).
7. **Settings** (interval, launch-at-login, default categories) + polish (Dark mode, animations).

---

## 9. Definition of done (v1)

- I can start a session, and every 15 minutes a modal I can't ignore asks what I did and
  what's next; it won't let me continue until I answer.
- I can pause for lunch and resume without polluting my logged time.
- I can tag blocks and see a per-category breakdown.
- At end of day I can read the full log and export it to Markdown.
- All data is local; the app launches at login and lives in my menu bar.
