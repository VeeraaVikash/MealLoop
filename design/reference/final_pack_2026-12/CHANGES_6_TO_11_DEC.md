# Everything that changed, 6 Dec to 11 Dec 2026, by role

Owner: Veeraa Vikash (sole UI). Written 11 Dec 2026 from the design pack READMEs, the pack's `OPEN_DECISIONS.md` and the owner's decisions in chat. Dates mark when a change was made or decided. Frames are mocks; nothing was run in the SwiftUI app.

## At a glance
| Role | 6 to 8 Dec | 9 Dec | 11 Dec |
|---|---|---|---|
| Student | Pages rebuilt from the spec and approved mocks | Meals, Community, You, Spending, Notifications, Meal plan, Updates rows | Home Updates and prototype links, Food Head wording gone |
| Admin | Four-tab bar, Community tab, Menu, Rewards | Today answers by mess, Community detail, loading and offline states | Food Head role removed, Admin does everything |
| Vendor | n/a | Role kept, issues only | Vendor wording on Admin frames still waiting for a yes or no |
| Kitchen | n/a | Start now, Close meal | Closed state, 1 h 30 auto close (now 30 minutes, 16 Dec, ADR-008) |
| Warden | n/a | New Queue, Search, compare, full flow | Empty, offline, no results, Ask to change return path |
| Guardian | n/a | Whole flow redrawn | Out of tries, past answers note, decisions G3 to G9 |
| Pass Desk | n/a | Home is the live code | Code changes every 10 s |
| Prototype and docs | n/a | Wiring began | 796 taps, new animations, flow maps, this file |

## Student
**6 to 8 Dec**
- Student pages rebuilt one folder per page (Home, Meal plan, Outing, Credits, Crowd, Feedback, Special pass, Entry QR, SOS) with a workflow, spec and cross-links.
- Foundations folder holds the shared rules, Prasad's 4 Dec review, navigation and the Student decisions (section 8).
- Prasad's 7 remarks are mapped to the places that answer them (`PRASAD_REVIEW_MAP.md`): App Clip for the guardian, simpler UI, "will you come for the next meal" on the outing pass, regulars answering for a day or week, spacious layout, fewer steps, black hero less dominant.

**9 Dec**
- Meals: Lunch, Dinner and the Highlight info sheet. Meal plan frames restored as 04 to 09 (day, all days, saved offline, same plan sheet, not published, save failed); nothing opens them from Meals yet (decision pending).
- Community: Issues (open, fixed, backed, info sheet, empty), News with an Important marker, Polls (vote once, results, none), issue detail, comments sheet (anonymous, visible to the team, "Hidden" means hidden by the admin), Me too sending and failed, loading, offline.
- You: Notifications (and empty), notification settings entry point, Spending with a "+" button top right, add expense, delete confirm, sign out.
- Home Updates rows now open real destinations: Outings, the sambar and curd recheck sheets. Notifications rows open Outings, the curd sheet, Meals Dinner, My feedback. One new frame: `feedback/14_my_feedback_recheck_sheet_curd`.
- SOS wording says "The admin and mess staff are told at once." (Supervisor is gone.)
- Prototype time steps: tap the status line on Outings (Sent, then Guardian said yes).
- Lesson recorded: build mocks from the current Figma frames, not from the old `chk` SVGs, and do not invent new update pages.

**11 Dec**
- Every Student screen is connected in the Figma prototype (see Prototype). Feedback home rating row opens the thank-you or the dish pick; SOS offline frame has Done.
- All "Food Head" wording on Student pages is now "Admin" (Figma pages 04 and 05, 07).
- Still open: Meals "My meal plan" row (yes or no), Student decisions 30 to 45, Getting started, "How points work", notification settings, instruction sheets, a consolidated Student Claude Code prompt.

