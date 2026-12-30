# 017 — عرض سجل النشاطات وتفاصيله (Activity log, UC075 / UC076)

| Field | Value |
|---|---|
| Ticket | UC075 (21.1 عرض سجل النشاطات) · UC076 (21.2 عرض تفاصيل سجل النشاطات) |
| Product / module | Nusuk Imtithal — سجل النشاطات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), new page «📜 Activity Log» `4456:3` |
| Figma section | «عرض سجل النشاطات — UC075 / UC076» [4456:4](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4456-4) (inner `4456:7`) |
| Status | Draft |

## User story
> 21.1 عرض سجل النشاطات (UC075) — تتيح هذه الخاصية للمستخدم المخول عرض ومتابعة سجل النشاطات في النظام، والاطلاع على جميع العمليات المنفذة على العناصر المختلفة مع إمكانية البحث والتصفية واستعراض تفاصيل النشاطات.
> 21.2 عرض تفاصيل سجل النشاطات (UC076) — عرض التفاصيل الكاملة للنشاطات المسجلة على أحد عناصر النظام.

## Source text
```
21.1 عرض سجل النشاطات

UC075

وصف الخدمة

تتيح هذه الخاصية للمستخدم المخول عرض ومتابعة سجل النشاطات في النظام، والاطلاع على جميع العمليات المنفذة عل العناصر المختلفة مع إمكانية البحث والتصفية واستعراض تفاصيل النشاطات.

الممثلين

إدارة نسك امتثال (مسؤول النظام)
إدارة نسك امتثال (إدارة تقنية المعلومات)
الشروط السابقة

المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة سجل النشاطات.
الخطوات

1. ينتقل المستخدم إلى سجل النشاطات من القائمة..

2. يقوم النظام باس يجاع وعرض لوحة مؤشرات النشاطات.

3. يعرض النظام المؤشرات التالية:

•  إجمالي النشاطات.

•  نشاطات اليوم.

•  العناصر الفريدة.

•  المستخدمون الفعالين.

4. يعرض النظام قائمة النشاطات في جدول يحتوي عل الحقول التالية:

 

• الرقم التسلسلي (#).

 • نوع العنصر.

 • اسم العنصر.

 • آخر حدث.

 • بواسطة.

 • تاريخ آخر تغيير.

 • عدد النشاطات.

•  الإجراءات.

• تتضمن الإجراءات

o عرض التفاصيل

قواعد العمل

يتم تسجيل جميع العمليات المنفذة داخل النظام في سجل النشاطات تلقائيا.
لا يمكن للمستخدم تعديل أو حذف سجلات النشاطات.
يتم عرض النشاطات للمستخدم وفق الصلاحيات الممنوحة له.
يتم تسجيل اسم المستخدم وتاريخ ووقت العملية ونوع الحدث لكل نشاط.
يتم تحديث لوحة المؤشرات الإحصائية بشكل تلقائي بناءً عل أحدث البيانات
يدعم سجل النشاطات البحث والتصفية حسب التاريخ ونوع العنصر ونوع الحدث.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية (

المخرجات

تم عرض بيانات سجل النشاطات بنجاح

ملاحظة

تستخدم شاشة سجل النشاطات لمتابعة جميع العمليات التي تتم عل عناصر النظام المختلفة، وتوفر أدوات بحث وتصفية تساعد في التدقيق والمراجعة وتتبع التغييرات.

21.2 عرض تفاصيل سجل النشاطات

UC076

وصف الخدمة

تتيح هذه الخاصية للمستخدم المخول عرض التفاصيل الكاملة للنشاطات المسجلة عل أحد

عناصر النظام، بما يشمل نوع التغيير، المستخدم الذي نفذ العملية، تاريخ ووقت التنفيذ، والقيم القديمة والجديدة للحقول التي تم تعديلها.

الممثلين

إدارة نسك امتثال (مسؤول النظام)
إدارة نسك امتثال (إدارة تقنية المعلومات)
الشروط السابقة

المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة سجل النشاطات.
يوجد نشاط مسجل مسبقاً في النظام.
الخطوات

ينتقل المستخدم إلى سجل النشاطات.
يحدد المستخدم النشاط أو العنصر المطلوب من قائمة النشاطات.
ينقر عل أيقونة "عرض التفاصيل ".
يقوم النظام بفتح نافذة تفاصيل النشاط.
يعرض النظام معلومات العنصر المحدد.
يعرض النظام جميع النشاطات المرتبطة بالعنصر مرتبة من الأحدث إلى الأقدم.
يعرض النظام تفاصيل كل نشاط وتغيير تم تنفيذه.
قواعد العمل

يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية).

المخرجات

تم عرض تفاصيل النشاط المحدد بنجاح.
تمكن المستخدم من مراجعة كافة التغييرات المرتبطة بالعنصر.
ملاحظة
```

