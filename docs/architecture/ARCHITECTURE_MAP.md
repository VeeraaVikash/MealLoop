# iOS architecture map

Where new code goes in `ios/MealLoop`, and which file to open first. The decisions behind it are ADR-005 (FE-1 to
FE-6); the working rules are `.claude/rules/ios-architecture.md`. This page is a map, not a new decision.

> **15 December 2026.** This map describes the `ios/` code in this repository, which is the October and November prototype. It still has a Supervisor feature folder and a Super Admin role case, both removed by the owner on 9 to 11 December ([ADR-006](../adr/ADR-006-december-2026-decisions.md)). The redesign frontend is built in the separate repository `MealLoop-mess`, which has its own layout (`MealLoop/Student`, `Admin`, `Staff`, `Data`, `Demo`) and its own documents.

## The layers

```
SwiftUI view                 Features/<Role>/<Screen>/<Role><Screen>View.swift
   ↓ reads state, sends intents
ViewModel (@MainActor @Observable)   Features/<Role>/<Screen>/<Role><Screen>ViewModel.swift
   ↓ calls
Repository protocol          beside the feature if one feature uses it; Data/Repositories/ if several roles do
   ↓ implemented by
Data source                  Data/Demo (seeded, Debug and Review only) or Data/Remote (Release)
```

A view never calls a repository and never builds a request. A ViewModel never decides a business rule (cutoffs,
duplicate entries, edit windows); the data source does.

## One feature, one folder per screen

```
Features/Student/
├── StudentRootView.swift          the tab shell of the role
├── StudentCopy.swift              wording shared by several screens
├── StudentStyle.swift
├── Home/
│   ├── StudentHomeView.swift
│   ├── StudentHomeViewModel.swift
│   ├── StudentHomeContent.swift   presentation models of this screen only
│   └── StudentExtrasRepository.swift   protocol used by this screen only
├── Meals/  Pass/  Feedback/  Community/  SOS/  Outing/  You/  Records/
```

- Roles with several screens and ViewModels (Student, Admin, Kitchen, Door Scanner, Pass Desk; the Supervisor folder still exists in this code and goes away when the December redesign lands) have one
  folder per screen. Roles whose screens share one ViewModel (Gate, Guardian, Warden, Vendor, Super Admin, Entry) stay
  flat: a folder per screen would hold one file.
- Pieces shared by several staff roles (`StaffMePage`, `StaffHomeRow`, the meal summary) are in `Features/Staff/`.
- File names keep the role prefix (`StudentHomeView.swift`, not `HomeView.swift`). Swift refuses two files with the
  same name in one module, and Kitchen, Door Scanner and Pass Desk each have a Home (and the Supervisor did, until the role was removed).
- Screen-state classes end in `ViewModel` (`GateViewModel`, not `GateModel`).
- Models shared by more than one screen or crossing the network stay in `Domain/` (FE-5). A `<Screen>Content.swift`
  file holds presentation values for that screen only.

## Repositories

`Data/Repositories/Repositories.swift` defines the container, grouped by who reads it:

| Access | Holds | Used by |
|---|---|---|
| `repositories.meals`, `.mealState`, `.headcount`, `.entries`, `.intentions`, `.shortages`, `.wasteReports`, `.sos`, `.auth` | Shared dining operations | Nearly every role |
| `repositories.registration` | Student Register: directory lookup and account creation (`Features/Entry/StudentRegistrationRepository.swift`) | Entry (before sign-in) |
| `repositories.staffDirectory` | Names and shift times | Door Scanner, Pass Desk |
| `repositories.passes.special`, `.liveCodes`, `.use`, `.requests` | The special-meal pass | Student, Pass Desk, Admin |
| `repositories.outings.cases`, `.student` | Outings (one source) | Student, Guardian, Warden, Gate |
| `repositories.student.extras`, `.meals`, `.community`, `.you`, `.records`, `.spending`, `.rewards`, `.ratings`, `.dishFeedback` | Student-only screens | Student |
| `repositories.admin.people`, `.results`, `.students`, `.more`, `.messes`, `.votesRewards`, `.rewardCatalogue`, `.superAdmin` | Admin screens, including the Super Admin scope | Admin |
| `repositories.vendor` | Vendor headcounts | Vendor |

A source that does not supply a group answers `NotConnected` (`Data/Remote/NotConnected.swift`): every call throws
`RepositoryError.notImplemented`, and nothing is faked as success. It is the one placeholder in the app.

## Networking (Release)

```
Repository protocol          for example HeadcountRepository
   ↓ implemented by
RemoteAPI                    Data/Remote/RemoteAPI.swift: what to call (path, body, Idempotency-Key) and DTO → Domain
   ↓ sends an Endpoint to
HTTPClient                   Data/Remote/HTTP/HTTPClient.swift: how (URLRequest, bearer credential, JSON, status codes,
   ↓                         typed HTTPError); knows nothing about meals or headcounts
URLSession → backend         docs/backend/openapi.yaml (0.2.0 draft; no server exists yet)
```

