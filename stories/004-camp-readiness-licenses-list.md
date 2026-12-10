# 004 — عرض قائمة رخص جاهزية المخيمات

| Field | Value |
|---|---|
| Ticket | UC067 (use case 19.1). TODO: story ticket number |
| Product / module | Nusuk Imtithal — التقارير › رخص جاهزية المخيمات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     📊 Reports» |
| Figma section | [4166:7](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4166-7) (inner section [4166:8](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4166-8)) |
| Status | Built in the Draft file (2026-12-10) |

## User story
> كـ مستخدم مخول (إدارة نسك امتثال: مسؤول النظام / إدارة الجودة)، أريد عرض وإدارة رخص جاهزية المخيمات،
> ومتابعة حالة الرخص والبحث عنها وتصفيتها واستعراض تفاصيلها أو تحميلها.

Wording from the story: "تتيح هذه الخاصية للمستخدم المخول عرض وإدارة رخص جاهزية المخيمات، ومتابعة حالة الرخص
والبحث عنها وتصفيتها واستعراض تفاصيلها أو تحميلها."

## Source text
```text
1 عرض قائمة رخص جاهزية المخيمات
UC067


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول عرض وإدارة رخص جاهزية المخيمات، ومتابعة حالة الرخص والبحث عنها وتصفيتها واستعراض تفاصيلها أو تحميلها.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
إدارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة رخص جاهزية المخيمات

الخطوات
	
ينتقل إلى التقارير> رخص جاهزية المخيمات.
يقوم النظام باسترجاع وعرض المؤشرات الإحصائية الخاصة بالرخص.
يعرض النظام المؤشرات التالية:
• جميع المخيمات.
• المخيمات التي تم رفع رخصتها.
• المخيمات التي لم يتم رفع رخص جاهزيتها.
يعرض النظام قائمة الرخص في جدول يحتوي على البيانات التالية:
• رقم الطلب.
• اسم الشركة.
• المشعر.
• رقم الشاخص (رقم الشارع / رقم المربع).
• رقم المربع.
• فئة الحجاج.
• تاريخ الرفع.
• الحالة.
• الإجراءات.
تتضمن الإجراءات
عرض التفاصيل
تحميل الرخصة
أرشفة الرخصة
اعتماد الرخصة
إعادة الرخصة (مع إضافة سبب الإعادة)
رفض الرخصة (مع إضافة سبب الرفض)
تغيير إلى مرفوض (مع إضافة سبب الرفض في حالة الرخصة معتمدة).
يوفر النظام أدوات البحث والتصفية لجميع الحقول.
يقوم المستخدم بإدخال معايير البحث أو التصفية المطلوبة.
يعرض النظام النتائج المطابقة للمعايير المحددة.

قواعد العمل
	
يتم احتساب المؤشرات الإحصائية تلقائياً اعتماداً على حالة الرخص.
يمكن البحث والتصفية حسب الشركة والمشعر والحالة والتاريخ وفئة الحجاج.
تقتصر صلاحية عرض وإدارة الرخص على المستخدمين المخولين.
يتم تسجيل عمليات التحميل والتصدير ضمن سجل العمليات وفق سياسة النظام.
لا يمكن تعديل بيانات الرخصة بعد إصدارها واعتمادها.
يتم ظهور حالة تغيير الى مرفوض عندما تكون حالة الرخصة معتمد فقط.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية)

المخرجات
	
•          تم عرض قائمة رخص جاهزية المخيمات بنجاح.
•          تمكن المستخدم من البحث، والتصفية، واستعراض الرخص، وتصديرها.

ملاحظة
	
توفر الشاشة مركزاً موحداً لإدارة ومتابعة رخص جاهزية المخيمات، مع إمكانية الوصول السريع للرخص المعتمدة واستعراض تفاصيلها وتحميلها.
```

## Acceptance criteria
- AC1 — Navigation: التقارير › رخص جاهزية المخيمات.
- AC2 — Stat cards: جميع المخيمات · المخيمات التي تم رفع رخصتها · المخيمات التي لم يتم رفع رخص جاهزيتها,
  calculated automatically from the license statuses.
- AC3 — Table columns: رقم الطلب · اسم الشركة · المشعر · رقم الشاخص (رقم الشارع / رقم المربع) · رقم المربع ·
  فئة الحجاج · تاريخ الرفع · الحالة · الإجراءات.
