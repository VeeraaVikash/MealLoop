# Figma prototype notes (updated 11 Dec 2026)

File `nzzTAm9YnJRSdKEeYUWUEb`, page `16 Redesign 9 Dec`. About 800 transparent hotspots named "Hotspot / ..." sit inside the frames, with no broken links (checked 11 Dec). Delete or edit them in the layers panel.

## Animation system (changed 11 Dec)
Before: forward screens used Move in from the wrong side and 13 Back buttons slid forward, so back felt like going deeper. Now:

| Interaction | Transition |
|---|---|
| Open a screen (list to detail, Next, Continue, Send) | Push, enters from the right, 0.35 s |
| A Back or Cancel tap that navigates by link | Push in the other direction, 0.35 s |
| Back arrows, sheet scrims, Close and Keep open | Figma "Back": plays the opening animation in reverse |
| Open a sheet | Move in from the bottom, 0.35 s |
| Tab bar, segments, chips, in-place result swaps | Dissolve, 0.12 s |

Easing is one custom curve everywhere, `cubic-bezier(0.32, 0.72, 0, 1)` (the iOS push and sheet feel). If a direction ever looks reversed on your device, flip LEFT and RIGHT on Push in one pass: the direction value is the only difference.

## Flow starting points (Figma "Flows" list)
Student · Start to Home · Admin · Sign in to More · Vendor · issues · Kitchen · start and close meal · Warden · decide a request · Warden · empty states · Warden · offline queue · Warden · search no results · Warden · change request · Guardian · sign in and approve · Guardian · ask to change · Guardian · camera off · Guardian · send failed · Guardian · code not matched · Guardian · out of tries · Pass Desk · check passes · Student · SOS saved offline · Student · feedback saved offline.

## Wired
**Student:** tab bars, back buttons, sheets, segment and chip switches, Community (Issues, News, Polls, info, comments, Me too, sending and failed), Entry QR, Crowd, Feedback (home rating row now opens the thank-you or the dish pick), Outings, Special pass, SOS (and Done on the offline frame), Spending, Notifications, Meal plan, sign in and out. Home Updates rows open Outings and the recheck sheets.

**Admin:** sign in, Today approve and answers, Results, Community issue review to vendor to fixed, Announcements, Polls, Menu, Rewards, More. **Vendor:** list, issue sheet, Will fix and Can't fix, Send reply, Sign out. **Kitchen:** Start now, Close meal sheet, Close meal confirm opens the Closed state, Reopen returns to live.

**Warden (new 11 Dec):** Queue row, Search, tabs, Decide (video, Compare, Approve, Ask, No), confirm and reason sheets, Compare (Same person, Looks different, Call, After the call), Approved, Asked and Rejected with Next or Back to queue, Out now and detail, Escalated, History detail, empty states with tab switching, and the Ask to change return path (`25` to `28`).

**Guardian (new 11 Dec):** sign in to code to activate to confirm to linked to request, Accept (record, recording, review, sent) or Reject, Withdraw sheet, Past answers, Approved with Ask to change, Out of tries. A small invisible tap on "Warden reviews" in Sent to the warden jumps to Approved, as a demo shortcut.

**Pass Desk (new 11 Dec):** Home before open (tap the clock card to go live), Student can't show a pass sheet, last 4 digits check, match or doesn't match, new pass request, Report a problem hub, Food short sheet, Open problems, Alerts, Me, tab bar.

**State frames:** loading, offline and error frames (A1 to A4, S1 to S4, Community 15 to 17, Admin Today 10 and 11) have working tab bars and Try again; Home tab opens the Student Home.

## Time steps (tap the status line to move on)
Outings (Sent, then Guardian said yes), Admin Today (Kitchen has not seen it, then Answers closed, then Lunch is being served).

## Not wired, by design
Warden: `20_queue_offline` and `21_search_no_results` are flow starting points (no way in from the queue); History tab opens the detail because no History list is drawn. Guardian: Withdraw approval has no result frame yet (not drawn), and the three error frames open as their own flows. Pass Desk: report rows "Can't check passes", "Crowd at the desk" and "Something else" have no frame. Student: Skip on the Home question, Meals tab "Meal plan" row (decision pending), the Sunday "Same plan" entry. Messages and Help (Guardian) are not drawn.
