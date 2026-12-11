> **Status 9 Dec:** the Meal plan page is designed (6 frames below) and lives in Figma page 16, section "Student · Meals" (frames 04 to 09). The Home hero "Change plan" link opens it. It was drawn earlier, wrongly archived as "old look", and restored on 9 Dec.

# Student · Meal plan

**Workflow in one line:** A page where a student sets which meals they will eat across the day-order cycle instead of answering each meal.

**Cross-links:** Prasad remark 4 and the day-order request. The spec below is the brief behind the frames.

**Suggested branch when building:** `feat/student-meal-plan` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
`04_plan_day`, `05_plan_all`, `06_plan_saved_offline`, `07_same_plan_sheet` (rebuilt over the current Home), `08_plan_not_published`, `09_plan_save_failed`.

**Prototype taps (Figma):** Home "Change plan" opens 04. In 04 and 05: Back, the All and Day 3 segments (04 and 05 swap), Save plan (returns). In 06, 08 and 09: Back; Try again on 09. In 07: Keep this plan, close and scrim return; Change plan opens 04. Nothing opens 07 yet (it is the Sunday-evening prompt). The current Meals frames have no "Meal plan" row, so Meals has no entry point.

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.3 Meal plan (new)

| Piece | Detail |
|---|---|
| Where | Hero "Change plan" link, the no-plan hero link, the You tab, the "Same plan next week?" sheet. One page, `MLScreen`, large title "Meal plan". |
| Entry point | Opens on today's day order. A segmented picker at the top: All, Day 1 to Day 5. |
| Day view | Date and "Today" chip. A 12-block strip of the student's hours (class, practical, lab) with brackets for breakfast and lunch and "Dinner after". Under it, three meal rows: name, time (mono), a line such as "Hours 6 and 7: practical", and a 44 pt dot to turn the meal on or off. |
| All view | A board: meals down the side, Day 1 to Day 5 across, a 44 pt dot per cell. Tapping a meal name sets every day. A second card for weekends and holidays (no day order): three dots. A summary line "9 of 15 meals this cycle". |
| Save | One pinned primary button "Save plan". Nothing is preselected for a new plan. |
| Timetable | No separate timetable screen. The strip uses the student's own slots if the timetable is connected, or the generic slots for the batch if not. [VERIFY] SRM sign-in for the timetable is unconfirmed (P60). Without it the strip must be labelled "Slots for Batch 1", not "Your classes". |
| Meal times | 7:30 to 9:00 AM, 12:30 to 2:00 PM, 7:30 PM are placeholders from the sample. Real times come from the mess. |
| Day orders | Source: the day-order calendar entered by the Admin. [DECISION] Admin or Super Admin enters it. If the next cycle is not published, the page says so and keeps the current plan. |
| Answer semantics | A planned meal is an I'm in or Skip answer. Any single meal can still be changed until 2 hours before it. Changes to the plan apply from the next meal whose cutoff has not passed. |
| Next cycle | On the last evening of a cycle, a sheet "Same plan for next week?" with Keep this plan and Change plan. No answer leaves the next cycle's meals unanswered (0 credits). |
| Offline | Plan stays on the phone, sheet says "Not saved yet". The kitchen does not count it until sent. |

## 6. Meal plan cases

| # | Case | What the student sees | Rule |
|---|---|---|---|
| 1 | No plan yet | Hero asks once; link "Or plan every meal at once" | Nothing preselected |
| 2 | Set the plan | Board or day view | Counts as I'm in / Skip per meal |
| 3 | Timetable not connected | Generic slots labelled for the batch | Plan works without it |
| 4 | Timetable connected, failed, removed | Own slots; failure falls back to 3 | [VERIFY] SRM allows it |
| 5 | Meal in plan | "You're in. From your plan" | QR never locked |
| 6 | Meal out of plan | "Skipping" | |
| 7 | One-off change | "Change this meal" until 2 h before | Plan unchanged |
| 8 | Cutoff passed | Dashed dot | QR still works |
| 9 | Edit plan mid-cycle | Dashed meals are closed | Applies from next open meal |
| 10 | Weekend or holiday | Separate card | No day order that day |
| 11 | Calendar changes (a Saturday runs as Day 3) | One notice | Plan follows the day order |
| 12 | Next cycle not published | "Not published yet" | Keep current plan |
| 13 | Prompt for next week | Keep or Change | |
| 14 | No answer to the prompt | Meals stay unanswered | 0 credits |
| 15 | Notifications off | In-app prompt on Home | |
| 16 | Offline save | "Not saved yet" sheet | Kitchen does not count it |
| 17 | Save fails, or a meal closed meanwhile | Error with retry; closed meals dashed | |
| 18 | Outing pass | Next-meal question | Latest answer wins |
| 19 | Special pass day | Ticket row | Plan unaffected |
| 20 | Penalty | Only for a verified no-show | Scanner fault or approved correction cancels |
| 21 | Admin | Planned answers count as replies in the forecast | [DECISION] confirm |

---
