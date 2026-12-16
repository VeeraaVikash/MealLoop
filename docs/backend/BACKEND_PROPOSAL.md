# Backend proposal

**Status: proposal only.** No backend code exists. The contract is in [`openapi.yaml`](openapi.yaml): 12 first-slice operations (0.1.0, validated with `openapi-spec-validator`) and 21 operations drafted on 15 Nov 2026 (0.2.0, checked for valid YAML and references only). The decision record is [ADR-002](../adr/ADR-002-backend-shape.md).

**Update, 15 December 2026.** Still a proposal: no backend code is merged. The first slice to build is planned for 14 to 17 December ([`../PLAN.md`](../PLAN.md)): a Student answers I'm in, the server stores one current answer per student per meal, and the Admin count goes from 0 to 1. It uses `GET` and `PUT /meals/{mealId}/intentions/me` and `GET /meals/{mealId}/intentions/counts` from [`openapi.yaml`](openapi.yaml) (see the December note in its header for the role names), a sample mess, lunch, two students and an Admin, a cutoff the server enforces, and an integration test that saves, reads back, counts and repeats the save. The December role changes (no Supervisor, no Food Head, the headcount goes to Kitchen Staff only, the Vendor sees issues only) are recorded in [ADR-006](../adr/ADR-006-december-2026-decisions.md).

## Shape: a modular monolith

One Spring Boot application (Java) with one PostgreSQL database. It is split into modules with hard boundaries, so a module can become a separate service later if there is a clear need.

| Module | Owns (tables only this module writes) | Talks to others by |
|---|---|---|
| `dining-core` | the meal lifecycle state machine, messes, meals, menus and dishes, intentions, headcounts (forecast, sent, adjustments with reason and history), vendor replies, entries, entered-without-voting, special passes | Owns the meal lifecycle state machine (scheduled, started, closed, reopened, and the timer: starts at the set time, closes 30 minutes after the meal ends; only the Admin reopens) and publishes `MealStarted`, `MealClosed`, `EntryRecorded`, `HeadcountSent`. Decided 16 Dec 2026, ADR-008 |
| `mess-ops` | shortages, waste reports (per-dish leftovers, plate waste), SOS cases (claims, checks, closing), staff role passwords and device lockouts | Reads dining-core (meal state, meals) through its Java interface, never its tables. Publishes `ShortageReported`, `WasteRecorded`, `SOSRaised` |
| `outings` | outing requests and their state machine, guardian evidence references, warden decisions, gate exit and return events | Publishes `GateExit`, `GateReturn`. Dining reads confirmed exits only |
| `notifications` | the transactional outbox, delivery attempts, push tokens | Consumes events from the outbox; retries until delivered or marked failed |
| `intelligence` *(later, optional)* | nothing in the core database | A separate Python service that reads exported, verified data and returns advisory suggestions. Core endpoints never call it synchronously |

Rules:

- A module reads another module's data only through that module's public interface (or its events), never by joining its tables. This is what makes a later split possible.
- Each module has its own package, its own Flyway migrations folder and its own tests. An ArchUnit (or Spring Modulith) test fails the build if one module imports another's internals.
- Events are written to an **outbox table in the same transaction** as the change, then delivered by the notifications module. Nothing is lost when push delivery fails.

## Why not microservices, Kafka or Kubernetes now

- **The team is four people, mostly learning.** One deployable, one database and one set of logs are far easier to build, debug and demo for External Review 4 (27 to 29 January 2027).
- **The load is small.** The pilot is one mess. Thousands of entries per meal do not need a message broker.
- **Correctness matters more than scale.** Idempotent entries, "missing is not zero" and the meal state machine are easier to guarantee inside one transaction than across services.
- **Docker alone does not give resilience.** Isolation comes from data ownership, timeouts, durable events (the outbox) and failure testing. The modular monolith keeps those properties without network hops.
- **Revisit when** a module needs independent scaling or release cadence, or a team owns it separately. The intelligence service is the expected first split, because it uses Python and is optional by design.

