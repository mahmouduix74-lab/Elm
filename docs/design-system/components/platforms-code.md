# Components — Platforms Code (fallback only)

Part of the design-system docs (index: `docs/design-system.md`). Read from
[Components Library - Platforms Code](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-)
(`cZXDsF3BRrphNjZITO2Xv8`) on 2026-12-09.

**Use a component from here only when Nusuk Masar has nothing for the need** (core rule). Before
using one, check the Nusuk Masar inventory in the index; for example Nusuk Masar already has
button, input, dropdown, tabs, table, modal, pagination, stepper, date picker and tooltip.

- 52 component pages (under "❖ COMPONENTS" and "❖ UI Shell"), **104 public component sets**
  (plus 34 hidden sets whose names start with "." or "_", which are building blocks; don't use them).
- Bilingual text is set through separate EN / AR text properties, and most sets have an `RTL`
  variant axis: always use `RTL` = True with the AR text.
- Variant lists below are cut at 12 values ("…+n" = n more).
- `v` is the set's variant count. "Other props" lists up to 8 non-variant properties (T text,
  B boolean, I instance swap; "…" = more).

### Known uses in our project
- **Skeleton** (loading states; the Definition of Done asks for a loading state where data is
  fetched): Nusuk Masar has no skeleton. TODO: confirm with the team that Platforms Code `Skeleton`
  is the one to use.
- **Accordion** (`91f48eda23bedd07bf6a2f529a02913e0585bd7b`) was listed in the earlier doc as a
  fallback.

---

## Get Started
Page [16026:49769](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=16026-49769)

No component sets on this page.

## Accordions
Page [816:699](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=816-699)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Accordion` [1147:60874](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1147-60874) | `91f48eda23bedd07bf6a2f529a02913e0585bd7b` | 240 | RTL False · True; Size Large · Medium · Small; Icon alignment Leading · Trailing; State Default · Hovered · Pressed · Focused · Disabled; Expanded False · True; Flush False · True | Title EN:T,Title AR:T |
| `Accordion list` [1188:65307](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1188-65307) | `c6be05bb501a3686eba15e8351f54f9dae0b17a3` | 2 | RTL False · True | — |

## Avatar
Page [5699:53513](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5699-53513)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Avatar` [5699:53529](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5699-53529) | `bd5c5a13705ac53c9d467ebb8aae7e5187dd3e45` | 42 | Type Image · Initials · Icon; Square False · True; Size 24px · 32px · 40px · 48px · 64px · 80px · 120px | Border:B,Text EN:T,🔁 Swap Icon:I |
| `Avatar Group` [5699:53727](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5699-53727) | `5430f3ea2c0a173a0c0aa4628dacd0179dc79616` | 2 | Stacked True · False | — |

## Breadcrumb
Page [820:20369](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=820-20369) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Breadcrumb` [5698:2597](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-2597) | `022171ee23fe2089480e617d79678a779ea5d964` | 10 | RTL False · True; Levels 2 · 3 · 4 · 5 · >5 | — |

## Buttons
Page [1:1183](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1-1183)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Button` [407:510376](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=407-510376) | `71dcd4e72014f07308f2100796583c9c05fe1246` | 1344 | RTL False · True; Size Large · Medium · Small; State Default · Hovered · Pressed · Selected · Focused · Disabled; Style Primary · Neutral · Secondary-Solid · Secondary-Outline · Subtle · Transparent; Destructive no · yes; Icon only False · True; On-color False · True | Trail icon:B,Text EN:T,Text AR:T,Lead Icon:B,🔁 Swap Trail Icon:I,🔁 Swap Lead Icon:I |
| `Button-menu` [411:4377](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=411-4377) | `08029bf017ffbd5bf4b485b19b22e2004e1bf7cf` | 432 | RTL False · True; Size Large · Medium · Small; State Default · Hovered · Pressed · Selected · Focused · Disabled; Style Primary · Neutral · Secondary-Solid · Secondary-Outline · Subtle · Transparent; Icon only False · True | 🔁 Swap Lead icon:I,Lead icon:B,Text EN:T,Text AR:T |
| `Button-Close` [2763:420129](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2763-420129) | `ba9192a08957b358af9793e99f6ebdfe3ebfe068` | 32 | Size Small · Medium · Large · x Small; State Default · Hovered · Pressed · Focused; On-color False · True | — |

