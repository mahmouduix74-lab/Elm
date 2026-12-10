# 006 — عرض قائمة تقارير تأكيد جاهزية المخيمات

| Field | Value |
|---|---|
| Ticket | UC069 (use case 19.3). TODO: story ticket number |
| Product / module | Nusuk Imtithal — التقارير › تقارير تأكيد جاهزية المخيمات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     📊 Reports» |
| Figma section | [4186:13314](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4186-13314) (inner section [4186:13315](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4186-13315)) |
| Status | Built in the Draft file (2026-12-10) |

## User story
> كـ مستخدم مخول (إدارة نسك امتثال: مسؤول النظام / إدارة الجودة)، أريد عرض ومتابعة تقارير تأكيد جاهزية المخيمات،
> ومراجعة حالة الجاهزية وحالة الاعتماد الخاصة بكل مخيم قبل بدء التشغيل، مع إمكانية البحث والتصفية والتصدير.

## Source text
```text
19.3 عرض قائمة تقارير تأكيد جاهزية المخيمات
UC069


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول عرض ومتابعة تقارير تأكيد جاهزية المخيمات، ومراجعة حالة الجاهزية وحالة الاعتماد الخاصة بكل مخيم قبل بدء التشغيل، مع إمكانية البحث والتصفية والتصدير.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
إدارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة تقارير تأكيد جاهزية المخيمات.

الخطوات
	
ينتقل إلى التقارير> تقارير تأكيد جاهزية المخيمات.
يقوم النظام باسترجاع وعرض مؤشرات الجاهزية الخاصة بالمخيمات.
يعرض النظام المؤشرات التالية:
• إجمالي المخيمات.
• المخيمات الجاهزة.
• المخيمات غير الجاهزة.
يعرض النظام قائمة التقارير في جدول يحتوي على البيانات التالية:
عنوان التقرير.
 اسم الشركة.
 اسم المشعر.
 الدولة.
الباقة.
رقم الشاخص (رقم الشارع / رقم المربع)..
 رقم مركز الضيافة.
 تاريخ التقرير.
الحالة.
 حالة الاعتماد.
 الإجراءات.
تتضمن الإجراءات:
عرض التفاصيل
اعتماد التقرير
رفض التقرير في حال كانت الحالة بانتظار المراجعة (مع إضافة سبب الرفض)
إعادة
طباعة التقرير
أرشفة التقرير
يوفر النظام أدوات البحث والتصفية لجميع الحقول

قواعد العمل
	
يتم احتساب مؤشرات الجاهزية تلقائياً بناءً على البيانات المسجلة.
يجب عرض حالة جاهزية وحالة اعتماد لكل تقرير.
يمكن تصفية التقارير حسب الشركة أو الحالة أو حالة الاعتماد.
تقتصر صلاحية عرض التقارير على المستخدمين المخولين.
يتم تحديث المؤشرات الإحصائية تلقائياً عند تغيير حالة أي تقرير.
يدعم النظام تصدير نتائج التقارير وفق الصلاحيات الممنوحة للمستخدم.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية)

المخرجات
	
•           تم عرض قائمة تقارير جاهزية المخيمات بنجاح.
•           تمكن المستخدم من الاطلاع على حالة التقارير والبحث عنها وتصديرها.


ملاحظة
	
تستخدم هذه الشاشة لمتابعة جاهزية المخيمات والتحقق من استكمال متطلبات التشغيل والاعتماد قبل بدء الموسم، مع توفير مؤشرات فورية عن مستوى الجاهزية العام.
```

## Acceptance criteria
- AC1 — Navigation: التقارير › تقارير تأكيد جاهزية المخيمات.
- AC2 — Stat cards: إجمالي المخيمات · المخيمات الجاهزة · المخيمات غير الجاهزة; they update automatically when a
  report status changes.
- AC3 — Table columns: عنوان التقرير · اسم الشركة · اسم المشعر · الدولة · الباقة · رقم الشاخص (رقم الشارع / رقم المربع) ·
  رقم مركز الضيافة · تاريخ التقرير · الحالة · حالة الاعتماد · الإجراءات.
