# 016 — تحديث بيانات المخيم / السكن (Update camp or housing data)

| Field | Value |
|---|---|
| Ticket | Assumed: none given |
| Product / module | Nusuk Imtithal — إدارة المواقع › قائمة المواقع (المساكن و المخيمات) |
| Figma file | Draft (`oTNieiL2D1LkLhAKnQl2Zg`), page «🚩 Geographic Configurations» `2060:6` |
| Figma section | «تحديث بيانات المخيم / السكن» [4436:37670](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4436-37670) (inner `4436:37673`) |
| Status | Draft |

## User story
> اضافة تعديل بيانات مخيم او تعديل بيانات سكن

## Source text
```
اضافة تعديل بيانات مخيم او تعديل بيانات سكن
وريني الاول قبل ما تصمم هتكون ازاي
```
Sent with 2 screenshots of the live product (references; data and fields taken from them):
- «تحديث بيانات المسكن موقع اسرار» — «يرجى عند تعديل البيانات الضغط على زر "حفظ".» — رقم مركز الضيافة · مدير المركز · رقم جوال مدير المركز · جنسية الحجاج · «تحديد إحداثيات الموقع (اختياري)»: «الصق رابط خرائط جوجل» + «استخدام الإحداثيات من الرابط» + map · «حفظ» · «إلغاء».
- «تحديث بيانات المخيم موقع جديد» — رقم المركز · مدير المركز · رقم جوال مدير المركز · رقم المخيم · اسم مركز الضيافة · same coordinates block · «حفظ» · «إلغاء».

After a text preview (Popup 05) the user chose: `Make it a full page` (2026-12-23).

## Acceptance criteria
- AC1 — The user opens «تحديث بيانات المخيم» / «تحديث بيانات المسكن» for one location.
- AC2 — The form shows the fields above, prefilled with the current data.
- AC3 — Coordinates are optional: paste a Google Maps link, use its coordinates, see the map.
- AC4 — «حفظ» saves; «إلغاء» leaves without saving.

## Fields and data
| Form | Field (label as given) | Control | Required |
|---|---|---|---|
| Camp | رقم المركز | input | Assumed yes |
| Camp | مدير المركز | input | Assumed yes |
| Camp | رقم جوال مدير المركز | input | Assumed yes |
| Camp | رقم المخيم | input | Assumed yes |
| Camp | اسم مركز الضيافة | input | Assumed yes |
| Housing | رقم مركز الضيافة | input | Assumed yes |
| Housing | مدير المركز | input | Assumed yes |
| Housing | رقم جوال مدير المركز | input | Assumed yes |
| Housing | جنسية الحجاج | dropdown_field | Assumed yes |
| Both | الصق رابط خرائط جوجل | input (optional) + button secondary «استخدام الإحداثيات من الرابط» | No («اختياري») |
| Both | Map | the Draft's map pattern «Flow 2 - Map» (the one the user put in story 015, `4415:74457`), at the card width | — |

## Screens
| # | Screen | Purpose | Screen Template | Node |
|---|---|---|---|---|
| 2 | تحديث بيانات المخيم — الخطوة 1: البيانات | Wizard step 1: card «بيانات المخيم» + card «تحديد إحداثيات الموقع (اختياري)» | Create 01 (copied from the Draft wizard `4269:57065`, see A1) | [4436:37674](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4436-37674) |
| 4 | تحديث بيانات المخيم — الخطوة 2: مراجعة الطلب | Read-only cards with «تعديل», «حفظ» + «السابق» | Create 04 | [4439:38117](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4439-38117) |
| 7 | تحديث بيانات المسكن — الخطوة 1: البيانات | Card «بيانات المسكن» + coordinates | Create 01 | [4439:38591](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4439-38591) |
| 8 | تحديث بيانات المسكن — الخطوة 2: مراجعة الطلب | Review | Create 04 | [4439:38919](https://www.figma.com/design/oTNieiL2D1LkLhAKnQl2Zg/Nusuk-Imtithal--Draft-?node-id=4439-38919) |

## States
| State | Behaviour | Source |
|---|---|---|
| Filled | Current data prefilled | Assumed |
| Field error | state=error, «الرجاء تعبئة الحقل المطلوب.» | DS rule |
| Invalid link | «الرابط غير صحيح، الرجاء لصق رابط من خرائط جوجل.» | Assumed |
| Success | Green snackbar «تم تحديث بيانات المخيم بنجاح.» / «… المسكن …» | Assumed |

## Review (2026-12-30, «راجع شغلك في حاجات كتير اوي ميسنج من الديزاين سيستم و الطريقه اللي شغالين بيها»)
- The user deleted the screens I added on my own (list menu entry, field errors, success snackbars); only the 4 wizard screens remain (decision 2026-12-14: no extra states unless asked).
- Map placeholder replaced by the Draft's map pattern «Flow 2 - Map», as the user did on the location details (story 015).
- Card, row and title paints bound to tokens (`white`, `text_Primary`, `neutral20`).

## Assumptions
- A1 — The Draft has no copy of the Create Example; the screens are copied from the 1440 add-assignment wizard `4269:57065` (same Example layout: stepper 368, main 1072, cards 1024, fields 708 / 2 × 346 / gap 16). Width 1440 like the other pages here.
- A2 — Full page in the wizard shell (user's choice). Steps: «تحديث بيانات المخيم» / «تحديث بيانات المسكن» (window name) → «مراجعة الطلب» (template: last step is always Review).
- A3 — Footer: the story's labels win. Step 1: primary «التالي» + tertiary «إلغاء»; review: primary «حفظ» + tertiary «السابق». No «حفظ كمسودة» (no drafts).
- A4 — The hint «يرجى عند تعديل البيانات الضغط على زر "حفظ".» is not shown (no subtitle in the wizard top bar).
- A5 — Entry from the list's «···» menu, new item «تحديث بيانات المخيم» / «تحديث بيانات المسكن» on top of the existing items.
- A6 — All data fields required; coordinates optional (as in the screenshots).
- A7 — Sample values replace test values (decision 2026-10-12): camp 166 · فهد القحطاني · 0551234567 · 2 · موقع جديد; housing 1 · خالد العمري · 0559876543 · إندونيسيا.
- A8 — The coordinates card has its own title «تحديد إحداثيات الموقع (اختياري)» (every card has a title).

## Open questions / TODOs
- TODO: map — no library component; the Draft's local map pattern «Flow 2 - Map» is used.
- TODO: copy the Create 01 and Create 04 Examples into the Draft, so these screens can be rebuilt from them.
- TODO: ticket number; which fields are required; جنسية الحجاج options.

## Proposed doc changes
- `docs/design-system.md` — maps: no component; decide the source.
- `docs/decisions.md` — edit forms of a few fields: full page wizard (user, 2026-12-23: «Make it a full page») instead of Popup 05.
