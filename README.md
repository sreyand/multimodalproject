# The Most Productive Day Ever

An interactive web essay, branching full-day desk simulation, and research-backed productivity tool field guide exploring **how productivity trackers shape our daily choices, what real tools get right and wrong, and why automated metrics cannot stand in for human judgment**.

Primary deliverable: [`The Most Productive Day Ever.html`](./The%20Most%20Productive%20Day%20Ever.html) (single-file vanilla HTML/CSS/JS application — zero build steps, zero dependencies).

---

## 1. Repository Contents & Setup

| File | Purpose |
| :--- | :--- |
| [`The Most Productive Day Ever.html`](./The%20Most%20Productive%20Day%20Ever.html) | Complete application: Peppy Retro OS stylesheet, 10-tool dataset, simulation engine, dual-device workspace, ending reveal, field guide, and interactive debrief (~3,330 lines). |
| [`README.md`](./README.md) | Project documentation, architecture reference, gameplay & scoring breakdown, and roadmap for improvements. |
| [`.gitattributes`](./.gitattributes) | Git line-ending normalization (`* text=auto`). |

### Running Locally
No package manager, bundler, or backend is required:

1. **Direct file open:** Double-click `The Most Productive Day Ever.html` in your file explorer, or open it in any modern browser.
2. **Local static server (recommended for clean reloads / browser testing):**
   ```powershell
   # From the repository root:
   python -m http.server 18923
   ```
   Then visit `http://127.0.0.1:18923/The%20Most%20Productive%20Day%20Ever.html`.
3. **External runtime dependency:** Loads `Bricolage Grotesque`, `Plus Jakarta Sans`, and `Space Mono` from Google Fonts (`https://fonts.googleapis.com`), with clean system fallbacks (`Segoe UI`, `system-ui`, `SFMono-Regular`, `Consolas`) when offline.

---

## 2. Experience Flow & Scene Architecture

The application renders a single `#app` root driven by `state.scene` and delegated button clicks (`button[data-action]`):

1. **`intro` (`renderIntro`)**
   - Minimal centered title screen (`INTERACTIVE DAY SIM` · `8:30 AM - NIGHT`) with **Start →** (`go-blurb`) and **Browse the 10-Tool Guide** (`go-explorer`).
2. **`blurb` (`renderBlurb`)**
   - Sets up the central question inside `TUESDAY_830AM.TXT` (*"How much do productivity apps actually help?"*) and introduces your desk setup (`Calendar`, `To-Do List`, `Focus Mode`, `Study Timer`) before clicking **Open your laptop (8:30 AM) →** (`start`).
3. **`desk` (`renderDesk`)**
   - Opens with a blurred, centered 2-step onboarding modal (`tourStep`: `1` Laptop Dock → `2` Phone Apps & Focus Mode → `0` Dismissed).
   - Main workspace features a live clock, urgent unread indicator, **Sound On/Off** Web Audio toggle, **Tool Field Guide** jump, **Start over** reset, desk ambience props (`Hot Coffee`, `Ramen`, `Dinner Out`, `Desk Takeout`, `TA Tips`), toast banner, and two interactive devices side-by-side: **MacBook** + **iPhone**.
4. **`ending` (`renderEnding`) — Two-Beat Reveal**
   - **Beat 1 (`helpVerdict === null`):** Blocks scores behind `TUESDAY_NIGHT_CHECKIN.TXT` and asks: *"Before checking the numbers — did these tools actually help today?"* (`Yes` / `Mixed` / `No`).
   - **Beat 2 (`helpVerdict !== null`):** Responds with a tailored headline reacting to both your gut answer and actual performance, displaying **What Actually Happened** (5 real-life outcome cards) side-by-side against **What Your 4 Apps Graded** (4 percentage cards + optional `Compare with previous Tuesday`).
5. **`explorer` (`renderExplorer`) — 10-Tool Field Guide**
   - Filterable card shelf (`All (10)`, `Planning (4)`, `Focus (2)`, `Tracking (2)`, `Memory (2)`) with spotlight modal pages, peer-reviewed research panels, and a **Save to toolkit (up to 3)** bookmark state carried into the debrief.
6. **`debrief` (`renderDebrief`) — Main Takeaway & 2-Rule Reset**
   - Synthesizes `01 · Trade-Offs`, `02 · Blind Spots`, and `03 · The Catch`, followed by **`MY_TOOLKIT_RULE.TXT`**: two pill selectors generating a personalized rule sentence plus an optional reflection textarea.

---

## 3. Simulation Mechanics & Dual-Device Design

