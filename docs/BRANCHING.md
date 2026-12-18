# Branching, commits and pull requests

## Branches
- `main` is protected and contains only reviewed, verified work (builds and tests pass). Releases and milestone demos are tagged on `main` (for example `v0.1-review3`).
- All work happens on short-lived branches created from `main` (or from another branch when stacking). One purpose per branch. Delete the branch after it merges.

### Naming
`<type>/<scope>-<short-description>`: lowercase, hyphens, no personal names, no dates, no `claude/` or `cowork/` prefixes. An issue number may follow the type: `feat/12-kitchen-home`.

| Type | Use for | Examples |
|---|---|---|
| `feat` | new functionality | `feat/ios-kitchen-home`, `feat/backend-meal-state` |
| `fix` | bug fixes | `fix/ios-offline-scan-banner` |
| `docs` | documentation | `docs/prd-consolidation`, `docs/c4-c2-review` |
| `design` | Figma references and design packs | `design/figma-reference-packs` |
| `chore` | tooling, CI, configuration | `chore/ci-github-actions` |
| `refactor` | code restructuring without behaviour change | `refactor/ios-navigation` |
| `test` | tests only | `test/backend-duplicate-entry` |
| `spike` | throwaway experiments (never merged as-is) | `spike/crowd-forecast-baseline` |

Scopes: `ios`, `backend`, `ai`, `infra`, `repo`, or a feature name.

## Commits
Conventional Commits: `type(scope): summary`, for example `feat(ios): add Kitchen Home during-meal state` or `docs(prd): record vendor account decision`. Imperative mood, under 72 characters. Small, focused commits. No `Co-Authored-By` trailers.

## Pull requests
- Title uses the commit format. One purpose, small, linked to the requirement IDs or issues it addresses.
- At least **one review by a teammate who did not write it** before merging. Fill in the template honestly (what was verified and what was not).
- Code pull requests must build and pass tests before review. Never merge work that is unverified.
- **Deadline exception, until 21 December 2026 (owner decision, 18 December 2026):** a pull request that does not change a shared contract may be merged by its author once its checks pass, with "self-merged, deadline exception" written in the description. A shared contract is `docs/backend/openapi.yaml`, a shared domain model or a shared repository protocol. A change to any of those still needs one teammate's review before it merges; the contract owner reads it. After 21 December the review rule above applies to every pull request again unless the owner extends this.
- **Stacked pull requests:** allowed up to two or three levels. Each PR's base is the branch below it. After the lower PR merges, retarget the next PR to `main` and rebase if needed.
- Prefer squash-merge to keep `main` readable. Delete the branch after merging.

### When to split a pull request, and when to combine
A pull request is one change put forward for review. The test: **can a reviewer understand it, approve it and undo it without touching anything else?** Describe it in one sentence without the word "and"; if you cannot, split it.

**Split when**
- the changes have different purposes (for example an API role fix and a new design document);
- they need different reviewers (backend code and SwiftUI);
- one part is risky or uncertain and should be undoable alone;
- one part can merge today while another must wait for a decision;
- it is too big to read in one sitting (about 400 changed lines of code is a warning sign);
- it mixes documentation, code and configuration.

**Combine when**
- the pieces are only useful together (a table and the code that uses it, or an API change and the app change that needs it);
- splitting would leave `main` broken between the two merges;
- the edits are small and share one purpose (five typo fixes in one document);
- they are related planning documents decided together: decide the set before you start and put them on one branch.

**Commits and branches**
- A PR is the unit of review; a commit is a step inside it. Several focused commits in one PR are normal. Do not mix documentation, code and configuration in one commit.
- Backend code: one PR per feature slice, owned by one person, containing the table, repository, service, controller and tests together. Do not make one PR per layer.
- Shared files (build setup, `docs/backend/openapi.yaml`): small PRs by the single owner, merged quickly, so nobody works on an old version.
- Start every branch from the current `main`. Do not add unrelated commits to a PR that is already under review, and do not reuse a branch after its PR merges.
- Avoid stacked PRs. Use one only when the upper change cannot be understood without the lower one, and say so in the description.
- When in doubt, make it smaller. A small PR that merges today beats a large one that waits all week.

## Repository settings the owner should enable (GitHub, Settings, Branches)
Protect `main`: require a pull request, require one approval, require status checks once CI exists, block force pushes and deletion.

## Existing branch names (history)
Older branches named `claude/...` and `feature/...` are being renamed to this convention. Documents that mention the old names are historical records and are not edited.