- Wire shapes live in `Data/Remote/RemoteDTOs.swift` and map to `Domain`. A response that breaks the contract (a
  `ready` forecast without diners) fails as `unavailable`; it is never patched into a number.
- `RemoteAPI.repositoryError` turns every `HTTPError` into the `RepositoryError` screens already render: no connection is
  `offline`, a timeout is `unavailable` ("did not answer in time"), a 409 is `notAllowed` with the server's reason.
  `409 already_recorded` on an entry is the result `alreadyRecorded`, not an error.
- The credential is opaque (ADR-005) and kept by `KeychainTokenStore` (`Data/Remote/HTTP/TokenStore.swift`).
- Open choices (address, retry, timeout, Keychain access, session expiry) are NET-1 to NET-12 in
  [`OPEN_DECISIONS.md`](../OPEN_DECISIONS.md).

## Composition root

`App/AppEnvironment.swift` is the only place that chooses a data source:

| Configuration | `AppEnvironment.make()` builds | From |
|---|---|---|
| Debug (`DEMO_DATA`) | `makeDemo()` | `DemoDataProvider.makeRepositories()` |
| Review (`REVIEW_DATA`) | `makeReview()` | `DemoDataProvider.makeRepositories()` |
| Release | `makeAPI(baseURL:)` | `RemoteAPI(client: HTTPClient(baseURL:credential:), tokens: KeychainTokenStore())` |

`AppEnvironment` also holds `reminders` (`Core/Notifications/ReminderScheduler.swift`, the system notification centre).
`DevicePreferences` (`Core/Session/DevicePreferences.swift`), made in `MealLoopApp` and passed through the environment,
keeps what belongs to this phone rather than an account: the walkthrough seen flag, each student's first-visit guides
and reminder choices.

Screens get `AppEnvironment` from the SwiftUI environment and pass `environment.repositories` (or one repository from
it) and `environment.clock` into their ViewModel's initializer. Nothing else creates a repository: no static registry,
no singleton.

## Adding things

| To add | Put it in | Also |
|---|---|---|
| A screen | `Features/<Role>/<Screen>/` with its View and, if it has logic, its ViewModel | Wording in the role's `Copy` file; load through `LoadState` and `AsyncContentView` |
| A model used by several screens | `Domain/` | Teammate review; the OpenAPI schema if it crosses the network |
| A repository for one feature | `Features/<Role>/<Screen>/<Name>Repository.swift` | A property in that role's group in `Repositories.swift`, the demo implementation, a `NotConnected` conformance |
| A repository for several roles | `Data/Repositories/` | The same |
| An API call | The operation in `docs/backend/openapi.yaml` first (ADR-002), then an `Endpoint` in `RemoteAPI` and a DTO in `RemoteDTOs.swift` | A case in `RemoteAPIContractTests` checking the request and the mapping |
| Sample data | `Data/Demo/` only | Never in a view or `Domain/` |

## Dependency direction

`Features` depend on `Domain`, on repository protocols and on `DesignSystem`. `Data/Demo` and `Data/Remote` implement
those protocols, so they may import a feature's repository protocol file, never its views or ViewModels. `Domain`
imports no UI and no `Data`. `DesignSystem` and `Core` import no feature.

## Repository layout

```
CLAUDE.md, CONTRIBUTING.md   Rules for every session and for contributors
.claude/rules/               The detailed working rules (design, architecture, quality, contracts)
.github/                     Pull request template and the CI workflow
design/
  README.md                  Figma page map and design notes
  reference/final_pack_2026-12/   The December 2026 design pack as documents: a README per role, decisions, flow maps and specs/
docs/
  PRD.md, NFR.md             Requirements, with *_TRACEABILITY.md beside them
  PLAN.md                    The current plan and what is built where
  OPEN_DECISIONS.md          Decided and still-open items
  SCREEN_INVENTORY.md        Screens per role and where each is built
  adr/  architecture/  backend/  context/  design/
ios/
  README.md                  Build and run
  MealLoop.xcodeproj         Xcode 16 project (folder-synchronised groups, scheme "MealLoop")
  MealLoop/                  App, Core, DesignSystem, Domain, Data, Features (as in the layers above)
  MealLoopTests/             Unit tests (XCTest)
```

Frames and screenshots are not kept in this repository (they stay in Figma, and older ones in git history before December 2026).

## Who owns what

| Folder | Owns | Changes need |
|---|---|---|
| `Domain/` | Every model and enum used by more than one screen | Review by one other person; update the OpenAPI file if the model crosses the network |
| `Data/Repositories/` and `*Repository.swift` in `Features/` | Repository protocols and the `Repositories` container | The same, plus the demo implementation and the `NotConnected` or `RemoteAPI` connection |
| `Data/Demo/` | Seeded sample data and simulated behaviour | Each value cites its source document |
| `DesignSystem/` | Tokens and shared components | Values must exist in the design |
| `Features/<Role>/` | That role's screens, view models, copy and feature-only repository protocols | The person assigned in `docs/SCREEN_INVENTORY.md` |
