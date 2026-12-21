# 012 — عرض رخص جاهزية المخيمات — مسؤول الوزارة

| Field | Value |
|---|---|
| Ticket | Assumed: none given. Based on story 004 (UC067) |
| Product / module | Nusuk Imtithal — التشغيل والمتابعة › رخصة جاهزية المخيمات (Ministry official view) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     📊 Reports» |
| Figma section | Outer [4356:19692](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4356-19692) · inner [4356:19695](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4356-19695) · list [4356:19696](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4356-19696) |
| Status | Built in Draft (2026-12-21) |

## User story
> وعرض جاهزية المخيمات ابغا نفس اللي سويتها بس لمسؤول الوزارة فيه كم حقل مانحتاجهم نفس كذا

## Source text
The user's message, unedited:

```text
وعرض جاهزية المخيمات ابغا نفس اللي سويتها بس لمسؤول الوزارة فيه كم حقل مانحتاجهم نفس كذا

اعمل اللي بتقول عليه دا
```

With a screenshot of the live screen «رخصة جاهزية المخيمات» (side menu التشغيل والمتابعة › رخصة جاهزية المخيمات). What it shows:
- Stat cards: جميع المخيمات 1326 · المخيمات التي تم رفع رخصتها 1303 · المخيمات التي لم يتم رفع رخص جاهزيتها 23.
- Toolbar: بحث · التاريخ · الحالة · المشعر · نوع الحجاج · تصدير.
- Columns: رقم الطلب · اسم الشركة · المشعر · رقم الشاخص · رقم المربع · تاريخ الرفع · سبب الرفض · الحالة · (download icon).
- Statuses: معتمد · غير معتمد.

## Acceptance criteria
- AC1 — Same list as story 004, for the Ministry official.
- AC2 — Stat cards: جميع المخيمات · المخيمات التي تم رفع رخصتها · المخيمات التي لم يتم رفع رخص جاهزيتها.
- AC3 — Columns as in the screenshot: رقم الطلب · اسم الشركة · المشعر · رقم الشاخص · رقم المربع · تاريخ الرفع · سبب الرفض · الحالة · الإجراءات.
- AC4 — The only row action is downloading the license (screenshot).
- AC5 — Export (تصدير) and filters, as in the screenshot.

## Fields and data
| # | Column | DS `column` variant | Sample |
|---|---|---|---|
| 1 | رقم الطلب | `group_ID` | #1396 |
| 2 | اسم الشركة | `linked_groups` (text) | شركة أبراج مكة الفندقية |
| 3 | المشعر | `linked_groups` (text) | منى / عرفة |
| 4 | رقم الشاخص | `linked_groups` (text) | 7/520 |
| 5 | رقم المربع | `linked_groups` (text) | 46239 |
| 6 | تاريخ الرفع | `appointment_date` (Hijri + Gregorian) | 1448/03/25 · 2026/09/07 |
| 7 | سبب الرفض | `linked_groups` (text) | — / صورة الرخصة غير واضحة |
| 8 | الحالة | `status` (`status_chip`) | معتمد (active) / غير معتمد (rejected) |
| — | الإجراءات | `data_button`, icon = Nusuk Masar `icon/download` | تحميل الرخصة |

Compared with story 004, the Ministry official's list drops فئة الحجاج and the actions عرض التفاصيل, أرشفة, اعتماد, إعادة, رفض and تغيير إلى مرفوض. It adds سبب الرفض. This follows the screenshot.

## Business rules
- From story 004: stat cards are calculated from license statuses; only authorised users see the list; downloads and exports are logged in سجل العمليات.
- The Ministry official only views and downloads (screenshot) — **Assumed**.

## Flow
1. التشغيل والمتابعة › رخصة جاهزية المخيمات → list with stat cards.
2. Download icon in a row → the license file downloads (no screen).
3. تصدير → the list exports (no screen).

## Screens
| # | Screen | Purpose | Screen Template | Source |
|---|---|---|---|---|
| 1 | 1 — رخص جاهزية المخيمات (List 02) `4356:19696` | Stat cards + licenses table | List 02 · List with 3 KPIs, 1728 wide. Built from the housing list copy (List 01) with a KPI row of 3 DS `statistics_card` sharing the row equally, total first at the start | Screenshot |

## States
| State | Behaviour | Source |
|---|---|---|
| Empty / Loading / System error | Not built | Decision 2026-12-14 |
| Success | No action with a result screen | — |

## Edge cases
- A rejected license shows its reason in سبب الرفض; approved rows show «—». — **Assumed**

## Assumptions
- A1 — The Ministry official's screen follows the screenshot's columns and actions (not every field of story 004).
- A2 — Navigation and title from the screenshot: «التشغيل والمتابعة» › «رخصة جاهزية المخيمات».
- A3 — Statuses معتمد → `status_chip` active, غير معتمد → rejected (red); the chip text is set to the screenshot's words.
- A4 — Row action: the download icon in the table's `data_button` (icon swapped to `icon/download`), as in the screenshot. Config B with the icon changed.
- A5 — Toolbar: result count «1303 نتيجة», the filter button and تصدير. The screenshot's search box and filter dropdowns are reached from the filter button (template: filters only in the toolbar) — **Assumed**.
- A6 — Sample data (company names, numbers, dates, the rejection reason) partly from the screenshot, partly ours. Hijri dates are approximate.
- A7 — Paginator shown (user, 2026-12-20: on every list).
- A8 — The highlighted look of the total card: the DS `statistics_card` has no highlighted variant; all three use the same card.

## Open questions / TODOs
- TODO: ticket / UC number for the Ministry official view.
- TODO: does the Ministry official also see details (Eye) or only download?
- TODO: full status list for this view (only معتمد / غير معتمد seen).
- TODO: search box: the screenshot has one; decision 2026-11-04 says no search unless the story asks.
- Note: the housing screens (story 011) no longer have the table toolbar in Figma (removed after the build, not by this session); left as they are.

## Proposed doc changes
- `docs/product.md` (Instructions) — add the Ministry official (مسؤول الوزارة) view of رخصة جاهزية المخيمات under التشغيل والمتابعة: view, download and export only.
