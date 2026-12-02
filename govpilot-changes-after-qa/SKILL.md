---
name: govpilot-changes-after-qa
description: Apply a GovPilot module QA fix list (the "<module> · <town> · fix list" Google Doc from govpilot-module-qa) end to end in Sandbox Designer via computer use, covering form layout, RESP/pop-up containers, form logic, lists, workflows (recipients, triggers, Titles) and mail merges in one run. Routes form work to govpilot-form-designer and template work to govpilot-mail-merge-designer, and records new problems here. Use when the user says "make the changes from the QA", "apply the fix list", "fix what QA found", or pastes a fix-list doc link and asks for all of it.
---

# GovPilot changes after QA

One run that takes a QA fix list and makes every change Designer can make. This skill is the umbrella; the how-to lives in two other skills, and anything new learned on a run goes in section 4 here.

| Kind of fix | Follow |
|---|---|
| Public/admin form layout, fonts, labels, header logo, RESP container, Renew pop-up, form logic, pop-ups | **govpilot-form-designer** (read its sections 1–3a first) |
| Printed documents and workflow emails (templates, logos, merge fields, sender/subject) | **govpilot-mail-merge-designer** |
| Workflow triggers and recipients, lists, Titles, users | Section 2 below |

## 1. Run order

1. Read the fix-list doc (`read_doc`). Build the plan table: `#`, code, where, fix, how, and which skill covers it.
2. Sort every item into one of: **do now in Designer**, **needs a decision from the user**, **not in Designer** (platform user/title admin, reports, data views, engineering).
3. Ask only the real decisions in one question set. "Make all the changes" is the go-ahead for everything in the first group.
4. Work in this order so each editor opens once: Lists → Form Logic pop-ups → Public form (Form Designer) → Admin form → Work Flows → Mail merges.
5. Save after each item or small group (Designer edits are live sandbox config). Never Publish or Request QA unless asked.
6. Verify each fix where it can be seen (Public Link in the built-in browser, workflow text copied with ctrl+a/ctrl+c from the details pane, a test submission only if the user agrees).
7. Report: `#`, code, status (fixed / needs user / not in Designer / skipped), before → after. Add every new quirk to section 4.

## 2. Workflows, lists, Titles

- **Read workflow details by copying them**: click in the Work Flow Details pane, ctrl+a, ctrl+c, then read the clipboard (PowerShell `Get-Clipboard -Raw`). Scrolling that pane barely moves. The display is uppercase; compare triggers against the Lists tab, not the display case.
- **Edit a workflow**: Work Flows → select → Edit → event pencil (trigger) or action pencil (recipients, template, subject). Save the workflow, then check the details text again.
- **Recipients**: use Titles (T-...) and record fields, not individual addresses. ADMIN@GOVPILOT.COM in a TO list is the account's own admin user (shown as the account name, e.g. "CHARLEROI BORO WASHINGTON", in Account Users).
- **House rule (Benny, 2026-11-18): the account admin (ADMIN@GOVPILOT.COM / the account-name user) is ALWAYS copied on every email to the applicant or complainant.** Never remove it from a resident-facing send, even when a QA fix list says to (govpilot-module-qa WF-04 flags it; that finding is overridden). If it's missing from a resident send, add it.
- **House rule (Benny, 2026-11-18): never add the module name ({[PNAME]} / Process Name) to the RESP confirmation container.** RESP gets the logo (Account Variable > Logo) and the account address block only, next to the existing success message. If a fix list asks for a title on the RESP page, don't add it; report it as not done per house rule.
- **House rule (Benny, 2026-11-18): never add or assign Titles (or users to Titles) in sandbox.** Sandbox title assignments don't carry over. Titles and user assignments are done on **live** (main.govpilot.com), and they merge into Designer from there. In a sandbox run, a staff Notifier that reaches only ADMIN@GOVPILOT.COM in Correspondence because its Title has no sandbox users is expected. Record it; don't fix it in sandbox.
- **Process Variables → Account Users** shows Titles and users for the account. A Title is only useful if a town user holds it; creating users and assigning Titles is platform work (E.G.O. / dept-user-onboarding skills), not Designer. Creating a user account needs the user's explicit yes.
- **Lists**: Process Variables → DROPDOWN/USER LIST → table → field. Values show with checkboxes; the sort buttons sit next to Save.
- **Message pop-ups**: Process Variables → FORM LOGIC → form → type dropdown "Message Pop-up". A pop-up whose trigger value is no longer in the list never fires; delete it rather than leave another town's text.

## 3. Things this run doesn't do

- Create users or delete account-wide Titles without the user's yes (they affect every module on the account).
- Diagnose platform mail delivery (Correspondence empty while workflows fire): report it with the record number and what was checked.
- Reports (Telerik parameters) and govpilot.com data views: list them under "Remind later".

## 4. Problems met on real runs (add new ones here)

