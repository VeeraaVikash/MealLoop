# Current plan

Last updated 15 December 2026. This is the working plan for the team and the single place that says what is decided, what is built, where the work lives and what is waiting. The decisions behind it are in [`../design/reference/final_pack_2026-12/CHANGES_6_TO_11_DEC.md`](../design/reference/final_pack_2026-12/CHANGES_6_TO_11_DEC.md) and [`adr/ADR-006-december-2026-decisions.md`](adr/ADR-006-december-2026-decisions.md); the open items are in [`OPEN_DECISIONS.md`](OPEN_DECISIONS.md).

## Where the work lives

| Repository | What it holds | State (15 Dec 2026) |
|---|---|---|
| `VeeraaVikash/MealLoop` (this repository) | Product and architecture documents, the December design pack notes, and the earlier iOS prototype in `ios/` | Documents are current. The code in `ios/` is the October and November prototype: it still has the Supervisor and Food Head roles and a separate Super Admin case, and it has not been redrawn for the December pack |
| `VeeraaVikash/MealLoop-mess` (private) | The redesign frontend on sample data, with a backend-ready client and an OpenAPI draft (`docs/backend/openapi.yaml`, 48 calls) | Admin and the staff apps follow the December pack (14 Dec). Student Community (News, Polls, comments), Meals and the Meal plan page are built (15 Dec). Student Home, Notifications, Outing, Credits, Feedback and the rest of Student are not finished; Student Home is on hold |
| Backend (Spring Boot and PostgreSQL) | One shared server and database | No backend code is merged. The first slice below is planned, not built |

Nothing in this plan is described as working against a server until a recorded run shows it.

## The goal for 17 December

A Student taps **I'm in** on Rajat's iPhone, sees **Saved**, and still sees the answer after reopening the app. Admin refreshes the same lunch and the number of **I'm in** answers goes from **0 to 1**. Both screens use the same Spring Boot server and PostgreSQL database.

Build for two hours per person per evening, including discussion and testing; use a third hour to fix whatever blocks the next test. The wider milestones are: **19 December** build deadline, **20 December** fixes and rehearsal, **21 December** review.

## Who owns what

| Person | Responsibility |
|---|---|
| Veer | Spring Boot and PostgreSQL setup, review access, and the save of the student's answer |
| Aiyana | Sample mess, lunch, students and Admin; the operation that returns the lunch and the signed-in student's saved answer |
| Ayush Garg | The operation that counts the meal answers for Admin |
| Rajat Pandey | The assigned SwiftUI changes on 14 Dec; from 15 Dec connecting the two screens, the backend integration test and the iPhone tests |

## Tasks

