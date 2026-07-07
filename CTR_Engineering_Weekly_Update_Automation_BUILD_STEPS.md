# Build Steps: CTR Engineering Weekly Update Automation
Companion to `CTR_Engineering_Weekly_Update_Automation_README.md`. That file explains the *design*; this file is the literal click-by-click / type-this build guide for doing the work on the approved Microsoft 365 work computer, with no AI tool available there. Follow the sections in order — each one builds on the last.

Print or keep this file open on a second device/screen while you work, and check off each step as you complete it.

---

## Part 1 — Create the SharePoint Lists

Do this in a browser, on your SharePoint site. Go to the site → gear icon (top right) → **Site contents** → **+ New** → **List** → **Blank list** for each of the four lists below.

Every SharePoint list starts with one column called **Title** that cannot be deleted. Instead of deleting it, rename its display name to whatever the first column below says (e.g. "Applicant"). To rename it: open the list → gear icon → **List settings** → click **Title** under Columns → change the "Column name" box → **OK**.

To add every other column: open the list → click **+ Add column** (far right of the column headers) → pick the type → name it → set choices if it's a Choice column → **Save**.

### List 1 of 4: `CTR Engineering Assignment Tracker`
This is the live master tracker. One row = one application/project assignment.

| Column name | Type | Choice values (if Choice) / notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | |
| RUSBorrowerID | Single line of text | |
| Program | Choice | PACE, New ERA, Other |
| GFR | Person | Allow selection of: **People Only** |
| Finance | Person | People Only |
| Engineer | Person | People Only. This is the field the app filters on. |
| TempEngineer | Person | People Only. Leave blank unless someone is temporarily covering. |
| EngineerPriority | Choice | N/A, 1, 2, 3, 4 |
| SOPApplies | Choice | Yes, No, N/A |
| EMDraftStarted | Choice | Yes, No, N/A |
| HE4 | Choice | Yes, No, N/A |
| NewEMStatus | Choice | Not Started, Working, Waiting, Deficiencies, Complete, On Hold, Withdrawn, N/A |
| LastEngineeringActions | Multiple lines of text | Plain text (turn OFF "enhanced rich text"), no more than 6 lines shown |
| LastActionDate | Date and Time | Date Only |
| NextEngineeringActions | Multiple lines of text | Plain text |
| NextActionDate | Date and Time | Date Only |
| DeficienciesOrIssues | Multiple lines of text | Plain text |
| ChangeRequestStatus | Choice | No, Yes, No Response Yet, Withdrawn, N/A |
| ChangeNotes | Multiple lines of text | Plain text |
| ProjectDescription | Multiple lines of text | Plain text |
| AdditionalNotes | Multiple lines of text | Plain text |
| LastUpdatedBy | Person | People Only |
| LastUpdatedTime | Date and Time | Date and Time (not Date Only) |
| WeekEnding | Date and Time | Date Only |
| ReviewerNeedsAttention | Yes/No | Default: No |

### List 2 of 4: `CTR Weekly Update History`
Audit log. One row = one submitted project update for one week. Never edited after creation, only appended to.

| Column name | Type | Notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | |
| WeekEnding | Date and Time | Date Only |
| MasterTrackerItemID | Number | No decimals |
| RUSBorrowerID | Single line of text | |
| Program | Single line of text | Copied value, plain text is fine here |
| Engineer | Person | People Only |
| NewEMStatus | Single line of text | Copied value |
| LastEngineeringActions | Multiple lines of text | Plain text |
| LastActionDate | Date and Time | Date Only |
| NextEngineeringActions | Multiple lines of text | Plain text |
| NextActionDate | Date and Time | Date Only |
| DeficienciesOrIssues | Multiple lines of text | Plain text |
| ChangeRequestStatus | Single line of text | Copied value |
| ChangeNotes | Multiple lines of text | Plain text |
| AdditionalNotes | Multiple lines of text | Plain text |
| SubmittedBy | Person | People Only |
| SubmittedTime | Date and Time | Date and Time |

### List 3 of 4: `CTR App Settings`
Small config list, one row per setting.

| Column name | Type | Notes |
|---|---|---|
| Title | (default, no rename needed) Single line of text | This holds the setting name, e.g. "CurrentWeekEnding" or "ReviewerEmail" |
| SettingValue | Single line of text | Holds the value |

