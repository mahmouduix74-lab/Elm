# Components — Molecules (Nusuk Masar)

Part of the design-system docs (index: `docs/design-system.md`). Read from the library file
`Vxmkyi3K26sQFnUeqMYhGe` on 2026-12-09. Entry format: see the top of `components/atoms.md`.
Always `language` = arabic and `platform` = desktop.

---

## button
Page [3:199](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-199) · docs frame [1395:7957](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-7957) · ready-to-copy [6283:4599](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6283-4599)

| Set | Key | v | Size |
|---|---|---|---|
| `button` [1395:13679](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-13679) | `f0dc37d77a9428ffe0036a4f17d676f091d0afce` | 180 | 181×56 |

- **Variants:** `language` english · arabic; `size` large · medium · small (rwd); `type` primary ·
  secondary · tertiary; `state` default · focus · hover · press · disabled; `single_icon` no · yes.
- **Props:** `label_ar#6299:0` text = "زر العنصر النائب" (Arabic label); `label#489:0` text =
  "{Button}" (English label); `first_icon#511:78` bool = true; `↪ first_icon#511:0` swap;
  `second_icon#511:91` bool = true; `↪ second_icon#511:26` swap.
- **Heights:** large 56 (some large variants are 60); medium 40; small (rwd) 34. Icon-only
  (`single_icon` = yes): 56×56 / 40×40 / 34×34. Minimum width: large 100 px, medium 80 px.
- Library: "A button triggers an event or action. They let users know what will happen next." "An
  icon-only button lets people take a common and recognizable action where space is limited." Small
  is "Small (RWD only)".
- Use: `primary` = main action (حفظ, حفظ التعديلات, إضافة …); `secondary` = previous (السابق);
  `tertiary` = cancel (إلغاء). Desktop uses `large` or `medium`, never `small (rwd)`. Hide the icons
  (`first_icon` / `second_icon` = false) unless the design needs them. In Arabic set `label_ar`, not
  `label`.
- Screen Templates (`screen-templates.md`) set the size and type per place:
  - Page create button and Details action bar: large.
  - Wizard footer: Next / Submit primary large; Previous and Save as draft tertiary.
  - Popups: medium (Invoice and Payment: one primary large Pay).
  - Details 08 upload: primary medium; template download: tertiary small.

## input
Page [3:200](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-200) · docs frame [1395:16526](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-16526) · ready-to-copy [1395:14873](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-14873)

| Set | Key | v | Size |
|---|---|---|---|
| `input` [88:391](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=88-391) | `75cbda2e60e1606d6540c8d524dbc980faf4c101` | 72 | 382×94 |
| `item_input` [1452:14616](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1452-14616) | `183e60a699807fb02071c5959742d45496d8916d` | 12 | 61×24 |
| `input_mobile` [240:921](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=240-921) | `d6eab4275713eb342d2fbf5ca19779723209fc33` | 6 | 382×73 |
| `phone input` (component) [618:1289](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=618-1289) | `816eb75e0db597495b44b2ccf2e31f49c3fad840` | — | 499×122 |

- **`input` variants:** `platform`; `language`; `state` default · hover · focus · active · error ·
  disabled; `filled` no · yes.
- **`input` props:**
  - Label: `↪ label#97:0` text = "{Input label}"; `label#1232:0` bool = true; `label_icon#97:357`
    bool = true; `↪ label_icon#134:511` swap.
  - Value: `text#97:333` text = "{Input field text}"; `placeholder_text#137:540` text =
    "{Placeholder text}".
  - Required / optional: `mandatory#33916:0` bool = true (shows *); `optional#137:564` bool = false
    (shows "(اختياري)").
  - Hint and helper: `hint#97:148` bool = true; `hint_icon#97:222` bool = true; `↪ hint_icon#134:523`
    swap; `helper_text#97:296` bool = true; `↪ helper_text#97:259` text = "Helper text".
  - Counter: `counter#441:0` bool = true; `↪ counter#97:185` text = "0/64".
  - Other: `first_icon#532:16` bool = true; `↪ first_icon#532:0` swap; `item#651:252` bool = true;
    `text_area#871:92` bool = false.
- `item_input`: `text#1029:12` text = "{Text}"; `↪ icon#1029:17` swap; `platform`; `language`;
  `type` text · icon.
- `input_mobile`: `State` default · disabled · active · filled · hover · locked; `Language` English
  only. It sits outside the main docs frame. TODO: confirm whether it is still in use.
