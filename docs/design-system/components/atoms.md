# Components — Atoms (Nusuk Masar)

Part of the design-system docs (index: `docs/design-system.md`). Read from the library file
`Vxmkyi3K26sQFnUeqMYhGe` on 2026-12-09.

**How to read an entry**
- **Set:** component set node (link) · **key:** set key, import with
  `importComponentSetByKeyAsync(key)` · **v:** number of variants · **size:** first variant, W×H px.
- **Variants:** the variant axes and their options. **Props:** other component properties as
  `name#id` type = default (`text`, `bool`, `swap` = instance swap). Set them with
  `setProperties({ "name#id": value })`.
- Common axes: `language` = english | arabic → we always use **arabic**. `platform` = desktop |
  tablet | mobile → we use **desktop**.
- "Library:" lines quote the component's documentation page. "Use:" lines are our project rules.
- No component in the library has a description set in Figma.

---

## icons
Page [14:18](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=14-18). 168 single icons (24×24) plus the `Flags` and `paymentMethod` sets. Full list in
`components/icons.md`.

## radio
Page [351:745](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-745) · docs frame [1356:12472](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1356-12472)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `radio` [791:7881](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=791-7881) | `4ec9e53acf4cfd1a84a08ff9e4909088bd2c39bb` | 10 | 40×40 | `state` default · hover · focus · press · disabled · error; `selected` no · yes | — |
| `radio_button` [1873:105](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1873-105) | `cac257d9d7f011d06072efe2bed95f3fa8f87608` | 120 | 232×56 | `platform`; `language`; `state` default · hover · focus · press · disabled · error; `selected` no · yes; `item` no · yes | `label#165:149` text = "{Radio label}"; `↪ text#6775:121` text = "{text}"; `Show text#6775:242` bool = false; `Show radio#6775:363` bool = true |
| `item_radio_button` [1873:100](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1873-100) | `4e0ab4d55bb8a8a1de1bcf2501c1a06f4cfc8c30` | 3 | 32×32 | `type` icon · photo · rating | — |

- Library: "A radio input allows users to select only one option from a number of choices. Radio is
  generally displayed in a radio group." Horizontal gap between items **16px**. Language variants: yes.
  Responsive variants: yes. Changelog 2025-01-08: the radio is visible by default (can be hidden),
  and an optional description (hidden by default) was added for the variant with an icon in a tile.
- Use: single choice; `radio_button` for a labelled option, `radio` for the bare control.

## checkbox
Page [113:3066](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3066) · docs frame [1356:17192](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1356-17192)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `checkbox` [116:3231](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=116-3231) | `7e2868337f43827529d8a0c704f0b0e55d49b122` | 18 | 40×40 | `type` default · mixed; `state` default · hover · focus · press · disabled · error; `seleced` (sic) no · yes | — |
| `checkbox_button` [1873:1268](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1873-1268) | `7dafe685228041a761e136c113ff4c35287430d7` | 180 | 232×56 | `platform`; `language`; `state` default · hover · focus · press · disabled · error; `selected` no · yes; `icon and description` no · yes; `payment and description` no · yes | `label#165:75` text = "{Checkbox label}"; `text#165:112` text = "{text}"; `↪ icon#163:56` swap; `↪ paymentIcon#6031:225` swap; `Show checkbox#6031:276` bool = true; `Show icon#6855:0` bool = true |

- Library: "A checkbox is an input control that allows a user to select one or more options from a
  number of choices." Horizontal gap between items **16px**. Language and responsive variants: yes.
- The page shows state swatches `1B8354`, `005F3F`, `003D2C`, labelled SA 600 / SA 800 / SA 900.
  `005F3F` and `003D2C` are not library variables (see the known inconsistencies in the index).
- Use: multi-select, and the selection column in tables (the `checkbox` column variant).