## Admin
**6 to 8 Dec**
- Tab bar is Today, Community, Results, More. The Students tab and the search circle are removed; their content moved into Today (answers) and Community (feedback).
- New Community tab: Issues (AI drafts reviewed by the admin, vendor, fixed, 7-day check), Announcements, Polls. Votes and Announce to students left More.
- Menu: upload once per semester, check dishes the app was unsure of, several highlights, "+" button to add a dish, Veg mark toggle (Non-veg red with a label).
- Rewards: tap to edit, horizontal credit ruler (10 to 500), editable credit rules (-10 to +10), changes apply from the next meal and are saved in History.
- Look: black cards removed, primary buttons black and lime only while pressed, status as bold words, details as sheets.

**9 Dec**
- Today: answers follow the selected mess (Main, North, South, Annexe), By mess chart removed. Approved headcount goes to Kitchen Staff only, never the vendor. SOS arrives at once, with no review wait.
- Community: issue detail and comments, loading, offline and hidden states.
- Supervisor role removed: Admin issue owner list is Kitchen, Facilities, Main mess vendor; "Ravi" is gone. Super Admin stays inside Admin (More, People and access).
- Time-step taps on Admin Today (Kitchen has not seen it, then Answers closed, then Lunch is being served).

**11 Dec**
- **No Food Head role.** Renamed to "Admin" in Figma (pages 09, 10, 12, 16, flow name "Admin · Sign in to More") and in the pack. The Admin handles shortages, SOS closing, problem reports and the shared staff passwords.
- Assumptions A1 to A7 confirmed. Admin Community frames 08 to 12 still say "Send to vendor note + Log vendor reply": change to "the reply appears automatically; Log vendor reply is the fallback" is waiting for yes or no.