## Card
Page [8940:22264](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8940-22264)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Card` [8940:26519](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8940-26519) | `78e94fdcdf8e43e6b5f859d7ecbf1598c3bacd01` | 102 | RTL no · yes; Type Default · Expanded · Selectable; State Default · Hover · Focused · Disabled · Default (Expanded) · Hover (Expanded) · Focused (Expanded) · Disabled (Expanded) · Default (Selected) · Hover (Selected) · Focused (Selected) · Disabled (Selected); Effect With Sahdow · No Shadow · Stroke | Secondary Action:B,Show Tags:B,Show Rating:B,Description AR:T,Title AR:T,Featured icon:B,Show Title:B,Title EN:T,… |

## Chart
Page [11467:137519](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-137519) · hidden sets: 9

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Pie Chart` [11467:137671](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-137671) | `c6d8b927e84c913516881a219e0c1472267b075a` | 48 | RTL No · Yes; Pie Chart Series 1 · Series 2 · Series3 · Series 4 · Series 5 · Series 6; Hole False · True; Style Color Brand · Color | Show Data:B |
| `Line Chart` [11467:138097](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-138097) | `df4c803be39903ccf3f5be935798be6e50109bfd` | 2 | RTL False · True | Show _X-axis label:B,Show _Y-axis label:B,Show _Legend:B,Show Content:B |
| `Bar Chart` [11467:138116](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-138116) | `5e802e28a1f34582203a137a717b61134fa7955b` | 2 | RTL True · False | Show _Legend:B,Show _X-axis label:B,Show _Y-axis label:B |

## Checkbox
Page [954:11220](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=954-11220) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Checkbox` [5894:19766](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5894-19766) | `c1e92d737fe0f16abc74e78845dd9d6024c21e9b` | 108 | Checked True · False; Indeterminate False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Size Medium · Small · x Small; Style Primary · Neutral | — |
| `Checkbox Label` [5894:20227](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5894-20227) | `2a061386670e7de8c9f07d655ca8643f7cb33f68` | 2 | RTL True · False | Helper Text:B,Alert message:B,Label EN:T,Helper Text EN:T,Alert Message EN:T,Label AR:T,Helper Text AR:T,Alert Message AR:T,… |

## Carousel
Page [11467:140489](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140489)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Carousel` [11467:140509](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140509) | `2318bdff1f9298db13b9dceb5bb5585d9142a354` | 3 | Style Arrows · Dots · Dots Only | 🔁 Content Swap:I |
| `Carousel Controls` [11467:140530](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140530) | `f103e814fbfbf372145f9590d174d6822b005241` | 6 | Selected False · True; Size Large · Mideum · Small | — |
| `Carousel Arrows` [11467:140543](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140543) | `8c8e1e1a40111f3cb93e30129706daeb30f4f206` | 60 | Direction Right · Left; State Hovered · Pressed · Focused · Disabled · Default; Style Primary · Subtle; Size Large · Medium · Small; Icon only False · True | — |

## Content Switcher
Page [8330:33094](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8330-33094) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Content Switcher` [8421:71014](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8421-71014) | `6ce103e0cce7e90dcd4eeda782c0c8adfee969d5` | 12 | RTL False · True; OnColor False · True; Size Small · Medium · Large | 3rd Item:B,2nd item:B |

## Chip
Page [11467:140894](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140894)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Chip` [11467:140926](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-140926) | `909737da1ee709d106bd93a120733212bbbebfd5` | 288 | RTL False · True; State Default · Hovered · Pressed · Selected · Focused · Disabled; Style Primary · Neutral; Size Large · Medium · Small; Rounded True · False; On-color False · True | Text EN:T,🔁 Swap Lead Icon:I,🔁 Swap Trail Icon:I,Show Lead Icon:B,Show Trail Icon:B,Text AR:T |

## Code Snippet
Page [11467:143298](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-143298)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Code Snippet` [11467:148576](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-148576) | `77520d98fbec66b2edb4860a33393dbed821411d` | 2 | Type Multi-Line · Single-Line | Show Sidebar:B,Show Tab List:B,Show Button:B |

## Date Picker
Page [5822:2](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5822-2) · hidden sets: 2

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Date cell` [5928:1820](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5928-1820) | `e0f89017ed88019490d8c661f52a862a8fc71fe9` | 41 | Selected False · True; Today False · True; Nex/Prev False · True; State Default · Hovered · Pressed · Focused · Disabled; Null False · True | Range-left:B,Range-right:B,Extra-left:B,Extra-right:B,Mid-Range:B,Date:T,Secondary Date:T,2ndry Date:B |
| `Date Picker` [5928:2080](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5928-2080) | `6ba2df9a1c1351a5facf9b0f91b58f98f3b51e76` | 6 | RTL False · True; Range True · False; Picker True · False | Quick options:B,Submit button:B,Dual-month view:B,Input field:B,Dropdown:B,Show hint:B |

