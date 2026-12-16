# Open decisions, in one list (8 to 11 Dec 2026)

Answer these and the matching README gets a final status. IDs match the READMEs.

## Admin · Today
- **T1.** Make "Approve and send" and the SOS "Open" button black, lime only while pressed?
- **T2.** Answers numbers follow the selected mess; By mess chart removed. OK?
- **T3.** SOS stays outside Community review and alerts the admin at once. OK?

## Admin · Community
- **C1.** AI drafts need Admin approval (replaces the PRD's auto-publish). Update the PRD. OK?
- **C2.** Declining does not notify the students who reported. OK?
- **C3.** DECIDED 9 Dec: the Vendor role stays, scoped to issues sent to them only (see `vendor/`). The vendor does not see the headcount; the approved headcount goes to Kitchen Staff only. Admin Community frames 08 to 12 still show the old "Send to vendor note + Log vendor reply" wording: update once the Vendor frames are approved.
- **C4.** "Mark fixed" notifies reporters and Me too students by default. How many "still a problem" answers reopen an issue?
- **C5.** The tiles use Taste, Cooking, Temperature, Quantity. Waiting, cleanliness and staff issues come through Community: more tiles?
- **C6.** Keep the "read" percentage on announcements?
- **C7.** Announcements cannot be unsent (correction only); Important pins 24 hours. OK?
- **C8.** Polls: 30 votes minimum for percentages; no edits after start; no reopening. OK?
- **C9.** Owner list: Kitchen, Facilities, Main mess vendor (Supervisor role removed 9 Dec 2026; Kitchen covers its duties). OK?

## Decided 9 Dec 2026 (Kitchen, Vendor, Supervisor)
- Supervisor stays removed. Super Admin stays inside Admin (More, People and access), no separate screens.
- Approved headcount and later changes (Change the number, Update today's menu) go to **Kitchen Staff only**. "Tell students" is a toggle; the Kitchen is always told.
- Student Home and Notifications Updates rows now open real destinations (see `PROTOTYPE_NOTES.md`). One new frame: `student/feedback/14_my_feedback_recheck_sheet_curd`.

## Admin · Menu
- **M1** toast position. **M2** replace only one week. **M3** weekdays or SRM day order. **M4** remove or rename a dish. **M5** Non-veg shape as well as colour. **M6** Tell students off: nothing sent.

## Admin · Rewards
- **R1.** Keep the student-page deductions (Yes and miss -3, Don't vote -2, Skip and attend -2)? The project docs say Not sure and No response earn nothing.
- **R2.** Who edits rules: Admin only, or also Super Admin?
- **R3.** Add a rule for regulars who answer for a day or week and are wrong?
- **R4.** Rule changes apply from the next meal.
- **R5.** Ruler ranges: 10 to 500 credits, -10 to +10 per rule.

## Admin · More
- **O1.** Demo states only behind a debug flag.

## Pass Desk
- **PD1.** Is the live code and colour shared for the whole meal (drawn), or one per student?
- **PD2.** Does the Pass desk record entries? Drawn as no; Matches only closes the check.
- **PD3.** Mark done in Alerts is the only way a reissue becomes Done. OK?
- **PD4. Decided (11 Dec): the code and colour change every 10 seconds.**
- **PD5.** List of pass colours, with a readable text colour for each.
- **PD6.** Reasons for a new pass: four drawn. Add or rename?

## Guardian
- **G1.** Warden cutoff: decision time (8:00 PM drawn) and closed rule (5:30 PM drawn).
- **G2.** Lime disc at full size on request, linked and approved screens: OK?
- **G3. Decided (11 Dec).** Recording tries: 3.
- **G4. Decided (11 Dec).** The app checks the spoken code on the phone with Apple's on-device speech recognition; the video stays on the phone. Needs one more permission (speech). A wrong "not matched" is possible in noise or with accents, which is why the warden still listens to the code. Frames: `09`, `17`, `18`, `20_out_of_tries`.
- **G5. Decided (11 Dec).** Invite link life: 48 h, single use.
- **G6. Decided (11 Dec).** Video retention: 30 days.
- **G7.** Ask to change is drawn (`13b`, `19`, and the Warden side `25` to `28`). Messages and Help: not needed for review (decided 11 Dec), not drawn.
- **G8. Decided (11 Dec).** After Closed, the student can ask again at once.
- **G9. Decided (11 Dec).** The Past answers screen tells the guardian that a warden may compare videos (small grey note, `15_past_answers`).

## Warden
- **W1.** Compare past 3 is manual (drawn). Automatic face matching needs Prasad and the hostel office first (biometric data).
- **W2.** Guardian with no past video: skip the check and say so.
- **W3.** Two outings at the same time: first sent goes first.
- **W4.** "Decide by" = 2 hours before the outing. Real rule?
- **W5.** After Approve, Ask or No: Next student or back to queue?
- **W6.** Real list of reject reasons (four drawn).
- **W7.** After Ask: wait in the queue or a separate Waiting list?
- **W8.** Call the guardian opens the dialer; the warden picks the call result.
- **W9.** Videos kept 30 days, so "last 3" is the last 3 still kept. Keep reference clips longer?
- **W10.** Search covers Queue, Out now and History. Add Escalated? Name and last 4, or last 4 only?

## Staff apps, shared
- **S1.** The separate round Search button is drawn only for the Warden. Should Pass Desk and the other staff apps get it too?

## Supervisor role removed (9 Dec 2026): decided
Supervisor frames are kept in Figma `99 Archive`, nothing deleted. Kitchen, Door Scanner and Pass Desk keep their older frames (no redraw), with the wording updated.
- **SV1. Decided (11 Dec): 1 h 30. *Changed on 16 December 2026 by owner decision (ADR-008): it closes 30 minutes after the meal ends, and only the Admin can reopen a closed meal.** The meal starts automatically at its set time; staff can start early. It closes automatically 1 h 30 after the meal ends (now 30 minutes); staff can close it manually once done. Drawn in `kitchen/` (`01` to `04`, including the Closed state).
- **SV2. Decided (11 Dec).** There is no Food Head role. Shortages and SOS cases are resolved and closed by the Admin. Kitchen Staff claims and checks.
- **SV3. Decided.** Problem reports and shortages go to the admin (Admin). Figma now says "Sent to the admin", "Admin saw it", "Send to the admin". "Ravi" was the Supervisor's name; it is gone from the staff apps and Admin ("Owner Kitchen" in Admin surplus).
- **SV4. Decided (11 Dec).** The Admin issues and resets the shared staff passwords ("Ask the admin" on every password screen).
- **SV5. Decided.** The four Mess supervisors leave the app. The Admin row is archived; the Kitchen staff count stays 20.
- **SV6. Decided.** SOS reaches the admin (Admin) and Kitchen Staff. Student SOS wording says "The admin and mess staff are told at once."
- **SV7. Decided (11 Dec).** Door Scanner and Pass Desk keep their SOS panel and "I'll go and check".

## Pass code offline (decided 9 Dec 2026)
- **P1. Decided (11 Dec): one code and colour for everyone at that meal, changing every 10 seconds.** Every phone and the desk work out the same code and colour from a secret and the clock, so it works with no internet. Risk: a student can send the code to a friend who is not allowed in; it only works for the 10 seconds before it changes. Other options considered: (2) one code per student, which needs the desk to be online; (3) a shared code whose secret is rotated daily and fetched when online, with spot checks on the last 4 digits (recommended for later hardening). Mock: `S3_pass_offline`. Needs Prasad's view on secret and clock handling.

## Student
Student decisions 30 to 45 and the listed items are in `student/00_foundations/README.md`, section 8 (hero black or light, planned answers credits, penalty rule, who enters the day-order calendar, App Clip demo or real, and others).

## Not drawn yet
Student: Getting started, "How points work" redraw, notification settings, instruction sheets, a consolidated Student Claude Code prompt. Warden: History list and Me redraw. Guardian: the "Withdrawn" result after Withdraw approval, the "Sent, waiting for the warden" screen after Ask to change, invite expired, Messages, Help. Admin: "Add update" on a live issue, publish toast, History, Redemptions, rule-change history, Vendor and Super Admin screens.

## Added 9 Dec (assumptions drawn without separate approval; confirm or change)
- **A1.** Student Spending "+" button top right.
- **A2.** Student Community: Backed, Info sheet and Empty frames; News (Important marker) and Polls (vote once, no change, past polls list).
- **A3.** Student Meals: Dinner frame and the Highlight info sheet.
- **A4.** Student Notification items and the settings entry point.
- **A5.** Prototype "time step" taps on Outings and Admin Today (see `PROTOTYPE_NOTES.md`).
- **A6.** Community: students can comment (anonymous, visible to the team); "Hidden" means hidden by the admin for breaking a rule.
- **A7.** Warden search hint "try the last 4 digits"; Kitchen auto-close buffer 1 h 30 (now 30 minutes, 16 Dec, ADR-008).

**A1 to A7 confirmed 11 Dec 2026.**

## Decided and drawn 11 Dec 2026
- **No Food Head role.** Shortages, SOS, staff passwords and problem reports are the Admin's job. The word "Food Head" is gone from Figma (pages 04, 05, 07, 09, 10, 12, 16) and from this pack.
- **Kitchen** `04_meal_closed`: "Closed 2:10 PM" chip, "Closed at 2:10 PM by you", waste and shortage notes stay open, small "Closed by mistake? Reopen" link (assumed; *Changed on 16 December 2026 by owner decision (ADR-008): the link is removed, only the Admin reopens).
- **Warden** `22` to `24` (empty Out now, Escalated, History) and `25` to `28` (Ask to change comes back: Queue row with a "Change" pill, decision page with Approve change or Keep as approved, Changed, Kept). `19` to `21` rebuilt on the real Warden tab bar.
- **Guardian** `20_out_of_tries`: three "Code not matched" tries, request closed, Done. The request closes when tries run out (assumed, same as G8).
- Warden defaults (unchanged, no objection): first sent goes first (W3), Next student is the main button (W5), a request waits in the queue after Ask (W7), search covers Escalated and shows first name plus last 4 (W10); the round Search button stays Warden only (S1).
- Pass Desk defaults (no objection): one code for the whole meal (PD1), the desk records nothing (PD2), Mark done is the only way a reissue becomes Done (PD3).

## Still waiting for an answer
- Vendor wording on Admin Community frames 08 to 12: change to "the reply appears automatically; a small Log vendor reply is the fallback"? (yes or no)
- Does Meals get a "My meal plan" row? (yes or no)
- Real hostel answers: G1 (warden cutoffs), W4 (decide-by rule), W6 (reject reasons), PD5 (colour list), PD6 (new-pass reasons).
- Prasad only: W1 (face matching), W9 (reference clips).