After creating it, add two rows: one with Title = `CurrentWeekEnding` and SettingValue = this week's date (as text, e.g. `2026-07-10`); one with Title = `ReviewerEmail` and SettingValue = the reviewer's email address.

### List 4 of 4: `CTR Temp Assignment`
Tracks temporary engineer coverage so it can be reversed automatically.

| Column name | Type | Notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | For readability — copy the Applicant name from the affected tracker row |
| MasterTrackerItemID | Number | ID of the row in `CTR Engineering Assignment Tracker` this applies to |
| OriginalEngineer | Person | People Only |
| TempEngineer | Person | People Only |
| StartDate | Date and Time | Date Only |
| EndDate | Date and Time | Date Only |

**Checkpoint:** you should now have 4 lists, all visible in Site Contents. Open each one and confirm the column count matches the tables above before moving to Part 2.

---

## Part 2 — Build the Power Apps Canvas App

Go to **make.powerapps.com** → **+ Create** → **Blank app** → **Canvas app from blank** → name it `CTR Engineering Updates` → format **Tablet**.

### 2.1 Connect the data sources
Left sidebar → **Data** → **Add data** → search **SharePoint** → connect to your site → select all 4 lists (CTR Engineering Assignment Tracker, CTR Weekly Update History, CTR App Settings, CTR Temp Assignment). Do this once; all screens can use them afterward.

### 2.2 App.OnStart
Click **App** in the left-hand tree (top of the screen list) → in the formula bar next to **OnStart**, paste:
```powerfx
ClearCollect(
    colMyProjects,
    Filter(
        'CTR Engineering Assignment Tracker',
        Engineer.Email = User().Email
    )
);
Set(
    gblWeekEnding,
    DateValue(LookUp('CTR App Settings', Title = "CurrentWeekEnding").SettingValue)
);
```
This is what makes identity automatic: it reads the signed-in user's email and filters to just their rows. There is no name-picker anywhere in this screen.

### 2.3 Screen 1: "My CTR Assignments"
Rename the default screen (right-click in the Screens list → Rename) to `My CTR Assignments`.

Add these controls (Insert tab → pick each control type):

**Top bar:**
- Label `lblEngineerName` — Text property: `User().FullName`
- Label `lblWeekEnding` — Text property: `"Week Ending: " & Text(gblWeekEnding, "mm/dd/yyyy")`
- Button `btnRefresh` — Text: "Refresh". OnSelect:
  ```powerfx
  ClearCollect(colMyProjects, Filter('CTR Engineering Assignment Tracker', Engineer.Email = User().Email))
  ```
- Button `btnSubmitAll` — Text: "Submit Weekly Updates". OnSelect: see 2.4 below.

**Main gallery:**
- Insert → Gallery → **Blank vertical gallery**, name it `galMyProjects`. Items property:
  ```powerfx
  colMyProjects
  ```
