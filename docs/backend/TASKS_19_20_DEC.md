# Backend tasks for 18 to 20 December 2026

**Status:** working task list for the four of us, written 18 December 2026. Names and order are a proposal; change them before anyone starts. Read [`TEAM_BUILD_RULES.md`](TEAM_BUILD_RULES.md) first: it holds the decisions (UUID ids, `backend/` folder, Flyway, lanes, number ranges, merge flow) that every task below assumes.

## How to use this page (people and Claude)

1. Find your tasks in section 2. Do them **in the order listed**. Do not start a task whose "Depends on" is not merged.
2. Open the task's block in section 4 and read it fully before you write anything. Give **that block, the rules sheet and `CLAUDE.md`** to your Claude session. Do not describe the task from memory.
3. **Never invent.** A task block names the contract call (in [`openapi.yaml`](openapi.yaml)) and the requirement (in [`../PRD.md`](../PRD.md)) it comes from. If something you need is not in the block, the contract or the PRD, it is not decided: stop, write it in [`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md) or ask the owner, and return a safe value (`notReady`, `unavailable`, `notEntered`), never a guess and never `0` for missing data.
4. A task is done only when its **"Done when"** list is true and you have pasted the evidence (command and its real output) into the pull request. A clean build alone is not evidence.
5. Your own database scripts use your range (Veer 100 to 199, Aiyana 200 to 299, Ayush 300 to 399, Rajat 400 to 499). Never edit a merged script.

## What is known to be wrong or missing today (read before you build)

- **The contract on `main` still has the October role names** (`supervisor`, `superAdmin`, `supervisorName`) until the nine-role pull request (#38) merges. Use the nine roles: `student`, `admin`, `kitchenStaff`, `doorScanner`, `passDesk`, `vendor`, `guardian`, `warden`, `gate`. There is no Supervisor and no Food Head; Super Admin is a scope inside `admin`.
- **No contract exists yet for outings, Community, feedback, rewards, the Vendor issue view, notifications or the offline scanner pieces.** `openapi.yaml` has 34 operations covering sign-in, meals, answers, headcount, entries, shortages, waste reports and SOS only. Tasks for the rest begin with a contract task by Aiyana, and the shapes are **not** written in this page.
- **The forecast rule is not decided** (PRD FR-HC-001 says all four answer groups are inputs, but no formula or rule version exists). Until the owner decides, `liveForecast` and `cutoffForecast` return `status: notReady`.
- **The contract's `sentToVendor` and vendor acknowledgment operations are superseded** (FR-HC-006: the vendor never receives the headcount). The kitchen-receives step needs new field names, which Aiyana and Ayush agree in task A2 before Y3 is built. Do not reuse `sentToVendor`.
- **Sign-in details are open** (token format, lifetimes, renewal, device limits: [ADR-005](../adr/ADR-005-frontend-decisions-and-authentication-revision.md)). Task V2 picks the smallest working choice and records it; it does not claim these are decided.

## 1. The shape of the two days

| When | Goal |
|---|---|
| 18 Dec, tonight | V1 merged, A1 merged, Y1 and R1 started |
| 19 Dec | Tier 1: sign-in, save and read my answer, Admin counts, meal lifecycle, headcount approval, door entry |
| 20 Dec | Tier 2 as far as it got, then no new features: walkthrough, fixes, record what is real and what is sample data |

**The order of each person's list is the cut line.** Added up, the tasks are more than 14 hours each, so the ones at the bottom of a list drop first. A task that is not finished is labelled sample data in the app and in the review; it is never described as working.

## 2. The tasks, one by one

Hours are my estimates, not measurements. "T1/T2/T3/T4" are the tiers from the planning discussion: T1 core dining path, T2 admin and kitchen operations, T3 outings and Community, T4 offline and external services.

### Veer (scripts 100 to 199): Foundation, sign-in, access

| ID | Task | Tier | Depends on | Hours | Planned |
|---|---|---|---|---|---|
| V1 | `CurrentUser` and `AccessChecker` interfaces, merged first | T1 | none | 0.75 | 18 Dec |
| V2 | Sign-in with opaque tokens (`POST /sessions`) | T1 | V1 | 3 | 19 Dec |
| V3 | Error format and idempotency keys | T1 | V1 | 2 | 19 Dec |
| V4 | Shared server reachable from the iPhone | T1 | V2 | 2 | 19 Dec |
| V5 | Outings: request to gate return | T3 | A5, V2 | 6 | 20 Dec |
| V6 | Notifications outbox | T2 | V3 | 2 | 20 Dec |

### Aiyana (scripts 200 to 299): Contract, meals, sample data

| ID | Task | Tier | Depends on | Hours | Planned |
|---|---|---|---|---|---|
| A1 | Tables for mess, meal and answer, plus sample data and reset | T1 | none | 2 | 18 Dec |
| A2 | Contract additions for Tier 1 | T1 | none | 2 | 19 Dec, first |
| A3 | Read the meals, the menu and my saved answer | T1 | A1, V1 | 2.5 | 19 Dec |
| A4 | Meal lifecycle: start, close, reopen, state | T1 | A1, V1 | 4 | 19 to 20 Dec |
| A5 | Contract additions for Tier 2 and 3 | T2 | A2 | 2 | 20 Dec |
| A6 | Offline scanner pieces | T4 | A2, A4, Y4 | 4 | 20 Dec, if time |

### Ayush (scripts 300 to 399): Answers, headcount, door entry, kitchen operations

| ID | Task | Tier | Depends on | Hours | Planned |
|---|---|---|---|---|---|
| Y1 | Save my answer (`PUT /meals/{mealId}/intentions/me`) | T1 | A1, V1 | 1.5 | 18 to 19 Dec |
| Y2 | Admin counts (`GET /meals/{mealId}/intentions/counts`) | T1 | A1, Y1 | 1.5 | 19 Dec |
| Y3 | Headcount: Admin approves, Kitchen receives | T1 | A2, Y2 | 3 | 19 Dec |
| Y4 | Door entry: check credential, record entry, counts | T1 | A2, A4 | 4 | 19 to 20 Dec |
| Y5 | Shortages | T2 | A5, Y4 | 2 | 20 Dec |
| Y6 | Waste report | T2 | A5, A4 | 3 | 20 Dec |
| Y7 | SOS | T2 | A5 | 2 | 20 Dec |

### Rajat (scripts 400 to 499): App connection, tests, Community and Vendor

| ID | Task | Tier | Depends on | Hours | Planned |
|---|---|---|---|---|---|
| R1 | Mock responses that follow the contract, until the server calls exist | T1 | none | 1 | 18 Dec |
| R2 | Connect Student "I'm in" and the Admin count to the server | T1 | V4, A3, Y1, Y2 | 3 | 19 Dec |
| R3 | Integration test of the first slice | T1 | Y1, Y2, A3 | 2 | 19 Dec |
| R4 | Connect headcount, meal state and door entry screens | T1 | Y3, Y4, A4 | 4 | 19 to 20 Dec |
| R5 | Connect shortages, waste and SOS screens | T2 | Y5, Y6, Y7 | 3 | 20 Dec |
| R6 | Community, feedback, rewards and Vendor issues backend | T3 | A5 | 4 | 20 Dec, if time |
| R7 | Full walkthrough, recorded | all | everything merged | 2 | 20 Dec, last |

## 3. Checkpoints (all four)

| When | What must be green, with evidence in a PR |
|---|---|
| 18 Dec, tonight | V1 and A1 merged; the server starts and shows the sample rows |
| 19 Dec, noon | V2, A3, Y1, Y2 merged: sign in, read my answer, save it, Admin count goes 0 to 1 |
| 19 Dec, night | A2 merged, Y3 and A4 merged, Y4 started, R2 and R3 passing |
| 20 Dec, noon | Y4, Y5, Y6, Y7 as far as they got; R4 and R5 connected for what merged |
| 20 Dec, evening | No new features. R7 walkthrough, fixes, and a written list: real on the server, sample data, not started |

If a task is not green at its checkpoint, it stops getting new work and the owner moves to the next task on their list.

## 4. Each task, end to end

Every block has the same parts: **Goal**, **Source** (what it comes from, so nobody invents), **Steps**, **Rules**, **Check**, **Done when** and **Do not**. Where a command needs a token, use the test sign-in from V2 once it exists; before that, use the automated test with a simulated user.

### V1 · `CurrentUser` and `AccessChecker`

- **Goal:** one small shared description of "who is calling" and "may they see this mess", so nobody waits for sign-in.
- **Source:** [`TEAM_BUILD_RULES.md`](TEAM_BUILD_RULES.md) rule 4 (the student is the signed-in student) and the "Foundation" lane.
- **Steps:**
  1. In `backend/src/main/java`, add a `CurrentUser` type holding: user id (UUID), role (one of the nine), and the ids of the messes the user may see.
  2. Add an `AccessChecker` interface with one question: may this user see this mess? Return yes or no; no database yet.
  3. Add a way for a test to set a simulated `CurrentUser` (Spring's security test support is already in the build).
  4. Merge to `main` immediately and tell the others in the group chat.
- **Rules:** the user id always comes from the credential, never from a request body.
- **Check:** `./mvnw verify` in `backend/` passes; a test shows a simulated Admin of mess A gets "no" for mess B.
- **Done when:** merged to `main`; the test passes; Aiyana, Ayush and Rajat have confirmed they can import it.
- **Do not:** add sign-in, tokens or tables in this task.

### V2 · Sign-in (`POST /sessions`)

- **Goal:** a user signs in with email and password and gets an opaque token; every other call is identified by it.
- **Source:** operation `createSession` with `SignInRequest` and `Session`; [ADR-005](../adr/ADR-005-frontend-decisions-and-authentication-revision.md).
- **Steps:**
  1. Write a database script in your range for the accounts table (id, display name, email, role) and a sessions table (token hash, user, expiry, revoked).
  2. Hash passwords with a standard Spring password encoder. No password is stored in clear text.
  3. On sign-in, create a random token, store **only its hash** with the user and expiry, and return the token once as `Session.token`.
  4. Add a request filter that turns `Authorization: Bearer <token>` into a `CurrentUser` (V1) by looking up the hash; an unknown, expired or revoked token gives `401`.
  5. A wrong email or password gives one `401` with code `invalid_credentials`, never saying which was wrong.
  6. Seed the sample Admin and two sample students (A1's fixed ids) with **test passwords created by you**, kept in the seed script that is labelled sample data. Do not post them in chat or logs.
- **Rules:** never write JWT code; never log tokens or passwords; the shared four-digit staff password is never real authentication ([`../../CLAUDE.md`](../../CLAUDE.md)). Token format, lifetime, renewal and device limits are open: choose the smallest working value, write it in the PR, and add it to `OPEN_DECISIONS.md` as "working value".
- **Check:** (a) `curl -X POST localhost:8080/sessions -H "Content-Type: application/json" -d '{"email":"…","password":"…"}'` returns `201` with a token; (b) the same with a wrong password returns `401`; (c) `curl -i -H "Authorization: Bearer <token>" localhost:8080/meals/<id>/intentions/me` no longer returns `401` once Y1 or A3 exists; (d) in `psql`, `select * from <sessions table>` shows a hash, not the token.
- **Done when:** a, b and d pass and are pasted in the PR; an automated test covers a and b.
- **Do not:** build the legacy `POST /staff/sessions`.

### V3 · Error format and idempotency keys

- **Goal:** every error looks the same, and a retried write does not apply twice.
- **Source:** `Problem` (RFC 9457 with a stable `code`) and the `Idempotency-Key` header, both in `openapi.yaml`; FR-ATT-002 criterion 3 and FR-ATT-005 criterion 2.
- **Steps:**
  1. One global error handler returning `application/problem+json` with `type`, `title`, `status`, `code` and, for bad input, `errors` (`field`, `message`).
  2. Map: bad input to `400` `validation_failed`, no or bad token to `401`, wrong role or mess to `403`, a business refusal to `409` with the code the contract names.
  3. An idempotency store (script in your range): for a write that needs a key, store key, user, request fingerprint and the first response; a repeat with the same key returns the stored response and changes nothing.
  4. Document in two sentences how a feature owner marks an endpoint as needing a key.
- **Rules:** the key is required only where the contract says so (entries, shortages).
- **Check:** a test sends the same keyed write twice and sees one stored row and the same response both times.
- **Done when:** merged; the test passes; Ayush confirms he can use it in Y4.
- **Do not:** add the key to the answer save; the contract does not ask for it there.

### V4 · Shared server the iPhone can reach

- **Goal:** the iPhone, the simulator and everyone's laptops talk to one server and one database.
- **Source:** [`TEAM_BUILD_RULES.md`](TEAM_BUILD_RULES.md) section 1 (the college server is not confirmed, so a Mac on the same Wi-Fi is the working choice).
- **Steps:**
  1. Run PostgreSQL and the server on one Mac (the owner's). Find its address on the Wi-Fi.
  2. Make the server listen on all addresses, not only `localhost`.
  3. From the iPhone's browser, open `http://<address>:8080/actuator/health` and expect `UP`.
  4. iOS blocks plain `http` by default. Agree with Rajat whether the app gets a **development-only** exception or the server gets `https`; write the choice in the PR. A development exception must not ship in a release build.
  5. Send the address and the sample sign-in to Rajat privately, not in the repository.
- **Rules:** no secrets in the repository; the database is not exposed beyond the server.
- **Check:** the iPhone's browser shows `{"status":"UP"}`.
- **Done when:** the check passes and Rajat has signed in once from the app.
- **Do not:** claim this is the hosting decision; the college server stays open.

### V5 · Outings: request to gate return

- **Goal:** the outing sequence on the server: student request, guardian decision, warden decision, signed pass, gate exit, gate return. No timeout approves anything.
- **Source:** PRD FR-OUT-001 to FR-OUT-003 and later FR-OUT items; [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md) (pass is server-signed, no offline gate exit, expired pass means request again, late return is recorded late and the warden and guardian are told, attachments deleted after 30 days); [`../../CLAUDE.md`](../../CLAUDE.md) outing sequence.
- **Steps:**
  1. **Wait for A5** (the contract). Do not invent endpoints or fields.
  2. Tables (your range): outing request, decisions, pass, exit and return events.
  3. A request is created by a student; the guardian and warden decisions are stored with who and when. Nothing moves forward on a timer.
  4. The signed pass carries pass id, student id, window start and end, and issue time, signed with Ed25519 (a working choice recorded in ADR-008). The gate holds only the public key.
  5. Exit and return are recorded **only when the server confirms**; a cancelled or expired pass is refused.
- **Open, ask the owner first:** PRD FR-OUT-007 says the server checks the spoken phrase and code, but the December design pack says the phone checks it. Do not build the guardian video step until this is settled.
- **Check:** an automated test walks request, guardian, warden, pass, exit, return in order and shows each step refused out of order.
- **Done when:** the test passes; a pass past its window is refused; the late return is stored as late.
- **Do not:** build the video upload or the face-matching items (W1, W9 await the reviewer).

### V6 · Notifications outbox

- **Goal:** a message to send is saved in the same database transaction as the change that caused it, so it is never lost or sent for a change that rolled back.
- **Source:** [`BACKEND_PROPOSAL.md`](BACKEND_PROPOSAL.md) (outbox in the same transaction).
- **Steps:**
  1. A table (your range) for pending messages: id, recipient, kind, payload, created time, sent time.
  2. A small service other modules call to add a message inside their own transaction.
  3. A reader that lists unsent messages; actual delivery is out of scope.
- **Rules:** delivery to phones needs Apple and Firebase setup, which is outside this list.
- **Check:** a test shows a rolled-back change leaves no message.
- **Done when:** the test passes and Ayush can add a message from Y3.
- **Do not:** send anything to a real device.

### A1 · Tables and sample data

- **Goal:** the tables for the first slice and the fixed sample rows, with a reset.
- **Source:** [`TEAM_BUILD_RULES.md`](TEAM_BUILD_RULES.md) sections 2 and 3; `Meal`, `MealIntention`, `MealSlot`, `MealState` in `openapi.yaml`; PLAN.md T05. (The table design is in `FIRST_SLICE_DATA.md`, which arrives with pull request #38; until then use this block.)
- **Steps:**
  1. Scripts in your range for `mess`, `meal` and `intention`. `intention` has primary key (meal id, student id), answer one of `in`, `skip`, `notSure`, and a server-set answered time in UTC.
  2. `meal` holds slot, start and end times, state (`notStarted`, `inService`, `closed`), `startedAt`, `closedAt`.
  3. A separate, labelled sample-data script with the fixed ids from the rules sheet: one mess, one lunch whose start is far enough ahead that the cutoff (2 hours before) has not passed, two students and one Admin (accounts come from V2).
  4. A reset script that deletes only the sample answers.
- **Rules:** times in UTC; missing is never 0.
- **Check:** `psql -d mealloop -c "select count(*) from intention"` is 0 after reset; the mess and lunch rows exist.
- **Done when:** merged; the server starts clean on an empty database and on one with the sample data.
- **Do not:** load the iOS demo data.

### A2 · Contract additions for Tier 1

- **Goal:** every Tier 1 call exists in `openapi.yaml` before anyone builds it.
- **Source:** the operations that already exist (`approveHeadcount`, `getHeadcount`, `startMeal`, `closeMeal`, `reopenMeal`, `getMealState`, `resolveEntryCredential`, `recordEntry`, `getEntryCount`, `listEnteredWithoutAnswer`, `getEntryCode`) and FR-HC-004, FR-HC-006 to FR-HC-008.
- **Steps:**
  1. Review each of those operations against the nine roles (after #38 merges) and fix any that still name a removed role.
  2. Agree with Ayush the **new** shape for "sent to Kitchen Staff" and "Kitchen has seen it" (FR-HC-006, FR-HC-007). Write it into `Headcount`; do not reuse `sentToVendor`. Mark vendor `publication` and `acknowledgment` as removed, not just superseded.
  3. Keep the contract version number and its header note up to date.
- **Rules:** one owner for this file; others send requests. Do not invent a field the PRD does not support.
- **Check:** the YAML parses and every `$ref` resolves (a small script).
- **Done when:** merged by the noon checkpoint; Ayush and Rajat have read the Headcount change.
- **Do not:** add dish quantities (FR-HC-006 criterion 3).

### A3 · Read meals, menu and my saved answer

- **Goal:** the app can show today's lunch and the student's saved answer.
- **Source:** operations `listMeals`, `getCurrentMeal`, `getMenu`, `getMyIntention`; PLAN.md T08.
- **Steps:**
  1. `GET /messes/{messId}/meals`, `/meals/current` and `/meals/{mealId}/menu` return what the contract's `Meal`, `Dish` and state describe. Check the user may see that mess with `AccessChecker`.
  2. `GET /meals/{mealId}/intentions/me`: `response: answered` with the answer and time, or `response: noResponse`. The signed-in user is the student.
  3. The cutoff is shown as `intentionCutoff` = start minus 2 hours.
- **Rules:** `noResponse` is never a Skip.
- **Check:** with the sample lunch, a student with no row gets `noResponse`; after Y1 saves, the same call returns the answer.
- **Done when:** both checks pass and are pasted; a request for another mess's meal returns `403`.
- **Do not:** compute a forecast.

### A4 · Meal lifecycle

- **Goal:** a meal starts by itself, closes by itself 30 minutes after it ends, can be started early or closed by Kitchen Staff, and only the Admin can reopen it.
- **Source:** FR-SUP-001, FR-SUP-002; [ADR-008](../adr/ADR-008-c2-to-c4-architecture-decisions.md); operations `getMealState`, `startMeal`, `closeMeal`, `reopenMeal`.
- **Steps:**
  1. A state machine in `dining-core`: `notStarted` to `inService` to `closed`, and `closed` back to `inService` only by an Admin reopen.
  2. A scheduled job that starts a meal at its start time and closes it 30 minutes after its end time, using the server clock.
  3. `POST /meals/{mealId}/start` and `/close`: only `kitchenStaff` of that mess. Any other role gets `403`.
  4. `POST /meals/{mealId}/reopen`: only `admin` of that mess; store who, when and why.
  5. Every change records who or what caused it (a person, or the timer).
  6. Closing does not resolve shortages or complete a waste report.
- **Rules:** a repeat of the same transition changes nothing.
- **Check:** automated tests with an injected clock: start at the time; close 30 minutes after the end; Kitchen Staff close early; a Door Scanner start is refused; reopen by Kitchen Staff is refused and by Admin works and is stored.
- **Done when:** the tests pass and the sample lunch moves through the states in `psql`.
- **Do not:** add a Reopen action for any role but Admin.

### A5 · Contract additions for Tier 2 and 3

- **Goal:** the calls for outings, Community, feedback, rewards, the Vendor issue view and notifications exist before V5, V6 and R6 build them.
- **Source:** PRD FR-OUT-*, FR-FB-*, FR-RWD-*, FR-VEN-002 to FR-VEN-005.
- **Steps:**
  1. For each area, read the PRD requirements and write only what they state. Anything unstated goes to `OPEN_DECISIONS.md`.
  2. Update the version and header note.
- **Rules:** the Vendor sees only the issues the Admin sends and never the headcount or student data (FR-VEN-005).
- **Check:** the YAML parses and every `$ref` resolves.
- **Done when:** merged by 20 Dec morning; V5 and R6 owners have read their parts.
- **Do not:** guess shapes this page does not give.

### A6 · Offline scanner pieces (only if time)

- **Goal:** the meal secret download, Pending entries confirmation and the Admin review list.
- **Source:** [ADR-007](../adr/ADR-007-offline-entry-and-c2-platform-choices.md); `EntryRequest.scannedAt` and `source`.
- **Steps:** contract first; then the per-meal secret (held for 2 days), a batch that confirms each Pending entry once, and a list of last-four entries that matched no one or several.
- **Rules:** an offline entry is Pending and "not yet confirmed" until the server confirms it; one entry per student per meal.
- **Check:** a test confirms a batch twice and sees one entry per student.
- **Done when:** the test passes. **Do not** build the App Clip, push delivery or SRM sign-in.

### Y1 · Save my answer

- **Goal:** the student's answer is saved or changed by the server.
- **Source:** operation `setMyIntention`; PLAN.md T07; FR-MEAL-002.
- **Steps:**
  1. `PUT /meals/{mealId}/intentions/me` with body `{"intention": "in" | "skip" | "notSure"}`.
  2. Take the student from `CurrentUser`; refuse any role but `student`.
  3. If the server clock is at or after the cutoff (start minus 2 hours), return `409` with code `cutoff_passed` and write nothing.
  4. Otherwise insert or update the one row for (meal, student), set the answered time on the server, and return the saved answer **only after** the write succeeded.
  5. An unknown answer value is `400` `validation_failed`.
- **Rules:** one current answer per student per meal; a repeat counts once; the optional `reason` is accepted but not stored.
- **Check:** (a) first save returns `200` and one row exists; (b) the same save again leaves one row; (c) changing to `skip` updates the same row; (d) a save for a lunch past its cutoff returns `409 cutoff_passed` and the row is unchanged; (e) a body with `"intention":"maybe"` returns `400`.
- **Done when:** a to e pass, with an automated test for each, and the output is pasted.
- **Do not:** read the student id from the body.

### Y2 · Admin counts

- **Goal:** the Admin sees how many students gave each answer.
- **Source:** operation `getAnswerCounts` with `AnswerCounts` (`in`, `skip`, `notSure`, `noResponse`); PLAN.md T09.
- **Steps:**
  1. `GET /meals/{mealId}/intentions/counts`, role `admin` only.
  2. Check with `AccessChecker` that the Admin may see the meal's mess; otherwise `403`.
  3. Count answers by value. `noResponse` = students of that mess minus students with a row. (Whether anyone is excluded, for example a student on an approved outing, is not decided; assume nobody.)
- **Rules:** missing is never 0; counts only, no forecast.
- **Check:** with the sample data: before any answer `in 0, skip 0, notSure 0, noResponse 2`; after one student saves `in`: `1, 0, 0, 1`; after the repeat: still `1, 0, 0, 1`; an Admin of another mess gets `403`.
- **Done when:** all four results pasted and covered by tests.
- **Do not:** compute `liveForecast` here.

### Y3 · Headcount: Admin approves, Kitchen receives

- **Goal:** the Admin approves or adjusts the headcount with a reason; Kitchen Staff receive it; the vendor never does.
- **Source:** FR-HC-002, FR-HC-004, FR-HC-006, FR-HC-007, FR-HC-008; operations `getHeadcount`, `approveHeadcount`; the new shape agreed in A2.
- **Steps:**
  1. `PUT /meals/{mealId}/headcount/approval`, role `admin` only. The count must be 0 or more. A count that differs from the forecast or an earlier approval needs a non-empty reason; otherwise refuse. Refuse once it is sent (`invalid_state`).
  2. Keep every approval and adjustment in an unchangeable history: from, to, reason, who, when.
  3. "Send to Kitchen" (the shape from A2) is a separate step from approval. Never send automatically (FR-HC-005).
  4. `GET /meals/{mealId}/headcount`: `admin` and `kitchenStaff`. `liveForecast` and `cutoffForecast` return `status: notReady` until the forecast rule is decided. `actualEntries` and `finalEntries` come from Y4 and are absent, never 0, until they exist.
  5. Record when Kitchen Staff open it, so the Admin sees "not sent", "sent, not yet seen" or "seen", and never "seen" without a record. Use V6's outbox for the message.
- **Rules:** the six headcount values stay separate, and no field is filled from another. No dish quantities anywhere. The vendor role gets `403` on these calls.
- **Check:** approval without a reason when it differs is refused; history shows before and after; a vendor-role call returns `403`; sending does not mark it seen.
- **Done when:** tests for each check pass.
- **Do not:** invent a forecast formula.

### Y4 · Door entry

- **Goal:** the door staff check a QR or last four digits, record one entry per student per meal, and see live and final counts.
- **Source:** FR-ATT-001 to FR-ATT-009; operations `resolveEntryCredential`, `getEntryCode`, `recordEntry`, `getEntryCount`, `listEnteredWithoutAnswer`; V3's idempotency.
- **Steps:**
  1. `POST /meals/{mealId}/entry-credentials` (check only, records nothing): returns `student`, `notRecognised` or `wrongMeal` with the meal being served.
  2. `GET /students/{studentId}/entry-code`: the student's own code (payload and last four).
  3. `POST /meals/{mealId}/entries` with a required `Idempotency-Key`: only while the meal is `inService`. A student already recorded returns the first entry and the count is unchanged; the table forbids a second row for (meal, student).
  4. A scan after the meal closed is accepted as a late entry with `late: true` (ADR-008). A scan before start is refused.
  5. `GET /meals/{mealId}/entries/count`: live entries while in service, final after close. If unknown, `unavailable`, never 0.
  6. `GET /meals/{mealId}/entries/without-answer`: students who entered with no answer, listed separately from answers.
- **Rules:** an entry proves entry, not that food was served; no decline step; a typed last-four with no match records nothing.
- **Check:** one scan records one entry and the count rises by one; the same key again returns the same response; a second scan shows "already recorded" with the first time; before start is refused; a student with no answer appears in the without-answer list.
- **Done when:** tests for each check pass.
- **Do not:** build the offline Pending path (that is A6).

### Y5 · Shortages

- **Goal:** the kitchen or Pass Desk reports food running short; it goes to the Admin; the Admin marks it seen and resolved.
- **Source:** FR-KIT-003, FR-KIT-004, FR-KIT-016, FR-SUP-004; operations `reportShortage`, `listShortages`, `markShortageSeen`, `resolveShortage`.
- **Steps:**
  1. `POST /meals/{mealId}/shortages` by `kitchenStaff` or `passDesk`, with a required idempotency key; delivery to the Admin is saved in V6's outbox.
  2. `GET .../shortages`: `kitchenStaff`, `passDesk`, `admin`.
  3. `PUT /shortages/{shortageId}/seen` and `/resolution`: `admin` only. A repeat keeps the first.
  4. `delivery.status` is `seen` only after the Admin's call records it.
- **Rules:** a closed meal leaves shortages active until the Admin resolves them.
- **Check:** the kitchen sees "sent" until the Admin marks it seen; a kitchen call to resolve returns `403`.
- **Done when:** tests pass.
- **Do not:** show "seen" without a record.

### Y6 · Waste report

- **Goal:** the kitchen records leftovers per dish and one plate-waste total after the meal has ended; the Admin reads it.
- **Source:** FR-KIT-005 to FR-KIT-013, FR-SUP-005; operations `getWasteReport`, `saveWasteReport`, `getWasteReportSummary`.
- **Steps:**
  1. `PUT /meals/{mealId}/waste-report` by `kitchenStaff` only: a draft saves freely; recording is refused while any field is `notEntered` or invalid, and refused before the meal has ended.
  2. A recorded report can be edited for 6 hours after saving (`editableUntil`); keep audit timestamps and edit history.
  3. `GET` returns an empty report with every field `notEntered` if none exists. `admin` reads only; the summary has status without rows.
- **Rules:** fields are entered, none left, not made or not entered; missing is never 0.
- **Check:** recording with an empty field is refused; an edit after 6 hours is refused; Admin cannot write.
- **Done when:** tests pass.
- **Do not:** add an approval loop (FR-KIT-010).

### Y7 · SOS

- **Goal:** anyone on duty can raise an SOS; staff can claim and check it; only the Admin closes it.
- **Source:** FR-ATT-012, FR-KIT-017, FR-SUP-006; operations `raiseSOS`, `listSOSCases`, `claimSOS`, `checkSOS`, `closeSOS`.
- **Steps:** raise (any signed-in role of the mess), list, claim and check (staff roles; neither closes), close (`admin` only, a repeat keeps the first). Notify the Admin and Kitchen Staff through V6.
- **Rules:** no staff role has a close action.
- **Check:** a Kitchen Staff close returns `403`; an Admin close shows closed for every role.
- **Done when:** tests pass.
- **Do not:** close on a claim or a check.

### R1 · Mock responses

- **Goal:** the app and its tests run against responses that follow the contract until the server calls exist.
- **Steps:** use the examples and schemas in `openapi.yaml` (nine-role version) for each call you need; keep them in one clearly labelled sample-data place, never inside a view; switch each one to the real server in R2, R4, R5.
- **Check:** each screen still builds and shows its state.
- **Done when:** each screen you will connect has a labelled mock.
- **Do not:** show a mock result as server-confirmed.

### R2 · Connect Student "I'm in" and the Admin count

- **Goal:** the iPhone saves an answer on the real server and the Admin refresh shows the real count.
- **Source:** PLAN.md T10; the contract calls in A3, Y1, Y2.
- **Steps:** sign in (V2) and keep the token in the Keychain; load lunch and saved answer; on a tap show **Saving**, then **Saved** only after the server confirms, or an error with retry (a `409 cutoff_passed` shows a clear message); the Admin refresh calls the counts.
- **Check:** save on the iPhone, kill and reopen the app, the answer is still there; the Admin on a second device or the simulator shows `in 1`.
- **Done when:** both pasted with screenshots or a short recording; the app never shows Saved before the confirm.
- **Do not:** log the token.

### R3 · Integration test of the first slice

- **Goal:** one automated test that proves the slice.
- **Source:** PLAN.md T11; the expected counts in Y2.
- **Steps:** reset the sample data; sign in as a student; save `in`; read it back; sign in as the Admin; read counts (`1,0,0,1`); repeat the save; counts unchanged.
- **Check:** `./mvnw verify` runs it green on your machine.
- **Done when:** it passes and the output is pasted. Say in the PR that it ran on your machine only.
- **Do not:** reach into the database to make it pass.

### R4 · Connect headcount, meal state and door entry

- **Goal:** the Admin, Kitchen and Door Scanner screens use the real calls from Y3, A4 and Y4.
- **Steps:** for each screen switch from the labelled mock to the call as soon as it merges; show unavailable or a dash for missing numbers, never 0; do not show a scan as recorded until the server confirms.
- **Check:** the Admin approves, the Kitchen sees it; the meal state change appears for every staff role; one scan raises the live count by one.
- **Done when:** each connected screen has a pasted run; unconnected ones remain labelled sample data.

### R5 · Connect shortages, waste and SOS

- **Goal:** same as R4 for Y5, Y6, Y7.
- **Check:** a reported shortage shows "sent" until the Admin marks it seen; Close case is not offered to staff.
- **Done when:** each connected screen has a pasted run.

### R6 · Community, feedback, rewards and Vendor issues (only if time)

- **Goal:** the backend for these areas, from the contract A5 writes.
- **Rules:** the Vendor sees only the issues the Admin sends and replies "Will fix" or "Can't fix" (FR-VEN-002, FR-VEN-003); never the headcount or student data.
- **Steps and checks:** as A5 defines. Anything the PRD leaves open goes to `OPEN_DECISIONS.md`, not into code.
- **Done when:** tests pass for what was built; the rest stays labelled sample data.

### R7 · Full walkthrough, recorded

- **Goal:** one honest record of what works on the real server.
- **Steps:** reset the sample lunch; sign in on the iPhone; save; Admin refreshes on a second device; repeat the save; reopen the app. Then each merged feature once. Record the build, the devices and what failed.
- **Done when:** the record lists what is **real on the server**, what is **sample data** and what is **not started**, and names the first remaining issue. Nothing is described as working unless a recorded run shows it.
- **Do not:** present sample data as confirmed by a live server.

## 5. What this list does not include

- The Guardian App Clip, push delivery (Apple and Firebase), sign-in with SRM accounts and the college server: each needs an account, approval or confirmation from outside the team.
- The forecast rule, face matching (W1) and reference clips (W9): undecided or awaiting the reviewer.
- A GitHub check for backend tests: until it exists, run `./mvnw verify` yourself and say so in the PR.