- AC4 — Actions: عرض التفاصيل · تحميل الرخصة · أرشفة الرخصة · اعتماد الرخصة · إعادة الرخصة (with a reason) ·
  رفض الرخصة (with a reason) · تغيير إلى مرفوض (with a reason; only when the license is معتمد).
- AC5 — Search and filter on all fields; results match the criteria.
- AC6 — The list can be exported (المخرجات: "وتصديرها").
- AC7 — Downloads and exports are logged in سجل العمليات (no screen; system behaviour).

## Fields and data
| # | Column (as in story) | DS `column` variant | Sample | Rules |
|---|---|---|---|---|
| 1 | رقم الطلب | `commercial_registration_number` (Number) | 100128 (**Assumed** format; plain digits so the number reads correctly inside Arabic sentences) | Filter + sort |
| 2 | اسم الشركة | `{label}_name` | شركة الضيافة المتميزة | Filter + sort |
| 3 | المشعر | `{label}_name` | منى / عرفات / مزدلفة | Filter + sort |
| 4 | رقم الشاخص (رقم الشارع / رقم المربع) | `{label}_name` | 12 / 45 | Filter + sort |
| 5 | رقم المربع | `commercial_registration_number` (Number) | 45 | Filter + sort |
| 6 | فئة الحجاج | `{label}_name` | حجاج الخارج / حجاج الداخل (**Assumed** values) | Filter + sort |
| 7 | تاريخ الرفع | `appointment_date` (Gregorian + Hijri) | 2026/05/24 · 1447/12/07 | Filter + sort |
| 8 | الحالة | `status` (status chip) | see statuses below | Filter + sort |
| — | الإجراءات | `data_button` eye + "···" | eye = عرض التفاصيل; "···" = the other actions | Sticky |

Statuses (**Assumed** — the story names only معتمد and the actions): بانتظار المراجعة · معتمدة · معادة · مرفوضة.

## Business rules
- Stat cards are calculated automatically from the license statuses.
- Search / filter by company, المشعر, status, date and فئة الحجاج (story); every column has a filter.
- Only authorised users can view and manage licenses.
- Downloads and exports are logged in سجل العمليات.
- A license cannot be edited after it is issued and approved.
- «تغيير إلى مرفوض» appears only when the license status is معتمد.
- Data shows in the user's preferred language (Arabic or English); designs are Arabic.

## Flow
1. Nav التقارير › رخص جاهزية المخيمات → list with stat cards (default).
2. Eye → عرض التفاصيل (story 005).
3. "···" → actions menu by status:
   - بانتظار المراجعة: تحميل الرخصة · أرشفة الرخصة · اعتماد الرخصة · إعادة الرخصة · رفض الرخصة (**Assumed** per-status split).
   - معتمدة: تحميل الرخصة · أرشفة الرخصة · تغيير إلى مرفوض.
   - معادة / مرفوضة: تحميل الرخصة · أرشفة الرخصة (**Assumed**).
4. اعتماد → confirmation modal (**Assumed**) → back to the list, green snackbar, status معتمدة.
5. إعادة / رفض / تغيير إلى مرفوض → modal with a required reason → back to the list, green snackbar, new status.
6. أرشفة → confirmation modal (**Assumed**) → row leaves the list, snackbar (**Assumed**).
7. تحميل الرخصة → the PDF downloads (no screen).
8. Search / filter → matching rows; no match → empty result.

## Screens
In flow order (row 1 left → right, then row 2).

| # | Frame | Node |
|---|---|---|
| 1 | 1 — قائمة رخص جاهزية المخيمات | [4166:9](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4166-9) |
| 2 | 2 — قائمة الإجراءات — رخصة بانتظار المراجعة | [4173:13818](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-13818) |
| 3 | 3 — اعتماد الرخصة (Assumed) | [4173:13940](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-13940) |
| 4 | 4 — تم اعتماد الرخصة (Assumed) | [4173:14062](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14062) |
| 5 | 5 — إعادة الرخصة | [4173:14184](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14184) |
| 6 | 6 — إعادة الرخصة — سبب الإعادة مطلوب (Assumed) | [4173:14306](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14306) |
| 7 | 7 — رفض الرخصة | [4173:14428](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14428) |
| 8 | 8 — قائمة الإجراءات — رخصة معتمدة | [4173:14550](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14550) |
| 9 | 9 — تغيير إلى مرفوض | [4173:14672](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14672) |
| 10 | 10 — أرشفة الرخصة (Assumed) | [4173:14794](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14794) |
| 11 | 11 — البحث والتصفية | [4173:14916](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-14916) |
| 12 | 12 — لا توجد نتائج (Assumed) | [4173:15038](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-15038) |
| 13 | 13 — حالة فارغة (Assumed) | [4173:15160](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-15160) |
| 14 | 14 — جاري التحميل (Assumed) | [4173:15282](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-15282) |
| 15 | 15 — خطأ في النظام (Assumed) | [4173:15404](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4173-15404) |

