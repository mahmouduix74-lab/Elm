# Screen Templates — Nusuk Masar

Part of the design-system docs (index: `docs/design-system.md`). Read on 2026-12-17 from the Figma file
**[Screen Template | Nusuk Masar (Copy)](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-2)**
(key `XwLQSAa0UutD5ialSLRyTI`), the link the user sent. Every documentation frame in it is headed
"Nusuk Masar · Design Language · Version 0.1 Beta".

**User instruction (2026-12-17):** these are the templates for the pages we design. **Every new screen
starts from one of them, and the guide in §2 is followed step by step.**

The Guides in Figma point to two files: `DESIGN.md` (general rules, approved decisions, formats, the
official Figma reference) and `screen-templates.md` (the index of templates and Example node IDs).
In this repo, this file is that index. TODO: `DESIGN.md` itself is not in the repo; the Guides cite
its rule numbers (R12, R13, R22, R30, D28, A9, DS-06), which can't be resolved until the user shares it.

---

## 1. The file

| Page | ID | Holds |
|---|---|---|
| Cover | [0:1](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=0-1) | Thumbnail "Screen Template · Nusuk Masar · Crafton · Version 1.2.39 (4.12.24)" |
| --- | [2:3](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=2-3) | Divider |
| 📘 Screen Templates | [52:2](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-2) | **The approved templates**, in four sections: List [52:988](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-988) · Details [134:17281](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-17281) · Create [134:22148](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22148) · Popup [196:27346](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27346) |
| 📐 Shared Rules | [310:2](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=310-2) | Introduction [310:4](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=310-4) and one Shared rules frame per family: List [306:16616](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16616) · Details [306:16725](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16725) · Create [306:16846](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16846) · Popup [306:16946](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16946) |
| 🧰 Doc Kit | [301:2](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=301-2) | Components, text styles (`Docs/*`) and variables (collection "Docs · Dark theme") used **only** by the documentation. "They are not part of the Nusuk Masar product Design System and must never be used in product screens." |
| Need to Approve | [134:15294](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-15294) | Candidate templates, **not approved** (§9) |

Each template frame has the same parts:
- **DL Header**: template name and a one-line summary.
- **Purpose**: one paragraph.
- **Blueprint**, with three columns:
  - **Spaces** diagram: "what gets injected".
  - **Guide**: three blocks, "Surface allocation", "Spaces: allowed and not allowed" and "Use and rules".
  - **Example**: a full screen marked "Illustrative content, not a rule".

## 2. The guide, step by step
From "Introduction · How to use the Screen Templates" ([310:4](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=310-4)). "Read this once; then read the
family rules and the Guide of the template you choose."

1. **Select a template.** Identify the family:
   - **List**: a collection of records.
   - **Details**: one record.
   - **Create**: a creation flow.
   - **Popup**: a short task over a page.

   Open the family's Shared rules and use its template selection table (§4–§7). Find the template and
   its Example node in §3, then open it on the Screen Templates page. Read the template's Spaces
   diagram and Guide before building.
2. **Read the Spaces diagram.**
   - **Fixed**: part of the shell; never changes.
   - **Required**: must be present.
   - **Optional**: may be left out.
   - **Repeatable**: can appear more than once.

   Numbers match the Guide, and heights are approximate. The layout is RTL, so the side navigation or
   the stepper sits on the right. In the diagram, solid = fixed, dashed = required, dotted = optional,
   dash-dot = repeatable.
3. **Use the Guide.**
   - *Surface allocation*: where the template sits (purpose, app level, inherited shell, fixed and
     dynamic parts, permissions, context).
   - *Spaces: allowed and not allowed*: what each numbered space may and may not hold, with its rules.
   - *Use and rules*: when to use the template and when not to, its own rules, and what you can or
     cannot change.
4. **Reuse the Example.**
   - **Copy the Example frame of the chosen template; do not rebuild it.**
   - Keep its component instances, sets, variants, properties, styles, variables and Auto Layout.
   - Inject business content **only into the numbered spaces**.
   - Validate the finished screen against the template.
5. **You can change:**
   - Titles, labels, placeholders, helper text and data.
   - The number of items in repeatable spaces.
   - Whether optional spaces are shown.
   - Which actions appear, by business requirements, permissions and record status.
