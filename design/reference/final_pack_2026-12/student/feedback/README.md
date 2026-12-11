# Student · Feedback

**Workflow in one line:** Rate the meal on Home: Good ends in one tap; Not good picks the dish and the problem; My feedback shows status and "Is it better?".

**Cross-links:** Admin link: Not good reports are grouped by the AI into issues the admin reviews (`admin/community/issues`). "Kitchen marked it fixed. Is it better?" is the student side of Mark fixed and the 7-day check.

**Suggested branch when building:** `feat/student-feedback-flow-and-my-feedback` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_feedback_home_rating_row`
- `02_feedback_good_thanks`
- `03_feedback_which_dish`
- `04_feedback_dish_1_dry_curry`
- `05_feedback_dish_2_rice`
- `06_feedback_thank_you`
- `06b_feedback_thank_you_animated`
- `07_feedback_saved_offline`
- `08_my_feedback_rating_row`
- `09_my_feedback_good_thanks`
- `10_my_feedback_after_sending`
- `11_my_feedback_recheck_sheet`
- `14_my_feedback_recheck_sheet_curd` (same sheet titled "Curd · Too sour"; opens from the Home Updates row "Your report on the curd")
- `12_my_feedback_empty`
- `13_my_feedback_offline_saved`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.9 Feedback flow (Good and Not good) [CONFIRMED shape, wording SUGGESTION]

Frames: `feedback/` in the SVG pack. Sheets fit their content (no empty space); the "How was lunch?" page behind the dish sheet is dropped. [VERIFY] nothing else routes to that page before it is removed.

| Step | What the student sees |
|---|---|
| Good | No sheet. The Home row changes in place to a lime check, "Thank you for the feedback", "Lunch noted as good", then clears after a few seconds. No dish step. |
| Not good: Which dish? | Sheet opened straight from the row. "Most reported today" card (for example "Sambar · Too salty", "6 students said this") with a one-tap "Me too". Below it, "Or pick the dishes": multi-select tiles and "More dishes". Pinned button "Next · N dishes". One line: "Waiting, cleanliness, staff: use Community." |
| One screen per dish | Title is the dish, counter "1 of 2". Six problem chips that fit the food. Below them a "how bad" question and three words that change with the problem. Optional note. Button "Next dish", and "Send" on the last dish. Back returns to the previous dish. "Quite" stays preselected, as in the current build. |
| Privacy line | "The kitchen sees the dish, the problem and how bad. Never your name." and a quiet "Something unsafe? Use SOS" link (changed from "Unsafe or unwell?" because SOS no longer has an "unwell" reason, see 3.14). |
| Thank you | Lime disc pops in, the check draws, one ring expands once and fades, then the text rises in. Success haptic. A Done button closes it. With Reduce Motion: the finished check, no ring. The copy names no credits and says nothing was fixed. Animated version: `06b_feedback_thank_you_animated.svg` (open it in a browser). |
| Offline | "Saved for later / It will send when you're back online. You can see it in My feedback." Clock icon, no check, no animation. |

Problem sets by dish type [SUGGESTION, except the Sambar and Milk sets, which are the repository's]:

| Dish type | Problems |
|---|---|
| Gravy, dal, sambar | Too salty, Too spicy, Too watery, Too sour, Cold, Too little |
| Dry curry, poriyal, fry | Too salty, Too oily, Undercooked, Stale, Cold, Too little |
| Rice, pulao | Mushy, Undercooked, Too spicy, Stale, Cold, Too little |
| Bread | Hard, Raw, Too oily, Burnt, Cold, Too little |
| Curd, buttermilk, milk | Too sour, Watery, Not fresh, Warm, Too little |
| Sweet | Too sweet, Not sweet, Stale, Hard, Too little |

"How bad" words (display only; the stored severity stays the three-level `DishFeedbackSeverity`, so admin lines such as "How bad: quite (5), very (1)" do not change):

| Problem | Question | Labels |
|---|---|---|
| Salty, spicy, oily, sour, sweet | "How salty?" and so on | A bit, Quite, Very |
| Cold | How cold? | Lukewarm, Cold, Ice cold |
| Hard | How hard? | A bit firm, Hard, Rock hard |
| Undercooked, raw | How raw? | A bit raw, Half raw, Raw |
| Stale, Not fresh | How off was it? | A bit off, Smelled off, Inedible |
| Too little | How much less? | A bit less, About half, Hardly any |

Fit with the repository (`DemoDishFeedback.swift`): per-dish problem sets exist only for sambar, pongal, millet idli, omelet and milk; every other dish falls back to a generic six (Too salty, Too spicy, Hard, Stale, Cold, Too little). A submission is one dish with one problem. So a two-dish flow sends two submissions, and a second problem on the same dish is not possible without a model change.

### 3.15 My feedback page [CONFIRMED: rating row like Home; the rest SUGGESTION]

Frames in `feedback/`: `08_my_feedback_rating_row`, `09_my_feedback_good_thanks`, `10_my_feedback_after_sending`, `11_my_feedback_recheck_sheet`, `12_my_feedback_empty`, `13_my_feedback_offline_saved`. The flow itself reuses frames `02` to `07` (the Home feedback sheets). "Today" is from the owner's screenshot.

| Piece | Today (screenshot) | New |
|---|---|---|
| Rate a dish | A black card "Rate a dish / Tell us how lunch was." with a lime thumb icon that opens a separate page. | [CONFIRMED] Removed. The top of the page is the same row as on Home: "How was lunch?" with Good and Not good. No separate page. |
| Good | | The row turns into the thank-you in place (lime check, "Thank you for the feedback", "Lunch noted as good"), exactly as on Home, then clears. No dish step. |
| Not good | | Opens the same "Which dish?" sheet as on Home (3.9) straight from the row: pick dishes, one screen per dish (problem, how bad, optional note), then the thank-you sheet. |
| After sending | | The rating row is gone (frame 10). The new reports sit at the top of "Your feedback" as "Reported · Today 1:20 PM" with the first segment filled. |
| No meal to rate | | The row is not shown (nothing is rated twice, and nothing is invented). [DECISION] 44: which meal the row asks about and for how long after the meal. |
| Your feedback | A heading and cards with the dish and problem, "Reported · Wed 14 Aug" or "Fixed · Thu 8 Aug", and a three-segment bar. | Light cards, ink segments for the stage reached (Reported, Seen by the kitchen, Fixed). |
| Fixed item | The build has two different recheck questions. | [SUGGESTION] A fixed item gets a small outlined button "Is it better?" on the right of its title. It opens one sheet (frame 11) with the dish and problem as the title, "The kitchen marked it fixed. Is it better?", and three equal rows: Yes, better / Still bad / Didn't try it. This merges the two questions into one, as asked on 15 Nov. |
| Nothing reported yet | | Frame 12: dashed card (the data does not exist yet) with a message icon, "Nothing reported yet" and "Your reports and the kitchen's answers show up here." The rating row still shows above it if there is a meal to rate. |
| Offline | | Frame 13: a report sent without a connection shows "Saved on your phone · sends when online" with a clock and no progress bar, until it sends. It then becomes a normal "Reported" card. Same save-and-send-later behaviour as frame 07. |

Recheck answers (frame 11):

| Answer | Sub line in the frame | What it does [DECISION] 45 |
|---|---|---|
| Yes, better | Closes this report | The item stays Fixed and the button goes away. |
| Still bad | Sends it to the kitchen again | The item goes back to Reported and the kitchen sees it again. |
| Didn't try it | Asks you again later | The button stays; ask again at the next time that dish is served. |

- The row and the Home row are the same component, so the rules in 3.9 apply to both. The sheets are the same sheets, so there is nothing new to build for Good, Not good, dish pages or the thank-you.
- The recheck sheet follows the sheet rules in section 1: fitted height, close button, three rows of at least 56 pt, no lime.
- A list longer than the screen scrolls under the floating tab bar; the frames only draw the cards that fit.
- The list rows in the frames are illustrative; only the Sambar and dish names from the screenshot and the repository sets are known. [VERIFY]
- The recheck sheet, the empty page and the offline state are new; the build has none of them in the same form. [VERIFY] against the My feedback view file before building.


---
