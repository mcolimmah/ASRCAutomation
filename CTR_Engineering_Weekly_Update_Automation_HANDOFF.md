# Handoff / Context Document: CTR Engineering Weekly Update Automation
Read this first if you are an AI assistant (Codex or otherwise) picking this project up without prior conversation history. It summarizes what has been decided, what exists, and what's left.

## 1. What this project is
Marshal (the user) manages/oversees CTR engineering weekly status updates for RUS PACE/New ERA loan-guarantee applications. Today the process is a shared Excel workbook (`Engineering Assignments Summary 07-02-26.xlsx`) that engineers manually edit and a reviewer manually scans. The goal is to replace that with a Microsoft 365 low-code app: each engineer opens one screen, sees only their own assigned projects, edits status fields, clicks submit once — and a reviewer gets a separate live dashboard plus a weekly email summary, instead of manually checking the workbook.

## 2. Critical constraint — read this before suggesting anything
**The actual build happens on a government-restricted work computer that does not allow AI tool use.** Marshal cannot use Claude/ChatGPT/Codex etc. on that machine, and cannot paste live/sensitive data into any external tool from that environment. That means:
- Every deliverable for this project must be a **fully self-contained, literal step-by-step document** — exact clicks, exact column names/types, exact formulas/expressions — written so it can be followed with no AI assistance present.
- Do not assume you (the AI) will be executing anything live against Marshal's tenant — you have no access to it, and shouldn't ask for the site URL/credentials expecting to act on them directly. Treat this as documentation/spec work, not live implementation.
- Never suggest pasting real applicant data, RUS Borrower IDs, or the Change Request narrative text (see Section 5) into any external/non-approved tool, even "for troubleshooting."
- Solution must use only Microsoft 365 tools already approved: SharePoint Lists, Power Apps (canvas app), Power Automate, Excel/Power BI. No external databases, no external AI APIs.

## 3. Files in this project folder and what each is for
| File | Purpose |
|---|---|
| `CTR_Engineering_Weekly_Update_Automation_README.md` (+ matching `.docx`) | The design spec. Explains the *what and why*: SharePoint list schemas, Power Apps screen design, Power Automate flow list, reviewer dashboard views, migration plan, security notes, acceptance criteria. This is the source of truth for architecture decisions. |
| `CTR_Engineering_Weekly_Update_Automation_BUILD_STEPS.md` | The literal *how*: click-by-click SharePoint list/column creation, full Power Apps control-by-control build with every Power Fx formula written out, full Power Automate flow steps/expressions for all 7 flows, Excel migration steps, and a pre-go-live test checklist. This is what Marshal carries to the restricted computer and follows directly. |
| `Engineering Assignments Summary 07-02-26.xlsx` | The real, currently-in-use source workbook. Tab `All CTR App Assignment Summary` (69 rows, 27 columns) is the one being migrated — see data findings below. Other tabs (`NewERA_Environmental`, `PACE_Environmental`, `Form 10 Clearance Assignments`, `Temp Engr Assignments`) exist but are explicitly out of scope for this first phase. |
| `CTR_Engineering_Weekly_Update_Automation_HANDOFF.md` | This file. |

**If the .md and .docx README versions ever diverge, the .md is authoritative** (it was updated later; the .docx was not regenerated after the last README edit as of this handoff).

