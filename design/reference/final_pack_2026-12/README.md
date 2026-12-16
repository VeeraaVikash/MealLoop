# MealLoop · final design pack (8 to 11 Dec 2026)

Owner: Veeraa Vikash (sole UI). SwiftUI, iOS 17. Orbit design system. Frames are 393 x 852 SVG with 2x PNG previews. All data in frames is sample data.

> **Changed on 16 December 2026 (after this pack):** a meal closes 30 minutes after it ends (was 1 h 30), only the Admin can reopen a closed meal (the Kitchen Home Reopen link is removed), and the meal times are breakfast 7:00 to 9:00, lunch 11:30 to 2:00 pm and dinner 7:30 to 9:00 pm for every mess. See [`docs/adr/ADR-008-c2-to-c4-architecture-decisions.md`](../../../docs/adr/ADR-008-c2-to-c4-architecture-decisions.md). The Figma frame Kitchen `04_meal_closed` was redrawn on 16 December 2026; the exported SVG and PNG files of the pack are not regenerated.

## Structure
```
design_system/        Orbit rules, button states
student/              one folder per page: frames, workflow, spec, cross-links
  00_foundations/     rules, Prasad's review, navigation, shared decisions
  home/ meal_plan/ outing/ credits/ crowd/ feedback/ pass/ entry/ sos/
admin/                Admin app: Today, Community, Results, More
vendor/               Vendor app: Issues for you only (sheets), added 9 Dec
  today/ menu/ rewards/ more/
  community/issues/ announcements/ polls/
pass_desk/            Pass Desk staff app (Home, Alerts, Me): 14 frames, README, Claude Code prompt
guardian/             Guardian app (sign in to past answers): 21 frames, README, Claude Code prompt
warden/               Warden app (Queue, Out now, Escalated, History, Search): 28 frames + flow map, README, Claude Code prompt
flow_maps/            one flow map per feature, every role (SVG, PNG); written out in FLOW_MAPS.md
OPEN_DECISIONS.md     every open decision in one list
CHANGES_6_TO_11_DEC.md  everything that changed 6 to 11 Dec, by role
PRASAD_REVIEW_MAP.md  Prasad's 7 remarks -> where each is answered
```
Every folder has `svg/`, `png/` and a `README.md` with: the workflow, what changed, the frames, rules applied, open decisions, what is not verified, and a Claude Code prompt (admin) or a branch name (student).

## What changed since 6 Dec
- **Supervisor role removed (9 Dec).** Student SOS wording and the Admin issue owner list no longer mention it; handover questions are SV1 to SV6 in `OPEN_DECISIONS.md`. Figma keeps its frames in `99 Archive`.
- Warden (9 Dec): Queue is an ordered list (soonest outing first, not first sent) with filters and a time ring; separate round Search button beside the tab bar; Compare past 3 videos so a guardian cannot be swapped; full flow after tapping a student (approve, ask, reject, call, out now, history). See `warden/`.
- Guardian (9 Dec): the whole flow redrawn as one idea, the outing is an orbit (dial, travelling planet, three-planet chain). Added Enter code, Review video, Approved, Rejected and Closed. See `guardian/`.
- Pass Desk (9 Dec): Home is the live code and colour in a coloured card; last 4 digits is a fallback only; Open problems, keypads and spacing redrawn. See `pass_desk/`.
- Admin tab bar is Today, Community, Results, More. Students tab and search circle removed. Its content moved into Today (answers) and Community (feedback).
- New Community tab with Issues (AI drafts reviewed by the admin, vendor, fixed, 7-day check), Announcements and Polls. Votes and Announce to students left More.
- Menu: semester upload, several highlights, + button, veg mark toggle.
- Rewards: tap to edit, horizontal credit ruler, editable credit rules (base is the student credit system).
- Look: black cards removed, primary buttons black and lime only while pressed, status as bold words, details as sheets.

- Kitchen Home controls (9 Dec): `kitchen/` has Start now, Meal is live and the Close meal sheet. Also new: Community issue detail and Comments, loading, offline and hidden states, Warden empty, offline and no results, Guardian error states and Ask to change.

- 11 Dec: **no Food Head role** (the Admin does shortages, SOS and staff passwords); pass code changes every 10 s; Kitchen Closed state, Warden empty states and the Ask to change return path, Guardian Out of tries and a note that a warden may compare videos. Every screen in the Figma prototype is now connected (796 taps) with new push, back and sheet animations: see `PROTOTYPE_NOTES.md`.

- 11 Dec: flow maps for every feature in every role (`flow_maps/`, `FLOW_MAPS.md`) and a change log by role (`CHANGES_6_TO_11_DEC.md`).

## Build order (admin)
1. `admin/today/` (removes the old tab bar and Students) 2. `admin/more/` 3. `admin/community/issues/`, `announcements/`, `polls/` 4. `admin/menu/` 5. `admin/rewards/`.
Staff apps (Pass Desk, Guardian, Warden) are independent of the admin order; build each on its own branch from its README.
Student pages wait for the Student decisions in `student/00_foundations/README.md` section 8.

## Branch names
Descriptive `type/scope-description`. Never `claude/...`. Each admin README has its own.

## Not verified (whole pack)
Nothing here was run in the SwiftUI app. Frames use stand-in fonts. Counts, names, dates and dishes are illustrative. Several student frames were rebuilt from the Markdown spec, not from the app, so compare with the app before building.
