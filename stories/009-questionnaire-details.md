# 009 — عرض تفاصيل الاستبانة (5.2)

| Field | Value |
|---|---|
| Ticket | Assumed: none given. TODO: service number / ticket for 5.2 |
| Product / module | Nusuk Imtithal — إدارة الاستبانات › الاستبانات › تفاصيل الاستبانة |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «📝 Questionnaires» `4276:19680` |
| Figma section | Outer [4276:19685](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4276-19685) · inner [4276:19688](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4276-19688) · screen [4311:1791](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4311-1791) |
| Status | Built, with open issues (see below), 2026-12-20 |

## User story
> إدارة نسك امتثال (مستخدم الوزارة) تعرض تفاصيل الاستبانة، لتتنقل بين أقسامها وتقرأ أسئلتها وأوزانها.

TODO: paraphrase. The story was given in chat in Arabic. Replace this block with the exact wording of the story's user-story line.

## Source text
TODO: the full Arabic text of service 5.2 (`اسم الخدمة: عرض تفاصيل الاستبانة`, وصف الخدمة, الممثلين, الشروط السابقة, الخطوات 1–10, قواعد العمل, المخرجات, ملاحظة) was given in chat and is **not pasted here yet**. Paste it unedited before this story is merged as final.

## Acceptance criteria
- AC1 — The user opens a questionnaire from the list (008, Eye icon). The system checks permissions — **not designed** (no permission state).
- AC2 — The questionnaire shows its sections, each with its question count (tab labels and card titles show the sections; the count per section is **not shown yet**).
- AC3 — Sections appear in the questionnaire's display order; questions with no section appear under «بدون قسم» (shown as the last tab and card).
- AC4 — Expanding a section shows its questions. **Not designed as an expand/collapse**: each section is shown as a card with its questions (see Open questions).
- AC5 — Each question shows عنوان السؤال · إجابة السؤال · وزن السؤال (table columns, read-only).
- AC6 — Flags when enabled: «المرفقات» (attachment required), «الملاحظة» (note required), «إجابة سلبية» (negative answer that affects the score). Shown as text after the answer in the إجابة column (presentation Assumed).
- AC7 — The user moves between sections (tabs).
- AC8 — Printing the questionnaire and the question versions (from the description): **not designed**.

## Fields and data
| # | Label (as in story) | Control / DS component | Required | Rules / visibility |
|---|---|---|---|---|
| 1 | اسم الاستبانة (title) | header title text | — | Sample: «استبانة جاهزية المخيمات», Assumed |
| 2 | الحالة | `status_chip` (status active → «مفعل») | — | Sample |
| 3 | الأقسام | `tab` × 4 | — | «القسم الأول» · «القسم الثاني» · «القسم الثالث» · «بدون قسم» — Assumed names |
| 4 | عنوان السؤال | table column (last, right) | — | Sample questions, Assumed |
| 5 | إجابة السؤال | table column (middle) | — | Sample answers; flags appended as «· المرفقات» / «· الملاحظة» / «· إجابة سلبية» |
| 6 | وزن السؤال | table column (first, left) | — | Sample numbers |

## Business rules
- The sections are shown in the questionnaire's display order (sample order as above).
- Questions with no section go under «بدون قسم» (last tab, last card).
- Read-only: no editable cells, no row actions (the template's Tabbed Data Tables has no row actions, filters or editable cells).
- No decision button: this template has no action bar.

## Flow
1. From the list (008), the Eye icon opens the questionnaire (the list is 008).
2. The header shows the questionnaire title and status; breadcrumbs show إدارة الاستبانات › الاستبانات.
3. Tabs switch between sections; each section card lists its questions.
4. Back arrow returns to the list.

## Screens
| # | Screen | Purpose | Screen Template | Source |
|---|---|---|---|---|
| 1 | تفاصيل الاستبانة | Questionnaire sections and questions | Details 06 · Details with Tabbed Data Tables (copy of the Details 06 Example, widened to 1728; Nav Bar 268 on the right, as in the 5.1 list) | Story / template |

## Template choices
- **Timeline hidden.** The template's Details structure has a timeline (Required). The story describes no workflow steps, so the timeline is hidden (not deleted) — **Assumed**, TODO: confirm with the BA.
- **Action bar: none.** Details 06 has no decisions. Correct per template.
- **Cards:** one card per section, stacked (no interactive expand). The tabs are the navigation.
- **Screen height:** 1728 × 1652, not 1471: four section cards need the extra height. The Nav Bar follows the screen height.

## States
| State | Behaviour | Source |
|---|---|---|
| Empty (no questions in a section) | Not built | Decision 2026-12-14 |
| Loading | Not built | Decision 2026-12-14 |
| Error (system / business rule) | Not built | Decision 2026-12-14 |
| Success | Not applicable (read-only) | — |
| Permission denied | Not built (story step 3 — system checks permissions) | Story |

## Edge cases
- A questionnaire with no questions without a section → «بدون قسم» only — **Assumed**, not drawn.
- Section with zero questions → not drawn — **Assumed**.

## Assumptions
- A1 — Sample title «استبانة جاهزية المخيمات», status «مفعل» (active) — **Assumed**.
- A2 — Section names «القسم الأول», «القسم الثاني», «القسم الثالث», «بدون قسم»; the story gives no section names — **Assumed**.
- A3 — Eleven sample questions (3 / 4 / 2 / 2 per section) with sample answers and weights — **Assumed**.
- A4 — Flags are shown as text after the answer («المرفقات», «الملاحظة», «إجابة سلبية») — **Assumed** presentation.
- A5 — Breadcrumbs end with «الاستبانات» (the list) and the title row holds the questionnaire title — **Assumed**.
- A6 — Hidden timeline (see Template choices) — **Assumed**.
- A7 — The Details 06 copy used for this screen came from a copy of the Example already in the Draft file (not re-copied from the template file). Its structure matches Details 06 (timeline, tabs, table cards). TODO: check it against the template Example `185:19321` on the Screen Template page.

## Open questions / TODOs
- **Section question counts** (AC2) are not shown. Add «(n)» to the tab labels or the card titles when the BA confirms the format.
- **Expand/collapse** (AC4): the story says "expanding a section". The template has no accordion; cards are shown open. Confirm the DS pattern.
- **Permission check** (AC1) and the **print** action and **question versions** (AC8) are not designed.
- **Flag presentation** (AC6): text after the answer, not a DS tag/badge. Confirm the component to use (e.g. `status_dots`, `tag`).
- **Clipped cells:** same issue as 008 — the table's name columns. Here the 600 px answer column is wide enough; the question column (255 px) truncates long titles (one title was shortened to fit).
- **Status chip:** shows «مفعل» for active (library label), the same DS point as in 008.
- **Timeline** hidden — confirm with the BA (see Template choices).
- **Ticket and source text** (see header and Source text).
- Stray copies from earlier attempts are hidden on the page (`4289:1865`, `4287:111766`, `4287:112558`), not deleted.

## Proposed doc changes
- `docs/design-system/screen-templates.md` (Main / Instructions) — state how the Details 06 Tabbed Data Tables template handles a Details page with no workflow (timeline hidden or required); and the screen height rule when a Tabbed Data Tables page has more sections than the Example.
- `docs/design-system.md` (Design System session) — flag/badge component for «المرفقات / الملاحظة / إجابة سلبية», and the question-count display on tabs.
- `docs/decisions.md` — no new general rule from this story.
