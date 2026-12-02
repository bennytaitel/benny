---
name: govpilot-mail-merge-designer
description: Build, redesign or fix GovPilot mail merge templates (workflow emails, receipts, letters, certificates, printed applications) in the GovPilot Designer mail merge editor via computer use. Covers merge-field rules that make fields silently vanish, editor quirks, the GovPilot email design standard (720px tables, navy header, one orange accent, Arial), the legitimacy checklist, logo swaps, cloning/renaming, and verifying with a test email and the Print Menu. Use when the user says "fix the mail merge", "redesign the transactions email", "the email is missing fields", "make the receipt look good", "swap the logo in the letters", or when a QA fix list has items about a printout or email. Form layout fixes go to the govpilot-form-designer skill.
---

# GovPilot Mail Merge Designer

Mail merges are the Word-style templates behind workflow emails and Print Menu documents. This skill fixes or redesigns them in **Sandbox** Designer. The user supervises: show the plan, work template by template, send a test after each one.

Source: Benny's doc "GovPilot Mail Merge Email Templates: Quirks and Design Standards" (https://claude.ai/artifact/HvUtXfxW7vth8qYHU1Kmz3), learned redesigning Ewing's Annual Pool Inspections All Transactions email, 2026-11-12, plus logo/clone notes from export runs.

## 0. Setup

- Same Designer setup as govpilot-form-designer section 1 (computer-use tools, `request_access` for GovPilot Designer with clipboard read/write, never `open_application` while Designer is open, never type credentials, chime before stopping).
- Open the module → **MAIL MERGE** tab. Left list of templates; buttons **New, Edit, Clone, Delete, Publish** (never Delete or Publish unless asked). Select a template → **Edit** opens the editor (Home / Insert / Page Layout / Table / Mail Merge tabs, Save top left).
- Check first whether a printout is a mail merge or a Telerik report (Print Menu shows both). Reports aren't edited here: add them to "Remind later".

## 1. Merge-field rules (break one and fields silently go blank or missing)

1. **Empty row at the bottom of every main-table table.** In any table holding main-table (parent record) fields, add one extra empty row under the last row of fields (Table > Insert Below). Without it the last row of fields is dropped. Make it nearly invisible: font size 2, top and bottom cell padding 0, no background color. An empty line inside the cell is not enough. (Seen 2026-11-12: the Application Type / Applicant Email row and the Balance Remaining row vanished in the test email.)
2. **Blank line under every main-table table**: an empty paragraph directly below the table, outside it.
3. **No extra line under the subtable (transaction) grid.** Nothing directly under the grid of subrecord fields; a "Summary" label placed right under it didn't render, so treat that line as unreliable.
4. **Never put two tables back to back.** Deleting the only paragraph between two tables merges them into one; a main-table table merged into the grid would repeat per transaction.
5. **More main-table fields than subtable fields.** With fewer parent fields than grid fields the merge can pull from the subtable instead (seen in sandbox). Pool template: 7 main vs 6 grid.
6. **Insert fields only through the Mail Merge tab** (Insert Merge Field, Insert Account Variables, Insert Process Variables). Typing `{MERGEFIELD cf[xxxx]}` by hand doesn't create a working field. Cut/paste of an existing field inside the editor keeps it working.
7. **Pick the right fields table first**: the "Mail Merge fields table" dropdown on the Mail Merge tab decides which table's fields Insert Merge Field lists (main table, e.g. Annual Pool Inspections, or the subtable).
8. **Headers and footers don't reach the email.** Put everything in the body.
9. **First line is plain text with a space.** Every document starts with a regular paragraph (not a table) holding one space; the header table goes on the next line. To fix one that starts with a table: Table > Select > Select Table, Ctrl+X, click the first line, Space, Enter, Ctrl+V.
10. **Gmail vs PDF table widths.** With fixed column widths, Gmail adds each cell's left/right padding on top (a 720px grid with 8px side padding on 6 columns came out 816px in Gmail, 720px in the PDF). In any table with fixed column widths set left and right cell padding to 0 (cell level and table default) and space things with alignment instead. A table with only a table width and no column widths renders the same in both. Clearing column widths entirely makes Designer split columns evenly.
11. **Body text goes in tables too.** Loose paragraphs render at a different width and left edge in Gmail. Put greeting/closing text in a borderless 1x1 table, 720px wide, side padding 0, with the tiny empty last row. Short labels between tables ("Payment details") can stay plain lines.
12. **No "township", "city" or "county" in wording.** There's no variable for municipality type: write "our office", "we", "the official website"; use gv[CNAME] when the name is needed.

## 2. Editor quirks

