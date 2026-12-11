# Pass Desk app (staff, special-meal passes)

Role: Pass Desk Staff, Main Mess. Tabs: Home, Alerts, Me. Redesigned 9 Dec 2026 from the owner's screenshots of the first iOS build. Frames are 318 x 648 layout mocks (scale by about 1.236 for a 393 pt phone), PNG at 2.5x. All data is sample data.

## Workflow
1. **Before the meal opens (12:00):** Home shows only "Checking opens at 12:00 PM" and a Report a problem row.
2. **During the meal:** Home *is* the live code and colour. The card is filled with the current colour, the colour is also written as a word, and the code is large. Both change on a timer ("Changes in 2 s"). The student shows their pass; staff glance and compare code and colour. That is the whole normal check. No typing, no tap, nothing recorded.
3. **Fallback, only when a student cannot show a pass:** Home row "Student can't show a pass?" opens a sheet with two options.
   - **Check last 4 digits:** type four digits, see that student's code and colour, compare with their phone. **Matches** closes. **Doesn't match** opens "Not matching" with Request a new pass or Check again.
   - **Request a new pass:** type four digits, pick one reason (Phone lost or broken, Code not showing, Wrong colour or code, Something else), optional note, **Send to Admin**.
4. **Reissue status comes back in Alerts** as plain words: Waiting, Approved, Done, Rejected. Approved shows **Mark done**; only that tap makes a request Done. Approved is never shown as Done.
5. **Report a problem:** Home row opens four choices: Can't check passes, Crowd at the desk, Food running short, Something else. Food running short asks "Which food is short?" (dish required) and goes to the kitchen at once. Everything is saved the moment it is sent; if the phone is offline it shows "Saved on this phone" with Send now. Home shows "1 open" on the Report row; Open problems lists what was reported with a status word.

## What changed (from the first build)
- Home was a black "Checking opens" card plus three rows, and the live code sat on a separate screen. Now Home is the code and colour, and the three rows are gone.
- Last 4 digits was a main action. It is now a fallback behind one row.
- The black card on Open problems, the six rows of zeros and the fixed button covering the list and tab bar are gone.
- Lime icon on Food running short removed. Lime appears only on the orbit disc, on a switch that is on, and on a button while pressed.
- Titles are 28 pt and start below the black dot. Keypads are outlined so they read on the canvas. No greyed-out button: Check stays outlined until four digits are typed, then goes black.
- Me: "Demo states" removed (debug flag only); "On shift" is plain text, not a lime pill; counts show real zeros and a dash only when unknown.
- Pass colour is never colour alone: the name is always written.

## Frames (`svg/` and `png/`)
- `01_home_before_open`
- `02_home_live` (colour card, no open problems)
- `03_home_live_one_open` ("1 open" on Report a problem)
- `04_cant_show_sheet`
- `05_check_digits`
- `06_fallback_result`
- `07_doesnt_match_sheet`
- `08_new_pass_digits`
- `09_new_pass_reason`
- `10_report_hub`
- `11_food_short_sheet`
- `12_open_problems`
- `13_alerts`
- `14_me`

Retired (only needed if this desk records entries, see PD2): Recorded, Can't record states, the old "Matches · record entry" button.

## Rules applied
Orbit backdrop; lime only on the disc, a switch that is on, and a button while pressed; primary buttons black with white text, secondary outlined; status as plain bold words with a small dot or ring; mono type only for numbers and times; text at least 12 pt; targets at least 44 pt; primary staff button 54 pt; missing data is a dash, never zero; students are never named (only last 4 digits).

## Decisions open
- **PD1.** Is the live code and colour shared for the whole meal (as drawn, from the owner's K2M9 / Blue screenshot), or one per student? If per student, Home cannot show one code and last 4 digits becomes the main lookup again.
- **PD2.** Does the Pass desk record entries at all? Drawn as no: "Matches" only closes the check. If entries must be counted, add a count to Home and a Recorded state, and bring back already-entered, wrong-meal and offline states.
- **PD3.** "Mark done" in Alerts is the only way a request becomes Done. OK?
- **PD4. Decided (11 Dec): the code and colour change every 10 seconds** (drawn as a countdown, "Changes in 2 s").
- **PD5.** Colour set: only Blue is drawn. Each colour needs a text colour that passes contrast (for example dark text on yellow). List the colours the student pass can show.
- **PD6.** Reasons list for a new pass is four items. Add or rename?

## Not verified
Nothing here was run in the SwiftUI app. Frames use stand-in fonts and a simplified canvas, not pixel-exact. Dish names, times and counts are sample data. The meaning of the K2M9 / Blue Home screen was inferred from a screenshot.

## Branch and Claude Code prompt
Branch: `refactor/pass-desk-live-code-home-and-fallback` (never a `claude/...` branch).

```
Repo VeeraaVikash/MealLoop, SwiftUI, iOS 17. Create the branch refactor/pass-desk-live-code-home-and-fallback from the default branch (verify it first) and work only on it. Do not create or use any claude/... branch. Do not push to main.

Read first: DESIGN_HANDOFF.md, PROJECT_CONTEXT.md, and pass_desk/README.md with the PNGs in pass_desk/png/ (frames 01 to 14).

Scope: the Pass Desk role only (tabs Home, Alerts, Me). Match the frames; do not add features.
1. Home: before 12:00 show the opening time and a Report a problem row. During the meal Home is the live code and colour card filled with the current colour, with the colour name written, a countdown to the next change, then two rows: "Student can't show a pass?" and "Report a problem" (with "1 open" when something is open). Remove the three-row layout, the black card and any stats.
2. "Student can't show a pass?" opens a sheet: Check last 4 digits, Request a new pass. Check shows that student's code and colour; Matches closes; Doesn't match opens the Not matching sheet. Nothing is recorded by Check.
3. New pass request: four digits, one reason, optional note, Send to Admin. Alerts shows Waiting, Approved, Done, Rejected as words; Approved shows Mark done and only that makes it Done.
4. Report a problem: four choices; Food running short needs a dish (dish required) and goes to the kitchen; reports save immediately and show Saved on this phone with Send now when offline; Open problems lists them with status words.
5. Me: remove Demo states from release builds (debug flag only); On shift is plain text; show real zeros, a dash only when unknown.
Rules: lime only on the orbit disc, a switch that is on, and a button while pressed; black primary buttons; text at least 12 pt; targets at least 44 pt; never show colour alone, always the name; never name students.
Reuse the existing tokens and components (MLColor, MLType, OrbitBackground, StaffHeader, StaffTabBar, KeyPad). Check the repository's icon mapping before choosing icons. Where the README lists an open decision (PD1 to PD6), keep the current behaviour and leave a clearly marked TODO, do not guess.
Build and run the Pass Desk flow in the simulator, compare each screen with its PNG, and report what differs. Commit in small steps with messages like "refactor(pass-desk): live code and colour home".
```