- Inside the gallery template, add one control per column, bound like this (select each control, set its **Default** property to the formula shown, and its **OnChange** to the matching `Patch` line so edits are held in the collection immediately):

  | Field | Control | Default property | OnChange |
  |---|---|---|---|
  | Applicant (read-only) | Label | `ThisItem.Applicant` | — |
  | RUSBorrowerID (read-only) | Label | `ThisItem.RUSBorrowerID` | — |
  | Program (read-only) | Label | `ThisItem.Program` | — |
  | EngineerPriority (read-only) | Label | `ThisItem.EngineerPriority` | — |
  | ProjectDescription (read-only) | Label | `ThisItem.ProjectDescription` | — |
  | NewEMStatus | Dropdown `ddStatus` | Items: `["Not Started","Working","Waiting","Deficiencies","Complete","On Hold","Withdrawn","N/A"]`; Default: `ThisItem.NewEMStatus` | `Patch(colMyProjects, ThisItem, {NewEMStatus: ddStatus.Selected.Value})` |
  | LastEngineeringActions | Text input `txtLastAction` | `ThisItem.LastEngineeringActions` | `Patch(colMyProjects, ThisItem, {LastEngineeringActions: txtLastAction.Text})` |
  | LastActionDate | Date picker `dpLastActionDate` | `ThisItem.LastActionDate` | `Patch(colMyProjects, ThisItem, {LastActionDate: dpLastActionDate.SelectedDate})` |
  | NextEngineeringActions | Text input `txtNextAction` | `ThisItem.NextEngineeringActions` | `Patch(colMyProjects, ThisItem, {NextEngineeringActions: txtNextAction.Text})` |
  | NextActionDate | Date picker `dpNextActionDate` | `ThisItem.NextActionDate` | `Patch(colMyProjects, ThisItem, {NextActionDate: dpNextActionDate.SelectedDate})` |
  | DeficienciesOrIssues | Text input `txtDeficiencies` | `ThisItem.DeficienciesOrIssues` | `Patch(colMyProjects, ThisItem, {DeficienciesOrIssues: txtDeficiencies.Text})` |
  | ChangeRequestStatus | Dropdown `ddChangeReq` | Items: `["No","Yes","No Response Yet","Withdrawn","N/A"]`; Default: `ThisItem.ChangeRequestStatus` | `Patch(colMyProjects, ThisItem, {ChangeRequestStatus: ddChangeReq.Selected.Value})` |
  | ChangeNotes | Text input `txtChangeNotes` | `ThisItem.ChangeNotes` | `Patch(colMyProjects, ThisItem, {ChangeNotes: txtChangeNotes.Text})` |
  | AdditionalNotes | Text input `txtAdditionalNotes` | `ThisItem.AdditionalNotes` | `Patch(colMyProjects, ThisItem, {AdditionalNotes: txtAdditionalNotes.Text})` |

- Overdue highlight: select the gallery template's background rectangle, set **Fill** to:
  ```powerfx
  If(ThisItem.NextActionDate < Today() && ThisItem.NewEMStatus <> "Complete", RGBA(255, 230, 230, 1), RGBA(255, 255, 255, 1))
  ```

### 2.4 btnSubmitAll.OnSelect (the actual save/submit logic)
Paste this into the **OnSelect** property of `btnSubmitAll`:
```powerfx
ForAll(
    colMyProjects,
    Patch(
        'CTR Engineering Assignment Tracker',
        LookUp('CTR Engineering Assignment Tracker', ID = ID),
        {
            NewEMStatus: NewEMStatus,
            LastEngineeringActions: LastEngineeringActions,
            LastActionDate: LastActionDate,
            NextEngineeringActions: NextEngineeringActions,
            NextActionDate: NextActionDate,
            DeficienciesOrIssues: DeficienciesOrIssues,
            ChangeRequestStatus: ChangeRequestStatus,
            ChangeNotes: ChangeNotes,
            AdditionalNotes: AdditionalNotes,
            LastUpdatedBy: User(),
            LastUpdatedTime: Now(),
            WeekEnding: gblWeekEnding
        }
    )
);
ForAll(
    colMyProjects,
    Patch(
        'CTR Weekly Update History',
        Defaults('CTR Weekly Update History'),
        {
            Applicant: Applicant,
            WeekEnding: gblWeekEnding,
            MasterTrackerItemID: ID,
            RUSBorrowerID: RUSBorrowerID,
            Program: Text(Program.Value),
            Engineer: Engineer,
            NewEMStatus: Text(NewEMStatus.Value),
            LastEngineeringActions: LastEngineeringActions,
            LastActionDate: LastActionDate,
            NextEngineeringActions: NextEngineeringActions,
            NextActionDate: NextActionDate,
            DeficienciesOrIssues: DeficienciesOrIssues,
            ChangeRequestStatus: Text(ChangeRequestStatus.Value),
            ChangeNotes: ChangeNotes,
            AdditionalNotes: AdditionalNotes,
            SubmittedBy: User(),
            SubmittedTime: Now()
        }
    )
);
Notify("Updates submitted successfully.", NotificationType.Success);
ClearCollect(colMyProjects, Filter('CTR Engineering Assignment Tracker', Engineer.Email = User().Email));
```
Note: `Patch(..., User(), ...)` on a Person column works directly in Power Apps when writing through the native SharePoint connector's `Patch` function — you do not need the raw claims/odata object; Power Apps resolves `User()` to the current user's SharePoint identity automatically for Person columns.