### Definition of Done check (2026-12-10)
- Passed: story file with source text unedited; assumptions marked; DS components only (Nusuk Masar; Platforms Code `Skeleton` for loading); arabic / desktop variants; RTL 1440; nav_bar 946 not stretched; frames for assumed states named "(Assumed)"; screenshots checked.
- Open (see TODOs): loading skeleton source not confirmed; red confirm button is the existing pattern (primary `button` with ruby fill), no DS destructive variant; no connectors between screens (FigJam-only tool); libraries assumed up to date.

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | No licenses uploaded yet: stat cards 0, table empty message | Assumed |
| Empty (search) | No license matches the criteria | Assumed |
| Loading | DS skeleton over stat cards and table | Assumed |
| Error (validation) | Reason empty in return / reject / change-to-rejected → text area state=error, "الرجاء تعبئة الحقل المطلوب." | Assumed |
| Error (system) | Data can't be loaded → red snackbar | Assumed |
| Success | Green snackbar after approve / return / reject / change / archive; row status updates | Assumed texts |

## Edge cases
- Approved license: no اعتماد / إعادة / رفض; only تغيير إلى مرفوض — **Assumed** from "لا يمكن تعديل بيانات الرخصة بعد إصدارها واعتمادها".
- Archived license leaves the list — **Assumed** (no archive view in the story).
- Camps with no license yet are counted in «المخيمات التي لم يتم رفع رخص جاهزيتها» but have no table row — **Assumed**.

## Assumptions
- A1 — License statuses: بانتظار المراجعة · معتمدة · معادة · مرفوضة.
- A2 — Actions per status as in the Flow.
- A3 — Eye = عرض التفاصيل; the other actions are in the "···" menu (DS row-action rule).
- A4 — Approve and archive use a confirmation modal; texts are ours.
- A5 — Reason field: DS Text Area, required, 500-character counter.
- A6 — Success snackbar texts ("تم اعتماد الرخصة بنجاح." …) are ours.
- A7 — Search and filter: the column-header filter icons, plus a filter row under the DS `table_header` (DS `dropdown_field` for فئة الحجاج, الحالة, المشعر and a DS `input` search). The story asks for search on all fields.
- A8 — Sample data (companies, numbers, dates, فئة الحجاج values) is illustrative.
- A9 — Status chip text is set on the DS `status_chip` instance; the variant gives the colour.
- A10 — The row "···" menu is the DS `context_menu`, which shows 4 items; a 5th action is reached with its scrollbar (no detach).
- A11 — The filter row is a local auto-layout frame of DS components: the Draft's `table_header` instances have no `filters` part.

## Open questions / TODOs
- TODO: story ticket number (only UC067 given).
- TODO: the full list of license statuses and which actions each allows.
- TODO: values of فئة الحجاج.
- TODO: format of رقم الطلب.
- TODO: does an archived license stay visible (e.g. status مؤرشفة or an archive tab)?
- TODO: is "تحميل الرخصة" available for every status?
- TODO: confirm Platforms Code `Skeleton` for loading states.
- TODO: source of the red confirm button (no destructive variant in Nusuk Masar `button`).
- TODO: connectors between the screens (not added).

## Proposed doc changes
- docs/product.md — add the Reports module (التقارير) with رخص جاهزية المخيمات and its business rules.
- docs/glossary.md — add رخصة جاهزية المخيم, المشعر, رقم الشاخص, رقم المربع, فئة الحجاج.
- docs/design-system.md — `status_chip` has no text property: note that the label is set on the instance's text node to the story's label.
- docs/design-system.md — the Draft's `table_header` instances lack the `filters` part; document the filter-row pattern (DS `dropdown_field` + `input` search under the header).
- docs/decisions.md — add: "If a message in the Stories session is clearly a fix or a question, not a new story, handle it normally" (user's setup instruction, 2026-12-10).
- docs/decisions.md — add: in Arabic sentences use plain-digit numbers (e.g. 100128) or names, not mixed formats like 1447-00128, which flip in RTL.
