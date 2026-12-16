# Open decisions

Last updated 16 December 2026. One list for everything that is decided, waiting or still open. **A suggested default is not a decision**: work may continue on the default, and the owner can change it. IDs from the December design pack (T, C, M, R, O, PD, G, W, S, SV, P, A) are the pack's own and are explained in `design/reference/final_pack_2026-12/OPEN_DECISIONS.md`. Older product items carry the prefix OP- (they were P1 to P18 before December, renamed so they do not clash with the pack's P1).

Older items raised while building the October and November prototype (entry and accounts, the core story, the owner decisions of 7 November, the review-build questions and the Admin pack questions AP-1 to AP-9) are not repeated: the full earlier list is in git history at commit `44da52f` (`docs/OPEN_DECISIONS.md`). The ones that still matter are carried below.

**Old numbers.** The PRD, NFR and traceability documents cite earlier numbers (P19 to P66 and the conflicts C-1 to C-12) from the October version of this file. That numbering is not repeated here; where one of those questions is still open it is restated in this list or in the requirement itself, and the rest is in git history at `44da52f`.

## 1. Decided, 9 to 16 December 2026

Recorded with sources in [`adr/ADR-006-december-2026-decisions.md`](adr/ADR-006-december-2026-decisions.md) (9 to 11 December) and [`adr/ADR-007-offline-entry-and-c2-platform-choices.md`](adr/ADR-007-offline-entry-and-c2-platform-choices.md) and [`adr/ADR-008-c2-to-c4-architecture-decisions.md`](adr/ADR-008-c2-to-c4-architecture-decisions.md) (16 December).

| ID | Decision |
|---|---|
| SV1 | The meal starts by itself at its set time and closes by itself 30 minutes after it ends (changed from 1 h 30 on 16 December, ADR-008); Kitchen Staff may start early or close once service is done |
| SV2, SV3, SV4, SV6 | No Supervisor and no Food Head: the Admin resolves shortages and SOS cases, handles problem reports and issues and resets the shared staff passwords; an SOS reaches the Admin and Kitchen Staff |
| SV5, SV7 | The four mess supervisors leave the app; Door Scanner and Pass Desk keep their SOS panel |
| (9 Dec) | Super Admin stays inside Admin (More, People and access); nine app roles |
| C3 | The Vendor role stays, issues only; the approved headcount goes to Kitchen Staff only |
| C9 | The issue owner list is Kitchen, Facilities, Main mess vendor |
| G3 to G9 | Three recording tries; the spoken code checked on the phone; invite link 48 h and single use; video kept 30 days; no Messages or Help for review; the student may ask again at once after Closed; Past answers carries the note about comparing videos |
| W3, W5, W7, W10, S1 | First sent goes first; Next student is the main button; a request waits in the queue after Ask; search covers Escalated and shows first name plus last 4; the round Search button stays Warden only |
| PD1 to PD3 | One code for the whole meal; the desk records nothing; Mark done is the only way a reissue becomes Done |
| A1 to A7 | The assumptions drawn on 9 December were confirmed on 11 December |
| (16 Dec) offline scan | An offline QR or last-4 entry is kept on the device as Pending and recorded only after the server confirms it; the shared meal secret is held for 2 days (ADR-007) |
| (16 Dec) App Clip | Guardian App Clip: real registration planned |
| (16 Dec) C2 platform | Attachments on a college or own server; push through Apple and Firebase; polling now, server-sent events later |
| (16 Dec) C2 sessions, hosting, sign-in | 7-day refresh token for now; backend and database on a college or own server; MealLoop accounts first and SRM SSO later (ADR-008) |
| (16 Dec) C3 modules | `dining-core` owns the meal lifecycle; Feedback, Community and Rewards get their own module (ADR-008) |
| (16 Dec) C4 rules | Late scans accepted and marked late; only the Admin reopens a meal; the meal closes 30 minutes after it ends; server-signed outing pass; an expired pass needs a new request; a late return is recorded late and the warden is told; every attachment deleted after 30 days (ADR-008) |

## 2. Awaiting Prasad (proposed, not decided)

| ID | Proposal | What is needed |
|---|---|---|
| P1 | One pass code and colour for everyone at the meal, changing every 10 seconds and worked out on each phone and at the desk from a secret and the clock, so it works offline | Prasad's view on secret and clock handling. Risk: a code can be sent to a friend for the 10 seconds it lasts. Alternatives: one code per student (desk must be online); a daily-rotated secret fetched when online, with spot checks on the last 4 digits |
| W1 | Compare past 3 videos stays manual, by eye; automatic face matching is not decided | Prasad and the hostel office first (biometric data) |
| W9 | Videos kept 30 days, so "last 3" means the last 3 still kept; keep reference clips longer? | Prasad |