**This whole block is what Section 7 of the README describes**: edits live only in `colMyProjects` until this one button runs both `ForAll` patches, at which point the Master Tracker and History list both update immediately and the Reviewer Dashboard (built next) reflects it right away.

### 2.5 Screen 2: "Reviewer Dashboard"
Insert → new screen → rename `Reviewer Dashboard`. Restrict visibility to reviewers/admins (2.7 covers how).

Add a gallery `galAllProjects`, Items:
```powerfx
'CTR Engineering Assignment Tracker'
```
Add filter buttons above it, each setting a variable and re-pointing the gallery. Example — add 7 small buttons, one per dashboard view from README Section 11:

| Button text | OnSelect |
|---|---|
| All | `Set(gblFilter, "All")` |
| Missing Updates | `Set(gblFilter, "Missing")` |
| Overdue | `Set(gblFilter, "Overdue")` |
| Deficiencies | `Set(gblFilter, "Deficiencies")` |
| Waiting | `Set(gblFilter, "Waiting")` |
| Completed This Week | `Set(gblFilter, "Completed")` |
| Priority | `Set(gblFilter, "Priority")` |
| Unassigned | `Set(gblFilter, "Unassigned")` |

Set `galAllProjects.Items` to:
```powerfx
Switch(
    gblFilter,
    "Missing", Filter('CTR Engineering Assignment Tracker', IsBlank(LastUpdatedTime) || LastUpdatedTime < gblWeekEnding),
    "Overdue", Filter('CTR Engineering Assignment Tracker', NextActionDate < Today() && NewEMStatus.Value <> "Complete"),
    "Deficiencies", Filter('CTR Engineering Assignment Tracker', NewEMStatus.Value = "Deficiencies"),
    "Waiting", Filter('CTR Engineering Assignment Tracker', NewEMStatus.Value = "Waiting"),
    "Completed", Filter('CTR Engineering Assignment Tracker', NewEMStatus.Value = "Complete" && LastUpdatedTime >= gblWeekEnding),
    "Priority", Filter('CTR Engineering Assignment Tracker', EngineerPriority.Value = "1" || EngineerPriority.Value = "2"),
    "Unassigned", Filter('CTR Engineering Assignment Tracker', IsBlank(Engineer)),
    'CTR Engineering Assignment Tracker'
)
```
Add a "Workload by Engineer" summary lower on the screen using another gallery grouped with:
```powerfx
GroupBy('CTR Engineering Assignment Tracker', "Engineer", "GroupedRows")
```

### 2.6 Screen 3: "New Project Intake"
Insert → new screen → rename `New Project Intake`. Reviewer/admin only (2.7 below).

Add an **Edit form** control (`frmNewProject`), Data source: `CTR Engineering Assignment Tracker`, DefaultMode: `FormMode.New`. Include these fields on the form (use the field picker on the right panel): Applicant, RUSBorrowerID, Program, GFR, Finance, Engineer, EngineerPriority, ProjectDescription.

For the GFR/Engineer/Finance fields, the form will automatically render a People Picker card since those are Person columns — this is what makes "a new GFR or Engineer just needs to exist in the directory" true; you don't maintain any separate list of names.

Add button `btnSaveNewProject`, OnSelect:
```powerfx
SubmitForm(frmNewProject)
```
And on `frmNewProject.OnSuccess`:
```powerfx
Notify("Project created.", NotificationType.Success);
ResetForm(frmNewProject);
Navigate('Reviewer Dashboard', ScreenTransition.None)
```

### 2.7 Restricting Reviewer/Admin screens
Simplest approach with no extra list: hardcode the reviewer/admin email(s) in a global variable and gate navigation.

In **App.OnStart**, add:
```powerfx
Set(gblIsReviewer, User().Email in ["reviewer1@yourorg.gov","reviewer2@yourorg.gov"]);
```
On the navigation button/menu items that go to `Reviewer Dashboard` and `New Project Intake`, set their `Visible` property to `gblIsReviewer`. Replace the email list with your actual reviewer/admin addresses.

### 2.8 Save and publish
File → Save → Publish this version. Share the app (File → Share) with the engineers (Can Use) and reviewers (Can Use); if you used a security group, share with the group instead of individuals.

---