## Reliability principles

1. **Core dining works with AI down.** No dining endpoint calls the intelligence service. Forecasts start as a statistical baseline computed inside `dining-core`; any ML model is optional and compared against that baseline.
2. **Scans are idempotent.** `POST /meals/{mealId}/entries` requires an `Idempotency-Key`. A repeated key returns the original response. A second entry for the same student and meal returns `409 already_recorded`, and the count does not change. A unique constraint on (meal, student) backs this in the database.
3. **Offline scans are never shown as recorded until the server confirms them.** An entry made with no connection is kept on the device as Pending, labelled not yet confirmed, and sent later. The server confirms each one and keeps one entry per student per meal; the device deletes its copy only after the confirmation (ADR-007). A request the server cannot verify and save still fails and is never shown as success.
4. **Notifications retry from durable records.** Every notification starts as an outbox row in the same transaction as the change, with retries and a visible failed state. "Seen" is stored only when the receiver confirmed it.
5. **Missing data stays missing.** Counts are `available` or `unavailable`; leftovers are `entered`, `noneLeft`, `notMade` or `notEntered`. No column defaults a measurement to 0.
6. **Audit trails.** Headcount adjustments, meal start and close, shortage resolution and SOS closing store who, when and why.
7. **Role and mess checks on every request.** The bearer token carries the role and the mess; the server checks both on every endpoint.

## First slice (what the OpenAPI covers)

Student answers a meal → headcount → staff session → meal start → door entry → live and final counts → shortage → meal close → waste report. Feedback, Community, special passes, outings and admin results are not in this slice.

## Data notes

- Times are stored in UTC and shown in the mess's time zone (Asia/Kolkata for the pilot).
- The demo data in the iOS app is never loaded into the backend database. Seeded backend data, if any, lives in a separate schema or database, is labelled as seeded, and is excluded from analytics.

## Backend readiness (16 December 2026)

Decided (the inputs a developer needs): [ADR-003](../adr/ADR-003-approved-platform-backend-security.md), [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md) and [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md). In short: a Spring Boot modular monolith and PostgreSQL on a college or own server; `dining-core` owns the meal lifecycle, `mess-ops` reads it; Feedback, Community and Rewards are their own module (working name `engagement`); MealLoop accounts first and SRM SSO later; a 7-day refresh token for now; Apple push and Firebase; polling now and server-sent events later; every attachment deleted after 30 days.

| Pending item | Who | Needed before |
|---|---|---|
| Spring Boot and PostgreSQL setup, a check URL, the review sessions (T04, T06) | Veer, Rajat | 17 Dec first-slice walkthrough |
| Sample mess, lunch, students and Admin (T05) | Aiyana, Veer | 17 Dec |
| Save and read the student's answer, the Admin counts (T07 to T09): `PUT` and `GET /meals/{mealId}/intentions/me`, `GET /meals/{mealId}/intentions/counts` | Veer, Aiyana, Ayush | 17 Dec |
| Connect the two screens and write the integration test (T10, T11) | Rajat | 17 Dec |
| Which college server hosts the backend and how the review devices reach it | Team with SRM or the college | The real pilot, not the 17 Dec run |
| Regenerate the OpenAPI role enums and `supervisorName` for the nine roles, mark the vendor headcount operations superseded | Team | The second slice |
| OpenAPI 0.4.0: meal-secret download, Pending entries batch confirmation, Admin review list, outing pass signing and Gate operations | Team | The offline and outing work, after 21 Dec |
| Session device policy and instant revocation | Team | After the first slice |
| Polling interval, Firebase and Apple push account setup | Team | Notifications work |
| Apple Developer account, a domain and Apple review for the Guardian App Clip | Owner | The App Clip work |

The offline QR check, Pending sync, meal secrets and signed outing pass are decided but are not in the first slice. Nothing in this table is built.