## Digital Stamp
Page [11467:153024](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-153024) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Digital Stamp` [11467:153488](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-153488) | `3ea85c5e02a37344b1fcf47f8726e6e0c33e5b0e` | 4 | RTL Yes · No; Opened yes · no | — |

## Dropdown Input
Page [18:0](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=18-0)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Dropdown List Item` [3262:27949](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=3262-27949) | `c3d2b97672d289c533f062584046337277023b68` | 22 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled; Type Single Select · Multi Select · Group label | Selected:B,Text EN:T,Divider:B,Text AR:T |
| `Dropdown Input` [3534:49934](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=3534-49934) | `80ada70a36725a340a4a53cc6e26020d9ff3a6b6` | 288 | RTL False · True; Size Large · Medium; Filled False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Error False · True; Style Default · Filled lighter · Filled darker | Scroll Bar:B,Multi-section:B,Icon:B,Clear:B,Type Cursor:B,Show label:B,Leading icon:I,Helper Text AR:T,… |

## Divider
Page [11467:154151](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-154151)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Divider` [11467:154154](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-154154) | `cb902b902398f16cd462fa464d9499afec42ae95` | 8 | Color Neutral · Alpha-white · White · Primary; Line Type Horizontal · Vertical | — |

## File upload
Page [856:31729](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=856-31729) · hidden sets: 2

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `File Upload / Multiple` [5698:34529](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-34529) | `8e7066f5dded2f92dc6c7be33b6256e086b59931` | 2 | RTL no · yes | File 2:B,File 3:B,Uploaded:B |
| `File Upload / Single` [9211:16211](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9211-16211) | `5dfcd31f84540a474e7e0d1540410f83ed450984` | 6 | RTL True · False; State Default · Disabled · Uploaded | Show Helper Text:B,Helper Text :T |

## Floating Button
Page [11467:154191](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-154191)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Floating Button` [11467:154196](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-154196) | `0f6d75529c91db909c83034cc33bdc2613edea0b` | 288 | RTL False · True; State Default · Pressed · Selected · Disabled · Foucsed · Hovered; Style Primary-Brand · Primary- Neutral · Secondary-Solid; Icon only False · True; Size Large · Small; On color Yes · No | 🔁 Lead Icon:I,Text AR:T,Text EN:T |

## Filtration
Page [11467:155560](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-155560) · hidden sets: 3

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Filtration` [11467:191330](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-191330) | `159caaa5cd83c26df58907aca246c987f448b8c8` | 20 | RTL Yes · No; Open Yes · No; Result Yes · No; Placement Center · Right · Left | Show Results:B |

## Inline Alert
Page [1730:46041](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1730-46041)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Inline Alert` [1730:46048](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1730-46048) | `4af87cf256db628dcd47662acb3a4abcb1396437` | 40 | RTL False · True; Type Neutral · Info · Destructive · Warning · Success; Background Color White · Color; Mobile False · True | Actions:B,Helper text:B,Close Button:B,Lead Text EN:T,Helper Text EN:T,Lead Text AR:T,Helper Text AR:T,Secondary Action:B |

## Link
Page [2486:33110](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2486-33110)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Link` [2508:25804](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2508-25804) | `a328b1bebbe40772be650e0a835c01ab5c450e74` | 144 | RTL False · True; State Default · Hovered · Pressed · Focused · Visited · Disabled; Style Primary · Neutral · On-color; Size Medium · Small; Inline False · True | Link Text EN:T,Link Text AR:T,Icon:B,🔁 Swap Icon:I |

## List
Page [7848:2246](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=7848-2246)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `List` [7850:3506](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=7850-3506) | `3fdbd4ac12871727b6d6167b237399ef706cc8ab` | 18 | RTL yes · no; Style Primary · Neutral · On-color; Type Ordered List · Unordered · With Icon | — |
| `List item` [7850:3463](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=7850-3463) | `58843ca8595f512dc5c85623dd0ed22c58bd976c` | 36 | RTL no · yes; Type Ordered · Unordered · With Icon; Level One · Two; Style Primary · Neutral · On-Color | Item text - EN:T,Item Number:T,Item Letter - EN:T,Item Letter - AR:T,Item text - AR:T,Icon:I |

## Loading
Page [5698:11129](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-11129)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Loading` [5698:11136](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-11136) | `a3b236619b81554ef4f24c05622cfe418418aa87` | 84 | Size xx Small · x Small · Small · Medium · Large · x Large · xx Large; Style Primary · Neutral · On-Color; Indicator 1 · 2 · 3 · 4 | — |