6. **You must preserve:**
   - The shell and the order of spaces.
   - Component sets, variants and properties: no detaching and no look-alike substitutes.
   - Auto Layout, styles and variables.
   - Action placement and the family rules.
7. **Where rules live:**
   - `DESIGN.md`: general DS rules (in this repo: `docs/design-system.md` and `docs/decisions.md`).
   - Shared Rules page: rules shared by one family (§4–§7 here).
   - Template Guide: rules for one template, next to its Example.
   - `screen-templates.md`: the index (this file).

**App levels** used in the Guides:
- L2: a collection page opened from the side navigation.
- L3: one record opened from the Eye icon in a list; the back button returns to that list.
- Full-screen creation wizard: opened from a create action; its shell replaces the app shell.
- L4: a popup over the page that opened it.

## 3. Template index
Links open the template frame (DL Header + Blueprint); "Example" is the frame to copy. Every Example
is 1440 wide.

| Family | # | Template | Use for | Template | Example (copy this) | Example size |
|---|---|---|---|---|---|---|
| List | 01 | List without KPIs | One record type in a table; no summary statistics | [52:989](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-989) | [68:11321](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=68-11321) | 1440×900 |
| List | 02 | List with 3 KPIs | Three statistics about the whole dataset above the table | [110:11163](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=110-11163) | [110:11328](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=110-11328) | 1440×1125 |
| List | 03 | List with 4 KPIs | Four statistics above the table | [52:1428](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-1428) | [68:11645](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=68-11645) | 1440×1125 |
| List | 04 | List with more than 4 KPIs | Five or more statistics in one horizontally scrolling row | [110:13828](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=110-13828) | [110:13993](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=110-13993) | 1440×1125 |
| List | 05 | Multi-select List | Select several records and apply one action to all of them; row actions still available | [134:31043](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-31043) | [135:6328](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=135-6328) | 1440×973 |
| Details | 01 | Details with 2 Actions | Two opposite decisions on a record | [134:17282](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-17282) | [134:17446](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-17446) | 1440×1054 |
| Details | 02 | Details with 3 Actions | Two forward decisions and one backward action | [134:17684](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-17684) | [134:17848](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-17848) | 1440×946 |
| Details | 03 | Details with Counter | The record waits on a running deadline | [134:18089](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-18089) | [134:18267](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-18267) | 1440×1056 |
| Details | 04 | Details with Expired Counter | The record closed because its deadline passed | [134:18872](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-18872) | [134:19053](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-19053) | 1440×946 |
| Details | 05 | Details with Final Status | The record closed by a decision, such as a rejection | [134:18485](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-18485) | [134:18652](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-18652) | 1440×900 |
| Details | 06 | Details with Tabbed Data Tables | Related data read as tables, grouped in tabs; no decisions | [185:17933](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-17933) | [185:19321](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-19321) | 1440×1471 |
| Details | 07 | Details with Payment | Review costs and pay before a deadline | [191:20547](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=191-20547) | [191:21659](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=191-21659) | 1440×946 |
| Details | 08 | Details with Document Submission | Upload required documents before a deadline | [191:24982](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=191-24982) | [191:26229](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=191-26229) | 1440×1087 |
| Create | 01 | Form Step | A step with independent fields | [134:22149](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22149) | [134:22281](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22281) | 1440×900 |
| Create | 02 | Form Step with Dependent Options | One choice decides the fields and options that follow | [134:22397](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22397) | [134:22542](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22542) | 1440×912 |
| Create | 03 | Item Selection with Quantity | Select predefined items, set quantities and add custom items | [185:13767](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-13767) | [185:14383](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-14383) | 1440×900 |
| Create | 04 | Review and Submit | The last step: read-only summary of every step, then submit | [134:22712](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22712) | [134:22843](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-22843) | 1440×1216 |
| Popup | 01 | Confirmation | Confirm an action with no input | [196:27347](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27347) | [196:27472](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27472) (modal [196:27697](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27697), 556 wide) | 1440×898 |
| Popup | 02 | Confirmation with Text Area | Confirm with a written reason | [196:27718](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27718) | [196:27843](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-27843) (modal [196:28083](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28083), 556) | 1440×900 |
| Popup | 03 | Confirmation with Input Field | Confirm with one short value | [196:28105](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28105) | [196:28230](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28230) (modal [196:28487](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28487), 556) | 1440×900 |
| Popup | 04 | Two Fields in One Row | Two related values, such as a date and a time | [196:28509](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28509) | [196:28634](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-28634) (modal [196:29308](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29308), 556) | 1440×900 |
| Popup | 05 | Multi-Field Form | A short form of several fields | [196:29332](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29332) | [196:29457](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29457) (modal [196:29635](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29635), 602) | 1440×900 |
| Popup | 06 | Invoice and Payment | Review an invoice and pay it | [196:29675](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29675) | [196:29800](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29800) (modal [297:18709](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=297-18709), 988×748) | 1440×900 |
| Popup | 06 | Invoice and Payment (second version) | Same purpose; two-card body with the payment-deadline row | [328:44515](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=328-44515) | [328:44603](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=328-44603) (modal [328:44869](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=328-44869), 988×512) | 1440×900 |

