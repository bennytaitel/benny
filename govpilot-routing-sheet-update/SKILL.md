---
name: govpilot-routing-sheet-update
description: Apply a customer's "Report a Concern - Discovery Sheet" / routing sheet (checked Concern Types, Dept Assigned, contact, escalation yes/no and days, supervisor) to a town's Report a Concern module in GovPilot Designer (RC) via computer use. Replaces the Concern Type list, trims the Department Assigned dropdown, rewrites the (1) New, (2) Assign Dept and (8) Escalation workflows, and sets the Escalation Date default. Use when the user pastes or screenshots a routing/discovery sheet and says "update the workflow for <town>", "apply this routing sheet", or "set up report a concern from this sheet".
---

# Apply a routing sheet to Report a Concern (GovPilot Designer RC)

The user supervises, so keep them posted. Designer edits are live config. Confirm the plan, then work step by step, verifying each step.

## 0. Read the sheet and confirm the plan

- Only **checked** rows count. For each one, note: Concern Type (exact sheet wording), Dept Assigned, Contact Name/Email, Escalation? and days, Supervisor Name/Email, and CC.
- Use the sheet wording **exactly**, including odd spacing like "Vacant Property/ Home". **Commas break the list upload**: drop the comma (for example "Junk Trash or Debris on Property") and tell the user.
- Department Assigned dropdown = the departments the sheet uses, plus Administration, because a dropdown needs at least 2 values.
- Recipients go to the department's **title** account user (for example "Code Enforcement Concerns" = T-RAC-CODE-ENFORCEMENT), not to personal emails. Keep ADMIN@GOVPILOT.COM (the town account user) as well, unless told otherwise.
- **Escalation (agreed with the user, Charleroi 2026-11)**: escalate everything by department. Set the Escalation Date field default to `System Date + N DAY`, and filter (8) Escalation to `Status = New AND Department Assigned = <dept>`. Per-concern filtering isn't practical: "Is contained in" takes only one value. If the sheet mixes depts or day counts, ask the user.
- "Delete unnecessary workflows" means **unused events** inside these workflows, not whole workflows. Ask before deleting a whole workflow.

## 1. Setup

- `request_access` for "GovPilot Designer (RC)" with clipboardRead and clipboardWrite. Check that the header reads `Current Account: <TOWN> (<AID>)`.
- **Never call `open_application` while Designer is already open.** It starts a second instance on the login screen, and you must never sign in there. If another app is in front, ask the user to click Designer, or close the new instance's window with its X (the login one only).
- Read every workflow first. Select it, click in the Work Flow Details pane, then ctrl+a, ctrl+c, `read_clipboard`. The details text doesn't show record filters.
- Designer lags. If a click does nothing, wait 2–3 s and re-screenshot. A late "Form saved successfully" popup can swallow the next clicks.

## 2. Concern Type list (PROCESS VARIABLES > DROPDOWN/USER LIST > Report a Concern > Concern Type)

The LISTS tab's "New List" CSV upload creates a *new* list (no header row, 2 identical columns, CRLF line endings, no commas). It **won't overwrite** an existing name ("list name already exists"), and a new list didn't show up for the field. Edit the values in place instead:
- **Select a row by clicking far right of its text** (for example x≈1200). Clicking the text toggles its checkbox instead.
- **Delete**: select, then X. Each delete saves at once ("Form 'Report a Concern' saved successfully!" → Ok). Delete **bottom-up** so rows above don't move, and zoom to confirm the highlight before each X. If X does nothing (lag), click Edit on another row or re-select; don't click X blind.
- **Rename** (keeps history): select, pencil, ctrl+a, type the new text, OK.
- **Add**: +, type, OK.
- Then sort A–Z. Of the two sort buttons, the **right** one is A–Z; the left one is Z–A. Click **Save** → "List Saved!".

## 3. Department Assigned dropdown (same screen, Department Assigned field)

Delete every value except the sheet's depts and Administration, bottom-up, the same way as above. Re-select the field to confirm the result.

## 4. (1) New workflow (trigger: Concern Type changes)

Click Edit and wait 4 s.
- **Delete** events for removed concerns: select the row, trash icon, then Ok on "Are you sure to remove this event?". Zoom on the list before each delete. The order is not alphabetical and re-sorts after edits, so re-read it often.
- **Renamed concerns**: open the event (pencil). Specific Value is blank, because the old value is gone. Pick the new value from the dropdown (scroll it down for later items), set the description to `Value is = <value>`, and click Done. Then Ok on the "No user was selected" warning, which is intended (Any User). Leave "When Record is" = Both.
- **Action dept**: select the event, then the `Modify [Department Assigned]` action, then the actions pencil. Set Specific Value to the dept (the dropdown lists the dept values) and click Done. Values from deleted depts show as blank.
- **New concerns**: select a finished event, click the copy icon ("cloned successfully" → Ok). Open "Copy Of …", set the value and description, Done.
- Keep the "Changed to any value" event (responder email + Status = New).
- Save often. Saving closes the editor; reopen with Edit. Verify via the details text: every concern → correct dept.

## 5. (2) Assign Dept workflow (trigger: Department Assigned changes)

- Keep the Administration event. Repurpose one old event for each sheet dept: change its value and description. It keeps the "Report a Concern Notifier" email.
- In each email action, check the dept's title in *Account Users* (keep CHARLEROI-style town account = admin). Done.
- Delete all other dept events (bottom-up, zoom first). Save, then verify the details text shows `TO: ADMIN@GOVPILOT.COM, T-RAC-<DEPT>`.
- The user also wants **Administration Concerns CC'd** on the other dept events "just in case". Type the title code into the action's free-text **Cc** box: `t-rac-administration`. Title codes aren't shown in the picker. To learn one, tick the title in Send To, Save, and read the details text (e.g. Administration Concerns = T-RAC-ADMINISTRATION, Code Enforcement Concerns = T-RAC-CODE-ENFORCEMENT). Cc'd titles show up in the details TO list.
- In (1) New, **clear the Cc** (old template had `t-rac-admin;t-rac-zoning`) on the "Changed to any value" thank-you email (Report a Concern Responder). It should go only to admin + the complainant email field.
- **Don't publish** unless the user says so; they often have more module work first.

## 6. (8) Escalation (Scheduled Check, two events: system date = / > escalation date)

- For each event, open it (pencil) and click "+" in Record Filter. The new row defaults to "Amount Paid": click the field dropdown and **type "Dep"** to jump to Department Assigned. Set Is equal to, then the dept, then Done. Keep the existing `Status = New`.
- In each event's Send Email action, check the dept title (keep admin) and click Done. Save.
- Reopen one event to confirm the filter saved (the details text doesn't show it), then Cancel.
- DATABASE tab > Report a Concern > **Escalation Date** > pencil. Set Date Default Value to `System Date + N DAY` and Save. Field Properties should read `Default Value: System Date + N DAY`, `Is Read Only: Yes`.

## 7. Finish

- Nothing goes live until **Publish**. Ask the user before publishing (1), (2) and (8). They may also want Build & Verify / re-save forms afterward (see govpilot-module-export).
- Point out leftovers you saw but didn't change: Form Logic events on old concern values (for example "Concern Type = Street Light Out"), the responder email's CC titles (T-RAC-ADMIN, T-RAC-ZONING), unused workflows like (6) Inspections with another town's inspectors, and the contact/supervisor emails. Designer can't show which address a title sends to, so the user must check that the title has Holly/Jamie-style contacts.
- Report a short summary: list values, dropdown, each workflow's events and recipients, the escalation days, and what still needs publishing.
