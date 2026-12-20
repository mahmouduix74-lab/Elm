# 008 — عرض قائمة الاستبانات (5.1)

| Field | Value |
|---|---|
| Ticket | Assumed: none given. TODO: service number / ticket for 5.1 |
| Product / module | Nusuk Imtithal — إدارة الاستبانات › الاستبانات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «📝 Questionnaires» `4276:19680` |
| Figma section | Outer [4276:19681](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4276-19681) · inner [4276:19684](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4276-19684) · screen (copy of List 01) [4275:106150](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4275-106150) |
| Status | Built, with open issues (see below), 2026-12-17 |

## User story
> إدارة نسك امتثال (مستخدم الوزارة) تعرض قائمة الاستبانات، لتبحث في الاستبانات وتصفّيها وتصدّرها وتعرض تفاصيل كل استبانة.

TODO: paraphrase. The story was given in chat in Arabic. Replace this block with the exact wording of the story's user-story line.

## Source text
TODO: the full Arabic text of service 5.1 (`اسم الخدمة: عرض قائمة الاستبانات`, وصف الخدمة, الممثلين, الشروط السابقة, الخطوات, قواعد العمل, المخرجات, ملاحظة) was given in chat and is **not pasted here yet**. Paste it unedited before this story is merged as final.

## Acceptance criteria
- AC1 — The list shows the questionnaires with the columns: عنوان الاستبانة · اسم الحملة · نوع التقييم · تاريخ النشر · اسم الباقة · الحالة · الإجراءات (عرض التفاصيل only).
- AC2 — The status column shows active / inactive (story: نشط / غير نشط).
- AC3 — Search and filter work on all columns (rule from the story). **Not built as a working control**: the toolbar has a filter icon button and no search field (see Open questions).
- AC4 — Export to PDF or Excel (rule from the story). The toolbar has an «تصدير» button; the format choice is not designed yet.
- AC5 — The user can view details (Eye icon). Details screen is 5.2, not built.
- AC6 — Data is shown in the user's preferred language (Arabic or English). Only the Arabic screen is built; the English variant is not designed.

## Fields and data
| # | Label (as in story) | Control / DS component | Required | Rules / visibility |
|---|---|---|---|---|
| 1 | عنوان الاستبانة | `column` `{label}_name` (text) | — | Sample data, Assumed |
| 2 | اسم الحملة | `column` `{label}_name` (text) | — | Sample data, Assumed |
| 3 | نوع التقييم | `column` `{label}_name` (text) | — | Sample data, Assumed |
| 4 | تاريخ النشر | `column` `appointment_date` (Gregorian + Hijri) | — | Sample data, Assumed |
| 5 | اسم الباقة | `column` `{label}_name` (text) | — | Sample data, Assumed |
| 6 | الحالة | `column` `status` → `status_chip` | — | active / inactive per row |
| 7 | الإجراءات | `action_buttons`, config **C** (Eye only) | — | Eye opens 5.2 (not built) |

## Business rules
- Rows never navigate; details open only from the Eye icon (List rules).
- Row actions: Eye only (configuration C). The story gives no other row action.
- Pagination: `paginator` shown inside the table card at Fill width (user's rule «دايماً», 2026-12-20; was hidden before).

## Flow
1. إدارة الاستبانات › الاستبانات (side navigation, `Nav Bar` group and page selected).
2. The list shows the questionnaires; the result count is at the start of the toolbar.
3. Filter (icon button) / Export («تصدير») in the toolbar.
4. Eye icon → details (5.2).

## Screens
| # | Screen | Purpose | Screen Template | Source |
|---|---|---|---|---|
| 1 | الاستبانات (list) | Table of questionnaires | List 01 · List without KPIs (copy of Example `68:11321`, widened to 1728, Nav Bar 268 on the right) | Story / template |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | Not built | Decision 2026-12-14 (no empty / loading / error states unless asked) |
| Loading | Not built | Decision 2026-12-14 |
| Error (validation) | Not applicable (no form) | — |
| Error (system / business rule) | Not built | Decision 2026-12-14 |
| Success | Not applicable (no action other than view/export) | — |

## Edge cases
- Six sample rows stand for page 1 of several; the paginator is shown — **Assumed**.

## Assumptions
- A1 — Sample data (six rows, campaigns «حملة حج 1448» / «حملة عمرة رمضان», types from the glossary, packages «الباقة الذهبية/الفضية/البرونزية», titles «استبانة …») — **Assumed**.
- A2 — Dates: Gregorian values with Hijri equivalents computed by a tabular Islamic calendar (approximate, not checked against a calendar service) — **Assumed**.
- A3 — The result count reads «6 نتيجة» to match the six sample rows — **Assumed**.
- A4 — Title «الاستبانات» and breadcrumb «إدارة الاستبانات / الاستبانات» from the story's navigation path — **Assumed** (wording of the page title not given).
- A5 — The filter control is the toolbar icon button; no search field is added (the template toolbar has none) — **Assumed**.

## Open questions / TODOs
- **Clipped cells.** The `{label}_name` cells in «عنوان الاستبانة», «اسم الحملة», «نوع التقييم» and «اسم الباقة» are 232 px wide inside 210 px columns (the 6 columns + 120 px actions take 1380 px). Their right edge overlaps the next column and the package text is cut. Fix options: (a) scroll horizontally per the table rule (`columns — scroll`), or (b) confirm a wider column set. Not fixed yet; Figma overrides on nested instances did not resize.
- **Status labels.** The library `status_chip` shows «مفعل» for `active` and the English «Inactive» for `inactive` (the Arabic variant's own text). The story wants نشط / غير نشط. Needs a DS decision (the label is not editable in the instance). Also listed as a DS TODO.
- **Search.** The story asks for search on all columns; the template toolbar has no search field. Currently only the filter icon. Confirm whether a search field is wanted.
- **Export format.** «تصدير» is shown; PDF or Excel choice is not designed.
- **Toolbar buttons.** A hidden «بحث مفصل» primary button is still in the table header (hidden, not deleted).
- **Language.** English list not designed (AC6).
- **Ticket and source text** (see header and Source text).
- The `button` inside each Eye cell is the English variant of the library `button` (single icon, no visible label). Arabic variant not forced.

## Proposed doc changes
- `docs/decisions.md` + `docs/design-system.md` + `docs/design-system/screen-templates.md` — **New general rule from the user (2026-12-20): «دايماً» — the `paginator` is always shown under every table, inside the table card at Fill width, even when the rows fit one page.** This overrides the Screen Template rule "shown only when results span more than one page" (another exception to «the template wins»). Main / Instructions session to record it and move the old rule to "Superseded"; `docs/definition-of-done.md` changes only when the user asks.
- `docs/design-system.md` (Design System session) — record the library `status_chip` inactive label issue (English «Inactive» in the Arabic variant) and the Arabic labels for active / inactive (نشط / غير نشط) as an open TODO.
- `docs/design-system/screen-templates.md` (Main / Instructions) — the List 01 Example's `{label}_name` cells are 232 px wide while its columns are 210 px; state how wide columns are handled when the table has six columns plus actions.
- `docs/decisions.md` — no new general rule from this story.
