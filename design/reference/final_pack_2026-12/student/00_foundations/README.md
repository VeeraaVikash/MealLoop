# Student · Foundations and shared decisions

Navigation, the rules every student screen follows, Prasad's 4 Dec review mapped to changes, carried-over requests, the data the new work needs, the open Student decisions and what is not verified. Read this before any student page.

## 1. Rules every new screen must follow (from the repository)

1. Orbit backdrop on every screen: canvas `#EDEDE8`, 7% dot texture, lime disc top right with four hairline rings and one black dot, fainter ring pair bottom left.
2. Lime is the only accent. Never lime text on a light background. Never lime card fills (tickets and coupons excepted). At most three lime elements per frame beyond the backdrop, and at least one on non-sheet screens. A repeated element counts as one kind.
3. One hero per screen, at most one action card, quiet rows below. No second solid button and no second lime element in the row list.
4. Status is a small dot plus plain text, never a pill that looks like a button.
5. Mono type only for numbers, times and units. No text below 12 pt. Targets at least 44 pt.
6. Native controls wherever the platform has one: `NavigationStack`, system back button and swipe-back, large titles that collapse, `.sheet` with detents, `TabView`, `Toggle`, segmented `Picker`. Nothing hand-rolled where a platform control exists (SWIFTUI_STANDARDS, preamble and section 1).
7. Deployment target iOS 17; newer APIs only behind `#available` with an iOS 17 fallback. [VERIFY] nothing specific to iOS 27.2 has been checked.
8. The entry QR is never locked. The meal answer only helps the kitchen plan.
9. Missing data is never shown as zero. A missing scan never proves absence. Offline scans are never recorded.
10. "Corrective action completed" is not "improvement verified". Copy must say "marked it fixed", never "fixed" alone.

---

## 2. Prasad's review (4 Dec 2026) and what each point changes

| # | Point | What changes | Status |
|---|---|---|---|
| 1 | App Clip, especially for the guardian | Guardian approves an outing request from an App Clip on iPhone, no full install. Needs an App Clip experience registered in App Store Connect and an associated domain. Android guardians are not helped (open risk P78). | [DECISION] demo with local App Clip testing, or real registration. [VERIFY] size limit and notification behaviour. |
| 2 | UI too complex | One decision per screen; fewer rows on Home; the meal plan answers many meals in one screen. | [SUGGESTION] |
| 3 | Outing pass should also ask about the next meal | The question appears when the warden approves and the pass is created, not at the request step. Section 3.4. | [CONFIRMED] timing; wording [SUGGESTION] |
| 4 | Answer for a day or week; wrong answers lose more credit | The meal plan by day order. Penalty only for a verified no-show. Sections 3.3 and 3.6. | [DECISION] penalty rule and amount (SRM approval) |
| 5 | Should feel spacious | Home loses the separate plan row, the repeated question and the tall rating card. | [SUGGESTION] |
| 6 | Too many steps | Plan page merged: one page with an All view and a Day view. After-lunch cards compacted. | [SUGGESTION] |
| 7 | Black hero too dominant | Not changed. The black HeroCard is confirmed design. The hero is shorter on most days. | [DECISION] keep black, or switch to a light card. |

---

### 3.1 Navigation and toolbars

| Area | Today on `main` | New |
|---|---|---|
| Student tab bar | `StudentRootView` draws a custom `GlassTabBar` in a `ZStack` over the screens, with a fifth `search` tab and its own round search button. | Native `TabView` with four tabs: Home, Meals, Community, You. No Search tab, no search button, no `StudentSearchScreen`. The system draws the tab bar. [VERIFY] whether staff roles still use `GlassTabBar` before deleting it. |
| Home bar | Home hides the system navigation bar (`.toolbar(.hidden, for: .navigationBar)`) and draws `StudentHomeHeader`: Orbit mark, wordmark, a credits capsule, and two buttons drawn with `StudentGlassButton` and `StudentGlass`. | Native navigation bar. Leading `ToolbarItem`: Orbit mark and wordmark. Trailing: a credits button, and a `ToolbarItemGroup` with SOS and notifications. Greeting becomes the large navigation title and collapses on scroll. Day and day order sit under it (`navigationSubtitle` on newer iOS, a plain line on iOS 17). |
| Greeting | A plain `Text` with `MLType.largeTitle` inside the scroll view. | `.navigationTitle` with `.navigationBarTitleDisplayMode(.large)`. |
| Pushed pages | Built on `MLScreen`: system bar, system back button, swipe-back (`usesSystemBar` is true for every route except `comingSoon`). | No change. New pages (Meal plan) must use `MLScreen`. Back shows the chevron only. |
| Sheets | `.mlSheet` helper. | Same, plus grab handle and a close (x) top right. Sized to content. |