## tabs
Page [791:7025](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=791-7025) · docs frame [864:4073](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=864-4073)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `tab` [835:5](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=835-5) | `3190b5239f29aa983bf869d06e6d67528c46d28d` | 48 | 88×38 | `platform`; `language`; `state` default · hover · focus · press; `selected` no · yes | `label#864:6` text = "{Tab label}" |

- Library: "Tabs are used to organize content by grouping similar information on the same page."
  Horizontal gap between items **32px** (desktop, tablet), **24px** (mobile). There is no tab-bar
  component: place `tab` items in a row with that gap.
- Use: details screens (e.g. المعلومات الأساسية / سجل العمليات), first tab selected; the
  assigned / unassigned tabs on the Assignments list.

## chip (status)
Page [113:3084](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3084) · docs frame [1395:6402](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-6402)

| Set | Key | v | Size | Variants |
|---|---|---|---|---|
| `status_chip` [179:960](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=179-960) | `87504aa2b40045dccc217d5ae9f81e59796b46ff` | 72 | 110×26 | `platform`; `language`; `status` license_Issued · awaiting_Payment · awaiting_Approval · in_Progress · draft · returned · rejected · expired · to_review · active · inactive · deactivated |
| `subtatus_chip` (sic) [3119:14406](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3119-14406) | `861282d1f67fef8f04aa8f65e7aa1c428aa6685b` | 96 | 132×32 | `platform`; `language`; `sub-status` Awaiting approval (contract) · Awaiting payment (contract) · Voucher expired · Cancellation request completed · Request not reviewed · Awaiting approval (cancel) · Awaiting payment (cancel) · Replaced contract; `length` short · full |
| `category_chip` [7280:1320](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=7280-1320) | `eff2d399b6274c7aa4a96db6734d38dbbe486e7d` | 6 | 147×34 | `platform`; `language` |
| `status_dots` [132:3732](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=132-3732) | `4241e23cc2025544dccfa061262d3dc2d8c4949b` | 9 | 8×8 | `type` all · awaiting_Approval · license_Issued · pending_Payment · draft · in_Progress · returned · rejected · expired |

- None of these sets has text properties: the label comes from the `status` / `sub-status` variant.
- Library: "A badge is a visual label or indicator used to convey status or highlight content."
  Language and responsive variants: yes.
- Use: the status column (`status` column variant) and status fields. فعال = `active`, غير فعال =
  `inactive`; also `in_Progress`, `awaiting_Approval`.
- TODO: the colour of each `status` value (not read), and the Arabic label each value shows.

## switch
Page [351:751](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-751) · docs frame [1395:6492](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-6492)

| Set | Key | v | Size | Variants |
|---|---|---|---|---|
| `Switch` [603:2877](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=603-2877) | `4515a13b571da5ade2148fafffd336ccd761eef8` | 20 | 40×24 | `switch` off · on; `state` default · disabled · focus · hover · press; `language` |

- No `platform` axis and no label property.
- Library: "A switch allows users to choose between two mutually exclusive settings and is commonly
  used to control preferences within an application."
- Use: on/off. In tables use the `apply_for_exception` column variant (labelled "Switch" in the
  library), with the switch on the right and 16 px padding like other cells.

## tooltip
Page [351:755](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-755) · docs frame [1395:6599](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-6599)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `tooltip` [603:2057](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=603-2057) | `1ff8f7cb622034cf9905fb5a4c85f0251bb24cd7` | 24 | 131×56 | `platform`; `language`; `direction` down · up · left · right | `↪ title#603:7` text = "{tooltip_Title}"; `content#603:12` text = "{tooltip_Content}"; `title#603:17` bool = true |

- Library: "Tooltips are containers that temporarily display short, contextual text. They are
  typically activated when a user hovers over an icon or other trigger."

## scrollbar
Page [665:1086](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=665-1086) · docs frame [1395:14823](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-14823)