- `phone input`: `show drop#618:0` bool = true. The page marks it "DRAFT (The final version is in the
  'Dropdown' tab.)", so use `phone_number_dropdown_field` (dropdown page) instead.
- Library: "Input groups allow users to quickly enter information within a form combining several
  components, such as an icon, or select element on either side of the text input." **"Disabled
  filled = readonly."**
- Use: in forms, fields sit in the two-column grid of the Create Example (fields area 708, fields 346,
  gap 16). Only required fields show *; optional ones show
  "(اختياري)". A date field is an `input` with the calendar-03 icon (Screen Template Popup 04). Read-only auto-filled fields use `state` = disabled + `filled` = yes. For a field
  error use `state` = error with helper text "الرجاء تعبئة الحقل المطلوب.".

## Text Area
Page [33415:9028](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33415-9028) · docs frame [33416:15790](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33416-15790)

| Set | Key | v | Size |
|---|---|---|---|
| `Text Area` [33415:1737](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33415-1737) | `73100570d40df7b73712cf5fb3efdbe5d765bab8` | 72 | 382×141 |

- **Variants:** same as `input` (`platform`; `language`; `state` default · hover · focus · active ·
  error · disabled; `filled` no · yes).
- **Props:** same names and IDs as `input`, except: `↪ label#97:0` = "{Text Area label}";
  `text#97:333` = "{Area text}"; `item#651:252` default false; mandatory is `mandatory#34054:0`.
- Library: "Text areas allow users to enter multi-line text, such as comments, descriptions, or
  messages. They support flexible input, resizing options, and can include helper text or character
  counters to guide users when writing longer content."

## dropdown
Page [113:3094](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=113-3094) · docs frame [1668:15438](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1668-15438) · ready-to-copy [1452:15045](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1452-15045), [3751:26422](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3751-26422)

| Set | Key | v | Size |
|---|---|---|---|
| `dropdown_field` [134:4306](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=134-4306) | `c596d6eb2fdf9a4a5b20dddd1b6ebd6157661bc9` | 72 | 286×74 |
| `dropdown` (field + open list) [134:5118](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=134-5118) | `97f9a18b6fd47efe79dc49456e97d4d40290b043` | 36 | 286×74 |
| `dropdown_item` [1043:5045](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1043-5045) | `44748c5cd0ff494c7156ebd97dfb7bfec7c0c7cb` | 48 | 286×46 |
| `item_dropdown_field` [1029:4919](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1029-4919) | `fda77cb94f410d6092f214739a9a0f1402fbd85b` | 4 | 8×8 |
| `item_status` [952:2224](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=952-2224) | `0b87dc257f6c2e035a264457841e01e6e286cd75` | 3 | 8×8 |
| `phone_number_dropdown_field` [3751:22417](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3751-22417) | `c867eedb811422c93d9ffa4cd5ff273908ea633a` | 84 | 332×74 |
| `phone_number_dropdown` [3751:23128](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3751-23128) | `dda42e0ea78fcb89a62e32ca0e3c9d798ef5bb42` | 12 | 332×74 |
| `item_phone_number_dropdown` [3751:22999](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3751-22999) | `cadf0794234d69d746ca331e73c6ca6252f72886` | 48 | 286×48 |
| `sufix_phone_number` (sic) [3751:22926](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3751-22926) | `9d0526e3af53c370677b531d5bf685bde1d64104` | 72 | 382×48 |

- **`dropdown_field`**
  - Variants: `platform`; `language`; `state` default · hover · focus · active · error · disabled;
    `filled` no · yes.
  - Props: `label#134:475` text = "{Dropdown label}"; `label_icon#134:481` bool = true;
    `↪ label_icon#134:535` swap; `item#134:483` bool = true; `text#134:485` text = "{Dropdown value}";
    `optional#137:583` bool = false; `mandatory#34003:0` bool = true; `helper_text#871:15` bool = true;
    `↪ helper_text#871:37` text = "Helper text"; `hint#871:26` bool = false; `hint_icon#871:48`
    bool = true; `↪ hint_icon#871:59` swap; `counter#871:70` bool = true; `↪ counter#871:81` text = "0/64".
- **`dropdown`**: `search#137:580` bool = false; `platform`; `language`; `label` yes · no; `expended`
  (sic) no · yes; `scrollbar` false · true.
