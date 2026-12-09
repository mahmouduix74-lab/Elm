# Glossary — terms and naming

Owned by the **Instructions session**. Arabic labels are the exact UI strings; keep them as written.

## Organisations, products, libraries
| Term | Meaning |
|---|---|
| ELM - HUIC | The Elm organisation/team that owns the products and the design system in Figma |
| Nusuk (نسك) | The product family the designs belong to |
| Nusuk Imtithal (نسك امتثال) | Current product: compliance / assignments work. Shown in the top bar next to "منصة نسك مسار" |
| منصة نسك مسار / Nusuk Masar | The platform shell (top bar "منصة نسك مسار") and the name of the primary design system |
| Umrah Individuals | Earlier product work (packages, bookings, travel agents) |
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
| إسناد جماعي (bulk assignment) | Assigning all locations that match the selected filters at once; activated only when المنطقة is selected |
| إسناد جماعي حسب الفلاتر المختارة | The infobox card shown during bulk assignment |
| إزالة المنطقة (Remove Area) | Button that clears the Area, ends bulk mode and shows the Location field again |
| الإسناد بالفلاتر / الإسناد بنوع التقييم | The two assignment methods (content_switcher segments) |
| إلغاء الإسناد | Cancelling an assignment; the location returns to unassigned |
| المنطقة (Area) | Geographic area filter, e.g. منى، عرفة |
| الموقع (Location) | A site to evaluate |
| نوع الموقع | Location type: مخيم (camp), سكن (housing; the tables show فندق), مطار (airport), موقع إثرائي (enrichment site) |
| المدينة | City, e.g. مكة المكرمة، المدينة المنورة، جدة |
| نوع النسك | Rite type: حج / عمرة |
| رقم التصريح / المخيم | Permit / camp number, one column (e.g. TS-4471 / 7/12); hidden for مطار and موقع إثرائي |
| رقم البوابة | Gate number; camps only |
| اسم المفوض | Name of the delegate responsible for the location |
| شركة تقديم الخدمة / شركة العمرة | Service-provider company (Hajj) / Umrah company |
| فئة التقييم | Evaluation category: تقييم ذاتي (self-evaluation) / تقييم امتثال (compliance evaluation) |
| نوع التقييم | Evaluation type, e.g. تقييم جاهزية المخيمات (حج), تقييم السكن (عمرة), تقييم خدمات الإعاشة |
| الفريق | Team assigned to the location |
| المشرف | Supervisor; filled automatically (read-only) |
| المراقبين | Inspectors (multi-select) |
| الحملات | Campaigns |
| نقطة الخدمة | Service point (filter) |
| البرامج | Umrah programs (e.g. "برنامج 10 أيام — ديسمبر") |
| مصدر الإسناد | Assignment source: إدارة التشغيل (operations management) / طلب زيارة ميدانية (field-visit request) |
| تاريخ آخر زيارة | Last visit date (Gregorian + Hijri) |
| تاريخ ووقت الإسناد | Assignment date and time |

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
| UC020, UC021 | Use-case IDs (UC020 = assignments management list; UC021 = add assignment, story 200658) |
| Story section | A Figma section per story: `<story title> — <ticket>` |
| `stories/NNN-short-name.md` | Repo story file: 3-digit sequence + English kebab-case name; the ticket goes inside |
| Assumed | Marks anything we filled in that the story didn't give |
| TODO: | Marks information that is missing and must not be invented |
| "ووريني الاول" | "Show me first" — build a preview only and wait |
| "في فايل الدرافت" | "In the Draft file" |
| BA | Business analyst who writes the stories |
