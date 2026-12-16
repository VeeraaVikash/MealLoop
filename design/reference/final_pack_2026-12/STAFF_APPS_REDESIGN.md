# Staff apps redesign (Pass Desk, Guardian, Warden, Kitchen), Supervisor removal, last updated 11 Dec 2026

Source of truth: the `MealLoop_design_final` pack (folders `pass_desk/`, `guardian/`, `warden/`, `kitchen/`, each with SVG and PNG frames, a README and a Claude Code prompt or branch name). This note records what changed against older project docs. Where it disagrees with `DESIGN_HANDOFF.md` or `PROJECT_CONTEXT.md` on these roles, this note is newer. All frames are mocks from the owner's screenshots of the first iOS build; nothing was run in the app.

## Owner corrections and decisions
- **There is no Food Head role (11 Dec).** The Admin does shortages, SOS closing, problem reports and the shared staff passwords. "Food Head" has been replaced by "Admin" in Figma (pages 04, 05, 07, 09, 10, 12, 16, flow names) and in the pack. Older docs that say Food Head mean Admin.
- **Pass Desk:** the main Home is the live shared code and colour in a full colour card. Checking last 4 digits is a fallback only (behind "Student can't show a pass?"). Nothing is recorded by Pass Desk. Mark done in Alerts is the only way a reissue request becomes Done. Door Scanner and Pass Desk keep their SOS panel (SV7, 11 Dec).
- **Pass code offline (P1, decided 11 Dec):** one code and colour for everyone at that meal, changing every **10 seconds**. Every phone and the desk work out the same code and colour from a secret and the clock, so it works with no internet. Risk: a student can send the code to a friend, but it only works for 10 seconds. Alternatives considered: one code per student (the desk would need a connection), or a shared code with a secret rotated daily and fetched when online plus spot checks on the last 4 digits (recommended for later hardening). Needs Prasad's view on secret and clock handling. Mock `S3_pass_offline`.
- **Guardian:** redrawn as "an outing is an orbit" (lime disc as a clock dial, a planet travelling the face frame while recording, a three-planet status chain). Added Enter code, Review video, Approved, Rejected and Closed. Decided 11 Dec: 3 recording tries; invite link 48 h; video kept 30 days; the student can ask again right after Closed; Messages and Help are not needed for review; **the app checks the spoken code on the phone** (Apple on-device speech, video stays on the phone; the warden still listens); Past answers carries a small note that a warden may compare videos.
- **Warden:** Queue is an ordered list, soonest outing first. Search is a separate round button beside the tab bar. Compare past 3 is by eye. Out now loses its black summary card. Defaults accepted: first sent goes first, Next student is the main button, a request waits in the queue after Ask, search covers Escalated and shows first name plus last 4.
- **Supervisor role removed (and its name, Ravi).** Problem reports, shortages and SOS closing go to the Admin; SOS reaches the Admin and Kitchen Staff; the four Mess supervisors leave the app. Meals start automatically at their set time (staff may start early) and close automatically **1 h 30** after the meal ends (staff may close manually; decided 11 Dec). Older `DESIGN_HANDOFF.md` and `PROJECT_CONTEXT.md` still list Supervisor; treat that as out of date.
- **Vendor role stays**, scoped to issues the Admin sends them only. **Approved headcount and later changes go to Kitchen Staff only.** "Tell students" is a toggle; the Kitchen is always told. Super Admin stays inside Admin.
- **Scope of the Figma cleanup:** new frames only for roles with new designs. Kitchen, Gate and Door Scanner keep their older frames except the Kitchen Home controls. Replaced frames go to the Archive; nothing is deleted.

## Frames and branches
- `pass_desk/` 14 frames: `refactor/pass-desk-live-code-home-and-fallback`
- `guardian/` 21 frames (15 main, 16 to 18 errors, 13b and 19 Ask to change, 20 Out of tries): `refactor/guardian-outing-dial-and-full-flow`
- `warden/` 28 frames and a flow map (01 to 18 main, 19 to 24 empty, offline, no results and empty tabs, 25 to 28 Ask to change return path): `refactor/warden-priority-queue-and-guardian-compare`
- `kitchen/` 4 frames (Before the meal, Meal is live, Close meal sheet, Meal closed): `feat/kitchen-start-close-meal`

