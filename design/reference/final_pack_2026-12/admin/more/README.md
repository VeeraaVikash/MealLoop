# Admin · More

## Workflow
The last tab: pages the admin opens less often.
- Group 1: Weekly menu, Wednesday pass, Outings, Rewards, Spare food.
- Group 2: People and access, History, Sign out.

## What changed
- **Removed:** Votes (now Community > Polls), Announce to students (now Community > Announcements), Demo states (debug, not for release builds).
- Tab bar is Today, Community, Results, More, with no search button.
- Rewards and Weekly menu are updated in `admin/rewards` and `admin/menu`.

## Frames
- `01_more`

## Decisions open
- **O1.** Demo states is removed from release builds (keep it behind a debug flag). Confirm.
- Other rows (Outings, Spare food, Wednesday pass) are unchanged. Say if any should go.

## Claude Code prompt
```
Branch: create and work on refactor/admin-more-remove-votes-announce-demo

Remove the Votes, Announce to students and Demo states rows (and their screens) from the Admin
More page. Keep Demo states available behind a debug flag only. Match admin/more/.
Votes and Announce to students are replaced by Community > Polls and Announcements.
Rules: no dots or pills for status; lime never as text; primary buttons black with white text and lime only while pressed; text >= 12 pt; targets >= 44 pt; missing data is a dash, never zero; students are never named. Do not use auto-generated `claude/...` branch names. Commit in small steps and open a PR against main. Where the backend has no operation for a step, use the prototype backend and list it in the PR description.
```