## Modals
Page [172:4293](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=172-4293) · hidden sets: 4

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Modal` [1823:27452](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1823-27452) | `0b24df4ee749e74f0f8be085996d02ee9cb0b103` | 4 | RTL False · True; Mobile False · True | — |

## Menu
Page [5822:20153](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5822-20153)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Menu list item` [5822:20178](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5822-20178) | `48f9b58fb343e5a134b527728925b3a4f3571e1e` | 60 | RTL False · True; Trail element None · Text · Button · Tag · Switch · Icon; State Default · Hovered · Pressed · Focused · Disabled | Lead Icon:B,🔁 Swap Lead icon:I,Show Trail Text:B,Label EN:T,Trail Text:T,🔁 Swap Trail Icon:I,Label AR:T |
| `Menu` [5995:7640](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5995-7640) | `87b00442fbed76fa27065e3550011f43f0bf073a` | 2 | RTL False · True | — |

## Notification
Page [2573:18301](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2573-18301)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Notification` [2551:52916](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2551-52916) | `bd7779a03737b08b1f0391a72d193c41913bf85f` | 10 | RTL False · True; Style Neutral · Critical · Warning · Success · Info | Lead Text:B,Link:B,Dismissible:B,Icon:B,Button:B,Helper Text EN:T,Lead Text EN:T,Lead Text AR:T,… |

## Notification Toast
Page [8680:37365](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8680-37365)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Notification Toast` [8680:37527](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8680-37527) | `13935c789c467677051eba4fbdfeaa1bbd006ba2` | 20 | RTL True · False; Type Neutral · Info · Critical/Error · Warning · Success; Mobile False · True | Actions:B,Helper Text:B,Close Button:B,Lead Text EN:T,Helper Text EN:T,Lead Text AR:T,Helper Text AR:T,Secondary Action:B |

## Number Input
Page [11467:247048](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-247048)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Input Prefix-Suffix` [11467:247051](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-247051) | `0462bd863ab93f6ce9da721d1d8ddcae149dedbb` | 48 | Type Plus · Minus; State Default · Hovered · Pressed · Selected · Focused · Disabled; Style Solid · Subtle; Size Large · Medium | — |
| `Number Input` [11467:247148](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-247148) | `00d23121ee722a3e4ff79c019496e99f983c49ac` | 288 | RTL False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Filled False · True; Error False · True; Size Large · Medium; Style Default · Filled lighter · Filled darker | 🔁 Swap Helper Icon:I,Prefix:B,Suffix:B,Text:T,Show label:B,Show Helper Text:B,Helper Text Eng:T,Helper text AR:T |

## Pagination
Page [225:7288](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=225-7288) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Pagination` [7936:8133](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=7936-8133) | `52b88b57e9d29ae52bb4489645dae5d3ca7eef7b` | 6 | RTL False · True; Size Small · Meduim · Large | — |

## Progress Bar
Page [11467:253797](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-253797)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Circular Progress Bar` [11467:253801](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-253801) | `b1a2f2d4a02703029262f8039a0f2aa4b65f8d4f` | 40 | RTL No · Yes; Size 200px · 160px · 120px · 80px · 64px; Style Primary · Neutral · Success · Error | Text EN:T,Percentage:T,Show Text:B,Text AR:T |
| `Progress Bar` [11467:254016](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-254016) | `d92c7649e4624595c9dda56a9fe03d6b1651934d` | 48 | RTL No · Yes; Size Small · Medium · Large; Style Primary · Neutral; Percentage 20% · 50% · 100% - Success · 0% - Error; Error Yes · No; Success Yes · No | Helper Text:B,Show label:B |

## Progress indicator
Page [5515:23355](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5515-23355) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Progress Indicator` [5522:8665](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5522-8665) | `f5c639dd92b07df049433405cb8fbb8c9998a816` | 40 | RTL no · yes; Alignment Horizontal · Vertical; State Current · Completed · Upcomming; Hover no · yes; Focused no · yes | Next Step:B,Show Step Name:B,Show Description:B,Step Name AR:T,Step Name EN:T,Step Description Eng:T,Step description AR:T |

