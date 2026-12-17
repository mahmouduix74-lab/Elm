# Decisions — general rules and instructions from the user

Owned by the **Instructions session**. Any new general instruction the user gives in **any** session
is added here (newest at the bottom of its group), as a short bullet with its date.

- Dates are the dates the rule was recorded in this repo (git history).
- Bullets dated 2026-10-12 to 2026-11-05 come from the session notes on two unmerged branches:
  PR #1 `claude/fervent-wozniak-g8fs6t` (Notifications file, Cities, US 189761, DGA homepage) and
  PR #2 `story2-beneficiary-notifications-preview` (Beneficiary Satisfaction Notifications).
- When two rules disagree, the newer one applies. Older rules that were replaced, and open conflicts,
  are listed in the last section.
- Product facts are in `docs/product.md`, terms in `docs/glossary.md`, component details in
  `docs/design-system.md`.

## Working setup
- 2026-10-11 — Figma work goes through the Figma MCP; this repo carries context between sessions.
- 2026-10-11 — Load the figma-use skill before any `use_figma` call.
- 2026-10-19 — Figma tokens the user pastes (e.g. for reading comments through the REST API) stay out of the repo.
- 2026-11-26 — Don't keep account or access details in the design-system guide.
- 2026-11-29 — Figma must be signed in as the user's Elm member account (mataha); the old guest account is no longer used. If `whoami` shows it, ask the user to reconnect and start a new session.

## Sessions and repo
- 2026-12-06 — Save the rules the user gives in the repo so they persist across sessions. Since 2026-12-09, any new general instruction, in any session, is added to this file.
- 2026-12-09 — Session roles: Main (routes cross-area updates), Design System, Instructions (renamed from Product Info; owns product, glossary, decisions), Stories (every message is a story; never edits docs, proposes changes instead). See "Session roles" in `CLAUDE.md`.
- 2026-12-09 — Before any task, in every session: `git pull origin main` and re-read `CLAUDE.md` and all imported docs.
- 2026-12-09 — After any change to `docs/` or `stories/`: open a PR and merge it to `main` immediately.
- 2026-12-09 — In the Instructions session, every instruction or piece of product info the user sends is added to the right file (`decisions.md`, `product.md` or `glossary.md`) and merged right away.
- 2026-12-09 — Docs are split by area (`docs/design-system.md`, `product.md`, `glossary.md`, `decisions.md`, `definition-of-done.md`, `stories/`); each session type owns one area.
- 2026-12-09 — Docs hold only real information; missing info is written "TODO:", never invented.

## Communication and output
- 2026-11-04 — The user writes in Egyptian Arabic. Reply in short, simple Arabic. When the user says «مش فاهم» or «براحه», drop the detail and explain in a few plain lines.
- 2026-11-04 — After building, screenshot each screen, check it, and send the images. Split images taller than 8000 px into parts (taller ones get downscaled when sent).
- 2026-12-06 — Flag every assumption.
- 2026-12-06 — When the user says "ووريني الاول", build a preview only and wait.
- 2026-12-09 — Story replies, in Arabic and short: story file path · what was built (Figma section link, screens in flow order) · assumptions (one line each) · TODOs · proposed doc changes.