## Part 3 — Build the Power Automate Flows

Go to **make.powerautomate.com** → **My flows** → **+ New flow**, build each of the following. All are **Automated cloud flow** unless noted as Scheduled.

### 3.1 Weekly Reminder
- Trigger: **Recurrence** — Frequency: Week, on Monday, time 8:00 AM (your timezone).
- Action: **Get items** (SharePoint) — List: `CTR Engineering Assignment Tracker`. Add a filter query if you only want active (non-Complete/non-Withdrawn) rows: `NewEMStatus ne 'Complete' and NewEMStatus ne 'Withdrawn'`.
- Action: **Apply to each** over the Get items result.
  - Inside: **Send an email (V2)** (Office 365 Outlook) — To: `Engineer` (use the dynamic content "Email" under the Engineer person field) → Subject: "Weekly CTR update reminder" → Body: reference `Applicant`, `NewEMStatus`.
- To avoid emailing the same engineer once per project, add a **Compose** + dedupe step, or simpler: after Get items, add a **Select** action to pull out just `Engineer Email`, then a **Compose** with `union()` isn't natively available — simplest robust option: group manually by skipping dedupe and accepting one email per assigned project (engineers with several projects get several short emails), or use a **Filter array** + a second **Apply to each** over a manually deduplicated list held in `CTR App Settings`. For v1, one email per project row is acceptable and simplest to build correctly.

### 3.2 Missing Updates Alert
- Trigger: Recurrence — Weekly, Thursday, 2:00 PM.
- Action: **Get items** — List: `CTR Engineering Assignment Tracker`, Filter query:
  ```
  LastUpdatedTime lt '@{formatDateTime(startOfWeek(utcNow()), 'yyyy-MM-ddTHH:mm:ssZ')}'
  ```
  (Replace `startOfWeek` logic with a **Compose** action beforehand if your environment's expression editor doesn't accept the nested function directly — build the ISO date string first with `formatDateTime(...)`, store it in a Compose, then reference `outputs('Compose')` in the filter query.)
- Action: **Apply to each** → **Send an email (V2)** to both `Engineer` and the `ReviewerEmail` value (get it first with a **Get items** on `CTR App Settings` filtered to `Title eq 'ReviewerEmail'`, then reference `SettingValue`).

### 3.3 Reviewer Summary
- Trigger: Recurrence — Weekly, Friday, 9:00 AM.
- Action: **Get items** — List: `CTR Engineering Assignment Tracker` (no filter, get all).
- Action: **Compose** blocks (one each) using `length(filter(...))`-style expressions, or simpler for a first version: five separate **Get items** calls, each with its own `$filter` (Deficiencies, Waiting, Complete-this-week, Overdue, Missing), each followed by a **Compose** capturing `length(outputs('Get_items'))`.
- Final action: **Send an email (V2)** to the reviewer, body referencing each Compose count, e.g. "Deficiencies: @{outputs('Compose_Deficiencies')}".

### 3.4 Deficiency/Complete Notification
- Trigger: **When an item is created or modified** (SharePoint) — List: `CTR Engineering Assignment Tracker`.
- Action: **Condition** — `NewEMStatus` is equal to `Deficiencies` **Or** `NewEMStatus` is equal to `Complete`.
  - If yes: **Send an email (V2)** to the reviewer email (looked up from `CTR App Settings` as in 3.2), subject referencing `Applicant` and the new status.