## Quote
Page [11467:254718](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-254718)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Quote` [11467:254919](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-254919) | `c7d4f1f41d255c52b477cfa413b1dd83e110224e` | 8 | RTL No · Yes; Size Small · Large; White Background No · Yes | Quote Title AR:T,Quote Description AR:T,Author Name AR:T,Author Title AR:T,Show Quote Title:B,Show Description:B,Show Author Details:B,Show Avatar:B,… |

## Radio
Page [22542:145](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=22542-145) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Radio` [22542:150](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=22542-150) | `9332b359b1d20d17a481f7ffeee003841eb62fcc` | 24 | State Default · Hovered · Pressed · Focused · Read-only · Disabled; Style Primary · Neutral; Selected False · True | — |
| `Radio Label` [22542:255](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=22542-255) | `0c6e28f6fb8bd6debd4065bde9c4e277f7ba1fd8` | 2 | RTL True · False | Helper Text:B,Alert Message:B,Label EN:T,Helper Text EN:T,Alert Message EN:T,Label AR:T,Helper Text AR:T,Alert Message AR:T,… |

## Rating
Page [8386:52465](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8386-52465) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Rating` [8386:57444](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8386-57444) | `974fda291d4b38b7089be495b6fa990d8bd4971f` | 6 | Size Large · Meduim · Small; Brand yes · No | — |

## Radial Stepper
Page [11467:255079](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-255079)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Radial Stepper` [11467:255097](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-255097) | `a08a0b20dfa900ac4388aa52c649630dbdb8c225` | 30 | RTL False · True; Size 120px · 40px · 48px · 64px · 80px; Style Primary · Neutral; On-Color True · False | Show Step Name:B,Show Description:B,Step Description EN:T,Step Description AR:T,Step Name EN:T,Step Name AR:T,Show Pre Step:B,Show Next Step:B,… |
| `Circular Stepper` [11467:255308](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-255308) | `03f560b2f098f43dde029563932b048bd0883890` | 120 | RTL No · Yes; Style Primary · Neutral · On-Color; Indicator 1 of 4 · 2 of 4 · 3 of 4 · 4 of 4; Size 40px · 48px · 64px · 80px · 120px |  Text Step 4 EN:T,Show Text:B,Text Step 1 EN:T,Text Step 2 EN:T,Text Step 3 EN:T,Text Step 1 AR:T,Text Step 2 AR:T,Text Step 3 AR:T,… |

## Skeleton
Page [11467:255899](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-255899) · hidden sets: 4

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Skeleton Component ` [11467:255932](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-255932) | `fc1661bcdb6b270e46b595b6ea58fe80b5019798` | 5 | Type Image Button and Text · Icon and List · Image Content and Button · Chart and Content · Image Profile Content and Button | — |
| `Skeleton Square` [11467:256017](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256017) | `068ea792e1f885969c0b73a351c9621772deb3a2` | 7 | Size 240px · 170px · 120px · 80px · 64px · 48px · 24px | — |
| `Skeleton Rectangle` [11467:256032](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256032) | `c81afe2c379fbfdd065661047cbf1960b2b75053` | 6 | Size Large · Medium · Small; width Long · Short | — |
| `Skeleton Circle` [11467:256045](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256045) | `5b4785a668d5686b9623ad9766101d5e5f82a151` | 7 | Size 240px · 170px · 120px · 80px · 64px · 48px · 24px | — |
| `Skeleton Line` [11467:256060](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256060) | `1581bcea08e6a66a3bef5456180259364af2fe63` | 2 | Size Large · Small | — |

## Switch
Page [5403:403539](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5403-403539)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Switch` [5403:403565](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5403-403565) | `944a15e402551d5d969b29b88fa4a7c81927f1f3` | 20 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled; On False · True | Icon:B |
| `Switch Label` [5422:406913](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5422-406913) | `76e2896ec515904c59e607d99ec883a78b45000e` | 4 | RTL True · False; Trail switch False · True | Helper Text:B,Alert message:B,Label EN:T,Helper Text EN:T,Alert Message EN:T,Label AR:T,Helper Text AR:T,Alert Message AR:T |

## Structured List
Page [8818:451](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=8818-451)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Structured List Header Cell` [9192:5451](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9192-5451) | `be888fc322dd784ecea8455454887cf75e3d22a0` | 2 | RTL No · Yes | Column divider:B,Lable:T,Icon:B,Help Icon:B,Row Divider:B |
| `Structured List Row Cell` [9192:5705](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9192-5705) | `c7fba5e8b6408116a267173f4f66df3468ba47b2` | 36 | RTL No · Yes; State Default · Default (Selectable) · Hovered (Selectable) · Focused (Selectable) · Disabled (Selectable); Compact No · Yes; Selectable No · Yes; Selected No · Yes | Column Divider:B,Lable:T,Row Divider:B |
| `Structured List Header` [9261:6628](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9261-6628) | `7ad83dfe18047a2ab63e808ab0219a28d58595c8` | 2 | RTL No · Yes | — |
| `Structured List Row` [9261:6903](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9261-6903) | `77c4f00dae9ad06f0488f1dfc42c64e65d62bf9d` | 4 | RTL No · Yes; Compact No · Yes | — |
| `Structured List` [9261:7435](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=9261-7435) | `0abfe5560b8b6bc6575b697b2c52ef0a5a1c1bac` | 32 | Compact No · Yes; Contained No · Yes; Row divider Yes · No; Col divider Yes · No; Selectable No · Yes | — |

## Slider
Page [11467:256213](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256213)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Slider` [11467:256215](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256215) | `07b86207ec159f0f3dae14ab8ed14a9c11d17994` | 24 | Size Small · Medium; Persentage 0 · 20 · 50 · 100 · 0 - 50 · 20 - 70; Range No · Yes; RTL No · Yes | Show Lable:B,Show Helper Text:B,Helper Text:B |