## How to work
- 2026-10-12 — Copy how the existing screens are built: clone their cards, table header, columns and placeholders (e.g. YYYY/MM/DD dates). Don't invent new patterns straight from the library.
- 2026-10-19 — «read the comments and fix them»: read the Figma comments and fix each one.
- 2026-10-19 — The user restored a page's original layout after it was reorganised; keep the user's page layout.
- 2026-10-21 — When the user asks to hide frames, hide them; don't delete them. The user may ask to bring them back.
- 2026-11-03 — Screenshots of the live product are references; the build follows the story with Nusuk Masar components. Match the screenshots (names, filters) only when the user asks.
- 2026-11-04 — Stories usually arrive as an Arabic `.docx` (sections: عنوان القصة، المسار الرئيسي، الحقول والبيانات، مسارات الخطأ، قواعد العمل، معايير القبول، الواجهة). Read it fully before starting. Extract the text with python/zipfile; pandoc tables are unreadable.
- 2026-11-04 — If the story points to an interactive prototype (`تصور_N_….html`) and the user sends it, it is the source of truth for layout and behaviour; follow it, styled with Nusuk Masar.
- 2026-11-04 — Search existing screens for the same pattern first (the working file, Umrah Individuals pages «مفوض الوزارة» and «شركات العمرة», Screen Template), say what you found, and follow it. Don't invent a pattern when one exists.
- 2026-11-04 — Clone the closest existing screen and edit it.
- 2026-11-04 — The user often edits Figma right after a build. Before every write, re-read the current node; never revert the user's edits.
- 2026-11-04 — «راجع التعديلات»: diff what changed, list it, flag inconsistencies, and change nothing until asked.
- 2026-12-06 — Don't touch the user's own edits (e.g. the bulk bar and the "bulk action" section the user added).
- 2026-12-17 — **Screen Templates.** The file «Screen Template | Nusuk Masar (Copy)» (`XwLQSAa0UutD5ialSLRyTI`)
  holds the templates for the pages we design. **Follow its guide step by step for every new screen**
  («دي سكرينات تمبلتس للصفحات اللي بنعملها ديزاين امشي علي الجايد خطوه ب خطوه»):
  1. Pick the family and template.
  2. Read the Spaces diagram and the Guide.
  3. Copy the Example, don't rebuild it.
  4. Put content only into the numbered spaces.
  5. Keep the shell, the space order, the components, Auto Layout and action placement.
  6. Check against the template.

  Details are in `docs/design-system/screen-templates.md`. Where an older rule disagrees, the
  template applies; see the last section. Said because «انت كتير بتعمل حاجات غلط».