| Task | Owner | Dates | Finish line |
|---|---|---|---|
| T01 Review deployment layout | Team, led by Veer | 14 Dec | Agree where the server and database run and how the review devices connect. Place the Guardian App Clip, the scanner's offline storage and private attachments on the wider C4 diagram and mark each undecided choice | **Update, 16 Dec:** the architecture decisions are recorded in ADR-007 and ADR-008 (hosting on a college or own server; the App Clip, scanner offline storage and attachments are placed on the C2 diagram). The review devices' connection to the server is still to settle.
| T02 First flow API and rules | Team, recorded by Aiyana | 14 to 15 Dec | Three operations: load lunch and the saved answer, save or change an answer, load the Admin counts. One current answer per student per meal; a repeat counts once; the server decides whether the cutoff has passed; agree the meal ID, accepted choices, cutoff and the error the app shows when a save fails |
| T03 Assigned SwiftUI changes | Rajat | 14 Dec | Finish the assigned UI and share the checked build or branch |
| T04 Spring Boot and PostgreSQL setup | Veer | 14 Dec | The backend starts, reaches the database and answers a check URL |
| T05 Sample lunch and accounts | Aiyana with Veer | 14 to 15 Dec | One mess, one lunch with a cutoff, two eligible students with no answer, an Admin for that mess; a way to reset only the sample records. Everyone expects 0 I'm in, 0 Skip, 0 Not sure, 2 No response before the first tap |
| T06 Review access and iPhone connection | Veer and Rajat | 14 to 15 Dec | Separate Student and Admin review sessions; Rajat's iPhone reaches the server |
| T07 Student answer save | Veer | 15 to 16 Dec | Saves I'm in, Skip or Not sure for the signed-in student; a change updates the same record; refuses after the cutoff; confirms only after the database write |
| T08 Student meal and saved answer read | Aiyana | 14 to 16 Dec | Lunch name, meal ID, cutoff and the student's current answer; No response is shown differently from Skip |
| T09 Admin counts | Ayush | 14 to 16 Dec | I'm in, Skip, Not sure and No response for the selected lunch and mess; checks the Admin's access to that mess. A Student saving I'm in gives 1 I'm in and 1 No response; repeating changes nothing |
| T10 Student and Admin screen connection | Rajat | 15 to 16 Dec | Student shows Saving, Saved, or an error with retry; Admin refresh shows the real count |
| T11 Backend integration test | Rajat, with expected values from Aiyana and Ayush | 16 to 17 Dec | An automated test that saves I'm in, reads it back, fetches the Admin count, repeats the save and still sees one I'm in |
| T12 Full walkthrough and handoff | All four | 17 Dec | Reset the sample lunch; save on the iPhone; Admin refreshes on a second device or the simulator; repeat; reopen Student. Record what passed, the build and devices used, and the first remaining issue. If it passes, define the next handoff: Admin approves a headcount, Kitchen receives it |

Dependencies: T05, T07, T08 and T09 can overlap once the team agrees on the meal ID, the student and mess IDs and the answer fields (T02). T10 needs T06 to T09 to verify against the real server. T11 needs T07 to T09 to run.

## Evenings

- **14 Dec:** T01 and T02 together (about 25 minutes), then T03 (Rajat), T04 and T06 (Veer), T05 and T08 draft (Aiyana), T09 start (Ayush). By 9 PM: the UI build status, one first-flow contract and a known way to start the server.
- **15 Dec:** finish T02 (cutoff, server address, expected first result); T06 and the iPhone check; T07 first write; T08 read; T09 count; T10 Student. By 9 PM: one iPhone reaches the shared server and one answer is saved and read back through the API, recorded as two separate checks.
- **16 Dec:** check the sequence reach server, save, reload, count and fix the first failing step; T10 finish; T11 write. Try the full app flow together at 8:45 PM.
- **17 Dec:** T12. First walkthrough by 8 PM, then fix and rerun. By 9 PM share the build tested, what passed and what still needs work.

## What the December design pack decided (9 to 11 December)

- The Supervisor and Food Head roles are gone. The Admin handles shortages, SOS closing, problem reports and the shared staff passwords. Kitchen Staff start the meal early if they want to and close it when service is done; the meal also starts and closes by itself, 1 h 30 after the meal ends. Super Admin stays inside Admin (More, People and access). There are nine app roles: Student, Admin, Kitchen Staff, Door Scanner, Pass Desk, Vendor, Guardian, Warden and Gate Security.
- The approved headcount goes to Kitchen Staff only. The Vendor sees issues the Admin sends and never the headcount or student data.
- Admin has four tabs: Today, Community, Results, More. Community holds Issues, Announcements and Polls. Student Community has Issues, News and Polls, with comments.
- Warden: an ordered queue (soonest outing first), a round Search button, Compare past 3 videos, Ask to change. Guardian: three recording tries, the spoken code checked on the phone, invite link valid 48 hours and used once, video kept 30 days. The details are in [`adr/ADR-006-december-2026-decisions.md`](adr/ADR-006-december-2026-decisions.md).

## Waiting for the owner or Prasad

See [`OPEN_DECISIONS.md`](OPEN_DECISIONS.md). The ones that block building: Vendor wording on Admin Community frames 08 to 12, the Meals "My meal plan" row, Student decisions 30 to 45, the offline scan policy, and the hostel answers G1, W4, W6, PD5 and PD6. Awaiting Prasad: P1 (the pass code and colour clock), W1 (face matching) and W9 (reference clips).
