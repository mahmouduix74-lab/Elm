# 013 — 14.4 إدارة التقييمات

| Field | Value |
|---|---|
| Ticket | UC051 |
| Product / module | Nusuk Imtithal — إدارة التقييمات (Evaluations) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     ✅ Evaluations» [4368:7355](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4368-7355) |
| Figma section | «إدارة التقييمات — UC051» [4368:7356](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4368-7356) (inner [4368:7359](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4368-7359)) |
| Status | Draft |

## User story
> تتيح هذه الخاصية للمستخدم المخول عرض بيانات التقييمات المسجلة في النظام بشكل شامل.

Sent with UC052 (`stories/014-evaluation-details.md`) and the instruction «اشتغل بسايز ١٤٤٠».

## Source text
```
14.4 إدارة التقييمات
UC051


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول عرض بيانات التقييمات المسجلة في النظام بشكل شامل.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
إدارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية الوصول إلى إدارة التقييمات.

الخطوات
	
ينتقل المستخدم إلى شاشة " التقييمات ".
يعرض النظام تبويبين: "تقييم امتثال" و"التقييم الذاتي".
عند اختيار أحد التبويبين، يعرض النظام بطاقات إحصائية علوية:
بطاقة "إجمالي التقييمات ": تعرض العدد الكلي للتقييمات.
بطاقة " التقييمات بانتظار الاعتماد": تعرض عدد ونسبة التقييمات التي بانتظار المراجعة.
بطاقة " التقييمات المعتمدة": تعرض عدد ونسبة التقييمات المعتمدة.
بطاقة " التقييمات المرفوضة": تعرض عدد ونسبة التقييمات المرفوضة.
بطاقة " التقييمات المُعادة": تعرض عدد ونسبة التقييمات المُعادة.
 
يعرض النظام قائمة التقييمات، وتتضمن البيانات التالية:
رقم التقييم
 نوع التقييم
الحملة
 اسم المشرف
 اسم المراقب
 شركة تقديم الخدمة /شركة العمرة
 نوع النسك (حج، عمرة)
 المدينة
 المنطقة
 نقطة الخدمة
 تاريخ التقييم (هجري)
 تاريخ التقييم (ميلادي)
 الاستبانة
 السكن
 مركز الضيافة
 المخيم
 عدد الحجاج/المعتمرين
مرات التقييم
نسبة تقييم امتثال
الحالة
 الإجراءات.
عند الضغط على "الإجراءات" لسجل تقييم، ينفذ النظام العملية المطلوبة:
عرض تفاصيل التقييم
أرشفة التقييم
طباعة
يوفر النظام خاصية البحث والتصفية لجميع الحقول.
يقوم المستخدم بإدخال أو اختيار معايير البحث أو التصفية المطلوبة.
يعرض النظام النتائج المطابقة للمعايير المحددة.

قواعد العمل
	
يقتصر الوصول إلى إدارة التقييمات على المستخدمين المخولين فقط.
يجب أن يتم عرض أحدث بيانات التقييمات المسجلة في النظام.
يجب أن يدعم النظام البحث والتصفية والتصدير لجميع بيانات الشاشة.
حقل "الحالة" يعكس المرحلة الحالية للتقييم.
حقول السكن/مركز الضيافة/المخيم تظهر بحسب نوع الموقع المرتبط فعلياً بالتقييم.
يتم تحديث بطاقات الإحصائيات تلقائياً بناءً على حالة كل تقييم.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية).

المخرجات
	
تم عرض بيانات التقييمات بنجاح.

ملاحظة
	
تعرض الشاشة بطاقات إحصائية وجدول شامل لبيانات التقييمات، مع إمكانية البحث والتصفية والتصدير والاطلاع على تفاصيل كل تقييم عبر تبويبي "تقييم امتثال" و" التقييم الذاتي".
```
Note given with the story: «اشتغل بسايز ١٤٤٠».

## Acceptance criteria
- AC1 — The screen «التقييمات» shows two tabs: «تقييم امتثال» and «التقييم الذاتي».
- AC2 — Each tab shows 5 stat cards: إجمالي التقييمات · التقييمات بانتظار الاعتماد · التقييمات المعتمدة · التقييمات المرفوضة · التقييمات المُعادة (count, and percentage for the last four).
- AC3 — The list shows the 20 data fields in the story's order, then الإجراءات.
- AC4 — الإجراءات: عرض تفاصيل التقييم · أرشفة التقييم · طباعة.
- AC5 — Search and filter on all fields; export of the screen data.
- AC6 — الحالة reflects the evaluation's current stage; السكن / مركز الضيافة / المخيم show by the linked location type.