- Add a **Trigger Condition** (in the trigger's settings, "Settings" gear) so the flow only fires when `NewEMStatus` actually changed, to avoid re-firing on every unrelated edit: `@not(equals(triggerBody()?['NewEMStatus']?['Value'], trigger().outputs.body?['NewEMStatus']?['Value']))` — if this expression is awkward to validate in your environment, it's fine to skip it for v1 and just accept the flow re-checking the condition on every save (harmless, just an extra condition check).

### 3.5 New Project Assigned
- Trigger: **When an item is created** (SharePoint) — List: `CTR Engineering Assignment Tracker`.
- Action: **Send an email (V2)** — To: the `Engineer` and `GFR` person fields' Email (dynamic content) — Subject: "New CTR project assigned to you" — Body: reference `Applicant`, `Program`, `RUSBorrowerID`.

### 3.6 Temp Assignment Swap
- Trigger: Recurrence — Daily, 6:00 AM.
- Action: **Get items** — List: `CTR Temp Assignment`, Filter query: `StartDate le '@{utcNow()}' and EndDate ge '@{utcNow()}'`.
- Action: **Apply to each**:
  - **Update item** (SharePoint) on `CTR Engineering Assignment Tracker`, Id: `MasterTrackerItemID` from the current temp-assignment row, set `Engineer` to the `TempEngineer` person value.
- Second **Get items** on `CTR Temp Assignment` filtered to `EndDate lt '@{utcNow()}'` (already ended), **Apply to each**: **Update item** on the tracker setting `Engineer` back to `OriginalEngineer`.

### 3.7 Submit Weekly Updates (optional server-side variant)
Section 2.4 already handles submit entirely inside Power Apps with direct `Patch` calls — no flow is required for it. Only build this flow instead of 2.4 if you'd rather centralize the write logic outside the app (e.g. so multiple future apps can reuse it): trigger **PowerApps (V2)**, accept a text input `UpdatesJSON`, add a **Parse JSON** action, then **Apply to each** with **Update item** + **Create item** actions mirroring the fields in 2.4. For a first build, skip this and use 2.4 — it's simpler and has fewer moving parts to debug on a locked-down machine.

---

## Part 4 — Migrate the Existing Excel Data

1. Make a copy of `Engineering Assignments Summary 07-02-26.xlsx` before touching anything.
2. Open the copy, go to the **All CTR App Assignment Summary** tab only.
3. Clean up before import:
   - **Engineer / GFR / Finance columns**: replace every first-name-only or nickname entry with the person's full name exactly as it appears in your organization's directory (Outlook address book), so Power Apps' People Picker can match them. Fix inconsistent casing (e.g. "FRANK GUARDINI" → "Frank Guardini").
   - **Change Request column**: for every row where this currently holds a paragraph of text rather than a short Yes/No/Withdrawn-type value, add a new column next to it and manually classify each into one of: No, Yes, No Response Yet, Withdrawn, N/A. Keep the original paragraph — it will become `ChangeNotes`.
   - Confirm each row is one project/application (already true for this tab).
4. In SharePoint, open `CTR Engineering Assignment Tracker` → **Grid view** (View options → Edit in grid view isn't for bulk import; instead use **Import from Excel**: List → Integrate → Export to Excel isn't for import — use **Power Automate** or the built-in **"Import Spreadsheet"** app template if available in your tenant, or the simplest reliable path: manually copy/paste column by column from Excel into SharePoint Grid View for the 69 rows — with 69 rows this is very manageable by hand and avoids any import-tool quirks with Person-column matching).
5. When pasting into a Person column in Grid View, SharePoint will try to resolve the typed name against the directory — confirm each resolves correctly (a red underline means it didn't match; fix the spelling).
6. Validate 10–15 sample rows against the original spreadsheet before telling engineers to start using the app.
7. Do not backfill `CTR Weekly Update History` with old data — it starts empty and fills up from the first real submission onward.

---

## Part 5 — Test Before Go-Live

Go through this checklist yourself, logged in as a test engineer account if one is available, before rolling out:

- [ ] Opening the app as an engineer shows only that engineer's rows (confirm by checking a different engineer's account/impersonation if possible).
- [ ] Editing a field updates it visually right away without saving.
- [ ] Clicking "Submit Weekly Updates" once updates every edited row in `CTR Engineering Assignment Tracker` (check LastUpdatedTime changed).
- [ ] Each submitted row created exactly one matching record in `CTR Weekly Update History`.
- [ ] Reviewer Dashboard filter buttons each show the expected subset (spot-check one row per filter).
- [ ] Unassigned rows appear in the "Unassigned" filter.
- [ ] New Project Intake creates a row visible immediately to the assigned engineer's "My CTR Assignments" screen.
- [ ] Weekly Reminder / Missing Updates Alert / Reviewer Summary flows run successfully on manual test-trigger ("Test" button in Power Automate) before trusting the schedule.
- [ ] Temp Assignment Swap correctly moves and reverts an Engineer field across a short test date range.

Once every box is checked, you're at the acceptance criteria in README Section 14.