- 2026-12-17 — **The template wins**: wherever a Screen Template disagrees with an older rule, follow
  the template (the user's answer: «Template wins»). This settles every template conflict in the last
  section, **except the screen width, which stays 1728** («1728. دي تمام»): copy the Example and
  widen the frame to 1728; its Auto Layout keeps the layout.

## Files and where to work
- 2026-10-11 — Umrah Individuals is the team's shared file: new designs go in a new section or page; touch existing screens only when asked.
- 2026-10-12 — On a page the user has laid out in sections, put new frames inside the matching inner section.
- 2026-10-21 — In the Notifications and Imtithal Cities files, a thick green persona banner with the persona name sits above that persona's story sections ("same style as the previous page").
- 2026-11-04 — The user splits a story by path: one section per path (e.g. «تأكيد إرسال…» and «رفض إرسال…»). A path goes list → details → modal → back to the list with a snackbar → سجل التحديثات, joined with connectors.
- 2026-11-26 — One Figma section per story (outer `#323232` → green title card → inner `#1e1e1e`, screens at y 563, 160 px apart).
- 2026-11-29 — Nusuk Imtithal main file is shared: only add or change what the user asks for there.
- 2026-12-06 — Build new stories in the Draft file first ("في فايل الدرافت"); the user moves approved work to the main file.

## Naming
- 2026-11-04 — «ركز في المسميات»: use the story's exact Arabic labels; rename nothing (see "Following stories").
- 2026-11-04 — In the Notifications and Imtithal Cities files: section `«<feature> — <flow> (US N)»`, title card with the title and «US N», screens named «N — وصف».
- 2026-12-09 — Figma story section: `<story title> — <ticket>`.
- 2026-12-09 — Story files: `stories/NNN-short-name.md`, next 3-digit number, English kebab-case name (never Arabic in the filename).
- 2026-12-09 — Frames for assumed screens or states are named with "(Assumed)".
- 2026-12-09 — Story commits: `Story NNN: <short title> (<ticket>)`.

## Following stories
- 2026-10-21 — Only what the story requires: no explanatory additions, notes or extra labels.
- 2026-11-04 — Keep every mandatory field from the story. Merge closely related fields only when the user asks (e.g. «اسم الفندق ورقم التصريح»).
- 2026-11-04 — Action labels are specific (e.g. «إرسال إلى مركز الرصد»), as the story gives them.
- 2026-12-06 — Follow the user story exactly; change nothing. Use only its names, labels, messages, field order and controls (e.g. "Remove Area" is a button among the filters). Also given 2026-10-21 («follow the story to the letter») and 2026-11-03 («apply everything in the stories, add nothing, remove nothing»).
- 2026-12-06 — Don't invent card titles or step names. With none given, hide the card header and use the story's window name for the stepper step.
- 2026-12-14 — Every section (card) always has a visible title; never hide the card header (e.g. the attachments card is titled «المرفقات») («اي سكشن اكيد هيكون ليه تايتل»). With no title in the story, use a fitting title and mark it Assumed.
- 2026-12-06 — Don't add things the story doesn't ask for; flag every assumption.
- 2026-12-09 — Stories run through `/story`: save to `stories/NNN-short-name.md`, build flow → screens → all states in Figma with the DS only, check against `docs/definition-of-done.md`, commit, push, merge, reply.
- 2026-12-09 — In `/story`, never ask questions: assume, mark "Assumed", list assumptions, continue. Missing edge cases and states are filled in and marked Assumed. Filling gaps never changes what the story gives.

## Design system
- 2026-10-11 — Use Nusuk Masar components first; Platforms Code only for what Nusuk Masar lacks.
- 2026-10-12 — When cloning old screens, swap old-library components for DS ones.
- 2026-10-12 — Ignore the old brown palette entirely; anything cloned from old screens uses primary green (SA600).
- 2026-10-12 — Convert any non-IBM text (Gotham, 29LT Zarid, Inter) to IBM Plex Sans Arabic at a size that looks the same: Arabic Zarid × 0.82 (Zarid 20 → IBM 16); Gotham digits and Latin text keep their size.
- 2026-10-17 — Platforms Code (DGA) components keep their main component's padding and spacing; override only the content («انا عايز زي الكمبوننت اللي موجود في dga»).
- 2026-11-26 — No hand-typed hex, fonts or spacing: use library styles and variables.
- 2026-11-26 — IBM Plex Sans Arabic only (never Zarid or Gotham).
- 2026-12-06 — Follow the DS very strictly: DS components and their exact variants, never a look-alike.
- 2026-12-09 — **Always build with design-system components from `docs/design-system.md`, with the correct variant, state and size** (`language` = arabic, `platform` = desktop). Never detach, never hardcode values (colours, fonts, spacing, radius, shadows), and never create a new component when an existing one or one of its variants fits.

## Shell
- 2026-10-15 — Use the new library `Nav Bar` and `top_bar`.
- 2026-10-15 — Hide the star and drag icons on nav items.
- 2026-11-03 — The nav shows only the story's group and page; hide the other sections and items (hide, don't delete).
- 2026-11-26 — nav_bar keeps its component height (946); never stretch it.
- 2026-12-14 — Screens are **1728** wide from now on, not 1440 («اعتمد مقاس الشاشه يكون ١٧٢٨»). Example: the add-assignment screen `4242:43662` (content 1360 + stepper 368). Existing 1440 screens stay as they are unless the user asks.
- 2026-12-17 — Screens stay **1728** wide («1728. دي تمام»), the one exception to «the template wins»:
  copy the template Example (1440) and widen it to 1728. The `Nav Bar` is as in the Example (268 wide,
  the screen height).