## Search Box
Page [11467:256611](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256611)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Search Box` [11467:256613](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-256613) | `ba50b209943db27c37f1c3cc2ce9ac16c6b7cc4b` | 144 | RTL False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Filled False · True; Size Medium · Large; Style Default · Filled lighter · Filled darker | Icon:B,🔁 Swap Helper Icon:I,Text ENG:T,Text AR:T,Show label:B,Show Helper Text:B,Helper Text Eng:T,Helper text AR:T,… |
| `Trailing Icon` [11467:258498](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-258498) | `316e136971450267b74e0d600fa1e2e16e86dbd7` | 2 | Open True · False | Swap Icon:I |

## Slideout Menu
Page [11467:261610](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-261610)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Slideout Menu` [11467:261677](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-261677) | `1d6e6485e80611a642473d9b9737f2dee225e31a` | 8 | RTL False · True; Background Color White · Gray; Style Default · Custom Style | Nav Header:B,Scroll Bar:B,Border:B,Swap Custom Content:I,Show Divider:B,Show Actions:B |
| `Slideout Menu Header` [11467:261874](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-261874) | `7679b96eaa93ae91bee312aac2a98233305ec0d8` | 2 | RTL True · False | Show Featured icon:B,Title Text:T,Description Text:T,Show Divider:B,Title AR:T,Description AR:T,Show Description:B |

## Table
Page [5698:36892](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-36892)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Table Row Cell` [5698:40125](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-40125) | `8bb62a5476545d8fc733c662d3611c21a7458cc5` | 44 | RTL False · True; Type Default · Link · Actions · Input field · Badge · Status · Avatar/Image · Checkbox · Switch · Feedback icon · Custom; Compact False · True | Column Divider:B,Helper Text:B,Avatar/image:B,2nd action:B,3rd action:B,Lead Text EN:T,Helper text:T,Lead Text AR:T,… |
| `Table Header Cell` [5698:40230](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-40230) | `1d1566025cf49687abac4c0a9de8c12dd9fc12e2` | 12 | RTL False · True; Type Default · Actions · Checkbox · Custom · Icon · Filler | Column Divider:B,Label EN:T,Icon:B,🔁 Swap Icon:I,Sort:B,Help Icon:B,Filter:B,Label AR:T,… |
| `Table Header Cell - Sort` [5698:40813](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-40813) | `853874e37f2abb7bce1489688a9b58c290ea28b5` | 15 | State Default · Hovered · Pressed · Focused · Disabled; Sort Off · Down · Up | — |
| `Table Header Cell - Filter` [5894:21746](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5894-21746) | `e3b5c3c183ed787af926bc8e0aeb487e0d139f85` | 10 | State Default · Hovered · Pressed · Focused · Disabled; Active False · True | — |
| `Table Row` [5698:40844](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-40844) | `5ab7b9a6d8c03388d34062c9bbd5dd2e8a8b1fb0` | 4 | RTL True · False; Compact True · False | Alt-bg:B,Hovered:B,Selected:B,Row Divider:B |
| `Table` [5698:40875](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-40875) | `4e46413d49ac9cb9f391bd5b8089fbf6b60c08c4` | 16 | RTL False · True; Alternating rows True · False; Compact False · True; Contained False · True | — |
| `Table Header` [5898:27389](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5898-27389) | `8ca4102e49d64a04f9c31ee1bbd1e5104f93313e` | 2 | RTL True · False | — |

## Tabs
Page [43:0](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=43-0)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Horizontal Tab` [417:98153](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=417-98153) | `258ba4185071db7b15c66387f95948c7cd7736d4` | 64 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled · Closed · Open; Size Small · Medium · Large; Selected False · True; More Tab Yes · No | Icon:B,Text AR:T,Text EN:T,🔁 Swap Icon:I |
| `Vertical Tab` [418:99793](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=418-99793) | `ae38ae3933a38de921bbb1b4deb81f76451e6331` | 60 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled; Size Small · Medium · Large; Selected True · False | Icon:B,Text AR:T,Text EN:T,🔁 Swap Icon:I |
| `Horizontal Tab List` [418:99386](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=418-99386) | `09b9c1981e1a6d32239ffe47104a43b7964f83ed` | 10 | RTL True · False; Size Small · Medium · Large; Tab Icons True · False; Flush True · False | Divider:B |
| `Vertical Tab List` [418:100259](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=418-100259) | `21646b04a9a0460e4eb1d3bd61013efb59518fa4` | 12 | RTL True · False; Size Small · Medium · Large; Tab Icons False · True | — |

