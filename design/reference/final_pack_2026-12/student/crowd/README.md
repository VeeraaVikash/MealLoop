# Student · Crowd sheet

**Workflow in one line:** Tap the crowd row on Home to see how busy the mess is, in a simple sheet.

**Cross-links:** Uses entry counts from the door scanner.

**Suggested branch when building:** `feat/student-crowd-sheet` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_crowd_sheet_busy`
- `02_crowd_sheet_quiet`
- `03_crowd_sheet_closed`
- `04_crowd_sheet_not_enough_entries`
- `05_crowd_sheet_offline_saved`
- `06_crowd_sheet_failed`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.8 Crowd sheet (replaces the Crowd page)

[CONFIRMED] by the owner: make it a sheet from Home with no separate page, keep it very simple, no cards, no pull-up extension. Mock approved in chat on 6 Dec (final frame: "Busy", one line of counts, chart, live line).

| Piece | Today on `main` | New |
|---|---|---|
| How it opens | The Crowd row pushes the `.crowd` route: `MLScreen` page with a black hero, chart and two tiles. | The Crowd row presents a native `.sheet`. One size only (medium). Grab handle and the system Close button. No second detent, no history list. The pushed page and its route are removed. [VERIFY] nothing else navigates to `.crowd`. |
| Level | Black hero with eyebrow, 34 pt level and a lime mono detail. | Plain 34 pt bold title: "Busy", "Quiet" or "Closed". No black hero, no card. |
| Counts | Tiles "Wait now" and "At the busiest". | One line of text: "477 entered · 84 still expected · Main Mess". "Entered" is a count of door entries. Never "present": entry scans cannot prove who is inside. "Still expected" means said I'm in and not entered yet. |
| Chart | `CrowdChart`, "Today, every 15 minutes", eight bars, best slot marked with a dot. | Same chart, title kept as "Recorded entries, every 15 minutes". Counts above bars, time labels under every second bar. Current slot lime. Slots still to come are dashed stubs. No best-time dot. |
| Live | Static. | Refreshes about every minute while the sheet is open. The current bar grows. A small line under the chart: "Live · updated 1:13 PM". The refresh task stops when the sheet closes. |
| Wait line | "Wait now · about N min" in the hero. | Dropped. [DECISION] bring it back as a short line if wanted. |
| States | Loaded or stale, offline with saved reading, offline with nothing saved, empty, failed, loading. | Same states, drawn inside the sheet. Closed between meals shows the last meal's final chart with the title "Closed". Not enough entries and failed keep the dashed outline because the data is genuinely unavailable. |

Left out on purpose, with the reason:
- Who has left, or "inside now": entry scans cannot show it, and no counter exists yet.
- A rolling "last 20 minutes" row, tiles and any card: the owner wants it simple.
- Earlier meals when the sheet is dragged up: the owner judged it not useful to a student. The sheet has no second size, so there is nothing to drag.

Exit counting later (not part of this build) [SUGGESTION]:
- The crowd response carries `exit.mode`: `none` now, `estimated` or `measured` later. The sheet reads that one field.
- Reliable exit counting needs a single-file exit lane and a counter that passes a manual-count check at the busiest 15 minutes. Candidates to pilot: two ultrasonic or time-of-flight sensors in the lane, or an overhead camera counting on the device and sending only counts.
- A camera in a girls' mess needs SRM and warden approval, a posted notice, no stored video and no face recognition. [VERIFY] with SRM what the data-protection rules require. India's DPDP Rules were notified in November 2025 and the main duties apply from 13 May 2027, per the sources read in chat; this is not legal advice.
- Until a counter passes its check, the sheet says nothing about exits.

## 5. Crowd row in every case

The row is always present and always opens the Crowd sheet (section 3.8). Titles use the repository's short labels: "Quiet now", "Getting busy", "Closed now". Wording must call it an estimate and never claim occupancy from entry scans.

| State | Title | Detail | Bars | Border |
|---|---|---|---|---|
| Serving, busy | Getting busy | Estimate. [VERIFY] detail wording against `MealsCopy` ("Quieter after" in the repo) | Current bar lime | solid |
| Serving, quiet | Quiet now | Estimate. [VERIFY] detail wording against `MealsCopy` ("Busier after" per the 15 Nov list) | Current bar lime | solid |
| Between meals | Closed now | Dinner opens 7:30 PM | Grey | solid |
| After the last meal | Closed for today | Breakfast opens 7:30 AM | Grey | solid |
| Holiday, no meals | No meals today | The mess is closed | None | solid |
| Not enough data | Not enough data yet | Estimates start after a few days of entries | None | dashed |
| Offline | Can't check offline | Last saved 1:38 PM (only if a saved reading exists) | None | dashed |
| Load failed | Crowd unavailable | Pull to refresh | None | dashed |
| Outing day | Same as the state above | The outing is shown in its own line, not in this row | | |

Dashed border is used only for genuinely unavailable data.

---
