> **Status 9 Dec (newer than the spec below):** Updates is a flat list ("See all 3"); the hero link reads "Change answer" (not "Change this meal"); the next meal after lunch is a quiet line ("Dinner · 7:30 PM · You're in"); "Hold: pass" chip on pass days. Frames in `svg/` and `png/` are the latest.

# Student · Home

**Workflow in one line:** The student starts the day here: one hero answers the next meal (or says "You're in"), then outing line, updates, rating, special pass and crowd.

**Cross-links:** Admin link: none.

**Suggested branch when building:** `feat/student-home-slim-hero-and-cases` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_home_lunch_in_plan`
- `02_home_lunch_question`
- `03_home_after_lunch_rating`
- `04_home_outing_day`
- `05_home_pass_day_hold_ready`
- `06_home_after_dinner_planned`
- `07_home_after_dinner_not_planned`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.2 Home

| Piece | Today on `main` | New |
|---|---|---|
| Order of cards | Hero, rating card, answer row, special pass, crowd row, recheck row. | Hero, outing line (only while an outing is active), updates row, rating card, next-meal row, special pass (pass days only), crowd row (always). |
| Hero when unanswered | Eyebrow, "Not answered" dashed chip, title "<Meal> today?", detail, three buttons: I'm in (lime), Skip (outline), Entry QR (cream). | Only when no plan covers the meal. [CONFIRMED] No chip and no eyebrow: title "Lunch today?", one detail line "Answer until 10:00 AM · Main Mess", then the same three buttons. One extra line under them: "Or plan every meal at once" (opens Meal plan). |
| Hero when a plan covers the meal | Not applicable. | No question. [CONFIRMED] No "I'm in" chip and no "Lunch · until 2:00 PM" eyebrow, because the title already says it (about 50 pt shorter). Title "You're in for lunch". Detail "Until 2:00 PM · Main Mess". One cream "Show entry QR" button. A meal the plan skips reads "Skipping lunch", no chip, QR still available. |
| Hero links | Answer changes through the answer row's Change button. | Two quiet links under the QR button: "Change this meal" (existing answer page, this meal only) and "Change plan" (Meal plan page). |
| Cutoff passed, no answer | Hero shows "Answers close at <time>" text and the QR button; answer row shows a dashed Closed button. | Unchanged. |
| Next-meal row (`StudentAnswerRow`) | Icon, title, detail, and an Answer / Change / dashed Closed button. | If a plan covers that meal: a quiet status row (name, time, "You're in · plan"), no button. If not: unchanged. |
| Special pass (`StudentTicketRow`) | Notched ticket row, shown only when `extras.pass` exists (the day it applies). Status Open, Used or Closed. | [CONFIRMED] No separate row. On pass days the hero's button row becomes the QR button plus a "Hold: pass" button (iteration B). Section 3.10. |
| Crowd row (`StudentCrowdRow`) | Shown in the loaded state. Offline shows "unavailable". Not shown in the Empty and Error states. Tapping it pushes the Crowd page. | Shown in every state, including Empty, Error, Loading and holidays. See section 5. Detail always says "Estimate". Tapping it opens the Crowd sheet (section 3.8), not a page. |
| Rating card (`StudentHowWasCard`) | Shown when the hero is "next meal" and the last closed meal is unrated. Title, Good, Not good, Skip for now. Tall. | One compact row, about 76 pt: "How was lunch?" with two buttons, Good and Not good. "Skip for now" moves to the swipe action, the same gesture as swipe-to-remind. Good: no sheet; the row turns into a lime check, "Thank you for the feedback" and "Lunch noted as good", then clears after a few seconds. Not good: opens the dish sheet directly (section 3.9). [DECISION] show only to students with a recorded entry for that meal. |
| Recheck row (`StudentRecheckRow`) | Separate row under the crowd row. | Folded into the single updates row. |
| Updates row | Does not exist. The bell opens the notifications page. | One row: dot, latest update, count of others, "Open". Opens the notifications page. Items: report status, feedback follow-up, outing pass status. Opened items stop counting. [DECISION] rows clear when opened, or stay until dismissed. |
| Plan row | Does not exist. | No separate row. The plan link lives in the hero. |
| Offline | Banner "saved at <time>". Answer row and pass dimmed to 50 percent and disabled. Crowd nil. | Same, plus the plan link disabled. Updates row dimmed. |
| Loading | Four grey blocks: hero 214, two rows 72, one 103, and a text line. | Same shape. The crowd block stays. |
| Empty | Empty card "no meals". | Empty card plus the crowd row ("No meals today"). |

### 3.5 Updates row, in detail

| Item | Source | Copy |
|---|---|---|
| Outing pass | Outing status change | "Outing approved" / "Dinner today? You'll be out 4-9 PM." (opens the approved page, 3.4). Not approved: "The warden said no" / "Ask again." |
| Report | Report or SOS status | "Your report on the curd" / "Kitchen marked it fixed. Is it better?" (never "fixed" alone) |
| Feedback | Follow-up on own feedback | Existing recheck wording. [VERIFY] the two different re-check questions in code (Better/Same and Yes better/Still bad/Didn't try it); merge into one three-answer sheet as asked on 15 Nov. |
| Count | | "See all 3" opens the notifications page (the bell). |

[VERIFY] The code confirms only the recheck row and the notifications page. Whether report and outing statuses are exposed as Home updates is not confirmed. The prompt must tell Claude Code to check first and mark any status that is not available as pending.

### 3.12 After the last meal of the day (case 8)

Frames: `home/06` and `home/07`.

| Piece | Behaviour |
|---|---|
| Hero | Tomorrow's first meal. Planned: "You're in for breakfast / Tomorrow, 7:30 AM · Main Mess" with the QR button and change links. Not planned: "Breakfast tomorrow? / Answer until 5:30 AM · Main Mess" with I'm in, Skip and the QR button. [VERIFY] 7:30 AM is from the crowd row copy, and 5:30 AM is that time minus the 2-hour rule. |
| Rating row | "How was dinner?" stays until dinner is rated or skipped. Whether it shows to students without a recorded entry is still [DECISION]. |
| Crowd row | "Closed now / Breakfast opens 7:30 AM". The Crowd sheet shows dinner's final chart with the title "Closed". |
| Pass | Not shown (the pass window is 12-2 PM). |
| Entry QR page opened from this hero | [DECISION] show tomorrow's QR as usual (the scanner rejects it while the mess is closed), or show only "Breakfast opens tomorrow at 7:30 AM". |

## 4. Home: which cards show in which case

Legend: yes = shown, no = not shown, cond = shown only if the condition holds.

Cards: Hero (with the pass button on pass days), Next-meal row, Outing line, Updates row, Rating, Crowd. The separate Special pass row no longer exists.

| # | Case | Hero | Next-meal row | Pass | Outing line | Updates | Rating | Crowd |
|---|---|---|---|---|---|---|---|---|
| 1 | Mess closed, before the first meal | yes ("Mess opens at ...", QR) | cond (if the following meal needs an answer) | cond (pass day) | cond | cond | no | yes (Closed) |
| 2 | Meal open, no plan, unanswered | yes (question) | cond (next meal row) | cond | cond | cond | no | yes (live) |
| 3 | Meal open, plan covers it | yes (answered, from plan) | yes (quiet, if the next meal is in plan) | cond | cond | cond | no | yes (live) |
| 4 | Meal open, answered by hand | yes (answered) | cond | cond | cond | cond | no | yes (live) |
| 5 | Cutoff passed, no answer | yes ("Answers closed", QR) | yes (dashed Closed) | cond | cond | cond | no | yes |
| 6 | Between meals, last meal unrated | yes (next meal) | no (hero is the next meal) | cond | cond | cond | yes (compact) | yes |
| 7 | Between meals, last meal rated or skipped | yes (next meal) | no | cond | cond | cond | no | yes |
| 8 | After the last meal of the day | yes (tomorrow's first meal) | no | no | cond | cond | cond (if unrated) | yes (Closed for today) |
| 9 | Special pass day (Wednesday) | per time of day, with the hold button (ready, active, used, closed) | per case | no (it is in the hero) | cond | cond | per case | yes |
| 10 | Not a pass day | per case | per case | no | cond | cond | per case | yes |
| 11 | Outing requested, waiting for guardian or warden | unchanged | unchanged | cond | yes ("Outing requested, waiting for guardian") | yes when status changes | per case | yes |
| 12 | Outing pass ready, student still at hostel | unchanged | unchanged | cond | yes ("Outing today, pass ready, back by 6:00 PM") | yes ("approved") | per case | yes |
| 13 | Student is out (gate exit recorded) | next meal, QR available for return | cond (if next meal needs answer) | cond | yes ("Out until 6:00 PM") | cond | no (no entry recorded) | yes |
| 14 | Outing finished (returned) | unchanged | unchanged | cond | no | yes ("Returned 5:48 PM") | per case | yes |
| 15 | Outing rejected | unchanged | unchanged | cond | no | yes ("Not approved, reason") | per case | yes |
| 16 | Weekend or holiday, plan has weekend meals | per case | per case | cond | cond | cond | per case | yes |
| 17 | Holiday, no meals | Empty card | no | no | cond | cond | no | yes ("No meals today") |
| 18 | Last evening of a cycle | per case + sheet "Same plan for next week?" | per case | cond | cond | cond | per case | yes |
| 19 | Offline | yes (saved QR works), banner | dimmed, disabled | dimmed | dimmed | dimmed | no | yes ("Can't check offline") |
| 20 | Loading | skeleton | skeleton | skeleton | no | no | no | skeleton |
| 21 | Load failed | error card with Retry; QR fallback button | no | no | no | no | no | yes ("Crowd unavailable") |

Notes:
- The outing line is a new quiet row. The repository spec says outings live under You and in their own flow, so a Home line is [DECISION].
- Rating: whether it appears for students who did not enter is [DECISION]; the table assumes only students with a recorded entry.
- "Updates" is hidden when it has nothing to show. It never shows a zero.

---
