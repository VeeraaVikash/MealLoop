# Warden app (hostel warden, outing decisions)

Role: Warden, one hostel block. Tabs: Queue, Out now, Escalated, History, plus a separate round Search button. Redrawn 9 Dec 2026 from the owner's screenshots of the first iOS build. Frames are 318 x 648 layout mocks (scale by about 1.236 for a 393 pt phone), PNG at 2.5x. All data is sample data. `svg/00_flow_map` shows what happens after tapping a student.

## Workflow
1. **Queue** lists every waiting request in priority order: soonest outing first, not first sent. A student who applies late for tomorrow is ahead of one who applied earlier for Monday. The order updates as new requests arrive; a request that moves up shows a small up arrow. Filter pills: All, Today, Tomorrow, Later. Each card shows rank, name (last 4 digits only), day and time, and a ring for time left.
2. **Search** is a round button beside the tab bar, available on every tab. Type a name; results show the student and where he is now (Queue, Out now, History). Tapping a result opens that student's page for his state.
3. **Decide next** opens the first request: name, time and place, the guardian's video, one chip for the three checks (phrase, code, number), **Compare past 3**, and Approve, Ask, No. Opened from the queue or search on a specific student it has a back arrow instead of the tab bar.
4. **Watch video** (dark player): spoken sentence and the three checks.
5. **Compare past 3** puts today's video next to the guardian's last 3 answers, with dates. The warden judges by eye: **Same person** goes back to Decide; **Looks different** opens a sheet: Call the guardian or Send to senior warden. After the call: Guardian confirmed (back to Decide), Not the guardian (reject sheet), No answer (senior warden, shows in Escalated). The check is manual; nothing is matched automatically.
6. **Approve** shows a confirm sheet, then Approved. **Ask** picks what to change (leave time, back-by time, place, something else); the request stays in the queue until the guardian replies, then returns at its outing time. **No** needs a reason the student sees, then Rejected. After each result: Next (the next student) or Back to queue.
7. **Out now** is a plain list (no black summary card): late students in black, others outlined. Tapping a student shows left time, back-by time, place, guardian number, Call the guardian and Watch video.
8. **Escalated** lists what needs a call or a decision, including "Looks different" cases.
9. **History** detail is read-only: decision, outing, place, "Video kept until", Watch video.

## What changed (from the first build)
- Queue was one card; it is now a visible, ordered list with filters and a countdown ring. Queue rows no longer carry long text.
- Search added as a separate round button. The grey slider button on every build screen looks like the demo-states debug button and must not ship.
- "Guardian video" now has a compare step against the last 3 answers, so a guardian cannot be swapped.
- Lime chip on the video removed (lime stays on the backdrop disc and result discs only).
- Out now: black card with lime number removed.

