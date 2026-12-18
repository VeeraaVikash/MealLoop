# Backend team build rules

**Status:** working agreement for the four of us, 18 December 2026. Read it before you start, and give the same page to your Claude session at the start of every session. The product rules in [`../../CLAUDE.md`](../../CLAUDE.md) and the contract in [`openapi.yaml`](openapi.yaml) come first; if this page disagrees with either, they win and this page is fixed.

## 1. Decisions made on 18 December 2026

| Question | Decision |
|---|---|
| ID type | **UUID** for every id (the contract types ids as strings) |
| Where the backend code lives | A **`backend/` folder in the MealLoop repository**, under the same branch rules and checks |
| How database changes are run | **Flyway**: numbered plain SQL scripts, run in order when the server starts |
| Hours | Each of the four can give **7 hours or more per day** on 19 and 20 December |
| Style | Spring Boot modular monolith with PostgreSQL ([`BACKEND_PROPOSAL.md`](BACKEND_PROPOSAL.md)) |

Not decided yet: where the shared server runs (the college server is not confirmed), the exact folder layout inside `backend/`, and a GitHub check that runs the backend tests (until then, run them on your own machine and say so in the PR).

## 2. Fixed sample IDs

Everyone uses these same IDs in sample data and tests. They are sample values only, never production data, and the sample rows are labelled as seeded.

| What | ID |
|---|---|
| Sample mess | `9cce1db1-7a88-4734-ae9d-0171211c783c` |
| Sample lunch | `cb71b657-50c6-4b1f-af99-493c7d22c038` |
| Sample student 1 | `263f2e15-16c5-4a9c-835f-7420df395b2e` |
| Sample student 2 | `84da8ce3-517a-4a35-871b-cfad4745ef0e` |
| Sample Admin | `5ced1560-c053-40c0-aad4-8ba01e298bee` |

## 3. The rules of the first slice (all lanes)

1. A student answers `in`, `skip` or `notSure`. Nothing else is accepted.
2. There is **one current answer per student per meal**. Saving again changes the same record and counts once.
3. The **cutoff is 2 hours before the meal starts**, and the **server** decides whether it has passed, using its own clock. After it, a save returns `409` with code `cutoff_passed` and writes nothing.
4. The student is the **signed-in student**. The student id is never read from the request body.
5. A save is confirmed **only after the database write succeeded**. A failed write is an error, never "Saved".
6. A student with no answer is `noResponse`, a group of its own, never a Skip. **A missing value is never returned as 0.**
7. An Admin sees counts only for a mess they have access to; any other mess returns `403`.
8. Times are stored in UTC and shown in the mess's time zone (`Asia/Kolkata`).
9. Sign-in uses opaque bearer tokens: the server keeps only a hash with user, device, expiry and revocation status ([ADR-005](../adr/ADR-005-frontend-decisions-and-authentication-revision.md)). Never write JWT code. The shared four-digit staff password is a prototype interaction only, never real authentication. No passwords, tokens or secrets in code, tests or logs.
10. Demo data from the iOS app is never loaded into the backend database.

Expected counts for the first test: `in 0, skip 0, notSure 0, noResponse 2` before any answer, then `in 1, skip 0, notSure 0, noResponse 1` after one student saves `in`, and the same after the repeat.

## 4. Lanes and who may touch what

| Lane | Owns | Rule |
|---|---|---|
| Foundation | Build file, server config, sign-in and security setup, roles, error format, hosting | Only this lane edits these files. Everyone else sends a request. |
| Contract | `docs/backend/openapi.yaml`, the sample data, the agreed ids and field names | Only this lane edits the contract. A new API call is merged here **before** anyone builds it. |
| Feature lanes | One feature each, with its own package, tables, code and tests | Never write in another lane's package or tables. Ask for what you need. |
| App | The SwiftUI screens and the connection to the server | Switches a screen from sample data to the real call once its backend call is merged. |

A feature is one whole vertical piece (table, repository, service, controller, tests), not one layer. A module reads another module's data only by asking that module's code, never its tables.

## 5. Database change scripts (Flyway)

- One script is one numbered file, for example `V301__create_headcount_table.sql`.
- **Never edit a script after it has merged.** To change a table, add a new script.
- **Number ranges, so two people never create the same number:** Foundation 100 to 199, Contract and meals 200 to 299, second feature lane 300 to 399, third feature lane 400 to 499. The split decides who holds which range.
- Test scripts and the sample-data reset live in their own scripts, labelled as sample data.

## 6. The flow of one change

1. Pull the latest `main`, then branch from it. The branch name follows [`../BRANCHING.md`](../BRANCHING.md) (`feat/backend-<feature>`); the owner confirms the name.
2. The API call must already be in `openapi.yaml`. If it is not, ask the Contract lane first.
3. Build inside your own lane. Run the feature's "done" check yourself (a `curl` call and a look at the database); a clean build is not proof.
4. Open a pull request with what you changed and what you did **not** check. Say in the description if the tests were run only on your machine.
5. Merge when the checks pass. Until 21 December 2026 a change that does not touch a shared contract may be self-merged and marked "self-merged, deadline exception". A change to `openapi.yaml`, a shared model or a repository protocol still needs one teammate's read.
6. If `main` breaks, whoever merged last fixes it before anyone starts anything new.

Merge small and often; do not hold a branch overnight.

## 7. Checkpoints

| When | What must be green |
|---|---|
| 18 Dec, tonight | The empty server starts and reaches PostgreSQL; the tables and sample data exist |
| 19 Dec, noon | Sign-in, save my answer, read my answer, Admin counts |
| 19 Dec, night | Next features in priority order; a feature that is not green stops getting new work |
| 20 Dec, noon | The second tier, as far as it got |
| 20 Dec, evening | No new features: reset the sample lunch, run the full walkthrough on the iPhone, fix, and write down what is real and what is still sample data |

Anything not verified against the real server stays labelled as sample data in the app and in the review. Nothing is described as working until a recorded run shows it.

## 8. Done means

1. The server rules pass automated tests, including the failure cases (a save after the cutoff, a repeat save, another mess's counts).
2. The app uses the real call and shows saving, saved, or an error with retry.
3. It appears in the recorded walkthrough on the real server.
