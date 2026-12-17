# Glossary — terms and naming

Owned by the **Instructions session**. Arabic labels are the exact UI strings; keep them as written.
Business rules for these terms are in `docs/product.md`; naming rules are in `docs/decisions.md`.

## Organisations, products, libraries
| Term | Meaning |
|---|---|
| ELM - HUIC | The Elm organisation/team that owns the products and the design system in Figma |
| Nusuk (نسك) | The product family the designs belong to |
| Nusuk Imtithal (نسك امتثال) | Current product: compliance / assignments work. Shown in the top bar next to "منصة نسك مسار" |
| منصة نسك مسار / Nusuk Masar | The platform shell (top bar "منصة نسك مسار") and the name of the primary design system |
| الرقابة و الامتثال | Old product label in the Cities screens; the user renamed it «نسك امتثال» (2026-11-03) |
| العمرة | Product label in the top bar and breadcrumb of the Notifications screens and the Beneficiary Satisfaction Notifications |
| Umrah Individuals | Earlier product work (packages, bookings, travel agents) |
| Notifications file | The Figma file "Notifications" (movement notifications, US 189761) |
| Backoffice | The Notifications-file pages where notifications are set up and tracked (rules, permissions, list, delivery log), e.g. «إشعارات التحركات (Backoffice)» |
| UO | The company (شركة العمرة) side of the notifications; page "Notifications (UO and EA)". TODO: full name |
| EA / الوكيل الخارجي | External Agent; actor of US 189761 |
| MOHU | A page of the Notifications file ("Notifications (MOHU)") and a logo set in Nusuk Masar. TODO: meaning |
| مركز معلومات النقل | Transport Information Center: a public website reviewed against DGA (النقابة العامة للسيارات) |
| DGA | The national design foundations behind Platforms Code (as named in the library files). TODO: full name |
| Platforms Code | National DGA libraries (Foundations, Components Library); fallback only |
| DS | Design system (Nusuk Masar unless stated) |

## Assignments domain (Nusuk Imtithal)
| Term | Meaning |
|---|---|
| إسناد (assignment) | Linking a location to an evaluation type, team, supervisor and inspectors |
| إدارة الإسنادات / الإسنادات | The assignments module (sidebar group / page) |
| المواقع المسندة / المواقع غير المسندة | Assigned / unassigned locations (the two list tabs) |
| حالة الإسناد | Assignment status: تم الإسناد / لم يتم الإسناد |
| إسناد جماعي (bulk assignment) | Assigning all locations that match the selected filters at once |
| إسناد جماعي حسب الفلاتر المختارة | The infobox card shown during bulk assignment |
| إزالة المنطقة (Remove Area) | Button that clears the Area, ends bulk mode and shows the Location field again |
| الإسناد بالفلاتر / الإسناد بنوع التقييم | The two assignment methods (content_switcher segments) |
| إلغاء الإسناد | Cancelling an assignment; the location returns to unassigned |
| المنطقة (Area) | Geographic area filter, e.g. منى، عرفة |
| الموقع (Location) | A site to evaluate |
| نوع الموقع | Location type: مخيم (camp), سكن (housing; the tables show فندق), مطار (airport), موقع إثرائي (enrichment site) |
| المدينة | City, e.g. مكة المكرمة، المدينة المنورة، جدة |
| نوع النسك | Rite type: حج / عمرة |
| رقم التصريح / المخيم | Permit / camp number, one column (e.g. TS-4471 / 7/12) |
| رقم البوابة | Gate number |
| اسم المفوض | Name of the delegate responsible for the location |
| شركة تقديم الخدمة / شركة العمرة | Service-provider company (Hajj) / Umrah company |
| فئة التقييم | Evaluation category: تقييم ذاتي (self-evaluation) / تقييم امتثال (compliance evaluation) |
| نوع التقييم | Evaluation type, e.g. تقييم جاهزية المخيمات (حج), تقييم السكن (عمرة), تقييم خدمات الإعاشة |
| الفريق | Team assigned to the location |
| المشرف | Supervisor of the assignment |
| المراقبين | Inspectors (multi-select) |
| الحملات | Campaigns |
| نقطة الخدمة | Service point (filter) |
| البرامج | Umrah programs (e.g. "برنامج 10 أيام — ديسمبر") |
| مصدر الإسناد | Assignment source: إدارة التشغيل (operations management) / طلب زيارة ميدانية (field-visit request) |
| تاريخ آخر زيارة | Last visit date (Gregorian + Hijri) |
| تاريخ ووقت الإسناد | Assignment date and time |

## Cities (Nusuk Imtithal, US 193517)
| Term | Meaning |
|---|---|
| الاعدادات الجغرافية | Geographic settings: the nav group that holds المدن |
| المدن / المناطق / نقاط الخدمة | Cities / areas / service points |
| المدن المفعلة / المدن غير المفعلة | Active / inactive cities (stat cards) |

## Beneficiary Satisfaction Notifications (Nusuk Imtithal)
| Term | Meaning |
|---|---|
| إشعارات رضا المستفيد | Beneficiary satisfaction notifications |
| مركز الرصد (والتحكم) | Monitoring (and control) centre; reviews the notifications |
| مراجعة البيانات | The review step of the create flow |
| تأكيد الإرسال / رفض | Monitoring-centre actions: confirm sending / reject |
| تم الاطلاع | "Acknowledged": the company's action; navigation is locked until it is done |
| إضافة تعليق | Add comment (the company, after acknowledging) |
| نوع البلاغ | Report type (list column) |
| سجل التحديثات | Update log: the details tab that records every action |

