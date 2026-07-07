# README: CTR Engineering Weekly Update Automation
Focused only on the “All CTR App Assignment Summary” process.

Purpose: Replace the manual weekly status-update process with a secure Microsoft 365 workflow where each engineer updates all assigned projects in one screen, submits once, and the reviewer sees a clean dashboard. The real implementation should be built on the work computer inside the organization’s approved Microsoft 365 environment.

## 1. Recommendation
Do not build the real version in an external environment and do not upload live work data into outside tools. Use this README as the build guide, then implement directly on the work computer using approved Microsoft tools.
- SharePoint List for the master assignment tracker
- SharePoint List for weekly update history
- Power Apps for the one-screen engineer update form
- Power Automate for submit, reminders, notifications, and history logging
- Excel or Power BI for reviewer reporting, depending on what IT allows

## 2. Target User Experience
Engineer experience: The engineer opens one app page called “My CTR Assignments,” sees only their assigned projects, updates the status columns directly in a clean table/gallery, and clicks “Submit Weekly Updates” once. If the engineer has 12 projects, the engineer still submits once.

Reviewer experience: The reviewer opens a dashboard and immediately sees missing updates, overdue next actions, projects with deficiencies, complete projects awaiting review, priority projects, and workload by engineer.

## 3. SharePoint Lists to Create
| List Name | Purpose | Stores |
|---|---|---|
| CTR Engineering Assignment Tracker | Main live tracker. One row per application/project assignment. This replaces direct weekly editing of the Excel sheet. | Latest/current status only. |
| CTR Weekly Update History | Audit/history log. One row per project update per week. | Every submitted weekly update. |
| CTR App Settings | Optional small configuration list for admin settings such as week ending date and reviewer email. | Makes flows easier to maintain. |

GFR and Engineer are **Person** fields, not fixed choice lists. A Person field resolves live against the organization's Microsoft 365/Azure AD directory, so a brand-new hire or a newly assigned GFR is selectable the moment they exist as a user in the tenant — no list or schema update needed when staffing changes. See Section 8 for how new project rows (and their new GFR/Engineer) get created.

## 4. Master Tracker Schema
Create these fields in the SharePoint list “CTR Engineering Assignment Tracker.” Use the existing Excel header names where possible so the migration is familiar to the team.
| Column | SharePoint Type | Notes |
|---|---|---|
| Applicant | Single line text | From Applicant (LOI Submitter). |
| RUSBorrowerID | Single line text | From Rus Borr Id. Keep as text to preserve leading zeros. |
| Program | Choice | PACE, New ERA, Other. |
| GFR | Person | Use Person, not text. See Section 9 for name-cleanup needed before migration. |
| Finance | Person | Finance owner. Same cleanup caution as GFR. |
| Engineer | Person | Critical field used to show each engineer only their assigned projects, via `Engineer.Email = User().Email` — see Section 7. |
| TempEngineer | Person (optional) | Temporary reassignment target. See Section 9. |
| EngineerPriority | Choice | N/A, 1, 2, 3, 4. |
| SOPApplies | Choice | Yes, No, N/A. |
| EMDraftStarted | Choice | Yes, No, N/A. |
| HE4 | Choice | Yes, No, N/A. |
| NewEMStatus | Choice | Not Started, Working, Waiting, Deficiencies, Complete, On Hold, Withdrawn, N/A. |
| LastEngineeringActions | Multiple lines text | What was done most recently. |
| LastActionDate | Date only | Date of most recent engineering action. |
| NextEngineeringActions | Multiple lines text | What needs to happen next. |
| NextActionDate | Date only | Upcoming action date. |
| DeficienciesOrIssues | Multiple lines text | Snapshot of deficiencies or issues. |
| ChangeRequestStatus | Choice | No, Yes, No Response Yet, Withdrawn, N/A. Derived from the existing Excel "Change Request" column during migration — see Section 9. |
| ChangeNotes | Multiple lines text | Full change-request narrative. In the existing Excel sheet this text currently lives directly in the "Change Request" column itself (not a separate notes column) — migrate the full text here unmodified. |
| ProjectDescription | Multiple lines text | Reference only; usually not edited weekly. |
| AdditionalNotes | Multiple lines text | Other notes for reviewer. |
| LastUpdatedBy | Person | Auto-filled when engineer submits. |
| LastUpdatedTime | Date and time | Auto-filled when engineer submits. |
| WeekEnding | Date only | Current reporting week for the latest update. |
| ReviewerNeedsAttention | Yes/No | Auto-set if status indicates deficiencies, overdue, or complete. |