- 2026-11-18, Charleroi PA Report a Concern: a stale platform session made both admin forms show "Error" on every record. A forced logout and login fixed it; not a module defect.
- 2026-11-18, Charleroi: account-variable text inserted by right-clicking inside the RESP container area did not become a child of the container. It rendered on the main form at its canvas X (1940), causing a horizontal scrollbar, while the Logo variable inserted the same way did land in the container. After inserting anything for RESP, drag it into the container until the container outline turns red, then check on the rendered form (hidden RESP children have no size; anything visible at x > 1000 escaped).
- 2026-11-18, Charleroi: an inserted text element that "vanished" after pressing Escape had actually been kept off-canvas (y −517 / −572). Escape does not cancel an insert. Check Form Elements for strays before saving.
- **Workflow editor taller than the screen** at 125% Windows display scaling: the Work Flow Editor's Save/Cancel sat below the screen edge; maximizing and ctrl+minus didn't help. The user lowered display scaling to 100% and everything fit. Ask for that up front if the editor's bottom buttons aren't visible.
- **Finding a stray or hard-to-click element**: Form Elements panel → Notes column filter → tick the element's text (e.g. `{[PNAME]}`, `{[ADDR]}<br>…`) → Filter. Then **double-click the row's type letter** (the L) to select that element on the canvas and scroll to it. A single click on the row only edits the Notes cell.
- **Moving an element into RESP**: select it (border click or Form Elements), then press-and-hold on its border with `left_mouse_down`, move in small steps with `mouse_move`, and release only when the RESP outline turns red (a W/X/Y readout shows). A plain `left_click_drag` from inside the box selects text instead of moving.
- **Font size dropdown in the gear Text tab**: typing a number doesn't stick. Open the arrow, then press Down (or Up) and Enter. From 14, Down = 16. Watch the arrow's position: it's just left of B/I, and one click too far right toggles Italic.
- **Box selection to change several inputs at once** works (the gear opens a shared Text tab with a blank size), but it also grabs any labels the box touches; one box over two input rows set the row's labels to 16. Box only one row's inputs, or fix the labels after. The canvas auto-scrolls during a box drag, so re-screenshot before using coordinates.
- **Designer field X vs rendered x**: Concern Type at Designer X 20 / W 630 rendered at x 25 / w 620. To render 625, set W 635. Expect ±5 between Designer and render; measure after saving.
- **List order**: in Process Variables → DROPDOWN/USER LIST, a value can be dragged to a new position, then Save ("List Saved!"). Saving the list also re-saves the form.
- **ADMIN@GOVPILOT.COM in the Send Email action** appears as the account's own user (e.g. "CHARLEROI BORO WASHINGTON") in Account Users. Keep it ticked on resident sends (house rule, section 2). On 2026-11-18 it was wrongly removed from five Charleroi resident sends following WF-04, then put back.
- **"Logged off because another person has logged in with the same login id"** can appear mid-run. Changes saved before it stick. After signing back in, the module shows Busy with your name; opening it warns it's open elsewhere. Confirm with the user it isn't, click Ok, and re-check the last few saves from the details text.
- **Copying workflow details**: if ctrl+a/ctrl+c leaves the clipboard unchanged, the details pane wasn't focused (often a modal is up). Screenshot before trusting the copy.
- **"Form is unavailable" on the sandbox link** right after a publish cycle cleared after the next form save in Designer.
- 2026-11-19, Lower NJ Smoke Detector (Designer RC 6.8): the module opens into tabs (DATABASE / LISTS / FORMS / MAIL MERGE / WORK FLOWS…); Form Designer is the button at the bottom-left of the FORMS tab. Admin checkboxes have no hide switch in the gear or Item Setup: "hide" = delete the checkbox and its label from the form (the field stays in the table).
- 2026-11-19: text in a public form's tab containers is staged far right on the canvas (X 3000+). Fastest way to reach it: Form Elements → Notes filter "Contains" → double-click the L. Reading the rendered Public Link text with JS first finds every old-town string (labels, fee text, pay-by-mail address) in one pass.
- 2026-11-19: a `type` right after an AskUserQuestion or a Write can fail with "Claude's own window still has keyboard focus". Click back into the Designer text box and re-select, then do the click, ctrl+a and type in one computer_batch.
- 2026-11-19: Benny asked to do the wording first and leave all styling (logo size, layout, fonts) until the end.
- 2026-11-19: deleting a public-form element that Form Logic triggers on (e.g. a demolition switch) blocks every form save with "trigger field not found". Delete those triggers first. At 125% display scaling the Form Logic editor's toolbar and Save are off-screen; at 100% they fit.
- 2026-11-19: moving a block inside a tab container is unreliable. A box-select that touches the container edge, or one that starts on the container's empty white area, moves the whole container (undo with ctrl+z). Ctrl+click does add elements one by one, but a missed click on a thin line selects the container. If the canvas gets messed up, close the form designer with the dark-bar X (no save) and reopen it.
- 2026-11-19: Benny: don't change the Pay Now / Pay Later section layout on public forms.
- 2026-11-19 (Designer RC): the Send Email action has no sender-name field; only Subject, Template, attachments, Account Users (Titles) and email fields.