## Acceptance criteria
- AC1 — The list opens from the side menu with 4 KPIs: إجمالي النشاطات · نشاطات اليوم · العناصر الفريدة · المستخدمون الفعالين.
- AC2 — Table: # · نوع العنصر · اسم العنصر · آخر حدث · بواسطة · تاريخ آخر تغيير · عدد النشاطات · الإجراءات (عرض التفاصيل).
- AC3 — Records are read-only (no edit / delete).
- AC4 — Search and filter by date, element type and event type.
- AC5 — «عرض التفاصيل» opens the element's info and all its activities, newest first, with each change (old and new values).

## Fields and data
| Field | Control |
|---|---|
| # · نوع العنصر · اسم العنصر · آخر حدث · بواسطة · عدد النشاطات | `column` `linked_groups` (plain text, as in the List Example) |
| تاريخ آخر تغيير | `column` `request_date` (Hijri over Gregorian, as in the List Example) |
| الإجراءات | `data_button`, Eye only (configuration C) |

## Screens
| # | Screen | Purpose | Screen Template | Node |
|---|---|---|---|---|
| 1 | سجل النشاطات — القائمة | KPI row (total + 3 gauge tiles) + table card (toolbar: count + filter, table, paginator) | List 03 · List with 4 KPIs | [4456:8](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4456-8) |
| 2 | تفاصيل النشاط · معلومات العنصر | Header (back + element name) → tabs (معلومات العنصر selected) → card «معلومات العنصر» | Details 06 · Tabbed (Example copy, via `4414:35557`) | [4465:1227](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4465-1227) |
| 3 | تفاصيل النشاط · النشاطات | Same header → tabs (النشاطات selected) → card «النشاطات» (date-first log, newest first, «التغييرات» old ← new) | Details 06 · Tabbed | [4485:951](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4485-951) |

## States
| State | Behaviour | Source |
|---|---|---|
| Search / filter | Filter button in the toolbar (date, element type, event type); filter screens not built (decision 2026-12-14) | Story |
| Empty / loading / error | Not built (decision 2026-12-14) | — |

## Assumptions
- A1 — The Draft has the List Examples only as built copies; the list is copied from the evaluations list (same List shell, toolbar, table card and paginator). Tabs and Export hidden (story has neither). Width 1440 (the user, 2026-12-30).
- A2 — KPI row: the user's DS cards, `statistics_card` «إجمالي النشاطات» 9,846 first, then 3 `rating_card` (نشاطات اليوم 184/9,846 · العناصر الفريدة 2,315/9,846 · المستخدمون الفعالين 37/52). The gauge totals are Assumed.
- A3 — Side menu group «إدارة النظام» › «سجل النشاطات»; breadcrumbs follow it. Not given in the story.
- A4 — Search: no separate search box; search and filter by date, element type and event type sit behind the toolbar's filter button (business rule).
- A5 — «نافذة تفاصيل النشاط» is a full Details page (L3 from Eye), not a popup: it holds a long list of activities with changes, and popups may not hold lists or tables. Tabs split the two parts (Details 06). No timeline, status chip or action bar: the record has no workflow or status, and it is read-only (TODO: confirm, the template marks the timeline required).
- A6 — Activities use the approved date-first log (story 014), with a «التغييرات» box per activity: «الحقل: القيمة القديمة ← القيمة الجديدة».
- A7 — The 7 columns fit the table width; no horizontal scroll.
- A8 — Sample data (elements, users, dates, counts, KPI values).

## Review (2026-12-30)
- KPI tiles and card fills bound to tokens (`white`, `text_Primary`, `neutral100`).
- Nav group icon changed from location-02 to `time-04` (Icons library, Stroke / Rounded).

## Template review (2026-12-30)
Fixed against the Screen Templates (List 03, Details 06), at the user's request:
- Width: built at 1728 first; the user set the screens back to **1440** and swapped the KPI tiles for DS `statistics_card` + `rating_card` (2026-12-30). Only the card data was then edited.
- List: table card at full content width; toolbar row full width (count at the start, filter at the end).
- Columns: the Example's column variants (`linked_groups` for text, `request_date` with Hijri + Gregorian on two lines); columns share the table width, so no horizontal scroll.
- Zebra rows consistent across columns and the Eye buttons.
- Details: tabs «معلومات العنصر» / «النشاطات» (the template requires tabs), one screen per tab.

## Open questions / TODOs
- TODO: side-menu group and page names for سجل النشاطات.
- TODO: list of event types (آخر حدث) and element types.
- TODO: «نافذة» — confirm a full page vs a popup / side panel.
- TODO: timeline on the details page — the record has no workflow; confirm it stays hidden.

## Proposed doc changes
- `docs/decisions.md` — 2026-12-30: new screens are **1440** wide («1440 هنشتغل بالمقاس دا»); this replaces the 1728 rule (2026-12-14, 2026-12-17).
- `docs/decisions.md` — 2026-12-30: the KPI row uses DS `statistics_card` (total) + `rating_card` (value/total gauge), not the Example's local `bigTile` frames.
- `docs/decisions.md` — 2026-12-30: build only the screens the story asks for; no assumed entry, error or success screens (the user deleted them in story 016). Maps use the Draft's «Flow 2 - Map» pattern.
