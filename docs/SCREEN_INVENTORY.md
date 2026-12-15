# Screen inventory

Last updated 15 December 2026. This replaces the October list of every exported frame (654 lines, about 420 states, mostly for the Supervisor and Food Head and for screens that have since been redrawn). The frames are in Figma (file `nzzTAm9YnJRSdKEeYUWUEb`, page "16 Redesign 9 Dec") and in the design pack zip; this repository keeps the pack's documents only, in [`../design/reference/final_pack_2026-12/`](../design/reference/final_pack_2026-12/README.md). Every folder there has a README with the workflow, the frames, the decisions and what is not verified.

The app has **nine roles**: Student, Admin (includes Super Admin), Kitchen Staff, Door Scanner, Pass Desk, Vendor, Guardian, Warden and Gate Security. The Supervisor and Food Head were removed on 9 and 11 December 2026 ([ADR-006](adr/ADR-006-december-2026-decisions.md)).

## How to read the status columns

- **Pack frames**: frames drawn in the December pack (SVG and PNG at 393 x 852, sample data and stand-in fonts). Nothing in the pack was run in the app.
- **This repository (`ios/`)**: the October and November prototype. It was **not redrawn** for the pack: it still has Supervisor and Food Head screens, a separate Super Admin role and the October layouts.
- **`MealLoop-mess`**: the redesign frontend on sample data (private repository `VeeraaVikash/MealLoop-mess`). "Built" there means the commits exist; only the rows marked *verified* were built, tested and compared with a screenshot in the session that wrote this table. Its own list of every frame is `docs/SCREENS.md` in that repository.

## By role

| Role | Pack folder | Pack frames | This repository (`ios/`) | `MealLoop-mess` |
|---|---|---|---|---|
| Student | `student/` | 100 | Earlier prototype, not redrawn | Community (Issues, News, Polls, comments), Meals (Lunch, Dinner, Highlight) and the Meal plan page built and verified (15 Dec); Home partly changed and **on hold**; Notifications, Outing, Credits, Crowd, Feedback, Pass, Entry QR, SOS, You not yet compared with the pack |
| Admin | `admin/` | 69 | Earlier prototype (four tabs Today, Students, Results, More), not redrawn | Built from the pack on 14 Dec (Today, Community, More, Menu, Rewards, Results, sign-in); not re-verified here |
| Vendor | `vendor/` | 5 | Earlier prototype (headcount and acknowledgment), not redrawn | Built on 14 Dec (Issues for you, Will fix, Can't fix); not re-verified here |
| Kitchen Staff | `kitchen/` | 4 | Earlier prototype | Start now, Close meal and Reopen built on 14 Dec; not re-verified here |
| Pass Desk | `pass_desk/` | 14 | Earlier prototype | Live code and colour home, fallback and requests built on 14 Dec; not re-verified here |
| Warden | `warden/` | 28 (plus a flow map) | Earlier prototype | Priority queue, search, compare and decisions built on 14 Dec; not re-verified here |
| Guardian | `guardian/` | 21 | Earlier prototype | Outing dial, code check, review and outcomes built on 14 Dec; not re-verified here |
| Door Scanner | none redrawn | 0 | Earlier prototype | Earlier frames kept; wording only (Admin replaces the Supervisor and Ravi) |
| Gate Security | none redrawn | 0 | Earlier prototype | Earlier frames kept; wording only |

Door Scanner and Gate keep their October frames. Their one rule that matters most does not change: with no connection the screen says "No connection. This entry is NOT recorded." and nothing is queued (the offline scan policy is listed as open in [`OPEN_DECISIONS.md`](OPEN_DECISIONS.md)).

## Student pages (pack `student/`)

| Page | Frames | What it covers |
|---|---|---|
| `home/` | 7 | Lunch in plan, lunch question, after lunch with the rating row, outing day, pass day with Hold, after dinner (planned, not planned); Updates list |
| `meals/` | 3 | Lunch, Dinner, the Highlight info sheet |
| `meal_plan/` | 6 | Day view, All view, not saved yet, same plan for next week, next cycle not published, could not save. The Meals "My meal plan" row is waiting for the owner |
| `community/` | 17 | Issues (open, fixed, backed, info, empty), News, Polls, issue detail, comments, Me too sending and failed, loading, offline, hidden |
| `you/` | 9 | You, Notifications (and empty), notification settings, Spending (and empty), add expense, delete confirm, sign out |
| `outing/` | 10 | Outing pass, approval, gate |
| `credits/` | 4 | Credits page and rules |
| `crowd/` | 6 | Crowd sheet |
| `feedback/` | 15 | Feedback flow, My feedback, the "Is it better?" sheets (sambar and curd) |
| `pass/` | 7 | Special pass |
| `entry/` | 4 | Entry QR |
| `sos/` | 12 | SOS, including saved offline |

Not drawn yet: Student Getting started, "How points work", notification settings detail, instruction sheets, a consolidated Student prompt. See [`OPEN_DECISIONS.md`](OPEN_DECISIONS.md).

## Admin pages (pack `admin/`)

Tabs: **Today, Community, Results, More** (the Students tab and the search circle were removed).

| Folder | Frames | What it covers |
|---|---|---|
| `today/` | 11 | Approve the headcount, answers by mess, SOS alert, loading and offline states |
| `community/` | 20 | Issues (12), Announcements (4), Polls (4): review, vendor, fixed, send, poll |
| `menu/` | 14 | Semester upload, weekly edit, today's change |
| `rewards/` | 5 | Reward catalogue, edit, credit rules |
| `more/` | 8 | Outings, Wednesday pass, Spare food, People and access, History, Sign out |
| `results/` | 9 | Meals, Actions, Reports, weekly report, share |
| `start/` | 2 | Sign in, forgot password |

## Staff, Guardian and Warden (pack folders)

- **Pass Desk (14):** Home before open and live, Student can't show a pass, last 4 digits, match and no match, new pass request, Report a problem hub, Food short, Open problems, Alerts, Me.
- **Kitchen (4):** before the meal, live, Close meal sheet, closed.
- **Vendor (5):** Issues for you, issue sheet, Will fix, Can't fix, Nothing waiting.
- **Warden (28):** Queue, Search, Decide, Watch video, Compare past 3, Approve, Ask, No, Out now, Escalated, History, empty, offline and no-results states, Ask to change (`25` to `28`).
- **Guardian (21):** sign in, Enter code, Activate, request, record, review, sent, Withdraw, Approved, Rejected, Closed, Past answers, error frames, Out of tries. Not drawn: Withdrawn result, "Sent, waiting for the warden" after Ask to change, invite expired.

Flow maps for every feature are in [`../design/reference/final_pack_2026-12/FLOW_MAPS.md`](../design/reference/final_pack_2026-12/FLOW_MAPS.md). The prototype's tap wiring (796 taps, the push and sheet animations) is in `PROTOTYPE_NOTES.md` in the same folder.

## Older screen lists

The October inventory (one row per exported frame, with Figma node ids and per-frame SwiftUI status) is in git history at commit `44da52f` (`docs/SCREEN_INVENTORY.md`). Its frame images were removed from the working tree in December 2026.