## 5. Weekly History Schema
| Column | SharePoint Type | Notes |
|---|---|---|
| WeekEnding | Date only | Week this update belongs to. |
| MasterTrackerItemID | Number | ID of the main tracker row. |
| Applicant | Single line text | Copied for easy reporting. |
| RUSBorrowerID | Single line text | Copied for easy reporting. |
| Program | Choice/text | Copied from master tracker. |
| Engineer | Person | Submitting engineer. |
| NewEMStatus | Choice/text | Submitted status. |
| LastEngineeringActions | Multiple lines text | Submitted latest action. |
| LastActionDate | Date only | Submitted latest action date. |
| NextEngineeringActions | Multiple lines text | Submitted next action. |
| NextActionDate | Date only | Submitted next action date. |
| DeficienciesOrIssues | Multiple lines text | Submitted issues. |
| ChangeRequestStatus | Choice/text | Submitted change request status. |
| ChangeNotes | Multiple lines text | Submitted change notes. |
| AdditionalNotes | Multiple lines text | Submitted additional notes. |
| SubmittedBy | Person | Auto-filled from logged-in user. |
| SubmittedTime | Date and time | Auto-filled submission timestamp. |

## 6. Power Apps Screen Design
Create one canvas app named “CTR Engineering Updates.” The key screen is “My CTR Assignments.”
- Top bar: logged-in engineer name, week ending date, refresh button, submit all updates button.
- Main gallery/table: only projects assigned to the logged-in engineer.
- Editable fields per row: New EM Status, Last Engineering Actions, Last Action Date, Next Engineering Actions, Next Action Date, Deficiencies/Issues, Change Request, Change Notes, Additional Notes.
- Read-only reference fields per row: Applicant, RUS Borrower ID, Program, Engineer Priority, Project Description.
- Reviewer/Admin screen: all projects, filters, and dashboard views, plus the New Project Intake form (Section 8).

Power Apps formula examples to give the builder. These are Power Fx formulas, not traditional software code:
```powerfx
Gallery Items: Filter(CTRTracker, Engineer.Email = User().Email)
Highlight overdue rows: If(NextActionDate < Today() && NewEMStatus <> "Complete", true, false)
Submit all updates: ForAll(MyUpdatesCollection, Patch(...))
```

## 7. How an Engineer Fills In and Submits an Update
This is the exact step-by-step flow for the "My CTR Assignments" screen. The engineer never manually picks their own name from a list — that would let anyone open and edit someone else's rows. Identity is always resolved automatically from the signed-in Microsoft 365 session.

1. Engineer opens the app (Teams tab, SharePoint link, or Power Apps mobile) and signs in with their normal work account — the same session already used for email/Teams, no separate login screen.
2. The app reads `User().Email` from that session and filters the gallery to only rows where the Person field Engineer matches it (`Filter(CTRTracker, Engineer.Email = User().Email)`). No dropdown, no manual selection — this happens automatically the instant the screen loads.
3. The engineer sees a table/gallery of only their assigned projects, with the editable columns open for direct inline editing (Choice fields as dropdowns, dates as date pickers, text fields as text boxes).
4. As the engineer edits, changes are held in a local collection (e.g. `MyUpdatesCollection`) in the app — nothing is written back to SharePoint yet, so it's safe to edit multiple rows before submitting.
5. The engineer reviews all edited rows, then clicks **"Submit Weekly Updates" once**, no matter how many projects were changed (1 or 12, same single click).
6. That click triggers the "Submit Weekly Updates" Power Automate flow (Section 10), which patches each edited row into the Master Tracker (stamping LastUpdatedBy and LastUpdatedTime) and writes one new record per updated project into the Weekly History list.
7. The app shows a confirmation (e.g. "12 updates submitted successfully").
8. The update takes effect immediately: the Master Tracker list is the single live source, so the Reviewer Dashboard reflects the change as soon as the Patch completes — real-time if the dashboard reads the SharePoint list directly. If a Power BI report is used instead with scheduled refresh (not DirectQuery), there will be a lag until the next refresh; decide this up front so the reviewer knows what to expect.