- **`dropdown_item`**: `label#134:462` text = "{Item label}"; `checkbox#1043:37` bool = true;
  `item#1043:46` bool = false; `platform`; `language`; `state` default · hover · focus · press;
  `selected` no · yes.
- **`item_dropdown_field`**: `↪ icon#1029:25` swap; `type` avatar · flag · icon · status.
  **`item_status`**: `number` 1 · 2 · 3.
- **`phone_number_dropdown_field`**: `platform`; `language`; `state` default · hover · focus · active ·
  error · disabled · readonly; `filled`. Props as `dropdown_field` (same IDs for label, label_icon,
  optional, helper, hint, counter), plus `prefix#481:0` text = "+XXX"; mandatory is
  `mandatory#33958:0`.
- **`phone_number_dropdown`**: `expended` no · yes; `platform`; `language`.
- **`item_phone_number_dropdown`**: `label#134:462`; `prefix#481:25` text = "XXX"; `platform`;
  `language`; `state` default · hover · focus · press; `selected`.
- **`sufix_phone_number`**: `phone_number#97:333` text; `placeholder_text#137:540` text; `platform`;
  `language`; `state` default · hover · focus · active · error · disabled; `filled`.
- Library: "Dropdowns present users with a list or menu of options. Users can filter these options
  and select multiple options concurrently." Phone number dropdown: "Prefix drop-down lists present
  users with a list of options. Users can filter these options and select only one option at a time."
- Use: single and multi-select fields in forms (352 wide). A multi-select list is open `dropdown_item`s
  with `checkbox` = true. Add a first item "تحديد الكل…" only when the story asks for it.

## IBAN
Page [5154:4699](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-4699) · docs frame [5154:5471](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-5471) · ready-to-copy [5154:4704](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-4704)

| Set | Key | v | Size |
|---|---|---|---|
| `IBAN_number` [5154:5492](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-5492) | `352554191301c7c3795e9ac7a897231a9b4a532f` | 72 | 382×48 |
| `IBAN_number_dropdown_field` [5154:5565](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-5565) | `83eb7c73a595987d37a81d75eb7c3f8e29fad633` | 84 | 332×74 |
| `item_IBAN_number_dropdown` [5154:6074](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-6074) | `f1c72598363cd7e2b8df720531120e2aee1bea4d` | 48 | 286×48 |
| `IBAN_number_dropdown` [5154:6203](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5154-6203) | `9d2e5ee8d4c78b188c5cf026020466c17a0d0065` | 2 | 332×74 |

- `IBAN_number`: `iban_number#97:333` text = "{Input field text}"; `placeholder_text#137:540` text;
  `platform`; `language`; `state` default · hover · focus · active · error · disabled; `filled`.
- `IBAN_number_dropdown_field`: like `phone_number_dropdown_field`, with `country#481:0` text = "XX"
  instead of a prefix. It has **no `mandatory` property**. `state` includes readonly.
- `item_IBAN_number_dropdown`: `label#134:462`; `country#481:25` text = "XX"; `platform`; `language`;
  `state`; `selected`.
- `IBAN_number_dropdown`: `expended` no · yes only.
- Library: the description on the page is placeholder (lorem ipsum) text. Responsive note: "If you
  need the extended version of this component (with expanded dropdown and search …) for tablet or
  mobile platform, you need to change all smaller components (input search and list items) inside the
  component." Changelog 2025-01-08: the font for numbers was changed from Arabic to English.
- TODO: library usage text (the page has none).

## stepper
Page [351:754](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-754) · docs frame [1907:22518](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-22518) · ready-to-copy [1907:24317](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-24317)

| Set | Key | v | Size |
|---|---|---|---|
| `stepper` [1907:22837](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-22837) | `64e10e276a0db67a4c0e86c235d3500143755fbb` | 6 | 368×900 |
| `step_item` [1907:22584](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-22584) | `787b7fd69aeebfc935e376f4eded6cad3604f7c2` | 54 | 153×66 |
| `substep` [1907:22557](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-22557) | `80e486192d75341ca59b581e06379467c0f95dcf` | 10 | 82×20 |
| `indicator_stepper` [1907:22539](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-22539) | `cd4b9b6ca5a93774e6bda4015ea2422a90631347` | 54 | 32×32 |

