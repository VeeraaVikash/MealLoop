# MealLoop: project context

**Last updated:** 15 December 2026. One page that says what the project is, who is on it, which repositories hold what, and which rules are decided. The requirements are in [`../PRD.md`](../PRD.md) (authoritative), the plan is [`../PLAN.md`](../PLAN.md), the open items are [`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md). Where a status says *verify*, check the repository before relying on it.

## 1. Product in one paragraph

MealLoop is an iOS-first dining and student-engagement platform for SRM Institute of Science and Technology, Kattankulathur (first pilot: Meenakshi Girls' Mess). Students say whether they will eat each meal; the Admin turns the answers into an approved headcount that goes to the kitchen; staff verify entry at the door; the kitchen records leftovers and plate waste after the meal; the Admin compares forecast, headcount and actual results and acts on the causes. Students also report food problems, support each other's reports (Community), follow News and Polls from the Admin, earn small participation credits, and request outings that a guardian and a warden decide.

Core loop: better student participation, better demand signal, better headcount, verified outcomes, corrective action, continuous improvement.

## 2. Team, plan and dates

- Four developers, mostly learning native iOS: **Veer** (Spring Boot, PostgreSQL, the answer save), **Aiyana** (sample data and the meal read), **Ayush Garg** (the Admin counts) and **Rajat Pandey** (SwiftUI changes, screen connection, integration test, iPhone tests). **Veeraa Vikash** is the repository owner and the only UI designer. Prasad gave the 4 December review and is asked about the pass-code clock (P1), face matching (W1) and reference clips (W9).
- **14 to 17 December 2026:** the first backend slice (a Student answer saved on a Spring Boot and PostgreSQL server and counted for the Admin). **19 December** build deadline, **20 December** fixes and rehearsal, **21 December** review. Details and owners: [`../PLAN.md`](../PLAN.md).
- Later: External Review 4 on 27 to 29 January 2027, the pilot in February and March if SRM authorizes it, External Review 5 on 8 to 9 April 2027, the App Fair on 16 April 2027. An Android client (Kotlin, Jetpack Compose) comes after and must not be presented as built.

## 3. Repositories and links

- `VeeraaVikash/MealLoop` (public, default branch `main`): documents, the December design pack notes, and the earlier iOS prototype in `ios/`.
- `VeeraaVikash/MealLoop-mess` (private): the redesign frontend on sample data, with a backend-ready client and its own OpenAPI draft and documents.
- Figma: `https://www.figma.com/design/nzzTAm9YnJRSdKEeYUWUEb/MealLoop` (page "16 Redesign 9 Dec" is current).
- C1 diagram (Eraser, approved 24 October 2026): `https://app.eraser.io/workspace/dtLAj6uiBc7Gl2OndSW2`. It still shows the removed roles; the Mermaid diagram in [`../architecture/C4_ARCHITECTURE.md`](../architecture/C4_ARCHITECTURE.md) is current.

## 4. Roles (nine)

The Supervisor and Food Head were removed on 9 and 11 December 2026 and Super Admin moved inside Admin ([ADR-006](../adr/ADR-006-december-2026-decisions.md)).

| Role | What they do | Sign-in |
|---|---|---|
| Student | Answer meals (or plan them), show the entry QR, see menu and crowd, give feedback, Community (Issues, News, Polls, comments), credits, request outings | SRM SSO (unverified) |
| Admin (includes Super Admin) | Approve or adjust the headcount (reason required) and send it to the kitchen, results, shortages, SOS closing, problem reports, Community, menus, rewards, reports, shared staff passwords. With the Super Admin scope: accounts, roles, scopes, deactivation, password-reset initiation | MealLoop account; Super Admin scope via SRM SSO (unverified) |
| Kitchen Staff | Receive the approved headcount, start the meal early and close it, report shortages, record waste after the meal | MealLoop account |
| Door Scanner Staff | Record entries (QR or last 4 digits), report problems | MealLoop account |
| Pass Desk Staff | Check special-meal passes by live code and colour, request a new pass, report problems | MealLoop account |
| Vendor | Restricted account: see the issues the Admin sends for its mess and reply Will fix or Can't fix. Never the headcount | MealLoop account |
| Guardian | Accept or reject an outing request (recorded code and video) | Authentication unresolved |
| Warden | Final outing decision for authorized hostel blocks | MealLoop account |
| Gate Security | Verify the pass, record exit and return | MealLoop account |

The shared four-digit staff role password in the prototype is a **prototype interaction only**, never production authentication; the Admin issues and resets these passwords.

## 5. Decisions that matter most (the PRD is authoritative)

- **Answers:** I'm in, Skip, Not sure, No response; changeable until two hours before the meal; voluntary; the entry QR is never locked. A student can also plan meals across the day-order cycle (Meal plan).
- **Headcount:** six separate values, never merged (live forecast, cutoff forecast, approved, sent, actual entries, final entries). The Admin approves with a recorded reason, never automatically. The approved headcount and later changes go to **Kitchen Staff only**; the vendor never receives them.
- **Meal control:** the meal starts by itself at its set time and closes by itself 30 minutes after it ends (changed on 16 December, ADR-008); Kitchen Staff may start early or close once service is done, and only the Admin can reopen; meal times for every mess are breakfast 7:00 to 9:00, lunch 11:30 to 2:00 pm and dinner 7:30 to 9:00 pm.
- **Scanning:** an offline or unverified scan is never recorded and never shown as recorded ("No connection. This entry is NOT recorded."); the policy for a later offline queue is open ([`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md)).
- **Shortages, SOS and problem reports:** go to the Admin; an SOS reaches the Admin and Kitchen Staff at once; only the Admin closes it.
- **Community:** the December pack has the Admin review drafts before publication (open question C1: it replaces the PRD's automatic publication and awaits the owner); Me too once per student per issue; "marked it fixed" is not "improvement verified". The Vendor's reply reaches the Admin, and students hear only what the Admin posts.
- **Credits:** definite answers earn small participation credits; an accuracy bonus only when behaviour is reliably verified; a missing scan is never proof of absence.
- **Outings:** student request, guardian decision, warden decision, signed pass, gate exit, gate return; no timeout approves anything. Guardian: three recording tries, the spoken code checked on the phone, invite link 48 hours and single use, video kept 30 days.
- **Pass Desk:** a live code and colour for the whole meal; the desk records nothing on a lookup. The 10-second rotation is proposed and awaiting Prasad.

## 6. Design system

The design rules are in [`design_intent.md`](../design/design_intent.md) and [`prototype_contract.md`](../design/prototype_contract.md), and the December pack in `design/reference/final_pack_2026-12/` overrides them where it differs. In short: the Orbit backdrop on every screen; lime is the only accent and never text on a light surface; one primary action per screen (primary buttons black, lime only while pressed); status as plain words; mono type only for numbers, times and units; targets at least 44 pt. Tokens live in `ios/MealLoop/DesignSystem/Tokens/`; no hex values or font sizes in feature code.

## 7. Documents

See [`../README.md`](../README.md) for the full index. In order of authority: PRD and NFR, then the ADRs (ADR-006 for December), then the C4 and architecture map, then the traceability matrices.

## 8. Architecture and code status

- **Approved (ADR-003, ADR-005, C1):** one native SwiftUI app with role-aware navigation; Android later (shares API contracts, not UI code); Spring Boot (Java) as a modular monolith; PostgreSQL; opaque bearer tokens (ADR-005 replaced the JWT choice); role-oriented presentation over shared business contracts, `@MainActor @Observable` view models, repositories behind protocols, manual injection.
- **`ios/` in this repository:** iOS 17, no dependencies, Debug and Review builds on seeded data, Release shows "Not implemented". It is the earlier prototype: it still has the Supervisor and Food Head and a separate Super Admin role, and it was not redrawn for the December pack.
- **Redesign frontend:** `MealLoop-mess` (see section 3), on sample data. No backend code is merged anywhere.

## 9. How we work

- **Written is not verified is not complete.** Status words must match evidence: "verified" only for what was built, tested and walked through.
- **Branches:** `type/scope-description` (feat, fix, docs, design, chore, refactor, test, spike); never `claude/...` or `cowork/...`; one purpose per branch; one pull request per branch.
- **Commits:** author VeeraaVikash, Conventional Commits (`type(scope): summary`), no co-author trailers, no AI mentions in commits or pull request text. The owner merges; nobody else merges a pull request.
- When documents disagree, the newest owner decision wins; report the conflict instead of choosing silently.

## 10. Risks

The 19 December build deadline against the redrawn screens and the first backend slice; student participation; proving waste reduction without vendor production data (needs a 7 to 14 day baseline); door throughput and connectivity; SRM SSO availability; the guardian channel (iOS only is an adoption risk where guardians use Android); privacy and legal review for faces, voices and behavioural data; the code in `ios/` lagging the documents.