## Movement notifications (Notifications file)
| Term | Meaning |
|---|---|
| إشعارات التحركات | Movement notifications |
| حالة التحرك | Movement status, e.g. ثبوت التخلف، الوفاة، الدخول خارج نطاق البرنامج |
| الأهمية | Importance: حرج / عالٍ / متوسط |
| التصنيف | Classification on the UO side: حرج / عادي |
| قنوات الإرسال | Send channels: نافذة (the company's window in the platform), بريد إلكتروني, رسالة نصية |
| نتيجة الإرسال | Send result: مُرسل / فشل جزئي / قيد الإعادة / فشل نهائي |
| حالة القراءة | Read state: مقروء / غير مقروء |
| سجل الإرسال | Delivery log |
| قواعد الإشعارات | Notification rules (NTF-01) |
| صلاحيات الاستقبال | Receiving permissions (NTF-02) |
| مستخدم إضافي | Additional user picked to receive a notification |
| NTF-01 … NTF-06 | Screen IDs in the business HTML: 01 rules, 02 permissions, 04 list, 05 details, 06 delivery log |

## Umrah Individuals
| Term | Meaning |
|---|---|
| مفوض الوزارة | Ministry delegate — the user of the Umrah Individuals improvements page |
| الباقة الشاملة / الباقة المخصصة | Comprehensive package / custom package |
| OTA | Used in the Umrah flow names (stopping/activating packages for OTA). TODO: confirm meaning |

## Work and file naming
| Term | Meaning |
|---|---|
| Main file / Draft file | Shared team Figma file / our duplicate where new stories are built first |
| Story / ticket | A user story, identified by its ticket number (e.g. 200658) |
| US N | User story number as written in the Notifications and Cities files (e.g. US 193517, US 189761) |
| UC020, UC021 | Use-case IDs (UC020 = assignments management list; UC021 = add assignment, story 200658) |
| T-009 | ID given with US 189761. TODO: meaning |
| Story section | A Figma section per story (outer section → green title card → inner section with the screens) |
| Persona banner | Thick green bar with the persona name above that persona's story sections |
| `stories/NNN-short-name.md` | Repo story file: 3-digit sequence + English kebab-case name; the ticket goes inside |
| `تصور_N_….html` | Interactive prototype a story's UI section may point to |
| Assumed | Marks anything we filled in that the story didn't give |
| TODO: | Marks information that is missing and must not be invented |
| BA | Business analyst who writes the stories |

## Screen Templates
Terms from the Figma file «Screen Template | Nusuk Masar (Copy)». Details are in `docs/design-system/screen-templates.md`.

| Term | Meaning |
|---|---|
| Screen Template | An approved page template: DL Header, Purpose, and a Blueprint (Spaces diagram, Guide and Example) |
| Template family | List (a collection of records), Details (one record), Create (a creation wizard), Popup (a short task over a page) |
| Example | The full screen inside a template; **copy it, never rebuild it** ("Illustrative content, not a rule") |
| Spaces | The numbered areas of a template where content goes: Fixed (shell, never changes) · Required · Optional (0–1) · Repeatable (1+) · Conditional |
| Guide | The template's rules: Surface allocation · Spaces: allowed and not allowed · Use and rules |
| Shared rules | Rules for one family, on the 📐 Shared Rules page |
| App level | L2 collection page (from the side navigation) · L3 one record (from Eye) · L4 popup over a page; plus the full-screen creation wizard |
| Row-action configuration | A Eye + More (…) · B More only · C Eye only · D no Actions column |
| KPI row | The row of statistic cards above a list table (3, 4, or 5+ scrolling) |
| Step block | The row under a Details timeline: notice + counter, outcome notice, payment deadline or submission panel |
| Action bar | The sticky bar at the bottom of a Details page that holds the decisions |
| Wizard shell | The Create layout: stepper panel at the start, `top_bar {version=stepper}`, no side navigation or breadcrumbs |
| مراجعة الطلب (Review request) | The last step of every creation wizard (Create 04 · Review and Submit) |
| حفظ كمسودة / السابق / التالي | Save as draft / Previous / Next, the wizard footer buttons |
| Need to Approve | Template candidates that aren't approved yet (Dashboard 1, Dashboard 2, Configuration) |
| Doc Kit | Documentation-only components and variables in the template file; never used in product screens |
| DESIGN.md | The general rules file the template Guides cite (rule IDs such as R12, D28). TODO: not in the repo |

## The user's phrases
| Phrase | Meaning |
|---|---|
| "ووريني الاول" | "Show me first" — build a preview only and wait |
| "في فايل الدرافت" | "In the Draft file" |
| «نفّذ» | "Go ahead" — approval to build after a preview |
| «راجع التعديلات» | "Review my edits" — diff what the user changed in Figma, list it, change nothing |
| «مش فاهم» / «براحه» | "I don't understand" / "slowly" — explain in a few plain lines |
| «ركز في المسميات» | "Focus on the names" — use the story's exact labels |
| «خد بالك من الارقام» | "Watch the numbers" |
| «امشي علي الجايد خطوه ب خطوه» | "Follow the guide step by step" — the Screen Template guide, for every new screen (2026-12-17) |
