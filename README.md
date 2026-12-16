# MealLoop

MealLoop is an AI-assisted institutional dining and student-engagement platform. It is designed to improve
meal-demand planning, reduce avoidable food waste, manage crowding at the mess and make student feedback lead to
visible corrective action.

**Today it is an interactive iOS prototype on seeded data**, for the external reviews (first pilot: Meenakshi Girls'
Mess, SRM). It is not a live system: there is no backend yet. A Spring Boot and PostgreSQL backend is being started now
(first slice 14 to 17 December 2026) and an Android client follows later (`CLAUDE.md`; `docs/adr/ADR-003-approved-platform-backend-security.md`,
`docs/adr/ADR-005-frontend-decisions-and-authentication-revision.md`).

## Which branch

Use **`main`**. It is the only branch (owner ruling, 9 November): the owner's sessions push green commits straight to
`main`, with CI (`.github/workflows/ios-ci.yml`) as the safety net. Contributors outside those sessions use pull
requests (see `CONTRIBUTING.md`). Old branches are kept as `archive/*` tags (`docs/BRANCH_ARCHIVE.md`).

## The current plan

[`docs/PLAN.md`](docs/PLAN.md) is the working plan: the goal for 17 December (a Student taps I'm in on an iPhone, the Spring Boot and PostgreSQL server stores it, Admin refreshes and the count goes from 0 to 1), the owners and tasks T01 to T12, the 19, 20 and 21 December milestones, and what is waiting for the owner.

## Where the work lives

| Repository | What it holds |
|---|---|
| `VeeraaVikash/MealLoop` (this one) | The product and architecture documents, the December design pack notes, and the earlier iOS prototype in `ios/` |
| `VeeraaVikash/MealLoop-mess` (private) | The redesign frontend on sample data, following the December pack. Admin and the staff apps were built on 14 December and part of Student on 15 December |

The code in `ios/` here was **not redrawn** for the December pack: it still has the Supervisor and Food Head roles and a separate Super Admin role, which the owner removed on 9 to 11 December ([ADR-006](docs/adr/ADR-006-december-2026-decisions.md)). The documents are current; the code is the earlier prototype.

## Run it

Setup, the schemes, the demo controls and the local checks are in **[`ios/README.md`](ios/README.md)**, the one
canonical place. In short: clone sparsely if you like (the working tree is small, the history is large), open
`ios/MealLoop.xcodeproj`, choose **MealLoop Review** and an iPhone simulator, and run. Every launch starts clean at
Wed 14 Aug, 7:00 AM.

## Roles

There are **nine app roles**: Student, Admin (which includes Super Admin), Kitchen Staff, Door Scanner, Pass Desk, Vendor, Guardian, Warden and Gate Security. The Supervisor and Food Head do not exist any more: the Admin resolves shortages, closes SOS cases and handles problem reports, and Kitchen Staff start and close the meal. The Vendor sees only the issues the Admin sends and never the headcount.

| Role | Design (December pack) | `ios/` here |
|---|---|---|
| Student | 100 frames drawn (Home, Meals, Meal plan, Community with News and Polls, You, Outing, Credits, Crowd, Feedback, Pass, Entry QR, SOS) | Earlier prototype |
| Admin | 69 frames (Today, Community, Results, More) | Earlier prototype (four tabs with Students) |
| Kitchen Staff, Pass Desk, Vendor | Redrawn | Earlier prototype |
| Warden, Guardian | Redrawn | Earlier prototype |
| Door Scanner, Gate Security | Earlier frames kept, wording only | Earlier prototype |

Screen-by-screen status for each repository is in [`docs/SCREEN_INVENTORY.md`](docs/SCREEN_INVENTORY.md). Designs: the
[MealLoop Figma file](https://www.figma.com/design/nzzTAm9YnJRSdKEeYUWUEb/MealLoop) (page "16 Redesign 9 Dec" is the current one).

## What a reviewer can walk in the `ios/` prototype

- **Getting started.** Students: Welcome, Sign in with SRM, Getting your details, Home (a failure offers Try again). Mess
  staff: Staff sign in, Choose your role, What you do, the role's password, Home.
- **One shared story.** The Demo states sheet switches role without losing data or time: a student's answer, an approved
  and sent headcount, a closed meal or a waste report made in one role is what the next role sees.
- **The core path in this prototype.** Student answers breakfast and rates a meal, then the Admin approves and sends the
  headcount, the meal is started and closed, and Kitchen records waste. Outings: Student asks, Guardian answers, Warden,
  Gate. In this older code the meal is still started and closed by a Supervisor and the headcount is acknowledged by the
  Vendor; the December decisions move both ([`docs/PLAN.md`](docs/PLAN.md)).

## Known gaps

No backend: every Release-build call fails on purpose and nobody can sign in. SRM sign-in, guardian SMS, camera
scanning, video capture and vendor delivery are simulated or unverified; nothing is sent to anyone. Camera, haptics and
device feel are not verified on a physical iPhone. The code here predates the December redesign. Open questions:
[`docs/OPEN_DECISIONS.md`](docs/OPEN_DECISIONS.md).

## Folders

| Folder | What it holds |
|---|---|
| `ios/` | The SwiftUI app (iOS 17), its unit tests, the asset catalogs and the bundled fonts |
| `docs/` | Product, architecture, plan and process documents (index: `docs/README.md`) |
| `design/` | Design notes and the December 2026 design pack as documents (`design/reference/final_pack_2026-12/`) |

No image files may be committed outside `ios/`; the commit-rules CI check fails a push that adds one. Frames stay in
Figma and in the design pack zip, not in this repository.

## More

- Documents index: [`docs/README.md`](docs/README.md)
- How to contribute: [`CONTRIBUTING.md`](CONTRIBUTING.md)