## 4. Architecture decided so far
- **4 SharePoint Lists**: `CTR Engineering Assignment Tracker` (master, current status), `CTR Weekly Update History` (append-only audit log), `CTR App Settings` (small config: current week ending, reviewer email), `CTR Temp Assignment` (models temporary engineer coverage with start/end dates and automatic revert).
- **1 Power Apps canvas app** ("CTR Engineering Updates") with 3 screens:
  - **My CTR Assignments** — engineer-facing. Identity is auto-detected via `User().Email` filtering (`Engineer.Email = User().Email`) — there is deliberately **no manual name/identity picker**, since that would let anyone edit anyone else's rows. Edits are held in a local collection (`colMyProjects`) until one "Submit Weekly Updates" button patches everything back at once (into both the master tracker and a new history record per project).
  - **Reviewer Dashboard** — reviewer/admin-only (gated by an email allowlist variable `gblIsReviewer`, since there's no separate "role" list yet). Shows all projects with filter buttons (Missing Updates, Overdue, Deficiencies, Waiting, Completed This Week, Priority, Unassigned) and workload-by-engineer grouping. Completely different view/screen from what engineers see.
  - **New Project Intake** — reviewer/admin-only. This is how new projects (and new GFR/Engineer assignments) get created — GFR/Engineer/Finance are **Person fields** resolved live against the Microsoft 365 directory, so a brand-new hire is selectable immediately with no schema change.
- **7 Power Automate flows**: Submit Weekly Updates (optional — v1 handles this inside Power Apps directly via `Patch`, see BUILD_STEPS §2.4 vs §3.7), New Project Assigned, Weekly Reminder, Missing Updates Alert, Reviewer Summary (the weekly email digest to the reviewer, separate from the Reviewer Dashboard screen), Deficiency/Complete Notification, Temp Assignment Swap.
- **Reviewer gets two distinct things**, confirmed explicitly in conversation: (1) the live in-app Reviewer Dashboard screen, and (2) a passive weekly summary email (Friday mornings) — neither of which engineers can see.

## 5. Data findings from the real Excel file (already folded into README §9 and BUILD_STEPS Part 4)
Found by actually reading `All CTR App Assignment Summary` (69 rows):
- **Engineer/GFR/Finance name inconsistency**: first-name-only entries ("Thomas", "Vicki"), inconsistent case, nickname variants ("Tori Graves" vs "Victoria (Tori) Graves"). Must be cleaned/normalized to match the M365 directory before import, or the Person-field identity filter will silently miss rows.
- **10 rows have no Engineer assigned**, some already at "Deficiencies" status — these need to stay visible via the dashboard's "Unassigned" filter, not disappear.
- **"Change Request" column is narrative text, not a status flag** — most rows say "No," but a meaningful number contain full paragraphs (sensitive policy/DEI/executive-order change narratives). Migration splits this into a derived `ChangeRequestStatus` choice value plus the full original text preserved verbatim in `ChangeNotes`. This text is flagged as sensitive — never send it (even paraphrased) to an external tool.
- **Temp assignment isn't naturally modeled** in the old sheet (just Yes/No flag columns + a separate tab) — hence the new `CTR Temp Assignment` list with automatic swap/revert via the Temp Assignment Swap flow.
- **Applicant name is not a unique key** (e.g. Golden Valley Electric Association and Poudre Valley REA each legitimately have 2 rows for different projects/engineers) — don't build any matching logic keyed off Applicant name; the SharePoint item ID is the real key.
- **Environmental completion status lives in separate tabs** (`NewERA_Environmental`/`PACE_Environmental`), not in the tab being migrated — explicitly deferred to a future phase, not silently dropped.

## 6. Status as of this handoff
Done:
- Design spec complete (README, all 14 sections).
- Full build-steps document complete (SharePoint lists, Power Apps formulas, Power Automate flows, migration steps, test checklist).
- Real workbook cross-checked against the schema; all data-quality gaps identified and folded into both documents.

Not yet done:
- Nothing has been built in the actual Microsoft 365 tenant yet — Marshal has not yet taken this to the restricted work computer.
- The `.docx` version of the README was not regenerated after the most recent `.md` edits (new-GFR/new-Engineer handling, submission-flow walkthrough, data-quality section were added to the `.md` only).
- No `.docx` version of BUILD_STEPS exists yet.
- The optional server-side "Submit Weekly Updates" Power Automate flow (BUILD_STEPS §3.7) is documented as an alternative but not required — v1 assumes the in-app Patch approach (§2.4).
- No decision yet on whether "Reviewer/Admin" access will stay a hardcoded email allowlist long-term or move to a proper SharePoint permissions group/list.

## 7. Likely next steps
- Regenerate `.docx` versions of README and/or BUILD_STEPS if Marshal wants printable/carryable copies that match the current `.md` content.
- If Marshal reports issues while actually building on the restricted computer (a formula didn't work, a control behaved differently, etc.), the fix should be reflected back into `BUILD_STEPS.md` so it stays accurate for next time — treat it as a living build log, not a one-shot document.
- If the reviewer/admin allowlist approach feels fragile, consider replacing it with a SharePoint group-based permission check instead of a hardcoded email list in Power Fx.
- Section 3.7 of BUILD_STEPS (moving submit logic into a Power Automate flow) is worth revisiting only if a second app/entry point needs to reuse the submit logic.
