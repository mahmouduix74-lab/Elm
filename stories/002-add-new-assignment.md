# 002 — إضافة إسناد جديد (Add new assignment)

| Field | Value |
|---|---|
| Ticket | 200658 (UC021) |
| Product / module | Nusuk Imtithal — Assignments (إدارة الإسنادات) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page `4076:24` |
| Figma section | `4083:7656` "إضافة إسناد جديد — 200658" (title card `4083:7766`) |
| Status | Built in Draft, redone exactly per the story (2026-12-06) |

## User story
TODO: the full story text was given on 2026-12-06 but was not kept. The part below is the only
verbatim excerpt; the rest is reconstructed from the built screens, which follow the story's labels.

## Source text
Verbatim excerpt (the part the user asked about):

> * The user can select any of the filters, or only the Area; the bulk assignment is activated only when the Area is selected.
> * When the Area is selected, the system displays the "Bulk Assignment by Selected Filters / إسناد جماعي حسب الفلاتر المختارة" card, which shows the selected filters and states that all the matching locations will be assigned to the selected team or inspector .
> * When the bulk assignment is activated, the system hides the Location field, and it is displayed again only when the user clicks "Remove Area / إزالة المنطقة".

TODO: rest of the source text.

## Acceptance criteria
- AC1 — "إضافة إسناد جديد" button on the assignments list opens a full page with the stepper; the step is named "إضافة إسناد جديد" (no step name given in the story).
- AC2 — Two methods as a `content_switcher`: الإسناد بالفلاتر / الإسناد بنوع التقييم.
- AC3 — By filters: bulk assignment only when المنطقة is selected (excerpt above).
- AC4 — By evaluation type: Hajj and Umrah; Umrah adds شركة العمرة and البرامج.
- AC5 — Required-field errors and a success message.

## Fields and data
Labels and order as built (field order right → left, top → bottom). Placeholders are "اختر …".

**الإسناد بالفلاتر**
| # | Label | Control | Required | Rules / visibility |
|---|---|---|---|---|
| 1 | المنطقة | dropdown | TODO | Selecting it activates bulk assignment |
| 2 | نوع الموقع | dropdown | TODO | |
| 3 | الشركة | dropdown | TODO | |
| 4 | نقطة الخدمة | dropdown | TODO | |
| — | إزالة المنطقة | button among the filters | — | Shown when المنطقة is selected; clears it and shows الموقع again |
| — | إسناد جماعي حسب الفلاتر المختارة | infobox | — | Lists selected filters + "سيتم إسناد جميع المواقع المطابقة إلى الفريق أو المراقب المختار" |
| 5 | الموقع | multi-select dropdown ("اختر المواقع") | * | Hidden in bulk mode |
| 6 | نوع التقييم | dropdown | * | |
| 7 | الفريق | dropdown | * | |
| 8 | الحملات | dropdown | TODO | |
| 9 | المشرف | input, disabled | auto | Filled automatically |
| 10 | المراقبين | multi-select | TODO | |

**الإسناد بنوع التقييم**
| # | Label | Control | Required | Rules / visibility |
|---|---|---|---|---|
| 1 | الموقع | multi-select with "تحديد جميع المواقع" first | * | |
| 2 | نوع التقييم | dropdown | * | e.g. تقييم جاهزية المخيمات (حج), تقييم السكن (عمرة) |
| 3 | شركة العمرة | dropdown | TODO | Umrah only |
| 4 | البرامج | dropdown | TODO | Umrah only |
| 5 | الفريق | dropdown | * | |
| 6 | الحملات | dropdown | TODO | |
| 7 | المراقبين | multi-select | TODO | |
| 8 | المشرف | input, disabled | auto | |

Buttons: إسناد (primary) · إلغاء, pinned to the bottom.

## Business rules
- Bulk assignment is activated only when المنطقة is selected; the Location field is hidden until "إزالة المنطقة".
- The bulk card shows the selected filters and says all matching locations will be assigned to the selected team or inspector.
- Umrah evaluation types add شركة العمرة and البرامج.
- المشرف and المراقبين appear once الفريق is chosen (as built; they are absent on the empty form). TODO: confirm against the story.

## Flow
1. الإسنادات → المواقع غير المسندة → "إضافة إسناد جديد".
2. Choose method (content_switcher).
3. Fill fields → "إسناد".
4. Errors → fix → "إسناد" → back to the list with snackbar "تمت إضافة الإسناد بنجاح." and the stat cards updated.

## Screens
| # | Screen | Node | Source |
|---|---|---|---|
| 1 | الإسنادات — المواقع غير المسندة: زر إضافة إسناد جديد | `4133:11996` | Story |
| 2 | الإسناد بالفلاتر (فارغ) | `4082:5624` | Story |
| 3 | الإسناد بالفلاتر (إسناد جماعي بعد اختيار المنطقة) | `4133:9851` | Story |
| 4 | الإسناد بنوع التقييم: حج (قائمة المواقع مفتوحة) | `4082:5940` | Story |
| 5 | الإسناد بنوع التقييم: حج (مكتمل) | `4081:5438` | Story |
| 6 | الإسناد بنوع التقييم: عمرة (حقول إضافية) | `4082:6245` | Story |
| 7 | خطأ: حقول إلزامية فارغة | `4082:6562` | Story |
| 8 | تم الإسناد | `4083:6341` | Story |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | Empty form (screen 2) | Built |
| Loading | Dropdown options loading. Not built | Assumed — TODO |
| Error (validation) | Fields state=error + "الرجاء تعبئة الحقل المطلوب." (screen 7) | Built |
| Error (system) | Red snackbar on save failure. Not built | Assumed — TODO |
| Success | "تمت إضافة الإسناد بنجاح." on the list (screen 8) | Built |

## Edge cases
- Filters match no locations in bulk mode. **Assumed** — TODO: behaviour not defined.
- Umrah selected before choosing a company (البرامج empty). **Assumed** — not built (optional screen).

## Assumptions
- A1 — Filters other than المنطقة narrow the الموقع list (not stated in the story).
- A2 — The bulk card does not show a count of matching locations (the story doesn't ask for one).
- A3 — Sample data (names, teams, campaigns) is illustrative.

## Open questions / TODOs
- TODO: full source text of story 200658.
- TODO (BA): in method 1 without المنطقة, do the other filters only narrow the الموقع list?
- TODO (BA): is الفريق single- or multi-select?
- TODO: optional screens not built — Umrah before company selection; inspectors list open.
- TODO: required/optional marks for the fields marked TODO above.

## Proposed doc changes
- None.