## Vendor
- **9 Dec:** role stays, scoped to issues the Admin sends. Five frames: Issues for you, Issue sheet, Will fix, Can't fix, Nothing waiting. The vendor never sees the headcount.
- **11 Dec:** wired in the prototype (list, sheet, Will fix and Can't fix, Send reply, Sign out).

## Kitchen
- **9 Dec:** new Home controls: Before the meal (Start now), Meal is live, Close meal sheet. Headcount and later changes arrive from the Admin, to Kitchen Staff only.
- **11 Dec:** `04_meal_closed` added ("Closed at 2:10 PM by you", waste and shortage notes stay open, "Closed by mistake? Reopen" assumed). The meal starts by itself at its set time (staff may start early) and closes by itself **1 h 30** after the meal ends (SV1, decided). Close meal confirm opens the Closed state; Reopen returns to live. *Changed on 16 December 2026 by owner decision (ADR-008): the close buffer is 30 minutes and only the Admin reopens; the Reopen link is removed from Kitchen Home.*

## Warden
- **9 Dec:** new app design. Queue is an ordered list, soonest outing first (not first sent), with filters All, Today, Tomorrow, Later and a ring for time left. Search is a separate round button beside the tab bar. Compare past 3 puts today's video beside the guardian's last 3 answers (manual, by eye). Full flow: Decide, Watch video, Compare, Looks different (Call the guardian or Send to senior warden), Approve, Ask, No, Out now, Escalated, History. Black card removed from Out now; lime chip removed from the video; the grey demo-states slider button must not ship.
- **9 Dec later:** empty queue, offline queue, search with no results (`19` to `21`).
- **11 Dec:** `19` to `21` rebuilt on the real tab bar; added `22_out_now_empty`, `23_escalated_empty`, `24_history_empty`, and the Ask to change return path `25` to `28` (Queue row with a Change pill, Approve change or Keep as approved, Changed, Kept). Defaults accepted: first sent goes first (W3), Next student is the main button (W5), a request waits in the queue after Ask (W7), search covers Escalated and shows first name plus last 4 (W10), the round Search button stays Warden only (S1).
- Still open: W1 face matching (Prasad), W4 decide-by rule, W6 reject reasons, W9 reference clips (Prasad).

## Guardian
- **9 Dec:** whole flow redrawn as "an outing is an orbit": the lime disc is a clock dial, a planet travels around the face frame while recording, a three-planet chain shows status. Added Enter code, Activate, Review video, Sent to the warden, Withdraw sheet, Approved, Rejected, Closed, Past answers. Recording screen: red dot beside the timer instead of a REC chip. Error frames (camera off, send failed, code not matched) and Ask to change (`13b`, `19`).
- **11 Dec decisions:** 3 recording tries (G3); the app checks the spoken code on the phone with Apple's on-device speech recognition and the video stays on the phone (G4); invite link 48 h, single use (G5); video kept 30 days (G6); Messages and Help not needed for review (G7); after Closed the student can ask again at once (G8); Past answers shows a small grey note "A warden may compare your video with your past answers." (G9).
- **11 Dec drawn:** `20_out_of_tries`, the G9 note on `15_past_answers`.
- Not drawn yet: Withdrawn result, "Sent, waiting for the warden" after Ask to change, invite expired. Open: G1 warden cutoffs.

## Pass Desk
- **9 Dec:** Home is the live code and colour in a filled card; last 4 digits is a fallback behind "Student can't show a pass?"; nothing is recorded by the desk; Request a new pass goes to the Admin and comes back in Alerts (Waiting, Approved, Done, Rejected, with Mark done as the only way to Done); Report a problem hub with Food running short going to the kitchen at once; Open problems, Alerts, Me; keypads and spacing redrawn.
- **11 Dec:** the shared code and colour change every **10 seconds** and work offline (each phone and the desk work them out from a secret and the clock; P1). Door Scanner and Pass Desk keep their SOS panel (SV7). The destination of a new-pass request is now "Send to Admin".
- Open: PD5 colour list, PD6 reasons for a new pass, Prasad's view on secret and clock handling.

## Roles and rules (all roles)
- 9 Dec: Supervisor removed; Kitchen Staff takes its duties. Problem reports and shortages go to the Admin. SOS reaches the Admin and Kitchen Staff. The four Mess supervisors leave the app.
- 11 Dec: no Food Head role anywhere; the Admin issues and resets shared staff passwords ("Ask the admin" on every password screen).
- Old frames for removed roles sit in Figma `99 Archive`; nothing was deleted.

## Figma prototype (11 Dec)
- **796 taps, 0 broken links.** 120 frames had no taps before; all are connected now, with 18 named flow starting points (Student, Admin, Vendor, Kitchen, Warden, Guardian, Pass Desk, SOS and feedback offline).
- **New animation system:** open a screen = Push from the right 0.35 s; Back and Cancel links push the other way; sheets Move in from the bottom 0.35 s; Back arrows and scrims use Figma's Back; tabs, segments and chips Dissolve 0.12 s; one curve `cubic-bezier(0.32, 0.72, 0, 1)`. Fixes: forward screens used the wrong side, and 13 Back buttons slid forward. Direction not checked by playing it; flip left and right if reversed (`PROTOTYPE_NOTES.md`).
- Left unwired on purpose: Warden `20` and `21` (flow starts), Warden History tab opens the detail (no list drawn), Guardian Withdraw approval (no result frame), three Pass Desk report rows (no frame), Student Skip on Home and the Meals "Meal plan" row.

## Documents and repository
- Pack: README, `OPEN_DECISIONS.md`, `PROTOTYPE_NOTES.md`, per-role READMEs, `FLOW_MAPS.md` and `flow_maps/` (26 maps plus the Warden original), this file.
- Project docs: `STAFF_APPS_REDESIGN_9DEC.md` rewritten 11 Dec; `DESIGN_PACK_FINAL_8DEC.md` is the 8 Dec index (still says Food Head, superseded by the pack README).
- GitHub `VeeraaVikash/MealLoop`: pack docs under `design/reference/final_pack_2026-12/` (documents only; frames stay in Figma and the zip).
- Older repo docs (PRD, screen inventory, traceability, `docs/OPEN_DECISIONS.md`) still mention Food Head and Supervisor and need a separate reviewed pass.

## Still waiting for the owner
1. Admin Community frames 08 to 12 vendor wording: yes or no.
2. Meals "My meal plan" row: yes or no.
3. Hostel answers: G1, W4, W6, PD5, PD6. Prasad only: W1, W9, P1 secret and clock.
