# Admin · Today

**Where it fits:** the first tab of the admin app. It is the daily approval screen plus anything that needs the admin now.

## Workflow
1. Before each meal, Today shows the expected diners for the selected mess (Main, North, South, Annexe chips).
2. The admin taps **Approve and send** (or **Change the number** and gives a reason). The number is sent to the **Kitchen** (Kitchen Staff only, never the vendor). It is never auto-approved. Any later change (Change the number, Update today's menu) also goes to Kitchen Staff.
3. The Kitchen sees it (frames 03 and 04). "Kitchen hasn't seen it yet" shows as pending until then.
4. During the meal Today shows entries; after the meal it shows the final entries and the report button.
5. The answers strip (answered, not yet, answers close) opens the **Answers sheet**: how many said Yes, No, Not sure, Not yet, with **Remind** and a row to **Why students skip**.
6. An **SOS** from a student arrives at once as a notification banner and as the first row in Needs you. It does not wait for the AI or any review (frame 07).

## What changed (9 Dec 2026, Kitchen)
- The chain is Forecast, Send, **Kitchen** (was Vendor). Status lines: "Kitchen hasn't seen it yet", "Kitchen saw it 7:25 AM". Frame 02 footer: "Kitchen sees the new number at once." Results 02 row: "Sent to kitchen". The vendor never sees the headcount.

## What changed (8 Dec 2026)
- Tab bar is now **Today, Community, Results, More**: one full-width glass pill. The Students tab and the round search button are removed.
- The old Students tab is folded in: answered, not yet, Remind and Why students skip live in the Answers sheet. The By mess bar chart is gone (the mess chips already switch the mess). Feedback and Community became the Community tab.
- New frames: SOS alert (07), Answers sheet (08), Why students skip (09).
- The Answers sheet no longer uses a black card: a large number and a four-part bar in ink and greys.

## Frames (`svg/` and `png/`)
- `01_today_before_approving`
- `02_today_change_the_number`
- `03_today_sent_waiting_kitchen` (was `..._waiting_vendor`)
- `04_today_kitchen_saw_it` (was `..._vendor_confirmed`)
- `05_today_meal_in_progress`
- `06_today_meal_closed`
- `07_today_sos_alert`
- `08_today_answers_sheet`
- `09_today_why_students_skip`
- `10_today_loading`, `11_today_offline` (numbers saved at 8:40 AM, approve disabled; added 9 Dec)

## Rules applied (from `design_system/README.md`)
Orbit backdrop; lime only on the disc, a switch that is on, and a button while pressed; primary buttons black; status as plain bold words (no dots, no pills); mono type only for numbers and times; text at least 12 pt; targets at least 44 pt; missing data is a dash, never zero; students are never named.

## Decisions open
- **T1.** Should "Approve and send" and the SOS "Open" button also be black, lime only while pressed? They are still lime in these frames because that is how the current build looks.
- **T2.** The answers numbers follow the selected mess, not all messes. The By mess chart is removed. Confirm.
- **T3.** SOS stays separate from Community review and always notifies the admin at once. Confirm.

## Not verified
Sample numbers (860, 870 of 1,000, 130) are illustrative. Nothing was run in the SwiftUI app. Skip reasons below 10 students are hidden, per the existing rule.

## Claude Code prompt
```
Branch: create and work on refactor/admin-tabs-community-and-answers-sheet

Admin (SwiftUI, iOS 17). Match the frames in admin/today/ (01 to 09).
1. Tab bar: Today, Community, Results, More. One full-width glass pill. Remove the round
   search button and the Students tab and its screens in the Admin role.
2. Today: the answers strip shows answered, not yet, and the answers-close time, with a
   chevron. Tapping it opens the Answers sheet: N of M answered with a four-part bar and
   Yes, No, Not sure, Not yet; a "haven't answered" row with a Remind button; a row opening
   the Why students skip sheet (hide groups under 10, footnote naming them, show how many
   gave no reason).
3. Today: an SOS shows as the first row in Needs you and as a notification banner. It never
   waits for any other processing.
Rules: no dots or pills for status; lime never as text; primary buttons black with white text and lime only while pressed; text >= 12 pt; targets >= 44 pt; missing data is a dash, never zero; students are never named. Do not use auto-generated `claude/...` branch names. Commit in small steps and open a PR against main. Where the backend has no operation for a step, use the prototype backend and list it in the PR description.
```