## Figma state (file `nzzTAm9YnJRSdKEeYUWUEb`, page `16 Redesign 9 Dec`, id `3577:2`)
Every frame is editable vector and text layers imported from approved SVG mocks, with a "Label / name" text above it (not built from the component library).
- **Staff sections:** Warden `3577:3` (flow map plus 18), Guardian `3586:2` (15), Pass Desk `3586:3` (14), edge cases `3586:4` (A1 to A4, S1 to S4), Vendor `3647:3` (5).
- **Student sections:** Start, Home and entry, Meals (with Meal plan 04 to 09), Community (with 11 to 14), You, Credits and crowd, Feedback, Outings, Special pass, SOS. **Admin sections:** Start, Today, Results, Community, Menu, Rewards, More.
- **Later sections (far right, around y 23600 and 24940):** Kitchen · Home controls `3662:2` (4 frames), Student and Admin · loading, offline, hidden `3662:3` (5), Warden · empty, offline, no results `3662:4` (10: `19` to `28`), Guardian · errors and Ask to change `3662:5` (6: `16`, `17`, `18`, `13b`, `19`, `20`).
- Replaced frames sit in "Archive · replaced frames (old look, 9 Dec)" `3615:2`. Pages `04 Student Light`, `10 Admin` and `12 Admin Redesign` carry a lime banner "Older look; use page 16".
- Known import quirks fixed by hand: the recording code "5 7 2" on Guardian 07 and 08 lost its last digit and was retyped; Pass Desk frames have no phone bezel (as in the pack).

## Prototype (11 Dec: every screen connected)
- **796 taps, 0 broken links.** Before this pass 120 frames had no taps (Warden, Guardian, Pass Desk, state frames, the new frames). All now have them.
- **Animation system:** open a screen = Push from the right, 0.35 s; Back and Cancel links = push the other way; sheets = Move in from the bottom, 0.35 s; Back arrows and scrims use Figma's Back (plays the opening in reverse); tabs, segments and chips = Dissolve 0.12 s. One curve, `cubic-bezier(0.32, 0.72, 0, 1)`. Before, forward screens used Move in from the wrong side and 13 Back buttons slid forward.
- **Flow starting points (18):** Student · Start to Home, Admin · Sign in to More, Vendor · issues, Kitchen · start and close meal, Warden · decide a request, empty states, offline queue, search no results, change request, Guardian · sign in and approve, ask to change, camera off, send failed, code not matched, out of tries, Pass Desk · check passes, Student · SOS saved offline, Student · feedback saved offline.
- **Not wired, by design:** Warden `20` and `21` (flow starts), History tab opens the detail (no list drawn), Guardian Withdraw approval (no result frame), Pass Desk report rows "Can't check passes", "Crowd at the desk" and "Something else", Student Skip on Home, Meals "Meal plan" row (decision pending). Full list in `PROTOTYPE_NOTES.md`.

## Drawn 11 Dec (mocks shown in chat first, then imported and screenshot-checked)
- Kitchen `04_meal_closed`: "Closed 2:10 PM" chip, "Closed at 2:10 PM by you.", waste and shortage notes still open, link "Closed by mistake? Reopen" (assumed; *Changed on 16 December 2026 by owner decision (ADR-008): the link is removed, only the Admin reopens).
- Warden `22_out_now_empty`, `23_escalated_empty`, `24_history_empty`; `19`, `20`, `21` rebuilt on the real tab bar; the Ask to change return path: `25_queue_change_request` (row with a "Change" pill), `26_change_request` (Approve change or Keep as approved), `27_change_approved`, `28_change_kept`.
- Guardian `20_out_of_tries` (three "Code not matched" tries, request closed, Done) and the grey note on `15_past_answers`.

## Student and Admin work (9 Dec, kept for reference)
- Every Student and Admin page was redrawn from approved mocks and imported; Community has Issues, News and Polls; Spending keeps the bar chart; Home Updates is a flat list; Student Meal plan restored as `04` to `09` in Meals (nothing opens it from Meals yet).
- Student Updates taps: Home Updates rows open Outings, the sambar and curd recheck sheets; Notifications rows open Outings, the curd sheet, Meals Dinner and My feedback.
- Lesson: build mocks from the current Figma frames, not from the stale `figma_pack2/chk` Student SVGs, and do not invent new update pages.

## Open decisions (full list in `OPEN_DECISIONS.md` in the pack)
- **Waiting for yes or no:** Admin Community frames 08 to 12 vendor wording ("reply appears automatically, small Log vendor reply as fallback"); a "My meal plan" row on Meals.
- **Need real hostel answers:** G1 (warden cutoffs; 8:00 PM and 5:30 PM drawn), W4 (is "decide by 2 hours before the outing" the rule), W6 (reject reasons), PD5 (pass colour list), PD6 (new-pass reasons).
- **Prasad only:** W1 (automatic face matching), W9 (reference clips), P1 secret and clock handling.
- Assumptions A1 to A7 and SV1, SV2, SV4, SV7 are confirmed (11 Dec).

## Not drawn yet
Warden History list and Me; Guardian Withdrawn result, "Sent, waiting for the warden", invite expired, Messages, Help; Admin "Add update", publish toast, History, Redemptions, rule-change history, Vendor and Super Admin screens; Student Getting started, "How points work", notification settings, instruction sheets; loading and offline for News and Polls; the consolidated Student Claude Code prompt. Show mocks in chat for approval before drawing any of these.

## Next step
Owner plays the prototype in Figma (start from each flow in the Flows list). Then answer the two yes or no items, collect the hostel answers, and build the staff apps from the pack READMEs.
