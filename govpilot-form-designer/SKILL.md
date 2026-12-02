---
name: govpilot-form-designer
description: GovPilot Form Designer work via computer use, chiefly applying a GovPilot module QA fix list (the Google Doc that Millie's govpilot-module-qa skill produces, titled "<module> · <town> · fix list" with "Fix before publish" / "Fix after publish" items like "[F-15, #1]") directly in GovPilot Designer via computer use. Works through the public form, admin form, RESP/confirmation container, Renew pop-up, form logic, dropdowns and labels, then reports what was fixed, skipped, or needs the user. Use when the user pastes a QA fix-list doc link or says "make these QA changes in Designer", "apply the fix list", or "fix what QA found", or for any public/admin form layout change in Designer. Mail merge (email/letter/print template) items go to the govpilot-mail-merge-designer skill.
---

# GovPilot Form Designer: apply a QA fix list

The QA doc lists findings as `Location → problem → fix [CODE, #n]`. This skill makes those fixes in **Sandbox** Designer. The user supervises, so keep them posted. Designer edits are live sandbox config: confirm the plan, then work item by item and verify each one.

## 0. Read the doc and build the plan

- Read the doc with the Google Docs `read_doc` tool (doc ID from the URL). Note the town, module, test record and sandbox form link from the header line.
- Make a table: `#`, code, where (public form / admin form / RESP / pop-up / list / report / view), the fix, and how you'll do it.
- Apply the **house decisions** below. They override the doc's suggestion.
- Show the plan, flag what Designer can't do (see section 5), and wait for a go-ahead. Ask only about real choices.

### House decisions (from Benny, 2026-11-10)

| Finding | Do this |
|---|---|
| Missing logo in a form **header** (F-07 etc.) | Right-click on the form canvas, then add the logo **via a Process Variable or Account Variable** (Account Variables > Logo slot 1 is the town logo). Don't upload an image file. Place it at **X 25, Y 25**. |
| Missing logo on the **confirmation page / RESP container** (G-03) | Add the logo to the form the same way, then **click and drag it into the RESP container** by hand (`left_click_drag`). Item Setup can't put it inside. Move the container afterwards to check the logo moves with it. Using the same Logo variable in the header and in RESP is fine (see section 3b). |
| Wrong or leftover logo after an **export** (another town's image, a blank placeholder) | Follow section 3b. If the old logo element won't show or select in Designer, **stop and hand it to the user** in plain words; don't build workarounds around it. |
| Renew Your Application pop-up has fewer than 4 identifying fields (N-03) | Add the **two most useful identifying fields** that exist on the record. Pick fields an applicant knows and that narrow the match, e.g. Business Owner Name, Facility/Property Address, ZIP, Owner Phone. Don't use a free-text description. Tell the user which two you chose and why. |
| Report parameter fixes (RPT-xx, e.g. "Date From" → "Date To") | **Skip for now.** Add it to the "Remind later" list (see section 6). |

## 1. Setup

- Load the computer-use tools in one ToolSearch call, then `request_access` for the GovPilot Designer app (clipboardRead and clipboardWrite).
- **Never call `open_application` while Designer is already open.** It opens a second instance on the login screen. **Never type credentials.** If the login window comes to the front, ask the user to bring the signed-in window forward.
- Find the account (filter by name, check the AID/state), then the module. Open it with the pencil.
- Chime before stopping for the user and at the end: `(New-Object Media.SoundPlayer 'C:\Windows\Media\Windows Notify System Generic.wav').PlaySync()` in PowerShell.
- Designer lags. Wait 3–5 s after clicks and 15–20 s after opening a form designer. If a click does nothing, re-screenshot before clicking again. A late "saved successfully" popup can swallow the next click.
- Never use browser Back/Forward if Designer is in a browser tab: it logs you out.

## 2. Order of work

Group fixes by form so each form opens once:
1. **Public form** (FORMS tab → module name form → Form Designer): layout (x positions, widths), fonts and sizes, headings, labels and wording, header logo, Renew pop-up container, RESP container logo.
2. **Admin form** ("<Module> Admin"): layout fixes, label consistency.
3. **Lists / Process Variables**: wording in lists, if any.
4. Skip reports and govpilot.com data views (section 5).

Save after each item or small group, not only at the end. Saving can close panels; reopen as needed.

## 3. How to make each kind of fix

- **Position / size (x, width, font size)**: select the element, open Item Setup or the gear → **Size** tab and type exact X / Width values; **Text** tab for font family and size. The QA doc's numbers are rendered pixels; Designer values usually match 1:1. Check one element first, then re-check against the doc after saving. The Form Elements panel helps select elements that are hard to click.
- **Moving elements**: type exact values in the gear → Size tab, or drag with the mouse. Keyboard shortcuts (arrow keys etc.) don't move lines. Don't press Tab in a Size field: it shifts selection to the next element (often a divider). Commit a value with Enter or by clicking elsewhere.
- **Header address block = Account Variables** (right-click → Insert Account Variable → Address, City, State, Zip Code, Phone, Website). That's the rule; if the customer wants a department address they'll ask. Logo also comes from Account Variable > Logo.
- **Section headings**: change every heading the doc names, not just one. Use Form Elements filtered to type L to find them all.
- **Wording / labels** (B-01, B-02, N-02): double-click the text, ctrl+a, type the new text. **Click elsewhere on the canvas before Save** (known label-save bug). If the same label is in a RESP container, a pop-up, the admin form, or a print/mail merge, change it there too, or list the leftovers.
- **Section naming consistency (B-02)**: use the public form's section name everywhere you can change in Designer (admin form headings, validation messages = field labels). Printed application = mail merge or report: change a mail merge if it's simple; list a report as a leftover.
- **Renew pop-up fields**: the pop-up is a container with lookup fields and the "Find My …" button wired to **Start record locator**. Insert the two fields (Insert Data Fields, Add Label checked), drag them into the container in line with the existing ones, then open the button's Form Logic / locator setup and add the new fields to the match criteria. Check by moving the container.
- **Form Logic**: Form Logic button → left page icon for a trigger, Done → select the trigger → right page icon for the action, Done → **Save** in the logic editor → **Save** the form.
- **Widths that make the page scroll sideways** (e.g. legend 1050 on a 1000 canvas): set Width ≤ 1000 − X.

## 3b. Logos on public forms (learned on Troy IL Rental Registration, 2026-12-01)

**How it should end up** (Benny's fix on Troy, verified in the page HTML):
- Header: `<img src='LOGO-logoURL' class='globalFieldLOGO'>` at **X 25, Y 25**, 75×75.
- RESP (confirmation page): a second `LOGO-logoURL` image inside the RESP container (Troy: X 40, Y 70).
- Both use Account Variable **Logo** (slot 1). No hard-coded image URLs, no other town's file.

**Check what a form has before touching it:**
1. FORMS tab → select the form → Form Element Groups → **Image** count; click it for the Area (Main Form / Form:RESP).
2. Form Designer → **Public Link** (copies the sandbox URL; `read_clipboard`), then `curl` the URL and grep `<img`. The src tells you what each image is:
   - `LOGO-logoURL` = Logo slot 1, `LOGO1-logoURL` = slot 2, `LOGO2-logoURL` = slot 3, `LOGO3-logoURL` = slot 4. Filled in by the page at load time from the account's Logo tab.
   - `https://sandbox.govpilot.com/UUPLOADS/<AID>/pp/<file>.png` = a file someone uploaded. After an export this is often another town's logo (Troy had "Lodi logo.png" at 4×4 px in RESP). The URL needs `%20` for spaces when you fetch it.
3. To see what actually renders, open the page in Chrome and read `document.images` (src, naturalWidth, parent id MAINFORM / RESP).

**Account Logo slots**
- An empty slot makes the Logo variable print nothing, on forms and in mail merges. Check the Logo tab first.
- Logo boxes are 75×75 and stretch the image. A wide logo gets squashed, so use a square version: pad the image to a square with transparent space (PIL) before uploading.
- Upload only to the slot the user approved. Never fill extra slots to work around a form problem (I put Troy's tree in slot 2 without asking; that was wrong).

**What doesn't work (don't repeat):**
- Ribbon **Logo** button (Images group): uploads the file to `UUPLOADS/<AID>/pp/` but places nothing on the form.
- Ribbon **Image Field**: a picture box bound to a record field (PictureBox Configuration → "Select Form Field"), not a static image. Close the designer without saving to discard it.
- Right-click → Insert … **inside a container**: no menu. Insert on the main form's white area, set X/Y in the gear Size tab next to the container (Troy RESP sat around X 4425, Y 25), then drag it a few px in; the container outline turns red when it will drop inside.
- An exported logo element that **doesn't render in Designer** can't be clicked, box-selected, selected from the Form Elements list, or reached with Tab. On Troy, inserting another Logo and saving made Designer rename that hidden element to the next slot (`LOGO` → `LOGO1` → `LOGO2`), so the header pointed at empty slots. Don't keep inserting and saving: stop and tell the user "the old header logo is stuck and invisible; please delete it and add Logo at X 25, Y 25". Benny fixed it by hand.

## 3a. Designer quirks seen on real runs (add every new one here)

- **Quick Load opens the module late.** After you pick from Module Quick Load, nothing seems to happen for 15–30 s. Don't keep clicking or filtering; wait and re-screenshot, or you end up with clicks queued.
- **Closing a module**: the small X at the far right of the dark account bar (hover shows "Close"), not the window X.
- **Saving a form** opens a "Save Form As" box with the current name already filled in. Click OK without changing the name. Then "Form '<name>' saved successfully!" → Ok.
- **Saving changes the canvas zoom.** Re-screenshot after every save before clicking by coordinates.
- **Editing text in place**: double-click the text, ctrl+a, ctrl+c and `read_clipboard` first to keep the exact original (it may contain `<br>` tags and `{[PNAME]}`), then type the full replacement and click empty canvas.
- **Header logo**: right-click canvas → Insert Account Variable → (hover the arrow to open the submenu) → Logo. It drops in where you right-clicked at 75×75. Benny's placement: **X 25, Y 25**.
- **Tab in a gear Size field moves the selection** to the next element (a divider, in one run), so the next value lands on the wrong element. Use Enter or click away instead.
- **Selecting a text element to move or size it**: clicking the text puts it straight into edit mode (no gear, Item Setup says "you must select a control item first"). Instead **click exactly on its border** (preferred; hover first to see the thin box, then click its edge). Avoid selection-box drags (they move whatever is already selected). Then the gear and handles appear.
- **Designer's address template has a typo**: the inserted block contained `<brhen>` instead of `<br>` before `{[AWEBSITE]}` (and a stray `</br>` at the end). Always copy the text after inserting and fix it.
- **Zoom the canvas in before clicking a border** (zoom control at the bottom-left of the canvas; the mouse wheel also zooms). Borders are 1px; at default zoom border clicks often miss, especially on headings that sit next to a button.
- **Text boxes must not run under buttons.** A heading box (e.g. 350 wide) can extend under a button next to it ("Same as Manager"); narrow its width so it ends before the button.
- **Adding things to a container (Renew pop-up, RESP)**: drag everything out of the container onto empty canvas, draft the new elements there too, do all the styling and sizing until the whole block looks right, then drag it all back into the container. Don't try to build inside the container.
- **Before any border drag, make sure the last-selected element won't move**: a drag that starts even 1px off the border moves whatever is selected (it moved the Trained Pool Operator heading once). Zoom in so the border is easy to hit, and ctrl+z if the wrong thing moves.
- **Designer stuck on a selection** (an element stays selected, Escape and clicks don't clear it, every drag moves it): click **into the stuck (selected) element itself**, then click on the **grey canvas** (hover each spot first). That clears it. Clicking into a different element doesn't work.
- **Switching the selection to another element (Benny's sequence, always use it)**: 1) click into the currently selected element, 2) click the blank grey canvas, 3) click the element you want (its border). Do all three every time you change targets, never click straight from one element to another. Skipping step 1–2 makes Designer reselect the old element (seen 2026-11-10: clicks on the Bonding label kept selecting End Date).
- **Adding a row to a container — Benny's method (watched 2026-11-10 on the Renew pop-up)**:
  1. Clear any stuck selection (above).
  2. Drag a selection box from grey canvas over the container's contents; this selects the elements inside.
  3. Drag those contents out onto empty canvas below.
  4. Arrange there: drop the new label+field pairs (drafted earlier) into the new row under the existing row, matching its column x positions, and move the line and buttons down below them.
  5. Box-select the whole arranged block and drag it back into the container; resize the container by grabbing its border so it fits.
  **Recorded detail (Steps Recorder, 2026-11-10, Ewing Backflow Renew pop-up — follow this exactly):**
  - Draft the new fields first with Insert Data Fields (Add Label checked): drag one field name from the list onto empty canvas below the container. The list is multi-select: a row stays highlighted after a drag, so click it again to toggle it off before dragging the next field, or both get inserted.
  - Select the contents: start the selection box on the canvas just **above-left of the container's white body (below its title bar)** and drag past its bottom-right corner. The contents get selected and a gear shows.
  - Drag the selected contents out to empty canvas **to the right/below**, well clear of the container (the empty container stays behind).
  - Box-select only the line + buttons + bottom line and drag them down about one row (~65px at default zoom).
  - Drag each drafted label+field pair (they move as one) into the gap so it sits under the first row: Owner Name under column 1, Owner Phone under column 2.
  - Column alignment: box-select the column-2 pair from row 1 together with the new pair below it, then click **Align Left** (ribbon, Alignment group). Repeat per column if needed.
  - Box-select the whole arranged block and drag it back onto the container: the container **outline turns red** when the drop will land inside. Drop it at the container's top-left (the readout shows X/Y while dragging).
  - Resize the container: select it, then drag its **bottom-right handle**; a W/H readout shows (ended at W 961, H 455). Make it just fit the content.
  - Typing a new H in the gear Size tab also works, but dragging a handle without first selecting the container moves the whole container instead of resizing it.
- **Taking things out of a container**: drag a selection box over the container and everything in it, then click the container itself to deselect it (only its contents stay selected), then drag the contents out onto empty canvas.
- **Resizing a container**: you can't select it like other elements; grab its border and drag to make it bigger or smaller.
- **Renew pop-up locator**: the "Application Type = Renewal" form logic just runs **Start Record Locator** with no settings. The match fields are whatever data fields sit inside the FIND_RECORD container, so adding a field there adds it to the search.
- **Selection handles are tiny and easy to miss in a scaled screenshot.** After clicking a border, zoom on the element's corners to look for the small square handles and the gear before deciding the click failed.
- **Text alignment (Left/Center/Right, top-right of the ribbon) applies to the selected element**, not to a text box in edit mode. Check which element is selected before clicking it (it once right-aligned the {[PNAME]} title instead).
- **Ctrl+Z can undo an earlier, unrelated step** (it reverted a saved logo position instead of a text-alignment change). When the canvas gets messy, close the form designer with the dark-bar X (no save prompt) and reopen it from the last save instead.
- **While anything is selected, a drag anywhere on the canvas (even starting on grey canvas) moves the selected element** by the drag distance. Escape does not deselect. Make sure nothing is selected before a selection-box drag; if something moves, ctrl+z.
- **The {[PNAME]} title's box is wide** (about X 245–740) and overlaps a header address block at X 675, so clicks in that zone pick the title.
- **The white form body is itself a draggable element.** A selection-box drag that starts on the white form area moves the whole background instead. Start selection boxes on the grey canvas outside the 1000-wide form (e.g. to the right of x 1000) and drag inward, or click the element's border. Undo right away if it happens.
- **Header address block**: right-align its text (select it, then Text Alignment → Right) so it lines up with the right edge.
- **Enter in a gear Size field commits the value and closes the panel.** Reopen the gear before typing the next value. Never press ctrl+a unless a text box is focused: on the canvas it selects every element, and the next typed value or arrow key would hit all of them.
- **Overlapping elements steal clicks.** A freshly inserted logo overlapped the "Specify Address…" label, so clicks on the logo kept selecting the label. Move a new element clear of others first (type its X/Y), or pick it in the Form Elements panel.
- **Insert Account Variable → Address inserts the whole address block** as one text element: `{[ADDR]}<br>{[CITY]}, {[STATE]} {[ZIP]}<br>{[APHONE]}<br>{[AWEBSITE]}`. Don't add City/State/Zip/Phone/Website separately. It drops where you right-clicked; set X/Y/width so it ends inside the 1000 canvas (or it causes a horizontal scrollbar).
- **Process Variables have no street address.** Insert Process Variable offers only Customer Title, Process Owner Name, Phone, Website, Email, Customer Department, Process Name. Account Variables have Address/City/State/Zip but those are the township's. Rule (Benny): use the Account Variables for the header address block anyway.
- **Elements can vanish when you click empty canvas while they're selected** (seen with a label, and with the title + address block selected together). **Fix: press ctrl+z** (with the canvas focused). Ctrl+Z goes further back than the ribbon Undo button, which greys out after a step or two. Use ctrl+z whenever something gets messed up, then re-screenshot. Still save after each good change.

- **Grid columns (Item Setup on a grid = Grid Configuration)**: clicking a field's *name* in "Select Table Fields" toggles its checkbox (it doesn't just select it). An unnamed checked field shows as a "." column; unchecking it and clicking Apply removes the column. Cancel if you toggled one by accident.
- **Validation message text = the field's Descriptive Label** (DATABASE tab → field → pencil → Desc. Label). Check the field's "Usage For" list before renaming; change only Desc. Label, never Field Name.
- **Default status for new admin records**: Form Logic trigger on the property field (Work Site on Backflow) "Any Value", Record Status = New Record → action Modify A Field → Status = fixed value New.
- **The gear Size Y field doesn't always stick** (address block kept Y 46.5 after typing 30 + Enter). Reopen the Size tab after saving to confirm the value.
- **Mouse-wheel scroll on the canvas sometimes scrolls the whole Designer window** (top bar half hidden, coordinates shift ~10px). Scroll the outer page back (up/left) before clicking ribbon buttons; a missed click once hit Save As Responsive.
- **Right-click → Insert … works on the white form area, not on the grey canvas** (no menu there). Insert on an empty white spot, then drag the element where it belongs (e.g. into RESP).
- **Navigating the canvas**: drag the canvas scrollbars (right edge / bottom edge of the canvas) to pan. The overview box in the zoom panel didn't pan. Mouse wheel zooms.
- **Labels render 5px right of their Designer X** (text padding). Standard rows: label X 25/350/675 renders 30/355/680 over fields at 25/350/675. When you move a field, move its label by the same amount (the QA doc often names only the field).
- **Gear icon position**: it sits just right of the selected element's box; zoom on it before clicking, a few px off selects the form background instead.
- **The empty canvas can be any color** (grey on the public form, green on Ewing's admin form, other colors elsewhere). "Click the grey area" means any empty canvas spot well away from elements, whatever its color.
- **Admin tab containers are staged on the canvas to the right**, so Size-tab X values are absolute (e.g. Facility Information tab dates were 1425/1745/2065). "Move to 20/340/660" in the QA doc means relative to the container: subtract 5 from the absolute X, don't type 20.
- **Size panel can open partly off-screen** near the right edge; pan the canvas first (bottom scrollbar) so the panel's X button and fields are visible, or deselect with click-into → empty canvas instead of the X.
- **Form Logic: check existing events before adding one.** The admin form may already have a rule with the right name but the wrong element or record status (Ewing: "Address is Any for New Records" watched Applicant Address on Both New & Edit). Fix it in place: pencil → Element = Facility Address (the property address on admin forms) → Record Status = New Record → Done → Save.
- **Long Element dropdowns** in Form Trigger Event scroll very slowly and dragging the list scrollbar resets it; with the list open, press the first letter (e.g. `f`) to jump, then Enter.

## 3b. Mail merges

Items about a printed application, letter, certificate, receipt or email usually live in a **mail merge**, not the form. Check the record's PRINT MENU first: a printout can be a mail merge **or** a Telerik report. Report = skip it and add it to "Remind later". Mail merge = use the **govpilot-mail-merge-designer** skill for it (same run, after the forms).

## 4. Verify

- **Public Link** copies the sandbox URL to the clipboard (read it with `read_clipboard`). Open it in the built-in browser at the QA's viewport (e.g. 1064 wide) and measure with JavaScript: `scrollWidth` vs `clientWidth`, element x positions (form canvas starts ~42px in, so canvas X = page x − 42), computed font sizes. The Renew pop-up's text can be checked in the hidden DOM; it only opens for a real resident address.
- **"Fields marked * are required." legend (#pfa-req-legend) is injected by the platform**, 1050 wide at x 0, outside the Designer canvas. Designer can't fix it; list it for engineering.
- After saving each form, open **Public Link** (sandbox URL) in the built-in browser and check the fix where it can be seen (logo, wording, alignment, no horizontal scroll). For the RESP logo, submit a test record or say it needs one.
- Don't publish and don't Request QA unless the user says so.

## 5. Things Designer can't (easily) fix — report, don't force

- **Data view columns** (M-xx, "All view" columns): those are govpilot.com saved views, not Designer. Hand off to the best-data-views / clone-views-tiles skills or list it.
- **Upload widget font** (Times New Roman on "Select files…"): only fix it if the attachment element exposes a font in Item Setup. Otherwise list it for engineering.
- **Reports** (.trdx parameter labels): skipped by house rule (section 6).
- Anything where the doc says "or confirm the town wants this" and no house rule applies: ask.

## 6. Reminders for skipped items

Don't create a scheduled task or routine. The run happens now, in this session. Keep a "Remind later" list of skipped report items (town, module, finding and code) and put it at the end of the final report, so the user sees it when the run is done.

## 7. Report

End with a table: `#`, code, status (fixed / skipped – reminder set / needs user / not in Designer), and one line on what changed (values before → after). Name the two Renew fields chosen. List anything not verified. Optionally add a comment to the fix-list doc only if the user asks.
