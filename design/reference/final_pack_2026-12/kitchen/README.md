# Kitchen Home · Start now and Close meal (9 Dec 2026)

**Workflow in one line:** The meal starts and closes on its own; Kitchen Staff can start it early or close it once service is done.

Figma: page `16 Redesign 9 Dec`, section "Kitchen · Home controls (9 Dec)". The rest of Kitchen keeps its older frames.

## Frames (`svg/` and `png/`)
- `01_before_the_meal` - forecast card, "Starts on its own at 12:00 PM", **Start now**
- `02_meal_is_live` - "Live since 12:00" chip, "Closes on its own at 3:30 PM", **Close meal**
- `03_close_meal_sheet` - "Close lunch now?" with Close meal and Keep open. Waste and shortage notes stay open after closing.
- `04_meal_closed` (added 11 Dec) - "Closed 2:10 PM" chip, "Closed at 2:10 PM by you.", waste and shortage notes still open, link "Closed by mistake? Reopen" (assumed; returns to `02`).

## Assumptions to confirm
- Auto-close buffer is 1 h 30 after the meal ends (SV1 decided 11 Dec). *Changed on 16 December 2026 by owner decision (ADR-008): 30 minutes after the meal ends.*
- The Reopen link on the Closed state was assumed. *Changed on 16 December 2026 by owner decision (ADR-008): the link is removed; only the Admin reopens a closed meal. The Figma frame `04_meal_closed` was redrawn on 16 December 2026; the exported SVG and PNG are not regenerated.*

## Not verified
Not run in the app. Stand-in fonts; times and counts are illustrative.

Branch: `feat/kitchen-start-close-meal`. Never `claude/...`.