- There are two "Popup / 06 · Invoice and Payment" frames, both visible. The second ([328:44515](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=328-44515)) is the
  later one: its Guide cites newer `DESIGN.md` items (D28, A9) and its body is two cards. TODO: confirm
  that it replaces [196:29675](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29675).
- Each Example's name cites a "source" node (e.g. "source 2:14554"). TODO: the source file is not named.

---

## 4. List family (List 01–05)
Shared rules [306:16616](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16616): "Rules shared by every List template. Template Guides add only what is
specific to each template."

**Structure (in order):**
1. **Shell**: app shell — top bar, side navigation with the current page selected, and the content area
   with the background pattern.
2. **Page header**: breadcrumbs, then the title row with **at most one create button**, at the end
   of the row.
3. **KPI row** (List 02–05 only): one card per statistic, describing the whole dataset.
4. **Table card**: toolbar (result count at the start; filter button and Export at the end) → table →
   paginator.
5. **Actions column**: the last column of the table, set by row-action configuration.
6. **Bulk action bar** (Multi-select List only): appears at the bottom of the screen after the first selection.

**Interaction rules:**
- **Rows never navigate.** Details open only from **Eye**, and record actions only from **More (…)**.
- **Row-action configuration**, chosen from the business requirements, the user's permissions and the
  record's status:
  - **A**: Eye + More (…), for a details page plus individual actions.
  - **B**: More (…) only, Secondary variant, for individual actions with no details page.
  - **C**: Eye only, for a details page with no individual actions.
  - **D**: no Actions column, for neither.
- Multi-selection and bulk actions do not restrict row actions; Multi-select List may use any of A–D.
- KPI values describe the whole dataset; table filters change only the rows and the result count.
- More than 4 KPIs: the KPI row stays one line and scrolls horizontally inside its own container,
  starting at the start (right) edge in RTL. The partly visible card at the end edge shows that more
  exist. No wrapping, arrows or pagination dots.
- The create button opens a Create template and appears only when permitted.

**Component usage:**
- **Shell**: `top_bar {version=default}` and `Nav Bar {State=Expanded | Collapsed}`, as in the examples.
- **Table**: DGA `table`, `column` and `data_item` with Arabic column headers; `paginator` at Fill width.
- **Row actions**: the template's `data_button` set and configuration.
  - Eye: primary filled, white icon.
  - More (…): secondary outline, green icon.
- **KPI cards**: `statistics_card`. The gauge tiles in the examples are local frames until a published
  variant exists.
- **Header**: `breadcrumbs`; `button` primary large for create.

**Restrictions:**
- No filters in column headers; filters live only in the toolbar.
- Toolbar, table and paginator stay in one table card. Show the paginator only when results span more
  than one page.
- Omit the Actions column only in configuration D.
- The bulk action bar appears only after a selection, offers only actions valid for every selected
  record, and destructive bulk actions confirm in a Popup.
- **Do not rebuild the KPI cards or the table; copy them from the example.**

**Spaces (same wording in every List template):**

