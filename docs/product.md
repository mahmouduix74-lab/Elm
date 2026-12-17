# Product

Owned by the **Instructions session**. Only facts that came up in our work; gaps are marked `TODO:`.
Facts dated 2026-10-12 to 2026-11-05 come from the session notes on the unmerged branches of PR #1
and PR #2 (see the top of `docs/decisions.md`). Design rules are in `docs/decisions.md`.

## Products and features

### Nusuk Imtithal (نسك امتثال) — current work
- Part of the Nusuk platform shell "منصة نسك مسار"; designs follow the Nusuk Masar design system.
- Figma: main file (team's shared) and our Draft file (see `docs/design-system.md` §2).
- Earlier Imtithal work (2026-11-03 to 2026-11-05) is in a separate file the user created in the
  Umrah project: "Nusuk Imtithal — Cities", key `pYFBLW0BmLwUn8H8ZCvPBv` (file name in Figma may still
  be "Untitled"), page «المدن — Cities» `3:124`. TODO: whether this work moved to the main file.
- Areas (Figma pages of the main file):
  - 📂 Admin: Geographic Configurations, Packages, Campaigns, Shifts, Teams, Evaluation Types, Human Resources.
  - 📂 Ministry: Service Providers.
- Features designed:

| Feature | Stories | Figma file | Repo |
|---|---|---|---|
| Assignments (إدارة الإسنادات) | UC020 list, 200658 add assignment, 200681 location details | Draft | `stories/001`–`003` |
| Cities (المدن), under الاعدادات الجغرافية | US 193517 | Cities file `pYFBLW0BmLwUn8H8ZCvPBv` | Notes on the PR #1 branch |
| Beneficiary Satisfaction Notifications (إشعارات رضا المستفيد) | Stories 1–4. TODO: ticket numbers | Cities file, page «المدن — Cities» | PR #2 (open) |

- Top bar product label: «نسك امتثال» on Assignments and Cities (the user renamed «الرقابة و الامتثال»
  to «نسك امتثال» on 2026-11-03); «العمرة» on Beneficiary Satisfaction Notifications.
- TODO: product goals and success metrics.

### Notifications (Umrah)
- Figma file "Notifications", key `T2j2zyxa8w6V2ZwknThcDq`. Top bar product label «العمرة».
- Pages: Notification - add role · Notifications (MOHU) · Notifications (Backoffice) ·
  Notifications (UO and EA) · Notification General · Notification Management.
- Brown screens are the old palette. The green "Notifications" section on the Backoffice page is the
  reference for the current system.
- Features designed:
  - **Movement notifications (إشعارات التحركات)**, page «إشعارات التحركات (Backoffice)». Built from a
    business HTML prototype with screens NTF-01 rules, NTF-02 permissions, NTF-04 list, NTF-05 details,
    NTF-06 delivery log, plus a settings stepper. A second business HTML covers the UO (company) side.
  - **US 189761 — group leader OTP confirmation** (External Agent, T-009), page «US 189761 — تأكيد بيانات
    قائد المجموعة».
- TODO: product goals.

### Umrah Individuals — earlier work
- Page "مفوض الوزارة - تحسينات" (Ministry delegate improvements), in two groups: الباقة الشاملة and
  الباقة المخصصة.
- Flows: stopping/activating packages for OTA, by country, by nationality and by days; booking
  management; the travel-agents list. Each flow: list → details → confirmation modal → result.
- The file also has a page «شركات العمرة» (used as a pattern reference).
- Tickets seen: 172376, 172388. TODO: the stories for these flows.
- TODO: product goals.

### Other work — Transport Information Center homepage (DGA review)
- Public website of مركز معلومات النقل (النقابة العامة للسيارات). Figma file key `cAMY504gWaSItUzw4yJevl`.
- Built mostly with Platforms Code components, text styles and "Themes" variables (not Nusuk Masar).
- 2026-10-17: the user asked whether a fully DGA-compliant version is possible; we audited it, built a
  DGA v2 and a before / after board. The board copies «قبل» and «بعد» are now the working frames.

## Users and personas
- **Ministry employee** — the top bar in the Assignments screens shows the role "موظف وزارة".
  TODO: confirm this is the real role for Assignments, not a template sample.
- **Admin** — owns the 📂 Admin pages. Story 193517 (Cities) has the actor "Nusuk Imtithal Admin – Data
  Management", persona banner «مستخدم نسك امتثال (إدارة البيانات)». TODO: other admin roles.
- **مسؤول إدارة رضا المستفيدين** and **مسؤول مركز الرصد والتحكم** — persona banners of the
  Beneficiary Satisfaction Notifications stories. The monitoring centre reviews notifications (story 3).
  TODO: which persona owns stories 1–2.
- **Umrah company (شركة العمرة)** — acknowledges and comments on beneficiary notifications (story 4);
  receives movement notifications on the UO side (persona banner «مسؤول شركة العمرة»).
- **الوكيل الخارجي (External Agent)** — actor of US 189761.
- **مفوض الوزارة (Ministry delegate)** — user of the Umrah Individuals improvements.
- Assignees (not app users as far as we know): teams (الفريق), supervisors (المشرف), inspectors
  (المراقبين). TODO: confirm whether supervisors/inspectors use the product.

## Platform
- Web, **Desktop**, **RTL Arabic**. Tablet/Mobile styles exist in the DS (`RWD/...`), but all
  screens so far are desktop. TODO: confirm whether tablet/mobile are in scope.
- Shell: nav_bar (right side menu), top_bar (product label, "إنشاء بلاغ", language, notifications, user).
- Screen width: 1728 (2026-12-14, confirmed 2026-12-17). The Screen Template Examples are 1440 and
  are widened to 1728.

## Business rules — Assignments (إدارة الإسنادات)
- Locations are either **assigned** (تم الإسناد) or **unassigned** (لم يتم الإسناد); the list has a tab for each.
- Stat cards: إجمالي المواقع, إجمالي المواقع المسندة, إجمالي المواقع الغير مسندة,
  إجمالي المواقع المسندة في منى, إجمالي المواقع المسندة في عرفة (shown as n/170 in the designs).
- Assignment methods: **الإسناد بالفلاتر** (by filters) and **الإسناد بنوع التقييم** (by evaluation type).
- By filters: the user may pick any filters, or only the Area. **Bulk assignment is activated only when
  the Area is selected.** Then the card "إسناد جماعي حسب الفلاتر المختارة" shows the selected filters and
  states that all matching locations will be assigned to the selected team or inspector, and the
  **Location field is hidden** until the user clicks "إزالة المنطقة".
- By evaluation type: Hajj (حج) and Umrah (عمرة) types; Umrah adds شركة العمرة and البرامج.
- The supervisor (المشرف) is filled automatically (read-only).
- An assignment's source (مصدر الإسناد) is إدارة التشغيل or طلب زيارة ميدانية.
- Evaluation category (فئة التقييم) is تقييم ذاتي or تقييم امتثال.
- Cancelling an assignment returns the location to unassigned and removes its assignment data
  (evaluation type, team, supervisor); it needs confirmation. Bulk cancel uses the bulk-action bar.
- Location details: رقم التصريح / المخيم is hidden for مطار and موقع إثرائي; رقم البوابة shows for
  camps only; assignment data shows only for assigned locations.
- Stories: `stories/001-assignments-list.md`, `stories/002-add-new-assignment.md`,
  `stories/003-location-details.md`.

## Business rules — Cities (US 193517)
- Two parts: View Cities List and View City Details.
- List: stat cards اجمالي المدن · المدن المفعلة (n / total) · المدن غير المفعلة (n / total). Columns
  الرقم التعريفي · الاسم (عربي) · الاسم (انجليزي) · المناطق · الحالة · الإجراءات. A filter on every field;
  any table can be exported to Excel.
- City actions: إضافة موظف/موظفين للمدينة · إلغاء تفعيل. Employee actions: إعادة تعيين مدينة الموظف ·
  إلغاء تعيين الموظف من المدينة.
- Details tabs: بيانات المدينة · معلومات الموظفين · سجل العمليات. The basic-data card shows الرقم التعريفي,
  الاسم (عربي), الاسم (انجليزي), عدد المناطق. The areas table: رقم المنطقة · الاسم (عربي) · الاسم (انجليزي) ·
  عدد نقاط الخدمة · الحالة.
- Status: فعال / غير فعال.

## Business rules — Beneficiary Satisfaction Notifications
- Story 1, create: field-visit data, then «مراجعة البيانات» (data + generated notification text), then
  «إرسال إلى مركز الرصد». The form includes the visit date, the mutamer count and «اسم الفندق ورقم التصريح».
- Story 2, list: stats cards, «حالة القراءة» (read state), first-visit empty state.
- Story 3, monitoring centre review: «نوع البلاغ» column; details with «تأكيد الإرسال» / «رفض»; reject needs a
  reason. After either, back to the list with a snackbar and the status changes.
- Story 4, Umrah company: list with priority and status cards; in details, navigation is locked until
  «تم الاطلاع»; after acknowledgement, a green banner and «إضافة تعليق». Error states E1, E2, E3
  (TODO: their texts).
- Every action is logged in «سجل التحديثات».
- Statuses seen: قيد المراجعة · غير مقروء · مقروء · مرسل · مرفوض.

## Business rules — Movement notifications (إشعارات التحركات)
- Movement statuses (حالة التحرك) seen: ثبوت التخلف · الوفاة · الدخول خارج نطاق البرنامج.
  TODO: the business list of movement statuses and sub-statuses.
- Importance (الأهمية, Backoffice): حرج · عالٍ · متوسط. Classification (التصنيف, UO side): حرج · عادي.
- Channels: نافذة (the company's window in the platform) · بريد إلكتروني · رسالة نصية (SMS).
- Send result (نتيجة الإرسال): مُرسل · فشل جزئي · قيد الإعادة · فشل نهائي. The delivery log also shows «ظهر».
- Read state (حالة القراءة): مقروء · غير مقروء.
- Delivery log (سجل الإرسال): one row per delivery attempt on one channel.
- Rules (قواعد الإشعارات): per movement status: enable, importance, channels, popup type, timing (before /
  after / instant). Critical cases have fixed channels. On first visit all statuses are off.
  TODO (business): meaning of the pending count «N معلّقة».
- Receiving permissions (صلاحيات الاستقبال): per movement status, who receives it: مدراء حسابات الشركات ·
  شركة العمرة · مستخدم إضافي (picked users).
- Settings save directly: success «تم حفظ إعدادات إشعارات التحركات بنجاح».
- UO side: a critical unread notification opens a locked modal (no close) and needs «تم الاطلاع»; a
  normal one has «تحديد كمقروء». Details include the pilgrims list and «تصدير قائمة المعتمرين».

## Business rules — US 189761 group leader OTP confirmation
- The External Agent confirms the group leader's mobile and email with two separate 6-digit codes, on the
  agent's own Group Screen (card «تأكيد بيانات قائد المجموعة» in group details).
- Per-channel resend with a 60 s countdown and remaining attempts. Status: غير مؤكد · مؤكد جزئياً · مؤكد · منتهٍ.
- States: sent, resend before 60 s, wrong code, one confirmed, expired, attempts exceeded, daily limit,
  delivery failed (correct the number), SMS service down, both confirmed, leader without email, no permission.
- Open questions from the story: "Expired" is undefined; E6 and E7 have the same text; BR-10 vs an edge
  case; the verify button is an assumption.
- TODO: link to the file with the External Agent group-details screen (not in our files).

## General requirements
- Design rules (DS, tables, forms, states) are in `docs/decisions.md`; the checklist is
  `docs/definition-of-done.md`.
- Every screen is built from an approved Screen Template (List, Details, Create, Popup); see
  `docs/design-system/screen-templates.md` (2026-12-17).
- TODO: non-functional requirements (accessibility level, performance, localisation beyond Arabic/EN toggle).