- `stepper`: `platform`; `language`. Step visibility (all bool = true): `step_first#147:51`,
  `step_second#147:54`, `step_third#147:53`, `step_fourth#147:52`, `step_fifth#147:50`,
  `step_sixth#147:55`, `step_seventh#147:49`.
- `step_item`: `platform`; `language`; `step` done · current · next; `state` default · hover · focus ·
  press. Props: `↪ label#137:37` text = "{Step label}"; `name of step#6998:22` bool = true;
  `line#135:0` bool = true; `substeps#137:4` bool = false; `substep_first#137:17` = true;
  `substep_second#137:21` = true; `substep_third#137:25` = false; `substep_fourth#137:29` = false;
  `substep_fifth#137:33` = false.
- `substep`: `label#147:48` text = "{Substep label}"; `language`; `state` default · hover · focus ·
  press; `selected` no · yes.
- `indicator_stepper`: `platform`; `step` done · current · next; `state` default · hover · focus ·
  press; `invert` no · yes.
- Library: "The Stepper component … can be used to display a process or workflow in a step-by-step
  manner … The Stepper consists of a vertical bar with numbered steps, with the current step
  highlighted and any completed steps shown as filled."
- Use: Add / Edit full pages. It is the green panel on the right. Hide unused steps. When the story
  gives no step name, use the story's window name.

## date picker
Page [179:1004](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=179-1004) · docs frame [1905:18170](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-18170) · how it works [1905:19511](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19511)

| Set | Key | v | Size |
|---|---|---|---|
| `date_picker` [1905:18315](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-18315) | `f5c58113efebc9499cfe85fe8488d5f7ac02d867` | 8 | 632×558 |
| `year_date_picker` [1905:18192](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-18192) | `0490c6cfb30d8d937b95781fd8cc2cb2cb3cc8de` | 4 | 328×345 |
| `day` [875:8255](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=875-8255) | `061b2c1404a5c45feb2a2c7dd3953f07646e4d3f` | 54 | 40×40 |
| `months` [1905:19085](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19085) | `e15e7e84fc29ff05bc1ea87896fca09aa75d0e2d` | 84 | 104×40 |
| `years` [1905:19198](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19198) | `32c4fc698efe23d898bfd50b3bff741fba35a1a5` | 84 | 104×40 |
| `modal_header_calendar` [1905:19312](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19312) | `d578aeddb0a1f070acc607b7c0a197cd24945ef3` | 6 | 632×84 |
| `modal_footer_calendar` [1905:19356](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19356) | `d9a060814755b3dd11e9117ace288442018aa38f` | 12 | 632×88 |
| `calendar_item` [1905:19323](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19323) | `a9c5195606769664b559f9f1b9223701727020d8` | 48 | 286×48 |
| `predefined_time_slots` [1905:19377](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19377) | `ebdda6cfff5c36d058491ed297596746df9010d8` | 6 | 232×288 |
| `hijri` [1905:19394](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19394) | `df3912d18361bebbd0bad270b8e1445ff1e58fe7` | 6 | 77×40 |
| `time_slots` [1905:19450](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1905-19450) | `01a76c76aec204b609e6d60e059bbeeb16f198e6` | 2 | 352×524 |

- `date_picker`: `size` single_month · double_month · double_month_with_predefined_slots ·
  double_month_with_time_slots; `languane` (sic) english · arabic; `Show input#4673:0` bool = true.
- `year_date_picker`: `type` year · decade; `language`.
- `day`: `platform`; `type` default · today · selected · selected_middle; `state` enable · hover ·
  focus · press · disabled. Props: `date#875:0` text = "00"; `extra_right#884:15`, `extra_left#884:31`,
  `start_range#884:47`, `end_range#884:66`, `Event on this day#5621:38` (all bool = false).
- `months` / `years`: `month#953:0` text = "{Month}" / `year#981:0` text = "{Year}"; `platform`;
  `language`; `type` default · today · selected; `state` enable · hover · focus · press · disabled.
- `modal_header_calendar`: `Text#1017:4` text = "{Calendar title}"; `platform`; `scroll` yes · no.
- `modal_footer_calendar`: `button#1088:9` bool = true; `platform`; `scroll` no · yes; `language`.
- `calendar_item`: `platform`; `language` English · Arabic; `state` default · hover · focus · press;
  `selected` no · yes.
