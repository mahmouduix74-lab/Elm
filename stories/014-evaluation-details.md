# 014 — 14.5 عرض تفاصيل التقييم

| Field | Value |
|---|---|
| Ticket | UC052 |
| Product / module | Nusuk Imtithal — إدارة التقييمات (Evaluations) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «     ✅ Evaluations» [4368:7355](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4368-7355) |
| Figma section | «عرض تفاصيل التقييم — UC052» [4378:3126](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4378-3126) (inner [4378:3129](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4378-3129)) |
| Status | Draft |

## User story
> تتيح هذه الخاصية للمستخدم المخول الوصول إلى تفاصيل تقييم محددة من خلال إجراء "عرض تفاصيل التقييم " في شاشة قائمة التقييمات.

Sent with UC051 (`stories/013-evaluations-list.md`) and the instruction «اشتغل بسايز ١٤٤٠».

## Source text
```
14.5 عرض تفاصيل التقييم
UC052


وصف الخدمة
	
تتيح هذه الخاصية للمستخدم المخول الوصول إلى تفاصيل تقييم محددة من خلال إجراء "عرض تفاصيل التقييم " في شاشة قائمة التقييمات.


الممثلين
	
إدارة نسك امتثال (مسؤول النظام).
إدارة نسك امتثال (إدارة الجودة).

الشروط السابقة
	
المستخدم مسجل الدخول إلى النظام.
المستخدم لديه صلاحية الوصول إلى إدارة التقييمات.

الخطوات
	
يقوم المستخدم باختيار تقييم من قائمة التقييمات، ثم يضغط على إجراء "عرض تفاصيل التقييم".
يعرض النظام شاشة "تفاصيل التقييم " المكوّنة من خمسة تبويبات:
تفاصيل التقييم
بيانات الحجاج /المعتمرين
 الاستبانة
 المحضر
سجل العمليات
 يعرض النظام افتراضياً تبويب "تفاصيل التقييم "، ويتضمن:
• بيانات التقييم:
الموسم
نوع التقييم
 الحملة
المنطقة
 نقطة الخدمة
الباقة
اسم المشرف
 اسم المراقب
وقت التقييم
• بيانات شركة تقديم الخدمة:
رقم شركة تقديم الخدمة
 اسم شركة تقديم الخدمة
 اسم الممثل الرئيسي
 رقم جوال الممثل الرئيسي
 البريد الإلكتروني للممثل الرئيسي
 المخيم
 رقم البوابة
 رقم المربع
 مركز الضيافة
 اسم مقدم خدمة السكن
بيانات شركة العمرة:
رقم شركة العمرة
 الرقم الموحد
 اسم الممثل الرئيسي
 رقم جوال الممثل الرئيسي
 البريد الإلكتروني للشركة
 
عند اختيار تبويب "بيانات الحجاج/المعتمرين"، يعرض النظام التالي:
جنسيات الحجاج/المعتمرين
عدد الحجاج/المعتمرين اثناء التقييم
 عند اختيار تبويب "الاستبانة"، يعرض النظام
عنوان الاستبانة
اجمالي عدد الأسئلة في الاستبانة
نسبة تقييم امتثال
 ويليها الأسئلة موزعة على مستويات مع نص كل سؤال واجابته.
في حال كانت حالة التقييم "بانتظار المراجعة " يمكن للمستخدم عند كل سؤال تنفيذ أحد الإجراءات التالية:
قبول
اعادة
تعديل
عند اختيار تبويب "المحضر"، يعرض النظام محضر التقييم (إن وُجد) بصيغته المعتمدة.
 عند اختيار تبويب "سجل العمليات"، يعرض النظام سجلاً زمنياً بجميع العمليات المنفذة على التقييم (كالاعتماد، الاعادة، والتعديلات)، مع اسم منفذ العملية وتاريخها ووقتها.

قواعد العمل
	
لا يملك المستخدم اعتماد التقييم أو اعادته بشكل كامل، وإنما يراجع كل سؤال داخل الاستبانة بقبوله أو اعادته او تعديله.
يُشترط إدخال سبب عند اعادة أي سؤال، ولا يمكن حفظ الاعادة دون إدخاله.
يمكن للمستخدم إعادة السؤال إلى المراقب مرفقاً بالسبب المدخل، لإعادة تعبئته أو مراجعته ميدانياً.
يُخفى إجراء "تعديل" في حال وجود محضر للتقييم.
• في حال وجود محضر للتقييم، لا يُسمح لمستخدم إدارة الجودة بتعديل إجابات الاستبانة، ويقتصر الإجراء على قبول السؤال أو إعادته للمراقب.
إذا كانت جميع إجابات التقييم "ممتثل"، فلا يُنشأ محضر لهذا التقييم.
عند إعادة سؤال للمراقب، يجب إرفاق سبب الاعادة ليطّلع عليه.
يظهر زر "إرسال التقييم" بعد الانتهاء من مراجعة جميع الأسئلة (قبول أو اعادة كل سؤال).
عند الإرسال، إذا كانت جميع الأسئلة مقبولة (مهما كانت إجاباتها) تتغير حالة التقييم إلى "معتمد".
عند الإرسال، إذا تم إعادة سؤال واحد على الأقل تتغير حالة التقييم إلى "مٌعاد".
يتم احتساب نسبة تقييم الامتثال آلياً بناءً على نتائج مراجعة الأسئلة ووزن كل سؤال.
يتم تسجيل كل عملية (قبول، تعديل، إعادة) في سجل العمليات تلقائياً دون إمكانية حذفها أو التعديل عليها لاحقاً.
عند ارسال التقييم من قبل فريق الجودة، يُنشأ المحضر تلقائياً (إن وُجدت إجابات غير ممتثلة) ويُعرض ضمن تبويبات تفاصيل التقييم.
عند قبول المستخدم لجميع أسئلة التقييم والضغط على "إرسال التقييم"، يُعتبر التقييم معتمداً، ويرسل النظام تلقائياً الأسئلة ذات الإجابات "غير ممتثل" إلى النظام (أو النظامين) المرتبط بالحملة (امتثال و/أو مركز الرصد والتحكم) على شكل بلاغ، مع بيانات التقييم.
يتم عرض البيانات وفق لغة المستخدم المفضلة (العربية أو الإنجليزية).

المخرجات
	
تم عرض تفاصيل التقييم ومقدم الخدمة بنجاح.
تم عرض الاستبانة مع إمكانية مراجعة كل سؤال وقبوله أو اعادته أو تعديله.
 تم عرض المحضر وسجل العمليات المرتبطين بالتقييم بنجاح.

ملاحظة
	
تتكون شاشة "تفاصيل التقييم " من خمسة تبويبات رئيسية: "تفاصيل التقييم ومقدم الخدمة"، و"الاستبانة" (ويعرض إجمالي عدد الأسئلة ونسبة تقييم الامتثال، مع إمكانية قبول/اعادة/تعديل كل إجابة وإعادتها للمراقب مرفقة بالسبب)، و"المحضر"، و"بيانات الحجاج"، و"سجل العمليات".

اشتغل بسايز ١٤٤٠
```