| Quirk | What happens | Workaround |
|---|---|---|
| Opening Designer again | Launching Designer IV while a template is open starts a second copy at the login screen on top | Minimize it (Alt+Space, Minimize); don't close it |
| Typing text | Keystrokes sometimes land at the previous cursor position | Paste text (write_clipboard + ctrl+v) instead of typing |
| Home key | Doesn't move to line start | Click right before the text, then Shift+Home or Shift+click |
| Font color in right-hand table cells | Palette color sometimes doesn't apply | Double-click the word, Shift+click to the end, press the main font-color button (reuses last color) |
| Insert Merge Field list | Keeps its scroll position, so a click can insert the wrong field (cf[91bf5], likely Days To Complete, got inserted by mistake once) | Scroll the list to the top before every pick; check the code that lands |
| Formatting marks | The ¶ that shows blank lines is the first button on the Paragraph group's **bottom** row; the two ¶ at the end of the top row are text direction | Home > Paragraph > ¶ (bottom row) |
| Column widths | Dragging a border in a borderless table does nothing | Table > Properties > Column > Preferred width |
| Table colors | Cell background (Table Properties > Cell) and paragraph shading (Home) are separate; old shading stays | Set cell color in Table Properties, then Home > Shading = No color |
| Color picker | Theme/standard swatches only, no hex | Closest swatch (section 3) |
| Field Names view | "Show All Fields Names" may not show friendly names | Rely on field codes; note them when inserting |
| Fonts | Typing in the font box can apply to a whole header; ctrl+A in a header once wiped it | Font dropdown **arrow** + slow press; ctrl+Z ×2 restores |
| Template dropdowns elsewhere | Workflow Email Template / button Template lists are long | Slow press to open, then End / Up N / Enter |

Coordinates shift between sessions and layouts; re-read them from a screenshot.

## 3. Email design standard

Every block is its own table at one fixed width: GovPilot navy at the top, one orange accent, light gray boxes, thin gray row lines. Nothing right-aligned outside a table.

