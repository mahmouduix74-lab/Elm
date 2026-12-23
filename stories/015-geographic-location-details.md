# 015 — تفاصيل الموقع (المواقع الجغرافية) — تبويب معلومات الموقع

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
- Other tabs (not in scope): التقييمات (table: رقم التقييم, اسم الحملة, تاريخ التقييم, الحالة), المفتشون (table: اسم المراقب, رقم الهوية الوطنية, رقم الجوال, البريد الإلكتروني, الفريق, الحالة, الإجراءات), سجل العمليات.

## Acceptance criteria
- AC1 — The details page opens on the first tab «معلومات الموقع», with the 4 tabs shown.
- AC2 — Three cards with the fields above, in the screenshots' order.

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
- A6 — Nav Bar copied from the location list on this page (group المواقع الجغرافية, page إدارة المواقع).

## Open questions / TODOs
- TODO: the map under «الموقع الجغرافي»: Nusuk Masar and Platforms Code have no map component, so it is not built.
- TODO: the other tabs (التقييمات, المفتشون, سجل العمليات) — not asked for.
- TODO: ticket / story number.

## Proposed doc changes
- `docs/design-system.md` — no map component in the libraries; decide the source for maps (location details).
- `docs/decisions.md` — confirm the screen width (1440 vs 1728) for new screens; recent requests used 1440.