- AC4 — Actions: عرض التفاصيل · اعتماد التقرير · رفض التقرير (only when the status is بانتظار المراجعة, with a reason) ·
  إعادة · طباعة التقرير · أرشفة التقرير.
- AC5 — Search and filter on all fields (story names الشركة · الحالة · حالة الاعتماد).
- AC6 — Export of the results, by permission.

## Fields and data
| # | Column (as in story) | DS `column` variant | Sample |
|---|---|---|---|
| 1 | عنوان التقرير | `{label}_name` | تأكيد جاهزية مخيم 12 / 45 (**Assumed**) |
| 2 | اسم الشركة | `{label}_name` | شركة الضيافة المتميزة |
| 3 | اسم المشعر | `{label}_name` | منى / عرفات |
| 4 | الدولة | `{label}_name` | إندونيسيا، باكستان، مصر… |
| 5 | الباقة | `{label}_name` | TODO: values. Sample الباقة الذهبية (**Assumed**) |
| 6 | رقم الشاخص (رقم الشارع / رقم المربع) | `{label}_name` | 12 / 45 |
| 7 | رقم مركز الضيافة | `commercial_registration_number` (Number) | 205 |
| 8 | تاريخ التقرير | `appointment_date` (Gregorian + Hijri) | 2026/05/20 · 1447/12/03 |
| 9 | الحالة (readiness) | `status` chip | جاهز / غير جاهز (**Assumed** labels, from "المخيمات الجاهزة / غير الجاهزة") |
| 10 | حالة الاعتماد | `sub-status` (text + dot) | بانتظار المراجعة · معتمد · مرفوض · معاد (**Assumed** list) |
| — | الإجراءات | `data_button` eye + "···", sticky | |

## Business rules
- Readiness stat cards are calculated automatically from the recorded data and update when any report status changes.
- Each report shows a readiness status and an approval status.
- Filter by company, status or approval status.
- Only authorised users can view the reports.
- Export follows the user's permissions.
- Data shows in the user's preferred language.
- From UC070: a report can be approved only when its readiness is "جاهز"; after approval it cannot be rejected.

## Flow
1. Nav التقارير › تقارير تأكيد جاهزية المخيمات → list (default).
2. Eye → report details (story 007).
3. "···" by status:
   - جاهز + بانتظار المراجعة: اعتماد التقرير · رفض التقرير · إعادة · طباعة التقرير · أرشفة التقرير.
   - غير جاهز + بانتظار المراجعة: رفض التقرير · إعادة · طباعة التقرير · أرشفة التقرير (اعتماد hidden, UC070 rule).
   - معتمد: طباعة التقرير · أرشفة التقرير (**Assumed**).
4. اعتماد → confirmation modal (**Assumed**) → list, green snackbar, حالة الاعتماد = معتمد.
5. رفض → modal with a required reason → list, snackbar, حالة الاعتماد = مرفوض.
6. إعادة → confirmation modal (**Assumed**, no reason since the story gives none) → list, snackbar, حالة الاعتماد = معاد.
7. أرشفة → confirmation modal (**Assumed**) → row leaves the list.
8. طباعة → the browser print dialog (no screen).
9. Search / filter → matching rows; no match → empty result.

## Screens
In flow order (row 1 left → right, then row 2).

