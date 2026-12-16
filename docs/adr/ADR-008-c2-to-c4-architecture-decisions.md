# ADR-008: C2 to C4 architecture decisions

- Status: **Accepted** (owner decisions of 16 December 2026). Anything marked "to confirm" needs SRM or the college.
- Date: 16 December 2026.
- Sources: owner decisions in the architecture review of 16 December 2026; [ADR-006](ADR-006-december-2026-decisions.md), [ADR-007](ADR-007-offline-entry-and-c2-platform-choices.md), [`../architecture/C4_ARCHITECTURE.md`](../architecture/C4_ARCHITECTURE.md).
- Changes: ADR-006 SV1 (the close buffer changes from 1 h 30 to 30 minutes) and the Kitchen Home Reopen link of the December pack (reopen moves to the Admin). Everything else in ADR-001 to ADR-007 stands.

## Decisions

### C2: sessions, hosting, sign-in

| Choice | Decision |
|---|---|
| Sessions | A refresh token lasts 7 days, the working value for now. The device policy and instant revocation are settled after the first backend slice |
| Hosting | The backend and the database run on a college or own server, the same place as the attachments. SRM or the college still has to confirm the server |
| Sign-in | MealLoop-managed accounts for the pilot. SRM SSO stays intended but unverified until SRM confirms it exists and how it works |

### C3: modules

| Choice | Decision |
|---|---|
| Meal lifecycle (scheduled, started, closed, reopened, and the timer) | `dining-core` owns it and publishes `MealStarted` and `MealClosed`. `mess-ops` reads the meal state through `dining-core`'s interface for shortages, waste and SOS. This replaces the 16 December proposal that `mess-ops` owns it |
| Feedback, Community and Rewards | Their own module, working name `engagement`. It reads meal context from `dining-core` through an interface |

### C4: entry, meal, outing, evidence

| Choice | Decision |
|---|---|
| Meal times and close | The owner gave these meal times: breakfast 7:00 to 9:00, lunch 11:30 to 2:00 pm, dinner 7:30 to 9:00 pm. A meal starts by itself at its start time and closes by itself 30 minutes after it ends (replaces 1 h 30). Whether every mess uses these times is to confirm |
| Reopen | Only the Admin can reopen a closed meal. The Kitchen Home Reopen link of the pack is removed; the pack frames are not redrawn here |
| Scan after close | Every scan that reaches the server after the meal has closed is accepted as a late entry, marked late, and the Admin sees it |
| Pass token | A server-signed outing pass. The server signs each approved pass with its window; the Gate app checks the signature and the window, and the server records exit and return. The signature details are settled when building |
| Expired unused pass | The pass expires, nothing is recorded as an exit, the student and warden are told, and the student requests again. No timeout approves anything |
| Late return | The gate return is recorded with a late flag and the warden and guardian are notified. Nothing is changed or approved automatically |
| Attachment retention | Every attachment, including the guardian video, is deleted 30 days after it is stored |

## Settled while building

These are details inside the decisions above. See [`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md) section 4: whether every mess uses the same meal times, and how the Admin reopen and the removed Kitchen Reopen link appear in the apps; whether a Gate that cannot reach the server checks a signed pass offline and records the exit as Pending, and how a pass cancelled after it was issued reaches an offline Gate; the device policy and instant revocation for sessions; and the name of the `engagement` module.

## Consequences

- PRD FR-SUP-002 (close after 30 minutes, reopen by the Admin), the backend proposal, ADR-006 SV1 and the C4 text were updated to match.
- The Kitchen Home design of the December pack still shows a Reopen link. It needs a design change before it is built; this ADR does not redraw it.
