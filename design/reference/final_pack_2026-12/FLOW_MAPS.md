# Flow maps: every feature in every role (11 Dec 2026)

Same idea as the Warden map "what happens after tapping a student": start on the left, follow the arrows to the result. Black = where you start, lime = a finished good result, grey = where it ends or hands over to another map, dashed = going back. Numbers are frame numbers in the role's folder (for example `warden/` frame `03`).

Pictures of every map (SVG and PNG) are in the design pack under `flow_maps/` and in the Figma file. They are not stored in this repository, so each map is also written below as a diagram that GitHub draws by itself.

The Warden map "after tapping a student" is `warden/00_flow_map` (and `flow_maps/warden/01_after_tapping_a_student` in the pack).

**Maps and the frames they use come from the pack READMEs. Nothing here was run in the app.**

## Index

- **Student**: [Start to Home](#student-01_start_to_home), [Home · answer the meal question](#student-02_home_answer_meal), [Entry QR](#student-03_entry_qr), [Meals and Meal plan](#student-04_meals_and_plan), [Outing pass, from request to gate](#student-05_outing_pass), [Special pass](#student-06_special_pass), [Feedback](#student-07_feedback), [SOS](#student-08_sos), [Crowd sheet](#student-09_crowd_sheet), [Credits](#student-10_credits), [Community](#student-11_community), [You](#student-12_you_tab)
- **Admin**: [Today](#admin-01_today), [Community · Issues](#admin-02_community_issues), [Community · Announcements and Polls](#admin-03_community_announce_polls), [Results](#admin-04_results), [Weekly menu](#admin-05_menu), [Rewards](#admin-06_rewards), [Sign in and More](#admin-07_more_and_sign_in)
- **Vendor**: [Issues sent to you](#vendor-01_issues_only)
- **Kitchen**: [Start and close a meal](#kitchen-01_start_and_close_meal)
- **Warden**: [Tabs, search and Ask to change](#warden-02_tabs_and_search)
- **Guardian**: [Link and sign in](#guardian-01_link_and_sign_in), [Outing request to result](#guardian-02_request_to_result)
- **Pass Desk**: [Check passes](#pass_desk-01_check_passes), [Report a problem, Alerts and Me](#pass_desk-02_report_and_alerts)

## Student

<a id="student-01_start_to_home"></a>
### Student · Start to Home

```mermaid
flowchart LR
  n1["Open the app<br/><small>first launch</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Welcome<br/><small>logo and ribbon</small>"]
  n3["Carousel<br/><small>3 pages</small>"]
  n4["Sign in<br/><small>SRM ID or provider</small>"]
  n5["Verifying<br/><small>wait</small>"]
  n6["Confirm details<br/><small>name, hostel, mess</small>"]
  n7["Details right<br/><small>All set</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n8["Home<br/><small>tab bar starts</small>"]
  style n8 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n7 --> n8
  n6 --> n7
  n9["Details wrong<br/><small>correction flow</small>"]
  n10["Send correction<br/><small>access while pending: open decision</small>"]
  n9 --> n10
  n6 --> n9
  n5 --> n6
  n11["Error<br/><small>4 error screens</small>"]
  n12["Try again<br/><small>back to Sign in</small>"]
  n11 -.-> n12
  n5 --> n11
  n4 --> n5
  n3 --> n4
  n2 --> n3
  n1 --> n2
```

<a id="student-02_home_answer_meal"></a>
### Student · Home · answer the meal question

_Credits follow the saved answer only: I'm in and Skip count; Not sure and No response earn nothing._

```mermaid
flowchart LR
  n1["Open Home<br/><small>a meal is coming</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Meal question<br/><small>'You in for dinner?'</small>"]
  n3["I'm in, Skip or Not sure<br/><small>one tap</small>"]
  n4["Sending<br/><small>spinner, others dimmed</small>"]
  n5["Saved<br/><small>answer chip, 'Change till 6 PM'</small>"]
  style n5 fill:#D4F25A,color:#111,stroke:#111
  n6["Change<br/><small>until the cutoff</small>"]
  n7["Back to the three pills"]
  style n7 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6 -.-> n7
  n5 --> n6
  n4 --> n5
  n8["Didn't save<br/><small>pills reset, retry line</small>"]
  n9["Try again<br/><small>tap a pill</small>"]
  n10["Back to Sending"]
  style n10 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n9 -.-> n10
  n8 --> n9
  n4 --> n8
  n3 --> n4
  n2 --> n3
  n11["No tap before the cutoff"]
  n12["Cutoff passes"]
  n13["No response<br/><small>never shown as No</small>"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n11 --> n12
  n2 --> n11
  n1 --> n2
  n14["Updates row<br/><small>3-hour recheck at 4:30 PM</small>"]
  n15["Lock screen<br/><small>long press</small>"]
  n16["Change<br/><small>opens the Home hero</small>"]
  n15 --> n16
  n17["Any other action<br/><small>Saved banner</small>"]
  n15 --> n17
  n14 --> n15
  n1 --> n14
```

<a id="student-03_entry_qr"></a>
### Student · Entry QR

_An entry QR proves entry, not that food was served._

```mermaid
flowchart LR
  n1["Home<br/><small>meal is on</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Entry QR<br/><small>before scan</small>"]
  n3["Staff scans the QR"]
  n4["Entered<br/><small>02_entry_qr_entered</small>"]
  style n4 fill:#D4F25A,color:#111,stroke:#111
  n5["Home after entry<br/><small>03</small>"]
  style n5 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n4 --> n5
  n3 --> n4
  n2 --> n3
  n6["Offline or not scanned"]
  n7["Nothing shown as recorded"]
  style n7 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6 --> n7
  n2 --> n6
  n1 --> n2
  n8["Walk-in<br/><small>04 Home before entry</small>"]
  n9["Open Entry QR"]
  n10["Entry QR<br/><small>same as above</small>"]
  style n10 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n9 --> n10
  n8 --> n9
  n1 --> n8
```

<a id="student-04_meals_and_plan"></a>
### Student · Meals and Meal plan

```mermaid
flowchart LR
  n1["Meals tab<br/><small>Lunch or Dinner</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Lunch<br/><small>01</small>"]
  n3["Highlighted dish<br/><small>tap</small>"]
  n4["Highlight info sheet<br/><small>03</small>"]
  n5["Close<br/><small>back to Meals</small>"]
  style n5 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n4 --> n5
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n6["Dinner<br/><small>02</small>"]
  n1 --> n6
  n7["Meal plan row<br/><small>decision pending</small>"]
  n8["Plan · one day<br/><small>04</small>"]
  n9["Same plan sheet<br/><small>07</small>"]
  n10["Saved<br/><small>plan applied</small>"]
  style n10 fill:#D4F25A,color:#111,stroke:#111
  n9 --> n10
  n11["Saved offline<br/><small>06</small>"]
  n9 --> n11
  n12["Save failed<br/><small>09</small>"]
  n13["Try again<br/><small>back to the sheet</small>"]
  n12 -.-> n13
  n9 --> n12
  n8 --> n9
  n7 --> n8
  n14["Plan · all days<br/><small>05</small>"]
  n7 --> n14
  n15["Plan not published<br/><small>08</small>"]
  n7 --> n15
  n1 --> n7
```

<a id="student-05_outing_pass"></a>
### Student · Outing pass, from request to gate

_Nothing is approved by waiting. "Left at" and "Back at" show only when a scan was recorded._

```mermaid
flowchart LR
  n1["Outings tab<br/><small>Now and Earlier</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["New outing<br/><small>date, hours, place, reason</small>"]
  n3["Waiting for guardian<br/><small>03, no Sent page</small>"]
  n4["Guardian says no"]
  n5["Not approved<br/><small>'Your guardian said no'</small>"]
  style n5 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6["Ask again<br/><small>same details</small>"]
  n7["Back to New outing"]
  style n7 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6 -.-> n7
  n5 --> n6
  n4 --> n5
  n3 --> n4
  n8["Guardian says yes"]
  n9["Waiting for warden<br/><small>04</small>"]
  n10["Warden says no"]
  n11["Not approved<br/><small>'The warden said no'</small>"]
  style n11 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n10 --> n11
  n9 --> n10
  n12["Warden says yes"]
  n13["Approved<br/><small>05 · dinner question</small>"]
  style n13 fill:#D4F25A,color:#111,stroke:#111
  n14["I'm in or Skip<br/><small>06</small>"]
  n15["Show pass<br/><small>07 · Ready to leave</small>"]
  n16["Gate scans the exit"]
  n17["Out<br/><small>08 · Left at</small>"]
  n18["Gate scans the return"]
  n19["Back · done<br/><small>09</small>"]
  style n19 fill:#D4F25A,color:#111,stroke:#111
  n18 --> n19
  n17 --> n18
  n16 --> n17
  n15 --> n16
  n14 --> n15
  n13 --> n14
  n12 --> n13
  n9 --> n12
  n8 --> n9
  n3 --> n8
  n2 --> n3
  n1 --> n2
```

<a id="student-06_special_pass"></a>
### Student · Special pass

```mermaid
flowchart LR
  n1["Home · pass day<br/><small>05 hold ready</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Hold to confirm<br/><small>records one use</small>"]
  n3["Live pass<br/><small>02 · colour and code change</small>"]
  n4["Pass page<br/><small>03 and 04 · next code</small>"]
  n5["Staff compares at the desk"]
  n6["Redeemed<br/><small>05</small>"]
  style n6 fill:#D4F25A,color:#111,stroke:#111
  n7["Home · used<br/><small>07</small>"]
  style n7 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6 --> n7
  n5 --> n6
  n4 --> n5
  n8["Time runs out"]
  n9["Closed<br/><small>06</small>"]
  style n9 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n8 --> n9
  n4 --> n8
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n10["Small fallback QR<br/><small>in the corner</small>"]
  n1 --> n10
```

<a id="student-07_feedback"></a>
### Student · Feedback

```mermaid
flowchart LR
  n1["Home · after the meal<br/><small>'How was lunch?'</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Good<br/><small>no sheet</small>"]
  n3["Thanks in place<br/><small>clears after a few seconds</small>"]
  style n3 fill:#D4F25A,color:#111,stroke:#111
  n2 --> n3
  n1 --> n2
  n4["Not good<br/><small>opens the sheet</small>"]
  n5["Which dish?<br/><small>most reported + pick dishes</small>"]
  n6["Me too<br/><small>one tap</small>"]
  n7["Thank you<br/><small>check draws, haptic</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n5 --> n6
  n8["Next · N dishes<br/><small>multi-select</small>"]
  n9["Dish 1 of N<br/><small>problem chips and how bad</small>"]
  n10["Next dish or Send<br/><small>last dish sends</small>"]
  n11["Thank you<br/><small>Done closes</small>"]
  style n11 fill:#D4F25A,color:#111,stroke:#111
  n10 --> n11
  n12["Offline<br/><small>no check shown</small>"]
  n13["Saved for later<br/><small>sends when online</small>"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n10 --> n12
  n9 --> n10
  n8 --> n9
  n5 --> n8
  n14["Something unsafe? Use SOS"]
  n15["SOS flow<br/><small>see SOS map</small>"]
  style n15 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n14 --> n15
  n5 --> n14
  n4 --> n5
  n1 --> n4
  n16["My feedback page<br/><small>same rating row</small>"]
  style n16 fill:#111,color:#fff,stroke:#111
  n17["History and recheck<br/><small>after 3 hours</small>"]
  n18["Recheck sheet<br/><small>still a problem?</small>"]
  n19["Answer saved"]
  style n19 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n18 --> n19
  n17 --> n18
  n16 --> n17
```

<a id="student-08_sos"></a>
### Student · SOS

```mermaid
flowchart LR
  n1["SOS page<br/><small>four reasons</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Food reasons<br/><small>found something, looks bad, smells bad</small>"]
  n3["Which dishes?<br/><small>multi-select, menu of the meal</small>"]
  n4["Take photo<br/><small>live camera only</small>"]
  n5["Review<br/><small>photo, problem, dishes, place</small>"]
  n6["Send SOS<br/><small>one button</small>"]
  n7["SOS sent<br/><small>admin and mess staff told</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n8["Saved on this phone<br/><small>offline, sends later</small>"]
  n6 --> n8
  n5 --> n6
  n4 --> n5
  n3 --> n4
  n9["Camera is off<br/><small>sheet</small>"]
  n10["Open settings<br/><small>then back to the camera</small>"]
  style n10 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n9 -.-> n10
  n3 --> n9
  n2 --> n3
  n1 --> n2
  n11["Another safety problem<br/><small>what kind?</small>"]
  n12["Dirty plates, insects or slippery floor<br/><small>photo needed</small>"]
  n13["Take photo<br/><small>same camera</small>"]
  n14["Review<br/><small>same review</small>"]
  n15["Send SOS<br/><small>same results</small>"]
  style n15 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n14 --> n15
  n13 --> n14
  n12 --> n13
  n11 --> n12
  n16["Gas or burning smell<br/><small>no photo</small>"]
  n17["Review without photo<br/><small>10</small>"]
  n18["SOS sent · urgent<br/><small>08</small>"]
  style n18 fill:#D4F25A,color:#111,stroke:#111
  n17 --> n18
  n16 --> n17
  n11 --> n16
  n1 --> n11
```

<a id="student-09_crowd_sheet"></a>
### Student · Crowd sheet

```mermaid
flowchart LR
  n1["Home · crowd row<br/><small>tap</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Crowd sheet<br/><small>replaces the page</small>"]
  n3["Busy<br/><small>01</small>"]
  n2 --> n3
  n4["Quiet<br/><small>02</small>"]
  n2 --> n4
  n5["Meal closed<br/><small>03</small>"]
  n2 --> n5
  n6["Not enough entries<br/><small>04 · no number shown</small>"]
  n2 --> n6
  n7["Saved copy<br/><small>05 · offline</small>"]
  n2 --> n7
  n8["Failed<br/><small>06</small>"]
  n9["Try again<br/><small>back to the sheet</small>"]
  n8 --> n9
  n2 --> n8
  n1 --> n2
```

<a id="student-10_credits"></a>
### Student · Credits

```mermaid
flowchart LR
  n1["Home · credits chip<br/><small>tap</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Credits page<br/><small>orbit dial</small>"]
  n3["Tickets<br/><small>01</small>"]
  n4["Coupon reached<br/><small>03</small>"]
  n3 --> n4
  n2 --> n3
  n5["History<br/><small>02 · each change and why</small>"]
  n2 --> n5
  n6["Zero credits<br/><small>04</small>"]
  n2 --> n6
  n1 --> n2
```

<a id="student-11_community"></a>
### Student · Community

```mermaid
flowchart LR
  n1["Community tab<br/><small>Issues, News, Polls</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Issues<br/><small>open and fixed</small>"]
  n3["Issue<br/><small>tap a row</small>"]
  n4["Issue detail<br/><small>11</small>"]
  n5["Me too<br/><small>one tap</small>"]
  n6["Sending<br/><small>13</small>"]
  n7["Backed<br/><small>03</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n8["Failed<br/><small>14</small>"]
  n9["Try again<br/><small>back to Sending</small>"]
  n8 --> n9
  n6 --> n8
  n5 --> n6
  n4 --> n5
  n10["Comments sheet<br/><small>12 · anonymous, checked first</small>"]
  n4 --> n10
  n11["Info sheet<br/><small>04</small>"]
  n4 --> n11
  n3 --> n4
  n12["Fixed<br/><small>02</small>"]
  n3 --> n12
  n13["Hidden by the admin<br/><small>17</small>"]
  n3 --> n13
  n2 --> n3
  n14["No issues<br/><small>05</small>"]
  n2 --> n14
  n1 --> n2
  n15["News<br/><small>06</small>"]
  n16["No news<br/><small>07</small>"]
  n15 --> n16
  n1 --> n15
  n17["Polls<br/><small>vote once</small>"]
  n18["Vote<br/><small>08</small>"]
  n19["Results<br/><small>09</small>"]
  style n19 fill:#D4F25A,color:#111,stroke:#111
  n18 --> n19
  n17 --> n18
  n20["No polls<br/><small>10</small>"]
  n17 --> n20
  n1 --> n17
  n21["Loading or offline<br/><small>15 and 16</small>"]
  n22["Try again<br/><small>back to the tab</small>"]
  n21 --> n22
  n1 --> n21
```

<a id="student-12_you_tab"></a>
### Student · You

```mermaid
flowchart LR
  n1["You tab<br/><small>01</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Notifications<br/><small>02</small>"]
  n3["Row<br/><small>opens its page</small>"]
  n4["Outings, a recheck sheet, Meals or My feedback"]
  style n4 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n3 --> n4
  n2 --> n3
  n5["Settings<br/><small>04</small>"]
  n2 --> n5
  n6["Nothing new<br/><small>03</small>"]
  n2 --> n6
  n1 --> n2
  n7["Spending<br/><small>05</small>"]
  n8["Add expense<br/><small>07</small>"]
  n9["Saved"]
  style n9 fill:#D4F25A,color:#111,stroke:#111
  n8 --> n9
  n7 --> n8
  n10["Delete<br/><small>08 · confirm</small>"]
  n11["Removed"]
  style n11 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n10 --> n11
  n7 --> n10
  n12["No expenses<br/><small>06</small>"]
  n7 --> n12
  n1 --> n7
  n13["Sign out<br/><small>09 · confirm</small>"]
  n14["Sign in"]
  style n14 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n13 --> n14
  n1 --> n13
```

## Admin

<a id="admin-01_today"></a>
### Admin · Today

```mermaid
flowchart LR
  n1["Open Today<br/><small>mess chips: Main, North, South, Annexe</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Expected diners<br/><small>before the meal</small>"]
  n3["Approve and send<br/><small>never automatic</small>"]
  n4["Sent to Kitchen only<br/><small>never to the vendor</small>"]
  style n4 fill:#D4F25A,color:#111,stroke:#111
  n5["Kitchen sees it<br/><small>pending until then</small>"]
  n4 --> n5
  n3 --> n4
  n2 --> n3
  n6["Change the number<br/><small>reason needed</small>"]
  n7["Send to Kitchen<br/><small>later changes too</small>"]
  n6 --> n7
  n2 --> n6
  n1 --> n2
  n8["Answers strip<br/><small>answered, not yet, closes</small>"]
  n9["Answers sheet<br/><small>Yes, No, Not sure, Not yet</small>"]
  n10["Remind<br/><small>to students not yet answered</small>"]
  n9 --> n10
  n11["Why students skip<br/><small>row</small>"]
  n9 --> n11
  n8 --> n9
  n1 --> n8
  n12["SOS arrives<br/><small>at once, no review wait</small>"]
  n13["Banner and first row in Needs you"]
  n14["Open the SOS<br/><small>admin resolves and closes</small>"]
  n13 --> n14
  n12 --> n13
  n1 --> n12
  n15["During and after the meal<br/><small>entries, then final</small>"]
  n16["Report button<br/><small>after the meal</small>"]
  n17["Results<br/><small>Reports</small>"]
  style n17 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n16 --> n17
  n15 --> n16
  n1 --> n15
```

<a id="admin-02_community_issues"></a>
### Admin · Community · Issues

```mermaid
flowchart LR
  n1["Issues<br/><small>by category</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["New issues<br/><small>AI drafts need approval</small>"]
  n3["Review issue<br/><small>03</small>"]
  n4["Read reports<br/><small>04</small>"]
  n3 --> n4
  n5["Approve<br/><small>becomes a live issue</small>"]
  n6["Live issue · owner set<br/><small>06</small>"]
  n7["Owner sheet<br/><small>07</small>"]
  n8["Send to vendor<br/><small>08</small>"]
  n9["Waiting for the vendor<br/><small>09</small>"]
  n10["Vendor reply<br/><small>10</small>"]
  n11["Mark fixed<br/><small>11</small>"]
  n12["Fixed, checking<br/><small>12 · students recheck for 7 days</small>"]
  style n12 fill:#D4F25A,color:#111,stroke:#111
  n11 --> n12
  n10 --> n11
  n9 --> n10
  n8 --> n9
  n7 --> n8
  n6 --> n7
  n5 --> n6
  n3 --> n5
  n13["Decline<br/><small>05</small>"]
  n14["Students who reported are not told"]
  style n14 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n13 --> n14
  n3 --> n13
  n2 --> n3
  n1 --> n2
```

<a id="admin-03_community_announce_polls"></a>
### Admin · Community · Announcements and Polls

```mermaid
flowchart LR
  n1["Announcements<br/><small>01</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["New announcement<br/><small>02</small>"]
  n3["Send<br/><small>cannot be unsent</small>"]
  n4["Sent<br/><small>03</small>"]
  style n4 fill:#D4F25A,color:#111,stroke:#111
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n5["Announcement<br/><small>tap a row</small>"]
  n6["Detail sheet<br/><small>04 · correction only</small>"]
  n5 --> n6
  n1 --> n5
  n7["Polls<br/><small>01</small>"]
  style n7 fill:#111,color:#fff,stroke:#111
  n8["New poll<br/><small>04</small>"]
  n9["Start<br/><small>no edits after start</small>"]
  n10["Poll is live"]
  style n10 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n9 --> n10
  n8 --> n9
  n7 --> n8
  n11["Poll<br/><small>tap a row</small>"]
  n12["Results sheet<br/><small>02 · percentages after 30 votes</small>"]
  n13["Close poll<br/><small>03</small>"]
  n14["Closed, no reopening"]
  style n14 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n13 --> n14
  n12 --> n13
  n11 --> n12
  n7 --> n11
```

<a id="admin-04_results"></a>
### Admin · Results

```mermaid
flowchart LR
  n1["Results tab<br/><small>Meals, Actions, Reports</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Meals<br/><small>01</small>"]
  n3["Meal result<br/><small>02</small>"]
  n2 --> n3
  n1 --> n2
  n4["Actions<br/><small>03</small>"]
  n5["Action<br/><small>04</small>"]
  n4 --> n5
  n6["New action<br/><small>05</small>"]
  n4 --> n6
  n1 --> n4
  n7["Reports<br/><small>06</small>"]
  n8["Weekly report<br/><small>07</small>"]
  n9["Share<br/><small>08</small>"]
  n8 --> n9
  n7 --> n8
  n1 --> n7
  n10["No data yet<br/><small>09</small>"]
  n1 --> n10
```

<a id="admin-05_menu"></a>
### Admin · Weekly menu

```mermaid
flowchart LR
  n1["More · Weekly menu<br/><small>empty</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Upload semester menu<br/><small>once per semester</small>"]
  n3["Photos of the printed pages<br/><small>one tile per page</small>"]
  n4["The app reads them<br/><small>progress dial</small>"]
  n5["Check the menu<br/><small>unsure dishes must be checked</small>"]
  n6["Publish<br/><small>disabled until all checked</small>"]
  n7["Weekly menu published<br/><small>with day and time</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n5 --> n6
  n4 --> n5
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n8["Weekly menu<br/><small>each week</small>"]
  style n8 fill:#111,color:#fff,stroke:#111
  n9["Week stepper<br/><small>previous and next week</small>"]
  n10["Open a day<br/><small>meal tabs</small>"]
  n11["Edit dishes<br/><small>Veg mark, highlights, + add dish</small>"]
  n12["Save<br/><small>added to Notifications</small>"]
  n11 --> n12
  n10 --> n11
  n9 --> n10
  n8 --> n9
  n13["Update today's menu<br/><small>meals not started only</small>"]
  style n13 fill:#111,color:#fff,stroke:#111
  n14["Swap, add a special, or remove a dish"]
  n15["Tell students<br/><small>on by default</small>"]
  n16["Students told<br/><small>Kitchen always told</small>"]
  style n16 fill:#D4F25A,color:#111,stroke:#111
  n15 --> n16
  n14 --> n15
  n13 --> n14
```

<a id="admin-06_rewards"></a>
### Admin · Rewards

```mermaid
flowchart LR
  n1["More · Rewards<br/><small>catalogue and budget</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Reward row<br/><small>tap</small>"]
  n3["Edit reward<br/><small>name and credit ruler 10 to 500</small>"]
  n4["Save changes<br/><small>students who redeemed keep it</small>"]
  n3 --> n4
  n5["Delete reward"]
  n3 --> n5
  n2 --> n3
  n1 --> n2
  n6["Add a reward<br/><small>empty sheet</small>"]
  n7["Save<br/><small>students see it at once</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n1 --> n6
  n8["Rules<br/><small>credit rules</small>"]
  n9["Rule<br/><small>tap to change, -10 to +10</small>"]
  n10["Save rule<br/><small>from the next meal, saved in History</small>"]
  style n10 fill:#D4F25A,color:#111,stroke:#111
  n9 --> n10
  n11["Reset to defaults<br/><small>student page values</small>"]
  n9 --> n11
  n8 --> n9
  n1 --> n8
  n12["Redemptions<br/><small>segment</small>"]
  n13["List only, no screens yet"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n1 --> n12
```

<a id="admin-07_more_and_sign_in"></a>
### Admin · Sign in and More

```mermaid
flowchart LR
  n1["Sign in<br/><small>shared four-digit staff password</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Today<br/><small>tab bar: Today, Community, Results, More</small>"]
  n1 --> n2
  n3["More<br/><small>last tab</small>"]
  style n3 fill:#111,color:#fff,stroke:#111
  n4["Group 1"]
  n5["Weekly menu<br/><small>see menu map</small>"]
  n4 --> n5
  n6["Wednesday pass"]
  n4 --> n6
  n7["Outings"]
  n4 --> n7
  n8["Rewards<br/><small>see rewards map</small>"]
  n4 --> n8
  n9["Spare food"]
  n4 --> n9
  n3 --> n4
  n10["Group 2"]
  n11["People and access<br/><small>Super Admin stays here</small>"]
  n10 --> n11
  n12["History"]
  n10 --> n12
  n13["Sign out"]
  n14["Sign in"]
  style n14 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n13 --> n14
  n10 --> n13
  n3 --> n10
```

## Vendor

<a id="vendor-01_issues_only"></a>
### Vendor · Issues sent to you

_The vendor never sees the headcount. Open: the Admin screens still say Log vendor reply (decision pending)._

```mermaid
flowchart LR
  n1["Sign in<br/><small>vendor role</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Issues for you<br/><small>only what the Admin sent</small>"]
  n3["Issue<br/><small>tap a row</small>"]
  n4["Issue sheet<br/><small>what, where, since when</small>"]
  n5["Will fix<br/><small>03</small>"]
  n6["Send reply<br/><small>to the Admin</small>"]
  n7["Reply sent"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n5 --> n6
  n4 --> n5
  n8["Can't fix<br/><small>04</small>"]
  n9["Send reply<br/><small>with a reason</small>"]
  n10["Reply sent"]
  style n10 fill:#D4F25A,color:#111,stroke:#111
  n9 --> n10
  n8 --> n9
  n4 --> n8
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n11["Nothing waiting<br/><small>05</small>"]
  n1 --> n11
  n12["Sign out"]
  n13["Sign in"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n1 --> n12
```

## Kitchen

<a id="kitchen-01_start_and_close_meal"></a>
### Kitchen · Start and close a meal

```mermaid
flowchart LR
  n1["Kitchen Home<br/><small>before the meal</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Meal starts<br/><small>by itself at the set time, or Start now</small>"]
  n3["Meal is live<br/><small>02</small>"]
  style n3 fill:#D4F25A,color:#111,stroke:#111
  n4["Close meal<br/><small>03 · sheet</small>"]
  n5["Close meal confirm<br/><small>waste and shortage stay open</small>"]
  n6["Meal closed<br/><small>04 · 'Closed at 2:10 PM by you'</small>"]
  style n6 fill:#D4F25A,color:#111,stroke:#111
  n7["Closed by mistake? Admin reopens<br/><small>no link on Kitchen Home (16 Dec)</small>"]
  n8["Back to Meal is live"]
  style n8 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n7 -.-> n8
  n6 --> n7
  n5 --> n6
  n4 --> n5
  n3 --> n4
  n9["Nobody closes it"]
  n10["30 minutes after the meal ends (16 Dec)"]
  n11["Closes by itself"]
  style n11 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n10 --> n11
  n9 --> n10
  n3 --> n9
  n2 --> n3
  n1 --> n2
  n12["Approved headcount arrives<br/><small>from the Admin</small>"]
  n13["Shown on Home<br/><small>Kitchen Staff only</small>"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n1 --> n12
```

## Warden

Map 1, "after tapping a student", is the original: `warden/00_flow_map`.

<a id="warden-02_tabs_and_search"></a>
### Warden · Tabs, search and Ask to change

```mermaid
flowchart LR
  n1["Warden app<br/><small>tabs and a round Search button</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Queue<br/><small>soonest outing first</small>"]
  n3["Filters<br/><small>All, Today, Tomorrow, Later</small>"]
  n2 --> n3
  n4["Student row<br/><small>tap</small>"]
  n5["Decide<br/><small>see the decide map</small>"]
  style n5 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n4 --> n5
  n2 --> n4
  n6["Queue is empty<br/><small>19</small>"]
  n2 --> n6
  n7["Offline<br/><small>20 · saved queue, deciding needs a connection</small>"]
  n2 --> n7
  n8["Row with a Change pill<br/><small>25 · guardian asked to change</small>"]
  n9["Change request<br/><small>26</small>"]
  n10["Approve change<br/><small>27</small>"]
  n11["Changed<br/><small>pass updated</small>"]
  style n11 fill:#D4F25A,color:#111,stroke:#111
  n10 --> n11
  n9 --> n10
  n12["Keep as approved<br/><small>28</small>"]
  n13["Kept<br/><small>guardian told</small>"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n9 --> n12
  n8 --> n9
  n2 --> n8
  n1 --> n2
  n14["Out now<br/><small>15</small>"]
  n15["Student<br/><small>tap</small>"]
  n16["Out now detail<br/><small>16 · call or watch video</small>"]
  n15 --> n16
  n14 --> n15
  n17["Nobody out<br/><small>22</small>"]
  n14 --> n17
  n1 --> n14
  n18["Escalated<br/><small>17</small>"]
  n19["Student<br/><small>tap</small>"]
  n20["Decide<br/><small>senior warden cases</small>"]
  style n20 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n19 --> n20
  n18 --> n19
  n21["Nothing escalated<br/><small>23</small>"]
  n18 --> n21
  n1 --> n18
  n22["History<br/><small>18</small>"]
  n23["Student<br/><small>tap</small>"]
  n24["History detail<br/><small>read only, video kept 30 days</small>"]
  n23 --> n24
  n22 --> n23
  n25["No history<br/><small>24</small>"]
  n22 --> n25
  n1 --> n22
  n26["Search<br/><small>round button, every tab</small>"]
  n27["Type a name or last 4 digits<br/><small>first name and last 4 shown</small>"]
  n28["Result<br/><small>where he is now</small>"]
  n29["Decide, Out now detail or History detail<br/><small>by his state</small>"]
  style n29 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n28 --> n29
  n27 --> n28
  n30["No results<br/><small>21</small>"]
  n31["Hint: try the last 4 digits"]
  style n31 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n30 --> n31
  n27 --> n30
  n26 --> n27
  n1 --> n26
```

## Guardian

<a id="guardian-01_link_and_sign_in"></a>
### Guardian · Link and sign in

```mermaid
flowchart LR
  n1["Invite link<br/><small>first time, 48 h, single use</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Activate account<br/><small>student, hostel, who invited</small>"]
  n3["Enter code<br/><small>SMS, 6 digits</small>"]
  n4["Confirm link<br/><small>'Is this your child or ward?'</small>"]
  n5["Yes"]
  n6["You're linked<br/><small>05</small>"]
  style n6 fill:#D4F25A,color:#111,stroke:#111
  n7["Waits for a request"]
  style n7 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n6 --> n7
  n5 --> n6
  n4 --> n5
  n8["No"]
  n9["Call the hostel office<br/><small>nothing is shared</small>"]
  style n9 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n8 --> n9
  n4 --> n8
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n10["Sign in<br/><small>phone number on record</small>"]
  style n10 fill:#111,color:#fff,stroke:#111
  n11["Enter code<br/><small>resend after a timer</small>"]
  n12["Request, or Past answers<br/><small>by what is waiting</small>"]
  style n12 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n11 --> n12
  n10 --> n11
```

<a id="guardian-02_request_to_result"></a>
### Guardian · Outing request to result

```mermaid
flowchart LR
  n1["Request arrives<br/><small>message</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Outing request<br/><small>dial: leave to back-by</small>"]
  n3["Reject"]
  n4["Rejected<br/><small>student is told · 12</small>"]
  style n4 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n3 --> n4
  n2 --> n3
  n5["Accept with video"]
  n6["Record<br/><small>read the sentence and 3-digit code, 10 s</small>"]
  n7["Camera is off<br/><small>16</small>"]
  n8["Open settings"]
  style n8 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n7 -.-> n8
  n6 --> n7
  n9["Code not matched<br/><small>18 · try 2 of 3, checked on the phone</small>"]
  n10["Out of tries<br/><small>20 · request closes</small>"]
  n11["Student may ask again"]
  style n11 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n10 --> n11
  n9 --> n10
  n6 --> n9
  n12["Review<br/><small>code matched chip</small>"]
  n13["Record again<br/><small>max 3 tries</small>"]
  n14["Back to Record"]
  style n14 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n13 -.-> n14
  n12 --> n13
  n15["Send to the warden<br/><small>video goes only to the warden</small>"]
  n16["Send failed<br/><small>17</small>"]
  n17["Try again"]
  style n17 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n16 -.-> n17
  n15 --> n16
  n18["Sent to the warden<br/><small>10 · decision time shown</small>"]
  n19["Withdraw approval<br/><small>sheet 11</small>"]
  n20["Withdrawn<br/><small>not drawn yet</small>"]
  n19 --> n20
  n18 --> n19
  n21["Warden approves"]
  n22["Approved<br/><small>13 · pass works in that time only</small>"]
  style n22 fill:#D4F25A,color:#111,stroke:#111
  n23["Ask to change<br/><small>19 · sheet</small>"]
  n24["Warden decides<br/><small>see Warden map</small>"]
  style n24 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n23 --> n24
  n22 --> n23
  n21 --> n22
  n18 --> n21
  n25["Warden says no"]
  n26["Rejected<br/><small>12</small>"]
  style n26 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n25 --> n26
  n18 --> n25
  n27["No reply before the cutoff"]
  n28["Closed<br/><small>14</small>"]
  style n28 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n27 --> n28
  n18 --> n27
  n15 --> n18
  n12 --> n15
  n6 --> n12
  n5 --> n6
  n2 --> n5
  n1 --> n2
  n29["Past answers<br/><small>15</small>"]
  style n29 fill:#111,color:#fff,stroke:#111
  n30["Counts and a list<br/><small>Video only where one was recorded</small>"]
  n31["Note: a warden may compare videos"]
  style n31 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n30 --> n31
  n29 --> n30
```

## Pass Desk

<a id="pass_desk-01_check_passes"></a>
### Pass Desk · Check passes

```mermaid
flowchart LR
  n1["Before the meal opens<br/><small>Home</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Checking opens at 12:00 PM<br/><small>tap the clock card for the demo</small>"]
  n3["Home · live code and colour<br/><small>changes every 10 s</small>"]
  style n3 fill:#D4F25A,color:#111,stroke:#111
  n4["Student shows the pass<br/><small>glance and compare</small>"]
  n5["Matches<br/><small>nothing is recorded</small>"]
  style n5 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n4 --> n5
  n6["Doesn't match"]
  n7["Student can't show a pass?<br/><small>row</small>"]
  n6 --> n7
  n4 --> n6
  n3 --> n4
  n2 --> n3
  n1 --> n2
  n8["Home · live"]
  style n8 fill:#111,color:#fff,stroke:#111
  n9["Student can't show a pass?<br/><small>row</small>"]
  n10["Check last 4 digits<br/><small>type four digits</small>"]
  n11["Code and colour for that student<br/><small>compare with his phone</small>"]
  n12["Matches<br/><small>closes</small>"]
  style n12 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n11 --> n12
  n13["Doesn't match<br/><small>Not matching</small>"]
  n14["Request a new pass"]
  n15["New pass request"]
  style n15 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n14 -.-> n15
  n13 --> n14
  n16["Check again"]
  n17["Back to the digits"]
  style n17 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n16 -.-> n17
  n13 --> n16
  n11 --> n13
  n10 --> n11
  n9 --> n10
  n18["Request a new pass<br/><small>type four digits</small>"]
  n19["Pick a reason<br/><small>lost phone, code not showing, wrong colour, other</small>"]
  n20["Send to Admin<br/><small>optional note</small>"]
  n21["Waiting<br/><small>Alerts</small>"]
  style n21 fill:#D4F25A,color:#111,stroke:#111
  n22["Admin approves"]
  n23["Approved<br/><small>Alerts</small>"]
  n24["Mark done<br/><small>only this makes it Done</small>"]
  n25["Done"]
  style n25 fill:#D4F25A,color:#111,stroke:#111
  n24 --> n25
  n23 --> n24
  n22 --> n23
  n21 --> n22
  n26["Admin rejects"]
  n27["Rejected<br/><small>Alerts</small>"]
  style n27 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n26 --> n27
  n21 --> n26
  n20 --> n21
  n19 --> n20
  n18 --> n19
  n9 --> n18
  n8 --> n9
```

<a id="pass_desk-02_report_and_alerts"></a>
### Pass Desk · Report a problem, Alerts and Me

```mermaid
flowchart LR
  n1["Report a problem<br/><small>Home row, '1 open' badge</small>"]
  style n1 fill:#111,color:#fff,stroke:#111
  n2["Can't check passes<br/><small>no frame yet</small>"]
  n1 --> n2
  n3["Crowd at the desk<br/><small>no frame yet</small>"]
  n1 --> n3
  n4["Food running short<br/><small>Which food?</small>"]
  n5["Pick the dish<br/><small>required</small>"]
  n6["Send<br/><small>goes to the kitchen at once</small>"]
  n7["Sent<br/><small>saved on this phone first</small>"]
  style n7 fill:#D4F25A,color:#111,stroke:#111
  n6 --> n7
  n8["Offline<br/><small>Saved on this phone</small>"]
  n9["Send now<br/><small>when online</small>"]
  n8 --> n9
  n6 --> n8
  n5 --> n6
  n4 --> n5
  n1 --> n4
  n10["Something else<br/><small>no frame yet</small>"]
  n1 --> n10
  n11["Open problems<br/><small>list with a status word</small>"]
  n12["Problem<br/><small>tap</small>"]
  n13["Status: sent, seen or fixed"]
  style n13 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n12 --> n13
  n11 --> n12
  n1 --> n11
  n14["Alerts<br/><small>tab</small>"]
  style n14 fill:#111,color:#fff,stroke:#111
  n15["Reissue requests<br/><small>Waiting, Approved, Done, Rejected</small>"]
  n16["Approved<br/><small>tap</small>"]
  n17["Mark done<br/><small>only way to Done</small>"]
  n16 --> n17
  n15 --> n16
  n14 --> n15
  n18["Me<br/><small>tab</small>"]
  style n18 fill:#111,color:#fff,stroke:#111
  n19["Role, mess and sign out"]
  style n19 fill:#E4E4DE,color:#111,stroke:#E4E4DE
  n18 --> n19
```
