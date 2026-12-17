# Design system — Nusuk Masar (ELM - HUIC)

Single source for the design system we use: library files, tokens, every component with its
variants, properties, states and sizes, usage rules, and the Figma files, pages and node IDs we work
in. Owned by the **Design System session** (see `CLAUDE.md`).

- **Pulled from Figma on 2026-12-09.** The Nusuk Masar library was last published on 2026-11-27. Its
  cover says Version 1.2.39 (4.12.24), and its changelog's last entry is January 8, 2025.
- Anything that could not be read from Figma is marked `TODO:`.

**Core rule:** use **Nusuk Masar** components first; take from **Platforms Code** only what Nusuk
Masar lacks. Never create a new component or style of our own, and never draw a look-alike.

**Every new screen starts from a Screen Template** (user instruction, 2026-12-17). Follow the guide in
`docs/design-system/screen-templates.md` step by step:
1. Pick the family and the template.
2. Read its Spaces diagram and Guide.
3. **Copy its Example; don't rebuild it.**
4. Put the story's content only into the numbered spaces.
5. Check the screen against the template.

## Parts of this doc
This file is the index. The details are in these files (imported below):

- `docs/design-system/screen-templates.md` — **read first**: the approved page templates (List,
  Details, Create, Popup), the step-by-step guide, the shared rules for each family, and the Example
  to copy for every template.
- `docs/design-system/tokens.md` — colours, semantic tokens, gradients, typography (66 text styles),
  spacing, radius, shadows, Platforms Code foundations.
- `docs/design-system/components/atoms.md` — radio, checkbox, tabs, chip (status), switch, tooltip,
  scrollbar, breadcrumbs, avatar, tag, content_switcher.
- `docs/design-system/components/molecules.md` — button, input, Text Area, dropdown, IBAN, stepper,
  date picker, time selection, infobox, snackbar, timer, pagination, timeline, cards, Rating.
- `docs/design-system/components/organisms.md` — top_bar, nav_bar, header, context_menu,
  attachment, modal, sidebar, table (with the `column` variant per data type).
- `docs/design-system/components/icons.md` — all 168 Nusuk Masar icons with keys, Flags,
  paymentMethod, and the Icons library.
- `docs/design-system/components/logo-and-workflow-labels.md` — logos and Figma annotation labels.
- `docs/design-system/components/platforms-code.md` — the 104 Platforms Code fallback sets.

@design-system/screen-templates.md
@design-system/tokens.md
@design-system/components/atoms.md
@design-system/components/molecules.md
@design-system/components/organisms.md
@design-system/components/icons.md
@design-system/components/logo-and-workflow-labels.md
@design-system/components/platforms-code.md

---

## 1. Library files (team: ELM - HUIC → Unified Design system → Design System)

