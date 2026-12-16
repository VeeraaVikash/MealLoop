# Student · Credits

**Workflow in one line:** How a student earns, spends and understands credits.

**Cross-links:** Admin link: the point values in "How points work" are now editable by the admin (see `admin/rewards/`). The sheet and the calculation must read the admin Credit rules instead of hard-coded numbers.

**Suggested branch when building:** `feat/student-credits-page-and-rules-from-admin` (a consolidated Student Claude Code prompt is written after the Student decisions in `00_foundations/README.md` section 8 are answered).

## Frames (`svg/` and `png/`)
- `01_credits_tickets`
- `02_credits_history`
- `03_credits_coupon_reached`
- `04_credits_zero`

> **Update 8 Dec 2026:** the student "How points work" sheet in the build already has deductions (Yes and miss -3, Don't vote -2, Skip and attend -2). The admin can now change every value in Admin > Rewards > Rules. Section 3.6's open decision about penalties is the same question as **R1** in `../../OPEN_DECISIONS.md`. Answer it once.

---

# Spec for this page, as agreed so far
Tags: [CONFIRMED] owner approved or stated. [SUGGESTION] proposed, not approved. [VERIFY] check against the repo or Figma before building. [DECISION] owner must decide.

### 3.6 Credits and penalty

| Today | New |
|---|---|
| +5 per definite answer (I'm in, Skip); Not sure and no reply earn 0; amounts need SRM approval. Credits subtitle says "Earned by showing up. Never lost for a missed meal." (inaccurate). | Planned meals count as definite answers. [DECISION] do planned answers earn the same +5 each, or only once the meal is verified? Paying for planned Skips can be gamed. |
| No penalty exists. "-25" had no backend logic and was removed. | [DECISION] A penalty only for a verified no-show: the student planned I'm in, the scanner was online and working, and no entry was recorded. A scanner fault, offline scanner, or approved correction cancels it. SRM sets the amount. No number appears in the app until SRM approves one. |
| Credits sheet lists rules. | Lists only rules that exist in code. |

### 3.13 Credits page [CONFIRMED: frameless orbit hero (option A of four light heroes)]

Frames: `credits/` in the SVG pack. Source in the repo: not read in this pass, so every "Today" line below comes from the owner's screenshot of the build. [VERIFY] against the Credits view file before building.

| Piece | Today (screenshot) | New |
|---|---|---|
| Hero | A black card: "120 pts", "80 more for the Biryani coupon", a lime progress bar. | [CONFIRMED] No card. The Orbit backdrop becomes the dial: a ring on the page with an ink arc, the points in mono in the middle, a lime dot with an ink outline at the end of the arc (like the page's black dot), two hairline rings around it. Under the ring: "80 more for the Biryani coupon" and "Launches Friday". The arc is points divided by the cost of the next reward the student cannot yet afford. [SUGGESTION] when every reward is affordable the ring is full. |
| Subtitle | "Earned by showing up. Never lost for a missed meal." | Unchanged, but see 3.6: it is inaccurate if a no-show penalty is ever added. |
| History | A row that opens a separate page. | [CONFIRMED] No page and no row. A native segmented control under the hero, "Tickets | History", swaps the list in place. History groups by day (Today, Yesterday): icon, title, time, amount in mono. |
| Balance problem | A row "Something wrong with your balance?". | [CONFIRMED] Removed. [DECISION] where a student reports a wrong balance now (for example a report link under You), or nowhere. |
| Tickets | Juice 50 and Ice cream 80 with a black Get button, Biryani coupon 200 dashed with "80 more" and "Launches Friday". | Same tickets. A reward the student cannot afford yet keeps the dashed style with "N more". When the coupon is reachable it turns into a lime coupon with a Get button (a coupon, so lime is allowed). |
| Zero points | Not seen. | Empty ring, "Answer your meals to earn credits", "I'm in and Skip both count", all tickets dashed with how many more points they need. |
| Slider button | A grey floating button at the right edge in the screenshot. | Assumed to be a demo control. Not drawn. |

- History rows in the frames are illustrative. Only Skip (+5) and the Juice price (50) are known; the amount for "I'm in" is not, so no "I'm in" row is drawn. [VERIFY]
- The "Get" action spends points. [DECISION] whether it needs a confirm step, and what the student sees after getting a ticket (not designed here).
- Order of the reward cards, their prices and the Friday launch date come from the screenshot, not from data. [VERIFY]