## Tags
Page [12:539](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=12-539)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Tag` [421:110968](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=421-110968) | `aaa0b16b59668dfd8458872f2214160073f1229d` | 288 | RTL False · True; Size Medium · Small · x Small; Style Neutral · Success · Info · Warning · Error · On-Color; Outline False · True; Rounded False · True; Icon only True · False | 🔁 Swap Lead Icon:I,Lead icon:B,Trail icon:B,Label EN:T,Label AR:T,🔁 Swap Trail Icon:I |
| `Status Tag` [5698:52957](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5698-52957) | `9d83f8084ba24444400072cd9381188b3134e77d` | 90 | RTL False · True; Style Neutral · Green · Blue · Yellow · Red; Status Inverted · Subtle · Ghost; Size Small · x Small · Medium | Label EN:T,Label AR:T |

## Text input
Page [954:19434](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=954-19434) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Text Input` [3149:54894](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=3149-54894) | `834ce477480035bba9af8aab12af28a109fe91a8` | 288 | RTL False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Filled False · True; Error False · True; Size Large · Medium; Style Default · Filled lighter · Filled darker | Icon:B,🔁 Swap Helper Icon:I,Prefix:B,Suffix:B,Text ENG:T,Text AR:T,Show label:B,Show Helper Text:B,… |
| `Label` [3135:48747](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=3135-48747) | `bbaa3948b545938e6a91222718395792b1291573` | 16 | RTL False · True; Type Regular (Default) · Semibold; Size Medium · Large; Disabled False · True | Text AR:T,Required:B,Text:T |

## Textarea
Page [954:20490](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=954-20490) · hidden sets: 1

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Textarea` [5462:417368](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5462-417368) | `9b4ffd802f64a45ce985ccb98ab0c10c4d772cdf` | 144 | RTL False · True; State Default · Hovered · Pressed · Focused · Read-only · Disabled; Filled False · True; Error False · True; Style Default · Filled lighter · Filled darker | Scroll Bar:B,Resize:B,Show label:B,Show Helper Text:B,🔁 Swap Icon:I |

## Tooltip
Page [5286:30929](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5286-30929)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Tooltip` [5666:4260](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5666-4260) | `6075389bf9581a8e2c7642657a20a8e978b5f2fa` | 52 | RTL False · True; Inverted True · False; Beak placement None · Top · Bottom · Left · Right; Beak Alignment Start · Center · End | Title EN:T,Content EN:T,Title:B,Icon:B,Title AR:T,Content AR:T |
| `Help Icon` [5666:4465](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5666-4465) | `a0f21d98d5318942088f24f2d16bcbb27f59fa54` | 24 | Open False · True; Placement Top · Bottom · Left · Right; Alignment Start · Center · End | — |