## Acceptance criteria
- AC1 — «تفاصيل التقييم» has five tabs: تفاصيل التقييم · بيانات الحجاج /المعتمرين · الاستبانة · المحضر · سجل العمليات; تفاصيل التقييم is selected by default.
- AC2 — تفاصيل التقييم shows بيانات التقييم (9 fields), بيانات شركة تقديم الخدمة (10 fields) and, for Umrah, بيانات شركة العمرة (5 fields).
- AC3 — بيانات الحجاج /المعتمرين shows the nationalities and the count during the evaluation.
- AC4 — الاستبانة shows the title, total questions, the compliance percentage, then the questions by level with each answer.
- AC5 — While the status is «بانتظار المراجعة», each question has قبول · اعادة · تعديل; تعديل is hidden when a محضر exists.
- AC6 — اعادة needs a reason; it cannot be saved without one.
- AC7 — «إرسال التقييم» appears after every question is reviewed. All accepted → «معتمد»; at least one returned → «مُعاد».
- AC8 — المحضر shows the evaluation report if one exists.
- AC9 — سجل العمليات lists every operation with the actor, date and time.

## Fields and data
| # | Card | Label (as in story) | Control |
|---|---|---|---|
| 1 | بيانات التقييم | الموسم · نوع التقييم · الحملة · المنطقة · نقطة الخدمة · الباقة · اسم المشرف · اسم المراقب · وقت التقييم | read-only label / value pairs |
| 2 | بيانات شركة تقديم الخدمة | رقم شركة تقديم الخدمة · اسم شركة تقديم الخدمة · اسم الممثل الرئيسي · رقم جوال الممثل الرئيسي · البريد الإلكتروني للممثل الرئيسي · المخيم · رقم البوابة · رقم المربع · مركز الضيافة · اسم مقدم خدمة السكن | read-only pairs |
| 3 | بيانات شركة العمرة | رقم شركة العمرة · الرقم الموحد · اسم الممثل الرئيسي · رقم جوال الممثل الرئيسي · البريد الإلكتروني للشركة | read-only pairs — **not built** (Hajj sample shown) |
| 4 | بيانات الحجاج /المعتمرين | جنسيات الحجاج/المعتمرين · عدد الحجاج/المعتمرين اثناء التقييم | read-only pairs |
| 5 | الاستبانة | عنوان الاستبانة · اجمالي عدد الأسئلة في الاستبانة · نسبة تقييم امتثال | read-only pairs |
| 6 | المستوى … (one card per level) | `checkbox` + question text + answer; review status `status_chip` (بانتظار المراجعة / مقبول / مُعاد); قبول / إعادة / تعديل in the sticky bottom bar after a selection | `checkbox`, `status_chip`, `button` large |
| 7 | Popup «إعادة السؤال» | the question, then `Text Area` «سبب الإعادة» (required, 500 counter) | Popup 02 |
| 8 | المحضر | the report file | `item_attachment` |
| 9 | سجل العمليات | date-first entries: date and time at the start, avatar with a line, actor «الاسم · الجهة» (grey) over the action (bold), reason label + grey box when returned | local frames like the approved «item — سجل التحديثات» (Beneficiary Notifications), DS `avatar`, text styles and variables |

