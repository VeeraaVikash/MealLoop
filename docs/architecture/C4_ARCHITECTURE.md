# MealLoop — C4 Architecture

**Version:** 0.5 · **Date:** 2026-12-16 · **Overall status:** the owner decided the open C2, C3 and C4 choices on 16 December 2026 ([ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md), [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)). C1 is owner approved, and the owner reviewed and confirmed the C2, C3 and C4 drawings on 16 December 2026. Nothing is implemented, and none of this is SRM approval.

**Eraser copies (team "Veeraa's Team"):** [C1 December](https://app.eraser.io/workspace/dtLAj6uiBc7Gl2OndSW2?diagram=pN7RWNJM0bnJoKSJJqTa&layout=canvas) · [C2 containers](https://app.eraser.io/workspace/A7dLyPUjOuDdG6aRu2xz?diagram=u6EJ0pgPcO_Q9dvJHvTe&layout=canvas) · [C3 components](https://app.eraser.io/workspace/A7dLyPUjOuDdG6aRu2xz?diagram=t5mMwCz_uvfyrT6xHor4&layout=canvas) · [C4 offline entry](https://app.eraser.io/workspace/A7dLyPUjOuDdG6aRu2xz?diagram=wqHW2CtKRRF50YlIgbs8&layout=canvas) · [C4 meal lifecycle](https://app.eraser.io/workspace/A7dLyPUjOuDdG6aRu2xz?diagram=vkfrnV74MWiR94nCBo0I&layout=canvas) · [C4 outing pass](https://app.eraser.io/workspace/A7dLyPUjOuDdG6aRu2xz?diagram=ba3GMLws-Snh6Wr0TPjU&layout=canvas). The C1 October diagram in the C1 Eraser file is the earlier approved version.

**Review sequence:** PRD → NFR → C1 → C2 → C3 → selective C4 → ADRs → data model and API contracts  
**First pilot:** Meenakshi Girls' Mess, SRMIST Kattankulathur

| Document control | Status |
|---|---|
| **C1 — System Context** | **OWNER APPROVED — 24 October 2026** (see [C1 owner approval](#c1-owner-approval)) |
| **C2 — Container** | DECIDED: platform, backend, security and the 16 December choices are owner decisions ([ADR-003](../adr/ADR-003-approved-platform-backend-security.md), [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md), [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)); the container diagram is owner-reviewed (16 December 2026) |
| **C3 — Component** | DECIDED and reviewed 16 December 2026 |
| **C4 — Code** | DECIDED and reviewed for four areas, 16 December 2026 |
| **Overall architecture** | STILL UNDER REVIEW |

> This is an architecture proposal informed by [PRD v0.3](../PRD.md) and [NFR v0.3](../NFR.md). Both are still review drafts under owner review and are not owner-approved. Do not present proposed infrastructure or external integrations as deployed, confirmed, or institutionally authorized. The existing [ADR-002](../adr/ADR-002-backend-shape.md), [backend proposal](../backend/BACKEND_PROPOSAL.md), and [first-slice OpenAPI](../backend/openapi.yaml) remain proposals, not decisions approved by this document.

## What C1 / C2 / C3 / C4 mean

| Level | Question answered | Status in this draft |
|---|---|---|
| **C1 — System Context** | Who uses MealLoop, and what systems does it interact with? | **Owner approved — 24 October 2026** ([record](#c1-owner-approval)) |
| **C2 — Container** | Which independently deployable applications and data stores form MealLoop? | **Choices decided (ADR-003, ADR-007, ADR-008); the container diagram below was reviewed and confirmed by the owner on 16 December 2026** |
| **C3 — Component** | Which components/modules inside the backend own each business operation and boundary? | **Decided and reviewed 16 December 2026** |
| **C4 — Code** | How do classes, interfaces and code collaborate inside a selected component? | **Selective: four areas decided and reviewed 16 December 2026** |

"C4 model" is the name for all these views. A full class-level diagram is **not** a prerequisite for every feature. A C4 *container* means an application or data store that can execute or deploy separately, not a Docker container.

## C1 — System context

### Update, 15 December 2026

The owner changed three of the C1 decisions below on 9 to 11 December 2026 ([ADR-006](../adr/ADR-006-december-2026-decisions.md)). The approval text is kept as it was recorded; read it with these changes:

- **Roles.** There is no Supervisor and no Food Head. The Admin resolves shortages and SOS cases and handles problem reports; Kitchen Staff start and close the meal; Super Admin is a scope inside Admin. Nine app roles. Where the text and diagrams below say Food Head / Admin, read Admin; where they say Supervisor, read Kitchen Staff (meal start and close) or Admin (shortages, SOS, problem reports).
- **Vendor (decisions 4 and 5).** The vendor is still a restricted MealLoop user and not an API integration, but it no longer sees the approved headcount or acknowledges it. It sees the issues the Admin sends and replies Will fix or Can't fix. The approved headcount goes to Kitchen Staff only.
- **Placeholders for the next diagram (task T01 of [`../PLAN.md`](../PLAN.md)).** Three pieces are placed on the wider architecture diagram, all decided on 16 December 2026 in [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md): the Guardian App Clip (real registration planned), the scanner's offline storage (entries kept on the device as Pending until the server confirms), and private attachments on a college or own server (guardian video and other sensitive files, [ADR-003](../adr/ADR-003-approved-platform-backend-security.md) A6; the December pack keeps the guardian video on the phone for the speech check and keeps the uploaded video 30 days).
- **First backend slice (planned).** One Spring Boot server and one PostgreSQL database serving a Student answer and the Admin count ([ADR-006](../adr/ADR-006-december-2026-decisions.md)). Nothing is built.

### C1 owner approval

The repository owner explicitly approved **C1 — System Context** on **24 October 2026**. Approved diagram (editable, Eraser): [C1 — System Context](https://app.eraser.io/workspace/dtLAj6uiBc7Gl2OndSW2?diagram=mfEHZZ5nqX1EL8ZrddzQ&layout=canvas). The Mermaid diagram below is the in-repository equivalent.

Approved C1 decisions:

1. Students and Super Admins use SRM SSO, subject to SRM IT integration feasibility.
2. Other operational users (Admin, Kitchen Staff, Door Scanner Staff, Pass Desk Staff, Warden, Gate Security) and the Vendor have individual MealLoop-managed accounts.
3. The Super Admin scope manages account provisioning and permissions; an Admin account without that scope has operational responsibilities only. (Originally a separate Super Admin role; inside Admin since 9 December 2026.)
4. The Vendor is a restricted MealLoop user, not an external vendor API integration.
5. The Vendor sees the issues the Admin sends for its assigned mess and replies Will fix or Can't fix. (Originally: approved headcounts and acknowledging receipt; changed 9 December 2026.)
6. Notifications may use external providers, but MealLoop retains the authoritative event records.
7. Guardian authority comes from institutionally verified contact information or an approved correction.
8. The existing manual outing procedure remains available.

**Limits of this approval.** Owner approval of these system boundaries is **not** SRM approval, **not** production-readiness certification and **not** verification that any external integration is available. SRM SSO feasibility, the guardian authentication mechanism, the notification provider, hosting and provider choices, vendor acknowledgment rules (deadline, escalation, fallback, and whether a later update supersedes an earlier acknowledgment) and guardian-evidence privacy policy all remain open (see [`OPEN_DECISIONS.md`](../OPEN_DECISIONS.md)). Approving C1 does not approve C2, C3, C4, ADR-002, the backend proposal, the OpenAPI draft or any backend technology.

**Eraser artifact (not applied).** The approved Eraser diagram was drawn in October and still shows a Supervisor and a Food Head, and a vendor that receives the headcount. It is not updated here; the Mermaid diagram below is current.

### People and external systems

**Internal actors (MealLoop users).** Every internal actor, including the vendor, is a user of MealLoop with a MealLoop identity.

- **Student:** views the menu, submits meal intentions, shows the entry QR, reports issues, views eligible credits, requests outings.
- **Super Admin scope (inside Admin):** system-level identity and institutional configuration: account provisioning, role assignment, scope changes, account deactivation and password-reset initiation. The detailed permission matrix is OPEN. It cannot read any user's password.
- **Admin:** manages operational mess workflows (headcount approval and sending it to Kitchen Staff, shortages, SOS closing, problem reports, Community, menus, rewards, reports, shared staff passwords).
- **Kitchen Staff, Door Scanner Staff, Pass Desk Staff:** mess operations, within their assigned mess. Kitchen Staff also start the meal early and close it.
- **Vendor (restricted account):** signs in to its own restricted MealLoop account, sees the issues the Admin sends for its assigned mess and replies. The vendor is **not** an external system and there is **no direct vendor API**, and the vendor never sees the headcount.
- **Guardian:** reviews and accepts or rejects an outing request via mobile web; acceptance starts the separately handled verification evidence. Guardian authentication is an unresolved design problem. *Note (1 November 2026): the owner's later client-platform decision puts the Guardian inside the one native iOS application (ADR-003, A1); the mobile-web wording in this approved C1 text is under review (C-34, P78).*
- **Warden and Gate Security:** scoped to their authorized hostel or block and outgoing pass events.

**External systems and institutional authorities.**

- **SRM SSO and identity infrastructure (unverified):** the intended sign-in source for Students and Super Admins. **SRM SSO feasibility is unverified.** No protocol, client registration, user attributes or administrative API is assumed to exist, and no fallback identity scheme is approved.
- **SRM institutional guardian-contact authority (unverified):** the source of a verified guardian contact record, or of an institutionally authorized correction. A student cannot replace guardian contact information and immediately create a new approver.
- **External notification and messaging providers (provider undecided, unverified):** deliver push or other institutionally authorized messages, including email for account invitations and password resets. MealLoop keeps the authoritative notification and event record.
- **SRM's existing manual outing procedure:** remains available for ineligible students and wherever digital outings are not authorized.
- **SRM policy and approval authorities:** institutional approval of identity-verification methods, video retention, consent, access delegation, outing policy, rewards and pilot rollout.
- **Optional AI or model provider (undecided):** advisory only; shown in C1 only because the C2 draft already lists optional intelligence.

**Note (not in C1).** The Phase 2 RFID and camera return station is a proposed item and is outside the scope of C1 and of the December target.

### Context diagram

Solid arrows are direct use. Dashed arrows are unverified integrations or institutional dependencies. MealLoop is drawn as one system.

```mermaid
flowchart LR
  subgraph users["MealLoop users"]
    stu["Student"]
    fh["Admin (includes Super Admin scope)"]
    kit["Kitchen Staff"]
    door["Door Scanner Staff"]
    pd["Pass Desk Staff"]
    ven["Vendor (restricted account)"]
    gua["Guardian"]
    war["Warden"]
    gate["Gate Security"]
  end
  ml["MealLoop"]
  subgraph ext["External systems and authorities"]
    sso["SRM SSO and identity (unverified)"]
    gc["SRM guardian-contact authority (unverified)"]
    msg["Notification and email providers (undecided)"]
    man["SRM manual outing procedure"]
    pol["SRM policy and approval authorities"]
    ai["Optional AI provider (undecided)"]
  end
  users -->|"use"| ml
  ml -.->|"Student and Super Admin sign-in"| sso
  ml -.->|"verified guardian contact"| gc
  ml -.->|"push and email delivery"| msg
  ml -.->|"optional advice"| ai
  war -.->|"existing process stays available"| man
  pol -.->|"approvals"| ml
  ven -. "sees issues only, never the headcount" .-> ml
```

**Pieces for the wider diagram (task T01, decided 16 December 2026).** These are not in C1 because each is inside MealLoop or a client, not an outside system. They are drawn on the C2 diagram: the Guardian App Clip (real registration planned), the scanner's offline storage (pending entries, decided 16 December 2026), and private attachments.

**Legend.** Solid line: a confirmed relationship, where users use MealLoop. Dashed line: an unverified integration or an undecided or institutional dependency; it must not be read as an existing or available integration. "Confirmed direction" in the table below means the owner approved the boundary, not that the integration exists.

| Actor or external system | What it does | How it authenticates | Status |
|---|---|---|---|
| Student | Meal answers, entry QR, reports, credits, outing requests | SRM SSO | Confirmed direction; SSO feasibility unverified |
| Admin with Super Admin scope | Account provisioning, role assignment, scope changes, deactivation, password-reset initiation; cannot read passwords | SRM SSO (feasibility unverified) | Confirmed direction (scope inside Admin since 9 Dec 2026); SSO feasibility unverified; detailed permission matrix open |
| Admin | Headcount approval and sending it to Kitchen Staff, shortages, SOS closing, problem reports, Community, menus, rewards, reports | MealLoop-managed account (email and password) | Confirmed direction |
| Kitchen Staff | Receives the approved headcount; starts the meal early and closes it; counts, waste reports | MealLoop-managed account | Confirmed direction |
| Door Scanner Staff | Entry scanning | MealLoop-managed account | Confirmed direction |
| Pass Desk Staff | Special-pass checks | MealLoop-managed account | Confirmed direction |
| Vendor (restricted account) | Sees the issues the Admin sends for its assigned mess and replies Will fix or Can't fix; never sees the headcount | MealLoop-managed account | Confirmed direction (changed 9 Dec 2026); reply deadline, escalation and fallback open |
| Guardian | Accepts or rejects an outing request; video evidence | To be decided | Open; guardian authentication unresolved; a screen of the one iOS app (ADR-003 A1), App Clip undecided |
| Warden | Final outing decision, scoped to own block | MealLoop-managed account | Confirmed direction |
| Gate Security | Records gate exit and return | MealLoop-managed account | Confirmed direction |
| SRM SSO and identity infrastructure | Intended sign-in for Students and Super Admins | Not applicable | Unverified |
| SRM guardian-contact authority | Verified guardian contact records and authorized corrections | Not applicable | Unverified |
| Notification and email providers | Deliver push, invitation and reset messages | Not applicable | Provider undecided; unverified |
| SRM manual outing procedure | Existing outing process | Not applicable | Existing; remains available |
| SRM policy and approval authorities | Approve identity methods, retention, consent, access delegation, outing policy, rewards | Not applicable | Approvals required |
| Optional AI provider | Advisory computation | Not applicable | Undecided |

**System boundary:** MealLoop owns its product records, authorizations, audit history, and outcomes that its server commits. It does **not** own the vendor's food-production process, guardian's real-world identity, SRM's policies, the campus network, or the external notification provider.

### Context constraints

1. Student intention is not attendance; a QR entry confirms entry, not food served or consumed (PRD DI-1, DI-3, DI-7).
2. Live forecast, Cutoff forecast, Approved headcount, Sent (published-to-vendor) headcount, Actual entries and Final entries are separate facts (FR-HC-002).
3. AI cannot independently grant safety permissions or block core dining (NFR-REL-008).
4. No offline scan or pass check is represented as a digitally recorded success during the pilot (NFR-REL-001, NFR-REL-005); authorized manual continuity is **separate**, with audited reconciliation. *Decided 16 December 2026, not yet written into this rule's wording:* offline entries are kept on the device as Pending, never shown as recorded, and sent to the server later (ADR-007).
5. Outing activation, guardian video collection, retention and real reward redemption remain subject to SRM approval (NFR-DEP-004).
6. Initial digital outing **pilot eligibility** covers the SRM-authorized cohort without participation/reliability enforcement; post-pilot eligibility requires both based on validated evidence (FR-OUT-024, FR-OUT-028).
7. Identity has two arrangements: SRM SSO for Students and Super Admins (feasibility unverified) and individual MealLoop-managed accounts for all other internal users, including the vendor (FR-ID-001, FR-ID-002). Production actions are individually attributable (FR-ATT-015). The shared four-digit role password is a prototype interaction only (FR-ATT-013).
8. An external delivery result is never equivalent to human acknowledgment, and a vendor acknowledgment is never fabricated (FR-VEN-003, NFR-REL-009). If external delivery fails, the committed operation stays saved, the in-app alert stays accessible and the failure is recorded; the retry and escalation policy is OPEN.
9. Guardian authority comes from an SRM-verified contact record or an institutionally authorized correction. A student cannot replace guardian contact information and immediately create a new approver. Control of a phone number or a successful live video is not proof of guardian identity. The guardian-first, warden-second sequence is unchanged.

## C2 — Container view

> **Diagram reviewed and confirmed by the owner on 16 December 2026.** The container choices are decided by the owner: [ADR-003](../adr/ADR-003-approved-platform-backend-security.md) (platform, backend, security), [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md) and [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md) (16 December 2026). None of this is SRM approval; hosting, the college server and SRM SSO still need SRM or the college to confirm.

### Owner-approved C2 choices (ADR-003)

| Area | Approved |
|---|---|
| Client | One native SwiftUI iOS application with role-aware navigation for all nine roles (11 in October), including Guardian. A future Android client in Kotlin with Jetpack Compose. Android and iOS share backend API contracts, not UI code |
| Backend | Spring Boot (Java) modular monolith; PostgreSQL for structured persistent data; private object storage for guardian videos and sensitive attachments; no premature microservices, Kafka, Kubernetes or Redis dependency |
| Security | Spring Security; signed JWT access tokens with RS256 and a 15-minute lifetime; rotating opaque refresh tokens; RBAC plus resource and scope authorization |

**Decided on 16 December 2026 ([ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md), [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)):** a 7-day refresh token for now; the backend and database on a college or own server (SRM or the college still has to confirm it); MealLoop-managed accounts for the pilot with SRM SSO later; Apple push and Firebase; polling now and server-sent events later; attachments on the college or own server. **Still to settle (details, not open decisions):** the session device policy and instant revocation; password hashing configuration; multi-factor authentication; password recovery; login rate limiting; iOS Keychain strategy; outbox details; backup policy; SRM SSO protocol when SRM confirms it ([ADR-004](../adr/ADR-004-authentication-session-and-delivery-options.md), [`OPEN_DECISIONS.md`](../OPEN_DECISIONS.md)).

**Shape:** one Spring Boot backend deployable with clear internal modules and one PostgreSQL database (approved, ADR-003). This fits the four-person team and one-mess pilot better than mandatory microservices. The internal modules, hosting and providers remain proposals until reviewed.

### Container diagram

```mermaid
flowchart TB
  subgraph Clients["MealLoop client"]
    ios["One iOS app\nSwiftUI, nine roles\nGuardian is a screen of this app"]
    clip["Guardian App Clip\nPLANNED: real registration (owner, 16 Dec); setup open"]
    scan["Scanner offline storage\nPending entries on the device, never shown as recorded\nDecided 16 Dec 2026"]
  end
  subgraph Server["MealLoop server boundary — proposed"]
    api["Backend application\nSpring Boot modular monolith\nHTTPS API, business rules, authorization, audit, outbox"]
    db[("PostgreSQL\nAuthoritative business state\nOutbox + audit")]
    evidence[("Private attachment storage\nGuardian video kept 30 days, other sensitive files\nCollege or own server\n(decided 16 Dec 2026); host and access rules to settle")]
    worker["Outbox dispatcher\nLogical background worker\nMay run in same backend deployable"]
  end
  idp["SRM identity service\nPotential external dependency"]
  push["External push / messaging\nApple push and Firebase\n(decided 16 Dec 2026)"]
  ai["Optional intelligence computation\nNot on critical write paths"]
  ios -->|"Authenticated HTTPS; polling every few seconds now, server-sent events later"| api
  clip -. "planned" .-> api
  scan -. "sent when online; deleted after server confirms" .-> ios
  api <-->|"Transactional writes/reads"| db
  api <-->|"Authorized upload initiation / attachment access"| evidence
  api -. "Identity validation if integrated" .-> idp
  worker -->|"Read pending events / record outcomes"| db
  worker -->|"Delivery attempts"| push
  api -. "Nonblocking advisory input/output only" .-> ai
```

**Redrawn 16 December 2026.** The diagram now shows one native iOS application for all nine roles, with Guardian as a screen of it (ADR-003, A1), instead of a separate Guardian mobile-web client. This resolves the drawing side of C-34; the guardian authentication question (P78) stays open. Three pieces are placed, as task T01 of [`../PLAN.md`](../PLAN.md) asks: the Guardian App Clip (Prasad's remark 1; real registration planned by the owner on 16 December, setup open), the scanner's offline storage (decided on 16 December: Pending entries on the device, never shown as recorded; the rule text in other files is still to be updated, see [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md)) and private attachment storage (guardian video is checked on the phone and the uploaded video is kept 30 days, December pack G6). The diagram is still not owner-reviewed. The **first backend slice** (Student answer saved by the server, Admin count read from it) uses only the iOS app, the backend and PostgreSQL; nothing else on the diagram is built or needed for it.

### Container responsibilities and boundaries

| Container | Responsibility | Important restrictions | Decision status |
|---|---|---|---|
| **SwiftUI iOS application** | Role-specific interfaces for all nine roles (Guardian included), accessibility, request and state presentation, demo/API switch | Never commit attendance locally; no protected decision based on device clock; no demo data in release | Client foundation exists; backend integration unimplemented |
| **Guardian App Clip** | A light entry for a guardian who has not installed the app: Accept or Reject, then the video check | Real registration planned (owner, 16 Dec 2026). Needs Apple setup, a domain and review. Verification evidence is not proof of identity; cannot bypass the warden | Planned, setup open (Prasad's remark 1) |
| **Scanner offline storage** | Would hold scans made without a connection | Offline dynamic-QR scans and last-4 fallback entries are kept on the device as Pending, never shown as recorded. The app sends them automatically when online (and a Send now button), the server confirms each, then the device deletes it (option B, decided 16 Dec 2026). The phone holds the shared meal secrets for 2 days in the Keychain | Decided; the rule text in `CLAUDE.md`, PRD and NFR is still to be updated |
| **Backend application** | Identity and scoped authorization, state machines, transactional commands, reporting/query APIs, audit, event recording | No shared four-digit staff password as sole production identity; no synchronous AI dependency in core transactions | Proposed Spring Boot monolith |
| **PostgreSQL** | Canonical records, uniqueness and integrity constraints, audit metadata, outbox | Incomplete data never coerced to zero; approved/forecast/sent/actual/final quantities do not alias | Proposed |
| **Private attachment storage** | Guardian video (kept 30 days) and approved attachments | Backend-authorized access only, encryption, retention/deletion policies; location and provider need approval | Proposed; not selected |
| **Outbox dispatcher** | Delivery attempts, retry/backoff, failure tracking, routing/escalation | At-least-once attempts; consumer deduplication; a failed push never deletes the originating event | Logical component; deployment location TBD |
| **Optional intelligence** | Forecast comparisons, optional advisory classification and analysis | Core transactions do not depend on it; no autonomous approval or eligibility determinations | Optional / may remain absent |

**Not asserted:** iOS support for every administrative workflow, hosting provider, autoscaling, broker, Redis, WebSockets, SMS vendor, storage region, hardware scanner integration, or completed integrations.

### Important system sequences (proposed, technology-independent)

**Verified meal entry:**
1. A staff member submits a scan/identifier through the iOS client.
2. Backend authenticates the staff member and validates permission **and assigned mess**.
3. Backend checks the meal's current authoritative state, QR/identity proof and duplicate-entry invariant.
4. One database transaction saves the accepted record and any required auditable event; the unique key prevents concurrent double-counting.
5. Only the successful committed response can display **Recorded**. A timeout may require an idempotent status check before retry; it is never assumed failed or successful.
6. Staff read models and notifications update subsequently. Stale interfaces cannot override server state.

**Admin headcount and kitchen handoff (changed 9 December 2026; the vendor is not part of it):**
1. The Admin reviews the forecast; the live forecast and the cutoff forecast are preserved.
2. The Admin approves or adjusts a separately recorded headcount with an audit reason. It is never approved automatically.
3. MealLoop sends **that approved headcount** to Kitchen Staff only (Tell students is a toggle; the Kitchen is always told). The vendor does not receive it and there is no direct vendor API.
4. Kitchen Staff see the headcount and any later change as an update.
5. MealLoop stores the sending and the history with actor and time. Sending is never shown as seen: Admin Today says the kitchen has not seen it until that is recorded.
6. Actual and final entry counts remain independent.

**Guardian outing:**
1. Student request → verified guardian access → Accept or Reject.
2. Only Accept starts the 4–10-second video/verification flow, with supported fallback review.
3. Guardian response and its evidence are stored with scoped access and audit.
4. The assigned authorized Warden makes the final approval decision; no timeout auto-approves.
5. Signed time-limited pass → authoritative Gate exit and return verification. Exact token/security design is deferred.

**SOS and notifications:**
1. Persist SOS case and delivery intent in authoritative records.
2. Make it visible through server queries to assigned staff; attempt notification separately.
3. Distinguish event persistence, UI visibility, provider delivery attempt, human acknowledgment and escalation.
4. Failed notification delivery must not erase the SOS; the failure is recorded and the in-app alert stays accessible. A delivery result is never human acknowledgment. Retry and escalation policy, SOS escalation targets and provider choices are OPEN. Urgent real-world danger must retain institutionally approved emergency channels independent of the app.

### Questions for the C2 review raised by the C1 decisions

These are questions only. Nothing here is a design, and none is approved.

- Is identity an internal module, and how does it federate with SRM SSO if SSO access is confirmed, and how are MealLoop-managed accounts handled in the meantime?
- How is vendor-scoped authorization enforced for one assigned mess, with no access to student-level data?
- Where is the headcount publication and acknowledgment record owned, and how are updates and re-acknowledgments represented?
- How is the email and notification provider integrated (account invitations, password resets, push), and how are delivery failures recorded?
- How is account administration audited (provisioning, role and scope changes, deactivation, reset initiation)?
- How does the guardian screen (and the App Clip, if adopted) authenticate a guardian, given that phone control and live video are not proof of identity?

## C3 — Component view (decided and reviewed 16 December 2026)

> **Module choices decided on 16 December 2026 ([ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)); the drawing was reviewed and confirmed by the owner.** These are **internal** modules of the one Spring Boot deployable, not C2 containers. The module list follows [`../backend/BACKEND_PROPOSAL.md`](../backend/BACKEND_PROPOSAL.md).

### Meal start and close: one owner (decided 16 December 2026)

Kitchen Staff start and close the meal (Supervisor removed, ADR-006), and only the Admin can reopen it. In the backend:

- **`dining-core` owns the meal lifecycle state machine** (scheduled, started, closed, reopened) next to the meal itself: the state, who or what changed it (Kitchen Staff, the Admin or the timer), and when. The timer starts the meal at its set time and closes it 30 minutes after the meal ends (ADR-008, replacing the 1 h 30 of SV1). Kitchen Staff commands, the Admin reopen and the timer all go through the same state machine.
- **`mess-ops` reads the meal state** through the `dining-core` interface for shortages, waste and SOS. It never writes it.
- `dining-core` publishes `MealStarted` and `MealClosed`, as in the earlier backend proposal.

This answers task T20 ([ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)).

### Component diagram

```mermaid
flowchart TB
  ios["iOS app\nnine roles"]
  subgraph backend["Spring Boot modular monolith — proposed"]
    idm["Identity and Access\nprincipals, roles, scopes, mess and block policy"]
    dining["dining-core\nMEAL LIFECYCLE STATE MACHINE (start, close, reopen, timer),\nmeals, menus, intentions, headcounts, entries, special passes"]
    ops["mess-ops\nshortages, waste, SOS, staff passwords"]
    com["engagement (working name)\nfeedback, community, rewards:\nreports, polls, news, comments, credits"]
    out["outings\nrequest state machine, guardian evidence refs,\nwarden decision, gate exit and return"]
    notif["notifications\noutbox, delivery attempts, push tokens"]
    intel["intelligence (later, optional)\nadvisory only"]
  end
  db[("PostgreSQL\none schema area per module")]
  files[("Private attachment storage")]
  ios -->|"HTTPS"| idm
  ios --> dining
  ios --> ops
  ios --> com
  ios --> out
  ops -->|"reads meal state (interface)"| dining
  ops -->|"ShortageReported, SOSRaised"| notif
  dining -->|"MealStarted, MealClosed, EntryRecorded, HeadcountSent"| notif
  out -->|"GateExit, GateReturn"| notif
  dining -->|"reads confirmed exits only (interface)"| out
  out --> files
  dining --> db
  ops --> db
  com --> db
  out --> db
  idm --> db
  notif --> db
  intel -. "reads exported verified data" .-> db
```

Rules the diagram stands for: no module writes another module's tables or imports its internals; a module reads another only through its public interface or events; events go through the outbox in the same transaction as the change.

### Components and what each owns

| Component | Owns | Reads from | Status |
|---|---|---|---|
| Identity and Access | principals, sessions, role and scope assignment, mess and block policy | none | Proposed |
| `dining-core` | **meal lifecycle state machine**, meals, menus, intentions and cutoff, forecast and headcount versions, entries, special passes | `outings` (confirmed exits) | Decided 16 Dec 2026 (ADR-008) |
| `mess-ops` | shortages, waste reports, SOS cases, staff role passwords | `dining-core` (meal state, meal and menu, through its interface) | Proposed |
| `engagement` (working name): Feedback, Community, Rewards | reports, publication, moderation, News, Polls, comments, credits | `dining-core` (meal context, through its interface) | Decided 16 Dec 2026 as its own module; name to settle |
| `outings` | outing requests and state machine, guardian evidence references, warden decisions, gate events | Identity (guardian and warden scope) | Proposed |
| `notifications` | outbox, delivery attempts, push tokens | outbox only | Proposed |
| `intelligence` | nothing in the core database | exported verified data | Later, optional |

### Design work still to complete

- Component diagrams for the **Dining/Entry** and **Outings/Evidence** slices in more detail (SOS and Community as needed).
- Command and query ownership, cross-module contracts and outbox event definitions.
- Duplicate handling and races: a scan arriving as the meal closes, two scanners, gate replay. A scan after the meal has closed is accepted as a late entry and marked late (ADR-008).
- Manual entry and reconciliation provenance, and coverage calculations.
- Scoped access at both the endpoint and the object or file layer.
- Contention and response targets against NFR-REL-004 and NFR-PER-001/002.

## C4 — Code level (decisions made 16 December 2026, selective)

> **Rules decided on 16 December 2026 ([ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md), [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md)); the drawings were reviewed and confirmed by the owner.** C4 is drawn only for the four areas below, where the rules are strict enough that the shape matters. No class names are fixed and no code exists. It uses only rules already in the PRD, the NFR and the December pack; anything still to settle is marked as a detail.

### 1. Record a meal entry (`dining-core`)

An entry QR proves entry, not that food was served.

```mermaid
flowchart LR
  req["POST entry\nstaff, meal, student code, idempotency key"] --> auth["Check staff identity, permission and assigned mess"]
  auth --> state["Read meal state (dining-core)"]
  state --> proof["Check QR or identity proof"]
  proof --> tx{"One database transaction"}
  tx -->|"new"| save["Save entry and audit event\nunique key (meal, student)"]
  tx -->|"already entered"| dup["Return the existing entry, not a second count"]
  save --> out["Write EntryRecorded to the outbox"]
  out --> ok["Respond Recorded"]
```

- Only a committed response can show **Recorded**. A timeout needs an idempotent status check before any retry and is never assumed to have failed or succeeded.
- Two scanners and a replay cannot count twice: the unique key decides, not the client.
- **Offline (decided 16 Dec 2026):** a scan or last-4 entry made with no connection is saved on the device as Pending and never shown as recorded. The app sends it when online; the same unique key and idempotency key apply, and the device deletes its copy only after the server confirms. **To settle by testing:** which time counts, the clock margin, no-match or several-match last-4 entries (Admin review list), and the secret on a staff phone (accepted pilot risk, signing keys later). See [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md).
- **Decided 16 Dec 2026:** a scan that reaches the server after the meal has closed is accepted as a late entry, marked late, and the Admin sees it (ADR-008).

### 2. Meal lifecycle state machine (`dining-core`, decided 16 December 2026)

```mermaid
stateDiagram-v2
  [*] --> Scheduled
  Scheduled --> Started: Kitchen Staff start now, or the timer at the set time
  Started --> Closed: Kitchen Staff close, or the timer 30 minutes after the meal ends
  Closed --> Started: Admin reopen
```

- Every change records who or what made it (a Kitchen Staff member, the Admin or the timer) and when. The clock that decides the timer is the server's, never the device's.
- Only the Admin can reopen a closed meal (ADR-008). The Reopen link on Kitchen Home in the December pack is removed; the pack frames are not yet redrawn.

### 3. Outing approval and gate pass

Fixed order from the product rules: student request, guardian decision, warden decision, signed pass, gate exit, gate return. No timeout approves anything.

```mermaid
stateDiagram-v2
  [*] --> Requested
  Requested --> GuardianAccepted: guardian Accept
  Requested --> Rejected: guardian Reject
  GuardianAccepted --> WardenApproved: warden decision
  GuardianAccepted --> Rejected: warden decision
  WardenApproved --> PassSigned: signed pass issued
  PassSigned --> Exited: gate exit, server records it
  PassSigned --> Expired: window ends with no exit
  PassSigned --> Rejected: warden cancels, server refuses the exit
  Exited --> Returned: gate return in the window
  Exited --> ReturnedLate: gate return after the window, warden and guardian told
```

- The guardian video check starts only after Accept; the warden is always the second approver.
- **Decided 16 Dec 2026 (ADR-008):** the pass is a server-signed pass; the Gate app checks the signature and the window, and the server records exit and return. An unused pass expires, nothing is recorded as an exit, the student and warden are told, and the student requests again. A late return is recorded with a late flag and the warden and guardian are notified; nothing is approved automatically. The server signs the pass payload with a private key (working choice Ed25519); the Gate holds only the public key. The Gate has no offline exit or return: the server records them only when it confirms, so a cancelled pass is refused; without a connection staff use the manual continuity route and the warden is told.

### 4. Authorization and evidence access

- One policy interface decides every command: who is acting, in which role and scope (mess, block), on which resource. Modules call it; none re-implement it.
- Evidence (guardian video and other sensitive files) is reached only through a backend-authorized request, never a direct storage link.
- **Storage:** private attachments are kept on a college or own server (decided 16 Dec 2026). Every attachment, including the guardian video, is deleted 30 days after it is stored (ADR-008). **To settle:** which college server and how it is hosted.

Do not draw exhaustive class diagrams from Figma screens or lock class names before the component contracts and ADRs are reviewed.

## ADR and contract gates

Required decisions **before freezing** architecture/data schema/API contracts:

| Gate | Needed outcome | Source |
|---|---|---|
| Backend deployment shape and module boundaries | A Spring Boot modular monolith with PostgreSQL is approved ([ADR-003](../adr/ADR-003-approved-platform-backend-security.md)). Still to review: the module boundaries and an explicit owner for the meal lifecycle (T20) | [ADR-002 proposed](../adr/ADR-002-backend-shape.md) |
| Transaction integrity and event delivery | Database uniqueness, idempotency-key semantics, outbox, audit, state transitions | NFR-REL-001/002/003/009 |
| Production identity and guardian security | Real staff identity, delegated scopes, verified guardian contact, evidence access and data governance | NFR-SEC-001/002/003; PRD FR-ATT-015, FR-OUT-022 |
| Cross-device updates | Polling every few seconds for the first build, to meet the 5-second provisional refresh target (decided 16 Dec 2026); server-sent events are a later step | NFR-REL-004 |
| Storage and recovery | Video location/consent, hosting cost ceiling, availability, RTO/RPO and backup restoration | NFR-PRI-007, NFR-PER-004, NFR-SCL-004 |
| Physical pilot readiness | Connectivity survey, measured entry rate, SOS operational runbooks | NFR-REL-011, NFR-PER-007, NFR-OPS-001 |

### Existing proposed OpenAPI requires follow-up

The first-slice [OpenAPI draft](../backend/openapi.yaml) currently describes a shared four-digit role password as a staff session mechanism, a simplified headcount resource, and no vendor account, acknowledgment or account-administration operations. Those do **not** satisfy proposed production staff identity (FR-ATT-015, NFR-SEC-001) or the six distinct headcount quantities (FR-HC-002). **Do not deploy it as a production contract unchanged.** The first slice also does not cover Community, Rewards or all outing roles. Reconcile API only **after** module ownership and ADR review.

## Evidence and review checklist

- [x] C1: Owner confirms actors, external dependencies and institutional boundary (approved 24 October 2026; not SRM approval and not verification of any external integration).
- [ ] C2: Owner confirms candidate clients, backend/data boundaries, and what remains external.
- [ ] PRD and NFR corrective PRs reviewed and merged in proper stacked order.
- [ ] C3: Backend owner and module dependency contracts reviewed.
- [ ] C3: Cross-role sequences and edge cases tested against functional/NFR traceability.
- [ ] ADRs accepted before treating the proposed backend/database/storage decisions as final.
- [ ] No C4 code diagrams claimed completed without actual class/interface work.
- [ ] No hosting, data residency, security compliance or guardian evidence policy claimed approved.