- `predefined_time_slots`: `item_first#184:5` … `item_sixth#184:0` (bool = true); `platform`; `language`.
- `hijri`: `platform`; `state` default · active.
- `time_slots`: one bool per half-hour slot from 6:00 AM to 5:30 PM (24 props, all true); `language`.
- Library: "A date picker allows the user to select a particular date. The component contains three
  variants: 1. Single calendar (one month) 2. Dual calendar (two consecutive months side by side)
  3. Dual calendar with a side panel with predefined time intervals (e.g. last 7 days, last 14 days,
  etc.) After clicking {Month}, we display a modal with the selected year and all months. After
  clicking {Year}, we display a modal with the selection of years (range 10 years), we can navigate
  using the left and right arrows a decade ago or further." Language variants: "In progress".
- Date field: the Screen Templates use the published `input` with the **calendar-03** icon (Icons
  library, Stroke / Rounded); never a dropdown for a date (`screen-templates.md` §10). TODO: how it opens
  `date_picker` (`date_picker` has a `Show input` toggle).

## time selection
Page [1078:3983](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1078-3983) · docs frame [1395:65725](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-65725)

| Set | Key | v | Size |
|---|---|---|---|
| `time_field` [1282:9679](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1282-9679) | `79b10f6ed138eacb8075ba7f08160f41a6c360d7` | 60 | 232×94 |
| `time_selection` [1305:5046](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1305-5046) | `5755e5c660105bc8233b38a3eaec85101f83a113` | 12 | 232×74 |
| `time_item` [1243:7717](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1243-7717) | `fc9614bf632d49776b133880a22908c49019b072` | 27 | 64×40 |

- `time_field`: `platform`; `language`; `state` default · hover · active · error · disabled; `filled`.
  Props: `label#1282:2` text = "{Input label}"; `label_icon#1668:0` bool = true; `hint#1282:5`
  bool = true; `hint_icon#1282:17` bool = true; `optional#1282:8` bool = false; `helper_text#1282:11`
  bool = true; `↪ helper_text#1282:14` text = "Helper text"; `placeholder_text#1282:26` text;
  `hours#1282:29` text = "--"; `minutes#1282:32` text = "--"; `AM/PM#1282:35` text = "AM";
  `hours_focus#1285:38` bool = false; `minutes_focus#1285:41` bool = false. It has **no `mandatory`
  property**.
- `time_selection`: `platform`; `expanded` no · yes; `language`.
- `time_item`: `Text#1243:0` text = "--"; `platform`; `state` default · hover · focus · pressed ·
  disabled; `selected` no · yes.
- Library: "A time picker allows the user to select a specific time. After clicking on the field, we
  display a modal from which we select a specific date. Hours scroll, minutes and period are anchored
  to the top edge of the modal."

## infobox
Page [789:3165](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=789-3165) · docs frame [1395:66431](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1395-66431)

| Set | Key | v | Size |
|---|---|---|---|
| `infobox` [791:4345](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=791-4345) | `f6df6b5087a2505798845b85a4b3d29457f41e6e` | 48 | 320×77 |

- **Variants:** `RWD (mobile only)` no · yes; `language`; `type` info · success · warning · error;
  `additional_copy` no · yes; `copy_type` text · bullets.
- **Props:** `title#791:39` text = "{Infobox title}"; `label#791:155` text = "{Infobox label}";
  `button#791:49` bool = true; `dismiss#1200:19` bool = true; `↳ copy_first#791:71` text = "{Copy}";
  `copy_second#791:83` bool = true + `↳ copy_second#791:95` text; `copy_third#791:107` bool = true +
  `↳ copy_third#791:119` text; `copy_fourth#791:131` bool = true + `↳ copy_fourth#791:143` text.
- With `copy_type` = bullets, the bullet texts are in frames `bullet_*` inside the instance.
- Library: "The infobox component is a versatile and informative element … presenting concise
  information, key messages, or supplementary details … We use four color variants: Blue - for general
  messages Yellow - warning message Red - danger message Green - success message."
- Use: in-page messages that stay on screen (e.g. the "إسناد جماعي حسب الفلاتر المختارة" card). It
  takes the 728 width in form cards, right-aligned. The title text ships in Gotham: set IBM Plex Sans
  Arabic before editing (see the implementation notes in the index).

## snackbar
Page [789:3166](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=789-3166) · docs frame [1404:12540](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1404-12540)

| Set | Key | v | Size |
|---|---|---|---|
| `snackbar` [791:6939](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=791-6939) | `0808e2498d6121158a610f21a3381cb63b016a21` | 24 | 320×45 |

