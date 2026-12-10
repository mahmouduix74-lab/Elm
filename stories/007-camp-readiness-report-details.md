# 007 — عرض تفاصيل تقرير تأكيد جاهزية المخيم

| Field | Value |
|---|---|
| Ticket | UC070 (use case 19.4). TODO: story ticket number |
| Product / module | Nusuk Imtithal — التقارير › تقارير تأكيد جاهزية المخيمات |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     📊 Reports» |
| Figma section | [4201:25773](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4201-25773) (inner section [4201:25774](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4201-25774)) |
| Status | Built in the Draft file (2026-12-10) |

## User story
> كـ مستخدم مخول (إدارة نسك امتثال: مسؤول النظام / إدارة الجودة)، أريد الاطلاع على تفاصيل تقرير تأكيد جاهزية المخيم
> ومراجعة بيانات المخيم والإفادة والصور المرفقة.

## Source text
```text
19.4 عرض تفاصيل تقرير تأكيد جاهزية المخيم
UC070


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول الاطلاع على تفاصيل تقرير تأكيد جاهزية المخيم ومراجعة بيانات المخيم والإفادة والصور المرفقة.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
دارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية عرض قائمة تقارير جاهزية المخيمات.
يوجد تقرير جاهزية مخيم مسجل في النظام.

الخطوات
	
ينتقل إلى التقارير> تقارير تأكيد جاهزية المخيمات.
يختار التقرير المطلوب من قائمة تقارير تأكيد جاهزية المخيمات.
ينقر على أيقونة "عرض التفاصيل".
يقوم النظام بعرض تفاصيل التقرير.
يعرض النظام المعلومات الأساسية التالية:
 
• رقم التقرير.
• تاريخ ووقت إنشاء التقرير.
• اسم المشعر.
• الدولة.
• اسم الشركة.
• نوع الباقة.
• رقم الشاخص (رقم الشارع / رقم المربع)..
• رقم مركز الضيافة.
 
يعرض النظام حالة الجاهزية.
يعرض النظام حالة الاعتماد.
يعرض النظام نص الإفادة الخاصة بتأكيد جاهزية المخيمات.
يعرض النظام بيانات الأطراف المعنية الواردة في التقرير.
يعرض النظام التواقيع المرفقة.
يعرض النظام الصورة الجماعية عند بوابة المخيم (إن وجدت).
يوفر النظام الإجراءات التالية حسب صلاحيات المستخدم وحالة التقرير:
• اعتماد التقرير.
• طباعة التقرير.


قواعد العمل
	
لا يمكن اعتماد التقرير إلا إذا كانت حالة الجاهزية "جاهز".
يتم تسجيل اسم المستخدم وتاريخ ووقت الاعتماد عند اعتماد التقرير.
بعد اعتماد التقرير يتم تغيير حالة الاعتماد إلى "معتمد".
لا يمكن رفض التقرير أو تعديل حالة الاعتماد بعد اعتماده.
يتم إخفاء أو تعطيل زر "رفض التقرير" بمجرد اعتماد التقرير.
يسمح بطباعة التقرير سواء قبل الاعتماد أو بعده وفق الصلاحيات الممنوحة للمستخدم.
يتم تسجيل جميع عمليات الاعتماد ضمن سجل العمليات.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية)
 


المخرجات
	
•          تم عرض تفاصيل التقرير بنجاح.


ملاحظة
```

## Acceptance criteria
- AC1 — Opened from the eye «عرض التفاصيل» in the reports list (story 006).
- AC2 — Basic info: رقم التقرير · تاريخ ووقت إنشاء التقرير · اسم المشعر · الدولة · اسم الشركة · نوع الباقة ·
  رقم الشاخص (رقم الشارع / رقم المربع) · رقم مركز الضيافة.
- AC3 — Shows حالة الجاهزية and حالة الاعتماد.
- AC4 — Shows the الإفادة text, the involved parties (الأطراف المعنية), the attached signatures, and the group photo
  at the camp gate (if any).
- AC5 — Actions by permission and status: اعتماد التقرير · طباعة التقرير.
- AC6 — Approve only when حالة الجاهزية = "جاهز"; after approval حالة الاعتماد = "معتمد", the approver's name and the
  date / time are recorded, and reject is hidden.
- AC7 — Print is available before and after approval.

## Fields and data
| # | Label (as in story) | Control | Sample |
|---|---|---|---|
| 1 | رقم التقرير | label + value | 200312 (**Assumed** format) |
| 2 | تاريخ ووقت إنشاء التقرير | label + value | 12/05/2026 الساعة 09:15 ص |
| 3 | اسم المشعر | label + value | منى |
| 4 | الدولة | label + value | إندونيسيا |
| 5 | اسم الشركة | label + value | شركة الضيافة المتميزة |
| 6 | نوع الباقة | label + value | الباقة الذهبية (**Assumed**) |
| 7 | رقم الشاخص (رقم الشارع / رقم المربع) | label + value | 12 / 45 |
| 8 | رقم مركز الضيافة | label + value | 205 |
| 9 | حالة الجاهزية | `status_chip` | جاهز / غير جاهز |
| 10 | حالة الاعتماد | `subtatus_chip` (as in the UC069 list) | بانتظار المراجعة / معتمد |
| 11 | الإفادة | paragraph text | TODO: the real statement text; sample text is ours |
| 12 | الأطراف المعنية | table (`{label}_name` columns): الاسم · الصفة · الجهة (**Assumed** columns) | |
| 13 | التواقيع المرفقة | `item_attachment` per signature (photo) | |
| 14 | الصورة الجماعية عند بوابة المخيم | `item_attachment` (photo), shown only if present | |
| 15 | الاعتماد بواسطة · تاريخ ووقت الاعتماد | label + value, after approval (from the business rule) | |

