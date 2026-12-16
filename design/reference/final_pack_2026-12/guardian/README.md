# Guardian app (parent or guardian, outing approval)

Role: Guardian. One flow, no tab bar. Redrawn 9 Dec 2026 from the owner's screenshots of the first iOS build, in the "an outing is an orbit" look. Frames are 318 x 648 layout mocks (scale by about 1.236 for a 393 pt phone), PNG at 2.5x. All data is sample data.

## Idea
The lime disc is the clock. On the outing request it becomes a dial: an ink arc from 6 to 9 PM, planets at both ends, a big "3 h" in the middle. While recording, a lime planet travels once around the face frame in 10 seconds. Waiting is a three-planet chain (You approved, Warden reviews, Pass for Aarav). Linking is a dashed line between two planets. Each state is a planet doing something, not a new layout.

## Workflow
1. **Sign in** with the phone number SRM has on record, or use the invite link (first time). A "How it works" chain shows the four steps.
2. **Enter code** sent by SMS (6 digits, resend after a timer).
3. **Activate** (invite link only): shows student, hostel, your number, who invited you, hours left on the link (48 h, single use).
4. **Confirm link:** "Is this your child or ward?" Yes continues; No tells them to call the hostel office and shares nothing.
5. **Account ready** ("You're linked"), then waits for a message when the student asks.
6. **Outing request:** place, type, date, leave and back-by on the dial. Accept with video, Reject, or Ask to change (link, not drawn).
7. **Record:** read the sentence aloud, read the 3-digit code shown on screen, 10 seconds, live camera only (no upload from gallery), up to 3 tries.
8. **Review:** "Code matched" chip, play, Send to the warden or Record again.
9. **Sent to the warden:** the decision time is big; the chain shows where it is. Withdraw approval is a sheet with Keep it as the safe option.
10. **Outcome:** Approved (leave and back-by times, pass works only in that time), Rejected (student is told), or Closed (no reply before the cutoff; student can ask again).
11. **Past answers:** counts, list, Video only where one was recorded, "Videos are deleted after 30 days".

## What changed (from the first build)
- Plain lists and cards on a flat screen became one idea: the dial, the planet and the chain.
- A step for the SMS code was missing; added.
- No review step before sending; added (Code matched, Send or Record again).
- No Approved, Rejected or Closed end states; added.
- Recording screen: the red REC chip no longer sits on the face frame; a red dot sits beside the timer. Code is 60 pt, the sentence is 20 pt.
- Lime stays on the disc only (and the recording planet). Primary buttons are black. Status is written as words.

## Frames (`svg/` and `png/`)
- `01_sign_in`
- `02_enter_code`
- `03_activate_account`
- `04_confirm_link`
- `05_account_ready`
- `06_outing_request`
- `07_record_ready`
- `08_recording`
- `09_review_video`
- `10_sent_to_warden`
- `11_withdraw_sheet`
- `12_rejected`
- `13_approved`
- `14_request_closed`
- `15_past_answers`
- `16_camera_off`, `17_send_failed`, `18_code_not_matched` (Try 2 of 3), `13b_approved_ask_to_change`, `19_ask_to_change_sheet` (added 9 Dec), `20_out_of_tries` (added 11 Dec)

## Rules applied
Orbit backdrop; lime only on the disc and the recording planet; black primary buttons, outlined secondary; status as bold words with a dot or ring; mono type only for times and the counter; text at least 12 pt; targets at least 44 pt; the guardian sees the student as "Aarav ••0238" (name and last 4 only); video goes only to the warden.

