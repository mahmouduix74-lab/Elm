# Design system — Nusuk Masar (ELM - HUIC)

Single source for design-system info: library files, tokens, components and their variants, usage
rules, and the Figma files/pages we work in. Owned by the **Design System session** (see `CLAUDE.md`).
Merged from the old `DESIGN_SYSTEM.md` (designer guide, Arabic), the component-key reference in its
first version, and the screen rules recorded in `CLAUDE.md`.

**Core rule:** use **Nusuk Masar** components first; take from **Platforms Code** only what Nusuk
Masar lacks. Never create a new component or style of our own, and never draw a look-alike.

---

## 1. Library files (team: ELM - HUIC → Unified Design system → Design System)

| File | Key | Role |
|---|---|---|
| [Nusuk Masar - Design system DGA](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA) | `Vxmkyi3K26sQFnUeqMYhGe` | **Primary system** for the product (RTL): components, styles, tokens |
| [Foundations - Platforms Code](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-) | `earejT4suUk9B2rNtaLUcw` | National DGA foundations: Light/Dark themes, Desktop/Tablet/Mobile spacing |
| [Components Library - Platforms Code](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-) | `cZXDsF3BRrphNjZITO2Xv8` | ~50 extra components (Accordion, Carousel, Chart, Skeleton, UI Shell, …), **fallback only** |
| [Icons](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons) | `STj7RkIfx1VZYgh5Uw0yyr` | Icon library, searchable by keyword (search, calendar, edit, delete, …) |
| [Screen Template](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template) | `QMNkPGMP7rBgkvSDNT7oOZ` | Ready screen templates: List, Details, Form/Create, Pop-ups |

All are published and reachable through `search_design_system`.

### Enabling the libraries (designer steps)
1. You need access to the ELM - HUIC team; ask to be added if the links don't open.
2. In the working file: **Assets → Libraries (book icon)** and enable Nusuk Masar - Design system DGA,
   Icons, and Components Library - Platforms Code (fallback).
3. Drag components and styles from Assets.
4. When **"Updates available"** shows, update so you work on the latest version.

---

## 2. Working Figma files, pages and node IDs