- **Variants:** `platform`; `language`; `type` info · success · warning · error.
- **Props:** `label#791:180` text = "{Snackbar label}"; `dismiss#791:183` bool = true.
- Library: four colours (blue general, yellow warning, red danger, green success). Bottom margin
  **40px**; min. length **320px**; max. length **728px**.
- Use: the result of an action. Success is green ("تم … بنجاح."); system and business-rule errors
  are red. On our list screens it is placed absolute at x 22, y 86 (top, on the left). This differs
  from the library's 40px bottom margin. TODO: confirm which placement is intended.

## timer
Page [1134:181](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1134-181) · docs frame [1404:12237](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1404-12237)

| Set | Key | v | Size |
|---|---|---|---|
| `timer` [1139:659](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1139-659) | `95189a31aeb3ddb1aa17bfe8e99f9cd7a52923ab` | 24 | 372×134 |

- `title#1147:0` text = "{Timer title}"; `platform`; `language`; `state` default · end_of_time;
  `size` default · small.
- TODO: library usage text (the page has none).

## pagination
Page [351:752](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-752) · docs frame [1640:12459](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1640-12459)

| Set | Key | v | Size |
|---|---|---|---|
| `paginator` [1487:8257](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1487-8257) | `816112babaa5a83f3a4a3fbedeb16ef39a2d1292` | 6 | 1092×72 |
| `pagination` [1487:8276](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1487-8276) | `cf364874b908397c4d03d0af5bb7a67fa1d107bd` | 6 | 328×40 |
| `item_pagination` [1487:8250](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1487-8250) | `bd849b36a037f2b83b681b9e4ed78925ceb10cf0` | 6 | 40×40 |

- `paginator` and `pagination`: `language`; `platform`. `item_pagination`: `number#835:5` text = "1";
  `platfrom` (sic); `selected` no · yes.
- `paginator` is the full bar: page numbers, "اذهب الى الصفحة", and "10 / صفحة" + "عرض".
- Library: "Pagination divides a collection of data or other content types such as images, cards, or
  search results into multiple pages showing a fixed number of items per page."
- Use: `paginator` inside the table card at Fill width (1092, the table width), shown when results
  span more than one page (Screen Templates; the template wins over the older "under every table").
  The `table` component has a `paginator#264:505` toggle.

## timeline
Page [842:2795](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=842-2795) · docs frame [1907:10456](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-10456)

| Set | Key | v | Size |
|---|---|---|---|
| `timeline` [1907:10615](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-10615) | `edc9b5b585a7f0d1ead23ff437e23db1d9066154` | 30 | 1124×95 |
| `item_timeline` [1907:10494](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-10494) | `dfd7b638460efc85f12641cf8057d83a1b09e76d` | 24 | 192×16 |
| `indicator_timeline` [1907:10478](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-10478) | `49a4c9ce26aaf913b9c171f0104e82075924d6b5` | 4 | 16×16 |
| `line_timeline` [1907:10489](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1907-10489) | `5f9192cddb8cf36014c04cf318816afa3f1c3ba3` | 2 | 160×1 |
| `historyTimeline` [6177:1743](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6177-1743) | `c0af75b45a5bcc224173cef8b7b73ef48e2feaea` | 18 | 728×170 |

- `timeline`: `platform`; `language`; `type` 3_items · 4_items · 5_items · 6_items · 7_items.
- `item_timeline`: `label#40:3` text = "{Item label}"; `date#40:13` text = "{DD/MM/YYYY}"; `platform`;
  `language`; `state` next · current · previous · error. The library says: "Changing variant in
  'item_timeline' is not allowed."
- `indicator_timeline`: `state` previous · active · next_step · error. `line_timeline`: `state`
  default · completed; `size` default.
- `historyTimeline`: `Show reason#726:1` bool = true; `platform`; `Language` English · Arabic; `Type`
  First · Middle · Last.
- Library: "The timeline component is a visual indicator that shows progress through a workflow …"
  History timeline: "The component allows you to build history containing information about the
  author of the entry (with Avatar), date of entry (in Gregorian and Hijri format) and optionally the
  content of the entry (comment/ reason)."
- Use: سجل العمليات (activity log) on details screens: user, action, date (Hijri on line 1,
  "Gregorian م · time" on line 2). `historyTimeline` is the library's component for this; use
  `Type` First / Middle / Last per entry.

