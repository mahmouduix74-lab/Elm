# 001 — إدارة الإسنادات (Assignments list)

| Field | Value |
|---|---|
| Ticket | UC020 (use case). TODO: story ticket number |
| Product / module | Nusuk Imtithal — Assignments (إدارة الإسنادات) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page `4076:24` |
| Figma section | `4083:7409` "إدارة الإسنادات — UC020" |
| Status | Built in Draft |

## User story
TODO: the original story text was not kept in the repo. Content below is reconstructed from the
user's instructions and the built screens.

## Source text
TODO: original text not preserved. The user gave the assigned-table column list (2026-12-06) and asked
for the unassigned table to follow the same pattern ("طب المواقع غير المسنده اعملها زيها").

## Acceptance criteria
- AC1 — Page "الإسنادات" with breadcrumbs (إدارة الإسنادات / الإسنادات) and the "إضافة إسناد جديد" button.
- AC2 — Stat cards: إجمالي المواقع · إجمالي المواقع المسندة · إجمالي المواقع الغير مسندة ·
  إجمالي المواقع المسندة في منى · إجمالي المواقع المسندة في عرفة.
- AC3 — Tabs: المواقع المسندة / المواقع غير المسندة.
- AC4 — Assigned table columns (right → left): اسم الموقع · نوع الموقع · المدينة · نوع النسك ·
  رقم التصريح / المخيم (one column) · فئة التقييم (تقييم ذاتي / تقييم امتثال) · نوع التقييم · الفريق ·
  المشرف · المراقبين · شركة تقديم الخدمة / شركة العمرة · مصدر الإسناد · تاريخ آخر زيارة
  (`appointment_date`, Gregorian + Hijri) · الإجراءات.
- AC5 — Unassigned table columns: اسم الموقع · نوع الموقع · المدينة · نوع النسك · رقم التصريح / المخيم ·
  شركة تقديم الخدمة / شركة العمرة · تاريخ آخر زيارة · الإجراءات.
- AC6 — Cancel assignment (إلغاء الإسناد) with a confirmation; bulk cancel through the bulk-action bar.

## Fields and data
| # | Column | DS column variant | Notes |
|---|---|---|---|
| 1 | اسم الموقع | `{label}_name` | e.g. مخيم منى 7/12 |
| 2 | نوع الموقع | `{label}_name` | مخيم / فندق |
| 3 | المدينة | `{label}_name` | |
| 4 | نوع النسك | `{label}_name` | حج / عمرة |
| 5 | رقم التصريح / المخيم | `{label}_name` | "TS-4471 / 7/12"; "—" when no camp |
| 6 | فئة التقييم | `{label}_name` | تقييم ذاتي / تقييم امتثال (assigned only) |
| 7 | نوع التقييم | `{label}_name` | assigned only |
| 8 | الفريق | `{label}_name` | assigned only |
| 9 | المشرف | `{label}_name` | assigned only. TODO: switch to the `name` variant? (open question) |
| 10 | المراقبين | `{label}_name` | assigned only |
| 11 | شركة تقديم الخدمة / شركة العمرة | `{label}_name` | |
| 12 | مصدر الإسناد | `{label}_name` | إدارة التشغيل / طلب زيارة ميدانية (assigned only) |
| 13 | تاريخ آخر زيارة | `appointment_date` | Gregorian + Hijri |
| — | الإجراءات | actions | eye (عرض التفاصيل) + "···" |
| — | (selection) | `checkbox` | assigned list |

## Business rules
- Cancel assignment: the location returns to unassigned and its assignment data is removed.
  Confirmation text: "هل أنت متأكد من إلغاء إسناد الموقع «…»؟ سيعود الموقع غير مسند وتُحذف بيانات إسناده
  (نوع التقييم والفريق والمشرف)." Buttons: تأكيد / إلغاء.
- After cancelling: snackbar "تم إلغاء إسناد الموقع بنجاح." and the stat cards update.

## Flow
1. الإسنادات → tab المواقع المسندة (default) or المواقع غير المسندة.
2. Eye → location details (story 003). "إضافة إسناد جديد" → story 002.
3. Select rows → bulk bar ("تم تحديد n" · "إلغاء التحديد" · "إلغاء الإسناد").
4. "إلغاء الإسناد" → confirm modal → success snackbar.

## Screens
| # | Screen | Node | Source |
|---|---|---|---|
| 1 | الإسنادات — المواقع المسندة (bulk bar by the user `4116:47203`) | `4076:25` | Story |
| 2 | الإسنادات — المواقع غير المسندة | `4080:4798` | Story |
| 3 | الإسنادات — تأكيد إلغاء الإسناد | `4099:5459` | Story. TODO: confirm the modal text came from the story |
| 4 | الإسنادات — تم إلغاء الإسناد | `4099:5796` | Story. TODO: confirm the snackbar text came from the story |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | No locations in a tab. Not built | Assumed — TODO |
| Loading | DS skeleton for cards and table. Not built | Assumed — TODO |
| Error (validation) | n/a (no inputs) | — |
| Error (system) | Red snackbar if cancel fails. Not built | Assumed — TODO |
| Success | "تم إلغاء إسناد الموقع بنجاح." | Built |

## Edge cases
- Very long names in المراقبين → truncate in the cell. **Assumed**
- Location with no camp number → "—" in رقم التصريح / المخيم (as built). **Assumed**

## Assumptions
- A1 — Sample data (names, numbers, totals of 170) is illustrative.
- A2 — Columns other than the date use `{label}_name`.

## Open questions / TODOs
- TODO: original story text and ticket number.
- TODO: the "إجمالي المواقع المسندة في عرفة" stat card overflows past the left edge of the screen (also in the 200681 copy) — fix?
- TODO: should المشرف use the `name` column variant?
- TODO: empty / loading / system-error states not built.

## Proposed doc changes
- None.