| Space | Kind | Allowed | Not allowed / rules |
|---|---|---|---|
| Top bar | Fixed, 1 | `top_bar {version=default}`, as in the example | No page titles or page actions inside the top bar |
| Side navigation | Fixed, 1 | `Nav Bar {State=Expanded \| Collapsed}` with the current page selected | No other navigation component, no second navigation |
| Page header | Required, 1 | `breadcrumbs`, page title, at most one primary large button at the end of the title row | No filters, KPI cards or secondary page actions in the header |
| KPI row | List 02: 3 cards · 03: 4 cards · 04: 5+ cards, horizontal scroll · 05: optional row | `statistics_card` instances, one per statistic, the value shown as text | No values that follow table filters; no charts, buttons or links in the row. **The highlighted total card comes first, at the start of the row** |
| Table toolbar | Required, 1 | Result count at the start; filter button and Export at the end, inside the table card | No filters in column headers or outside the table card. Filters change only the rows and the result count |
| Data table | Required, 1 | DGA `column` instances with `data_item` cells; Actions column last, set to A, B, C or D | No hand-built columns or cells; no opening details by clicking a row |
| Pagination | Optional, 0–1 | `paginator` at Fill width, inside the table card | Not outside the table card. Shown only when results span more than one page |

**Per template:**
- **List 01 · List without KPIs**
  - Order: page header, then one table card.
  - Show the create button only when the module has a create flow; it opens a Create template.
  - The example uses configuration **B** ("Air carriers list").
  - Not for: summary statistics (List 02–04), bulk actions (List 05) or a single record (Details).
- **List 02 / 03 · List with 3 / 4 KPIs**
  - The KPI row sits between the page header and the table card.
  - Use **exactly three / four cards; they share the row width equally**.
  - The number of KPI cards may not change.
  - The example uses configuration **A** (Eye + More). Its KPI row combines `statistics_card` with local
    gauge tiles, since no published gauge variant exists yet.
- **List 04 · More than 4 KPIs**
  - One line in a horizontal scroll container (overflow: horizontal), clipped to the content width;
    the page does not scroll sideways.
  - Cards keep the example's width: no shrinking, wrapping, arrows or dots.
  - The number of cards may change (5 or more). The example has six cards.
- **List 05 · Multi-select List**
  - A `checkbox` column comes first (at the start); never select by clicking the row, and never add a
    second checkbox column.
  - The bulk action bar (Conditional, 0–1) appears with the first selection:
    - At the start: the selected count and a tertiary "clear selection" button.
    - At the end: primary and secondary **large** action buttons.
    - Never shown with nothing selected. Only actions valid for every selected record. Destructive
      bulk actions confirm in a Popup.
  - The KPI row may be shown or hidden.
  - The positions of the checkbox column and the bulk bar, and the bar's layout, may not change.
  - The example has four requests selected ("Air carrier definition requests").

**Measured in the Examples:**
- Frame 1440 (radius 8).
- `Nav Bar` 268×900 on the right. The main column is 1172 wide:
  - `top_bar` 1172×80.
  - Content: vertical, gap 24, padding 32 / 24 → 1124 wide.
- Header: `breadcrumbs`, then a 56-high title row (title text + `button` primary large).
- Table card: radius 16, padding 16.
  - Toolbar: a **local frame named `table_header`** (1092×64) holding `items_number`, a secondary
    medium button and a secondary medium icon-only button, plus a hidden "filters" row.
  - Then `table_body` (1092) and `paginator` (1092, Fill).

## 5. Details family (Details 01–08)
Shared rules [306:16725](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16725).

**Structure:** the shell (same as List), then, **in this fixed order**:
1. **Page header**: breadcrumbs, then the title row with the **back button at the start, the record
   title, and the status chip after the title**.
2. **Workflow**: `timeline` directly under the page header.
3. **Step block** (optional), directly under the timeline: notice and counter, outcome notice, payment
   deadline, or submission panel.
4. **Tabs**.
5. **Cards** of the selected tab.
6. **Action bar**: sticky at the bottom in decision templates; none in status templates.

**Rules:**
- Decisions live only in the sticky action bar. The primary action is outermost at the end; a backward
  action sits alone at the start.
- Decisions that need confirmation, a reason or a value open the matching Popup template.
- Status templates (Counter, Expired Counter, Final Status, Tabbed Data Tables, Document Submission)
  have no action bar. Counter may have one page action in the title row.
- A counter keeps the same position before and after its deadline.
- Data cards are read-only: label above value, start-aligned.
- One primary action per page.
- Actions appear only when the user is permitted and the record's status allows them.
- The tables in Details 06 and 07 are local frames in the examples; replacing them with DGA tables
  needs separate approval.

**Component usage:**
- **Header**: `breadcrumbs`, the back button used in the examples, `status_chip`.
- **Workflow**: `timeline {type=N_items}`, with N = the number of workflow steps. No second timeline
  and no hand-built stepper.