| Set | Key | v | Size | Variants |
|---|---|---|---|---|
| `scrollbar` [665:1103](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=665-1103) | `5ae01d187fd8e8199bd535925d45176884e0d90b` | 24 | 8×234 | `state` default · middle · end; `on_white_background` yes · no; `size` default · small; `position` vertical · horizontal |
| `handle` [665:1096](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=665-1096) | `3d664e2856d6fbc3c05088bc4746be0c6e422c3a` | 6 | 4×64 | `state` default · hover · press; `position` vertical · horizontal |

- Library: no usage text on the page.
- Use: the horizontal scrollbar under wide tables (the scrolling part of the table).
- The Draft file's assigned list uses a `scrollbar` whose key is `08d177f0e3c20df2c1f4017d8d9ed7100f22540a`,
  not this set's key. TODO: check whether that copy is out of date.

## breadcrumbs
Page [842:2796](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2796) · docs frame [1907:17562](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-17562)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `breadcrumbs` [1907:17642](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-17642) | `852838ba8cc970e4ea7b431724061e6d64a90a09` | 30 | 104×20 | `platform`; `language`; `type` 1_page · 2_pages · 3_pages · 4_pages · 5_pages | — |
| `item_breadcrumb` [1907:17581](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-17581) | `accb416a9872a27ca5b64817d241527e050b8c55` | 72 | 68×17 | `platform`; `language`; `state` default · hover · focus · press; `type` home · previous · current | `label#893:113` text = "{Page label}" |

- Library: "A breadcrumb is a type of contextual navigation that shows a user's position within the
  hierarchy of a site and allows them to navigate back through the site's levels."
- Use: above the page title, path = group / list / current page. Inside the `breadcrumbs` instance
  the items are layers `breadcrumb_first`, `breadcrumb_second`, …; set each item's `label#893:113`.

## avatar
Page [842:2797](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2797) · docs frame [1395:7908](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-7908)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `avatar` [968:5477](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=968-5477) | `ba0bbcc163d6d63e9c9ef47e6ec85def3c5e001f` | 22 | 36×36 | `state` default · hover · focus · press · disabled; `type` photo · initials; `size` default · small · big | `initials#968:6` text = "XX" |

- No `language` or `platform` axis.
- Library: "An avatar is a visual representation of a user or entity. We use a large avatar on
  profile pages (e.g. Account settings). The average avatar is used in tables (we treat this size as
  default). We use the small avatar in the top navigation and in {item_dropdown}."

## tag
Page [2278:14449](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2278-14449) · docs frame [2278:14903](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2278-14903)

| Set | Key | v | Size | Variants | Props |
|---|---|---|---|---|---|
| `Tag` [2278:14966](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2278-14966) | `d0f3a46458ba260e172bc28227cf55bdd07e3d6f` | 24 | 111×32 | `platform`; `language`; `state` default · hover · focus · press | `label#309:1` text = "{Label}"; `avatar#309:2` bool = true |

- Library: vertical gap between the tag and the dropdown **12px**; horizontal and vertical gap
  between items **12px**. Language and responsive variants: yes.
- The library spec places tags 12px below a dropdown. It has no usage text.
  TODO: project usage rule for tags.

## content_switcher
Page [2292:176](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2292-176) · docs frame [2292:198](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2292-198)

| Set | Key | v | Size | Variants |
|---|---|---|---|---|
| `content_switcher` [2292:322](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2292-322) | `c3ac92ce77e32e4db59b0401f31d693083f02bf5` | 72 | 76×37 | `platform`; `state` default · hover · focus · press; `selected` no · yes; `language`; `on_surface` no · yes |

- One instance = one segment. There is no text property, so edit the segment's text node directly.
- `on_surface` = yes: an unselected segment on a surface (grey) background. no: on a white background.
- Library: "Toggle between 2 or more content sections within the same space on the screen."
  Horizontal gap between items **16px**.
- Use: earlier, for choosing between two methods (e.g. الإسناد بالفلاتر / الإسناد بنوع التقييم), at
  the 728 fields width in form cards, right-aligned. **Replaced** by option tiles (`radio_button`,
  item=yes): Screen Template Create 02, and decision 2026-12-14.
