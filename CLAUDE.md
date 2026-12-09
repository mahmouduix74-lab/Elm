# Elm — ELM HUIC design work

This repo holds context for design work on ELM - HUIC products (Nusuk / Umrah Individuals).
The work happens in Figma through the Figma MCP; this file carries the context between sessions.

## Figma access

- The Figma connector must be signed in as **mataha** (the user's Elm account), a **member** of the
  **ELM - HUIC** organization with a Full seat. Check with `whoami` at the start of a session.
  The old guest account (mabdalkhalek) is no longer used; if `whoami` shows it, ask the user to
  reconnect Figma at claude.ai/customize/connectors and start a new session.
- The Figma MCP needs **edit** access to a file even to read it — view-only sharing is not enough.
- `get_variable_defs` needs a frame/node ID, not a page ID. Page-level `get_metadata` on large pages
  overflows; list top-level children instead, or read tokens with a read-only `use_figma` script.
- Before any `use_figma` call, load the figma-use skill (`skill://figma/figma-use/SKILL.md` resource).

## Design system files (team: ELM - HUIC / Unified Design system / Design System)

| File | Key | Role |
|---|---|---|
| [Nusuk Masar - Design system DGA](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA) | `Vxmkyi3K26sQFnUeqMYhGe` | **Primary system** for the product (RTL) |
| [Foundations - Platforms Code](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-) | `earejT4suUk9B2rNtaLUcw` | National DGA foundations: Light/Dark themes, Desktop/Tablet/Mobile spacing |
| [Components Library - Platforms Code](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-) | `cZXDsF3BRrphNjZITO2Xv8` | ~50 extra components (Accordion, Carousel, Chart, Skeleton, UI Shell, …) |
| [Icons](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons) | `STj7RkIfx1VZYgh5Uw0yyr` | Icon library, searchable by keywords |
| [Screen Template](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template) | `QMNkPGMP7rBgkvSDNT7oOZ` | Screen templates: List, Details, Form/Create, Pop-ups |

All four libraries are published and reachable through `search_design_system`.

**Rule:** use Nusuk Masar components first; fall back to Platforms Code only for what Nusuk Masar lacks.

## Working files

### Nusuk Imtithal (current product work)
- **Main file:** [Nusuk Imtithal](https://www.figma.com/design/NJw8V5TihDnfwGfNaxiNmF/Nusuk-Imtithal) — key `NJw8V5TihDnfwGfNaxiNmF`.
  The team's shared file: only add or change what the user asks for there.
- **Draft copy:** [Nusuk Imtithal (Draft)](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-) — key `oTNieiL2D1LkLhAKnQl2Zg`.
  A duplicate of the main file (same node IDs for the original screens). New stories are built here
  first when the user says "في فايل الدرافت"; the user moves approved work to the main file.
  It was created from the old account, so it may not show in the new account's file browser; open it by link.
- Pages (both files): Cover · 📂 Admin (Geographic Configurations, Packages, Campaigns, Shifts, Teams,
  Evaluation Types, Human Resources) · 📂 Ministry (Service Providers) · Draft. Page names are indented
  with 5 spaces + emoji + English name (the main file also adds the Arabic name).
- Each story is its own section: outer section `#323232` → green title card → inner section `#1e1e1e`
  with Desktop 1440 screens at y 563, 160 px apart. Add/Edit flows are full pages with the stepper,
  not modals; table actions are the standard eye + "···" (context_menu).

### Screen rules (from user feedback — always apply)
- **Follow the design system strictly:** use DS components and their exact variants; never draw a
  look-alike. In tables pick the matching `column` variant for each data type (date → `appointment_date`
  / `request_date`, time → `appointment_time`, status → `status`, checkbox → `checkbox`, link, phone,
  percentage, boolean, …); use `{label}_name` only for plain text.
- **Tables:** every table has the DS `paginator` (pagination is mandatory whenever there is a table).
  The toolbar above the table is the DS `table_header` (key `5bc77c6e253fced2c2a75183044619781acebdcf`:
  "تصدير" export + columns menu + item count on the right), not loose icon buttons. It stays the
  width of the table inside its card (1092), never the full 1440 page; wide tables scroll
  horizontally under it, starting from the right.
- **Bulk actions:** use the DS bulk-action bar pinned to the bottom of the list (selected count +
  "إلغاء التحديد" + action button(s)); the user added one to the Assignments list.
- **Add/Edit form pages (stepper layout):**
  - Cards stay full width (1024). Inside each card, the **fields area is 728 wide, aligned right**,
    in 2 columns of 352 with a 24 gap; a field alone in a row sits on the right.
  - Other in-card blocks (content_switcher, infobox) also take the 728 width, right-aligned.
  - **Action buttons are pinned to the bottom of the screen:** `content` and the last card are set to
    FILL height, so the card stretches and the primary/cancel buttons sit at the bottom (24 px padding).
  - Choosing between two ways of doing something → DS `content_switcher` segments.
  - Multi-select dropdown → open list of `dropdown_item` with checkbox; first item "تحديد الكل…" when
    the story asks for it. Read-only auto fields (e.g. supervisor) → `input` state=disabled.
  - Required-field errors → field state=error with helper text "الرجاء تعبئة الحقل المطلوب."
- Ask for a preview first when the user says "ووريني الاول"; flag assumptions; don't add things the
  story doesn't ask for.
- **Follow the user story exactly — change nothing.** Use only the names, labels, messages, field
  order and controls the story gives (e.g. "Remove Area" is a Button among the filters). Don't invent
  card titles or step names; when the story gives none, hide the card header and use the story's window
  name (e.g. "إضافة إسناد جديد") for the stepper step.

### Story workflow (`/story`)
Run `/story <raw story text>` (`.claude/commands/story.md`). It does, without asking questions
(assume, mark "Assumed", list, continue):
1. **Save** the story as `stories/NNN-short-name.md` (next 3-digit number, English kebab-case name)
   from `stories/_template.md`. The source text is kept unedited; missing edge cases and states are
   filled in and marked **Assumed**.
2. **Implement** following this file: flow → screens → all states (empty / loading / error /
   success) → build in Figma (Draft file by default) with DS components only. Frames for assumed
   states are named "(Assumed)".
3. **Check** against `docs/definition-of-done.md`; open items go to the story's TODOs.
4. **Commit and push** to the working branch (never `main`).
5. **Reply** with the story file path, what was built, assumptions and TODOs.

Filling gaps never changes what the story gives: the "follow the user story exactly" rule still
holds for every name, label, field order and control. Inside `/story`, the extra states are the
only additions, always marked Assumed.

### Draft file — Assignments page (`4076:24`)
- UC020 list section `4083:7409`; UC021 / story **200658** "إضافة إسناد جديد" section `4083:7656`.
- Story 200658 screens: Unassigned tab with add button → assign by filters (empty) → filters + area
  selected (bulk infobox, location hidden) → by evaluation type Hajj (locations list open) → Hajj
  complete → Umrah (company + programs) → required-field errors → success snackbar.
- Assigned-locations table columns (right → left): اسم الموقع · نوع الموقع · المدينة · نوع النسك ·
  رقم التصريح / المخيم (one column) · فئة التقييم (تقييم ذاتي / تقييم امتثال) · نوع التقييم · الفريق · المشرف · المراقبين ·
  شركة تقديم الخدمة / شركة العمرة · مصدر الإسناد · تاريخ آخر زيارة (`appointment_date` variant,
  Gregorian + Hijri). The column area scrolls horizontally, aligned right.

### Umrah Individuals (earlier work)
- [Umrah Individuals](https://www.figma.com/design/NqiN77UdmU29qbrcIADqHl/Umrah-Individuals--?node-id=5756-118027) — key `NqiN77UdmU29qbrcIADqHl`, edit access confirmed.
- Page `مفوض الوزارة - تحسينات` (node `5756:118027`): two groups — **الباقة الشاملة** and **الباقة المخصصة** (section `6131:18571`).
  Each flow is its own section with a ticket number (e.g. 172376, 172388) and holds 4–5 Desktop screens:
  list → details → confirmation modal → result. Flows cover stopping/activating packages for OTA, by country,
  by nationality and by days, plus booking management and the travel-agents list.
- **Rule:** this is the team's shared file. Put new designs in a new section or page; only touch existing
  screens when explicitly asked.

## Tokens (Nusuk Masar)

### Colors
| Group | Values |
|---|---|
| Green (primary) | SA25 `#f7fdf9` · SA50 `#f3fcf6` · SA100 `#dff6e7` · SA200 `#b8eacb` · SA300 `#88d8ad` · SA400 `#54c08a` · SA500 `#25935f` · **SA600 `#1b8354` (Primary)** · SA700 `#166a45` · SA800 `#14573a` · SA900 `#104631` · SA950 `#092a1e` |
| Neutral | white `#ffffff` · surface/neutral10 `#fafafa` · 20 `#f0f0f1` · 30 `#dadbdc` · 40 `#bfc2c4` · 60 `#7e8387` · 80 `#484d51` · 100 `#23282d` · 200 `#15181b` |
| Mint (success) | 20 `#ecf8f5` · 30 `#ceece5` · 40 `#afe0d4` · 60 `#8ed4c2` · 80 `#5dc1a8` · 100 `#3cb496` · 200 `#2a7e69` · 250 `#256e5c` |
| Ruby (error) | 20 `#fceded` · 30 `#f8d9d9` · 40 `#f1b7b7` · 60 `#ec9999` · 80 `#e46d6d` · 100 `#c41a1a` · 200 `#9b3737` · 250 `#873030` |
| Straw (warning) | 20 `#fef8f0` · 30 `#fcf2e2` · 40 `#f9e4c0` · 60 `#f6d9a6` · 80 `#f3c880` · 100 `#f0bd66` · 200 `#a88447` · 250 `#92733e` |
| Info | 25 `#f5faff` · 50 `#eff8ff` · 100 `#d1e9ff` · 200 `#b2ddff` · 300 `#84caff` · 400 `#53b1fd` · 500 `#2e90fa` · 600 `#1570ef` · 700 `#175cd3` · 800 `#1849a9` · 900 `#194185` · 950 `#102a56` |

Gradients: SA600→SA500 (90°), SA700→SA600 (45°), SA950→SA600 (45°), SA800→SA600 (90°), SA800→SA700 (26.5°), SA900→SA600 (45°).

### Semantic tokens
- Text: `text_Primary` = neutral200, `text_Invert` = white. Surface: `surface_Primary` = surface.
- Button: Default SA600 · Hover SA700 · Focus SA600 · Press SA900.
- Border: Default neutral40 · Hover SA400 · Focus SA700 · Press SA600 · Disabled neutral20 · Error ruby100.

### Spacing (4-based)
Primitives: half 4 · 1=8 · 2=12 · 3=16 · 4=20 · 5=24 · 6=28 · 7=32 · 8=36 · 9=40 · 10=44 · 11=48 · 12=56 · 13=64 · 14=80.
Tokens: None 0 · Half 4 · XS 8 · S 12 · M 16 · L 20 · XL 24 · 2XL 32 · 3XL 40.

### Radius
XS 4 · S 8 · **M 12** · L 16 · XL 24 · 2XL 32 · Max 200.

### Typography — IBM Plex Sans Arabic
Headings use Medium, body uses Regular. Desktop scale (size/line-height):
- Hero XL 44/120% · Hero L 38/120%
- Headline XL 32/56 · L 24/40 · M 22/36 · S 20/28 · XS 16/24
- Body XL 20/30 · L 18/27 · M 16/24 · S 15/22 · XS+ 13/20 · XS 12/20 · XXS 11/20
- Body Bold (Medium) L 18/24 · M 16/24 · S 15/22 · XS+ 13/20 · XS 12/20 · XXS 11/16

Tablet and Mobile have their own scales (`RWD/Tablet/...`, `RWD/Mobile/...`), e.g. Mobile Hero XL 36, Headline L 22/36, Body M 15/22.

### Shadows
- shadow_top `0 8 24 rgba(35,40,45,.04)` · shadow_bottom `0 -8 24 rgba(35,40,45,.04)`
- shadow_tile_default `0 4 24 rgba(35,40,45,.04)` · shadow_tile_selected `0 4 24 rgba(180,145,100,.08)`
- shadow_info / success / wraning / error: `0 2 12` at 16% of Info / mint100 / straw100 / ruby100.

### Known inconsistencies in the source file
- `RWD/Mobile/Body/Bold/L` uses **29LT Zarid Sans** instead of IBM Plex Sans Arabic (likely a mistake).
- `neutral10` and `surface` share the same value (`#fafafa`).
- Effect style is misspelled `shadow_wraning`.

## Nusuk Masar component inventory
- Atoms: icons, radio, checkbox, tabs, chip (status), switch, tooltip, scrollbar, breadcrumbs, avatar, tag, content_switcher
- Molecules: button, input, text area, dropdown, IBAN, stepper, date picker, time selection, infobox, snackbar, timer, pagination, timeline, cards, rating
- Organisms: top_bar, nav_bar, header, context_menu, attachment, modal, sidebar, table
