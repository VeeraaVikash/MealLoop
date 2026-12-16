# Student · Community (9 Dec 2026)

**Workflow in one line:** One page with three segments, Issues, News and Polls. Issues are what students want fixed; News is what the admin sends; Polls are quick anonymous votes.

Figma: page `16 Redesign 9 Dec`, section "Student · Community (9 Dec)". Old looks are in the Archive section of that page.

## Frames (`svg/` and `png/`)
- `01_community_open`, `02_community_fixed` (Open and Fixed toggle), `03_community_backed` (after Me too, with Undo), `04_community_info_sheet` (how Community works, opened from the info button), `05_community_empty`
- `11_issue_detail` (tap an issue card: timeline and Comments row), `12_comments_sheet` (anonymous to students, text visible to the team), `13_me_too_sending`, `14_me_too_failed` (Try again)
- `15_loading`, `16_offline` (saved copy, Me too disabled), `17_hidden_issue` (an issue the admin hid for breaking a community rule; only the student and the team see it)
- `06_news_list` (Important marker, newest first), `07_news_empty`
- `08_polls_vote` (one vote, cannot be changed), `09_polls_results` (percentages after voting, past polls), `10_polls_none`

## Not drawn (on purpose)
Loading and Offline for News and Polls.

## Assumptions to confirm
- Students can post comments; comments are anonymous to students and visible to the team. "Hidden" means the admin hid the issue for breaking a rule.
- Backed, Info sheet and Empty frames were drawn without separate approval.
- News: Important marker; items stay as a list. Polls: vote once, no changing, past polls shown as a short list.
- The info button sits top right on every Community frame.
- Spending keeps the bar chart (owner: "old is better").
