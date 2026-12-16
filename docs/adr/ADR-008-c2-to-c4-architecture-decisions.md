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
| Meal times and close | Every mess uses these meal times: breakfast 7:00 to 9:00, lunch 11:30 to 2:00 pm, dinner 7:30 to 9:00 pm. A meal starts by itself at its start time and closes by itself 30 minutes after it ends (replaces 1 h 30): breakfast closes 9:30, lunch 2:30 pm, dinner 9:30 pm |
| Reopen | Only the Admin can reopen a closed meal. The Kitchen Home Reopen link of the pack is removed; the pack frames are not redrawn here |
| Scan after close | Every scan that reaches the server after the meal has closed is accepted as a late entry, marked late, and the Admin sees it |
| Pass token | A server-signed outing pass. When the warden approves, the server signs the pass payload (pass ID, student ID, outing window start and end, issued time) with a private key that never leaves the server. The QR holds the payload and the signature. The Gate app holds only the matching public key, so it can check a pass but cannot make one. The working choice is an Ed25519 signature, settled when building |
| Gate with no connection | No offline outing exit or return. The Gate checks the signature and window, and the server records the exit or return only when it confirms; a pass the warden cancelled is refused because the server is the truth. Without a connection staff use the authorized manual continuity route (NFR-REL-006) and the warden is told. The return follows the same rule for consistency; the owner decided it for the exit |
| Expired unused pass | The pass expires, nothing is recorded as an exit, the student and warden are told, and the student requests again. No timeout approves anything |
| Late return | The gate return is recorded with a late flag and the warden and guardian are notified. Nothing is changed or approved automatically |
| Attachment retention | Every attachment, including the guardian video, is deleted 30 days after it is stored |

## Settled while building

These are details inside the decisions above, not open questions about them. See [`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md) section 4: the device policy and instant revocation for sessions, and the name of the `engagement` module.

## Consequences

- PRD FR-SUP-002 (close after 30 minutes, reopen by the Admin), the backend proposal, ADR-006 SV1 and the C4 text were updated to match.
- The December pack text was updated with change notes (README, OPEN_DECISIONS, kitchen README, FLOW_MAPS and others). The Figma frame Kitchen `04_meal_closed` was redrawn on 16 December 2026 (the Reopen link and its prototype hotspot removed; a note says only the Admin can reopen). The exported SVG and PNG files of the pack are not regenerated.