| Role | Brand color | Designer swatch |
|---|---|---|
| Header band, headings | Navy #0F1B2D | Theme Dark Blue, darker 50% (#0F243E) |
| Single accent bar | Action Orange #D63600 | Theme Orange, darker 25% (#E36C09) |
| Boxes, grid header row | Paper #FAFAF7 | White, darker 5% (#F2F2F2) |
| Row lines | Light gray | White, darker 15% (#D9D9D9), 1px |
| Labels, footer text | Gray | Black, lighter 50% (#7F7F7F) |

**Font:** Arial everywhere (Figtree isn't in Designer). Body 10pt, headline 14pt, town name 16–18pt, footer 9pt.

**Layout, top to bottom:**
1. A space on the first line (plain paragraph), then the header table.
2. Header band: two navy cells. Left 100px, vertically centered: logo from Insert Account Variables > Logo. Right 620px, vertically centered: gv[CNAME] in white, gv[PNAME] in light blue-gray, no border. A thin orange row underneath is the only orange.
3. Info box: light gray, no borders, small gray labels above bold values (e.g. Reference #, Application Date, Application Type, Applicant Email).
4. Headline (e.g. "Payment received"), greeting, one-line thank-you (in a 1x1 table, rule 11).
5. Label ("Payment details"), then the grid: light gray header row with gray text, no outside box, no vertical lines, thin gray line between rows, Amount right-aligned.
6. Totals as a 2-column table (label left, amount right), right column the same width as the grid's Amount column; Balance Remaining row light gray and bold.
7. One sentence on paying any remaining balance, ending with gv[AWEBSITE].
8. "Thank you," then a footer table with only a thin gray top border: town name, address, phone, small gray security note.

**Width and printing:** Page Layout > Margins > Narrow (0.5 in); every table 720px (Table Properties > Table > Preferred width) so edges line up. Grid = six 120px columns; totals = 600 + 120 so amounts sit under Amount. Small padding (6px top/bottom); side padding 0 on fixed-width tables (rule 10).

## 4. Content and legitimacy checklist (every email)

- **Sender name** shows the town (gv[CNAME] or "Township of X"), not "Do Not Reply"; the address can stay noreply@govpilot.com.
- **Subject** says what happened and includes the reference number, e.g. "Payment received – Annual Pool Inspection {Reference #}". Drop prefixes like "SB:".
- **No blank columns**: leave out a column that's always empty.
- **Contact details from account variables**: gv[ADDR], gv[CITY], gv[STATE], gv[ZIP], gv[APHONE], gv[AWEBSITE], so one template works for every customer. Confirm the account has them filled.
- **Security note** in the footer: replies aren't monitored, call the office to confirm, we never ask for card or bank details by email.
- **No payment links**: name the official website as text.
- **Plain wording**: no "transaction(s)", no space before colons, sentence-style labels.
- Gmail auto-links addresses, phones and websites; can't be turned off from the template.

Sender name and subject live on the workflow's Send Email action, not the template: change them there (WORK FLOWS → Edit → action pencil).

## 5. Other common fixes

- **Logo swap** (old town's seal after an export): click the old logo → Delete → Insert Account Variables > Logo (preferred, so it follows the account), or Insert > Picture with a file the user supplies → shrink with the bottom-right handle → Escape. Certificate-style templates may keep a seal in the page **header**: double-click the header to edit it.
  - **Placeholder seals to always replace**: the red/black bird seal and the "YOUR TOWN USA / Established" seal come along with exports (seen in the Green and Ewing Open Records Invoices and the Troy Occupancy Permit License). They're pasted pictures, not variables.
  - **Which variable**: Logo = Logo tab slot 1 (town logo), Logo 1 = slot 2, Logo 2 = slot 3. A department module uses the department logo the town uploaded, e.g. Lower Fire Safety Permit uses **Logo 1** (fire cross in slot 2), matching the logo on its public form.
  - **Check the slot first**: an empty slot prints nothing. If the town has no logo, ask the user which file to use and which slot. Wide logos get squashed in square boxes, so pad them to a square first.
  - **Checking without opening each template**: select it and look at the **preview** on the right. Logo variables do **not** appear in the "fields used in Template" list, so the preview is the only quick check. Some previews stay blank and Edit won't open (Lower Fire Safety Copy of the Application and Payment Requested, 2026-12-01): list those for the user to check.
  - Same layout across a module's emails (seal top-left in the same spot) means one repeatable pass per template: Edit → click seal → Delete → Mail Merge tab → Insert Account Variables → Logo / Logo 1 → Save → OK → Ok → close. Zoom to check each one before saving.
- **Old town name / address / phone typed in** (common after exports): replace with account variables and list every hit. A broken literal like `{MERGEFIELD gv[PPHONE]}` printed as text: delete it and re-insert the field.
- **Renaming:** mail merges can't be renamed. **Clone** (Clone As dialog, ctrl+A, new name, OK, wait ~8 s; clones append to the bottom), then repoint every workflow email action, Merge & Attach attachment and admin-form mail merge button (Item Setup → Template) at the clone. Leave deleting the old one to the user. A clone keeps page layout/orientation.
- **Save:** Save (top left) → "Save Template" OK → Ok.

## 6. Verify

- **Emails:** trigger the workflow in the sandbox (e.g. add a transaction to a test record) and check the received email in **Gmail** and the **PDF**: every field filled (especially the last row of each main-table table), widths match (no 816px drift), logo shows, no raw `{MERGEFIELD …}` / `gv[PNAME]` (raw = process variables blank or unpublished: report it, don't hard-code).
- **Print documents:** record → **PRINT MENU** → the template renders as a PDF in-page.
- Don't publish or Request QA unless the user asks.

## 7. Reference: Ewing Annual Pool Inspections All Transactions

cf = module field, gv = account or process variable.

| Code | What | Table |
|---|---|---|
| cf[a0594] | Reference # | Main |
| cf[d1ab4] | Application Date | Main |
| cf[c3ad7] | Application Type | Main |
| cf[6c3ab] | Applicant Email Address | Main |
| cf[ec4d9] | Applicant name (greeting) | Main |
| cf[38f8a] | Total Due | Main |
| cf[48fde] | Balance Remaining | Main |
| cf[15af1] | Transaction Date | Subtable (Transactions) |
| cf[71f4f] | Type | Subtable |
| cf[4b12e] | Method | Subtable |
| cf[51381] | Receipt # | Subtable |
| cf[17b42] | Check # | Subtable |
| cf[021fc] | Amount | Subtable |
| gv[CNAME] | Customer (town) name | Account variable |
| gv[PNAME] | Module name | Process variable |
| gv[ADDR], gv[CITY], gv[STATE], gv[ZIP] | Customer address | Account variables |
| gv[APHONE] | Customer phone | Account variable |
| gv[AWEBSITE] | Customer website | Account variable |

Insert Account Variables offers: Customer Name, Address, City, State, Zip Code, Phone, Website, Email, Logo, Logo 1, Logo 2. Field codes differ per module; re-read them when inserting.

## 8. Report

Table per template: name, what changed, test result (Gmail / PDF / Print Menu), anything not verified. Add every new quirk to section 2 and every new silent-field rule to section 1.
