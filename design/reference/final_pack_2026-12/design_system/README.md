# Orbit design system: the rules every frame follows

## Tokens
Canvas `#EDEDE8` with a 7% dot texture. Lime `#D4F25A`. Ink `#111111`. White cards. Soft `#E8E7DE`. Line `#D8D8D0`. Secondary text `#6B6B63`. A lime disc sits top right with hairline rings and one black dot.

## Rules
1. **Lime is rare.** It is on the orbit disc, on a switch when it is on, and on a button only while it is pressed. Lime is never text on a light background.
2. **Primary buttons are black** with white text. Secondary buttons are outlined black. Pressed state: lime fill with a black outline (see `button_states.png`).
3. **No heavy black cards.** Results and budgets are plain text or white cards with a ring or bar. (Exception still open: Today's "Approve and send" and SOS "Open" are lime in the current build; see T1.)
4. **Status is a plain bold word**, not a dot or a pill. Examples: New, Sent to vendor, Fixed, Open, Closed.
5. **Mono type only for numbers, times and units.** Text is at least 12 pt. Tap targets are at least 44 pt.
6. **Missing data is a dash, never zero.** Status is never colour only (Non-veg has a label).
7. **Dashed outline** only for unavailable or empty data.
8. **Sheets** for anything that is not a destination: a white sheet with a grab handle and a close button; cream sheets in the menu pages. Details and creation are sheets; there is no separate results page for polls or announcements.
9. **Tab bar:** Admin: Today, Community, Results, More. Student: Home, Meals, Community, You. One glass pill; no search button. Staff exception (9 Dec): the Warden has a four-tab capsule plus a separate round search button to its right (see `warden/`, open decision S1).
10. **Students are never named** anywhere.
11. **Fonts** in frames are stand-ins (Inter, DejaVu Sans Mono). The build uses the system font and its mono.

## Files
`button_states.png` and `button_states.svg`: default, pressed and secondary buttons.
