# Admin (admin) app

Tabs: **Today, Community, Results, More.** One full-width glass tab bar; no search button; no Students tab.

| Folder | What it covers | Frames |
|---|---|---|
| `today/` | Approve the headcount, answers sheet, SOS alert | 9 |
| `community/` | Issues (12), Announcements (4), Polls (4): review, vendor, fixed, send, poll. Older 8 Dec drafts are in `community/_old_8dec/` | 20 |
| `menu/` | Semester upload, weekly edit, today's change | 14 |
| `rewards/` | Reward catalogue, edit, credit rules | 5 |
| `more/` | More, Outings, Wednesday pass, Spare food, People and access, History, Sign out | 8 |
| `results/` | Meals, Actions, Reports, weekly report, share | 9 |
| `start/` | Sign in, forgot password | 2 |

Each folder has a README with the workflow, what changed, the frames, open decisions, what is not verified, and a Claude Code prompt with a descriptive branch name.

**Build order:** `today/` (it removes the old tab bar and Students tab) then `more/`, `community/`, `menu/`, `rewards/`.