The simulation models a single busy college Tuesday from **`8:30 AM` (`now = 0`)** to **`11:30 PM+` (`now >= 900`)**. Ambient sky warmth shifts across `morning`, `noon` (`12:00 PM+`), `sunset` (`4:30 PM+`), and `night` (`6:30 PM+`, automatically switching both the MacBook and iPhone into Dark Mode `.is-night`).

### 3.1 MacBook Apps (`state.activeApp`)
* **Mail (`mail`):**
  * `8:02 AM` — **TA Marcus**: 10:00–11:00 AM Bio 204 office hours (`go_ta`, `55m`, closes at `11:15 AM` / `now = 165`) that unlock Ch. 7 exam scope tips in `Notes`.
  * `8:22 AM` — **Elena (Design Club)**: "Urgent" club flyer font tweak before noon (`chores_elena`, `35m`, closes at `12:00 PM` / `now = 210`).
  * `1:45 PM` (`now >= 315`) — **Prof. Lin**: 1 undergraduate molecular lab interview spot due at **`5:00 PM`** (`reply_lin`, `35m`). Held silently behind Focus Mode if enabled, though still replyable if you manually open Mail and click Prof. Lin's thread.
* **Calendar (`calendar`):**
  * Starts at `8:30 AM` as a **completely blank visual hour grid** (`renderCalendarTimeline`).
  * Offers `plan_board` (`30m` to fill & color-code the whole Tuesday + 18 subtasks before noon), or lets you skip planning so events only populate organically as you live them (`TA Marcus`, `Ramen w/ Sam`, `3:00 PM Bio Lab`, `Quiz w/ Devon`, etc.). Also offers midday/dinner phone shortcuts, `replan_cal` (`35m` evening tidy-up), and late-night shutdown (`night_sleep`).
* **Slides (`slides`):**
  * Progresses `Section 3` for the `3:00 PM` Bio Lab Presentation through `slidesProgress` `0 → 1 (50m) → 2 (45m) → 3 (35m)`.
  * If finished before `1:20 PM` (`now < 290`), guides you naturally into Bio Notes, `wait_midday` (to `12:30 PM`), or `wait_prepres` (to `1:20 PM`) so early work never warps past lunch or Maya's alert.
  * At `1:20 PM` (`now >= 290`), **Maya Chen** flags uncalibrated Tuesday numbers; you can `sync_maya` (`25m`, yielding `Synced Win` if `slidesProgress >= 2`), brush her off (`brush_maya` → `solo_rush`), or bail (`bail_slides` → `missed`).
  * `finish_pres` (`now >= 290`) credits `+25m` of rehearsal focus and completes the `3:00 PM` seminar cleanly.
* **Notes (`notes`):**
  * Progressive study stages that never repeat identical buttons:
    * `soloStep 0`: **Sketch Ch. 6 pathways from memory** (`50m`)
    * `soloStep 1`: **Test yourself cold on Ch. 7 loops / triggers** (`50m`)
    * `soloStep 2` (optional once): **Run one quick 25m timed mock free-response** (`quiz_polish`, `25m`)
    * Passive highlighting (`skim_notes`, `45m`) progresses across 2 capped passes (*Highlight Ch. 6–7* → *Re-read highlights*), updating `passiveMins` without improving `studyDepth`.
  * Afternoon fresh-air walk (`walk_reset`, `35m`, available `3:40 PM – 6:10 PM`), `7:15 PM` Discord quiz with Devon (`quiz_devon`, `55m`), and late-night push (`night_grind`, up to `11:30 PM`) vs. clean sleep (`night_sleep`).