## Tables and lists
- 2026-10-19 — One main status per row (status chip). Secondary statuses (read state, send result, priority, classification) use the sub-status (text + dot). The read state is named «حالة القراءة» (2026-11-04).
- 2026-10-20 — No table inside a table: an expanded row shows a timeline, not a nested table.
- 2026-11-04 — Columns keep their natural width; never shrink columns or truncate text. Let the table scroll.
- 2026-11-04 — Stats cards above the table: `statistics_card` for the total + `rating_card` per status.
- 2026-11-04 — No search box unless the story asks.
- 2026-11-04 — Add a first-visit empty state when relevant.
- 2026-11-26 — Wide tables: sticky actions column, the rest scrolls horizontally (from the right).
- 2026-11-26 — Row actions are the eye + "···" (context_menu).
- 2026-12-06 — In tables use the column variant that matches the data type (date column for dates, time column for times, status, checkbox, …); `{label}_name` only for plain text.
- 2026-12-06 — Pagination (DS `paginator`) is mandatory whenever there is a table.
- 2026-12-06 — A toolbar above a table is the DS `table_header`, not loose icon buttons.
- 2026-12-06 — `table_header` stays the width of the table inside its card (1092), not the 1440 page width.
- 2026-12-06 — Bulk actions use the DS bulk-action bar at the bottom of the list.
- 2026-12-10 — Add the DS `table_header` only when the user story has export (تصدير) or the user story asks for a table header. Stories usually don't mention a header, so export is the usual trigger. If the story has neither, the table has no `table_header` («لو مفيش تصدير ميحطش التيبل هيدر»، «لو انطلب في اليوزر ستوري»).
- 2026-12-13 — `statistics_card` stays at its component width (269), unless its title is a bit long; then it may be wider («العرض بتاع الكارد اللي فيه الستاتكس بيبقي 269 تمام الا لو في تايتل كبير شويه»).
- 2026-12-14 — `statistics_card` is always 269 wide; when its title is long, the card hugs its title instead («عرض الكارد بتاع الستاتكس بيكون ٢٦٩ دايما اوكي الا لو التايتل كبير بيبقي هج علي مقاسه»).