## Fields and data
| # | Label (as in story) | Control / DS component | Rules / visibility |
|---|---|---|---|
| 1 | رقم التقييم | `column` {label}_name | |
| 2 | نوع التقييم | `column` {label}_name | |
| 3 | الحملة | `column` {label}_name | |
| 4 | اسم المشرف | `column` {label}_name | |
| 5 | اسم المراقب | `column` {label}_name | |
| 6 | شركة تقديم الخدمة /شركة العمرة | `column` {label}_name | |
| 7 | نوع النسك (حج، عمرة) | `column` {label}_name | |
| 8 | المدينة | `column` {label}_name | |
| 9 | المنطقة | `column` {label}_name | |
| 10 | نقطة الخدمة | `column` {label}_name | |
| 11 | تاريخ التقييم (هجري) | `column` request_date (YYYY/MM/DD) | **Assumed**: the second date line is hidden, since the story splits Hijri and Gregorian into two columns |
| 12 | تاريخ التقييم (ميلادي) | `column` request_date (YYYY/MM/DD) | as above |
| 13 | الاستبانة | `column` {label}_name | |
| 14 | السكن | `column` {label}_name | «—» when the location is not housing (**Assumed** display) |
| 15 | مركز الضيافة | `column` {label}_name | «—» when not applicable (**Assumed**) |
| 16 | المخيم | `column` {label}_name | «—» when not applicable (**Assumed**) |
| 17 | عدد الحجاج/المعتمرين | `column` quantity | |
| 18 | مرات التقييم | `column` quantity | |
| 19 | نسبة تقييم امتثال | `column` {label}_name (n%); the set has no Percentage variant | |
| 20 | الحالة | `status_chip` | معتمد = `active`, بانتظار الاعتماد = `awaiting_Approval`, مُعاد = `returned`, مرفوض = `rejected` (labels set on the chip text) |
| 21 | الإجراءات | `data_button` configuration A (Eye + ···) | Eye = عرض تفاصيل التقييم; ··· = أرشفة التقييم · طباعة (**Assumed** split) |

## Business rules
- Access only for authorised users; show the latest data.
- Search, filter and export for all the screen's data.
- Stat cards update from each evaluation's status.
- Data in the user's preferred language (Arabic or English).

## Flow
1. Nav «إدارة التقييمات › التقييمات» → list, tab «تقييم امتثال» selected.
2. Eye → «تفاصيل التقييم» (UC052, story 014).
3. ··· → context menu: أرشفة التقييم · طباعة.

## Screens
| # | Screen | Purpose | Screen Template | Node |
|---|---|---|---|---|
| 1 | التقييمات — تقييم امتثال | Tabs, 5 KPI cards, toolbar (count, filter, تصدير), 21-column table that scrolls horizontally, paginator | List 04 · List with more than 4 KPIs (copied from the Draft camps list, story 010) | [4368:7360](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4368-7360) |
| 2 | التقييمات — قائمة الإجراءات | ··· opened on row 1: أرشفة التقييم, طباعة | List 04 + `context_menu` | [4375:3301](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4375-3301) |

Frame width **1440** (user: «اشتغل بسايز ١٤٤٠»).

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | Not built (decision 2026-12-14) | — |
| Loading | Not built (decision 2026-12-14) | — |
| Error (validation) | None on this screen | — |
| Error (system / business rule) | Not built | — |
| Success | List shown with data | Story («تم عرض بيانات التقييمات بنجاح») |

## Edge cases
- Location type decides which of السكن / مركز الضيافة / المخيم has a value — shown with «—» in the others — **Assumed** display.
- التقييم الذاتي tab: same layout; content not built separately — **Assumed**.

## Assumptions
- A1 — Built at 1440 wide (the user's instruction for this story), not 1728.
- A2 — KPI row: the total is a `statistics_card` (first, highlighted); the four status cards are the Example's local gauge tiles (`bigTile`, copied from the Draft), titled exactly as the story, with the count and percentage («312 (25%)») and the gauge at that ratio.
- A3 — Sample data (EV-24001…EV-24006, names, companies, numbers) is illustrative.
- A4 — Dates use the `request_date` column with one date line each (Hijri column, Gregorian column).
- A5 — Eye opens the details; أرشفة التقييم and طباعة live under ···.
- A6 — The toolbar's filter button stands for "البحث والتصفية"; filter / search result states are not built (decision 2026-12-14).
- A7 — Status labels («معتمد», «بانتظار الاعتماد», «مُعاد», «مرفوض») set on the `status_chip` text; the library variants show other labels.

## Review fixes (2026-12-22)
After the user's review:
- Columns: text → `{label}_name` (the «name» suffix hidden), dates → `request_date`, status → `status` (they were all `linked_groups`).
- KPI titles exactly as the story; percentage moved next to the count in gauge tiles.
- Result count 1,248, the same as the total card.
- Tab gap 24 (Example), bound to spacing_XL.
- Still built from the camps list copy (story 010), not a fresh List 04 Example: the List 04 Example is not in the Draft and can't be copied across files by script.

## Side navigation
- 2026-12-22 — Nav Bar kept at its component height **946**, not stretched to the screen height (user: «طول السايد بار … طوله ثابت 946 من غير ما يتمط … عايزه كدا»), as in stories 004–007.

## Open questions / TODOs
- TODO: the full list of evaluation statuses (the story names only the four in the cards).
- TODO: what أرشفة التقييم does (confirmation? where archived evaluations go) and the print layout.
- TODO: whether التقييم الذاتي has different columns or cards.
- TODO: a date column variant that holds Hijri and Gregorian separately.

## Proposed doc changes
- `docs/decisions.md` — 2026-12-21: for stories 013–014 the user said «اشتغل بسايز ١٤٤٠» (build at 1440). Record it, and confirm whether 1440 now replaces 1728 for all new screens or only for these stories.
- `docs/design-system.md` — status_chip label mapping for evaluations: معتمد = active, بانتظار الاعتماد / بانتظار المراجعة = awaiting_Approval, مُعاد = returned, مرفوض = rejected.
- `docs/decisions.md` / `docs/design-system.md` §4 — 2026-12-22: the user chose the older rule for the side navigation: `Nav Bar` keeps its component height 946, never stretched (decision 2026-11-26). This replaces the Screen Template rule «Nav Bar 268 × the screen height» recorded on 2026-12-17; update the Superseded table, the Shell rule and the DoD line «Nav Bar 268 on the right».
