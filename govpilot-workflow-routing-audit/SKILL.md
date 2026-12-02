---
name: govpilot-workflow-routing-audit
description: Audit a GovPilot workflow (e.g. "Report a Concern (1) New") in GovPilot Designer IV against a routing table the user pastes (Concern Type -> Dept Assigned). Opens every event and its action one at a time and checks that the department matches, the Specific Value matches the Event Description, "When Record is" = Both (new and edited), and no Account Users are checked (Any User). Read-only: reports mismatches, never saves. Use when the user says "compare the <town> workflow with this routing", "check the dept assigned", "audit the concern routing", or pastes a Concern Type / Dept Assigned list.
---

# GovPilot workflow routing audit

Read-only audit. Never click **Save** or **Done**; always leave dialogs with **Cancel**. If the user asks for fixes, list them first and get a yes before changing anything.

## Inputs

- **Account**: the town (the header shows `Current Account: <NAME> (<AID>)`). Confirm it matches what the user named before you start.
- **Module / workflow**: default `REPORT A CONCERN` > `WORK FLOWS` > `Report a Concern (1) New`.
- **Routing table**: pasted pairs of Concern Type and Dept Assigned. Blank dept = no routing expected. "Other (in notes column)" = dept `Other`. Normalize typos such as "Public Wokrs" to Public Works.

## Rules each event must pass

1. **Dept**: the action `Modify [Department Assigned]` value equals the routing table's dept for that concern type.
2. **Value matches description**: the event's Specific Value (dropdown) matches its Event Description (`Value is = ...`). Flag abbreviated or differently worded descriptions too, e.g. description "Junk/Trash" with value "Junk/Trash/Debris on Property".
3. **When Record is = Both**, so it fires on new and edited records.
4. **No Account Users checked**, so anyone can trigger it. The details text shows this as `Change Users: Any User.`
5. **Coverage**: every concern type that has a dept needs an event. Also list events with no row in the table, and table rows with no event.

## Procedure (computer use, app "GovPilot Designer IV")

1. `request_access` for GovPilot Designer IV with `clipboardRead: true`. Take a screenshot. If a Work Flow Editor or event dialog is already open, it may be the user's unsaved work: tell them, and don't cancel it without asking.
2. **Fast first pass**: select the workflow in the left list. The **Work Flow Details** pane shows the full text spec. Click inside it, press ctrl+a then ctrl+c, and call `read_clipboard`. This gives every event's Description, `Trigger: Field Changed To = <value>`, `Change Users`, and action (`MODIFY FIELD [DEPARTMENT ASSIGNED] TO X`). Use it to build the comparison table. It does **not** show New/Edited/Both.
3. **Per-event pass** (the user wants every event and action opened):
   - Click **Edit** (top-left) and **wait ~3 s** before clicking anything. Clicking too early closes the editor.
   - For each row in *Work Flow Events*: click the row and wait 1 s. Click the action row in *Event Actions*, then the Event Actions pencil. Wait 2 s, then zoom on Table/Field/Specific Value. Click **Cancel**. Click the Work Flow Events pencil, wait 2 s, then zoom on Changed To / Event Description / Specific Value / When Record is. Click **Cancel**.
   - The event list re-sorts after the first Cancel, then stays in that order. Identify each event by the description in its dialog, not by row position. Keep a checklist until all N events are seen.
   - The list's mouse-wheel scrolling is slow. Drag the scrollbar thumb to reach the bottom rows.
   - The "Changed to any value" event usually has two actions (Send Email and Modify Status). Note them, but they aren't routing.
   - Batch about 5 events per `computer_batch`.
4. Close with **Cancel** on the editor. Never Save.

## Other checks worth making

- **Clicks**: if a pencil click does nothing, the next click lands on the list behind it. Wait 2 s after selecting a row, hover the pencil for 1 s, then click. Dialog positions change with window size, so re-screenshot when the layout looks different.
- **Blank Specific Value**: a blank dropdown means the value is no longer on the list and the event can never fire. Compare against the field's list on the LISTS tab (its Usage pane shows which list the field uses).
- **Scheduled (escalation) workflows**: the details text hides record filters and Cc. Open every event for its filter and every email action for its Cc. Check each date field's Default Value on the DATABASE tab against the agreed day counts.
- **Recipients**: Designer shows account user names, not their addresses, so tell the user which addresses still need checking.

## Fixing descriptions (only after the user says yes)

- If another app is in front, **don't** call `open_application` for GovPilot Designer IV. It starts a second instance on the login screen, and you must never sign in. Ask the user to click the existing Designer window, or close the new instance's window with its X.
- Click **Edit** and wait 3 s. For each event: select the row, click the events pencil, and wait 2 s. Triple-click the Event Description box, press ctrl+a, type `Value is = <exact Specific Value text>`, and zoom to confirm. Then click **Done**.
- Clicking Done shows a *Designer Warning: "No user was selected, anyone can trigger the work flow."* That is the intended setting, so click **Ok**.
- When every edit is done, click **Save** on the Work Flow Editor. Saving reorders the events (edited ones move to the end). This is cosmetic; each event fires on its own value.
- Verify by copying the Work Flow Details text again (ctrl+a, ctrl+c, `read_clipboard`).
- Saving doesn't publish. Ask the user before clicking **Publish**.

## Output

A table with these columns: Concern Type | Expected Dept | Workflow Dept | Value↔Description | When Record | Users | Status. Then short lists:
- dept mismatches
- description/value mismatches (give the exact current description and the suggested `Value is = <exact value>`)
- missing events (dept expected, no event)
- events not in the table
- rows with a blank dept and no event (OK, but confirm with the user)