## Business rules
- Approve only when حالة الجاهزية = "جاهز".
- On approval: record the user's name and the approval date and time; حالة الاعتماد → "معتمد".
- After approval the report cannot be rejected and its approval status cannot change; the reject button is hidden.
- Print is allowed before and after approval, by permission.
- Every approval is logged in سجل العمليات.
- Data shows in the user's preferred language.

## Flow
1. Reports list (story 006) → eye.
2. Details — جاهز + بانتظار المراجعة: header buttons «طباعة التقرير» + «اعتماد التقرير».
3. «اعتماد التقرير» → confirmation modal (**Assumed**) → details with حالة الاعتماد = معتمد, approver + date/time,
   «اعتماد التقرير» gone, green snackbar.
4. Details — غير جاهز: «اعتماد التقرير» disabled (rule), print only.
5. «طباعة التقرير» → browser print (no screen).
6. Back arrow → list.

## Screens
In flow order (row 1 left → right, then row 2).

| # | Frame | Node |
|---|---|---|
| 1 | 1 — قائمة تقارير تأكيد جاهزية المخيمات (نقطة الدخول) | [4202:27920](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4202-27920) |
| 2 | 2 — تفاصيل التقرير — جاهز، بانتظار المراجعة | [4201:26124](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4201-26124) |
| 3 | 3 — اعتماد التقرير (Assumed) | [4210:27272](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4210-27272) |
| 4 | 4 — تم اعتماد التقرير (Assumed) | [4210:27808](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4210-27808) |
| 5 | 5 — تقرير غير جاهز — الاعتماد معطّل، بدون صورة جماعية (Assumed) | [4211:3](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4211-3) |
| 6 | 6 — تفاصيل التقرير — جاري التحميل (Assumed) | [4201:26364](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4201-26364) |
| 7 | 7 — تعذّر اعتماد التقرير (Assumed) | [4211:1127](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4211-1127) |

### Definition of Done check (2026-12-10)
- Passed: story file with source text unedited; assumptions marked; DS components only (Nusuk Masar; Platforms Code `Skeleton` for loading); arabic / desktop variants; RTL 1440; nav_bar 946 not stretched; frames for assumed states named "(Assumed)"; screenshots checked.
- Open (see TODOs): loading skeleton source not confirmed; red confirm button is the existing pattern (primary `button` with ruby fill), no DS destructive variant; no connectors between screens (FigJam-only tool); libraries assumed up to date.

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | No group photo → the photo block is hidden; empty fields show "—" | Story ("إن وجدت") / Assumed |
| Loading | DS skeleton | Assumed |
| Error (validation) | n/a | — |
| Error (system) | Approve fails → red snackbar, status unchanged | Assumed |
| Success | Approved: green snackbar, حالة الاعتماد = معتمد | Story (status) / Assumed (text) |

## Edge cases
- Readiness "غير جاهز": approve is disabled — Story.
- After approval: no reject, no approve; print stays — Story.

## Assumptions
- A1 — Details pattern: title with back arrow, then cards. Card titles «المعلومات الأساسية», «الإفادة», «الأطراف المعنية»,
  «التواقيع المرفقة», «الصورة الجماعية عند بوابة المخيم» are taken from the story's own wording.
- A2 — Action buttons sit in the header (top-left), per the details-screen rule.
- A3 — Approve has a confirmation modal; texts are ours.
- A4 — Readiness "غير جاهز": «اعتماد التقرير» shown disabled (story: "hide or disable"; disabled chosen so the user sees why).
- A5 — Involved parties shown as a DS table (`{label}_name` columns الاسم · الصفة · الجهة) with `table_header` (count only, buttons hidden) and a one-page `paginator`.
- A6 — Signatures and the group photo use the DS `item_attachment` (photo) items with a view (eye) button.
- A7 — Sample data is illustrative.
- A8 — Approved state shows الاعتماد بواسطة (the signed-in user) and تاريخ ووقت الاعتماد; before approval that row is hidden.
- A9 — Not-ready sample (screen 5) also shows the "no group photo" case: the photo card is hidden.
- A10 — Loading: Platforms Code `Skeleton`, header buttons disabled.

## Open questions / TODOs
- TODO: story ticket number (only UC070 given).
- TODO: the fields of «الأطراف المعنية».
- TODO: the real الإفادة text.
- TODO: actor typo in the source ("دارة نسك امتثال") — read as "إدارة نسك امتثال".
- TODO: reject / return actions also exist in UC069 but UC070 lists only approve and print — confirm.
- TODO: should the details show a «سجل العمليات» tab? The rule logs approvals there, but the story lists no log on screen.
- TODO: confirm Platforms Code `Skeleton` for the loading state.
- TODO: connectors between the screens (not added).

## Proposed doc changes
- docs/glossary.md — add الإفادة, الأطراف المعنية, الصورة الجماعية.
- docs/glossary.md — add رقم مركز الضيافة, نوع الباقة.