## Decisions open
- **G1.** Decision time on "Sent to the warden" (8:00 PM drawn) and the closed rule ("No reply came before 5:30 PM"). Both come from the warden's cutoff. What is it?
- **G2.** Is the lime disc at full size on the request, linked and approved screens acceptable, or should it stay smaller?
- **G3.** **Decided 11 Dec:** recording tries: 3.
- **G4.** "Code matched": does the app check the spoken code or only that a face and voice exist? **Decided 11 Dec:** the app checks the spoken code on the phone with Apple's on-device speech recognition (video stays on the phone). The warden still listens to the code.
- **G5.** **Decided 11 Dec:** invite link life 48 hours, single use.
- **G6.** **Decided 11 Dec:** video retention 30 days.
- **G7.** Ask to change is drawn (`13b`, `19`; Warden side in `warden/25` to `28`). **Decided 11 Dec:** Messages and Help are not needed for review.
- **G8.** **Decided 11 Dec:** after Closed, the student can ask again immediately.
- **G9.** The warden compares each new video with the guardian's last 3 answers (see `warden/`, W9). The guardian is not told. **Decided 11 Dec:** yes. `15_past_answers` has a small grey note "A warden may compare your video with your past answers."

## Assumption (9 Dec)
"Ask to change" means the guardian asking the warden to change an approved pass (back later, leave earlier, or cancel). The warden decides; the pass stays as it is until then.

## Not drawn yet
Withdrawn result after Withdraw approval; "Sent, waiting for the warden" after Ask to change; invite link expired or invalid; Messages and Help (not needed for review). Out of tries (`20`) and the Warden side of Ask to change (`warden/25` to `28`) are drawn.

## Not verified
Nothing here was run in the SwiftUI app. Frames use stand-in fonts and a simplified canvas, not pixel-exact. Place, dates and times are sample data. The Approved screen is the weakest (the ink arc beside the check reads a little like a hook); compare in the app.

## Branch and Claude Code prompt
Branch: `refactor/guardian-outing-dial-and-full-flow` (never a `claude/...` branch).

```
Repo VeeraaVikash/MealLoop, SwiftUI, iOS 17. Create the branch refactor/guardian-outing-dial-and-full-flow from the default branch (verify it first) and work only on it. Do not create or use any claude/... branch. Do not push to main.

Read first: DESIGN_HANDOFF.md, PROJECT_CONTEXT.md, and guardian/README.md with the PNGs in guardian/png/ (frames 01 to 15).

Scope: the Guardian role only. Match the frames; do not add features and do not touch other roles.
1. Sign in, Enter code, Activate, Confirm link: build as drawn. Activate shows student (name and last 4 only), hostel, the guardian's number, who invited, and hours left on the invite link. No on the confirm screen shares nothing and tells them to call the hostel office.
2. Outing request: the lime disc is a clock dial with an ink arc from leave to back-by, planets at both ends, the duration in hours as a large number, the date under it. Place and type under the title; leave and back-by times below the dial; Accept with video (black) and Reject (outlined); Only the warden sees your video.
3. Record: dark screen. The sentence to say, a face frame (ellipse) with a lime planet that travels once around it in exactly the recording length (10 s), the 3-digit code large below it, a record button that becomes a stop button inside a progress ring, a timer with a red dot while recording, "Try N of 3". Live camera only; no gallery upload.
4. Review: video with a Code matched chip, scrub bar, Send to the warden (black), Record again (outlined). Sending goes only to the warden.
5. Sent to the warden: decision time large, three-planet chain (You approved, Warden reviews, Pass for the student), a card with what was sent, Withdraw approval opens a sheet with Keep it as the secondary action. Then Approved (leave and back-by), Rejected, Closed (no reply before cutoff) and Past answers (counts, list, Video only when one exists, a note that videos are deleted after 30 days).
Rules: lime only on the disc and the recording planet; black primary buttons; status as words, not colour alone; text at least 12 pt; targets at least 44 pt; never show the student's full name or number.
Reuse the existing tokens and components (MLColor, MLType, OrbitBackground, KeyPad). Check the repository's icon mapping before choosing icons. Where the README lists an open decision (G1 to G8), keep current behaviour and leave a clearly marked TODO, do not guess. Do not build Ask to change, Messages or Help; leave them as non-navigating labels with a TODO.
Build and run the Guardian flow in the simulator, compare each screen with its PNG, and report what differs. Commit in small steps with messages like "refactor(guardian): outing request dial".
```