## 3. Waiting for the hostel

| ID | Question | Drawn default |
|---|---|---|
| G1 | The warden's decision time and the closed rule | 8:00 PM and 5:30 PM |
| W4 | The "decide by" rule | 2 hours before the outing |
| W6 | The real list of reject reasons | Four reasons |
| PD5 | The list of pass colours, each with a readable text colour | Not final |
| PD6 | The reasons for a new pass | Four reasons |

## 4. Waiting for the owner

| Item | Question |
|---|---|
| Vendor wording | Change Admin Community frames 08 to 12 from "Send to vendor note + Log vendor reply" to "the reply appears automatically; Log vendor reply is the fallback"? Yes or no |
| Meals "My meal plan" row | Does Meals get a row that opens the Meal plan page? Yes or no. Until then the page opens only from Home's Change plan link |
| Student decisions 30 to 45 | Hero black or light, planned answers and credits, the penalty rule, who enters the day-order calendar, App Clip demo or real, and others in `design/reference/final_pack_2026-12/student/00_foundations/README.md` section 8 |
| Not drawn yet | Student Getting started, "How points work", notification settings, instruction sheets; Warden History list and Me; Guardian Withdrawn result, "Sent, waiting for the warden" after Ask to change, invite expired; Admin Add update on a live issue, publish toast, History, Redemptions, rule-change history |
| Student News and Polls | Should the student pages read what the Admin actually sends? (The redesign build shows sample data today) |
| Super Admin sign-in | Does the Super Admin scope need its own sign-in or account? |
| Admin pack | T1 (Approve and send, and the SOS Open button black, lime only while pressed), T2 (answers follow the selected mess), T3 (SOS stays outside Community review) |
| Community | C1 (AI drafts need Admin approval, replacing automatic publication), C2 to C8 (declines, reopen count, tiles, read percentage, announcements, polls) |
| Menu and rewards | M1 to M6 (toast, one-week replace, weekday or day-order, remove or rename, non-veg shape, Tell students off) and R1 to R5 (penalties, who edits rules, rule for wrong regulars, applies from the next meal, ruler ranges) |
| More | O1 (demo states only behind a debug flag) |
| Offline entry details (the decision is made, see ADR-007) | The clock margin (the scanner accepts the current 10-second window plus or minus one; the margin is checked by testing), which time counts for a late sync (device time or server receive time), whether an entry made after the meal closed is refused or accepted as a late entry, and whether the scanner shows a student name offline (today: only valid or invalid) |
| C2 platform details (the choices are made, see ADR-007 and ADR-008) | Which college server holds the backend, database and attachments, how it is hosted and confirmed with SRM or the college; Apple push and Firebase account setup; the polling interval and when to move to server-sent events; the Apple Developer account, domain and review for the App Clip; the session device policy and instant revocation; SRM SSO when SRM confirms it |
| Meal rules details (the decisions are made, see ADR-008) | Whether every mess uses breakfast 7:00 to 9:00, lunch 11:30 to 2:00 and dinner 7:30 to 9:00 pm; the Admin reopen in the apps and removing the Kitchen Reopen link from the pack design; the name of the `engagement` module |
| Outing pass details (the decisions are made, see ADR-008) | The signature details of the server-signed pass; whether a Gate that cannot reach the server checks a signed pass offline and records the exit as Pending; how a cancelled pass reaches an offline Gate |

## 5. Product items still open since October