* **To-Do List (`tasks`):**
  * Shares `getTodoItems()` (`4` items initially, `5` once Prof. Lin's open email is visible). Demonstrates how task lists grant the exact same `+1` checkmark for trivial chores as for a 25% midterm.

### 3.2 iPhone (`state.phoneApp` + `state.phoneView` + `Focus Mode`)
The smartphone on the right of the desk includes a live **Home Screen**, persistent 5-tab bottom bar (`Home · Msgs · Timer · To-Do · Cal`), and a top **Focus Mode** switch (`toggle-lockbox`):

* **Messages (`messages`):**
  * **Maya Chen:** `8:14 AM` starter, `1:20 PM` calibration emergency (`sync_maya` bridge), and post-3 PM fallout (`apologize_maya`, `35m`, if `missed` or `late`).
  * **Sam (Roommate):** `12:30 PM` ramen invite (`lunch_sam` `35m`, `lunch_snack` `15m`, or `lunch_skip` `10m`) and `5:30 PM` Taco Tuesday dinner invite (`dinner_clean` to `7:30 PM`, `dinner_late` to `8:15 PM`, or `dinner_skip`).
  * **Devon:** Morning robotics lab fail clip (`watch_clip` `35m` scroll trap vs. `ignore_clip`), `7:15 PM` Discord Ch. 6–7 quizzing invite (`quiz_devon`), and late-night short video scrolling (`night_scroll` → `12:45 AM` revenge scroll ending).
* **Study Timer (`timer`):**
  * Displays `CURRENT STREAK`, `maxStreak`, and progress toward the `300m` daily goal.
  * Stepping away for Sam's lunch, dinner, a walk, or Devon's clip calls `breakStreak(reason)`, visibly displaying a red break warning (`"Streak dropped to 0m after ..."`). Late at night (`9:00 PM+`), lets you keep pushing toward `300m` or stop and sleep.
* **To-Do List (`todo`) & Calendar (`calendar`):**
  * Mobile companion views backed by `getTodoItems()` and `renderCalendarTimeline(true)`, letting you clear morning chores, fill your blank schedule, or jump straight to laptop apps / Sam's texts. Home tile reads `"Blank today"` until blocks are planned or logged.
* **Focus Mode (`state.lockbox`):**
  * Silences `Messages` behind `"Messages Paused (Focus Mode)"` while leaving **Home**, **Study Timer**, **To-Do**, and **Calendar** usable.
  * Can silently hide Maya (`1:20 PM`), Prof. Lin (`1:45 PM`), and Devon (`7:15 PM`) alerts while active, revealing held alerts when toggled OFF (`usedFocusMode` remains recorded).

---

## 4. Outcome & Verdict Evaluation (`evaluateOutcomes()`)

At night's end, five real-life outcomes are evaluated alongside four independent app scores:

* **5 Real-Life Outcomes:**
  1. `3:00 PM Bio Presentation`: `Synced Win` / `Solo Scramble` / `Late Submission` / `Left Maya Hanging`
  2. `Tomorrow's 9 AM Midterm`: `Ready (Quizzed + Slept)` (`studyDepth >= 2` + `clean_sleep`) / `Sleep-Thin Prep` / `Partial Prep` / `Highlights Only` / `Unprepared`
  3. `Prof. Lin's 5 PM Lab Spot`: `Strong Pitch Sent` / `Rushed Pitch Sent` (when drained from skipping lunch + dinner + walk) / `Missed 5:00 PM Cutoff`
  4. `Sleep & Headspace`: `Human & Rested` / `Hanging In` / `Wired & Exhausted` / `Late Video Scroll (12:45 AM)`
  5. `Maya, Sam & Devon`: `Connected` / `Mixed Signals` / `Isolated / Strained`
* **4 Automated App Scores:**
  1. **CALENDAR:** `100%` if `scheduledBoard` (`30m`), `85%` if `reorganizedLater`, else `55%` (penalizes leaving the morning grid unscheduled even on great days).
  2. **TO-DO LIST:** Percentage of actual visible checkboxes completed (`todoCount / todoTotal`, `4` or `5`).
  3. **FOCUS MODE / BLOCKER:** `100%` if ending with Focus Mode `ON`, `85%` if toggled during the day (`usedFocusMode`), `40%` if `devonClipWatched`, else `65%`.
  4. **STUDY TIMER:** `Math.min(100, Math.round((focusMins / 300) * 100))`, with copy conditioned on `nightOutcome`, `streakWipedCount`, and `focusMins` (no false streak-wipe accusations when no breaks occurred).

---

## 5. Field Guide Dataset (`TOOL_CATEGORIES`)

| # | Category | Group | Example Tools | Research / Practical Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Calendars & Time-Blockers** | Planning | Google Calendar, Notion Calendar, Sunsama | Baker et al. (2019), *Research in Higher Education* ([DOI](https://doi.org/10.1007/s11162-018-9521-3)) |
| 2 | **To-Do Lists & Task Apps** | Planning | Todoist, TickTick, Apple Reminders | Masicampo & Baumeister (2011), *J. Personality & Social Psych* ([PubMed](https://pubmed.ncbi.nlm.nih.gov/21668124/)) |
| 3 | **Kanban Boards & Workspaces** | Planning | Notion, Trello, Asana | Practical rule of thumb (10-minute setup cap) |
| 4 | **App & Website Blockers** | Focus | Opal, Freedom, Cold Turkey | Castelo et al. (2025), *PNAS Nexus* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11834938/)) |
| 5 | **Focus & Interval Timers** | Focus | Forest, Pomofocus, Focus Keeper | Göksu, Wiradhany, & de Bruin (2026), *Behavioral Sciences* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13405840/)) |
| 6 | **Time & Screen Trackers** | Tracking | RescueTime, Toggl Track, Apple Screen Time | Roediger & Karpicke (2006), *Psychological Science* (`5 min` vs `1 week` toggle) ([PDF](https://psychnet.wustl.edu/memory/wp-content/uploads/2018/04/Roediger-Karpicke-2006_PsychSci.pdf)) |
| 7 | **Habit Trackers & Streaks** | Tracking | Habitica, Streaks, Finch | Etkin (2016), *Journal of Consumer Research* ([JCR](https://academic.oup.com/jcr/article-abstract/42/6/967/2359337)) |
| 8 | **Active Recall & Note Tools** | Memory | Anki, Quizlet, Obsidian | Roediger & Karpicke (2006), `61%` vs `40%` retention bars |
| 9 | **Body-Doubling & Focus Audio** | Memory | Focusmate, Brain.fm, Endel | Practical rule of thumb (use only to start, skip paid friction) |
| 10 | **AI Auto-Schedulers** | Planning | Motion, Reclaim, Clockwise | Practical rule of thumb (protect unscheduled rest buffers) |

---

## 6. Design Craft & Technical Details

* **Visual System:** Butter-paper `#FFF9EE` background with 22px dot-grid, `2px solid #16181D` borders, crisp `3px–4px` hard drop shadows, macOS-style window bars/dock, and iPhone Dynamic Island/home-widget chrome.
* **Audio Synthesizer (`playCue`):** Pure Web Audio `AudioContext` triangle-wave cues (`click`, `ping`, `win`) requiring zero external audio assets.
* **Accessibility:** Semantic headings (`h1`/`h2`), `aria-pressed` states, `aria-modal="true"` on the onboarding guide, `prefers-reduced-motion` fallback, and automatic focus restoration (`[data-focus]`) across view updates.

---

## 7. Places for Improvement & Future Roadmap

1. **Persist Progress in `localStorage`:**
   - Currently refreshing the browser wipes `state`, `previousRun`, starred toolkit tools, and the user's written reflection. Saving `state` + `previousRun` to `localStorage` (with a clean reset on **Start over**) would protect runs across accidental reloads.
2. **Checked-In Automated Test Suite:**
   - The repo currently ships only the single HTML file without an automated test runner. Checking in a lightweight Node simulation/smoke suite (plus optional Playwright desktop/mobile `390×844` layout checks) would protect timeline triggers, ending copy, and responsive grids as new branches are added.
3. **Study Timer Target Tension Balance:**
   - On a thorough balanced Tuesday (`go_ta` + `slides` + `reply_lin` + `quiz_devon`), players regularly hit `300m–370m / 300m` by `9:30–10:00 PM` even while taking meals and a walk. Tuning `STREAK_TARGET` (e.g., to `330m–360m`) or slightly trimming per-block focus minutes would make the Study Timer's temptation to skip lunch or push to `11:30 PM` bite much harder.
4. **Evening Window Decoupling (`dinner_clean` / `walk_reset` / `replan_cal`):**
   - Right now choosing **Dinner w/ Sam** (`dinner_clean`, `"To 7:30 PM"`) immediately jumps the clock from `5:30 PM` to `7:30 PM`. If the player hasn't reorganized their evening calendar (`replan_cal`) or walked (`walk_reset`) before `5:30 PM`, jumping straight to `7:30 PM` closes the `3:40–6:10 PM` / `3:00–6:30 PM` windows. Splitting `5:30–6:30 PM` study/prep from the `6:30–7:30 PM` meal would preserve evening flexibility.
5. **Interactive Micro-Play Inside `Notes` & `Devon's Clip`:**
   - Making Ch. 6 / Ch. 7 recall inside `Notes` feature 2 quick interactive mini-flashcards (instead of a single summary action click), and giving Devon's `0:42` clip / `12:45 AM` scroll a brief in-phone `Loop` feed micro-moment, would deepen tactile engagement.
6. **Richer `Compare with previous Tuesday` Diffs:**
   - Expanding `previousRun` comparison in `renderEnding()` to compare **real-life outcomes** (`Maya, Sam & Devon`, `Sleep`, `Lin Lab Spot`, `Streak wipes`) alongside the 4 app scores would make second runs even more illuminating.
7. **Keyboard & Screen-Reader Polish:**
   - Add `Escape` key handling to close the 2-step desk onboarding tour (`tourStep = 0`) and Field Guide spotlight (`ex-close`), arrow-key navigation across `.mac-dock` and `.ios-tabbar`, and `aria-live="polite"` on `.desk-toast` so urgent messages announce cleanly to screen readers.
8. **Exportable `MY_TOOLKIT_RULE.TXT` Artifact:**
   - Add a **Copy my rule** button (and/or printable summary style) on the final Debrief screen so students and workshop readers can keep their custom 2-Rule Reset and starred tools.
