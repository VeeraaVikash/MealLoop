---
paths:
  - "ios/MealLoop/DesignSystem/**"
  - "ios/MealLoop/Features/**"
---

# iOS design fidelity and components

Scope: SwiftUI screens, shared components and tokens. Architecture is in `ios-architecture.md`; build and Definition of Done are in `quality-and-testing.md`. The design language below was verified in `docs/design/design_intent.md`, `docs/design/prototype_contract.md` (both written in October and November 2026) and the December pack in `design/reference/final_pack_2026-12/`, which is newer and wins where they differ. Frame images are not kept in this repository: use Figma (page "16 Redesign 9 Dec") or the design pack zip.

## Workflow for every screen
1. **Identify the exact active screen and state.** Find the role and page in `docs/SCREEN_INVENTORY.md` and read that folder's `README.md` in `design/reference/final_pack_2026-12/` (workflow, frames, rules, open decisions; the older Door Scanner, Kitchen and outings specs are in its `specs/` folder). Name the reference frame (file name) in your report. A screen the pack lists as not drawn, or an item waiting in `docs/OPEN_DECISIONS.md`, has no reference: stop and ask.
2. **Inspect tokens and existing components** (below) before writing any view.
3. **Implement in SwiftUI**, with all visible wording in the feature's `<Feature>Copy` enum and all values coming from a view model.
4. **Run it in the simulator, capture a screenshot and compare it with the reference image.** Fix visible differences (layout, spacing, copy, colour, state) before calling it done.
5. If you cannot capture a screenshot in this session, say so. **Never claim a visual match you did not check.**

Screenshot commands (macOS with Xcode; `<UDID or name>` comes from `xcrun simctl list devices available`):
```sh
xcrun simctl boot "<UDID or name>"                      # an error saying it is already booted is fine
# build as in quality-and-testing.md, adding -derivedDataPath build (build only; no tests needed for a screenshot)
xcrun simctl install booted build/Build/Products/Debug-iphonesimulator/MealLoop.app
xcrun simctl launch booted in.mealloop.app
xcrun simctl io booted screenshot /path/screen.png
```
Then open both images and compare. These `simctl` subcommands and the bundle identifier (`in.mealloop.app`, a placeholder in `ios/MealLoop.xcodeproj`) were not run when this file was written (the authoring session had no macOS). Confirm with `xcrun simctl help` on first use and correct this file if one differs.

## Reference images and scale
- The December pack frames are 393 x 852 pt SVG with 2x PNG previews (786 x 1704 px); they use stand-in fonts and sample data. The older October packs were 640 x 1304 px sketches whose screen is 292 pt wide (multiply by 1.346); those packs were removed from the working tree in December 2026 and are in git history at `44da52f`.
- `MLSize.designWidth` is 393; `OrbitBackground` already scales by it.
- `design/tokens.json` was removed (it was out of date). Take values only from `ios/MealLoop/DesignSystem/Tokens/` and the December pack.

## Design language (verified)
- Canvas is the flat warm `MLColor.canvas` with the faint dot texture and the Orbit backdrop (`OrbitBackground`) on every screen. Exceptions are in the pack spec (for example the full-lime result screens, and the dark recording screens).
- **Lime is the only accent.** Never lime text on a light background, never lime card fills; on light surfaces lime appears only as an ink-outlined chip or arc. At most three lime elements per frame beyond the backdrop. Black (`heroBackground`) cards and black primary buttons.
- **One primary action per screen.** Staff primary buttons are `MLSize.staffButton` (56 pt); every tap target is at least `MLSize.hit` (44 pt).
- On the staff screens, status is a small dot plus plain text, not a pill (`StatusText`). Status is never shown by colour alone: add an icon, a shape or a word (`prototype_contract.md`).
- Monospaced type only for numbers, times, IDs, codes and units. Body text is never below 12 pt (`MLType.meta`).
- Drill-in screens have the one standard Back control, a 44 pt round control with the system chevron, top-left; tab roots have none. Sheets have a grab handle and a Close (×). Read the exact rule in `docs/design/design_intent.md` (BackButton).
- Handle loading (skeleton), empty, error with retry, offline and stale states deliberately with the shared state views and `AsyncContentView`.
- Staff navigation is Home, Alerts and Me. Do not add a fourth tab.

## Forbidden
Generic dashboards and default list rows where the design is custom; arbitrary gradients, glass or blur effects; random icons or illustrations; a new visual style in the middle of a feature; invented colours, type sizes or spacing; default Apple layouts where the design is custom; duplicating a large screen per role; screenshots or exported images used as UI; placeholders presented as finished. **An effect is allowed when it appears in the approved reference** (for example the round glass Back control).

## Tokens and components
- Use the real tokens in `ios/MealLoop/DesignSystem/Tokens/`: `MLColor`, `MLType`, `MLSpacing`, `MLRadius`, `MLSize` (the last three are in `MLLayout.swift`). No hex values, font sizes or spacing literals in feature code.
- If a token is missing: stop, report it, and propose the smallest addition backed by a named reference image. Record anything measured rather than documented (see `docs/OPEN_DECISIONS.md`, T4).
- Search `ios/MealLoop/DesignSystem/Components/` first (for example `LimeActionButton`, `InkActionButton`, `HeroCard`, `QuietRow`, `StatusText`, `StaffHeader`, `StaffTabBar`, the state views). Compose from them. Reusable primitives belong in the DesignSystem; feature-specific views stay in their `Features/<Role>/` folder.
- Do not add an abstraction until two screens need it. Before changing a shared component, search every call site and check each affected screen against its reference.
- User-facing wording never contains developer terms such as "demo", "mock" or "simulated". The existing Debug-only badge and simulated-moment menu are developer tools (see `contracts-and-security.md`).
