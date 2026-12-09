# 003 — عرض تفاصيل الموقع للمواقع المسندة (Location details)

| Field | Value |
|---|---|
| Ticket | 200681 |
| Product / module | Nusuk Imtithal — Assignments (إدارة الإسنادات) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page `4076:24` |
| Figma section | `4149:10009` "عرض تفاصيل الموقع — 200681" (inner `4149:10010`) |
| Status | Built in Draft (2026-12-06) |

## User story
TODO: the full story text was given on 2026-12-06 but was not kept; the content below comes from the
session summary and the built screens.

## Source text
TODO: original text not preserved. Title as given: "عرض تفاصيل الموقع للمواقع المسندة".

## Acceptance criteria
- AC1 — Opened from the eye ("عرض التفاصيل") in the assigned or unassigned list.
- AC2 — Read-only location data: اسم الموقع · نوع الموقع · المدينة · اسم المفوض · رقم التصريح / المخيم ·
  رقم البوابة · شركة تقديم الخدمة / شركة العمرة · حالة الإسناد (تم الإسناد / لم يتم الإسناد).
- AC3 — Only when assigned: فئة التقييم · نوع التقييم · الفريق · المشرف · المراقبين · مصدر الإسناد
  (إدارة التشغيل / طلب زيارة ميدانية) · تاريخ ووقت الإسناد.
- AC4 — Back / رجوع returns to the list.

## Fields and data
| # | Label | Control | Visibility |
|---|---|---|---|
| 1 | اسم الموقع | label + value | Always |
| 2 | نوع الموقع | label + value | Always |
| 3 | المدينة | label + value | Always |
| 4 | اسم المفوض | label + value | Always |
| 5 | رقم التصريح / المخيم | label + value | Hidden for مطار and موقع إثرائي |
| 6 | رقم البوابة | label + value | Camp (مخيم) only |
| 7 | شركة تقديم الخدمة / شركة العمرة | label + value | Always |
| 8 | حالة الإسناد | status chip | Always |
| 9 | فئة التقييم | label + value | Assigned only |
| 10 | نوع التقييم | label + value | Assigned only |
| 11 | الفريق | label + value | Assigned only |
| 12 | المشرف | label + value | Assigned only |
| 13 | المراقبين | label + value | Assigned only |
| 14 | مصدر الإسناد | label + value | Assigned only |
| 15 | تاريخ ووقت الإسناد | label + value | Assigned only (e.g. "20/05/2026 — 10:30 ص") |

## Business rules
- Read-only screen; no editing.
- Visibility rules as in the table above.

## Flow
1. الإسنادات → tab → eye "عرض التفاصيل".
2. تفاصيل الموقع (breadcrumbs: إدارة الإسنادات / الإسنادات / تفاصيل الموقع).
3. Back arrow → the list.

## Screens
| # | Screen | Node | Source |
|---|---|---|---|
| 1 | الإسنادات — المواقع المسندة: عرض التفاصيل | `4149:10402` | Story |
| 2 | تفاصيل الموقع — مخيم (مسند) | `4149:11746` | Story |
| 3 | الإسنادات — المواقع غير المسندة: عرض التفاصيل | `4149:11635` | Story |
| 4 | تفاصيل الموقع — سكن (غير مسند) | `4149:11997` | Story |
| 5 | تفاصيل الموقع — مطار (غير مسند) | `4149:12248` | Story |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | A field with no value shows "—". Not built | Assumed — TODO |
| Loading | DS skeleton for the cards. Not built | Assumed — TODO |
| Error (validation) | n/a (read-only) | — |
| Error (system) | Location can't be loaded → red snackbar / back to list. Not built | Assumed — TODO |
| Success | Details shown (screens 2, 4, 5) | Built |

## Edge cases
- موقع إثرائي: permit/camp hidden like مطار. Not built as its own screen. **Assumed** covered by screen 5.

## Assumptions
- A1 — Back = the arrow button next to the title "تفاصيل الموقع" (no separate "رجوع" button).
- A2 — No card titles, since the story gives none; the assignment data is a second card with its header hidden.
- A3 — حالة الإسناد uses the DS status chip.
- A4 — "سكن" is used as the location type (as in the story), while the tables show "فندق".
- A5 — Sample names, numbers and dates are illustrative.

## Open questions / TODOs
- TODO: full source text of story 200681.
- TODO: "سكن" or "فندق" for the housing location type?
- TODO: separate "رجوع" button at the bottom, or the header arrow only?
- TODO: empty / loading / system-error states not built.

## Proposed doc changes
- docs/glossary.md — settle "سكن" vs "فندق" once the BA answers.