| # | Frame | Node |
|---|---|---|
| 1 | 1 — قائمة تقارير تأكيد جاهزية المخيمات | [4186:13318](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4186-13318) |
| 2 | 2 — قائمة الإجراءات — تقرير جاهز بانتظار المراجعة | [4191:14237](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-14237) |
| 3 | 3 — اعتماد التقرير (Assumed) | [4191:14610](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-14610) |
| 4 | 4 — تم اعتماد التقرير (Assumed) | [4191:14801](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-14801) |
| 5 | 5 — رفض التقرير | [4191:15202](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-15202) |
| 6 | 6 — رفض التقرير — سبب الرفض مطلوب (Assumed) | [4191:15413](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-15413) |
| 7 | 7 — إعادة التقرير (Assumed) | [4191:15619](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-15619) |
| 8 | 8 — قائمة الإجراءات — تقرير معتمد | [4191:15781](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-15781) |
| 9 | 9 — قائمة الإجراءات — تقرير غير جاهز | [4191:16144](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-16144) |
| 10 | 10 — أرشفة التقرير (Assumed) | [4191:16507](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4191-16507) |
| 11 | 11 — البحث والتصفية | [4196:22435](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4196-22435) |
| 12 | 12 — لا توجد نتائج (Assumed) | [4196:23533](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4196-23533) |
| 13 | 13 — حالة فارغة (Assumed) | [4196:24640](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4196-24640) |
| 14 | 14 — جاري التحميل (Assumed) | [4196:25576](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4196-25576) |
| 15 | 15 — خطأ في النظام (Assumed) | [4196:26507](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4196-26507) |

### Definition of Done check (2026-12-10)
- Passed: story file with source text unedited; assumptions marked; DS components only (Nusuk Masar; Platforms Code `Skeleton` for loading); arabic / desktop variants; RTL 1440; nav_bar 946 not stretched; frames for assumed states named "(Assumed)"; screenshots checked.
- Open (see TODOs): loading skeleton source not confirmed; red confirm button is the existing pattern (primary `button` with ruby fill), no DS destructive variant; no connectors between screens (FigJam-only tool); libraries assumed up to date.

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | No reports yet: stat cards 0, empty table message | Assumed |
| Empty (search) | No report matches | Assumed |
| Loading | DS skeleton | Assumed |
| Error (validation) | Reject reason empty → text area error "الرجاء تعبئة الحقل المطلوب." | Assumed |
| Error (system) | Red snackbar | Assumed |
| Success | Green snackbar; status and stat cards update | Story (cards) / Assumed (texts) |

## Edge cases
- Approve on a "غير جاهز" report is not offered (UC070 rule) — Story (UC070).
- Reject only while بانتظار المراجعة — Story.

## Assumptions
- A1 — الحالة = readiness (جاهز / غير جاهز) as the main status chip; حالة الاعتماد as the sub-status (DS rule: one main status per row).
- A2 — Approval statuses: بانتظار المراجعة · معتمد · مرفوض · معاد.
- A3 — Actions per status as in the Flow.
- A4 — Approve, return and archive use confirmation modals; texts are ours.
- A5 — Wide table: sticky actions column, the rest scrolls horizontally from the right.
- A6 — Sample data is illustrative.
- A7 — Chips: الحالة uses `status_chip` active (جاهز) / rejected (غير جاهز); حالة الاعتماد uses `subtatus_chip` with dot colours: blue = بانتظار المراجعة / معاد, green = معتمد, red = مرفوض. Labels set on the instances.
- A8 — Filter row under the DS `table_header`: `dropdown_field` اسم الشركة · الحالة · حالة الاعتماد + `input` search (story: filter by company, status, approval status).
- A9 — The "···" menu (DS `context_menu`) shows 4 items; the 5th (أرشفة التقرير) is reached with its scrollbar.
- A10 — Confirmation texts name the company, not the camp number, so they read correctly in RTL.

## Open questions / TODOs
- TODO: story ticket number (only UC069 given).
- TODO: does «إعادة» need a reason (like returning a license in UC067)?
- TODO: values of الباقة; the full approval-status list.
- TODO: where archived reports go.
- TODO: confirm Platforms Code `Skeleton` for loading states.
- TODO: source of the red confirm button.
- TODO: connectors between the screens (not added).

## Proposed doc changes
- docs/product.md — add تقارير تأكيد جاهزية المخيمات rules under the Reports module.
- docs/glossary.md — add مركز الضيافة, الباقة, حالة الجاهزية, حالة الاعتماد.
- docs/design-system.md — `subtatus_chip` dot colours per value (blue: Awaiting approval/payment (contract); green: … (cancel); red: Voucher expired, Cancellation request completed, Request not reviewed, Replaced contract).
