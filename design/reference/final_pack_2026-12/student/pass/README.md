# Student · Special pass

**Workflow in one line:** On special-pass days the hero holds a "Hold: pass" button; the pass page shows a changing code and colour for the pass desk staff.

**Cross-links:** Pass Desk staff compare the code and colour (project rule: no camera scan).

**Suggested branch when building:** `feat/student-special-pass-in-hero` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_pass_holding`
- `02_pass_active_home`
- `03_pass_page_active`
- `04_pass_page_next_code`
- `05_pass_page_used`
- `06_pass_page_closed`
- `07_pass_home_used`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.10 Special pass in the hero, and the pass page [CONFIRMED iteration B; page states SUGGESTION]

Frames: `pass/` in the SVG pack.

| Piece | What it does |
|---|---|
| Where | Only on pass days, only while the pass window is open or the pass is used. The hero keeps its height: the QR button and a "Hold: pass" button share one row. On days with no pass, nothing changes. On the unanswered hero the same pair sits in the QR row. |
| Hold | Press and hold for 1 second. The lime fills left to right, a light haptic on press, a success haptic at the end, then the pass page opens. Letting go early drains the fill and does nothing. Reduce Motion: no fill, label "Holding…" then done. VoiceOver: an extra accessibility action "Activate special pass" (a hold cannot be done with VoiceOver). A custom control, not a system one. |
| Button states | Ready: lime outline, "Hold: pass". Holding: lime fill. Active: solid lime, "Show pass" (a tap reopens the page, no second hold). Used: grey outline, "Used 1:02 PM". Closed: grey outline, "Pass closed". Used and Closed also open the page. |
| Hold only once | [DECISION] The hold is needed the first time only; after that "Show pass" is a plain tap. Default in the frames. |
| Pass page (pushed, `MLScreen`) | Title "Special pass", subtitle "Wed 12-2 PM · Main Mess". A white ticket: "Show this at the counter", a 4-character code in mono, a colour pill with the colour's name, a bar that drains over 10 seconds and "Changes in N s", a dashed tear line with notches, then the student's name and last four digits, the dishes, and a status (dot plus text: Valid, Used, Closed). Under it: "No scan needed. The pass desk matches your code and colour, then marks it used." |
| Every 10 seconds | Code, colour and bar change. Name, dishes and status do not. Crossfade about 0.25 s; instant with Reduce Motion. VoiceOver announces the new code and colour politely. The screen stays awake while the page is open. |
| Colours | Four proposed: Lime, Ink, Coral, Sky. Each has a name as well as a swatch, so colour-blind students can use it. They are functional colours, an exception to "lime is the only accent". [SUGGESTION] |
| Used | The desk matches the code, then marks the pass used. The page switches on its own to a lime check, "Used at 1:02 PM", "Marked by the pass desk." No code is left on screen. [VERIFY] the phone is told live (push or polling). |
| Closed | After the window: grey clock, "Pass closed", "The window ended at 2:00 PM." |
| Not in the frames | The grey slider button on the build's pass page (assumed to be a demo control, left out), and any offline state for the code. Decided 9 Dec: the phone makes the code from its clock, so it works offline; Pass Desk needs a connection to check it (see `OPEN_DECISIONS.md` P1). Offline frame is in the edge-case set, not drawn here yet. |
