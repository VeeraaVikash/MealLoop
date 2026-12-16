# Admin · Rewards and credit rules (More > Rewards)

## Workflow
1. More > Rewards opens the catalogue: pilot budget, the list of rewards, **Add a reward**. Segments: Catalogue, Redemptions. Chip: **Rules**.
2. **Edit a reward:** tap a reward row. The Edit reward sheet has the name, a horizontal ruler for the credit cost (scroll sideways, 10 to 500 in steps of 10), **Save changes** and **Delete reward**. Students who already redeemed it keep it. (The trash icon on the row is removed so one tap cannot delete.)
3. **Add a reward:** the same sheet with an empty name. Save is enabled when there is a name. Students see it as soon as it is saved.
4. **Credit rules:** tap **Rules**. The sheet lists the current rules from the student "How points work" sheet: Starting credits 20; Vote Yes and attend +5; Vote Yes and miss -3; Don't vote -2; Vote Skip and attend -2; Vote Skip and skip +2.
5. Tap a rule to change it with a ruler from -10 to +10 (default shown). **Save rule.** Changes start from the next meal; past meals keep the old rules; every change is saved in History. **Reset to defaults** restores the student-page values.

## What changed
- Tapping a reward opens an edit sheet. The credit cost is a horizontal ruler, not a typed field.
- New: the Rules editor (the student credit system is now the base, and the admin can change it).
- The black budget card is now white with a ring (black cards were too heavy).
- The student "How points work" sheet and the credit logic must read these values instead of hard-coding them.

## Frames (`svg/` and `png/`)
- `01_rewards_catalogue`
- `02_edit_reward_sheet`
- `03_add_reward_sheet`
- `04_credit_rules_sheet`
- `05_edit_one_rule_sheet`

## Rules applied (from `design_system/README.md`)
Orbit backdrop; lime only on the disc, a switch that is on, and a button while pressed; primary buttons black; status as plain bold words (no dots, no pills); mono type only for numbers and times; text at least 12 pt; targets at least 44 pt; missing data is a dash, never zero; students are never named.

## Decisions open
- **R1.** The student page deducts for "Don't vote" and "Yes and miss". The project docs say Not sure and No response earn nothing. Prasad's remark that a wrong regular answer should cost a lot points to penalties. Confirm the penalties.
- **R2.** Who can edit rules: Admin only, or also Super Admin?
- **R3.** Add a rule for regulars who answer for a day or week and are wrong? Not drawn.
- **R4.** Rules apply from the next meal. Confirm.
- **R5.** Ruler ranges (10 to 500 credits; -10 to +10 per rule) are suggestions.

## Not drawn yet
Redemptions segment, an empty catalogue, a rule-change history view, and a confirmation before Delete reward.

## Not verified
Rewards, budget (Rs 2,370 of Rs 5,000) and counts are sample data. The Rewards screen source was not read; frames follow the owner's screenshots.

## Claude Code prompt
```
Branch: create and work on feat/admin-rewards-edit-ruler-and-credit-rules

Admin Rewards (SwiftUI, iOS 17). Match admin/rewards/ (01 to 05).
1. Catalogue: rows open an Edit reward sheet (name, credits, Save changes, Delete reward).
   Remove the trash icon from rows. Budget card is light (white card with a ring).
2. Credits it costs is a horizontal ruler (10 to 500 in steps of 10) with the value shown large.
   Use it in Add a reward and Edit reward. Native sensory feedback on each tick if possible.
3. Rules chip opens a Credit rules sheet listing the rules from the student How points work
   sheet (starting credits and the five answer outcomes). Tapping one opens an Edit one rule
   sheet with a -10 to +10 ruler, default shown, Save rule. Reset to defaults. Changes apply
   from the next meal and are written to History.
4. The student How points work sheet and the credit calculation must read these values.
Rules: no dots or pills for status; lime never as text; primary buttons black with white text and lime only while pressed; text >= 12 pt; targets >= 44 pt; missing data is a dash, never zero; students are never named. Do not use auto-generated `claude/...` branch names. Commit in small steps and open a PR against main. Where the backend has no operation for a step, use the prototype backend and list it in the PR description.
```
