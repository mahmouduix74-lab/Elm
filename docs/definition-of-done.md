# Definition of Done — story designs (Nusuk Masar)

A story is done only when every item below is checked, or the gap is listed as a TODO in the
story file. Rules come from `docs/design-system.md` (usage rules) and `docs/decisions.md`.

## Story file
- [ ] `stories/NNN-short-name.md` exists, uses `stories/_template.md`, and keeps the source text unedited.
- [ ] Every gap we filled (edge case, state, sample data, label) is marked **Assumed** and listed under Assumptions.
- [ ] The Figma section node ID is recorded in the story file.
- [ ] Missing info is written as "TODO:", never invented.
- [ ] Any change the story needs in `docs/` is listed under "Proposed doc changes" (docs are not edited from a story run).

## Screen templates
From `docs/design-system/screen-templates.md` (user instruction 2026-12-17: follow the guide step by step).
- [ ] Each screen names its Screen Template (family + number, e.g. "List 02", "Popup 01") in the story file's Screens table.
- [ ] The template's **Example was copied, not rebuilt**: its instances, variants, styles, variables and Auto Layout are kept.
- [ ] Content is only in the numbered spaces; the shell and the order of spaces are unchanged; optional spaces only when the story needs them.
- [ ] The family's shared rules are followed:
  - **List:** row-action configuration A–D; rows never navigate; toolbar, table and paginator in one card; no filters in column headers.
  - **Details:** header → timeline → step block → tabs → cards → sticky action bar; one primary action.
  - **Create:** wizard shell; footer حفظ كمسودة / السابق / التالي; the last step is Review and Submit.
  - **Popup:** overlay; header → body → footer; the Example's modal width; primary outermost.
- [ ] No template from the "Need to Approve" page and nothing from the Doc Kit is used without the user's approval.

## Story compliance
- [ ] Names, labels, messages, field order and controls match the story exactly; nothing renamed.
- [ ] Every card has a visible title (decision 2026-12-14); a title the story doesn't give is marked Assumed. With no step name, the stepper uses the story's window name.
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
- [ ] RTL. Screen width 1728 (decision 2026-12-14; the template Examples are 1440, copied and widened — TODO: confirm). Shell as in the copied Example: Nav Bar 268 on the right (app pages) or the stepper panel (Create wizard).

## Lists and tables
- [ ] DS `column` variant per data type (date, time, status, checkbox, link, phone, …); `{label}_name` only for plain text.
- [ ] Table card as in the List Example: the toolbar (result count; filter; Export only when the story has export) at table width (1092), never the page width. The older rule was no header without export (TODO: confirm, see `decisions.md`).
- [ ] Wide tables scroll horizontally from the right.
- [ ] DS `paginator` inside the table card, at Fill width (the template shows it when results span more than one page).
- [ ] Row actions follow configuration A (eye + "···"), B ("···" only), C (eye only) or D (none); "···" opens `context_menu`. Bulk actions follow List 05 (checkbox column first; the bulk bar at the bottom after a selection).

## Add / Edit forms
- [ ] Full page in the wizard shell (stepper, `top_bar {version=stepper}`, no Nav Bar, no breadcrumbs), not a modal.
- [ ] Section cards full width (1024), each with a title; fields in two columns as in the Create Example (708 area, 2 × 346, 16 gap), the first column at the start.
- [ ] Footer pinned to the bottom of the screen: حفظ كمسودة at the start (only if drafts are supported); السابق + التالي (or submit) at the end.
- [ ] A deciding choice uses option tiles (`radio_button`); dates use `input` + calendar-03, times `time_field`, never a dropdown; read-only fields use `input` state=disabled.

## File hygiene
- [ ] Built in the Draft file (unless told otherwise); nothing outside the new section touched in shared files.
- [ ] Story section layout: outer `#323232` → green title card → inner `#1e1e1e`, screens at y 563, 160 px apart.
- [ ] Screenshots checked: no clipped text, no overflow outside the frame, no overlap.
