# Student · SOS

**Workflow in one line:** Report an urgent problem in a few taps. It goes to the admin and mess staff at once.

**Cross-links:** Admin link: arrives on Today as an SOS banner and the first row in Needs you (`admin/today`, frame 07). Urgent hygiene or safety never goes through Community review.

**Suggested branch when building:** `feat/student-sos-simple-flow` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_sos_page`
- `02_sos_dishes_sheet`
- `03_sos_camera`
- `04_sos_review`
- `05_sos_sent`
- `06_sos_kind_sheet_photo`
- `07_sos_kind_sheet_gas`
- `08_sos_sent_urgent`
- `09_sos_kind_sheet_other`
- `10_sos_review_no_photo`
- `11_sos_camera_off_sheet`
- `12_sos_saved_offline`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.14 SOS [CONFIRMED: the five points below; screens SUGGESTION]

Frames: `sos/` in the SVG pack (12 frames). The "Today" column comes from the owner's screenshots of the build; the SOS view files were not read. [VERIFY] against them before building.

The owner's five points, all [CONFIRMED]:
1. Remove "I feel unwell after eating".
2. Make the flow very simple.
3. The dish list depends on the menu and the time.
4. More than one dish can be chosen.
5. The first three reasons take a photo with the location. The last option changes with what the student reports.

| Piece | Today (screenshots) | New |
|---|---|---|
| Page | "SOS", "What's wrong? Pick one." Five reasons, one shown selected in black with a lime check, an info button, a bottom button "Next: take a photo" and a footer line. | Four reasons: Found something in my food, Looks bad, Smells bad, Another safety problem. Each row is taller with a one-line hint (hair, insect, stone, plastic / colour, texture, stale / sour, rotten, off / hygiene, pests, gas, floor) [SUGGESTION: the hint wording]. No selected state and no bottom button: tapping a row opens its sheet. The notice "The admin and mess staff are told once it sends." sits in a card at the bottom. The info button stays. |
| Food reasons: dishes | A sheet "Which dish?" with single-select chips and the note "A photo is required for this reason." | A fitted sheet titled with the reason. "Which dishes?" with the meal and time on the right (for example "Lunch · 1:12 PM"). Multi-select chips from the menu of the meal being served, plus "Not on this list". The button "Take photo" stays off until one chip is picked. Under the chips: "Next, a photo. Your location is added to it." |
| Which meal's menu | Not shown. | The meal being served now. Between meals, the most recent meal. [DECISION] 32: how long after a meal ends it stays the default, and whether an "other meal" switch is needed. With no menu available, only "Not on this list" is shown. |
| Photo | A separate step after the sheet. | The camera opens straight from the sheet. Live camera only, no gallery. Place and time are stamped on the photo ("Main Mess · Lunch · 14 Aug, 1:12 PM"). |
| Review | A review step with a long form. | One screen: the photo, the problem as a headline, dish chips, place and sender ("You ••0238"). "Retake photo" and "Send SOS". Nothing else to fill in. |
| Sent | Not seen. | Lime check, "SOS sent", "The admin and mess staff have been told.", "You'll see updates on Home.", a card showing what was sent (problem, dishes, time, place) and Done. Home shows the SOS with its status until it is closed. |
| Another safety problem | An "Other problem" sheet with chips, an optional note, "Sent with your SOS: Location, You", a toggle "I need help now" and "Next: review". | A sheet "What kind?" whose rest depends on the choice. Dirty plates or utensils, Insects or pests, Slippery floor: "Take photo", then the camera and the review, as for food. Gas or burning smell: no photo (a smell cannot be photographed); "I need help now" is on by default; the button is "Send SOS" and it goes straight to the sent screen with an "Urgent" status. Something else: a note is required ("What did you see?"), the photo is optional ("Add a photo (optional)"), the button is "Send SOS". With no photo the review shows the note first and a "No photo added" block with "Add photo". |
| Feeling unwell | A reason with meal, symptoms, when and where. | Removed [CONFIRMED]. Nothing replaces it on the page. [DECISION] 34: whether to add a line saying where an ill student should go. This needs the warden rule or number, which is not known. |

Failure cases [SUGGESTION]:
- Camera not allowed: a fitted sheet "Camera is off" with "Open Settings" and "Send without photo". Staff see that no photo was added. [DECISION] 30. Without this, a student with a denied camera could not report at all.
- Location off: the mess name is used; the exact location is not attached. [DECISION] 31 covers what staff see.
- No signal: "Saved on your phone", "No signal. Your SOS will send when you're back online.", "If it's urgent, tell the mess staff in person." The card shows "Not sent yet" and the report is sent later with its original time. [DECISION] 35: this is a new rule, since offline QR scans are never recorded. Home shows "Not sent yet" until it goes out.

Rules for the build:
- Native sheets with fitted height (`.presentationDetents` with a measured height), `PhotosPicker` is not used. The camera is a live capture only.
- A photo is stamped with the place and time at capture and cannot be edited afterwards.
- Reasons, kinds and chips are plain buttons with at least a 44 pt target. No text below 12 pt. Status is a dot and words (Urgent, Not sent yet), never colour alone.
- "I need help now" is the only urgency flag. Nothing else escalates automatically.
- Consequence for 3.9: the feedback sheets' footer link now reads "Something unsafe? Use SOS".
