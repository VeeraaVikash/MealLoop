# Vendor · issues only (9 Dec 2026)

**Who:** the mess vendor. Decided 9 Dec: the Vendor role stays, scoped to **issues the admin sends them only**. The vendor never sees the headcount, forecast or any student data. The approved headcount goes to Kitchen Staff only.

**Sign in:** the same staff sign-in as the admin app. The account decides what opens (a vendor account opens Issues for you).

## Frames (`svg/` and `png/`)
- `01_issues_for_you`: Waiting for you and Replied. No tab bar. Sign out at the bottom.
- `02_issue_sheet`: tap a row. The admin's note, no student names, count of students who reported it. Will fix or Can't fix.
- `03_will_fix_sheet`: fix-by date, optional note, Send reply.
- `04_cant_fix_sheet`: reason (Recipe is fixed, Supplier issue, Not this week, Other), optional note, Send reply.
- `05_nothing_waiting`: empty state.

## Rules
- The reply reaches the admin at once. Students only hear what the admin posts. (Admin Community keeps "Log vendor reply" as a fallback; those frames are not changed yet.)
- No reply is the default; no extra button is drawn.
- Issues are sheets over the list, not separate pages.

## Open
- Admin Community frames 08 to 12 still describe "Send to vendor" as a note and "Log vendor reply". Change them to "reply appears automatically" once approved.
- SV1 to SV7 in `OPEN_DECISIONS.md`.
