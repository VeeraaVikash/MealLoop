# Documents index

Every document under `docs/`, one line each. Last updated 15 December 2026. The status comes from the document's own header. Frames and screenshots are not kept in this repository; older reports and the October and November design packs are in git history at commit `44da52f`.

Start with [`PLAN.md`](PLAN.md), the current plan.

## Plan and product

| Document | What it is | Status |
|---|---|---|
| [`PLAN.md`](PLAN.md) | The current plan: the 17 December goal, owners and tasks T01 to T12, milestones, where the work lives | Current, 15 Dec 2026 |
| [`PRD.md`](PRD.md) | Product requirements (172 requirements, nine roles) | Version 0.4, draft for team review, not owner-approved |
| [`NFR.md`](NFR.md) | Non-functional requirements | Version 0.4, draft, owner review pending |
| [`NFR_TRACEABILITY.md`](NFR_TRACEABILITY.md) | NFR to milestone, component and test | Nothing started |
| [`REQUIREMENTS_TRACEABILITY.md`](REQUIREMENTS_TRACEABILITY.md) | One row per requirement: source, backend module, test, code state | Updated for the December roles; code columns last measured in November |
| [`OPEN_DECISIONS.md`](OPEN_DECISIONS.md) | Decided, awaiting Prasad, waiting for the hostel or the owner, and open items | Current, 15 Dec 2026 |
| [`SCREEN_INVENTORY.md`](SCREEN_INVENTORY.md) | Screens per role and where each is built | Current, 15 Dec 2026 |

## Architecture and backend

| Document | What it is | Status |
|---|---|---|
| [`adr/ADR-001-ios-architecture.md`](adr/ADR-001-ios-architecture.md) | iOS architecture | Proposed |
| [`adr/ADR-002-backend-shape.md`](adr/ADR-002-backend-shape.md) | Backend shape (modular monolith) | Proposed |
| [`adr/ADR-003-approved-platform-backend-security.md`](adr/ADR-003-approved-platform-backend-security.md) | Approved platform, backend and security choices | Accepted; the role list is superseded by ADR-006 |
| [`adr/ADR-004-authentication-session-and-delivery-options.md`](adr/ADR-004-authentication-session-and-delivery-options.md) | Authentication, session and delivery options | Proposed, nothing approved |
| [`adr/ADR-005-frontend-decisions-and-authentication-revision.md`](adr/ADR-005-frontend-decisions-and-authentication-revision.md) | Frontend decisions FE-1 to FE-6 and the authentication revision | Accepted for the listed choices |
| [`adr/ADR-006-december-2026-decisions.md`](adr/ADR-006-december-2026-decisions.md) | The 9 to 11 December decisions (roles, workflows, Guardian) and the planned first slice | Accepted; P1, W1, W9 awaiting Prasad |
| [`architecture/C4_ARCHITECTURE.md`](architecture/C4_ARCHITECTURE.md) | C4 architecture | Review draft, version 0.4, not implemented |
| [`architecture/ARCHITECTURE_MAP.md`](architecture/ARCHITECTURE_MAP.md) | Where code goes in `ios/MealLoop`, repository layout and ownership | Map of the `ios/` prototype |
| [`architecture/FRONTEND_READINESS.md`](architecture/FRONTEND_READINESS.md) | Frontend readiness | Historical 1 November baseline |
| [`backend/BACKEND_PROPOSAL.md`](backend/BACKEND_PROPOSAL.md) | Backend proposal and the planned first slice | Proposal only, no backend code |
| [`backend/openapi.yaml`](backend/openapi.yaml) | API contract draft | Draft; read its December note for the role names |
| [`SWIFTUI_STANDARDS.md`](SWIFTUI_STANDARDS.md) | SwiftUI standards checklist for every screen | No status in its header |

## Design

| Document | What it is |
|---|---|
| [`design/design_intent.md`](design/design_intent.md) | The design rules (October and November; role names predate December) |
| [`design/prototype_contract.md`](design/prototype_contract.md) | The prototype contract (October and November) |
| [`COMPONENT_CATALOG.md`](COMPONENT_CATALOG.md) | Shared SwiftUI components of the `ios/` prototype |
| [`../design/README.md`](../design/README.md) | Figma page map and design notes |
| [`../design/reference/final_pack_2026-12/README.md`](../design/reference/final_pack_2026-12/README.md) | The December 2026 design pack as documents: a README per role, decisions, flow maps, the change log of 6 to 11 December, and the older specs in `specs/` |

## Process and context

| Document | What it is |
|---|---|
| [`BRANCHING.md`](BRANCHING.md) | Branches, commits and pull requests |
| [`BRANCH_ARCHIVE.md`](BRANCH_ARCHIVE.md) | The `archive/*` tags for the former branches |
| [`TEAMMATE_TEST_SHEET.md`](TEAMMATE_TEST_SHEET.md) | One page to try the earlier prototype; kept until after the 21 December review |
| [`context/PROJECT_CONTEXT.md`](context/PROJECT_CONTEXT.md) | The project in one page: product, team, repositories, roles |

## Removed in December 2026

`docs/verification/` (31 report folders and their screenshots), `design/audit/`, the October and November design packs, `docs/archive/`, the foundation reports, the parts-and-ownership table, the presenter script and accounts (the redesign repository has its own `docs/PRESENTER.md`), `REPOSITORY_STRUCTURE.md` (folded into the architecture map) and the prompt and chat-starter files. All remain in git history at commit `44da52f`.