### Nusuk Imtithal
| File | Key | Notes |
|---|---|---|
| [Nusuk Imtithal](https://www.figma.com/design/NJw8V5TihDnfwGfNaxiNmF/Nusuk-Imtithal) (main) | `NJw8V5TihDnfwGfNaxiNmF` | Team's shared file: only add or change what the user asks for |
| [Nusuk Imtithal (Draft)](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-) | `oTNieiL2D1LkLhAKnQl2Zg` | Duplicate of main (same node IDs for the original screens). New stories are built here first; the user moves approved work to main. Created from the old account, so open it by link |

- **Pages (both files):** Cover · 📂 Admin (Geographic Configurations, Packages, Campaigns, Shifts,
  Teams, Evaluation Types, Human Resources) · 📂 Ministry (Service Providers) · Draft. Page names are
  indented with 5 spaces + emoji + English name; the main file also adds the Arabic name.
- **Reference screens:** Human Resources details `4036:884` (the details-screen pattern, see §6).

#### Draft file — Assignments page `4076:24`
| Section | ID | Frames |
|---|---|---|
| إدارة الإسنادات — UC020 | `4083:7409` | `4076:25` assigned list (user's bulk bar `4116:47203`) · `4080:4798` unassigned list · `4099:5459` cancel-assignment confirm · `4099:5796` assignment cancelled |
| إضافة إسناد جديد — 200658 | `4083:7656` (title card `4083:7766`) | `4133:11996` unassigned tab + add button · `4082:5624` by filters, empty · `4133:9851` by filters, Area selected (bulk) · `4082:5940` by evaluation type Hajj, locations list open (dropdown_list `4082:6161`) · `4081:5438` Hajj complete · `4082:6245` Umrah · `4082:6562` required-field errors · `4083:6341` success |
| bulk action | `4116:43309` | Added by the user |
| عرض تفاصيل الموقع — 200681 | `4149:10009` (inner `4149:10010`) | `4149:10402` assigned list → details · `4149:11746` camp (assigned) · `4149:11635` unassigned list → details · `4149:11997` housing (unassigned) · `4149:12248` airport (unassigned) |

Table structure nodes on the assigned list: `sections` `4076:43` (and `4149:10427` in the 200681
copy) — keep its relativeTransform the identity (see §8).

### Umrah Individuals
- [Umrah Individuals](https://www.figma.com/design/NqiN77UdmU29qbrcIADqHl/Umrah-Individuals--?node-id=5756-118027) — key `NqiN77UdmU29qbrcIADqHl`, edit access confirmed.
- Page `مفوض الوزارة - تحسينات` (node `5756:118027`): groups **الباقة الشاملة** and **الباقة المخصصة**
  (section `6131:18571`). Each flow is its own section with a ticket number (e.g. 172376, 172388) and
  holds 4–5 Desktop screens: list → details → confirmation modal → result.
- Team's shared file: put new designs in a new section or page; touch existing screens only when asked.

### Story section layout (all files)
Outer section `#323232` (radius 62) → green title card on the left → inner section `#1e1e1e` with
Desktop 1440 screens at y 563, 160 px apart, connected with connectors. Section name:
`<story title> — <ticket>`.

---

## 3. Tokens

> Never type Hex values or raw numbers. Pick from Color / Text / Effect styles and the library
> variables; the tables below are for reference.

### Colors
| Group | Values |
|---|---|
| Green (primary) | SA25 `#f7fdf9` · SA50 `#f3fcf6` · SA100 `#dff6e7` · SA200 `#b8eacb` · SA300 `#88d8ad` · SA400 `#54c08a` · SA500 `#25935f` · **SA600 `#1b8354` (Primary)** · SA700 `#166a45` · SA800 `#14573a` · SA900 `#104631` · SA950 `#092a1e` |
| Neutral | white `#ffffff` · surface/neutral10 `#fafafa` · 20 `#f0f0f1` · 30 `#dadbdc` · 40 `#bfc2c4` · 60 `#7e8387` · 80 `#484d51` · 100 `#23282d` · 200 `#15181b` |
| Mint (success) | 20 `#ecf8f5` · 30 `#ceece5` · 40 `#afe0d4` · 60 `#8ed4c2` · 80 `#5dc1a8` · 100 `#3cb496` · 200 `#2a7e69` · 250 `#256e5c` |
| Ruby (error) | 20 `#fceded` · 30 `#f8d9d9` · 40 `#f1b7b7` · 60 `#ec9999` · 80 `#e46d6d` · 100 `#c41a1a` · 200 `#9b3737` · 250 `#873030` |
| Straw (warning) | 20 `#fef8f0` · 30 `#fcf2e2` · 40 `#f9e4c0` · 60 `#f6d9a6` · 80 `#f3c880` · 100 `#f0bd66` · 200 `#a88447` · 250 `#92733e` |
| Info | 25 `#f5faff` · 50 `#eff8ff` · 100 `#d1e9ff` · 200 `#b2ddff` · 300 `#84caff` · 400 `#53b1fd` · 500 `#2e90fa` · 600 `#1570ef` · 700 `#175cd3` · 800 `#1849a9` · 900 `#194185` · 950 `#102a56` |

Gradients: SA600→SA500 (90°) · SA700→SA600 (45°) · SA950→SA600 (45°) · SA800→SA600 (90°) ·
SA800→SA700 (26.5°) · SA900→SA600 (45°).

**Semantic tokens (use these instead of raw colors):**
- Text: `text_Primary` = neutral200, `text_Invert` = white. Surface: `surface_Primary` = surface.
- Button: Default SA600 · Hover SA700 · Focus SA600 · Press SA900.
- Border: Default neutral40 · Hover SA400 · Focus SA700 · Press SA600 · Disabled neutral20 · Error ruby100.

**Color usage:** Green SA600 → primary button, selected items, links · Mint → success and "فعال" ·
Ruby → errors and delete · Straw → warnings, "غير فعال" or pending · Info → information.

### Typography — IBM Plex Sans Arabic
- Headings use **Medium**, body uses **Regular**. Every text is bound to a library text style or
  comes from its component. **Never use Zarid, Gotham or any other font.**
- Fonts in the libraries: `IBM Plex Sans Arabic` / `Regular` (body) and `IBM Plex Sans Arabic Medium` /
  `Regular` (headings).

| Type | Desktop size / line-height |
|---|---|
| Hero | XL 44/120% · L 38/120% |
| Headline | XL 32/56 · L 24/40 · M 22/36 · S 20/28 · XS 16/24 |
| Body | XL 20/30 · L 18/27 · M 16/24 · S 15/22 · XS+ 13/20 · XS 12/20 · XXS 11/20 |
| Body Bold (Medium) | L 18/24 · M 16/24 · S 15/22 · XS+ 13/20 · XS 12/20 · XXS 11/16 |

Tablet and Mobile have their own styles (`RWD/Tablet/...`, `RWD/Mobile/...`), e.g. Mobile Hero XL 36 ·
Headline L 22/36 · Body M 15/22.

| Text style | Key |
|---|---|
| Body/S | `0be595dae6928d8f31551fd2d3bc59c0a1340e7c` |
| Body/M | `ed97eab38bcfed53d5d22a0db3d77075d5a3e643` |
| Headline/M | `89b16204880d9266852b271a146b74e601b6e469` |

### Spacing (4-based)
- Tokens: None 0 · Half 4 · XS 8 · S 12 · M 16 · L 20 · XL 24 · 2XL 32 · 3XL 40.
- Primitives: half 4 · 1=8 · 2=12 · 3=16 · 4=20 · 5=24 · 6=28 · 7=32 · 8=36 · 9=40 · 10=44 · 11=48 · 12=56 · 13=64 · 14=80.

### Radius
XS 4 · S 8 · **M 12 (most used)** · L 16 · XL 24 · 2XL 32 · Max 200 (pills).

### Shadows (effect styles)
- `shadow_top` `0 8 24 rgba(35,40,45,.04)` · `shadow_bottom` `0 -8 24 rgba(35,40,45,.04)`
- `shadow_tile_default` `0 4 24 rgba(35,40,45,.04)` · `shadow_tile_selected` `0 4 24 rgba(180,145,100,.08)`
- `shadow_info` / `success` / `wraning` / `error`: `0 2 12` at 16% of Info / mint100 / straw100 / ruby100.

### Known inconsistencies in the source file
- `RWD/Mobile/Body/Bold/L` uses **29LT Zarid Sans** instead of IBM Plex Sans Arabic (likely a mistake; don't use it).
- `neutral10` and `surface` share the same value (`#fafafa`).
- Effect style is misspelled `shadow_wraning`.
- Some components ship text in **Gotham** (table_header item count, infobox title, the "/" in
  `appointment_date`); see §8.

---

## 4. Components

### Inventory (Nusuk Masar)
- **Atoms:** icons, radio, checkbox, tabs, chip (status), switch, tooltip, scrollbar, breadcrumbs, avatar, tag, content_switcher
- **Molecules:** button, input, text area, dropdown, IBAN, stepper, date picker, time selection, infobox, snackbar, timer, pagination, timeline, cards, rating
- **Organisms:** top_bar, nav_bar, header, context_menu, attachment, modal, sidebar, table

### Keys, properties and variants
| Component | Key | Properties / variants |
|---|---|---|
| Table column (set) | `81d17f3f22cc9a3484ee6bd40c67c1429304b745` | `language=arabic`, `column=` variant (see below); header `↪ label#2721:0`; row visibility booleans `NN_data#245:…`; cell `name#227:50`; `grey` (zebra) |
| table_header | `5bc77c6e253fced2c2a75183044619781acebdcf` | "تصدير" export + columns menu + item count (nested `items_number`) on the right |
| paginator | TODO: key not recorded | Under every table: page numbers, "اذهب الى الصفحة", "10 / صفحة" + "عرض" |
| status_chip (set) | `ff43143aab21ad2c445f4602e23828b78ac9bfb2` | `language=arabic`, `status=active \| inactive \| in_Progress \| awaiting_Approval …` |
| statistics_card | TODO: key not recorded | `title#206:3`, `number#206:2` |
| rating_card | `a9d676d26c9bd32e8f1b85632920b5c194906624` | `title#206:4`, `number#206:5`; gauge arc on `Ellipse 8`: start `π+asin(15/87)`, full sweep `π−2·asin(15/87)` × ratio |
| snackbar (set) | `0808e2498d6121158a610f21a3381cb63b016a21` | `platform=desktop`, `language=arabic`, `type=success \| error …`; label `label#791:180`; placed absolute at x 22, y 86 on list screens |
| dropdown_field (set) | `c596d6eb2fdf9a4a5b20dddd1b6ebd6157661bc9` | `label#134:475`, `text#134:485`, `mandatory#34003:0`, `optional#137:583`, `item#134:483`, `label_icon#134:481`, `helper_text#871:15`, `hint#871:26`, `↪ helper_text#871:37`; `state` default / disabled / hover / focus / error / active; `filled` yes / no |
| dropdown_item (set) | `44748c5cd0ff494c7156ebd97dfb7bfec7c0c7cb` | `label#134:462`, `checkbox#1043:37`, `selected` |
| input | `75cbda2e60e1606d6540c8d524dbc980faf4c101` | `↪ label#97:0`, `text#97:333`, `label#1232:0`, `placeholder_text#137:540`, `mandatory#33916:0`, `helper_text#97:296`, `hint#97:148`, `↪ helper_text#97:259`; `state` default / error / disabled; `filled` |
| content_switcher | `c3ac92ce77e32e4db59b0401f31d693083f02bf5` | Single segment per instance; edit the segment text directly |
| infobox | `f6df6b5087a2505798845b85a4b3d29457f41e6e` | `button#791:49`, `dismiss#1200:19`, copy booleans; bullet texts live in frames `bullet_*` |
| button | `f0dc37d77a9428ffe0036a4f17d676f091d0afce` | `label_ar#6299:0`, `first_icon#511:78`, `second_icon#511:91`; `size` large / medium / small (rwd); `type` primary / secondary / tertiary; `state` default / disabled |
| stepper | `64e10e276a0db67a4c0e86c235d3500143755fbb` | Green panel on the right with the steps |
| checkbox_button | `7dafe685228041a761e136c113ff4c35287430d7` | |
| checkbox (inside the `checkbox` column) | — | Variants `type`, `state`, `seleced` (sic) yes / no |
| Text Area | `73100570d40df7b73712cf5fb3efdbe5d765bab8` | |
| breadcrumbs | TODO: key not recorded | Items `breadcrumb_first` / `breadcrumb_second`, `label#893:113` |
| Tabs item | TODO: key not recorded | `label#864:6`, `selected` yes / no |
| modal_header | TODO: key not recorded | `title#745:42` |
| bulk-action bar | TODO: key not recorded | Selected count ("تم تحديد 2") + "إلغاء التحديد" + action button(s); see `4116:47203` |
| Accordion (Platforms Code) | `91f48eda23bedd07bf6a2f529a02913e0585bd7b` | Fallback only |

### Table `column` variants — pick by data type
| Data | Variant |
|---|---|
| Plain text | `{label}_name` (only for plain text) |
| Date (Gregorian + Hijri on two lines) | `appointment_date` / `request_date` |
| Time | `appointment_time` |
| Status | `status` (status_chip) |
| Selection | `checkbox` |
| On/off | `boolean` (switch) |
| Percentage | `Percentage` |
| Link, phone, … | the matching `link`, `phone`, … variant |

TODO: full list of `column` variants and when to use each (asked on 2026-12-06; the answer was not kept).

### Icons (Icons library)
| Icon | Key |
|---|---|
| user-group | `d60875a1bc062afb5b924c6760dcee29ae2836db` |
| package | `62b4b2e2ab71a093ee1bceac36f419bb1b4c54a3` |
| megaphone-01 | `faa10328002edf45295a37eaca820319c4f8c9cd` |
| time-04 | `c59ee091ec62069f3c2a1773e9d01c374cd44059` |
| check-list (set) | `ab498ede343e678c6bc15e2fbd0bc4b6d767b928` |
| checkmark-circle-04 (set) | `798cf3fc272df054ebf375c2f5986c7362e641cf` |
| icon/search | `04050ab016db11aa1d9c3a2eb1cf09a5e3869791` |
| icon/calendar | `0dbc5b8aed3bed10cbb6874f853f5020eafbd9fa` |
| icon/clock | `9bbb15cb84ea7734f74398d486369efaf9f72c8e` |
| icon/edit | `6fd7c9f03821727f0efa1f3e7e6ccd6349f9ed30` |
| icon/delete | `9327b44b707e1951426f113ce606e3fe1fb7136e` |
| pencil-edit-02 | `cf71ecd3a00997c9a1bb324ccf7ad5f17044dd4d` |
| icon/NUSUK/done | `e7c474c367d66e4dbe91866998ac76a6e7bc2d31` |

### Main components and how they're used
| Component | Used for | Notes |
|---|---|---|
| nav_bar (side menu) | Right side of every screen | Height = component height (946); **never stretch it**. Change only group, page and icon |
| top_bar | Top of every screen | As is |
| breadcrumbs | Above the page title | Path: group / list / current page |
| statistics_card / rating_card | Stat cards above the table | statistics for the total, rating (gauge) for counts and ratios |
| table: columns | Tables | DS column variants; edit header and values via properties; don't detach |
| chip (status) | Status column / status fields | فعال = active, غير فعال = inactive; also in_Progress, awaiting_Approval |
| data_button + context_menu | Actions column | Eye = details; "···" opens تعديل / حذف / إلغاء التفعيل |
| input / text area / dropdown / date picker / time selection | Forms | States default / focus / error / disabled; mandatory (*) and "(اختياري)" via properties |
| stepper | Add / Edit pages | Green panel on the right |
| tabs | Details screens | e.g. المعلومات الأساسية / سجل العمليات |
| timeline | Activity log | User, action, date (Hijri, Gregorian and time) |
| snackbar | Success / error after any action | success green, error red; top of the screen on the left |
| modal | Delete and sensitive-action confirmation | Over an overlay; red confirm + tertiary "إلغاء" |
| button | Buttons | primary = main action, secondary = previous, tertiary = cancel |

---

## 5. Usage rules (always apply)

- **DS strictly:** DS components with their exact variants; never a look-alike; no detach without reason.
- **RTL everywhere**, Desktop 1440.
- **Tables:**
  - Pick the `column` variant per data type (§4).
  - Every table has the DS `paginator`. Pagination is mandatory whenever there is a table.
  - The toolbar above the table is the DS `table_header`, not loose icon buttons. It stays the width
    of the table inside its card (**1092**), never the full 1440 page.
  - Tables fit the content width (padding 24). Wide tables: sticky actions column, the rest scrolls
    horizontally (starting from the right) with a scrollbar.
  - Switch columns: switch on the right with 16 px padding, like other cells.
  - Row actions: eye + "···" (context_menu). No custom icon sets.
  - Bulk actions: the DS bulk-action bar pinned to the bottom of the list.
- **Add / Edit form pages (stepper layout):**
  - Full pages with the stepper, **not** modals.
  - Cards stay full width (**1024**). Inside each card the **fields area is 728 wide, aligned right**,
    2 columns of 352 with a 24 gap; a field alone in a row sits on the right.
  - Other in-card blocks (content_switcher, infobox) also take the 728 width, right-aligned.
  - **Action buttons pinned to the bottom of the screen:** `content` and the last card are FILL height,
    so the card stretches and primary / cancel sit at the bottom (24 px padding).
  - Footer: primary حفظ (add) / حفظ التعديلات (edit) + tertiary إلغاء (+ السابق / التالي in multi-step).
  - Choosing between two ways of doing something → `content_switcher` segments.
  - Multi-select dropdown → open list of `dropdown_item` with checkbox; first item "تحديد الكل…" only when the story asks.
  - Read-only auto fields (e.g. supervisor) → `input` state=disabled. In edit, non-editable fields are disabled.
  - Mandatory fields show *, optional ones "(اختياري)".
  - When the story gives no card title, hide the card header; the stepper step uses the story's window name.
- **Messages:**
  - Field errors: field state=error with helper "الرجاء تعبئة الحقل المطلوب." (older screens used "هذا الحقل مطلوب").
  - System / business-rule errors: red snackbar.
  - Success: green snackbar, e.g. "تم … بنجاح."
- **Delete / activate:**
  - Delete: "···" → حذف → confirm modal (title "حذف …", "هل أنت متأكد…؟", red confirm + "إلغاء") →
    success snackbar, row disappears, stat cards update.
  - Activate / deactivate from the same menu ("تفعيل" / "إلغاء التفعيل"); status and cards update.

## 6. Screen patterns

Start every new screen from a similar screen in the file or from **Screen Template**.

- **List:** nav_bar right, top_bar top → breadcrumbs → title on the right + primary "إضافة …" on the
  left → stat cards (statistics_card + rating_cards) → table card (table_header, DS columns,
  actions column last, paginator).
- **Details:** header (back arrow + title + status chip when relevant) → Tabs (first tab open) →
  "المعلومات الأساسية" card (label above value, 2 per row) → "سجل العمليات" timeline (Hijri on line 1,
  "Gregorian م · time" on line 2). "الإجراءات" header button only if the story asks.
  - Built structure (from HR `4036:884`): title frame = back-arrow button + title text; card
    `hajj_license_verification` → `container` → `info` → grid; rows `row — …` hold 2 `input_field`
    frames (label + value TEXT), 356 wide each, 16 gap.
- **Add / Edit:** see §5. Screens per flow: empty form, open dropdown (when choices matter), filled
  form, validation errors, success (back to list + snackbar, new data visible).

## 7. Designer checklist
See `docs/definition-of-done.md` (it includes the old DESIGN_SYSTEM.md checklist).

## 8. Figma implementation notes
- Use `use_figma` after loading the `figma-use` skill (and `figma-generate-design` for visible changes).
  One page switch per call; an uncaught error rolls back the whole script.
- Form layout: frame (HORIZONTAL) → outer (VERTICAL) → `content` (buttons last) → card → `header` /
  `modal_body`. Rows are HORIZONTAL frames; append the left field first, then the right one.
- List table: `table_body` holds action_buttons, `columns — scroll` (FILL, clipped,
  primaryAxisAlign MAX), hidden template columns, and the checkbox column.
- **Gotham text** (table_header item count, infobox title): set fontName to IBM Plex Sans Arabic,
  then the characters.
- `appointment_date` cells: texts are YYYY, "/" (Gotham), MM, "/", DD on two lines (Gregorian, Hijri);
  edit only the non-"/" texts.
- A column header can keep its old label after `setProperties`; set the text node directly.
- Resizing the `sections` frame of the assigned table once mirrored it; fix with
  `relativeTransform = [[1,0,0],[0,1,0]]`.
