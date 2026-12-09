# Product

Owned by the **Product Info session**. Only facts that came up in our work; gaps are marked `TODO:`.

## Products
### Nusuk Imtithal (نسك امتثال) — current work
- Part of the Nusuk platform shell "منصة نسك مسار"; designs follow the Nusuk Masar design system.
- Figma: main file (team's shared) and our Draft file (see `docs/design-system.md` §2).
- Areas (Figma pages):
  - 📂 Admin: Geographic Configurations, Packages, Campaigns, Shifts, Teams, Evaluation Types, Human Resources.
  - 📂 Ministry: Service Providers.
  - Assignments (إدارة الإسنادات), in the Draft file: UC020 list, story 200658, story 200681.
- TODO: product goals and success metrics.

### Umrah Individuals — earlier work
- Page "مفوض الوزارة - تحسينات" (Ministry delegate improvements), in two groups: الباقة الشاملة and
  الباقة المخصصة.
- Flows: stopping/activating packages for OTA, by country, by nationality and by days; booking
  management; the travel-agents list. Each flow: list → details → confirmation modal → result.
- Tickets seen: 172376, 172388. TODO: the stories for these flows.
- TODO: product goals.

## Users
- **Ministry employee** — the top bar in the Assignments screens shows the role "موظف وزارة".
  TODO: confirm this is the real role for Assignments, not a template sample.
- **Admin** — owns the 📂 Admin pages. TODO: role details.
- **مفوض الوزارة (Ministry delegate)** — user of the Umrah Individuals improvements.
- Assignees (not app users as far as we know): teams (الفريق), supervisors (المشرف), inspectors
  (المراقبين). TODO: confirm whether supervisors/inspectors use the product.

## Platform
- Web, **Desktop 1440**, **RTL Arabic**. Tablet/Mobile styles exist in the DS (`RWD/...`), but all
  screens so far are desktop. TODO: confirm whether tablet/mobile are in scope.
- Shell: nav_bar (right side menu), top_bar ("منصة نسك مسار / نسك امتثال", "إنشاء بلاغ", language, notifications, user).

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

## General requirements
- Use the Nusuk Masar design system strictly (see `docs/design-system.md`).
- Every table has pagination; every flow covers empty, error and success states.
- Add / Edit are full pages with the stepper, not modals.
- TODO: non-functional requirements (accessibility level, performance, localisation beyond Arabic/EN toggle).
