# First slice: data design

**Status:** proposal for the team to agree, 18 December 2026. Nothing is built. It covers only the first slice in [`../PLAN.md`](../PLAN.md): a Student saves an answer, the server stores one current answer per student per meal, and the Admin count reads it. The contract is [`openapi.yaml`](openapi.yaml) (operations `getMyIntention`, `setMyIntention`, `getAnswerCounts`); the module boundaries are in [`BACKEND_PROPOSAL.md`](BACKEND_PROPOSAL.md). Table and column names below are suggestions, not decisions.

## Who owns which table

A module writes only its own tables and never another module's ([`BACKEND_PROPOSAL.md`](BACKEND_PROPOSAL.md)). Other modules read through the owner's code, not its tables.

| Table | Module | Holds |
|---|---|---|
| `mess` | `dining-core` | One row per mess: id, name, time zone (`Asia/Kolkata` for the pilot) |
| `meal` | `dining-core` | One row per meal: id, mess id, slot, `starts_at`, `ends_at`, state, `started_at`, `closed_at` |
| `intention` | `dining-core` | One row per student per meal: the current answer |
| `app_user` | Identity and Access | One row per account: id, display name, role (one of the nine) |
| `student_mess` | Identity and Access | Which mess a student belongs to |
| `admin_mess_access` | Identity and Access | Which mess an Admin may see |

`dining-core` asks Identity and Access whether a student belongs to a mess and whether an Admin may see it. It does not read `app_user`, `student_mess` or `admin_mess_access` itself.

## The answer table

```
intention
  meal_id      -> meal.id          required
  student_id   -> app_user.id      required
  intention    in | skip | notSure required (the contract's MealIntention values)
  answered_at  timestamp, UTC      required, set by the server
  PRIMARY KEY (meal_id, student_id)
```

- The primary key is the "one current answer per student per meal" rule. A second save for the same pair updates the same row, so a repeat counts once.
- A student with no row has not answered. That is `noResponse`, a group of its own, never a Skip. Do not store `noResponse` as a row.
- `answered_at` comes from the server clock, never from the app.
- The contract also allows an optional `reason` (max 200 characters) with an answer. How reasons are used and kept is an open decision in the contract, so the first slice accepts the field and does not store it, until the owner decides.

## The rules the server enforces (not the app)

| Rule | Where it lives | Contract source |
|---|---|---|
| The cutoff is two hours before `starts_at`, compared with the server clock. A save after it fails with `409` and code `cutoff_passed`, and nothing is written | `dining-core` service | `Meal.intentionCutoff`, `setMyIntention` 409 |
| The student is the signed-in student. The student id never comes from the request body | sign-in credential, read in the controller | `setMyIntention` description |
| A save confirms only after the database write has succeeded | `dining-core` service | PLAN.md T07 |
| An Admin reads counts only for a mess they have access to; any other mess is `403` | Identity and Access check, called by `dining-core` | PLAN.md T09 |
| Counts are `in`, `skip`, `notSure`, `noResponse`. `noResponse` is the students of the mess who have no row for that meal. A missing value is never returned as 0 | `dining-core` service | `AnswerCounts` |
| Times are stored in UTC and shown in the mess's time zone | all modules | `BACKEND_PROPOSAL.md`, Data notes |

The cutoff is worked out from `starts_at`; it is not a separate stored column. If the team prefers a stored column, say so before anyone builds.

## Sample data for the first test

Seeded rows live in a separate schema or database and are labelled as seeded ([`BACKEND_PROPOSAL.md`](BACKEND_PROPOSAL.md)). The iOS demo data is never loaded here. T05 asks for:

- one mess and one lunch with a cutoff in the future
- two students who belong to that mess and have not answered
- one Admin who may see that mess
- a reset that clears only the seeded answers

Expected counts, which the integration test (T11) checks:

| Moment | `in` | `skip` | `notSure` | `noResponse` |
|---|---|---|---|---|
| Before any answer | 0 | 0 | 0 | 2 |
| After one student saves `in` | 1 | 0 | 0 | 1 |
| After the same student saves `in` again | 1 | 0 | 0 | 1 |
| After the same student changes to `skip` | 0 | 1 | 0 | 1 |

The last row follows from the one-row rule; the first three are in PLAN.md T05, T09 and T11. The "changes to skip" row is mine, not an existing requirement, so check it with Aiyana and Ayush.

## Open points for the team to settle before building

1. **IDs.** The contract types every id as a string. Does the database use UUIDs or text? One answer for all four people.
2. **Who counts for `noResponse`.** The slice treats every student of the mess as eligible. Whether anyone is excluded (for example a student on an approved outing) is not decided anywhere; the first slice assumes nobody is.
3. **Roles in the database.** The role column uses the nine roles from `openapi.yaml` 0.3.1 (student, admin, kitchenStaff, doorScanner, passDesk, vendor, guardian, warden, gate). Super Admin as an all-mess scope has no representation yet ([`../OPEN_DECISIONS.md`](../OPEN_DECISIONS.md)).
4. **Database change scripts.** Which tool runs them (for example Flyway), and each person's number range so two people never create the same version.
5. **Where the backend code lives.** No backend repository or folder exists yet.