- **Tabs**: `tab` instances, one per data section; never used as page actions or filters.
- **Step block**: `infobox` (`info` for instructions, `error` for outcomes) and `timer`
  (`state=default` or `end_of_time`).
- **Action bar**: `button` large, primary and secondary.

**Spaces common to Details:**
- Page header: no filters, KPI cards or create buttons, and no page actions in the title row (except
  Details 03).
- Data cards (Repeatable, 1+): a card header with title and divider, then label-above-value pairs in a
  grid, start-aligned. No editable fields and no decision buttons inside cards.
- What can change: title, status, breadcrumbs, timeline steps, tab labels, card titles and fields,
  action labels. What may not change: the shell, the space order (header → timeline → tabs → cards),
  component sets and variants, and action placement.

**Per template:**

| Template | Step block (space 3) | Action bar | Template rules |
|---|---|---|---|
| 01 · 2 Actions | — | Required, sticky: primary large (outermost, at the end) + secondary large next to it | Two opposite decisions (e.g. approve / reject). Each decision that needs confirmation opens a Popup that names the record |
| 02 · 3 Actions | — | Required, sticky: at the end primary large (outermost) + secondary large; at the start one secondary large backward action (e.g. return) | Only one primary; no fourth action. The grouping of the three actions may not change |
| 03 · Counter | Notice + counter row, directly under the timeline: `infobox {type=info, additional_copy=yes}` at the start, `timer {state=default}` at the end | None; at most one primary large page action at the end of the title row | Never hide the counter. The row keeps its place when the counter ends (→ 04) |
| 04 · Expired Counter | `infobox {type=error}` at the start, `timer {state=end_of_time}` (zero values) at the end | None, and no page actions | Same row position as 03. Never hide the counter; never `state=default`. The status chip and the notice describe the same outcome |
| 05 · Final Status | Outcome notice: `infobox {type=error, additional_copy=yes}` | None | The status chip and the notice describe the same final status. The timeline marks the step where the record ended; later steps stay upcoming |
| 06 · Tabbed Data Tables | — | None | Space 4 holds **table cards** (Repeatable): a card header with a title naming its group, and a read-only table with Arabic headers. No row actions, filters or editable cells. Cards follow the order of the groups in the business requirements. Use the DGA table components where they support the content (the example's tables are local frames) |
| 07 · Payment | Payment deadline row: `infobox {type=info}` at the start, `timer {state=default}` at the end | Payment bar, sticky: total including tax with its label at the start of the group, primary large **Pay** | Space 5 holds priced item cards: a header with the title and the group total, and a read-only table with quantity, unit price and line total. No editable quantities or prices. **Pay opens Popup 06 · Invoice and Payment.** Currency and decimal formatting are pending |
| 08 · Document Submission | Submission row: at the start a panel with title, status, instructions, a **primary medium** upload button and an optional **tertiary small** template-download link; at the end `timer {state=default}` | None | Only one upload button. The upload flow and the uploaded-file state are not shown in this template |

**Measured in the Examples:**
- Same shell as List (content 1124, gap 24).
- Title row: `status_chip`, title text, and the back button (an icon-only `Button`, Size=Medium,
  Type=Secondary, key `84ba9fcbd01b0a5bde5494808cfdf756b4c406ed`; see §8).
- `timeline` 1124×95. The `tab` row has gap 24.
- Data card: 1124 wide, radius 16.
  - Header 88 high: title text, padding 24.
  - Container padding 24, then a grid 764 wide: rows with gap 24; each row has two 374-wide pairs with
    gap 16; label above value with gap 4.
- Action bar: a local frame "Buttons" 1172×88, padding 16 / 24, with large buttons.

## 6. Create family (Create 01–04)
Shared rules [306:16846](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16846): "Rules shared by every step of a creation wizard."

**Structure:**
- **Wizard shell**:
  - The stepper panel at the start (right), full screen height.
  - The stepper top bar: back button, form title and support button.
  - **No side navigation and no breadcrumbs.**
- **Content**: section cards, one per group of fields, **each with a title and divider**.
- **Footer**:
  - At the start: **Save as draft (حفظ كمسودة)**, tertiary.
  - At the end: **Previous (السابق)**, tertiary, and **Next (التالي)**, primary large, outermost.
  - The review step submits instead of Next.

**Rules:**
- One step per screen; the stepper shows all steps and the current step.
- Next validates the current step; errors show on the fields and the step does not advance.
- **The last step is always Review and Submit**. Each summary card's edit action returns to its step.
- Custom items are added through Popup 05 · Multi-Field Form.
- Fields sit in a **two-column grid, first column at the start**.
- **Only required fields show the required marker.**
- Save as draft appears only when drafts are supported.
- No page-level actions outside the footer.
- No dropdowns for dates or times.

**Component usage:**
- **Shell**: `stepper {language=arabic}` and `top_bar {version=stepper}`, as in the examples. Optional
  steps are labelled optional; the last step is "Review request" (مراجعة الطلب). No `Nav Bar`.
- **Fields**: `input`, `dropdown`, `radio` and option tiles (`radio_button`), `checkbox`, `Text Area`, date
  field, time field — Arabic variants.
- **Footer**: `button` primary large (Next or Submit); tertiary buttons for Previous and Save as draft.
  Footer actions never go inside a section card.

**Per template:**
- **01 · Form Step**
  - Space 1: section cards (Repeatable), one per logical group of fields, in the two-column grid:
    `input`, `dropdown`, `radio`, `checkbox`, option tiles, date field, time field.
  - Not for read-only summaries.
  - The example's option tiles show a remaining quota under each option; that is business content.
  - The footer layout and wording may not change.
- **02 · Form Step with Dependent Options**
  - Order inside the card: **deciding choice → dependent fields → dependent options**.
  - The deciding choice is **option tiles (`radio_button`) in one row, one selected**. Never a dropdown
    for a choice with only a few options.
  - Dependent fields: `dropdown` and date field in the two-column grid.
  - Dependent options: a `radio` list or option tiles in a grid with even gaps. They refresh when the
    deciding choice changes.
  - The selected tile shows an accent border.
- **03 · Item Selection with Quantity**
  - Selectable items card (Required): rows with a `checkbox`, the item name, a description and a
    quantity control (minus, value, plus). No free-text items and no prices.
  - Custom items card (Optional): a short explanation and an add button that opens Popup 05. Items are
    never added inline. Label the card optional when it is optional.
  - Predefined and custom items stay in separate cards.
- **04 · Review and Submit**
  - One read-only summary card per earlier step, in stepper order. Each card header has the title and
    an **Edit (تعديل)** button that returns to that step.
  - Inside the cards: label-above-value pairs, nested sub-cards, and read-only tables with a paginator
    for long lists (e.g. people).
  - Footer: at the end the primary large submit button (outermost, the only primary on the page) and
    tertiary Previous; at the start tertiary Save as draft.

**Measured in the Examples:**
- Frame 1440. `stepper` 368×900 at the start (right).
- Main column 1072: `top_bar {version=stepper}` 1072×80; content padding 0 / 24 → body 1024.
- Section cards: 1024 wide, radius 16, gap 24.
  - Header: title text, padding 24.
  - Container padding 24, then a **fields area 708 wide**: rows with gap 24, and **two 346-wide fields
    with gap 16** per row.
  - The deciding choice is three `radio_button` tiles (`item=yes`), about 225×122, gap 16.
- Footer: a "Buttons" frame 1024×60 with large buttons; the primary large is 60 high, see the known
  inconsistencies in the index.

## 7. Popup family (Popup 01–06)
Shared rules [306:16946](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=306-16946).

**Structure:**
- **Overlay**: the page that opened the popup stays unchanged behind an overlay rectangle (#000 at 30 %).
  The page is never changed or scrolled while the popup is open.
- **Modal**: header (title at the start, close at the end) → body → footer.
- **Footer**: actions grouped at the end, primary outermost.

**Rules:**
- The title and message name the action and the record.
- One primary action per popup; a secondary action sits next to it when present.
- Validation errors show on the fields; the popup stays open.
- **Keep each example's modal width.** The widths in use (556, 602, 988 px) are not documented widths
  and are still pending.
- No tables, tabs or steps inside a popup; use a Create template for long forms.
- Close (×) always stays in the header. The header has no subtitles, steps or extra buttons.

**Component usage:**
- **Modal**: `modal_window` with `modal_header {shadow_scroll=no}`, `modal_body` and
  `modal_footer {shadow_scroll=no}`. In the examples, `modal_window` is a local frame holding the
  header and footer instances.
- **Fields**: `Text Area`, `input`, `dropdown`, date field and time field, as in each example.
- **Buttons**: medium buttons. Invoice and Payment uses one primary large Pay button.

**Per template:**

| Template | Body | Footer | Notes |
|---|---|---|---|
| 01 · Confirmation | One line: a question that names the record (e.g. its name and number) | Primary medium (outermost) + secondary medium | For actions that cannot be undone. "The red confirm button in the example has no published destructive variant yet." Example: delete an air carrier from a list |
| 02 · Confirmation with Text Area | The question, then **one** `Text Area` with a label stating what the reason is for | Primary medium + secondary medium | For return or reject. Required text is validated on confirm |
| 03 · Confirmation with Input Field | The question, then **one** `input` with a label naming the value | Primary medium + secondary medium | Never a dropdown for a date or a time |
| 04 · Two Fields in One Row | A short instruction, then two fields side by side, the first at the start: `dropdown`, `input`, date field or time field, chosen by content | **One** primary medium | Date field = the published `input` with the **calendar-03** icon (Stroke / Rounded). Time = `time_field`, **24-hour**; it has no property to hide AM/PM, and no period shows while it is empty ("Corrected 2026-12-16"). Optional fields are labelled optional and never block the action |
| 05 · Multi-Field Form | A two-column grid (first column at the start): `input`, `Text Area`, `dropdown`, date field, time field, and a quantity control with a label | Primary medium + secondary medium | For short forms (e.g. adding a custom item from Create 03); long forms go to a Create template. The example's quantity control nests English button and input variants, but Arabic variants are required |
| 06 · Invoice and Payment ([196:29675](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=196-29675)) | At the start the invoice details (invoice and contract numbers, issue and expiry dates, last payment date); at the end the total including tax, the price breakdown and the wallet balance; then an acknowledgement `checkbox` directly above the footer | **One** primary **large** Pay | Amounts are read-only. Opened by Pay in Details 07 |
| 06 · Invoice and Payment, second version ([328:44515](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=328-44515)) | Two cards side by side. At the start a white card with label / value rows (invoice number, issue date and time, expiry date and time), then a highlighted payment-deadline row with the calendar-03 icon as its last row. At the end a surface card with the total amount including VAT (label, then the amount with the riyal symbol) and a wallet-balance chip below it | Only the primary button: one primary large Pay | Dates YYYY/MM/DD, times HH:mm. Currency presentation (the riyal symbol) and the 988 px width are pending. No acknowledgement checkbox in this version |

---

## 8. Components in the Examples
Copying an Example brings these instances with it.

**Same set keys as the current Nusuk Masar library** (see the component files):
- Shell: `top_bar`, `Nav Bar`, `stepper`.
- Header: `breadcrumbs`, `button`, `status_chip`.
- Details: `timeline`, `tab`, `timer`, `infobox`, `item_input`.
- Table: `items_number`, `data_item`.
- Fields: `input`, `radio_button`, `radio`, `checkbox`, `dropdown` (the Create fields), `Text Area`, `time_field`.
- Modal: `modal_header`, `modal_footer`.

**Different keys from the current library sets** (they still import, so they are published somewhere;
TODO: which library file):

| Set in the Examples | Key in the Examples | Current Nusuk Masar set |
|---|---|---|
| `column` (118 variants) | `e3e56b480f0831199af7b35f4db46e0b586c57ec` | `81d17f3f…` (41 variants) |
| `paginator` | `dcf018995ee3ce0905fed37ac9dd08c3d643a25a` | `816112ba…` |
| `data_button` | `0cbf3300e8a0a08c4fd5327a6e88fa8d9e7a4a1a` | `889cf711…` |
| `scrollbar` | `08d177f0e3c20df2c1f4017d8d9ed7100f22540a` | `5ae01d18…` |
| `dropdown` (List examples) | `87552d4ac3a80a575d4407fd0bb3142bf444825d` | `97f9a18b…` |
| `dropdown_field` (List examples) | `bfbeafea027117413706d789ed3d12bb86251716` | `c596d6eb…` |
| `pagination` / `item_pagination` (inside the paginator) | `6c308a0b…` / `26c0a710…` (item_pagination's import not checked) | `cf364874…` / `bd849b36…` |

- These `data_button` and `scrollbar` keys are the ones our Draft file uses (see the known inconsistencies
  in the index): the Draft screens took them from these templates.
- **The Examples' `column` set** has these props:
  - `01_data` … `10_data`
  - `↪ label#2721:0`
  - `↪ column abel#7321:0` (sic)
  - `Sorting#7321:119`
  - `language`

  It has **no Filter property**, which matches the "no filters in column headers" rule.
- Its `column` values are: appointment_date · appointment_time · assignee · B2B_quota · B2C_quota · checkbox ·
  city · commercial_registration_number · contract_date · contract_no. · courtesy_quota · department_ID ·
  group_ID · hajj_license_exp._date · hajj_license_number · house_type · {label}_name · linked_groups ·
  linked_permissions · linked_roles · linked_users · local_quota · operator_type · parent · permit_number ·
  rating · registered · registration_date · representative's_no. · request_date · request_no. · RFQ_number ·
  role_ID · serving_in · specialization · status · submitted_quotations · type_of_pilgrims_to_be_served ·
  user_ID · work_field · price_incl_vat · contract_start_date · contract_end_date · sub-status ·
  price_excl_vat · total_pilgrims · ID_number · date_of_birth · gender · eligibility · name ·
  select_relationship_with_mahram · relationship_with_mahram · select_relationship · relationship ·
  application_no. · apply_for_exception · name_(dropdown_list) · quantity.
- **Not found in the libraries we know:**
  - The Details back button `Button` (`84ba9fcbd01b0a5bde5494808cfdf756b4c406ed`; axes Language, Size,
    Type, State, Single icon).
  - The List toolbar's `Button` (`3edb14690880495132fb367cab49b58bcadc9674`). It no longer imports.
- **Icons with different keys from `icons.md`:**
  - `icon/more` `0f820ff8…`
  - `icon/eye_show` `77da199f…`
  - `icon/chevron_left` `d2f134ff…`
  - `icon/chevron_right` `b9f42a81…`
  - `icon/saudi-riyal` `4ca2a469177b8dd116831248bf0d149e2a4f0fc4`
  - `calendar-03` `b89171cacfa17b6ee396d9ea395c89de9538c934`, Icons-library style Stroke / Rounded.
- **Local frames, not components** (copy them, don't rebuild them):
  - The KPI cards (`bigTile` gauge tiles and a `statistics_card` frame).
  - The List table toolbar frame `table_header`.
  - Details data cards and the Create section cards.
  - The sticky action bars "Buttons".
  - The tables in Details 06 / 07.
  - `modal_window` / `modal_summary_payment`.

## 9. Not approved yet, missing, and doc-only
- **Need to Approve** page [134:15294](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-15294). **Do not use these until the user approves them:**
  - Dashboard 1 [134:19272](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-19272): `dashboard-operations`, L2. A read-only overview of a module across many
    entities: KPI cards, analysis cards, exceptions and a ranking table.
  - Dashboard 2 [134:20314](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-20314): `dashboard-result`, L3. A read-only result of one entity broken into
    parts, with export.
  - Configuration [134:21889](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=134-21889): `configuration`, L3. Grouped settings of one module, shown read-only in
    cards, each with its own edit action.
  - "List / 03 · Multi-select in List" [138:16072](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=138-16072): `list-multi-select`, L2. An earlier version of List 05.
- **"Need to Add"** notes on the Screen Templates page:
  - Next to List: "Empty State Table · Add filter icon to column · nested table" [185:7703](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-7703).
  - Next to Create: "Form" [185:7704](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=185-7704).
  - So there is no template yet for an empty table state, for filter icons in column headers, for
    nested tables, or for a plain (non-wizard) form.
- **Doc Kit** [301:2](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=301-2): `Docs/Marker`, `Docs/Space block` (Kind = Fixed · Required · Optional ·
  Repeatable), `Docs/Space rule`, `Docs/Field row`, and the "Docs · Dark theme" variables. Documentation
  only; **never in product screens**.

## 10. Formats stated in the Guides
- Dates `YYYY/MM/DD`; times `HH:mm`, 24-hour (`DESIGN.md` R12, R13, R22).
- Date fields: `input` with the calendar-03 icon. Time fields: `time_field`. **Never a dropdown for a
  date or a time.**
- Amounts: currency (the riyal symbol) and decimal formatting are pending (`DESIGN.md` D28).
- Numbers follow `DESIGN.md` R30. TODO: R30's content.