## cards
Page [2031:3708](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-3708) · docs frame [2031:4508](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-4508) · package cards [6559:20822](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6559-20822)

| Set | Key | v | Size |
|---|---|---|---|
| `statistics_card` [2031:4523](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-4523) | `4605b16b46af8548fac021c1c3f61b94be83cfef` | 2 | 269×165 |
| `rating_card` [2031:4598](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-4598) | `ed3d739efa54a52135ead526ad8d2ffa323b966e` | 2 | 269×167 |
| `cards` [2031:4617](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-4617) | `4df5ef63e450f4ee08333ac74b99ed5b39beaf00` | 8 | 1124×167 |
| `package_card` [6559:24821](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6559-24821) | `578e0ea5f977abd7a119046611138a198cef461c` | 6 | 364×726 |

- `statistics_card`: `number#206:2` text = "XXX"; `title#206:3` text = "{Statistics title}"; `language`.
- `rating_card`: `title#206:4` text = "{Rating title}"; `number#206:5` text = "XX"; `language`. The
  Arabic variant [2031:4608](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2031-4608) has key `a9d676d26c9bd32e8f1b85632920b5c194906624` (for
  `importComponentByKeyAsync`). Gauge arc on the layer `Ellipse 8`: start angle `π + asin(15/87)`,
  full sweep `π − 2·asin(15/87)` × ratio. The library notes "Sweep −41.12% = max value".
- `cards`: `language`; `type` to_review · awaiting_approval · approved · all_requests (a ready row of
  stat cards).
- `package_card`: `platform`; `language`. Props: `Title#5880:0` text; `SPC name#5880:4` text;
  `Show on map#5880:8` bool; `City#5880:12` bool + `↪ City#5880:48` text = "City: Al-Bahah";
  `Transit city#5864:1` bool + `↪ Transit city#5880:52` text; `Price#5880:16` bool +
  `↪ Price value#5880:56` text = "50,000.00 SAR"; `Green badge#5880:20` bool; `Yellow badge#5880:24`
  bool; `1st filter#5880:32` bool + `↪ 1st filter name#5880:36` text = "Motaakher"; `2nd filter#5880:40`
  bool + `↪ 2nd filter name#5880:44` text = "Flight".
- Use: stat cards above list tables. `statistics_card` for totals; `rating_card` (gauge) for counts
  out of a total and ratios (e.g. n/170). KPI row width, per the Screen Templates (the template wins
  over the older 269 / hug rule of 2026-12-13 and 2026-12-14):
  - 3 or 4 cards share the row width equally.
  - 5 or more keep the Example's width and scroll horizontally in one row.
  - The highlighted total card comes first.

## Rating
Page [33367:15495](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15495) (not marked ✅ in the library) · docs frame [33367:18604](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-18604)

| Set | Key | v | Size |
|---|---|---|---|
| `Rating scale - Question` [33367:15646](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15646) | `2ab143c4aec6d6089b0ee4399611c573ca04a282` | 6 | 386×74 |
| `Emoji` [33367:15538](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15538) | `6ea4dc83c2bb2db14a588c548dd85d4d75ee087e` | 20 | 46×46 |
| `Response Button` [33367:15507](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15507) | `188abb990485e08947c7936279b36d32cabe2c2d` | 10 | 85×48 |
| `Star Ratings` [33367:15579](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=33367-15579) | `3572b35ecfb7f5186bf3e42002e33cfa895ac9a7` | 6 | 232×38 |

- `Rating scale - Question`: `Property 1` Default · Very Satisfied · Satisfied · Neutral ·
  Dissatisfied · Very Dissatisfied.
- `Emoji`: `Face` Very Bad · Very happy · happy · Nautral (sic) · Bad; `Selected` Yes · No; `Size` S · M.
- `Response Button`: `face` happy · Very happy · Nautral · Bad · Very Bad; `Seleced` (sic) Default ·
  No · Yes.
- `Star Ratings`: `Property 1` 0 · 1 · 2 · 3 · 4 · 5.
- No `language` axis, although the page says "Language variants: Yes".
- Library: "Rating components allow users to express their feedback or satisfaction level visually.
  They can use icons, emojis, or stars to represent different rating scales — from negative to
  positive experiences."
- Also see `modal_body_rating_range` and `indicator_rating` (modal page) and the `rating` table column.
