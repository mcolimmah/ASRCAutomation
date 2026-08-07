# CTR Engineering Weekly Update Automation — Master Build Guide

**One single document, start to finish.** Everything you need to build this project from a completely empty SharePoint site to a fully working, tested system — SharePoint lists, Power Apps app, Power Automate flows, data migration, and final sign-off testing — with a verification checkpoint after every major step. No other document is required to complete the build; this one supersedes needing to flip between separate design/build/reference files.

This guide already has every real bug found during a full rehearsal build corrected into the instructions below — you are not expected to discover any of these problems yourself. Where something is worth explaining (not just clicking), a **Why** note is included so you understand what you're building, not just what to click.

---

## Table of Contents

- [Part 0 — Before You Start](#part-0--before-you-start)
- [Part 1 — Create the SharePoint Lists](#part-1--create-the-sharepoint-lists)
- [Part 2 — Build the Power Apps Canvas App](#part-2--build-the-power-apps-canvas-app)
- [Part 3 — Build the Power Automate Flows](#part-3--build-the-power-automate-flows)
- [Part 4 — Migrate the Existing Excel Data](#part-4--migrate-the-existing-excel-data)
- [Part 5 — Final Pre-Go-Live Test Checklist](#part-5--final-pre-go-live-test-checklist)
- [Appendix A — Troubleshooting Quick Reference](#appendix-a--troubleshooting-quick-reference)
- [Appendix B — PowerShell Script Alternative (SharePoint Lists Only)](#appendix-b--powershell-script-alternative-sharepoint-lists-only)
- [Appendix C — Quick Links](#appendix-c--quick-links)

---

## Part 0 — Before You Start

### What this project is

Replacing a shared Excel workbook (`Engineering Assignments Summary`) — which engineers manually edit and a reviewer manually scans — with a Microsoft 365 low-code app. Each engineer opens one screen, sees only their own assigned projects, edits status fields, clicks submit once. A reviewer gets a live dashboard plus a weekly email summary, instead of manually checking a spreadsheet.

### Two-tenant / environment note

If you're building this on a **Microsoft GCC (Government Community Cloud)** tenant, the Power Apps and Power Automate URLs are different from the commercial ones you'll find in generic documentation or search results:
- Commercial (wrong for GCC): `make.powerapps.com`, `make.powerautomate.com`
- **Confirmed working on ASRC Federal's GCC tenant**: `make.gov.powerapps.us`, `make.gov.powerautomate.us` — note both end in **`.us`**, not `.com`.
- **Don't assume these exact URLs work on a different tenant.** The safest way to find the right URL on any given tenant: go to that tenant's Microsoft 365 app launcher (usually `myapps.microsoft.com` or the app grid in Outlook/Teams) and click the Power Apps / Power Automate tile there — it will route you to the correct URL automatically. Don't guess a `.gov.` or `.us` variant by pattern-matching; confirm it via the tile.
- SharePoint itself is unaffected by this — same `.sharepoint.com` address regardless of tenant type.

### What you need before starting

- **Member or Owner** access on the SharePoint site (not just Visitor) — this is the only access level question that matters; the site owner/IT can grant this.
- A Power Apps and Power Automate license on your account (usually already included in a standard Microsoft 365/E3-E5-type license — if either the Power Apps Studio or Power Automate portal rejects you outright, that's a licensing question for IT, not a build issue).
- The real source workbook, if you're doing Part 4 (migration): `Engineering Assignments Summary` (or whatever your organization's equivalent file is named).

### Never do this, regardless of which tenant you're on

- Never paste real applicant data, RUS Borrower IDs, or any sensitive narrative/policy text into an external tool, chatbot, or non-approved service — including "just to ask for help formatting it." This project's data includes sensitive Change-Request narrative text (see Part 4) that must stay inside approved Microsoft 365 tools only.
- Use only Microsoft 365 tools already approved: SharePoint Lists, Power Apps (canvas app), Power Automate, Excel/Power BI. No external databases, no external AI APIs, no personal cloud storage or personal email accounts.

---

## Part 1 — Create the SharePoint Lists

You're creating **4 lists**. You can do this by hand (below) or via the PowerShell script in Appendix B if script installs are permitted on your machine — pick one method, not both.

Go to your SharePoint site → gear icon (top right) → **Site contents** → **+ New** → **List** → **Blank list**, once for each of the 4 lists below.

Every SharePoint list starts with one column called **Title** that cannot be deleted — instead of deleting it, rename its **display name** (open the list → gear icon → **List settings** → click **Title** under Columns → change the "Column name" box → **OK**). To add every other column: open the list → **+ Add column** (far right of the column headers) → pick the type → name it → set choices if it's a Choice column → **Save**.

### List 1 of 4: `CTR Engineering Assignment Tracker`

The live master tracker. One row = one application/project assignment.

| Column name | Type | Choice values (if Choice) / notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | |
| RUSBorrowerID | Single line of text | Keep as text, not number, to preserve leading zeros |
| Program | Choice | PACE, New ERA, Other |
| GFR | Person | Allow selection of: **People Only** |
| Finance | Person | People Only |
| Engineer | Person | People Only. This is the field the app filters on — critical column. |
| TempEngineer | Person | People Only. Leave blank unless someone is temporarily covering. |
| EngineerPriority | Choice | N/A, 1, 2, 3, 4 |
| SOPApplies | Choice | Yes, No, N/A |
| EMDraftStarted | Choice | Yes, No, N/A |
| HE4Status *(display name: "HE4")* | Choice | Yes, No, N/A — **see the Why box below, this one's not a typo** |
| NewEMStatus | Choice | Not Started, Working, Waiting, Deficiencies, Complete, On Hold, Withdrawn, N/A |
| LastEngineeringActions | Multiple lines of text | Plain text (turn OFF "enhanced rich text") |
| LastActionDate | Date and Time | Date Only |
| NextEngineeringActions | Multiple lines of text | Plain text |
| NextActionDate | Date and Time | Date Only |
| DeficienciesOrIssues | Multiple lines of text | Plain text |
| ChangeRequestStatus | Choice | No, Yes, No Response Yet, Withdrawn, N/A |
| ChangeNotes | Multiple lines of text | Plain text — full change-request narrative goes here |
| ProjectDescription | Multiple lines of text | Plain text |
| AdditionalNotes | Multiple lines of text | Plain text |
| LastUpdatedBy | Person | People Only |
| LastUpdatedTime | Date and Time | Date **and** Time (not Date Only) |
| WeekEnding | Date and Time | Date Only |
| ReviewerNeedsAttention | Yes/No | Default: No |

> **Why the internal name for HE4 needs special handling:** When creating a column named exactly "HE4," SharePoint has been observed to silently rename its *internal/logical* name to something mangled like `_x0048_E4`, even though the display still shows "HE4" correctly. This was reproduced twice on a real tenant, including on a freshly deleted-and-recreated field — it isn't a one-off fluke. When you create this column: **type the display name as `HE4`, but set the internal name to `HE4Status`** (most list-creation dialogs let you set both; if yours only lets you set one name, create it as `HE4Status` first, then rename its *display* label to `HE4` afterward via List settings). Every Power Apps/Power Automate formula in this guide already refers to it as `HE4Status` — don't use `HE4` in any formula, only in what a user actually sees on screen.

### List 2 of 4: `CTR Weekly Update History`

Audit log. One row = one submitted project update for one week. Never edited after creation, only appended to.

| Column name | Type | Notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | |
| WeekEnding | Date and Time | Date Only |
| MasterTrackerItemID | Number | No decimals |
| RUSBorrowerID | Single line of text | |
| Program | Single line of text | Copied value — plain text is fine here, not Choice |
| Engineer | Person | People Only |
| NewEMStatus | Single line of text | Copied value — plain text, not Choice |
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
| Title | (default, no rename needed) Single line of text | Holds the setting name |
| SettingValue | Single line of text | Holds the value |

After creating it, add two rows:
- Title = `CurrentWeekEnding`, SettingValue = this week's date as text, e.g. `2026-07-10`
- Title = `ReviewerEmail`, SettingValue = the reviewer's actual email address

### List 4 of 4: `CTR Temp Assignment`

Tracks temporary engineer coverage so it can be reversed automatically.

| Column name | Type | Notes |
|---|---|---|
| Applicant | (rename Title to this) Single line of text | For readability — copy from the affected tracker row |
| MasterTrackerItemID | Number | ID of the row in `CTR Engineering Assignment Tracker` this applies to |
| OriginalEngineer | Person | People Only |
| TempEngineer | Person | People Only |
| StartDate | Date and Time | Date Only |
| EndDate | Date and Time | Date Only |

### ✅ Checkpoint 1 — verify before moving on

- [ ] All 4 lists exist and are visible in Site Contents.
- [ ] Open `CTR Engineering Assignment Tracker` → **List settings** → click on the **HE4** column → check the internal name shown in the page's URL (the `Field=` parameter). It must read `HE4Status`, **not** `HE4` and not a mangled value like `_x0048_E4`. If it's wrong, delete the column and recreate it, setting the internal name to `HE4Status` explicitly.
- [ ] Column count on each list matches the tables above.
- [ ] `CTR App Settings` has exactly 2 rows: `CurrentWeekEnding` and `ReviewerEmail`, both with real values filled in (not blank).

---

## Part 2 — Build the Power Apps Canvas App

### Before you type any formula — the Choice-field rule

Every SharePoint **Choice** column (`Program`, `EngineerPriority`, `SOPApplies`, `EMDraftStarted`, `HE4Status`, `NewEMStatus`, `ChangeRequestStatus`) comes into Power Apps as a **Record** (an object with a `.Value` subfield), not plain text.

- **Reading** a Choice field for display (a Label's Text, a Dropdown's Default, a comparison against a string) → append **`.Value`**. Example: `ThisItem.Program.Value`, not `ThisItem.Program`.
- **Writing** a Choice field back via `Patch` → use the **whole Record**, not `.Value`. Example: `Patch(colMyProjects, ThisItem, {NewEMStatus: ddStatus.Selected})` — no `.Value` on the right-hand side.

Every formula below already has this handled correctly — this note exists so you recognize *why* they're written the way they are, and don't accidentally "simplify" one and break it. If you ever see the error *"This formula uses scope, which is not presently supported for evaluation. Data type: Record"* — that's this exact issue on the read side. If you see *"The type of this argument does not match the expected type 'Record'. Found type 'Text'"* — that's this exact issue on the write side.

### 2.0 Create the app

1. Go to `make.gov.powerapps.us` (or your tenant's equivalent, found via its app launcher — see Part 0) → **+ Create** → **Blank app** → **Canvas app from blank**.
2. When asked for a size: choose **Tablet**. (Not Responsive — that uses a different building approach this guide doesn't cover. Not Phone — this app is used from a desktop/laptop browser.)
3. Name it `CTR Engineering Updates`.
4. If a "Welcome to Power Apps Studio" dialog appears with "Create a form"/"Create a gallery" shortcuts, click **Skip** — those shortcuts auto-generate more than we want; we're building each screen manually.
5. If the app isn't already named at creation: click the **Power Apps** logo/text top-left is the wrong click (it navigates away from the editor) — instead, use **Settings** (gear icon in the toolbar) → **General** → type the name into the **Name** box there.

### 2.1 Connect the data sources

Left sidebar → **Data** icon → **Add data** → **Connectors** → **SharePoint** → pick your site from Recent sites, or paste its URL → **Connect** → check the box next to **all 4 lists** (`CTR Engineering Assignment Tracker`, `CTR Weekly Update History`, `CTR App Settings`, `CTR Temp Assignment`) → **Connect**.

This is a one-time step for the whole app — every screen shares this connection afterward.

> **Why one data-source connection covers everything:** Power Apps data connections are app-wide, not per-screen. You'll reference these 4 list names directly in formulas throughout every screen below.

### 2.2 App.OnStart — identity and shared setup

Click **App** at the top of the screen list in Tree view → set the property dropdown in the formula bar to **OnStart** → paste:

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
Set(
    gblCurrentPerson,
    {
        '@odata.type': "#Microsoft.Azure.Connectors.SharePoint.SPListExpandedUser",
        Claims: "i:0#.f|membership|" & User().Email,
        Department: "",
        DisplayName: User().FullName,
        Email: User().Email,
        JobTitle: "",
        Picture: ""
    }
);
Set(gblIsReviewer, User().Email in ["reviewer1@yourorg.gov","reviewer2@yourorg.gov"]);
```

**Replace the placeholder reviewer emails in the last line with your actual reviewer/admin address(es).**

After pasting, click away to commit it, then run **Preview** (▷ top-right) once and press Esc to exit — this is what actually *executes* OnStart; editing the formula alone doesn't run it. Re-run Preview/Esc any time you change this formula later in the build.

> **Why `gblCurrentPerson` exists, and why a bare `User()` doesn't work:** `Patch`-ing a SharePoint **Person** column (like `LastUpdatedBy`, used in 2.4 below) with a bare `User()` fails with *"Missing column. Your formula is missing a column 'Claims' with a type of 'Text'."* A Person column expects this full record shape, not just an email or name — `User()` alone doesn't provide the `Claims` identity string SharePoint needs. `gblCurrentPerson` builds that full record once here so it can be reused everywhere a Person column gets written, instead of retyping it. The `i:0#.f|membership|` prefix is the standard Azure AD claims-encoding format — if your tenant uses a different identity provider, this prefix may need adjusting; if `LastUpdatedBy`/`SubmittedBy` shows blank or wrong after a real submit, this is the first thing to check.

### ✅ Checkpoint 2 — verify OnStart works

Before building Screen 1, add **one throwaway test row** to `CTR Engineering Assignment Tracker` directly in SharePoint: set its `Engineer` field to your own account, fill in `Applicant` with something recognizable like "Test Applicant Co," and leave everything else default. This gives you real data to check every subsequent step against — building blind against zero rows makes bugs invisible.

- [ ] After running Preview once, open the **Variables** panel (the `{x}` icon in the left rail) and confirm `gblCurrentPerson`, `gblWeekEnding`, and `gblIsReviewer` all show real values, not blank/error.

### 2.3 Screen 1: "My CTR Assignments"

1. Rename the default screen (right-click it in Tree view → **Rename**) to `My CTR Assignments`.

**Top bar controls** (click the screen background first, so these land as direct children of the screen, not nested in anything):

| Control | Rename to | Property | Value |
|---|---|---|---|
| Label | `lblEngineerName` | Text | `User().FullName` |
| Label | `lblWeekEnding` | Text | `"Week Ending: " & Text(gblWeekEnding, "mm/dd/yyyy")` |
| Button | `btnRefresh` | Text | `"Refresh"` |
| | | OnSelect | `ClearCollect(colMyProjects, Filter('CTR Engineering Assignment Tracker', Engineer.Email = User().Email))` |
| Button | `btnSubmitAll` | Text | `"Submit Weekly Updates"` |
| | | OnSelect | *(leave empty for now — see 2.4)* |

**The gallery:**

2. **Insert → Gallery → Blank vertical layout** → rename to `galMyProjects`.
3. Set its **Items** property to: `colMyProjects`
4. Check its **Layout** property in the Properties panel — even choosing "Blank vertical" at insertion can still land with **Layout: "Image, title, and subtitle,"** a pre-built template with placeholder controls baked in. If so, change **Layout** to **Blank**.

**Inside the gallery template** (click once inside the empty template area to select it — everything inserted while this is selected becomes part of the repeating per-row template):

| Field | Control, renamed | Default property | OnChange property |
|---|---|---|---|
| Applicant (read-only) | Label `lblApplicant` | `ThisItem.Applicant` | — |
| RUSBorrowerID (read-only) | Label `lblRUSBorrowerID` | `ThisItem.RUSBorrowerID` | — |
| Program (read-only) | Label `lblProgram` | `ThisItem.Program.Value` | — |
| EngineerPriority (read-only) | Label `lblEngineerPriority` | `ThisItem.EngineerPriority.Value` | — |
| ProjectDescription (read-only) | Label `lblProjectDescription` | `ThisItem.ProjectDescription` | — |
| NewEMStatus | Dropdown `ddStatus` | Items: `["Not Started","Working","Waiting","Deficiencies","Complete","On Hold","Withdrawn","N/A"]`; Default: `ThisItem.NewEMStatus.Value` | `Patch(colMyProjects, ThisItem, {NewEMStatus: ddStatus.Selected})` |
| LastEngineeringActions | Text input `txtLastAction` | `ThisItem.LastEngineeringActions` | `Patch(colMyProjects, ThisItem, {LastEngineeringActions: txtLastAction.Text})` |
| LastActionDate | Date picker `dpLastActionDate` | `ThisItem.LastActionDate` | `Patch(colMyProjects, ThisItem, {LastActionDate: dpLastActionDate.SelectedDate})` |
| NextEngineeringActions | Text input `txtNextAction` | `ThisItem.NextEngineeringActions` | `Patch(colMyProjects, ThisItem, {NextEngineeringActions: txtNextAction.Text})` |
| NextActionDate | Date picker `dpNextActionDate` | `ThisItem.NextActionDate` | `Patch(colMyProjects, ThisItem, {NextActionDate: dpNextActionDate.SelectedDate})` |
| DeficienciesOrIssues | Text input `txtDeficiencies` | `ThisItem.DeficienciesOrIssues` | `Patch(colMyProjects, ThisItem, {DeficienciesOrIssues: txtDeficiencies.Text})` |
| ChangeRequestStatus | Dropdown `ddChangeReq` | Items: `["No","Yes","No Response Yet","Withdrawn","N/A"]`; Default: `ThisItem.ChangeRequestStatus.Value` | `Patch(colMyProjects, ThisItem, {ChangeRequestStatus: ddChangeReq.Selected})` |
| ChangeNotes | Text input `txtChangeNotes` | `ThisItem.ChangeNotes` | `Patch(colMyProjects, ThisItem, {ChangeNotes: txtChangeNotes.Text})` |
| AdditionalNotes | Text input `txtAdditionalNotes` | `ThisItem.AdditionalNotes` | `Patch(colMyProjects, ThisItem, {AdditionalNotes: txtAdditionalNotes.Text})` |

> **Why the dropdown OnChange writes `ddStatus.Selected`, not `ddStatus.Selected.Value`:** this is the write-side of the Choice-field rule from the top of this Part. `ddStatus.Selected` is already a Record shaped correctly for a Choice column; stripping it to `.Value` (plain text) breaks the type match.

**Overdue-row highlight** (a property on the gallery itself, not a control inside it):

5. Select `galMyProjects` → in the formula bar's property dropdown, find and select **`TemplateFill`** — **not `Fill`**. (`Fill` sets one flat color for the whole gallery and has no `ThisItem` context; setting this formula on `Fill` by mistake produces a solid black gallery with an error.)
6. Set `TemplateFill` to:
```powerfx
If(ThisItem.NextActionDate < Today() && ThisItem.NewEMStatus.Value <> "Complete", RGBA(255, 230, 230, 1), RGBA(255, 255, 255, 1))
```
7. Leave `Fill` itself as a plain color with no formula, e.g. `RGBA(255, 255, 255, 1)`.

### ✅ Checkpoint 3 — verify Screen 1 against real data

- [ ] Your test row's Applicant name shows correctly in the gallery.
- [ ] The `Program` label shows the actual Choice value (e.g. "PACE"), not blank or an error.
- [ ] Click `btnRefresh` — no error.
- [ ] Change the status dropdown to a different value — it updates visually immediately (this is only touching the local collection, not SharePoint yet).

### 2.4 btnSubmitAll.OnSelect — the actual save/submit logic

Select `btnSubmitAll`, set **OnSelect** to:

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
            LastUpdatedBy: gblCurrentPerson,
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
            SubmittedBy: gblCurrentPerson,
            SubmittedTime: Now()
        }
    )
);
Notify("Updates submitted successfully.", NotificationType.Success);
ClearCollect(colMyProjects, Filter('CTR Engineering Assignment Tracker', Engineer.Email = User().Email));
```

> **Why two `ForAll` blocks with different treatment of the same fields:** the first patches the master tracker's Choice columns with the bare Record (`NewEMStatus: NewEMStatus`) since that list's columns are Choice type. The second patches the History list with `Text(NewEMStatus.Value)` since *that* list's equivalent columns are plain Text, not Choice (see Part 1's schema table — History's `Program`/`NewEMStatus`/`ChangeRequestStatus` are deliberately plain text, simpler for a read-only audit log). Get this backwards and you'll hit the same Record/Text mismatch error described at the top of this Part.

### ✅ Checkpoint 4 — the most important test in this whole guide

1. Edit a field on your test row (e.g. change `LastEngineeringActions`).
2. Click **Submit Weekly Updates**.
3. Confirm the "Updates submitted successfully" notification appears.
4. Go to SharePoint → `CTR Engineering Assignment Tracker` → confirm your test row's `LastUpdatedTime` changed and the field you edited shows the new value.
5. Go to `CTR Weekly Update History` → confirm **exactly one new row** was created matching that submission.

**Do not skip this checkpoint or defer it.** This is the single most important workflow in the entire app — everything else exists to support it.

### 2.5 Screen 2: "Reviewer Dashboard"

1. **New screen → Blank** → rename to `Reviewer Dashboard`.
2. Click the screen background → **Insert → Gallery → Blank vertical layout** → rename `galAllProjects`. Check its Layout property the same way as before — switch to **Blank** if it defaults to something else.
3. Set `galAllProjects.Items` to: `'CTR Engineering Assignment Tracker'` (temporary — replaced in step 5).

**8 filter buttons**, directly on the screen background — click the empty screen background before adding *each* one, so none of them accidentally nest inside the gallery:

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

4. Verify in Tree view: all 8 buttons and `galAllProjects` sit at the **same indentation level**, directly under "Reviewer Dashboard" — none nested inside the gallery.

5. Set `galAllProjects.Items` to:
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

The final line (bare list name, no condition) is `Switch`'s fallback — shown when `gblFilter` is blank, i.e. right when the app first loads before any filter button has been clicked.

6. Optional: add a "Workload by Engineer" summary lower on the screen, another gallery with Items: `GroupBy('CTR Engineering Assignment Tracker', "Engineer", "GroupedRows")`

> **Expect delegation warnings here, not errors.** The App Checker will likely flag several `IsBlank(...)` and `Filter(...)` clauses in the formula above as non-delegable to SharePoint's server-side query engine. This is harmless at typical list sizes (well under the ~500-row delegation warning threshold) and doesn't need fixing — confirm you're looking at "Warnings," not "Errors," before troubleshooting anything here.

### ✅ Checkpoint 5 — verify Screen 2

- [ ] Click each of the 8 filter buttons — the gallery's row count visibly changes for at least a couple of them (some may legitimately show 0 rows depending on your test data — that's fine).
- [ ] No red errors in the App Checker (yellow delegation warnings are expected and fine).

### 2.6 Screen 3: "New Project Intake"

1. **New screen → Blank** → rename to `New Project Intake`.
2. Click the screen background → **Insert → Forms → Edit form** → rename `frmNewProject`.
3. Set **DataSource** to: `'CTR Engineering Assignment Tracker'`
4. Set **DefaultMode** to: `FormMode.New`
5. **Check what fields the form actually has — don't trust the default.** A newly-inserted Edit form auto-adds its own default field set, which typically does **not** match what we want. Click **Fields** (top toolbar, appears when the form is selected):
   - **Remove** (uncheck, or delete the card in Tree view) any of these if present: `LastEngineeringActions`, `NextEngineeringActions`, `LastActionDate`, `NextActionDate`, `DeficienciesOrIssues`, `ChangeRequestStatus` — none belong on a new-project intake form.
   - **Add** (via **+ Add field**, search by name) whichever of these 8 are missing: `Applicant`, `RUSBorrowerID`, `Program`, `GFR`, `Finance`, `Engineer`, `EngineerPriority`, `ProjectDescription`.
   - Watch for similarly-named fields when searching (`Engineer` vs `EngineerPriority` vs `TempEngineer`) — easy to check the wrong one.
   - `GFR`/`Finance`/`Engineer` auto-render as People Picker cards since they're Person columns — no extra work needed; this is what makes "a new GFR or Engineer just needs to exist in the directory" true, with no separate list of names to maintain.
6. Click the screen background (outside the form) → **Insert → Button** → rename `btnSaveNewProject` → Text: `"Save"` → OnSelect: `SubmitForm(frmNewProject)`
7. Select `frmNewProject`, set **OnSuccess** to:
```powerfx
Notify("Project created.", NotificationType.Success);
ResetForm(frmNewProject);
Navigate('Reviewer Dashboard', ScreenTransition.None)
```

### ✅ Checkpoint 6 — verify Screen 3

- [ ] Open **Preview**, navigate to New Project Intake, and click the **Program** dropdown. Confirm it shows the real 3 Choice values (`PACE`, `New ERA`, `Other`) — not generic placeholder text. (In Studio's design canvas, before Preview, this field may show generic placeholder rows as a design-time-only artifact — that's expected and not a bug, but confirm the real values show once actually running the app.)
- [ ] Fill in a test project (a throwaway one, clearly marked as test data) and click Save — confirm the success notification and that it navigates to Reviewer Dashboard.
- [ ] Confirm that test project now appears in the Reviewer Dashboard's "All" filter.
- [ ] Delete the test project row from SharePoint afterward, so it doesn't linger as fake data.

### 2.7 Navigation and reviewer/admin restriction

None of the 3 screens have any way to move between them yet — build that now, then restrict it.

1. On **"My CTR Assignments"**, near the top bar: `Insert → Button` → rename `btnGoToReviewerDashboard` → Text: `"Reviewer Dashboard"` → OnSelect: `Navigate('Reviewer Dashboard', ScreenTransition.None)`
2. Same screen: `Insert → Button` → rename `btnGoToNewProject` → Text: `"New Project Intake"` → OnSelect: `Navigate('New Project Intake', ScreenTransition.None)`
3. On **"Reviewer Dashboard"**: `Insert → Button` → rename `btnBackToMyAssignments` → Text: `"Back"` → OnSelect: `Navigate('My CTR Assignments', ScreenTransition.None)`
4. On **"New Project Intake"**: the same `btnBackToMyAssignments` pattern.
5. Select `btnGoToReviewerDashboard`, set **Visible** to: `gblIsReviewer`
6. Select `btnGoToNewProject`, set **Visible** to: `gblIsReviewer`

The two "Back" buttons stay always visible — no restriction needed, since reaching those screens already required passing the reviewer check via the buttons just restricted.

`gblIsReviewer` was already set in App.OnStart (2.2) from your reviewer email allowlist — double check those addresses are correct before relying on this.

### ✅ Checkpoint 7 — verify restriction works

- [ ] While signed in as an account **in** the reviewer allowlist: both "Reviewer Dashboard" and "New Project Intake" buttons are visible and work.
- [ ] If you can test with an account **not** in the allowlist: confirm those two buttons don't render at all (not just disabled — fully invisible).

### 2.8 Save and publish

1. **Save**: a dedicated floppy-disk/save icon on the toolbar (top-right icon cluster) — not the Power Apps logo/text top-left, which navigates away from the editor entirely.
2. **Publish**: a separate icon in that same toolbar cluster, next to Save. Confirm via the "Publish this version" dialog.
3. **Share**: a Share icon in the same area → add engineers with **Can Use**, reviewer(s) with **Can Use** (or a security group instead of individuals, if one exists).

> **AutoSave warning:** don't assume AutoSave is protecting you — it has been observed not to reliably save automatically despite being documented as on-by-default. Save manually and frequently throughout this build, especially before closing the browser tab.

---

## Part 3 — Build the Power Automate Flows

Go to `make.gov.powerautomate.us` (or your tenant's confirmed URL — see Part 0) → **My flows** → **+ New flow** for each flow below. All are **Automated cloud flow** unless noted as Scheduled.

### General rules that apply to every flow below

- **Search by connector name** (e.g. "SharePoint," "Office 365 Outlook"), not by generic action name like "Get items" — a generic search surfaces unrelated connectors first (Excel, Teams, MSN Weather) before the one you want.
- **Nesting an action inside "Apply to each" is easy to get wrong.** The `+` icon *below* the whole loop box adds a step *after* the loop, not inside it. Click the **"0 Actions" dashed area printed inside the box** instead.
- **Dynamic content fields need a real token/chip, not typed text.** Typing a field's name (e.g. `Engineer` or `value`) produces plain text that fails validation. Always click into the field, use the **lightning-bolt** dynamic-content picker, and click the actual item — it renders as a colored chip with an X to remove it, visually distinct from typed text.
- **Person-field dynamic content splits into subfields.** Searching "Engineer" in the picker returns `Engineer Claims`, `Engineer DisplayName`, `Engineer Email`, `Engineer Picture` as separate items — pick **`___ Email`** for a "send to" field.
- **Watch for stray autocomplete picks** in To/CC/BCC fields — Outlook's contact autocomplete can silently insert a real static person. Re-check every recipient field, including CC/BCC, before saving.
- **New connections need a one-time sign-in** the first time each connector is used.
- **`startOfWeek()` is not a real function** — it does not exist in Power Automate/Logic Apps, despite looking plausible and even getting silently accepted (tokenized with no visible error) when typed into a Filter Query field. It only fails at actual **Test** run time, not at Save. Use this tested working expression instead, anywhere you need "the most recent Monday at midnight":
  ```
  startOfDay(addDays(utcNow(), if(equals(dayOfWeek(utcNow()), 0), -6, mul(-1, sub(dayOfWeek(utcNow()), 1)))))
  ```
  Wrap it in `formatDateTime(..., 'yyyy-MM-ddTHH:mm:ssZ')` when building an OData filter string (full examples below).
- **Picking a dynamic-content field sourced from an array auto-wraps the action in an extra loop.** E.g. picking `SettingValue` directly from a `Get items` result (an array, even filtered to exactly one row) silently wraps that action in a second nested "For each." Harmless if the source array really only ever has one row; a real bug (duplicate sends) if it can have many. Avoid it by using the **fx expression editor** instead of the plain dynamic-content list: `first(body('Get_ActionName')?['value'])?['FieldName']` pulls a single value out of an array without triggering the auto-wrap.
- **Writing a Person field via "Update item" needs different handling than reading one.** "Update item" exposes a "`___` Claims" text input that, in the newer flow designer, renders as a live directory-search box with no visible dynamic-content icon. Fix: turn **off** the "New designer" toggle (top-right of the editor) to switch to the classic designer, where the same field shows a normal "Add dynamic content" link. Click into the field, choose **"Enter custom value,"** then use the dynamic-content flyout — search the source Person field's name and pick the item literally called **"`___` Claims."** Watch for a same-named trap: the destination action often has its own separate "`___` Claims" input field nearby (for a *different* column) — don't fill the wrong one. Code view is also read-only in the new designer, so this can't be fixed by hand-editing JSON either.
- **Don't trust Copilot's claims about what it changed, or its suggested expression syntax, without verifying.** It has been observed to falsely claim a structural change was applied (verify with Code view — actually check, don't just re-ask) and to propose JSON parameter names that didn't match the connector's real naming pattern. Useful for scaffolding/placement; not reliable for final answers.
- **A "Succeeded" run does not prove an email was delivered, or that a loop's inner action ran at all.** Click into the run's "Apply to each" step and check how many items "Get items" actually returned. If a test row's data doesn't match a flow's filter condition, the loop can legitimately run 0 times — correct behavior, not a bug, but indistinguishable from "nothing happened" without checking.
- **Test every flow you build, don't just Save it.** Save only checks required fields and basic structure — it does not catch a nonexistent function like `startOfWeek()`, which silently passes Save and only fails when the flow actually runs.

### 3.1 Weekly Reminder

1. Name: `Weekly Reminder`. Trigger: **Recurrence** (Schedule connector) — Interval `1`, Frequency `Week`, On these days `Monday`, At these hours `8`, At these minutes `0`, your timezone.
2. **Get items** (SharePoint) — Site Address: your site. List Name: `CTR Engineering Assignment Tracker`. Filter Query: `NewEMStatus ne 'Complete' and NewEMStatus ne 'Withdrawn'`
3. **Apply to each** over the Get items result's `value`.
4. Inside: **Send an email (V2)** (Office 365 Outlook) — To: dynamic content **Engineer Email** → Subject: `Weekly CTR update reminder` → Body: plain text referencing `Applicant` and `NewEMStatus Value` dynamic-content tokens.
5. **Save**, then run **Test** → **Manually** → confirm the run succeeds and check that all steps show green, including inside the loop.

### 3.2 Missing Updates Alert

1. Name: `Missing Updates Alert`. Trigger: Recurrence — Weekly, Thursday, 2:00 PM.
2. **Get items** — List: `CTR Engineering Assignment Tracker`. Filter Query:
   ```
   LastUpdatedTime lt '@{formatDateTime(startOfDay(addDays(utcNow(), if(equals(dayOfWeek(utcNow()), 0), -6, mul(-1, sub(dayOfWeek(utcNow()), 1))))), 'yyyy-MM-ddTHH:mm:ssZ')}'
   ```
   This typed directly into the Filter Query field auto-tokenizes into a proper function chip — no separate Compose step needed.
3. **Get items** on `CTR App Settings`, Filter Query: `Title eq 'ReviewerEmail'` → rename this step to `Get_ReviewerEmail` (naming matters — referenced by name below).
4. **Apply to each** over the first Get items' `value`.
5. Inside: **Send an email (V2)** — To: dynamic content **Engineer Email**, then type `;`, then the fx expression `first(body('Get_ReviewerEmail')?['value'])?['SettingValue']` (don't pick `SettingValue` directly from the picker — see the array-auto-wrap rule above). Subject: `CTR Update Missing`. Body: plain text status-update request.
6. **Save**, then **Test** → confirm success.

### 3.3 Reviewer Summary

This one has 5 repeated Get items + Compose pairs — rename each pair distinctly, since later steps reference them by name.

1. Name: `Reviewer Summary`. Trigger: Recurrence — Weekly, Friday, 9:00 AM.
2. **Get items** on `CTR App Settings`, Filter Query: `Title eq 'ReviewerEmail'` → rename `Get_ReviewerEmail`.
3. Five pairs, each **Get items** (List: `CTR Engineering Assignment Tracker`) followed by **Compose**:

   | Get items rename | Filter Query | Compose rename | Compose Inputs |
   |---|---|---|---|
   | `Get_Deficiencies` | `NewEMStatus eq 'Deficiencies'` | `Count_Deficiencies` | `length(body('Get_Deficiencies')?['value'])` |
   | `Get_Waiting` | `NewEMStatus eq 'Waiting'` | `Count_Waiting` | `length(body('Get_Waiting')?['value'])` |
   | `Get_CompletedThisWeek` | `NewEMStatus eq 'Complete' and LastUpdatedTime ge '@{formatDateTime(startOfDay(addDays(utcNow(), if(equals(dayOfWeek(utcNow()), 0), -6, mul(-1, sub(dayOfWeek(utcNow()), 1))))), 'yyyy-MM-ddTHH:mm:ssZ')}'` | `Count_Completed` | `length(body('Get_CompletedThisWeek')?['value'])` |
   | `Get_Overdue` | `NextActionDate lt '@{utcNow()}' and NewEMStatus ne 'Complete'` | `Count_Overdue` | `length(body('Get_Overdue')?['value'])` |
   | `Get_Missing` | *(same date-filter pattern as 3.2, step 2)* | `Count_Missing` | `length(body('Get_Missing')?['value'])` |

4. Final action: **Send an email (V2)** — To: fx expression `first(body('Get_ReviewerEmail')?['value'])?['SettingValue']`. Subject: `Weekly CTR Reviewer Summary`. Body: insert each Compose action's **Outputs** value via the dynamic-content picker (search by the step's renamed title, e.g. "Count Deficiencies" — the picker shows renamed steps with spaces even though you typed an underscore when renaming). These are single scalar values, safe to pick directly without the array-auto-wrap issue.
5. **Before saving, click Code view on this final "Send an email" action and confirm it's not nested inside any loop** (no `"type": "foreach"` wrapping it). If a loop wrapper appears (this can happen if you accidentally picked an array-sourced field somewhere), **delete the loop and the email action together and rebuild the email fresh at the top level** rather than trying to relocate it out of the loop — attempting to "move" an action out of a loop via clicking (or trusting Copilot to do it) has proven unreliable; deleting and rebuilding is the dependable fix.
6. **Save**, then **Test** → confirm success and check the email arrives.

### 3.4 Deficiency/Complete Notification

1. Name: `Deficiency or Complete Notification`. Trigger: **When an item is created or modified** (SharePoint) — List: `CTR Engineering Assignment Tracker`.
2. **Get items** on `CTR App Settings`, Filter Query: `Title eq 'ReviewerEmail'` → rename `Get_ReviewerEmail`.
3. **Condition** — click the Condition box itself (not its True/False sub-boxes) to configure it. OR toggle: row 1 — dynamic content `NewEMStatus Value` is equal to `Deficiencies`; row 2 (click "Add row" first) — `NewEMStatus Value` is equal to `Complete`.
4. Inside "True": **Send an email (V2)** — To: `first(body('Get_ReviewerEmail')?['value'])?['SettingValue']`. Subject: type `CTR Status Update: `, insert dynamic content **Applicant**, type ` is now `, insert dynamic content **NewEMStatus Value**. Body: brief text.
5. Leave "False" empty.
6. **Save**. To actually test this one, edit a real SharePoint row's `NewEMStatus` to `Complete` or `Deficiencies` and check the run history a minute or two later (this trigger type doesn't have a simple manual "Run" the way a Recurrence trigger does).

### 3.5 New Project Assigned

1. Name: `New Project Assigned`. Trigger: **When an item is created** (SharePoint) — List: `CTR Engineering Assignment Tracker`.
2. **Send an email (V2)** — To: dynamic content **Engineer Email**, type `;`, dynamic content **GFR Email**. Subject: `New CTR project assigned to you`. Body: text referencing `Applicant`, `Program Value`, `RUSBorrowerID` dynamic-content tokens.

   > Note: the dynamic-content picker may show **`Title`** instead of `Applicant` for that field — that's expected, not a bug. `Title` is the SharePoint column's original internal name; `Applicant` is just its renamed display label. Same field, same data.
3. **Save**. To test: create a genuinely new row in SharePoint (or use New Project Intake in the app) and check the run history afterward.

### 3.6 Temp Assignment Swap

1. Name: `Temp Assignment Swap`. Trigger: Recurrence — Daily, 6:00 AM.
2. **Get items** — List: `CTR Temp Assignment`. Filter Query: `StartDate le '@{utcNow()}' and EndDate ge '@{utcNow()}'` → rename `Get_ActiveSwaps`.
3. **Apply to each** over its `value` → inside: **Update item** (SharePoint), List: `CTR Engineering Assignment Tracker`. Id: dynamic content **MasterTrackerItemID**.
4. **Engineer Claims** field — this is the tricky one, see the general rule above: switch off "New designer," click the field, choose **"Enter custom value,"** search `TempEngineer` in the dynamic-content flyout, click **"TempEngineer Claims."** Do **not** fill the destination's own separate "Temp Engineer Claims" field.
5. **Get items** — List: `CTR Temp Assignment`. Filter Query: `EndDate lt '@{utcNow()}'` → rename `Get_EndedSwaps`.
6. **Apply to each** over its `value` → inside: **Update item**, same List. Id: **MasterTrackerItemID**. **Engineer Claims**: same trick, this time searching `OriginalEngineer` and picking **"OriginalEngineer Claims."**
7. **Save**, then **Test** → confirm both loops show green (0 items in either loop is fine if you don't currently have matching test data in `CTR Temp Assignment`).

### 3.7 Submit Weekly Updates — skip this one

Power Apps' `btnSubmitAll.OnSelect` (Part 2.4) already handles this entirely inside the app via direct `Patch` calls. No separate flow is needed for v1 — only build a server-side variant later if you specifically want to centralize that write logic outside the app for reuse by other future apps.

---

## Part 4 — Migrate the Existing Excel Data

1. Make a copy of the source workbook before touching anything.
2. Open the copy, go to the **All CTR App Assignment Summary** tab only (other tabs are explicitly out of scope for this phase).
3. Clean up before import:
   - **Engineer / GFR / Finance columns**: replace every first-name-only or nickname entry with the person's full name exactly as it appears in your organization's directory, so Power Apps' People Picker can match them. Fix inconsistent casing.
   - **Change Request column**: for every row holding a paragraph of narrative text rather than a short status value, add a column next to it and manually classify each into: No, Yes, No Response Yet, Withdrawn, N/A. Keep the original paragraph text — it becomes `ChangeNotes`. **This text can be sensitive (policy/DEI/executive-order narratives) — never paste it into any external tool, even for formatting help.**
   - Confirm each row is one project/application.
4. In SharePoint, open `CTR Engineering Assignment Tracker` → use **Grid view** to manually copy/paste column by column from Excel — at the typical scale of this data (dozens to low hundreds of rows), this is more reliable than an automated import tool, especially for Person-column matching.
5. When pasting into a Person column in Grid View, SharePoint tries to resolve the typed name against the directory — a red underline means it didn't match; fix the spelling.
6. Validate 10–15 sample rows against the original spreadsheet before telling engineers to start using the app.
7. Do **not** backfill `CTR Weekly Update History` with old data — it starts empty and fills up from the first real submission onward.
8. **Applicant name is not a unique key** — some organizations legitimately have 2+ rows for the same applicant (different projects/engineers). Don't build any matching logic keyed off Applicant name; the SharePoint item ID is the real key.
9. **Rows with no Engineer assigned** should stay visible via the Reviewer Dashboard's "Unassigned" filter, not disappear or get skipped during migration.

---

## Part 5 — Final Pre-Go-Live Test Checklist

Go through this checklist logged in as a real (or test) engineer account before rolling out to the whole team:

- [ ] Opening the app as an engineer shows only that engineer's rows (confirm with a second account if possible).
- [ ] Editing a field updates it visually right away, before clicking Submit.
- [ ] Clicking "Submit Weekly Updates" once updates every edited row in `CTR Engineering Assignment Tracker` (check `LastUpdatedTime` changed) — **already verified in Checkpoint 4 above; re-confirm here with real data.**
- [ ] Each submitted row created exactly one matching record in `CTR Weekly Update History`.
- [ ] Reviewer Dashboard filter buttons each show the expected subset (spot-check one row per filter).
- [ ] Unassigned rows appear in the "Unassigned" filter.
- [ ] New Project Intake creates a row visible immediately to the assigned engineer's "My CTR Assignments" screen.
- [ ] All 6 Power Automate flows have been Test-run at least once against real data, not just Saved — confirm each shows "Succeeded" in its run history, and that expected emails actually arrived (check spam/junk too).
- [ ] Temp Assignment Swap correctly moves and reverts an Engineer field across a short real test date range.
- [ ] The reviewer/admin email allowlist (`gblIsReviewer` in App.OnStart) contains the real reviewer's address(es), not a placeholder or test account.
- [ ] `CTR App Settings`'s `ReviewerEmail` row contains the real reviewer's address.
- [ ] The 69 (or however many) real rows have been migrated and spot-checked per Part 4.

Once every box is checked, the app is ready for engineers to start using.

---

## Appendix A — Troubleshooting Quick Reference

| Symptom | Cause | Fix |
|---|---|---|
| Power Apps error: *"This formula uses scope... Data type: Record"* | Reading a Choice field without `.Value` | Add `.Value`, e.g. `ThisItem.Program.Value` |
| Power Apps error: *"Invalid argument type. Expecting a Record value, but of a different schema"* | Writing a Choice field with `.Value` instead of the whole Record | Remove `.Value` on write, e.g. `{NewEMStatus: ddStatus.Selected}` |
| Power Apps error: *"Missing column... 'Claims' with a type of 'Text'"* | Patching a Person column with bare `User()` | Use `gblCurrentPerson` (built in App.OnStart) instead |
| Power Apps gallery renders solid black with an error | Conditional formatting formula set on `Fill` instead of `TemplateFill` | Move the `If(...)` formula to `TemplateFill`; leave `Fill` as a plain color |
| Power Apps: SharePoint column's internal name doesn't match what you typed | SharePoint occasionally mangles a field's internal name (reproduced with "HE4") | Delete and recreate with a different internal name (e.g. add a suffix), keep the display name as originally wanted |
| Power Automate flow "Succeeded" at Save but fails at Test with *"template function... is not defined or not valid"* | Using a function that doesn't actually exist (e.g. `startOfWeek()`) | Use the tested replacement expression in the general rules of Part 3 |
| Power Automate action nested inside an unwanted extra "For each" loop | Picked a dynamic-content field sourced from an array (even a 1-row array) directly from the picker | Use the fx expression editor with `first(body('ActionName')?['value'])?['FieldName']` instead; if already wrapped, delete the loop + action and rebuild fresh |
| Power Automate "Update item" Person field shows a live directory search instead of dynamic-content options | New flow designer renders Person "Claims" fields as directory pickers by default | Turn off "New designer" toggle, click the field, choose "Enter custom value," then use the dynamic-content flyout |
| Power Automate flow shows "Succeeded" but no email arrived | The loop it's in ran 0 times because "Get items" returned 0 rows matching the filter, or email went to spam | Check the run's "Get items" output count and the "Send an email" step's actual Outputs; check spam folder |
| Copilot (Power Apps or Power Automate) claims it made a change | Copilot's chat descriptions of what it did are not always accurate | Always verify via Code view (Power Automate) or by checking the actual formula/property (Power Apps) before trusting it |

---

## Appendix B — PowerShell Script Alternative (SharePoint Lists Only)

Only usable where PowerShell module installs are permitted. Covers Part 1 only — Power Apps and Power Automate are still built via their web UIs regardless of this script.

```powershell
<#
    Creates all 4 SharePoint lists for the CTR Engineering Weekly Update Automation project.
    HOW TO RUN:
    1. Install the module once (skip if already installed):
         Install-Module PnP.PowerShell -Scope CurrentUser -Force
    2. Edit the $SiteUrl value below to point at the target site.
    3. Run this script. A browser window opens for interactive sign-in the first time.
    SAFE TO RE-RUN: list/field creation checks for existing items first and skips them.
#>

param(
    [string]$SiteUrl = "https://yourtenant.sharepoint.com/sites/yoursite"
)

if (-not (Get-Module -Name PnP.PowerShell)) {
    $found = $false
    $candidateRoots = @(
        "$env:USERPROFILE\Documents\WindowsPowerShell\Modules\PnP.PowerShell",
        "$env:USERPROFILE\Documents\PowerShell\Modules\PnP.PowerShell",
        "$env:USERPROFILE\OneDrive\Documents\WindowsPowerShell\Modules\PnP.PowerShell",
        "$env:USERPROFILE\OneDrive\Documents\PowerShell\Modules\PnP.PowerShell"
    )
    $candidateRoots += Get-ChildItem "$env:USERPROFILE\OneDrive - *" -Directory -ErrorAction SilentlyContinue | ForEach-Object {
        Join-Path $_.FullName "Documents\WindowsPowerShell\Modules\PnP.PowerShell"
        Join-Path $_.FullName "Documents\PowerShell\Modules\PnP.PowerShell"
    }
    foreach ($root in $candidateRoots) {
        if ($found) { break }
        $resolved = Get-Item $root -ErrorAction SilentlyContinue
        if (-not $resolved) { continue }
        $versionFolders = Get-ChildItem $resolved.FullName -ErrorAction SilentlyContinue |
            Where-Object { $_.PSIsContainer } | Sort-Object { [version]$_.Name } -Descending
        foreach ($vf in $versionFolders) {
            $manifest = Join-Path $vf.FullName "PnP.PowerShell.psd1"
            if (-not (Test-Path $manifest)) { continue }
            try {
                Import-Module $manifest -Force -ErrorAction Stop
                $found = $true
                break
            } catch {}
        }
    }
    if (-not $found) {
        throw "Could not find a working copy of PnP.PowerShell. Run: Install-Module PnP.PowerShell -Scope CurrentUser -Force"
    }
}

Connect-PnPOnline -Url $SiteUrl -Interactive -ClientId "9bc3ab49-b65d-410a-85ad-de819febfddc"

function New-ListIfMissing {
    param([string]$Title)
    $existing = Get-PnPList -Identity $Title -ErrorAction SilentlyContinue
    if (-not $existing) {
        New-PnPList -Title $Title -Template GenericList | Out-Null
        Write-Host "Created list: $Title" -ForegroundColor Green
    } else {
        Write-Host "List already exists, skipping create: $Title" -ForegroundColor Yellow
    }
}

function Rename-TitleField {
    param([string]$ListTitle, [string]$NewDisplayName)
    Set-PnPField -List $ListTitle -Identity "Title" -Values @{Title = $NewDisplayName} | Out-Null
}

function Add-FieldIfMissing {
    param([string]$List, [string]$DisplayName, [string]$InternalName, [string]$Type, [string[]]$Choices)
    $existing = Get-PnPField -List $List -Identity $InternalName -ErrorAction SilentlyContinue
    if ($existing) {
        Write-Host "  Field already exists, skipping create: $List / $InternalName" -ForegroundColor DarkYellow
        return
    }
    if ($Choices) {
        Add-PnPField -List $List -DisplayName $DisplayName -InternalName $InternalName -Type $Type -Choices $Choices | Out-Null
    } else {
        Add-PnPField -List $List -DisplayName $DisplayName -InternalName $InternalName -Type $Type | Out-Null
    }
    Write-Host "  Added field: $List / $InternalName" -ForegroundColor Green
}

function Set-DefaultViewFields {
    param([string]$List, [string[]]$Fields)
    try {
        Set-PnPView -List $List -Identity "All Items" -Fields $Fields -ErrorAction Stop
        Write-Host "  Default view updated for '$List'." -ForegroundColor Green
    } catch {
        Write-Host "  COULD NOT UPDATE VIEW for '$List': $($_.Exception.Message)" -ForegroundColor Red
    }
}

# List 1: CTR Engineering Assignment Tracker
$list1 = "CTR Engineering Assignment Tracker"
New-ListIfMissing -Title $list1
Rename-TitleField -ListTitle $list1 -NewDisplayName "Applicant"
Add-FieldIfMissing -List $list1 -DisplayName "RUSBorrowerID" -InternalName "RUSBorrowerID" -Type Text
Add-FieldIfMissing -List $list1 -DisplayName "Program" -InternalName "Program" -Type Choice -Choices "PACE","New ERA","Other"
Add-FieldIfMissing -List $list1 -DisplayName "GFR" -InternalName "GFR" -Type User
Add-FieldIfMissing -List $list1 -DisplayName "Finance" -InternalName "Finance" -Type User
Add-FieldIfMissing -List $list1 -DisplayName "Engineer" -InternalName "Engineer" -Type User
Add-FieldIfMissing -List $list1 -DisplayName "TempEngineer" -InternalName "TempEngineer" -Type User
Add-FieldIfMissing -List $list1 -DisplayName "EngineerPriority" -InternalName "EngineerPriority" -Type Choice -Choices "N/A","1","2","3","4"
Add-FieldIfMissing -List $list1 -DisplayName "SOPApplies" -InternalName "SOPApplies" -Type Choice -Choices "Yes","No","N/A"
Add-FieldIfMissing -List $list1 -DisplayName "EMDraftStarted" -InternalName "EMDraftStarted" -Type Choice -Choices "Yes","No","N/A"
# NOTE: internal name is "HE4Status", not "HE4" -- SharePoint mangles the literal internal name "HE4".
Add-FieldIfMissing -List $list1 -DisplayName "HE4" -InternalName "HE4Status" -Type Choice -Choices "Yes","No","N/A"
Add-FieldIfMissing -List $list1 -DisplayName "NewEMStatus" -InternalName "NewEMStatus" -Type Choice -Choices "Not Started","Working","Waiting","Deficiencies","Complete","On Hold","Withdrawn","N/A"
Add-FieldIfMissing -List $list1 -DisplayName "LastEngineeringActions" -InternalName "LastEngineeringActions" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "LastActionDate" -InternalName "LastActionDate" -Type DateTime
Add-FieldIfMissing -List $list1 -DisplayName "NextEngineeringActions" -InternalName "NextEngineeringActions" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "NextActionDate" -InternalName "NextActionDate" -Type DateTime
Add-FieldIfMissing -List $list1 -DisplayName "DeficienciesOrIssues" -InternalName "DeficienciesOrIssues" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "ChangeRequestStatus" -InternalName "ChangeRequestStatus" -Type Choice -Choices "No","Yes","No Response Yet","Withdrawn","N/A"
Add-FieldIfMissing -List $list1 -DisplayName "ChangeNotes" -InternalName "ChangeNotes" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "ProjectDescription" -InternalName "ProjectDescription" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "AdditionalNotes" -InternalName "AdditionalNotes" -Type Note
Add-FieldIfMissing -List $list1 -DisplayName "LastUpdatedBy" -InternalName "LastUpdatedBy" -Type User
Add-FieldIfMissing -List $list1 -DisplayName "LastUpdatedTime" -InternalName "LastUpdatedTime" -Type DateTime
Add-FieldIfMissing -List $list1 -DisplayName "WeekEnding" -InternalName "WeekEnding" -Type DateTime
Add-FieldIfMissing -List $list1 -DisplayName "ReviewerNeedsAttention" -InternalName "ReviewerNeedsAttention" -Type Boolean
Set-DefaultViewFields -List $list1 -Fields @(
    "Applicant","RUSBorrowerID","Program","GFR","Finance","Engineer","TempEngineer",
    "EngineerPriority","SOPApplies","EMDraftStarted","HE4Status","NewEMStatus",
    "LastEngineeringActions","LastActionDate","NextEngineeringActions","NextActionDate",
    "DeficienciesOrIssues","ChangeRequestStatus","ChangeNotes","ProjectDescription",
    "AdditionalNotes","LastUpdatedBy","LastUpdatedTime","WeekEnding","ReviewerNeedsAttention"
)

# List 2: CTR Weekly Update History
$list2 = "CTR Weekly Update History"
New-ListIfMissing -Title $list2
Rename-TitleField -ListTitle $list2 -NewDisplayName "Applicant"
Add-FieldIfMissing -List $list2 -DisplayName "WeekEnding" -InternalName "WeekEnding" -Type DateTime
Add-FieldIfMissing -List $list2 -DisplayName "MasterTrackerItemID" -InternalName "MasterTrackerItemID" -Type Number
Add-FieldIfMissing -List $list2 -DisplayName "RUSBorrowerID" -InternalName "RUSBorrowerID" -Type Text
Add-FieldIfMissing -List $list2 -DisplayName "Program" -InternalName "Program" -Type Text
Add-FieldIfMissing -List $list2 -DisplayName "Engineer" -InternalName "Engineer" -Type User
Add-FieldIfMissing -List $list2 -DisplayName "NewEMStatus" -InternalName "NewEMStatus" -Type Text
Add-FieldIfMissing -List $list2 -DisplayName "LastEngineeringActions" -InternalName "LastEngineeringActions" -Type Note
Add-FieldIfMissing -List $list2 -DisplayName "LastActionDate" -InternalName "LastActionDate" -Type DateTime
Add-FieldIfMissing -List $list2 -DisplayName "NextEngineeringActions" -InternalName "NextEngineeringActions" -Type Note
Add-FieldIfMissing -List $list2 -DisplayName "NextActionDate" -InternalName "NextActionDate" -Type DateTime
Add-FieldIfMissing -List $list2 -DisplayName "DeficienciesOrIssues" -InternalName "DeficienciesOrIssues" -Type Note
Add-FieldIfMissing -List $list2 -DisplayName "ChangeRequestStatus" -InternalName "ChangeRequestStatus" -Type Text
Add-FieldIfMissing -List $list2 -DisplayName "ChangeNotes" -InternalName "ChangeNotes" -Type Note
Add-FieldIfMissing -List $list2 -DisplayName "AdditionalNotes" -InternalName "AdditionalNotes" -Type Note
Add-FieldIfMissing -List $list2 -DisplayName "SubmittedBy" -InternalName "SubmittedBy" -Type User
Add-FieldIfMissing -List $list2 -DisplayName "SubmittedTime" -InternalName "SubmittedTime" -Type DateTime
Set-DefaultViewFields -List $list2 -Fields @(
    "Applicant","WeekEnding","MasterTrackerItemID","RUSBorrowerID","Program","Engineer",
    "NewEMStatus","LastEngineeringActions","LastActionDate","NextEngineeringActions",
    "NextActionDate","DeficienciesOrIssues","ChangeRequestStatus","ChangeNotes",
    "AdditionalNotes","SubmittedBy","SubmittedTime"
)

# List 3: CTR App Settings
$list3 = "CTR App Settings"
New-ListIfMissing -Title $list3
Add-FieldIfMissing -List $list3 -DisplayName "SettingValue" -InternalName "SettingValue" -Type Text
Set-DefaultViewFields -List $list3 -Fields @("Title","SettingValue")
$existingSettings = Get-PnPListItem -List $list3
if (-not ($existingSettings | Where-Object { $_["Title"] -eq "CurrentWeekEnding" })) {
    Add-PnPListItem -List $list3 -Values @{Title = "CurrentWeekEnding"; SettingValue = (Get-Date -Format "yyyy-MM-dd") } | Out-Null
}
if (-not ($existingSettings | Where-Object { $_["Title"] -eq "ReviewerEmail" })) {
    Add-PnPListItem -List $list3 -Values @{Title = "ReviewerEmail"; SettingValue = "reviewer@yourorg.com" } | Out-Null
}

# List 4: CTR Temp Assignment
$list4 = "CTR Temp Assignment"
New-ListIfMissing -Title $list4
Rename-TitleField -ListTitle $list4 -NewDisplayName "Applicant"
Add-FieldIfMissing -List $list4 -DisplayName "MasterTrackerItemID" -InternalName "MasterTrackerItemID" -Type Number
Add-FieldIfMissing -List $list4 -DisplayName "OriginalEngineer" -InternalName "OriginalEngineer" -Type User
Add-FieldIfMissing -List $list4 -DisplayName "TempEngineer" -InternalName "TempEngineer" -Type User
Add-FieldIfMissing -List $list4 -DisplayName "StartDate" -InternalName "StartDate" -Type DateTime
Add-FieldIfMissing -List $list4 -DisplayName "EndDate" -InternalName "EndDate" -Type DateTime
Set-DefaultViewFields -List $list4 -Fields @("Applicant","MasterTrackerItemID","OriginalEngineer","TempEngineer","StartDate","EndDate")

Write-Host ""
Write-Host "Done. All 4 lists created/updated on $SiteUrl" -ForegroundColor Cyan
Disconnect-PnPOnline
```

**After running this script, still do Checkpoint 1** (verify the HE4Status internal name, verify the 2 config rows) — the script is a shortcut for the clicking, not a substitute for confirming it worked.

---

## Appendix C — Quick Links

| Site | Purpose |
|---|---|
| Your SharePoint site | Create/manage the 4 lists |
| `myapps.microsoft.com` (or your tenant's app launcher) | The reliable way to find the correct Power Apps/Power Automate URLs for your specific tenant — click the tiles rather than guessing a URL |
| Power Apps Studio | Build the canvas app (URL varies by tenant — see Part 0) |
| Power Automate | Build the 6 flows (URL varies by tenant — see Part 0) |

**Sign-in note:** all of these use the same Microsoft 365 work account (single sign-on) — if you're already signed into Outlook/Teams on the computer, these should open already signed in. A prompt for a separate login on any of them, where your normal password doesn't work, is a licensing/IT question, not a build issue.