## UI Shell - Nav Header
Page [429:130167](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=429-130167)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Header Sub-menu Item` [430:138839](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=430-138839) | `ae7c9d986c0e592623982406f0783018310e54c0` | 16 | RTL True · False; State Default · Hovered · Pressed · Focused; On-color False · True | Icon:B,Helper Text:B,Lead Text EN:T,Helper Text EN:T,Lead Text AR:T,Helper Text AR:T,Tag:B |
| `Header Menu Item` [430:151460](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=430-151460) | `62265e5b117e82e2d9896d5f6c9f625f7f9eb33b` | 20 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled; Selected True · False | Icon:B,🔁 Swap Icon:I,Text AR:T,Text EN:T,Sub-menu:B,Chevron up/down:I |
| `Header Action` [431:158952](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=431-158952) | `c881e79e06449f786afd71302246826755508f03` | 60 | RTL True · False; State Default · Hovered · Pressed · Focused · Disabled; Selected True · False; Icon position Inline · Top; Icon only False · True | Icon:B,🔁 Swap Icon:I,Text AR:T,Text EN:T |
| `Item Icon` [430:138699](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=430-138699) | `eacc3b3245c4a45b832d18d77d69d2bac3d3fdc9` | 4 | Contained True · False; On-color True · False | 🔁 Swap icon:I |
| `Nav Header` [432:163049](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=432-163049) | `0894716fd7327df71d534b86bc821b1ba5df6747` | 8 | RTL True · False; Breakpoint <600 · 600>960 · >960; Full-width True · False | Menu items:B,Actions:B,LOGO:I |
| `Header Menu` [519:284536](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=519-284536) | `7d5e8676c6552f01d81510fc13719a1b004765da` | 8 | Opened True · False; State Default · Hovered · Pressed · Focused | — |
| `Nav Header Sub-Menu` [5209:55169](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5209-55169) | `6eb09408850443190754aae1bb23e0e75b32dd05` | 24 | RTL False · True; Full width True · False; Background Default · Dark green; Link style Text only · Simple icon · Boxed icon | 2nd col:B,3rd col:B,4th col:B |
| `Logo Placeholder` [13518:53065](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=13518-53065) | `ef464216530f98b77651f0c50efaf8318bba13e9` | 12 | RTL True · False; Size Large · Medium · Small; Logo Position Side · Top | — |
| `Gov_Logo` [14081:171136](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=14081-171136) | `8cf5bcfaa1110917630228010269f2c0947a861e` | 34 | Logo Name Human Resources and Social Development EN · Ministry of Sports 2 · Ehsan · Sakni · Etimad · Senaei · Seha · National Events Center · Nusuk · Ministry of Transport and Logistic Services · Naama · Ministry of Investment · …+22 | — |

## UI Shell - Nav Drawer
Page [530:295832](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=530-295832)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Nav Drawer Item` [538:296381](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=538-296381) | `bc208a3fdf416d8e60f72cd134db0722435cb7d6` | 90 | RTL True · False; State Default · Hovered · Pressed · Focused · Selected · Disabled; Type Link · Parent (Sub-menu) · Divider; On Color True · False; Level Level 2 · Level 1; Expanded True · False | Icon:B,External Link:B,Text EN:T,🔁 Swap Icon:I,Text AR:T,Badge:B |
| `Nav Drawer` [1679:30950](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=1679-30950) | `893c5343afc982eefcf7804d500f1876e5915244` | 12 | RTL True · False; Background Color Green · White · Gray; Overlay True · False | Nav Header:B,Scroll Bar:B,Border:B,Swap Custom Content:I,Custom Content:B |
| `Nav Drawer Header` [15650:43158](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=15650-43158) | `97249445662062ca3ab87747916109bb1e0bcba6` | 4 | Background Green · Gray; RTL yes · no | Logo:B,Divider:B |

## UI Shell - Second Level Nav Header
Page [11467:262695](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-262695)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Second Nav Header` [11467:262701](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-262701) | `596d3eafc2b77503b1007541bec80d8366ef9ad6` | 4 | RTL No · Yes; Style Gray · Primary | Show Action 3:B,Show Divider:B,Show Item 3:B,Show Item 2:B,Show Content:B,Show Actions:B,Show Action 2:B,Show Action 4:B,… |
| `sub-header-Item` [11467:262754](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=11467-262754) | `091004db52daf2b42ff18ae7f9dd097d6fec27c1` | 4 | RTL Yes · No; Style Default · On-color | Swap icon :I,Text EN:T,Text AR:T |

## UI Shell - Table of Content
Page [2445:78507](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2445-78507)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `TOC Item` [2962:37761](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2962-37761) | `59bc76fa8f7b69212f4c38d03f651fbe72826588` | 48 | RTL True · False; State Default · Hovered · Pressed · Focused; Selected True · False; Level Level 1 (H2) · Level 2 (H3) · Level 3 (H4) | Text AR:T,Text EN:T |
| `TOC` [2962:38090](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=2962-38090) | `4a876aacbc92a713c88174915dc4b716d8b529e2` | 2 | RTL False · True | — |

## UI Shell - Footer
Page [4205:18569](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=4205-18569)

| Set | Key | v | Variants | Other props |
|---|---|---|---|---|
| `Footer` [5224:70939](https://www.figma.com/design/cZXDsF3BRrphNjZITO2Xv8/Components-Library---Platforms-Code--Community-?node-id=5224-70939) | `aa4c5b3fb7340692bb261138a456d93e88ca98eb` | 8 | RTL True · False; Background Color Default · Dark green; Breakpoint <600 · 600+ | Nav links:B |
