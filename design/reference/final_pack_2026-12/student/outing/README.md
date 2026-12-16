# Student · Outing pass

**Workflow in one line:** The student requests an outing, the guardian and then the warden approve, the student answers "will you come for the next meal", then uses the pass at the gate.

**Cross-links:** Guardian approval can use an App Clip (Prasad remark 1). Warden and Gate Security screens are separate.

**Suggested branch when building:** `feat/student-outing-pass-flow` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_outings_list`
- `02_new_outing`
- `03_status_waiting_guardian`
- `04_status_waiting_warden`
- `05_approved_dinner_question`
- `06_approved_dinner_answered`
- `07_pass_ready_to_leave`
- `08_pass_out`
- `09_pass_back_done`
- `10_not_approved`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.4 Outing pass: request, status, approval, gate [CONFIRMED: the meal question when the pass is created, and the lighter pages; screens SUGGESTION]

Frames: `outing/` in the SVG pack (10 frames). The "Today" column comes from the owner's screenshots of the build (Outings, New outing, Sent, Wednesday outing). The outing view files in `Features/Student/Outing` were not read. [VERIFY] before building.

The owner's points, all [CONFIRMED]:
1. Once the outing pass is created, ask the student whether they take the upcoming meal.
2. The New outing page has too much black: the "What happens next" card is redrawn light.
3. The Sent page and the status page repeat each other, and the second black card is redundant.
4. Optimise the workflow.

| Step | Today (screenshots) | New |
|---|---|---|
| Outings list | A page "Outings", the button "New outing", an empty card "No outings yet", or one row with a black ring thumbnail. | Same title and button. "Now" holds the current outing: a light row with a walking icon, title, date and time, and a status as a dot plus words (lime dot with ink outline while waiting). "Earlier" lists past outings with plain statuses (Done, The warden said no). The ring thumbnail is gone. Earlier rows in the frames are illustrative. |
| New outing | Date strip, "Out between" slider, destination, four reason chips, a black "What happens next" card with three steps, a disabled button "Send to guardian". | Same fields. The black card becomes one light card: a three-dot line (Guardian, Warden, Pass; the first dot is lime) and "Your guardian says yes, then the warden. Nothing is approved by waiting." |
| After sending | A separate "Sent" page with a black ring card and a second black "What happens next" card, then a button "See your request". | [CONFIRMED] No Sent page. Sending opens the status page directly. The workflow is Outings, New outing, status (three screens instead of five). |
| Status | A black card with a progress ring and a second black card repeating the three steps, then "Need to change something? Editing asks your guardian again." and "Cancel request". | A frameless orbit ring on the page, the same language as Credits. The page title is the outing ("Wednesday outing"), the subtitle holds the time of the last step. Four nodes: Sent, Guardian, Warden, Pass. The ink arc covers finished steps, a lime dot with an ink outline marks the current one, hairline rings surround the dial, the centre says who has the request ("Guardian / has your request", "Warden / is deciding"). A light card shows date, time (mono), reason tag and destination. "Edit" and "Cancel request" are buttons pinned above the tab bar. Editing asks the guardian again. |
| Approved | Not seen. | The page opens on the approval. Line: "Approved by your guardian and the warden". [CONFIRMED] The meal question comes first: "Dinner today? You'll be out 4-9 PM. Dinner is at 7:30 PM." with I'm in and Skip. Under it a white outing ticket (time in mono, tear line, name, "Show pass"), a line "Show this pass at the gate when you leave and when you come back.", and "Cancel outing" pinned at the bottom. |
| After the answer | | The question becomes one row: "Dinner · 7:30 PM", a status ("Skipped · +5 credits" or "I'm in"), "You can change this until 5:30 PM." and "Change". The answer is the student's own, applied at once, and the latest answer wins over the plan. Home follows it. |
| Pass at the gate: ready | Not seen. | "Show pass" opens a page with "Ready to leave", a large code, name and "Signed by the warden" with the time, and tiles Leave from, Back by and Dinner. |
| Pass: out | Not seen. | After the gate scans the exit, the page changes by itself: "Left at 4:12 PM", "Back by 9:00 PM" with the time left in mono, a smaller code for the return, tiles Left and Dinner. The wording is "Left at", never "absent". |
| Pass: back | Not seen. | After the return scan: a lime check, "Back at 8:41 PM", "Outing done. This pass is closed.", tiles Left and Back, and the request card. The outing moves to Earlier. |
| Not approved | Not seen. | The ring stops at the node that said no (an ink cross), the title reads "The warden said no" (or "Your guardian said no"), the centre says "Not approved / No pass was made". An optional "From the warden" note. "Ask again" reopens the form with the same details; "Close". |

Rules for the build:
- The meal question is asked only for meals that fall inside the outing or come right after it, one row per meal when there are several. Answers close at the usual cutoff (2 hours before the meal); if the pass is created after it, the row reads "Answers for dinner are closed" and nothing is asked.
- Credits follow the existing rule: only I'm in and Skip count (+5 for Skip). A missing scan never proves anything: the pass says "Left at" and "Back at" only when a scan was recorded.
- Native navigation bar and `TabView`; the status ring is drawn in SwiftUI (`Circle().trim`), the same component as the Credits dial. Status is a dot plus words, never colour alone. No text below 12 pt, targets at least 44 pt.
- Home gets an Updates row "Outing approved · Dinner today?" that opens the approved page (see 3.5). [DECISION] 41.
