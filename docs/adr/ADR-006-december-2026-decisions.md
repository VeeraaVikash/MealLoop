# ADR-006: December 2026 role, workflow and first-slice decisions

- Status: **Accepted** for the owner decisions marked Decided below (9 to 11 December 2026). **Proposed, awaiting Prasad:** P1, W1 and W9. **Open:** the hostel answers listed at the end. The first backend slice is **Planned**, not built.
- Date: 15 December 2026.
- Sources: `design/reference/final_pack_2026-12/OPEN_DECISIONS.md`, `CHANGES_6_TO_11_DEC.md` and the role READMEs in the same folder; the team execution plan in [`../PLAN.md`](../PLAN.md). IDs such as SV1 or G4 are the pack's own.
- Changes: the role list in [ADR-003](ADR-003-approved-platform-backend-security.md) (11 roles). Everything else in ADR-001 to ADR-005 stands.

## Context

Between 6 and 11 December 2026 the owner redrew the apps and removed roles that the October documents still describe. The pack records each decision and each open question. This record keeps the decisions in one place so that the PRD, the architecture documents and the code can be brought to it.

## Decisions

### Roles

| ID | Decision | Status |
|---|---|---|
| SV2, SV3, SV4, SV6 | The Supervisor and Food Head roles do not exist. The Admin resolves and closes shortages and SOS cases, handles problem reports, and issues and resets the shared staff passwords. An SOS reaches the Admin and Kitchen Staff at once. The four mess supervisors leave the app; the Kitchen staff count stays 20 | Decided |
| (9 Dec) | Super Admin stays inside Admin (More, People and access), with no separate screens. The app has **nine roles**: Student, Admin, Kitchen Staff, Door Scanner, Pass Desk, Vendor, Guardian, Warden, Gate Security. Whether the Super Admin scope needs its own sign-in is open | Decided; sign-in open |
| SV1 | The meal starts by itself at its set time (staff may start early) and closes by itself 1 h 30 after the meal ends (staff may close it once service is done). Kitchen Staff do this | Decided 11 Dec. The close buffer changed to 30 minutes on 16 December ([ADR-008](ADR-008-c2-to-c4-architecture-decisions.md)) |
| SV7 | Door Scanner and Pass Desk keep their SOS panel and "I'll go and check" | Decided 11 Dec |
| C3 | The Vendor role stays, scoped to issues the Admin sends. The Vendor never sees the headcount, the forecast or student data. The approved headcount and later changes go to Kitchen Staff only; Tell students is a toggle and the Kitchen is always told | Decided 9 Dec |
| A1 to A7 | The assumptions drawn without separate approval (Spending "+" button, Community Backed, Info and Empty frames, News and Polls, Meals Dinner and the Highlight sheet, notification items, time-step taps, comments, Warden search hint and the Kitchen buffer) | Confirmed 11 Dec |

### Guardian

| ID | Decision | Status |
|---|---|---|
| G3 | Three recording tries | Decided 11 Dec |
| G4 | The app checks the spoken code on the phone with Apple's on-device speech recognition; the video stays on the phone. It needs one more permission. A wrong "not matched" is possible in noise or with accents, which is why the warden still listens to the code | Decided 11 Dec |
| G5 | Invite link valid 48 hours, single use | Decided 11 Dec |
| G6 | Video kept 30 days | Decided 11 Dec |
| G7, G8, G9 | Messages and Help are not needed for review; after Closed the student can ask again at once; Past answers carries the note "A warden may compare your video with your past answers." | Decided 11 Dec |

### Warden and Pass Desk defaults (no objection raised)

First sent goes first for outings at the same time (W3); Next student is the main button after a decision (W5); a request waits in the queue after Ask (W7); search covers Escalated and shows first name plus last 4 (W10); the round Search button stays Warden only (S1). Pass Desk: one code for the whole meal (PD1), the desk records nothing (PD2), Mark done is the only way a reissue becomes Done (PD3).

### Proposed, awaiting Prasad

| ID | Proposal | Why it is not decided |
|---|---|---|
| P1 | One shared pass code and colour for everyone at the meal, changing every 10 seconds, worked out on each phone and at the desk from a secret and the clock, so it works offline | The owner chose it on 11 December in the pack, but it needs Prasad's view on secret and clock handling. Risk: a student can send the code to a friend, who has 10 seconds to use it. Other options: one code per student (needs the desk online); a shared code whose secret is rotated daily and fetched when online, with spot checks on the last 4 digits (the pack's recommendation for later hardening) |
| W1 | Compare past 3 videos is manual, by eye. Automatic face matching is not decided | Biometric data: needs Prasad and the hostel office first |
| W9 | Videos kept 30 days, so "last 3" means the last 3 still kept; whether to keep reference clips longer | Needs Prasad |

### Open, waiting for the hostel

G1 (warden decision time and closed rule; 8:00 PM and 5:30 PM are drawn), W4 (decide-by rule; 2 hours before is drawn), W6 (the real reject reasons; four drawn), PD5 (the pass colour list) and PD6 (the reasons for a new pass; four drawn).

### First backend slice (planned)

The first end-to-end slice is a Student answering **I'm in** and Admin seeing the count, on one Spring Boot server and one PostgreSQL database ([ADR-003](ADR-003-approved-platform-backend-security.md), A4 and A5). It has three operations: load the lunch and the signed-in student's saved answer; save or change the answer; load the counts for the Admin. There is one current answer per student per meal; changing it updates the record; a repeat counts once; the server, not the phone, decides whether the cutoff has passed and confirms only after the database write. The schedule, owners and finish line are in [`../PLAN.md`](../PLAN.md). Nothing here is built until a recorded run shows it.

## Consequences

- ADR-003's "11 roles" is superseded by the nine roles above. The `ios/` code in this repository still has the Supervisor and Food Head and a separate Super Admin case; it will not match the documents until it is redrawn. The redesign frontend is being built in the separate repository `MealLoop-mess`.
- The PRD (version 0.4) and the traceability matrix carry the changed requirements: FR-SUP-001 to FR-SUP-007 (IDs kept), FR-HC-006 to FR-HC-008, FR-VEN-001 to FR-VEN-005, FR-ID-003 and FR-ID-005.
- P1, W1 and W9 must not be described as decided anywhere until Prasad answers.