## Business rules
- The user reviews each question (accept / return / edit); never approves or returns the whole evaluation directly.
- A return needs a reason; the question goes back to the inspector with it.
- تعديل is hidden when a محضر exists; then quality can only accept or return.
- All answers «ممتثل» → no محضر.
- «إرسال التقييم» after all questions are reviewed. All accepted → معتمد (and non-compliant answers are sent as a report to the linked systems); any returned → مُعاد.
- The compliance percentage is computed from the review results and question weights.
- Every operation is logged in سجل العمليات and cannot be deleted or edited.
- On send, the محضر is created automatically when there are non-compliant answers.

## Flow
1. List (story 013) → Eye → تفاصيل التقييم tab.
2. Tabs: بيانات الحجاج /المعتمرين → الاستبانة (بانتظار المراجعة).
3. اعادة on a question → popup «إعادة السؤال» with the reason → back; the question shows «مُعاد».
4. All questions reviewed → «إرسال التقييم» in the bottom action bar → success snackbar, status «مُعاد» (one question returned).
5. المحضر tab (an approved evaluation with a report) and سجل العمليات.

## Screens
| # | Screen | Purpose | Screen Template | Node |
|---|---|---|---|---|
| 1 | تبويب تفاصيل التقييم | Header (back, title, status «بانتظار المراجعة»), 5 tabs, cards بيانات التقييم + بيانات شركة تقديم الخدمة | Details (copied from the Details Example copy in the Draft, `4287:111768`) | [4394:5575](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-5575) |
| 2 | تبويب بيانات الحجاج /المعتمرين | Nationalities and count | Details | [4394:5911](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-5911) |
| 3 | تبويب الاستبانة (بانتظار المراجعة) | Summary card + level cards; each question with a status chip and a checkbox; question 2 selected → bottom bar قبول / إعادة / تعديل | Details | [4394:6259](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-6259) |
| 4 | إعادة السؤال (سبب الإعادة) | Popup over screen 3, Text Area «سبب الإعادة» required, إعادة + إلغاء | Popup 02 · Confirmation with Text Area (copied from story 010's popup) | [4394:7186](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-7186) |
| 5 | الاستبانة بعد مراجعة كل الأسئلة | All questions reviewed; sticky bar with primary large «إرسال التقييم» | Details 01 action bar (the Example's local «Buttons» frame, copied) | [4394:7603](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-7603) |
| 6 | تم إرسال التقييم (مُعاد) | Snackbar «تم إرسال التقييم بنجاح.», status «مُعاد», bar gone | Details | [4394:8077](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-8077) |
| 7 | تبويب المحضر | Report file, created on send because there are non-compliant answers (status «مُعاد», same record as screen 6) | Details | [4394:8418](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-8418) |
| 8 | تبويب سجل العمليات | Date-first entries, newest first (return with reason, accept, sent for review) | Details | [4394:8790](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4394-8790) |

All frames are **1440** wide (user: «اشتغل بسايز ١٤٤٠»).

## States
| State | Behaviour | Source |
|---|---|---|
| Empty | No محضر: tab empty state not built (decision 2026-12-14) | Story («إن وُجد») |
| Loading | Not built (decision 2026-12-14) | — |
| Error (validation) | Return without a reason → Text Area state=error «الرجاء تعبئة الحقل المطلوب.» — not drawn separately | Story / Assumed |
| Error (system) | Not built | — |
| Success | Snackbar «تم إرسال التقييم بنجاح.», status updated | Assumed text |

## Edge cases
- Umrah evaluation: card بيانات شركة العمرة instead of بيانات شركة تقديم الخدمة — not built — **Assumed**.
- محضر exists → تعديل hidden on every question — not drawn — **Assumed** (rule in the story).
- All accepted → «معتمد» — not drawn as its own screen — **Assumed**.

## Assumptions
- A1 — Built at 1440 (user instruction), copied from the Details Example in the Draft (`4287:111768`): header with the template back button, `timeline {type=3_items}`, tabs (gap 24), the Example's data card (grid 728, 2 × 356). Timeline steps are Assumed: إرسال التقييم → مراجعة إدارة الجودة → اعتماد / إعادة التقييم.
- A2 — The story's statuses for the list are «بانتظار الاعتماد»; the details uses «بانتظار المراجعة» as the story writes it. Both on `awaiting_Approval`.
- A3 — Per the template (user, 2026-12-22: «الازرار امشي علي التمبلت»): decisions only in the sticky bar. In the level cards each question shows its review status (`status_chip`: بانتظار المراجعة / مقبول / مُعاد) and a DS `checkbox` to select it (reviewed questions: checkbox disabled). After a selection the bottom bar shows, at the start, «تم تحديد N» + tertiary «إلغاء التحديد», and at the end primary large «قبول» (outermost), secondary large «إعادة» and «تعديل» (the List 05 bar layout). **Assumed**: تعديل applies to one selected question only.
- A4 — «إرسال التقييم» is a primary large button in a sticky bottom bar (Details action bar), shown only after all questions are reviewed.
- A5 — Return popup: title «إعادة السؤال», confirm «إعادة», cancel «إلغاء»; Text Area «سبب الإعادة» required with a 500 counter.
- A6 — Success snackbar text «تم إرسال التقييم بنجاح.».
- A7 — تعديل flow (editing an answer) not built: the story doesn't say how the edit looks.
- A8 — Sample data, two levels (المستوى الأول / الثاني) and 5 questions are illustrative; answers «ممتثل» / «غير ممتثل».
- A9 — Activity log uses `historyTimeline` (Hijri line 1, Gregorian م · time line 2).
- A10 — Export button of the copied screen hidden (the story has no export on details).

## Review fixes (2026-12-22)
After the user's review («راجع الديزاين … وشوف ايه مختلف»):
- Details rebuilt from the Details Example (timeline added, template back button `84ba9fcb…` instead of `3edb1469…`, Example data cards, no leftovers from the Reports screen).
- Card texts on library text styles (Headline/L, Body/S, Body/M); the Example's Zarid sizes converted (× 0.82).
- Activity log rebuilt in the approved date-first format (not `historyTimeline`), see A9.
- «إرسال التقييم» bar copied from the Example's local «Buttons» frame (user's bar `4116:47203`).
- المحضر and سجل العمليات now show the same record and status (مُعاد) as the send screen.
- Popup overlay from the Popup Example (#000, 30%).
- Per-question actions moved out of the cards into the sticky bar (user: «الازرار امشي علي التمبلت»), see A3.
- The timeline's last step stays «next» after send: the library says the item_timeline variant may not be changed.

## Side navigation
- 2026-12-22 — Nav Bar kept at its component height **946**, not stretched to the screen height (user: «طول السايد بار … طوله ثابت 946 من غير ما يتمط … عايزه كدا»), as in stories 004–007.

## Open questions / TODOs
- TODO: how تعديل works (inline edit of the answer, or a popup).
- TODO: the answer options of a question (only «ممتثل» / «غير ممتثل»?).
- TODO: the format of the محضر (file, or an in-page document).
- TODO: whether a status «بانتظار المراجعة» and «بانتظار الاعتماد» are the same.
- TODO: success / error messages on send (not given).
- TODO: build بيانات شركة العمرة (Umrah variant) if the user wants it.

## Proposed doc changes
- `docs/decisions.md` — 2026-12-21 «اشتغل بسايز ١٤٤٠» (see story 013).
- `docs/decisions.md` — 2026-12-22 «الازرار امشي علي التمبلت»: when a story asks for actions on items inside a Details card, follow the template — no decision buttons in cards; select the item (checkbox) and act from the sticky bottom bar.
- `docs/decisions.md` / `docs/design-system.md` §5 — 2026-12-22: the activity log («سجل العمليات» / «سجل التحديثات») uses the date-first format (decision 2026-10-20), not `historyTimeline`. This settles the TODO in «Superseded or conflicting older instructions». Consider publishing the «item — سجل التحديثات» component so it can be reused.
- `docs/decisions.md` / `docs/design-system.md` §4 — 2026-12-22: the user chose the older rule for the side navigation: `Nav Bar` keeps its component height 946, never stretched (decision 2026-11-26). This replaces the Screen Template rule «Nav Bar 268 × the screen height» recorded on 2026-12-17; update the Superseded table, the Shell rule and the DoD line «Nav Bar 268 on the right».