| File | Key | Role |
|---|---|---|
| [Nusuk Masar - Design system DGA](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA) | `Vxmkyi3K26sQFnUeqMYhGe` | **Primary system** for the product (RTL): components, styles, tokens |
| [Foundations - Platforms Code](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-) | `earejT4suUk9B2rNtaLUcw` | National DGA foundations: Light/Dark themes, Desktop/Tablet/Mobile spacing |
| [Components Library - Platforms Code](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-) | `cZXDsF3BRrphNjZITO2Xv8` | 104 extra component sets (Accordion, Carousel, Chart, Skeleton, UI Shell, …), **fallback only** |
| [Icons](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons) | `STj7RkIfx1VZYgh5Uw0yyr` | Icon library: 4,032 icon sets, searchable by keyword (search, calendar, edit, delete, …) |
| [Screen Template \| Nusuk Masar (Copy)](https://www.figma.com/design/XwLQSAa0UutD5ialSLRyTI/Screen-Template-%7C-Nusuk-Masar--Copy-?node-id=52-2) | `XwLQSAa0UutD5ialSLRyTI` | **The approved page templates** (from 2026-12-17): 5 List, 8 Details, 4 Create and 6 Popup templates, each with a Guide and an Example to copy. See `screen-templates.md` |
| [Screen Template](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template) | `QMNkPGMP7rBgkvSDNT7oOZ` | Older screen templates (List, Details, Form/Create, Pop-ups). Reference only; use the file above |

The four libraries are published and reachable through `search_design_system`; the two Screen
Template files are not libraries.

### Nusuk Masar pages
✅ = marked done in the library; 🇸🇦 = has Arabic variants. Sets = component sets on the page.

| Group | Page (link) | Sets | Doc |
|---|---|---|---|
| — | 📷 COVER [2:75](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2-75) · ⚠️ Onboarding [1356:17174](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1356-17174) · 🛠️ Changelog [3168:16825](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3168-16825) · 🗑️ Bin [351:481](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-481) (12 old sets, don't use) | — | — |
| 🎨 STYLES [719:2414](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=719-2414) | colors [3:198](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-198) · typography [0:1](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=0-1) · spacing [351:586](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-586) · corner_radius [351:587](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-587) · shadows [351:588](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-588) | 0 | `tokens.md` |
| 🦠 ATOMS [351:589](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-589) | icons ✅ ♾️ [14:18](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=14-18) | 2 + 168 icons | `icons.md` |
| | radio [351:745](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-745) · checkbox [113:3066](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3066) · tabs [791:7025](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=791-7025) · chip(status) [113:3084](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3084) · switch [351:751](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-751) · tooltip [351:755](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-755) · scrollbar [665:1086](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=665-1086) · breadcrumbs [842:2796](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2796) · avatar [842:2797](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2797) · tag [2278:14449](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2278-14449) · content_switcher [2292:176](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2292-176) | 3 · 2 · 1 · 4 · 1 · 1 · 2 · 2 · 1 · 1 · 1 = **19** | `atoms.md` |
| 🧬 MOLECULES [351:753](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-753) | button [3:199](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-199) · input [3:200](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-200) · Text Area [33415:9028](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33415-9028) · dropdown [113:3094](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3094) · IBAN [5154:4699](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-4699) · stepper [351:754](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-754) · date picker [179:1004](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=179-1004) · time selection [1078:3983](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1078-3983) · infobox [789:3165](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=789-3165) · snackbar [789:3166](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=789-3166) · timer [1134:181](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1134-181) · pagination [351:752](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-752) · timeline [842:2795](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2795) · cards [2031:3708](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-3708) · Rating [33367:15495](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15495) | 1 · 3 (+1 component) · 1 · 9 · 4 · 4 · 11 · 3 · 1 · 1 · 1 · 3 · 5 · 4 · 4 = **55** | `molecules.md` |
| 🦾 ORGANISMS [351:756](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-756) | top_bar [351:757](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-757) · nav_bar [351:758](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-758) · header [6236:5419](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6236-5419) · context_menu [351:759](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-759) · attachment [351:761](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-761) · modal [351:762](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-762) · sidebar [351:763](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-763) · table [2116:19923](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2116-19923) | 6 · 5 (+1 component) · 4 · 2 · 2 · 9 · 4 · 10 = **42** | `organisms.md` |
| Other | 💼 Logo [34444:2](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=34444-2) · ⚙️ Workflow Labels [32976:17152](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=32976-17152) | 3 · 1 (+1 component) | `logo-and-workflow-labels.md` |

No 🇸🇦 mark: icons, scrollbar, avatar, Text Area, Rating. Rating is not marked ✅.

### Enabling the libraries (designer steps)
1. You need access to the ELM - HUIC team; ask to be added if the links don't open.
2. In the working file: **Assets → Libraries (book icon)** and enable Nusuk Masar - Design system DGA,
   Icons, and Components Library - Platforms Code (fallback).
3. Drag components and styles from Assets.
4. When **"Updates available"** shows, update so you work on the latest version.

### Older Screen Template file (reference only)
The approved templates are in **Screen Template | Nusuk Masar (Copy)**, documented in
`screen-templates.md`. This older file's pages: Cover [362:115266](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=362-115266) · List [0:1](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=0-1) · Details [1:2](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=1-2) · Form/Create [1:3](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=1-3) · Pop-ups
[16:122491](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=16-122491) · Others [10:321178](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=10-321178) · Drafts [7:159398](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=7-159398).

- List: License [2:50497](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=2-50497) · Registration [3:106290](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=3-106290) · User management [4:110524](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=4-110524) ·
  Contracting [5:157294](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=5-157294).
- Details: License module [8:114480](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=8-114480).
- Pop-ups: Filter [46:241933](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=46-241933) · Approve & Activate [43:167497](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=43-167497) · Reject & Delete
  [43:182448](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=43-182448) · Select Date & Time [43:192514](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=43-192514) · modal_window with 2 actions [43:198536](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=43-198536) ·
  modal_window with 1 field [47:159504](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=47-159504) · Change Assign [45:237507](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=45-237507) · Edit [46:240838](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=46-240838).
- Others: confirmation_page [10:321179](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=10-321179) · Dashboard [14:338655](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=14-338655) · Empty state [27:235538](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=27-235538) ·
  Login page [27:222297](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=27-222297) · Notification [25:188259](https://www.figma.com/design/QMNkPGMP7rBgkvSDNT7oOZ/Screen-Template?node-id=25-188259).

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
- **Reference screens:** Human Resources details [4036:884](https://www.figma.com/design/NJw8V5TihDnfwGfNaxiNmF/Nusuk-Imtithal?node-id=4036-884) (the details-screen pattern, see §5).

#### Draft file — Assignments page [4076:24](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4076-24)
| Section | ID | Frames |
|---|---|---|
| إدارة الإسنادات — UC020 | [4083:7409](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4083-7409) | [4076:25](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4076-25) assigned list (user's bulk bar [4116:47203](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4116-47203)) · [4080:4798](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4080-4798) unassigned list · [4099:5459](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4099-5459) cancel-assignment confirm · [4099:5796](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4099-5796) assignment cancelled |
| إضافة إسناد جديد — 200658 | [4083:7656](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4083-7656) (title card `4083:7766`) | [4133:11996](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4133-11996) unassigned tab + add button · [4082:5624](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4082-5624) by filters, empty · [4133:9851](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4133-9851) by filters, Area selected (bulk) · [4082:5940](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4082-5940) by evaluation type Hajj, locations list open (dropdown_list `4082:6161`) · [4081:5438](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4081-5438) Hajj complete · [4082:6245](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4082-6245) Umrah · [4082:6562](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4082-6562) required-field errors · [4083:6341](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4083-6341) success |
| bulk action | [4116:43309](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4116-43309) | Added by the user |
| عرض تفاصيل الموقع — 200681 | [4149:10009](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-10009) (inner `4149:10010`) | [4149:10402](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-10402) assigned list → details · [4149:11746](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-11746) camp (assigned) · [4149:11635](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-11635) unassigned list → details · [4149:11997](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-11997) housing (unassigned) · [4149:12248](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4149-12248) airport (unassigned) |

Table structure nodes on the assigned list: `sections` `4076:43` (and `4149:10427` in the 200681
copy). Keep its relativeTransform the identity (see §7).

### Umrah Individuals
- [Umrah Individuals](https://www.figma.com/design/NqiN77UdmU29qbrcIADqHl/Umrah-Individuals--?node-id=5756-118027) — key `NqiN77UdmU29qbrcIADqHl`, edit access confirmed.
- Page `مفوض الوزارة - تحسينات` [5756:118027](https://www.figma.com/design/NqiN77UdmU29qbrcIADqHl/Umrah-Individuals--?node-id=5756-118027): groups **الباقة الشاملة** and **الباقة المخصصة**
  (section [6131:18571](https://www.figma.com/design/NqiN77UdmU29qbrcIADqHl/Umrah-Individuals--?node-id=6131-18571)). Each flow is its own section with a ticket number (e.g. 172376, 172388)
  and holds 4–5 Desktop screens: list → details → confirmation modal → result.
- Team's shared file: put new designs in a new section or page; touch existing screens only when asked.

### Story section layout (all files)
Outer section `#323232` (radius 62) → green title card on the left → inner section `#1e1e1e` with
Desktop screens (1728 wide since 2026-12-14) at y 563, 160 px apart, connected with connectors. Section name:
`<story title> — <ticket>`.

---

## 3. Component inventory and count

**Nusuk Masar: 122 component sets** on the library pages, plus 3 standalone components
(`phone input` draft, nav_bar `Section`, Workflow `Frame 2147209899`) and **168 icons**. That is
19 atoms + 2 icon sets + 55 molecules + 42 organisms + 3 logo + 1 workflow label. (Bin holds 12 more
old sets; don't use them.)

| Level | Components (sets) |
|---|---|
| Atoms | icons (Flags, paymentMethod + 168 icons) · radio (3) · checkbox (2) · tabs (1) · chip (status) (4) · switch (1) · tooltip (1) · scrollbar (2) · breadcrumbs (2) · avatar (1) · tag (1) · content_switcher (1) |
| Molecules | button (1) · input (3) · Text Area (1) · dropdown (9) · IBAN (4) · stepper (4) · date picker (11) · time selection (3) · infobox (1) · snackbar (1) · timer (1) · pagination (3) · timeline (5) · cards (4) · Rating (4) |
| Organisms | top_bar (6) · nav_bar (5) · header (4) · context_menu (2) · attachment (2) · modal (9) · sidebar (4) · table (10) |
| Other | Logo (3) · Workflow Labels (1) |

**Platforms Code (fallback):** 104 public sets on 52 pages (`components/platforms-code.md`).
**Icons library:** 4,032 icon sets, 5 misc sets and 225 integration icons (`components/icons.md`).

### Quick reference — keys used most
Full lists are in the component files. Import set keys with `importComponentSetByKeyAsync`.

| Component | Set key | Where |
|---|---|---|
| button | `f0dc37d77a9428ffe0036a4f17d676f091d0afce` | molecules |
| input | `75cbda2e60e1606d6540c8d524dbc980faf4c101` | molecules |
| Text Area | `73100570d40df7b73712cf5fb3efdbe5d765bab8` | molecules |
| dropdown_field | `c596d6eb2fdf9a4a5b20dddd1b6ebd6157661bc9` | molecules |
| dropdown_item | `44748c5cd0ff494c7156ebd97dfb7bfec7c0c7cb` | molecules |
| stepper | `64e10e276a0db67a4c0e86c235d3500143755fbb` | molecules |
| infobox | `f6df6b5087a2505798845b85a4b3d29457f41e6e` | molecules |
| snackbar | `0808e2498d6121158a610f21a3381cb63b016a21` | molecules |
| paginator | `816112babaa5a83f3a4a3fbedeb16ef39a2d1292` | molecules |
| statistics_card | `4605b16b46af8548fac021c1c3f61b94be83cfef` | molecules |
| rating_card | `ed3d739efa54a52135ead526ad8d2ffa323b966e` (Arabic variant `a9d676d26c9bd32e8f1b85632920b5c194906624`) | molecules |
| historyTimeline | `c0af75b45a5bcc224173cef8b7b73ef48e2feaea` | molecules |
| top_bar | `9717a14b3c0144acddd38e00d860385e6a2150d1` | organisms |
| Nav Bar | `a9c27c3c1857475d35e1b8e04452ec0c9440d17f` | organisms |
| context_menu | `11796bf2d8d6f2d9b3ae74063e8a7eed2f94e5ca` | organisms |
| modal_window | `86f6e4a385e6e4d0835e08b1c390cb62d44425cb` | organisms |
| table | `8f7c293cea98da50491214f722ea8da821546e81` | organisms |
| table_header | `5bc77c6e253fced2c2a75183044619781acebdcf` | organisms |
| column | `81d17f3f22cc9a3484ee6bd40c67c1429304b745` | organisms |
| data_button | `889cf7119c5c83e2c5d6a06b36c9e7a005ff12ca` | organisms |
| content_switcher, chip, tabs, breadcrumbs, checkbox, … | see `atoms.md` | atoms |

---

## 4. Usage rules (always apply)

- **Screen Templates first:**
  - Every screen is a copy of its template's Example (`screen-templates.md`), with content only in
    the numbered spaces, and the family's shared rules followed.
  - Where an older rule below disagrees with a template, the template applies, because it is the newer
    instruction (2026-12-17). The disagreements are marked "Template:" below and listed in
    `docs/decisions.md` → "Superseded or conflicting older instructions".
- **DS strictly:** DS components with their exact variants; never a look-alike; no detach without reason.
- **Always** `language` = arabic and `platform` = desktop. **RTL everywhere.**
- **Screen width:** **1728** (decision 2026-12-14). Template: the Examples are 1440 wide and the Guide
  doesn't fix the width, so copy the Example and widen the frame to 1728; its Auto Layout keeps the
  layout. TODO: confirm.
- **Tokens:** no hand-typed hex, font or number; bind library variables and apply library styles
  (`tokens.md`). IBM Plex Sans Arabic only, never Zarid or Gotham.
- **Shell:**
  - `Nav Bar {State=Expanded}` on the right; change only the group, the page and the icon. Template:
    in the Examples it is 268 × 900, the screen height. The older rule says its component height,
    946, never stretched. TODO: confirm which height.
  - `top_bar` at the top, as is: `version=default` on app pages, `version=stepper` in the Create wizard.
  - The Create wizard has **no Nav Bar and no breadcrumbs**; the `stepper` panel takes the start
    (right) side.
- **Tables:**
  - Pick the `column` variant per data type (table in `organisms.md`). `{label}_name` is for plain
    text only. The switch column is `apply_for_exception`; `boolean` is Yes / No text, not a switch.
  - **Table card** (Template, List family): toolbar → table → `paginator`, all inside one card.
  - **Toolbar** (Template, Required): the result count at the start, and the filter button and Export
    at the end. It is the Example's local toolbar frame, 1092 wide; copy it, don't rebuild it.
    - Export appears only when the story has export.
    - The older rule (2026-12-10) was: no table header at all without export. When a header is used,
      it stays the table width (1092), never the page width. TODO: confirm that the toolbar (result
      count + filter) stays when there's no export.
  - **Paginator** (Template): inside the table card at Fill width, shown when the results span more than
    one page. The older rule was: always. TODO: confirm.
  - **Rows never navigate.** Details open only from Eye; actions only from More (…).
  - **No filters in column headers**; filters live only in the toolbar. On the Nusuk Masar `column`, set
    `Filter` off.
  - Tables fit the content width (padding 24). Wide tables: sticky actions column, the rest scrolls
    horizontally (starting from the right) with a scrollbar.
  - Switch columns: switch on the right with 16 px padding, like other cells.
  - Row actions: pick configuration **A** (Eye + "···"), **B** ("···" only, Secondary), **C** (Eye only)
    or **D** (no Actions column) from the story, the permissions and the record status
    (`screen-templates.md` §4). "···" opens `context_menu`. No custom icon sets.
  - Bulk actions: List 05 · Multi-select List.
    - A `checkbox` column comes first (at the start).
    - The bulk bar appears at the bottom after the first selection: the selected count and a tertiary
      "clear selection" at the start; primary and secondary large actions at the end. Destructive bulk
      actions confirm in a Popup.
    - **The library has no bulk-action bar component**; copy the bar from the List 05 Example. The
      Draft bar `4116:47203` is a local frame "Buttons" (1172×88) the user added.
  - KPI row (List 02–04): `statistics_card` cards with the highlighted total first.
    - Template: exactly 3 or 4 cards **share the row width equally**. 5 or more keep their width in one
      horizontally scrolling row.
    - The older rule (2026-12-14) was: always 269, or hug a long title. TODO: confirm.
- **Add / Edit form pages (Create family, stepper layout):**
  - Full pages in the **wizard shell** (the `stepper` panel on the right, `top_bar {version=stepper}`,
    no Nav Bar, no breadcrumbs), **not** modals. One step per screen.
  - Section cards stay full width (**1024**), one per group of fields, **each with a title and
    divider**.
  - Fields sit in a two-column grid, the first column at the start (right).
    - Template (as measured in the Create Example): fields area **708**, fields **346**, gap **16**.
    - The older rule was: 728 area, 352 fields, 24 gap.
  - **Action buttons pinned to the bottom of the screen:** `content` and the last card are FILL height,
    so the card stretches and the footer sits at the bottom.
  - Footer (Template):
    - At the end: tertiary السابق (Previous) and primary large التالي (Next), outermost. The last step
      submits instead of Next.
    - At the start: tertiary حفظ كمسودة (Save as draft), only when drafts are supported.
    - Next validates the step; errors show on the fields.
    - The older footer was primary حفظ / حفظ التعديلات + tertiary إلغاء. TODO: confirm for single-step
      add / edit screens. The story's own button labels always win.
  - **The last step is always Review and Submit** ("مراجعة الطلب", Create 04): one read-only card per
    step, each with "تعديل". TODO: confirm for stories that don't mention a review step.
  - Choosing between a few options that decide what follows → **option tiles (`radio_button`, item=yes)**
    in one row (Create 02; decision 2026-12-14). Never a dropdown for a few options.
    `content_switcher` is no longer used for this.
  - Dates use `input` with the calendar-03 icon; times use `time_field` (24-hour). Never a dropdown
    for a date or a time.
  - Multi-select dropdown → open list of `dropdown_item` with checkbox; first item "تحديد الكل…" only when the story asks.
  - Read-only auto fields (e.g. supervisor) → `input` state=disabled + filled=yes (the library says
    "Disabled filled = readonly"). In edit, non-editable fields are disabled.
  - Only required fields show the required marker * (`mandatory`); optional fields and optional steps
    are labelled optional ("(اختياري)", the `optional` property).
  - Every card has a visible title (decision 2026-12-14); when the story gives none, use a fitting title marked Assumed. With no step name, the stepper step uses the story's window name.
- **Messages:**
  - Field errors: field state=error with helper "الرجاء تعبئة الحقل المطلوب." (older screens used "هذا الحقل مطلوب").
  - System / business-rule errors: red snackbar (`type` = error).
  - Success: green snackbar (`type` = success), e.g. "تم … بنجاح."
- **Popups (Popup family):**
  - The page that opened the popup stays unchanged behind an overlay (#000, 30 %).
  - `modal_window` = `modal_header {shadow_scroll=no}` → body → `modal_footer {shadow_scroll=no}`.
  - **Keep the Example's modal width**: 556, 602 for Multi-Field Form, 988 for Invoice and Payment.
  - Medium buttons, grouped at the end: primary outermost, secondary next to it. One primary per popup.
  - No tables, tabs or steps inside a popup.
  - A decision that needs a reason → Popup 02 (Text Area); one value → Popup 03 (input).
- **Delete / activate:**
  - Delete: "···" → حذف → Popup 01 · Confirmation (title "حذف …", a question that names the record
    "هل أنت متأكد…؟", primary confirm + secondary "إلغاء") → success snackbar, row disappears, stat
    cards update.
    - The Popup 01 Example's confirm button is red, but there is no published destructive variant
      (TODO below).
    - The older rule said a tertiary "إلغاء"; the template uses secondary.
  - Activate / deactivate from the same menu ("تفعيل" / "إلغاء التفعيل"); status and cards update.
- **Loading states:** Nusuk Masar has no skeleton or loader set. TODO: confirm the Platforms Code
  `Skeleton` / `Loading` sets as the source (see `platforms-code.md`).
- Each component's own rules are under "Use:" in its entry in the component files.

## 5. Screen patterns

**Start every new screen from its Screen Template:** copy the Example listed in `screen-templates.md` §3.
The patterns below summarise the templates.

- **List (List 01–05):**
  - Shell → page header: breadcrumbs, then the title row with at most one primary large create button
    at the end.
  - KPI row (List 02–05): `statistics_card`, the total first.
  - Table card: toolbar (result count | filter, Export) → table (DS columns, Actions column last,
    configuration A–D) → `paginator`.
  - Bulk bar at the bottom in List 05 only.
- **Details (Details 01–08), in a fixed order:**
  1. Header: breadcrumbs, then the title row with the back button at the start, the title and the
     `status_chip`.
  2. `timeline {type=N_items}`.
  3. Optional step block: an `infobox` + `timer` row, an outcome `infobox`, or a submission panel.
  4. Tabs.
  5. Read-only cards: label above value, start-aligned, 2 per row.
  6. A sticky action bar at the bottom, in decision templates only. The primary is outermost at the
     end; a backward action sits alone at the start.
  - Decisions never go in the header, except one page action in Details 03 (Counter).
  - Template: the header is the Example's local title frame with the back button, not `headerMain`.
  - The templates don't cover "سجل العمليات" (activity log). When a story asks for it, it is a tab
    using `historyTimeline` (Hijri on line 1, "Gregorian م · time" on line 2).
  - Older built structure (from HR `4036:884`): title frame = back-arrow button + title text; card
    `hajj_license_verification` → `container` → `info` → grid; rows `row — …` hold 2 `input_field`
    frames (label + value TEXT), 356 wide each, 16 gap.
- **Create (Create 01–04):**
  - Wizard shell: the `stepper` panel at the start; `top_bar {version=stepper}` with the back button,
    the form title and the support button.
  - Content: section cards with titles.
  - Footer: حفظ كمسودة at the start; السابق and التالي at the end.
  - The last step is Review and Submit. See §4.
- **Popup (Popup 01–06):** over the unchanged page with an overlay. See §4 → Popups.
- **Not yet templated:**
  - Dashboard, Configuration: these wait on the "Need to Approve" page; don't use them unless the user
    approves.
  - Empty table state, nested tables, plain (non-wizard) forms: listed as "Need to Add".

## 6. Designer checklist
See `docs/definition-of-done.md` (it includes the old DESIGN_SYSTEM.md checklist).

## 7. Figma implementation notes
- Use `use_figma` after loading the `figma-use` skill (and `figma-generate-design` for visible changes).
  One page switch per call; an uncaught error rolls back the whole script.
- Library reads: `page.loadAsync()` reads another page without switching to it. Set keys import
  with `importComponentSetByKeyAsync`; a variant's own key needs `importComponentByKeyAsync`.
  Variables: `importVariableByKeyAsync`; styles: `importStyleByKeyAsync`.
- Each library page has a `ready_to_copy` frame with ready-made examples (linked in the component
  entries where read).
- **Fonts in scripts:** family `IBM Plex Sans Arabic`, style `Medium` or `Regular`.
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

## 8. Known inconsistencies in the library
- **Fonts:** `RWD/Mobile/Body/Bold/L` uses **29LT Zarid Sans** instead of IBM Plex Sans Arabic (don't
  use it). Some components ship text in **Gotham**: the table_header item count, the infobox title,
  and the "/" in `appointment_date`.
- **Colours:** `neutral10` and `surface` share the same value (`#fafafa`). The colours page labels for
  the green scale show stale (old gold) rgb values and stale contrast numbers. Info50 is drawn as
  `#ECFDF3` on the page, but the variable is `#eff8ff`. The checkbox page shows swatches `005F3F` /
  `003D2C` that are not library variables.
- **Shadows:** `shadow_info` (`#66adf0`) and `shadow_tile_selected` (`#b49164`) use colours that are
  not library variables (the latter from the old gold palette). The effect style is misspelled
  `shadow_wraning`.
- **Gradients:** paint styles are spelled "Gradiant"; the "950->600" gradient actually starts at SA800.
- **Typography page:** its spec tables differ from the actual text styles (the styles are the source of
  truth). Its note says the smallest mobile size is 13px ("use Body/XS"), but Mobile Body/XS is 11px.
- **Typos in property and variant names** (use them as spelled): `seleced`, `subtatus_chip`,
  `sufix_phone_number`, `expended`, `languane`, `platfrom`, `dektop`, `secondary_buttton`, `fover`,
  `Nautral`, `Tetriary` (button page), `column abel`.
- **IBAN** page description is placeholder (lorem ipsum) text.
- **attachment** notes refer to colour "primary/100", which is not a current token.
- **Rating** has no `language` axis although its page says it has language variants.
- **Our files vs the library:** the Draft file uses `data_button` key
  `0cbf3300e8a0a08c4fd5327a6e88fa8d9e7a4a1a` and `scrollbar` key
  `08d177f0e3c20df2c1f4017d8d9ed7100f22540a`, which differ from the library sets.
  - These are the keys in the **Screen Template Examples**. The Examples also use a different `column`
    (118 variants), `paginator`, `dropdown` and `dropdown_field` (`screen-templates.md` §8).
  - Copying an Example brings these sets with it.
- **Corrections to the earlier version of this doc:** the old status_chip key
  (`ff43143aab21ad2c445f4602e23828b78ac9bfb2`) is not the library set key (`87504aa2…`, see
  `atoms.md`); the old rating_card key was the Arabic variant's key, not the set key; the `boolean` column is Yes / No text,
  not a switch (the switch column is `apply_for_exception`); "shadow_info" is not the Info colour;
  the "bulk-action bar" is not a library component.

## 9. Open TODOs
- Status chip: the colour of each `status` value and the Arabic label each shows (`atoms.md`).
- Semantic colour tokens: descriptions (only `text_Invert` has one, "-").
- Shadows: which component uses which shadow.
- Breakpoint widths for tablet and mobile.
- Bulk-action bar: no library component; confirm whether one is planned.
- Loading states: confirm Platforms Code `Skeleton` / `Loading` as the source.
- Destructive (red) button: no destructive variant in the Nusuk Masar `button`; confirm the source of
  the red confirm button in delete modals.
- `button` large variants that are 60 px high instead of 56.
- `icon/NUSUK/done` (key `e7c474c3…`): not found in any library.
- Duplicate icons `icon/play` and `icon/link`: which one to use.
- Draft file and Screen Template `data_button` / `scrollbar` / `column` / `paginator` keys differ from
  the current library sets: which library file publishes them, and should copied Examples be swapped
  to the current sets?
- Tag: project usage rule.
- Icons library: which `Style` / `Type` our product uses.
- Snackbar placement: our screens put it top-left (x 22, y 86); the library says 40px bottom margin.
- `header`: the Details templates use a local title frame with a back `Button`
  (`84ba9fcbd01b0a5bde5494808cfdf756b4c406ed`, source library not found), not `headerMain`.
- `DESIGN.md`: the template Guides cite its rules (R12, R13, R22, R30, D28, A9, DS-06); the file is not
  in the repo.
- Screen Templates: confirm the template-vs-older-rule items marked TODO in §4. Also confirm which
  "Popup / 06 · Invoice and Payment" is current.
- sidebar, timer, IBAN: no project usage rule yet.
- Platforms Code variable values (not copied).
