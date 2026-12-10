# 005 — عرض تفاصيل رخصة جاهزية المخيم

| Field | Value |
|---|---|
| Ticket | UC068 (use case 19.2). TODO: story ticket number |
| Product / module | Nusuk Imtithal — التقارير › رخص جاهزية المخيمات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     📊 Reports» |
| Figma section | [4182:11330](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4182-11330) (inner section [4182:11331](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4182-11331)) |
| Status | Built in the Draft file (2026-12-10) |

## User story
> كـ مستخدم مخول (إدارة نسك امتثال: مسؤول النظام / إدارة الجودة)، أريد عرض تفاصيل رخصة جاهزية المخيم
> والاطلاع على معلومات الاعتماد والجهة المستفيدة وحالة الرخصة، مع إمكانية تصدير الرخصة أو استعراض نسخة PDF الخاصة بها.

## Source text
```text
19.2 عرض تفاصيل رخصة جاهزية المخيم
UC068


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول عرض تفاصيل رخصة جاهزية المخيم والاطلاع على معلومات الاعتماد والجهة المستفيدة وحالة الرخصة، مع إمكانية تصدير الرخصة أو استعراض نسخة PDF الخاصة بها.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
إدارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة رخص جاهزية المخيمات
المستخدم لديه صلاحية عرض تفاصيل رخص جاهزية المخيمات
توجد رخصة جاهزية مسجلة في النظام.

الخطوات
	
ينتقل إلى التقارير> رخص جاهزية المخيمات.
يختار الرخصة المطلوبة من قائمة الرخص.
ينقر على خيار "عرض التفاصيل".
يتحقق النظام من صلاحيات المستخدم.
يقوم النظام باسترجاع وعرض بيانات رخصة الجاهزية كالتالي:
 
• اسم المشعر.
• رقم الترخيص.
• الحالة.
• اسم الشركة.
• رقم الشاخص (رقم الشارع / رقم المربع)..
• تاريخ الرفع.
• الاعتماد بواسطة
 
يتيح النظام للمستخدم استعراض ملف الرخصة بصيغة PDF أو تصديره.


قواعد العمل
	
يتم عرض بيانات الاعتماد الخاصة بالرخصة بشكل للقراءة فقط.
لا يمكن تعديل بيانات الرخصة بعد إصدارها واعتمادها.
يسمح فقط للمستخدمين المخولين باستعراض أو تصدير الرخصة.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية)

المخرجات
	
•          تم عرض بيانات الرخصة بنجاح.
•          تمكن المستخدم من استعراض أو تصدير الرخصة.       


ملاحظة
	
تمثل رخصة جاهزية المخيم الوثيقة الرسمية التي تؤكد جاهزية المخيم واستيفاء متطلبات التشغيل والاعتماد.
```

## Acceptance criteria
- AC1 — Opened from «عرض التفاصيل» (eye) in the licenses list (story 004).
- AC2 — The system checks the user's permissions before showing the details.
- AC3 — Read-only fields: اسم المشعر · رقم الترخيص · الحالة · اسم الشركة · رقم الشاخص (رقم الشارع / رقم المربع) ·
  تاريخ الرفع · الاعتماد بواسطة.
- AC4 — The user can view the license file as PDF or export it.

## Fields and data
| # | Label (as in story) | Control | Sample |
|---|---|---|---|
| 1 | اسم المشعر | label + value | منى |
| 2 | رقم الترخيص | label + value | TODO: format. Sample 300128 (**Assumed**) |
| 3 | الحالة | `status_chip` | معتمدة |
| 4 | اسم الشركة | label + value | شركة الضيافة المتميزة |
| 5 | رقم الشاخص (رقم الشارع / رقم المربع) | label + value | 12 / 45 |
| 6 | تاريخ الرفع | label + value | 24/05/2026 |
| 7 | الاعتماد بواسطة | label + value | user name; "—" when not approved (**Assumed**) |
| — | ملف الرخصة (PDF) | `item_attachment` (file, view) | رخصة جاهزية المخيم.pdf (**Assumed** label) |

## Business rules
- Approval data is read-only.
- A license cannot be edited after it is issued and approved.
- Only authorised users can view or export the license.
- Data shows in the user's preferred language (Arabic or English).

## Flow
1. Licenses list (story 004) → eye «عرض التفاصيل».
2. Permission check → details screen.
3. «استعراض» on the PDF file → the PDF opens (**Assumed**: in a new browser tab, no screen).
4. «تصدير» → the license file downloads (**Assumed**: header button).
5. Back arrow → the list.

## Screens
In flow order (row 1 left → right, then row 2).

| # | Frame | Node |
|---|---|---|
| 1 | 1 — قائمة رخص جاهزية المخيمات (نقطة الدخول) | [4182:11334](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4182-11334) |
| 2 | 2 — تفاصيل الرخصة — معتمدة | [4166:221](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4166-221) |
| 3 | 3 — تفاصيل الرخصة — بانتظار المراجعة (Assumed) | [4185:12144](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4185-12144) |
| 4 | 4 — تفاصيل الرخصة — جاري التحميل (Assumed) | [4185:12509](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4185-12509) |
| 5 | 5 — لا توجد صلاحية لعرض التفاصيل (Assumed) | [4185:12862](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4185-12862) |

### Definition of Done check (2026-12-10)
- Passed: story file with source text unedited; assumptions marked; DS components only (Nusuk Masar; Platforms Code `Skeleton` for loading); arabic / desktop variants; RTL 1440; nav_bar 946 not stretched; frames for assumed states named "(Assumed)"; screenshots checked.
- Open (see TODOs): loading skeleton source not confirmed; red confirm button is the existing pattern (primary `button` with ruby fill), no DS destructive variant; no connectors between screens (FigJam-only tool); libraries assumed up to date.

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | A field with no value shows "—" (e.g. الاعتماد بواسطة for a license not yet approved) | Assumed |
| Loading | DS skeleton over the details card | Assumed |
| Error (validation) | n/a (read-only) | — |
| Error (system / permission) | No permission or the license can't be loaded → stays on the list with a red snackbar | Assumed |
| Success | Details shown | Story |

## Edge cases
- License not yet approved: الاعتماد بواسطة = "—" — **Assumed**.

## Assumptions
- A1 — Details pattern from the existing details screen (title with back arrow, one card, label above value, 2 per row).
- A2 — The status is shown as a DS status chip in the card.
- A3 — PDF view = the DS `item_attachment` in view mode (eye); export = a secondary «تصدير» button in the header.
- A4 — Opening the PDF happens in a new browser tab (no in-app viewer screen).
- A5 — Permission error text: "ليس لديك صلاحية لعرض تفاصيل الرخصة."; load error: "تعذّر تحميل البيانات، يرجى المحاولة لاحقاً.".
- A6 — No card title (the story gives none).
- A7 — Sample data is illustrative.
- A8 — The status chip in the card is the DS `status_chip` set (the cloned card had an old local chip in Zarid; replaced).

## Open questions / TODOs
- TODO: story ticket number (only UC068 given).
- TODO: format of رقم الترخيص; does it differ from رقم الطلب in the list?
- TODO: should الاعتماد بواسطة also show the approval date and time?
- TODO: in-app PDF viewer or a new tab?
- TODO: confirm Platforms Code `Skeleton` for the loading state.

## Proposed doc changes
- docs/glossary.md — add رقم الترخيص and الاعتماد بواسطة.