| # | Decision | Suggested default |
|---|---|---|
| OP-1 | Credits formula, thresholds, rewards and eligibility window | Participation plus accuracy, both counted only from verified data; nothing enforced until approved |
| OP-2 | Community Me too support threshold | `nil`; the Admin publishes manually until decided |
| OP-3 | Digital-outing eligibility formula | Nobody eligible by formula until approved; the existing SRM outing process stays the default |
| OP-4 | Guardian video policy: SRM privacy approval, languages, guardian number verification source, whether the call path is allowed (retention is decided: 30 days, G6) | Build behind a switch; nothing live without SRM approval |
| OP-5 | Whether students answer for Snacks | Menu only |
| OP-6 | Who the `**` gravies are for | Keep the slim non-veg row as drawn |
| OP-7 | How long a missed meal's waste can still be recorded | No limit, with "Not recorded" until saved |
| OP-8 | Pilot naming (sample "Main Mess" or Meenakshi Girls' Mess) | Sample names in Debug only, labelled sample |
| OP-9 | Who can see "Entered without voting" (Door Scanner and the Supervisor before; the Supervisor is gone) | Door Scanner and Admin |
| OP-10 | Student sign-in provider and profile corrections | SRM SSO; not implemented until SRM confirms |
| OP-11 | Dark mode | Light only |
| OP-12 | Kitchen Home: does the SOS panel appear there | Draw it first, then build |
| OP-13 | How Guardian, Warden, Gate Security and Vendor sign in for real (the Guardian design is an SMS link with a code) | Seeded staff sign-in in the prototype |
| OP-14 | What "Forgot password?" does; who may revoke an Admin account | A message that says to ask the admin |

## 6. Technical items still open

| # | Decision | Suggested default |
|---|---|---|
| T-1 | Minimum iOS | iOS 17 (ADR-001) |
| T-2 | Bundle identifier and Apple developer team | Placeholder `in.mealloop.app` |
| T-3 | Colour tokens not named in the documents (`onHero`, `onHeroSecondary`, `danger` were measured) | Keep the measured values and confirm against Figma |
| T-4 | Fonts | System SF fonts |
| T-5 | When live entries and forecasts count as stale | 2 minutes for live entries; no rule yet for forecasts |
| T-6 | Backend hosting | Decide with the first backend slice (task T01 in [`PLAN.md`](PLAN.md)); institution server or cloud |
| T-7 | Where the first slice runs and how the review iPhone reaches it | Decide on 14 December (T01); a developer's machine first |

## 7. Networking and RemoteAPI (from 15 November 2026, still open)

`HTTPClient` and `RemoteAPI` were built against the OpenAPI draft (0.2.0) with no server. Each row below is a choice the code had to make; the suggested default is what the code does today, not a decision.

| # | Decision | Options | Suggested default | Blocks |
|---|---|---|---|---|
| NET-1 | Backend address per build configuration | Info.plist key set per configuration; a build setting; a debug-only override | None: Release passes `baseURL: nil` to `AppEnvironment.makeAPI`, so every call answers "Not implemented" as before. Build settings are not changed without the owner | Any call to a real server |
| NET-2 | Retry of failed requests | No retry; N attempts with a delay, only for requests safe to repeat | One attempt (`HTTPClient.RetryPolicy.none`). The mechanism exists and repeats only reads, `PUT` and writes with an `Idempotency-Key`, reusing the same key. ADR-005 lists mobile retry as open | Door Scanner, Pass Desk under poor signal |
| NET-3 | Keychain access control for the credential | `afterFirstUnlockThisDeviceOnly`; `whenUnlockedThisDeviceOnly`; biometric access control | `afterFirstUnlockThisDeviceOnly` (never synced, never restored to another device) | Production sign-in |
| NET-4 | Request timeout | URLSession default; a shorter staff timeout | 30 s per attempt. A timeout is shown as "did not answer in time", never as done or failed (C4 section 5) | Door Scanner |
| NET-5 | The 21 operations drafted in OpenAPI 0.2.0 | Accept; change paths or shapes | Review each one marked "DRAFT 0.2.0"; `RemoteAPI` follows them until then | Backend implementation |
| NET-6 | `Headcount` response shape | 0.1.0 (forecast, sent, vendorReply); 0.2.0 (the six separate values of FR-HC-002 plus approval and acknowledgment) | 0.2.0, because the domain model and PRD FR-HC-002 are newer than the 0.1.0 draft. **Conflict reported, not settled** | Food Head headcount, Vendor |
| NET-7 | `recordEntry` body | 0.1.0 (qrPayload for a scan, studentId for typed digits); 0.2.0 (always the resolved studentId plus method) | 0.2.0: the app resolves the credential first (`resolveEntryCredential`), then records | Door Scanner |
| NET-8 | `listMeals` date | Required query (0.1.0); optional, server's service date when omitted (0.2.0) | Optional: server time in IST is authoritative (NFR-REL-010) | Student Meals, staff Home |
| NET-9 | Sign in with SRM and the shared role password over the API | Connect them; leave them unconnected | Unconnected: SRM SSO is unverified (OP-10) and the role password must not become production authentication (ADR-005). Both still throw "Not implemented" in Release | Student and staff sign-in |
| NET-10 | Session expiry, renewal and sign-out | Re-sign-in on 401; a renewal credential; server-side revocation on sign-out | A `401` on a signed-in call says "Your session has ended. Sign in again." Nothing renews or clears the stored credential yet. Lifetimes, renewal and device limits are open (ADR-005) | Production sign-in |
| NET-11 | `bearerFormat: JWT` in the OpenAPI draft | Remove; keep | Removed: ADR-005 superseded JWT with opaque bearer tokens | None |
| NET-12 | The `by role:` arguments of repository methods | Send them; let the server take the role from the credential | Not sent: the server resolves role and scope from the credential, so the client cannot claim a role | Every write |