## Forms (Add / Edit)
- 2026-10-12 — On editable tables (e.g. permissions), save / cancel appear only after the user changes something.
- 2026-11-26 — Add / Edit are full pages with the stepper, not modals.
- 2026-12-06 — In add screens only the fields area is 728 wide (not the whole content); cards stay full width (1024); fields in 2 × 352 columns, aligned right.
- 2026-12-06 — Action buttons are pinned to the bottom of the screen.
- 2026-12-06 — Choosing between two methods uses the DS `content_switcher`.
- 2026-12-06 — Required-field errors: field state=error with helper text "الرجاء تعبئة الحقل المطلوب.".
- 2026-12-06 — Read-only auto-filled fields (e.g. المشرف) use `input` state=disabled.
- 2026-12-14 — New add-assignment style (the user's screens in section «إضافة إسناد جديد — 200659», e.g. `4255:46317`), applied to every add screen there («ظبط هنا بقي الاستايل الجديد اللي عملناه في اضافه الاسناد»): 1728×1117; the method choice is a pair of DS `radio_button` tiles (الإسناد بالفلاتر / الإسناد بنوع التقييم) instead of `content_switcher`, which stays hidden; in by-filters mode, the bulk summary is a DS `package_card` to the left of the form (title, المنطقة / نوع الموقع rows, الشركة / نقطة الخدمة on its filter line, closing sentence) instead of the blue infobox.

## Flows and states
- 2026-10-12 — Design every case and modal as its own frame (default, changed, modal, result, success), in order left → right.
- 2026-11-04 — After approve or reject: back to the list with a success snackbar, and the row's status changes.
- 2026-12-14 — Don't build these states unless the user asks for them: action-menu screens (قائمة الإجراءات), search & filter (البحث والتصفية), no results (لا توجد نتائج), empty state (حالة فارغة), loading (جاري التحميل) and system error (خطأ في النظام). The user deleted them from the Reports page («متعملش الحالات دي تاني الا بطلب مني»).

## Details screens and activity log
- 2026-10-20 — Activity-log entries are "date first": date + time, avatar, actor (grey) over the action (bold); a failure or rejection keeps its reason block (label + grey box).
- 2026-11-04 — Build details screens from the existing details screen (headerMain, tabs, cards). Action buttons sit in the header (top-left), not in a bottom bar.
- 2026-11-04 — Every action (approve, reject, read, comment) is recorded in «سجل التحديثات», never as a new section or card such as «القرار». Actions are past-tense sentences («أنشأ الإشعار وأرسله…», «اطّلع على الإشعار», «رفض الإشعار»).

## Content and data
- 2026-10-12 — Use real-looking data, not placeholders like «مستخدم 3» or «XX».
- 2026-10-17 — «خد بالك من الارقام»: check the numbers (said on the DGA homepage, where digits were mixed).
- 2026-12-06 — فئة التقييم values are تقييم ذاتي / تقييم امتثال.
- 2026-12-06 — Assigned-locations table has 13 columns in the order recorded in `stories/001-assignments-list.md`; the unassigned table follows the same pattern («طب المواقع غير المسنده اعملها زيها»).

## Feature decisions
The user's design decisions for one feature. Product facts for each feature are in `docs/product.md`.

### Movement notifications (Notifications file)
- 2026-10-12 — Delivery log: one row per delivery attempt per channel; no grouping by notification; المحاولة removed, سبب الفشل kept; date and time in one cell. The HTML v6 extras (merged rows, internal send references, full IDs, per-column filters) are not adopted. The user later hid the actions column.
- 2026-10-12 — Rules (NTF-01): no case codes (ح-1…) and no cards under the table; no buttons in the title row; «استعادة الافتراضي» dropped. The pending count «N معلّقة» is removed until the business defines it.
- 2026-10-12 — In this file, save / submit buttons sit at the bottom (primary on the left, tertiary link on the right); the title-row button slot is only for page actions such as «إنشاء إشعار».
- 2026-10-12 — Permissions (NTF-02): option 5, the two-list modal.
- 2026-10-12 — Details: tabs «التفاصيل» + «سجل التحديثات»; no cards for reason, company read status or delivery channels.
- 2026-10-13 — UO side: redesign only the list, details and critical modal, in a separate section. Movement notifications are a 4th tab «إشعارات التحركات» (tab only, no side-menu item); no case codes (ج-1…). Not built: home ticker strip, daily entry/exit report, ministry read-tracking screen, send modal.
- 2026-10-15 — Settings: a two-step stepper (قواعد الإشعارات · صلاحيات الاستقبال), no review step (save directly); «+ إضافة» opens a side window.
- 2026-10-15 — Top bar product «العمرة» (not «الحج»).
- 2026-10-19 — Settings first view: all statuses off; the recommended defaults show in a disabled look. Timing before / after is a dropdown.
- 2026-10-19 — Merged list (list + delivery log): send result, reason and date stay in the main table; قنوات الإرسال removed; الأهمية is the only main status.
- 2026-10-19 — Donut and chip colours: the user picked distinct hues for importance (حرج pink, عالٍ purple, متوسط gold), pastel send-result colours, and table importance chips that match the donut.
- 2026-10-19 — Details: side summary card (70/30) on the details tab only; side-card label «تاريخ الإرسال», the same name as the list column.
- 2026-10-20 — Per-channel send detail: the expanded row (option C) is approved; hover (B) is kept as an alternative. An info icon sits next to «فشل جزئي» because users won't know to hover.
- 2026-10-20 — Apply the Backoffice decisions to the UO side.

### Beneficiary Satisfaction Notifications (Imtithal Cities file)
- 2026-11-04 — Create: two steps with the green `stepper` (step 1 data, step 2 «مراجعة البيانات»), following the existing review pattern: read-only cards with a chevron, plain paragraph text, primary action + «السابق» + «إلغاء».
- 2026-11-04 — Details tabs «البيانات الأساسية» + «سجل التحديثات».
- 2026-11-04 — Reject modal: `modal_window` with a required reason in a text area (500-character counter) and a red «تأكيد الرفض».
- 2026-11-04 — Top bar and breadcrumb product «العمرة» (not «نسك امتثال»).
- 2026-11-04 — Story 4: the company comment is an inline card, not a modal; no row highlight in the list; priority is a sub-status.

### Cities (US 193517)
- 2026-11-03 — Names, columns and filters as in the reference screenshots; no search; nav «الاعدادات الجغرافية» › المدن only; 4 cities in the list. Header cells read label · sort · filter.
- 2026-11-03 — The user renamed «الرقابة و الامتثال» to «نسك امتثال».

### US 189761 (group leader OTP)
- 2026-10-21 — Build in a new page. Only frame 1 is shown; frames 2–12 are hidden, not deleted, until the user asks for them.

### Transport Information Center homepage (DGA review)
- 2026-10-17 — Aim for a DGA-compliant version; show the changes on a before / after board. Header bars use the DGA default padding (32).

## Superseded or conflicting older instructions
| Older instruction | Replaced by / conflicts with | Applies now |
|---|---|---|
| Send preview images before touching Figma and wait for «نفّذ»; decide new or changed components with the user (2026-11-04) | `/story` never asks questions (2026-12-09); preview only on «ووريني الاول» (2026-12-06) | Newer rule. Component needs go under "Proposed doc changes" |
| Wide tables overflow to the left of the frame (2026-10-12) | Sticky actions, the rest scrolls horizontally with a scrollbar (2026-11-26) | Newer rule |
| Nav Bar resized to the frame height (2026-10-15) | nav_bar keeps 946, never stretched (2026-11-26); Screen Templates: 268 × 900 (2026-12-17) | Template: as in the copied Example (268 wide, the screen height) |
| Cities: paginators removed because the story didn't name them (2026-11-03) | Pagination mandatory whenever there is a table (2026-12-06) | Newer rule |
| Cities: four loose icon buttons instead of `table_header`; tables detached to reorder header icons (2026-11-03) | DS `table_header` (2026-12-06); never detach (2026-12-09) | Newer rules |
| `table_header` above every table (2026-12-06) | `table_header` only when the user story has export or asks for a table header (2026-12-10) | Newer rule |
| Field error text "هذا الحقل مطلوب" (older screens) | "الرجاء تعبئة الحقل المطلوب." (2026-12-06) | Newer rule |
| Date and time in one cell / one line in lists (2026-10-12, 2026-11-04) | Column variant per data type: `appointment_date`, `appointment_time` (2026-12-06) | TODO: confirm for date-time values |
| Create flows have a «مراجعة البيانات» review step by default (2026-11-04) | Don't add what the story doesn't ask for (2026-12-06); movement-notification settings have no review step (2026-10-15); Screen Templates: the last wizard step is always Review and Submit «مراجعة الطلب» (2026-12-17) | Template (confirmed 2026-12-17): every creation wizard ends with «مراجعة الطلب» |
| Activity log as a local "date first" timeline (2026-10-20), local component because `historyTimeline` texts use Gotham (2026-11-04) | DS `historyTimeline` with Hijri on line 1 and "Gregorian م · time" on line 2 (`design-system.md` §5); DS components only (2026-12-09) | TODO: confirm which |
| Hand-picked hex colours for donuts and chips (2026-10-19) | No hand-typed hex (2026-11-26) | TODO: confirm |
| Status chips: غير مقروء = `in_Progress` (movement notifications, 2026-10-12) vs `awaiting_Approval` (beneficiary, 2026-11-04); غير فعال = `deactivated` (Cities, 2026-11-03) vs `inactive` (`design-system.md`) | — | TODO: confirm one mapping |
| Local `otp_digit` component, since Nusuk Masar has no OTP input (2026-10-21) | "Never create a new component or style of our own" (`design-system.md` core rule) | TODO: confirm |
| Every story covers empty / loading / error / success states (`/story` workflow and DoD, 2026-12-09) | Don't build action-menu, search & filter, no-results, empty, loading or system-error screens unless the user asks (2026-12-14) | Newer rule. `docs/definition-of-done.md` and `.claude/commands/story.md` still ask for these states (they change only when the user asks) |
| Choosing between two methods uses the DS `content_switcher` (2026-12-06) | Add-assignment method choice is a pair of `radio_button` tiles (2026-12-14); Screen Template Create 02: a deciding choice is option tiles (`radio_button`) in one row (2026-12-17) | Option tiles, in every form |
| Desktop screens 1440 wide (`design-system.md` §4, DoD) | Screens 1728 wide (2026-12-14), confirmed 2026-12-17 over the 1440 Examples | 1728 |
| Card header hidden when the story gives no card title (2026-12-06) | Every section (card) always has a title (2026-12-14) | Newer rule. `docs/definition-of-done.md` still says to hide the header (changes only when the user asks) |
| Screens 1840 apart with a persona banner (Notifications and Cities files, 2026-10-21) | Story section layout: screens 160 px apart, no banner (2026-11-26) | Per file. TODO: confirm whether the Draft file also gets persona banners |
| Screens 1728 wide (2026-12-14) | Screen Template Examples are 1440 wide (2026-12-17); the Guide doesn't fix the width | **1728** (user, 2026-12-17: «1728. دي تمام»): copy the Example and widen it (Auto Layout). The one exception to «Template wins» |
| nav_bar keeps its component height 946, never stretched (2026-11-26) | Screen Template Examples: `Nav Bar` 268 × 900, the screen height (2026-12-17) | Template (confirmed 2026-12-17) |
| `table_header` only when the user story has export or asks for it (2026-12-10) | Screen Templates: the table toolbar is required (result count at the start; filter and Export at the end) (2026-12-17) | Template (confirmed 2026-12-17): the toolbar (result count + filter) is always there; Export only when the story has export |
| Pagination mandatory whenever there is a table (2026-12-06) | Screen Templates: `paginator` shown only when results span more than one page (2026-12-17) | Template (confirmed 2026-12-17) |
| Row actions are always eye + "···" (2026-11-26) | Screen Templates: row-action configuration A (Eye + More) · B (More only) · C (Eye only) · D (none), by story, permissions and status (2026-12-17) | Template |
| `statistics_card` always 269, or hugs a long title (2026-12-13, 2026-12-14) | Screen Templates: exactly 3 or 4 KPI cards share the row width equally; 5+ keep their width in a horizontally scrolling row (2026-12-17) | Template (confirmed 2026-12-17) |
| Details: action buttons in the header, top-left, not in a bottom bar (2026-11-04) | Screen Templates: decisions only in a sticky action bar at the bottom, primary outermost at the end; status templates have none (2026-12-17) | Template |
| Add / Edit footer: primary حفظ / حفظ التعديلات + tertiary إلغاء (`design-system.md`) | Screen Templates: حفظ كمسودة (start) · السابق + التالي (end); submit on the review step (2026-12-17) | Template (confirmed 2026-12-17), on every add / edit page; the story's own labels still win |
| Form fields area 728, 2 × 352, gap 24 (2026-12-06) | Screen Template Create Example: fields area 708, 2 × 346, gap 16 (2026-12-17) | Template |
| Delete confirm modal: red confirm + tertiary «إلغاء» (`design-system.md`) | Screen Template Popup 01: primary medium + secondary medium; the example's red confirm has no published destructive variant (2026-12-17) | Template. TODO: destructive variant |
| Cities: header cells read label · sort · filter (2026-11-03) | Screen Templates: no filters in column headers; filters only in the toolbar (2026-12-17) | Template |
| Details header: `headerMain` or the local title frame (`design-system.md` TODO) | Screen Templates: the Example's local title frame with back button, title and status chip (2026-12-17) | Template |
