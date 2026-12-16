# Admin · Menu (More > Weekly menu)

## Workflow (full detail in `FOOD_HEAD_MENU_WORKFLOW.md` is superseded by this file)
**Once per semester**
1. Menu is empty: tap the upload icon (top right) or "Upload semester menu".
2. Sheet explains three steps: Photo, We read it, You check.
3. Choose photos of the printed menu pages (one tile per page, Add page).
4. The app reads them (progress dial). Nothing is published yet.
5. **Check the menu**: dishes the app was unsure of must be checked; Publish stays disabled until all are.
6. Publish. The weekly menu appears with "Published <day time>".

**Each week**
7. Weekly menu shows the week with a stepper (previous and next week) and a dot per meal. Meals with dishes to check show a flag and "Check N".
8. Open a day to edit: meal tabs, dishes in menu order. Tap the **Veg mark** to toggle Veg (green) and Non-veg (red, with a "Non-veg" label). Several dishes can be highlighted. **+** (top right) adds a dish.
9. Save. "Saved and added to Notifications".

**On the day**
10. **Update today's menu** lists only meals that have not started. Swap a dish, add a special (name, Veg or Non-veg, Limited), or remove a dish.
11. "Tell students" is on by default with a message. Students are told.

## What changed
- Upload is once per semester, not every week. The black "Upload next week's menu" card is gone.
- Several highlights allowed. The add button is the iOS top-right +. Veg toggles to Non-veg on tap.
- The search circle is gone; tab bar is Today, Community, Results, More.
- Bug found in the build: the sheet is titled "Update today's breakfast" but says "Dinner updated". Title and message must use the same meal.
- A floating grey sliders button overlaps rows in the build. Remove it from release builds.

## Frames (`svg/` and `png/`)
- `01_menu_empty`
- `02_upload_start`
- `03_upload_photos`
- `04_upload_reading`
- `05_upload_check`
- `06_menu_published`
- `07_edit_day_flagged`
- `08_edit_day_veg_toggle`
- `09_add_dish`
- `10_saved`
- `11_update_today`
- `12_update_dinner`
- `13_add_special`
- `14_dinner_updated`

## Rules applied (from `design_system/README.md`)
Orbit backdrop; lime only on the disc, a switch that is on, and a button while pressed; primary buttons black; status as plain bold words (no dots, no pills); mono type only for numbers and times; text at least 12 pt; targets at least 44 pt; missing data is a dash, never zero; students are never named.

## Decisions open
- **M1.** The confirmation toast sits above the tab bar, not at the top (the top collided with the upload icon).
- **M2.** The upload icon replaces the whole semester menu. Replacing one week is not drawn.
- **M3.** Prasad sir asked for SRM day order. The week uses weekdays until you decide.
- **M4.** Remove or rename a dish: swipe to delete and tap to rename are suggested, not drawn.
- **M5.** Non-veg is colour plus a label. A shape change could be added.
- **M6.** With Tell students off, nothing is sent and nothing is logged to Notifications.

## Not verified
Sample dishes and times are not the real menu. Reading accuracy of the photo step is untested. Nothing was run in the SwiftUI app.

## Claude Code prompt
```
Branch: create and work on feat/admin-menu-semester-upload-and-day-edit

Admin menu (SwiftUI, iOS 17). Match the 14 frames in admin/menu/.
1. Menu page: remove the black upload card. Upload icon top right opens the Upload semester
   menu flow: Photo, We read it, You check, Publish (disabled until every unsure dish is checked).
   Nothing is published without the admin. Empty state when no semester menu exists.
   Subtitle "Published <day time>". Week stepper.
2. Edit day: + button top right (Add a dish sheet: name, Veg or Non-veg, Highlight). Several
   highlights allowed. The Veg mark is a 44 pt button toggling Veg and Non-veg with a "Non-veg"
   label. Meal tabs mark meals with dishes to check.
3. Update today's menu: list only meals not started. Sheet title and message use the same meal.
   Add a special sets Limited. "Tell students" on by default.
4. Toasts sit above the tab bar. Remove the floating grey sliders button from Admin screens.
Rules: no dots or pills for status; lime never as text; primary buttons black with white text and lime only while pressed; text >= 12 pt; targets >= 44 pt; missing data is a dash, never zero; students are never named. Do not use auto-generated `claude/...` branch names. Commit in small steps and open a PR against main. Where the backend has no operation for a step, use the prototype backend and list it in the PR description.
```

## Update 9 Dec 2026
- `12_update_dinner` has a line under Tell students: "Kitchen is told either way". Kitchen Staff always get a menu change; the toggle only controls whether students are told.