### 3.7 Carried over from the 15 Nov Student request (not redrawn here)

These stay as asked. Where this file changes one, the change is noted.

| Area | Change | Note |
|---|---|---|
| Getting started | 4-page landing walkthrough; one Sign In and one Register (email decides the role); Register as Student sheet (email, registration number, password, hostel optional, phone); directory fetch with "Is this you?" confirm and not-found and failed states; land on Home at the unanswered meal. Delete old SRM and staff sign-in. | Walkthrough copy that mentions attendance or a -25 penalty must be reworded. |
| Tab bar | Latest native tab bar, no search, remove Search. | Now specified in 3.1. |
| Home | "Change answer" in the hero before cutoff. | Replaced by "Change this meal" and "Change plan". |
| Entry QR | Only for the current meal. | [DECISION] conflicts with "QR is never locked". Resolve before building. |
| Meals | Highlight fix, details in a sheet. | |
| Crowd | Entries per interval, "still expected" (said I'm in, not entered), no "best time", "entered so far". | Crowd is also a Home row (section 5). |
| Spending | Dynamic graph. | |
| Credits | Balance, short recent list, "How points work" sheet with only real rules. | Fix mock numbers (Juice 50, +5). |
| My feedback | Redesign, Rate a dish, one three-answer recheck sheet. | Redrawn in 3.15: the "Rate a dish" card becomes the same Good / Not good row as Home, no separate page. |
| SOS | Reasons with required photo for food problems, optional photo for smell, look or dirty plates; "I feel unwell": meal, symptoms, when, where; "Another safety problem": where, what, "I need help now" toggle. | Redrawn in 3.14: "unwell" removed, a short flow, GPS photo for the first three reasons. |
| Notifications | Settings under You: night-before reminder default 8:00 PM, morning reminder 2 hours before each cutoff, separate toggles. | |
| Instruction sheets | Credits, How feedback works, How Community works, How the outing pass works. | |
| Remove | Attendance page. | [DECISION] keep a "Missing scan? Ask for a correction" route elsewhere. |

## 7. Data the new work needs

1. `MealPlan` per student: day-order rows by meal, weekend and holiday meals, effective-from date, last saved time. Repository protocol and in-memory prototype implementation.
2. Day-order calendar (date to day order, holidays), entered by an administrator.
3. Hour slots per day order and batch (generic), and optionally the student's own slots.
4. Updates feed: items with kind (outing, report, feedback), status text, time, opened flag. [VERIFY] what the existing repositories already expose.
5. Crowd reading states: live, closed, none, unavailable, as listed in section 5.
5a. Crowd sheet data: entered so far, still expected, entries per 15-minute slot for the current meal, last updated time, and `exit.mode` (`none` for now). The backend refreshes per minute.
5b. Feedback: a dish type on each menu item (or keep matching on dish names as the repository does) [VERIFY], the problem-to-wording table above, and a stored "Good" rating per meal [VERIFY whether it exists and whether it queues offline].
5c. Special pass: activation state, the 20-second code and colour (made on the phone or by the server), a live "used" signal from the pass desk, and the used time. Entry: a live "entered" signal and the entry time.
5d. SOS report: reason, dish ids (one or many) or "not on this list", kind, note, photo with its stamp, location, meal id, sent time, urgent flag, status, and a queue for reports saved offline. A status the Home updates row can show. [VERIFY] what the existing SOS repository and model already hold.
5e. Outing: request (date, from and to time, destination, reason), step times (sent, guardian, warden), the warden's optional note, the pass (signed by, signed time, code), exit and return scan times, and the student's answer per meal during the outing. [VERIFY] what the outing repository and model already hold.
6. Verified no-show flag for the penalty, with scanner online state. Not built until SRM approves.

OpenAPI changes: list them in the verification note; do not invent endpoint names.

---

## 8. Decisions needed

1. Hero: keep black (confirmed) or light (Prasad point 7).
2. Planned answers: same credits as manual, or only when verified.
3. Penalty rule and amount (SRM).
4. Who enters the day-order calendar.
5. App Clip: demo or real.
6. Outing line on Home: yes or no.
7. Rating card for students without a recorded entry: yes or no.
8. Updates rows: clear when opened, or stay until dismissed.
9. Entry QR "current meal only" versus "never locked".
10. Batch 2 timetable and sync frequency.
11. Crowd sheet: bring back the "Wait now" line, or leave it out.
12. Crowd sheet for Snacks (no entry QR, so no entries): hide the row, or show "Not counted for snacks".
13. Exit counting: whether to run a pilot, who at SRM approves it, and the pass mark (suggested: within 5 percent of a manual count at the busiest 15 minutes; that number is a suggestion).
14. Failed state: add a "Try again" button (not in the code today), or keep pull-to-refresh only.
15. Feedback: do menu dishes carry a type, or do we keep matching on names.
16. Feedback: one problem per dish (the data model's limit) or allow more.
17. Feedback: keep "Quite" preselected, or start with nothing selected.
18. Feedback: show the "Something unsafe? Use SOS" link on every dish screen, or only for Stale and Inedible.
19. Feedback: Done button stays until pressed, or the sheet closes by itself.
20. Good rating: stored per meal, and queued offline like Not good.
21. Special pass: hold every time, or the first time only (default: first time only).
22. Special pass: should the desk accept the previous code for about 3 seconds after a change (backend)?
23. Special pass: the four colours and their names.
24. Entry QR after scan: A, B or C (A recommended).
25. Second scan for the same meal: reject with "Already entered", or allow.
26. Entry QR page after dinner: show tomorrow's QR, or only the opening time.
27. Credits: where a student reports a wrong balance now that the row is removed.
28. Credits: confirm step and result screen for "Get".
29. Credits: ring target when several rewards are unaffordable (next one, or the coupon only).
30. SOS: allow "Send without photo" when the camera is denied or broken (default: yes).
31. SOS: do staff see the exact coordinates, or only the mess name (default: the mess name on screen, the exact location kept with the report).
32. SOS: how long after a meal ends its menu stays the default dish list, whether an "other meal" switch is needed, and what shows when there is no menu (suggested: only "Not on this list").
33. SOS: "Gas or burning smell" starts with "I need help now" on (suggested), or off.
34. SOS: what an ill student is told now that "I feel unwell" is gone (needs the warden rule or number).
35. SOS: save a report on the phone when there is no signal and send it later (default: yes).
36. SOS: the one-line hints under each reason and the kind names.
37. Outing pass: a fixed code signed by the warden, or one that refreshes like the entry QR.
38. Outing pass: what the student sees if the return scan has not happened by the end time (the frames show nothing; no penalty or absence is claimed).
39. Outing: whether the warden or the guardian can add a short note when they say no.
40. Outing: the meal question when the warden approves after the answer cutoff, and when the outing spans several meals (suggested: "Answers closed", and one row per meal).
41. Outing: add the Home Updates row "Outing approved · Dinner today?".
42. Outing: how many earlier outings the list keeps and shows.
43. Outing: the exact gate wording ("Show this pass at the gate when you leave and when you come back") needs the real gate rule. [VERIFY]
44. My feedback: which meal the Good / Not good row asks about, and how long after the meal it stays.
45. My feedback: what each recheck answer does (Yes, better / Still bad / Didn't try it) and the sub lines under them; the table in 3.15 is a suggestion.

## 9. Not verified

- Anything specific to iOS 27.2. Native controls are expected to adopt the system look on newer iOS when built with the current SDK, but this was not checked.
- Figma frames (none opened in this pass).
- SRM sign-in and timetable access.
- App Clip limits.
- The exact copy in `StudentCopy.swift`. Use the repository's strings where they exist.
- Day 5 of the sample timetable (partly cut off in the screenshot); assumed to match Days 1 and 3.
- Accuracy of any door counter: figures seen in research are from papers and vendors, not tested at the mess.
- That nothing else routes to the old `.crowd` page, or to the "How was lunch?" page that the new flow skips.
- Whether menu dishes have a type; the problem sets above are proposals.
- Whether the phone is told live when the pass desk or the door scanner records a scan.
- Whether the pass code and colour can be made offline.
- The grey slider button seen on the pass and credits pages in the build: assumed to be a demo control, not drawn.
- The Credits view's source file (not read); the credits section is drawn from a screenshot.
- The outing view files (not read); section 3.4 is drawn from five screenshots of the build. Whether the gate scanner tells the phone live, and what the pass looks like at the gate.
- The My feedback view file (not read); 3.15 is drawn from one screenshot.
- The SOS view files (not read); section 3.14 is drawn from five screenshots of the build.
- Whether the camera and location permissions are already requested by the app, and the exact copy for the permission prompts.
- The SVG frames are drawn with stand-in fonts. The Home frames were rebuilt from this file, not exported from the earlier chat mocks, so compare them before use.
- The exact system Close button API for sheets on the iOS version used; the build already shows a native Close pill.
