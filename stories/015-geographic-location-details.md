# 015 — تفاصيل الموقع (المواقع الجغرافية) — كل التابات

| Field | Value |
|---|---|
| Ticket | Assumed: none given |
| Product / module | Nusuk Imtithal — المواقع الجغرافية › إدارة المواقع |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «🚩 Geographic Configurations» `2060:6` |
| Figma section | «عرض تفاصيل الموقع — معلومات الموقع» [4414:35553](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4414-35553) (inner `4414:35556`) |
| Status | Draft |

## User story
> دي تفاصيل الموقع اعملها في المواقع الجغرافيه اول تاب بس بالديزاين بتاعنا اوكي خد الداتا بس
> وامشي علي التعليمات بتاعتنا

## Source text
```
دي تفاصيل الموقع اعملها في المواقع الجغرافيه اول تاب بس بالديزاين بتاعنا اوكي خد الداتا بس
وامشي علي التعليمات بتاعتنا
```
Sent with 5 screenshots of the live product (references only; decision 2026-11-03):
- Header: breadcrumbs «الرئيسية › نسك إمتثال › المواقع الجغرافية › المواقع › تفاصيل الموقع», back button, title «تفاصيل الموقع», status «مسند».
- Tabs: معلومات الموقع · التقييمات · المفتشون · سجل العمليات.
- معلومات الموقع:
  - البيانات الأساسية: اسم الموقع · نوع الموقع · رقم المخيم / اسم السكن · المدينة · المنطقة · نقطة الخدمة · شركة تقديم الخدمة · رقم جوال ممثل الشركة · رقم مركز الضيافة · مدير المركز · نائب مدير مركز الضيافة · رقم جوال مدير المركز · رقم جوال نائب مدير مركز الضيافة.
  - معلومات الحجاج والباقة: الباقة · عدد الحجاج / المعتمرين · الطاقة الاستيعابية القصوى.
  - الموقع الجغرافي: العنوان التفصيلي · خط الطول · خط العرض, and a map.
- Other tabs (added 2026-12-23, «تمام كمل كل التابات»): التقييمات (table: رقم التقييم, اسم الحملة, تاريخ التقييم, الحالة), المفتشون (table: اسم المراقب, رقم الهوية الوطنية, رقم الجوال, البريد الإلكتروني, الفريق, الحالة, الإجراءات), سجل العمليات.

Follow-up message (2026-12-23):
```
تمام كمل كل التابات
```

Follow-up message (2026-12-23), on our TODO «الأكشنز بتاعة المفتشين: هي إيه، وينفع تتحط جوه التاب ولا لأ؟»:
```
اعملها
```

## Acceptance criteria
- AC1 — The details page opens on the first tab «معلومات الموقع», with the 4 tabs shown.
- AC2 — Three cards with the fields above, in the screenshots' order.
- AC3 — التقييمات: table رقم التقييم · اسم الحملة · تاريخ التقييم · الحالة.
- AC4 — المفتشون: table اسم المراقب · رقم الهوية الوطنية · رقم الجوال · البريد الإلكتروني · الفريق · الحالة (· الإجراءات).
- AC5 — سجل العمليات: the location's activity log.
- AC6 — المفتشون has a الإجراءات column; «···» opens the row actions.

## Fields and data
| Card | Fields (label as in the screenshots) | Control |
|---|---|---|
| البيانات الأساسية | 13 fields above | read-only label / value pairs (Details Example card) |
| معلومات الحجاج والباقة | الباقة · عدد الحجاج / المعتمرين · الطاقة الاستيعابية القصوى | same |
| الموقع الجغرافي | العنوان التفصيلي · خط الطول · خط العرض | same |

