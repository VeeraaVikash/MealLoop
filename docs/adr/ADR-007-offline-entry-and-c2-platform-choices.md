# ADR-007: Offline entry, meal secret and C2 platform choices

- Status: **Accepted** (owner decisions of 16 December 2026). The items under "Settled while building" are details, not open decisions.
- Date: 16 December 2026.
- Sources: owner decisions in the architecture review of 16 December 2026; [`OPEN_DECISIONS.md`](../OPEN_DECISIONS.md) (the earlier offline scan question, now closed); [`../architecture/C4_ARCHITECTURE.md`](../architecture/C4_ARCHITECTURE.md).
- Changes: replaces the earlier pilot rule that an offline scan is never recorded and no queue exists (NFR-REL-005, FR-ATT-007, the `CLAUDE.md` rule). Everything else in ADR-001 to ADR-006 stands.

## Context

The 14 to 17 December plan (task T01) asked for the scanner's offline storage, the Guardian App Clip and private attachment storage to be placed on the architecture diagram. The earlier rule was that an offline scan is never recorded and nothing is queued (option A). The owner chose to keep offline entries on the device (option B, narrowed), and decided the first C2 platform choices.

## Decisions

### Offline entry

- The dynamic entry QR is the main path. The scanner checks it on the device against the meal secret and the clock, as for the Pass Desk code (P1). When the QR cannot be scanned, the last 4 digits are entered by hand as the fallback.
- With no connection, both are saved on the device with no limit other than the free storage and shown as **Pending, not yet confirmed**, never as recorded.
- When the connection returns, the app sends them to the server. The server confirms each entry and keeps one entry per student per meal. The device deletes an entry only after the server confirms it.
- An entry that matches no student, or several students, goes to the Admin review list.

### Meal secret and the QR check

- One shared secret per meal. The server makes it; the student phone and the scanner phone both hold it. The student phone mixes it with the student's random ID and the current 10-second window into a code and shows ID plus code as the QR. The scanner reads the ID, recalculates with the same secret and its own clock, and accepts the QR only if the codes match. The scanner holds no per-student keys.
- Each time the app is opened online it downloads the secrets for today's meals and the next day's meals (2 days). Each phone keeps them in the iOS Keychain and deletes a secret after its meal closes. A phone with no secret cannot make a QR; staff use the last-4 fallback.
- Accepted pilot risk: anyone who extracts the secrets from a scanner phone can make passes for those meals. Limits: a short key lifetime, Keychain storage, the server's one entry per student per meal, and the Admin review list. Signing keys (scanners check passes but cannot make them) are a later hardening step, not planned for the 19 December build.
- Pending entries are sent automatically when the app is open and the connection returns, and again when the app is opened or brought forward. A "Send now" button covers anything stuck, and a banner shows how many are waiting. Each entry has its own ID, so a retry cannot count twice. iOS does not guarantee background sending, so staff open the app on wifi after the meal. Entries are lost if the phone is lost or the app is deleted before they are sent.
- Scope for 19 December: the first backend slice is the Student answer and the Admin count. The offline QR, Pending entries and sync are not in that slice; they appear in the prototype with local demo data and are not claimed as working against a server.

### Guardian App Clip

Real registration is planned. The App Clip cannot bypass the warden decision. Guardian authentication (P78) is still unresolved.

### C2 platform choices

| Choice | Decision |
|---|---|
| Private attachment storage (guardian video kept 30 days, other sensitive files) | A college or own server |
| Push notifications | Apple push and Firebase (Firebase is there so Android can share it later) |
| Live updates (Admin count and others) | Polling every few seconds for the first build, to meet the 5-second target (NFR-REL-004); server-sent events later |

## Settled while building

These are details inside the decisions above, not open questions about them. See [`OPEN_DECISIONS.md`](../OPEN_DECISIONS.md) section 4.

## Consequences

- `CLAUDE.md`, `.claude/rules/contracts-and-security.md`, PRD FR-ATT-007, FR-PASS-006 and DI-10, and NFR-REL-005 and NFR-REL-011 were updated to match. FR-PASS-006 applies the same Pending rule to the Pass Desk for consistency; the owner is asked to confirm that.
- A backend idempotency ledger with database uniqueness (one entry per student per meal) is needed before any offline entry is accepted by a real server.
