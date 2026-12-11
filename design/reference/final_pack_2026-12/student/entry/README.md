# Student · Entry QR

**Workflow in one line:** The entry QR before the scan, after the scan, and the Home state afterwards.

**Cross-links:** Door Scanner staff scan this QR.

**Suggested branch when building:** `feat/student-entry-qr-after-scan` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_entry_qr_before_scan`
- `02_entry_qr_entered`
- `03_home_after_entry`
- `04_home_before_entry_walkin`

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.11 Entry QR after the scan [SUGGESTION: owner did not pick between A, B and C]

Frames: `entry/` in the SVG pack. Drawn: option A.

| Option | What it is |
|---|---|
| A (drawn, recommended) | The QR is replaced by a lime check (pop, one ring, success haptic; static with Reduce Motion), "Entered at 1:02 PM", "Main Mess · Dinner", the name, and a "Show QR again" button. The refresh bar runs only while the QR is visible. |
| B | The QR stays and a status strip is added on top. Least change, but nothing says "done" at a glance. |
| C | The page closes itself and Home carries the result. Fewest taps, but the student only sees it by looking at Home. |

- Wording is "Entered", never "present" or "inside". A missing scan never proves absence, and an offline scanner records nothing.
- The QR is never locked: "Show QR again" and the Home QR button keep it reachable.
- Home after entry, all options: hero title "Entered for dinner" with detail "1:02 PM · Main Mess" for a walk-in, or "You're in for dinner / Entered 1:02 PM · Main Mess" for a planned student. The "Change this meal" and "Change plan" links go for that meal.
- [VERIFY] the phone learns about the scan live. If not, option A cannot work and the page only updates at the next QR refresh.
- [DECISION] a second scan (going back for another plate): show "Already entered at 1:02 PM" on the staff screen and the phone, no second record.