## 8. New Project Intake & Assigning a New GFR or Engineer
The flow above only covers editing existing rows. New projects (and staffing changes) need a separate, admin/reviewer-only path so engineers can't create or misassign rows themselves.

- Add a **"New Project Intake"** screen, visible only to reviewers/admins, on the Reviewer/Admin screen from Section 6.
- Fields captured: Applicant, RUSBorrowerID, Program, and GFR/Engineer as **people-picker controls** (e.g. the `Office365Users` connector's `Office365Users.SearchUser()`), which search the live directory — so a brand-new engineer or GFR who just joined the organization is selectable immediately, with no separate setup step in SharePoint or Power Apps.
- On save, a "New Project Assigned" Power Automate flow (add alongside the flows in Section 10) notifies the newly assigned Engineer and GFR by email/Teams that a project has been added to their list, so it doesn't sit unnoticed until the next weekly reminder.
- Because Engineer/GFR are Person fields resolved against the directory rather than a hardcoded Choice list, reassigning a project to a different engineer later is just changing the Person field on that row — no schema change, no app republish.

## 9. Known Data-Quality Issues to Resolve Before Migration
Found by comparing this schema against the actual `All CTR App Assignment Summary` tab. Resolve these during the migration step (Section 11), not after go-live.

- **Engineer/GFR/Finance names are inconsistent** in the current sheet — first-name-only entries ("Thomas", "Vicki"), inconsistent case ("RICARDO LOPEZ-MORI"), and name variants for the same person ("Tori Graves" vs "Victoria (Tori) Graves"). Since these become Person fields matched by email, build a canonical name-to-directory-account mapping and clean the source sheet *before* import, or the `Engineer.Email = User().Email` filter will silently miss rows for affected engineers.
- **10 rows currently have no Engineer assigned**, including a few already marked "Deficiencies." Under the new model these would be invisible in any single engineer's view — add an explicit "Unassigned / Needs Owner" tile to the Reviewer Dashboard (Section 10) so they stay visible.
- **"Change Request" in the source sheet is narrative text, not a status flag** — most rows say "No," but many contain full paragraphs (e.g. policy/DEI/executive-order change narratives). Migration needs to derive a `ChangeRequestStatus` value per row and move the full original text into `ChangeNotes` unmodified — don't truncate it to fit a choice value.
- **Temporary assignment isn't modeled.** The source sheet has `Temp Engineer Assignment` / `Temp Finance Assignment` flag columns plus a separate `Temp Engr Assignments` tab, implying coverage reassignments happen. Model this as its own small SharePoint list (Engineer, TempEngineer, StartDate, EndDate) with a flow that swaps the Engineer field on the affected rows for the date range and reverts automatically — rather than a manual flag with no history.
- **Applicant name is not unique** (e.g., Golden Valley Electric Association and Poudre Valley REA each have two rows for different projects/engineers) — this is legitimate, not a data error, so don't build any matching logic keyed off Applicant name; rely on the SharePoint item ID.
- **Environmental completion status lives outside this tab** (`NewERA_Environmental` / `PACE_Environmental` tabs), while the main tab's `Enviro Complete?` column is currently blank for every row. Treat environmental status as an explicit future-phase integration rather than silently dropping it.

## 10. Power Automate Flows
| Flow | Trigger | Action |
|---|---|---|
| Submit Weekly Updates | Triggered from Power Apps when engineer clicks Submit Weekly Updates. | Updates each main tracker row, creates one history record per project, stamps LastUpdatedBy and LastUpdatedTime. |
| New Project Assigned | Triggered when a new row is created via New Project Intake (Section 8). | Emails/Teams-notifies the newly assigned Engineer and GFR. |
| Weekly Reminder | Scheduled Monday or Wednesday morning. | Emails engineers with assigned projects reminding them to update. |
| Missing Updates Alert | Scheduled Thursday afternoon or Friday morning. | Finds projects with LastUpdatedTime older than current week and emails engineer/reviewer. |
| Reviewer Summary | Scheduled Friday morning. | Sends reviewer a summary of complete, deficient, waiting, overdue, and missing-update projects. |
| Deficiency/Complete Notification | Triggered when status is Deficiencies or Complete. | Notifies reviewer that attention is needed. |
| Temp Assignment Swap | Scheduled daily, or triggered on TempEngineer list start/end date. | Swaps Engineer field to TempEngineer for the date range and reverts afterward. |

## 11. Reviewer Dashboard Views
- Missing Updates This Week: LastUpdatedTime is blank or before current week.
- Overdue Next Actions: NextActionDate is before today and NewEMStatus is not Complete.
- Deficiencies Open: NewEMStatus equals Deficiencies.
- Waiting on Others: NewEMStatus equals Waiting.
- Completed This Week: NewEMStatus equals Complete and LastUpdatedTime is within the current week.
- Priority Items: EngineerPriority equals 1 or 2.
- Workload by Engineer: Group by Engineer and count active projects.
- Unassigned / Needs Owner: Engineer field is blank.

## 12. Migration from Existing Excel
1. Make a clean copy of the existing workbook.
2. Use only the “All CTR App Assignment Summary” tab for this first phase.
3. Clean the header row and confirm each application/project is one row.
4. Resolve the data-quality issues in Section 9 (name normalization, Change Request text split, unassigned rows) in the clean copy before import.
5. Import that tab into the SharePoint list “CTR Engineering Assignment Tracker.”
6. Map the Excel headers to the SharePoint columns listed above.
7. Validate 10–15 sample rows manually before asking engineers to use the app.
8. Do not migrate old weekly notes into the history list unless the reviewer specifically needs that. Start history logging from go-live week.

## 13. Security and IT Notes
- Build only in the organization’s approved Microsoft 365 tenant.
- Do not connect external databases, public AI APIs, personal cloud storage, or personal email accounts.
- Use SharePoint permissions so engineers can edit assigned items and reviewers/managers can view all items. New Project Intake (Section 8) should be restricted to reviewers/admins only.
- Use Microsoft 365 audit/version history for traceability.
- Use fake data for any external troubleshooting screenshots or AI-assisted planning. This applies especially to the Change Request narrative text (Section 9), which can contain sensitive policy/DEI/executive-order commentary — never paste even paraphrased versions into an outside tool.

## 14. Acceptance Criteria
- Engineer can open one screen and see only their assigned projects, identified automatically by their login — no manual name selection.
- Engineer can update all assigned projects and submit once.
- Main tracker shows latest status immediately after submission.
- Weekly history list receives one record per updated project.
- Reviewer can identify missing updates without manually checking the workbook.
- Reviewer can filter by engineer, program, priority, status, deficiencies, overdue next action, and unassigned/no-owner.
- Reviewer/admin can add a new project and assign a new GFR/Engineer without any app or schema change, as long as that person exists in the Microsoft 365 directory.
- Temporary reassignments automatically revert after the covered date range.
- No external systems are required for the first version.

## 15. Prompt for Claude/Codex/Power Platform Builder
Use this prompt only with non-sensitive/fake data unless your organization has approved the tool for company data:
```text
Build a Microsoft 365 low-code solution for CTR engineering weekly updates using SharePoint Lists, Power Apps, and Power Automate. Do not use external databases or external AI. Focus only on the “All CTR App Assignment Summary” workflow. Create a SharePoint master tracker where one row equals one application/project assignment, a weekly update history list where one row equals one project update for one week, a Power Apps screen where each engineer sees all assigned projects (filtered automatically by logged-in identity, not manual selection) and submits all weekly updates once, a reviewer/admin-only New Project Intake screen for adding new projects and assigning new GFR/Engineer via people-picker, and Power Automate flows for submission, history logging, new-project notification, missing-update reminders, overdue alerts, temporary-assignment swaps, and reviewer summaries. Use the schemas and acceptance criteria in this README.
```