## Screens
| # | Screen | Purpose | Screen Template | Node |
|---|---|---|---|---|
| 1 | تفاصيل الموقع — تبويب معلومات الموقع | Header (back, title, status «مسند»), tabs, 3 data cards | Details (copied from the Details Example in the Draft, via the evaluation details screen `4394:5575`) | [4414:35557](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4414-35557) |
| 2 | تفاصيل الموقع — تبويب التقييمات | Table card «التقييمات» (3 rows) + paginator | Details 06 (table card copied from the Example's local table `4287:111833`) | [4418:37442](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4418-37442) |
| 3 | تفاصيل الموقع — تبويب المفتشون | Table card «المفتشون» (2 rows) + paginator | Details 06 (same) | [4418:38335](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4418-38335) |
| 3a | تفاصيل الموقع — المفتشون: قائمة الإجراءات | «···» opens `context_menu` with «إلغاء التعيين» | Details 06 + row configuration B | [4426:177907](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4426-177907) |
| 3b | تفاصيل الموقع — المفتشون: تأكيد إلغاء التعيين | Popup 01 over the unchanged tab (modal copied from story 010 `4321:1506`) | Popup 01 | [4426:178155](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4426-178155) |
| 3c | تفاصيل الموقع — المفتشون: تم إلغاء التعيين | Row removed, success snackbar «تم إلغاء تعيين المراقب بنجاح.» | Details 06 | [4426:178308](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4426-178308) |
| 4 | تفاصيل الموقع — تبويب سجل العمليات | Date-first activity log (3 entries) | Details + the log card from story 014 (`4394:8790`) | [4418:39225](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4418-39225) |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty values | «—» | Screenshot («---») |
| Loading / error | Not built (decision 2026-12-14) | — |

## Assumptions
- A1 — Width **1440**, like the other screens on this page (location list `2205:60494`) and the latest stories; the docs say 1728. Nav Bar 946 (user, 2026-12-22).
- A2 — No timeline: a location has no workflow. The Example's timeline is hidden, not deleted.
- A3 — Status «مسند» on `status_chip` `active` (label set on the chip text), as in story 003.
- A4 — Breadcrumbs follow our rule group / list / current: المواقع الجغرافية / إدارة المواقع / تفاصيل الموقع (the list page is named «إدارة المواقع» in the nav).
- A5 — Data from the screenshots, except two test values replaced with real-looking ones (decision 2026-10-12): المنطقة «هيا» → «العزيزية», نقطة الخدمة «شيسيشسي» → «نقطة خدمة 4». «---» shown as «—».
- A7 — Tables in the tabs are the Details 06 Example's local table. Details 06 allows no row actions; on the user's «اعملها» (2026-12-23) المفتشون got a الإجراءات column anyway (row configuration B: «···» only, the list's `data_button` with the Eye hidden).
- A11 — The only action is «إلغاء التعيين» (unassign the inspector from this location), the same action as story 010; it confirms in Popup 01, then the row disappears with a success snackbar. Popup text: «هل أنت متأكد من إلغاء تعيين المراقب … من موقع …؟».
- A8 — Statuses: تقييم «معتمد» = `active`, «مُعاد» = `returned`; مراقب «فعال» = `active` (labels set on the chip text).
- A9 — Table rows and log entries: sample data (screenshot names and numbers where shown; evaluation numbers, campaigns, dates and log actions Assumed). Log actions «إضافة إسناد» / «إلغاء إسناد».
- A10 — Paginator shows one page (3 and 2 rows).
- A6 — Nav Bar copied from the location list on this page (group المواقع الجغرافية, page إدارة المواقع).

## Review (2026-12-30)
- Card fills bound to `white`; popup question text styled Body/M.

## Open questions / TODOs
- Map: the user added the Draft's map pattern «Flow 2 - Map» (`4415:74457`) inside «الموقع الجغرافي» (2026-12-30). A frame «Tryb_izolacji» (487×783) also sits in the screen's Content; TODO: confirm it is intended.
- TODO: confirm the inspector actions (only «إلغاء التعيين» assumed) and whether Details 06 should allow row actions.
- TODO: real evaluation statuses and log action names for a location.
- TODO: ticket / story number.

## Proposed doc changes
- `docs/design-system.md` — no map component in the libraries; decide the source for maps (location details).
- `docs/design-system/screen-templates.md` / `docs/decisions.md` — Details 06 tables may have row actions (configuration B) when the user asks (2026-12-23, «اعملها»).
- `docs/decisions.md` — confirm the screen width (1440 vs 1728) for new screens; recent requests used 1440.