## Frames (`svg/` and `png/`)
- `00_flow_map`
- `01_queue`, `02_search`
- `03_decide_next`, `04_decide_opened_from_student`, `05_watch_video`
- `06_compare_guardian`, `07_looks_different_sheet`, `08_after_the_call`
- `09_approve_confirm`, `10_approved`, `11_ask_sheet`, `12_asked`, `13_reject_sheet`, `14_rejected`
- `15_out_now`, `16_out_now_detail`, `17_escalated`, `18_history_detail`
- `19_queue_empty`, `20_queue_offline` (saved queue, deciding needs a connection), `21_search_no_results` (added 9 Dec, rebuilt on the real tab bar 11 Dec)
- `22_out_now_empty`, `23_escalated_empty`, `24_history_empty` (added 11 Dec)
- `25_queue_change_request` (row with a "Change" pill), `26_change_request` (Approve change or Keep as approved), `27_change_approved`, `28_change_kept` (added 11 Dec: the return path for the guardian's Ask to change)

## Rules applied
Orbit backdrop; lime only on the disc and result discs; black primary buttons, outlined secondary; status as bold words; text at least 12 pt (tab labels 10.5 pt, to be checked); targets at least 44 pt; students shown only as first name and last 4 digits; compare is manual.

## Decisions open
- **W1.** Compare is manual (drawn). Automatic face matching would store biometric data; needs Prasad and the hostel office before anyone builds it.
- **W2.** Guardian with no past video: row says "No past videos yet" and the check is skipped. Confirm.
- **W3.** Two outings starting together: the one sent first goes first.
- **W4.** "Decide by" is 2 hours before the outing (from the first build). Is that the real rule?
- **W5.** After Approve, Ask or No: Next student (drawn as the main button) or back to the queue?
- **W6.** Reject reasons (drawn: too late to go out, place not allowed, guardian not verified, something else). Give the real list.
- **W7.** After Ask the request waits in the queue (drawn) or in its own Waiting list?
- **W8.** Call the guardian opens the phone dialer; the warden picks the call result afterwards. OK?
- **W9.** Videos are deleted after 30 days (Guardian G6), so "last 3" means the last 3 still kept. Keep a few reference clips longer? Privacy decision.
- **W10.** Search covers Queue, Out now and History. Add Escalated? Show first name with last 4 (drawn) or last 4 only?

## Assumption (9 Dec)
The no-results hint "try the last 4 digits" is assumed.

## Not drawn yet
History list and Me (kept from the first build, not redrawn); the Escalated "Call" and "Watch" results; Gate and Vendor screens. In the prototype the History tab opens the History detail directly because no list is drawn.

## Not verified
Nothing here was run in the SwiftUI app. Frames use stand-in fonts and a simplified canvas, not pixel-exact. Names, times and counts are sample data. The ring fill and up arrow are visual ideas with no code behind them yet.

## Branch and Claude Code prompt
Branch: `refactor/warden-priority-queue-and-guardian-compare` (never a `claude/...` branch).

```
Repo VeeraaVikash/MealLoop, SwiftUI, iOS 17. Create the branch refactor/warden-priority-queue-and-guardian-compare from the default branch (verify it first) and work only on it. Do not create or use any claude/... branch. Do not push to main.

Read first: DESIGN_HANDOFF.md, PROJECT_CONTEXT.md, and warden/README.md with the PNGs in warden/png/ (00 flow map, 01 to 18).

Scope: the Warden role only (tabs Queue, Out now, Escalated, History, plus a separate round Search button). Match the frames; do not add features and do not touch other roles.
1. Tab bar: four tabs in one capsule and a separate round search button to its right, on every tab. Remove the grey slider (demo states) button from release builds; keep it behind a debug flag.
2. Queue: filter pills All, Today, Tomorrow, Later; cards ordered by outing start time ascending, ties by time sent; each card shows rank, name and last 4 digits, day and time, and a ring for time left (decide-by is 2 hours before the outing; leave a TODO for W4). A request that moves up shows a small up arrow. Remove the long text rows.
3. Search: tapping the round button opens a search field above the keyboard; results show the student and where he is (Queue, Out now, History); tapping a result opens the screen for his state (Decide, Out now detail, History detail).
4. Decide: name, time and place, guardian video with one chip for the three checks, Compare past 3 (last 3 kept videos, with dates), Approve, Ask, No. Watch video opens the dark player with the sentence and checks.
5. Compare: today's video above the guardian's past answers. Same person returns to Decide. Looks different opens a sheet: Call the guardian (opens the dialer) or Send to senior warden; after the call a sheet asks Guardian confirmed, Not the guardian or No answer. No automatic matching; leave a TODO for W1.
6. Approve: confirm sheet then Approved. Ask: choose leave time, back-by time, place or something else, send to the guardian; the request stays in the queue until the guardian replies. No: reason required, shown to the student, then Rejected. Each result offers Next or Back to queue.
7. Out now: plain list, no black summary card; detail page with Call the guardian and Watch video. Escalated and History detail as drawn.
Rules: lime only on the backdrop disc and result discs; black primary buttons; status as words; text at least 12 pt; targets at least 44 pt; never show the full student name or number; compare is manual.
Reuse the existing tokens and components (MLColor, MLType, OrbitBackground, StaffHeader, StaffTabBar). Check the repository's icon mapping before choosing icons. Where the README lists an open decision (W1 to W10), keep the current behaviour and leave a clearly marked TODO, do not guess.
Build and run the Warden flow in the simulator, compare each screen with its PNG, and report what differs. Commit in small steps with messages like "refactor(warden): priority queue and search".
```
