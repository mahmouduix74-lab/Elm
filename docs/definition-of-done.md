# Definition of Done — story designs (Nusuk Masar)

A story is done only when every item below is checked, or the gap is listed as a TODO in the
story file. Rules come from `docs/design-system.md` (usage rules) and `docs/decisions.md`.

## Story file
- [ ] `stories/NNN-short-name.md` exists, uses `stories/_template.md`, and keeps the source text unedited.
- [ ] Every gap we filled (edge case, state, sample data, label) is marked **Assumed** and listed under Assumptions.
- [ ] The Figma section node ID is recorded in the story file.
- [ ] Missing info is written as "TODO:", never invented.
- [ ] Any change the story needs in `docs/` is listed under "Proposed doc changes" (docs are not edited from a story run).

## Story compliance
- [ ] Names, labels, messages, field order and controls match the story exactly; nothing renamed.
- [ ] No invented card titles or step names. With none given, the card header is hidden and the stepper uses the story's window name.
- [ ] Nothing added that the story doesn't ask for, apart from the states below. Assumed screens are labelled "(Assumed)" in the frame name.
- [ ] Every acceptance criterion maps to at least one screen.

## Flow and states
- [ ] Entry point shown (the list/screen the user comes from) and the exit/result shown.
- [ ] **Empty** state (first visit / no data / empty form).
- [ ] **Loading** state (DS skeleton or loader), where data is fetched.
- [ ] **Error** states: field validation (state=error, helper "الرجاء تعبئة الحقل المطلوب.") and system/business-rule errors (red snackbar).
- [ ] **Success** state (green snackbar, data visible in the list).
- [ ] Conditional visibility rules from the story each have a screen showing them.

## Design system
- [ ] Only DS components (Nusuk Masar first, Platforms Code only when missing) with their exact variants; no look-alikes, no detach without reason.
- [ ] Text uses IBM Plex Sans Arabic text styles (never Zarid / Gotham); colours, shadows and spacing use DS styles/variables and the 4-based scale; no hand-typed Hex.
- [ ] Libraries updated to the latest version.
- [ ] RTL, Desktop 1440, nav_bar at its component height (946), not stretched.

## Lists and tables
- [ ] DS `column` variant per data type (date, time, status, checkbox, link, phone, …); `{label}_name` only for plain text.
- [ ] DS `table_header` only when the user story has export or asks for a table header (none otherwise); when present, at table width (1092), never 1440.
- [ ] Wide tables scroll horizontally from the right.
- [ ] DS `paginator` under every table.
- [ ] Row actions are eye + "···" (context_menu); bulk actions use the DS bulk bar at the bottom.

## Add / Edit forms
- [ ] Full page with stepper, not a modal.
- [ ] Cards full width (1024); fields area 728, right-aligned, 2 × 352 columns, 24 gap.
- [ ] Action buttons pinned to the bottom of the screen.
- [ ] Choice between two methods uses `content_switcher`; read-only fields use `input` state=disabled.

## File hygiene
- [ ] Built in the Draft file (unless told otherwise); nothing outside the new section touched in shared files.
- [ ] Story section layout: outer `#323232` → green title card → inner `#1e1e1e`, screens at y 563, 160 px apart.
- [ ] Screenshots checked: no clipped text, no overflow outside the frame, no overlap.
