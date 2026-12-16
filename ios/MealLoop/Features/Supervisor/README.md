# Supervisor

**The Supervisor role was removed on 9 December 2026.** Kitchen Staff start and close the meal; the Admin resolves shortages and closes SOS cases (`docs/adr/ADR-006-december-2026-decisions.md`). This folder is the earlier prototype and goes away when the redesign lands. Its reference pack and reports are in git history at 44da52f.

Tabs Home, Alerts, Me (`SupervisorRootView`). Meal history opens from Me only.

| File | What |
|---|---|
| `SupervisorRootView.swift` | Root, tabs, routes. Only a Supervisor session reaches the screens. |
| `SupervisorHomeView(Model).swift` | Not started / in service / closed, Start and Close meal dialogs, SOS tab. |
| `SupervisorAlertsView.swift` | SOS card, Shortages, Waste not recorded, all caught up. |
| `SupervisorShortageView.swift` | Shortage details and Mark resolved. |
| `SupervisorWasteReportView.swift` | The kitchen's waste report, read only. |
| `SupervisorSOSViewModel.swift`, `SupervisorSOSViews.swift` | SOS panel: claim, mark checked, Close case. |
| `SupervisorMeView.swift` | Me, follow-ups, Sign out. |
| `SupervisorHistoryViews.swift` | Meal history and past meal. |
| `SupervisorTaskViewModels.swift` | Alerts, shortage, waste, Me, history and past meal view models. |
| `SupervisorContent.swift` | Content types and the follow-ups every tab counts the same way. |
| `SupervisorCopy.swift`, `SupervisorFormat.swift` | All wording and Supervisor-only formatting. |
| `SupervisorComponents.swift` | Views only this role uses (status with an ink dot, task row, page header). |

Rules: starting and closing go through `MealStateRepository`, which drives every role and moves the story clock;
view models never decide a rule or move the clock. Closing resolves no shortage and completes no waste report.
Waste is read only (the repository refuses a Supervisor save). Only the Supervisor closes an SOS case.
