# Components — Icons

Part of the design-system docs (index: `docs/design-system.md`). Read on 2026-12-09.
Two sources: the **icons page of Nusuk Masar** (first choice) and the separate **Icons library**
(for what Nusuk Masar lacks).

---

## 1. Nusuk Masar icons
Page [14:18](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=14-18) ("↪ icons ✅ ♾️") · icons frame [1356:4121](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1356-4121)

- **168 standalone icon components**, all 24×24, plus 2 component sets (below).
- Library text: the page groups functional icons, specific icons, flags and payment icons.
- Use: put an icon in a component's icon slot with the slot's instance-swap property
  (e.g. `↪ first_icon#511:0` on `button`); never draw or detach icons.
- Duplicates in the library: `icon/play` (2584:1857 and 3398:3527) and `icon/link` (3226:820 and
  4519:99). One icon has a blank name (851:1409). Two break the naming pattern: `icon_file_done` and
  `icons/rituals`. TODO: which `icon/play` and `icon/link` to use.

### Icon sets
| Set | Key | v | Variants |
|---|---|---|---|
| `Flags` [618:2000](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=618-2000) | `39d29b345cdc719d092e998be8988d3acb8aa120` | 804 | `Country` (201 countries + European Union); `Style` Flag · Square; `Radius` Off · On |
| `paymentMethod` [6031:11951](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6031-11951) | `61a4239c4216b55accb0e7344c319825ff305031` | 54 | `Provider` AmazonPay · Amex · ApplePay · Bitcoin · BitcoinCash · DinersClub · Discover · Etherium · GooglePay · Lightcoin · Maestro · Mastercard · PayPal · Payoneer · Qiwi · Stripe · Visa · Yandex; `Size` Large · Medium · Small |

### All 168 icons (name · node · key)
| Name | Node | Key |
|---|---|---|
| `icon/arrow_circle_down` | [851:1242](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1242) | `7e1899e579b052a1d05d0b43ebaf8e6ca77dce18` |
| `icon/arrow_circle_left` | [851:1235](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1235) | `2845d8d47e88590216ffef3cba5959e4a3a559e1` |
| `icon/arrow_circle_up` | [851:1228](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1228) | `266d80f29fa79e8b325c72801e16459004513ae4` |
| `icon/arrow_circle_right` | [851:1210](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1210) | `dfb7f8d0e72c91d70883c7931ccfa6ee4b35f42f` |
| `icon/arrow_down` | [851:1179](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1179) | `055c63b4a8ebba73d56f9d65a49abc366fb1e98c` |
| `icon/arrow_left` | [851:1221](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1221) | `0f43d076afaf770b6cb58a99b3370041c3924d80` |
| `icon/arrow_up` | [851:1204](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1204) | `1218acd092c4d3a986d7e502f2bbf0e91d3b006f` |
| `icon/arrow_right` | [851:1189](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1189) | `8c1d007599c4dd9d615df726e767f389e23c4ce5` |
| `icon/chevron_down` | [851:1200](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1200) | `26ca599191a83b88455ca06a2de61f7c300c31d0` |
| `icon/chevron_left` | [851:1185](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1185) | `a93702893836a09d92307ea24e5fd70628f64754` |
| `icon/chevron_up` | [861:3396](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3396) | `e7f13a92b9c141dccc2ec88072bd8a806b29fdf7` |
| `icon/chevron_right` | [851:1196](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1196) | `5f7ad9027228a1098e6796a442a864143a15b4f5` |
| `icon/circle_check` | [851:1336](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1336) | `d2cd10b65d07e42fe5eb252a50c287d6840f9482` |
| `icon/circle_decline` | [851:1342](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1342) | `da76c00c0fb2cfd587a75453fd03767f2d6f6903` |
| `icon/circle_quote` | [851:1349](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1349) | `5a547374671a59448adcbf23bd5b57235816e4cf` |
| `icon/info` | [875:8253](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=875-8253) | `f591b76eaa0682960e03b1b32440eb089433e3c8` |
| `icon/circle_warning` | [851:1386](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1386) | `be0f87709df5b403f7f6ba06ff6055bd267c9af3` |
| `icon/search` | [851:1356](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1356) | `04050ab016db11aa1d9c3a2eb1cf09a5e3869791` |
| `icon/mixed` | [861:3446](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3446) | `374fc9a1ae4afb8ccb1528aa7bc87a73b3f841d8` |
| `icon/circle_mixed` | [4609:423](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4609-423) | `14d8f8d15953909afc468d06ae79c268a17bdf16` |
| `icon/add` | [2549:15323](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2549-15323) | `017f4710b9e39f0406b1254e64ead271642f0354` |
| `icon/circle_add` | [861:3447](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3447) | `c44b4f578512b0de182669f0f7016913be9b1aab` |
| `icon/assignee` | [851:1250](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1250) | `e269f55931dad65e341e0c29ec557faaa4423baf` |
| `icon/user` | [1103:5354](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1103-5354) | `9c8a4912a1f2b376e80332a964f905300df95456` |
| `icon/add-user` | [5916:3546](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5916-3546) | `aaa8b841d04d17670eb89a2367c9589c8afbeac1` |
| `icon/notifications` | [851:1301](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1301) | `73fc82f0c1c3604ca0a962d3d6c593b0e33ae38d` |
| `icon/eye_hidden` | [851:1313](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1313) | `f65f93f5e65bf8e7da141f187324dcf6f30587ea` |
| `icon/eye_show` | [851:1307](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1307) | `e0ee0e1f44aed7d2d41d2f4e877d70eb596c90ca` |
| `icon/edit` | [851:1329](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1329) | `6fd7c9f03821727f0efa1f3e7e6ccd6349f9ed30` |
| `icon/call` | [851:1466](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1466) | `07a038ee3ec9bfece667c6863c4f205952b23468` |
| `icon/message` | [853:1475](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=853-1475) | `bad158f55e55f1fb6a771fe04c88567f632e0149` |
| `icon/filter1` | [851:1323](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1323) | `b78d2c53ad1cb3d2ae2c4ad6756ac4eb9a6ecfd7` |
| `icon/filter2` | [851:1362](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1362) | `d53149fb6ef15837ffb5a16cae93802dc67c6dbb` |
| `icon/delete` | [851:1375](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1375) | `9327b44b707e1951426f113ce606e3fe1fb7136e` |
| `icon/support` | [851:1393](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1393) | `128c9e26faf1195e8e5ea0cef8cfddd8cfdf74fc` |
| `icon/pay` | [861:3410](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3410) | `722c93f2cb39e0aff37877ca4632353a29453411` |
| `icon/file_show` | [861:3417](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3417) | `2b46545ea377cb572e23a1839fd143d8db442065` |
| (blank name) | [851:1409](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1409) | `6cb656972fd9cfd5f46879cfeb1e4f0973f8582c` |
| `icon/file_download` | [861:3401](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-3401) | `8057ec74491ddbac2c353b03327c07898414f898` |
| `icon/file` | [851:1400](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1400) | `ca1886ebfc88ac4ecb3b5fb4a690149e384fd880` |
| `icon_file_done` | [851:1416](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1416) | `902263b582ab4cc4a56ff3c7da1a35a64eed0066` |
| `icon/timer` | [851:1440](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1440) | `624513ae47415d50a4cb0ccffb0327e1ed87c383` |
| `icon/calendar` | [851:1465](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=851-1465) | `0dbc5b8aed3bed10cbb6874f853f5020eafbd9fa` |
| `icon/upload` | [853:1585](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=853-1585) | `ae6754846a4b31cbce69d96aef8b5ad7f4dd7d66` |
| `icon/arrow_return` | [861:4444](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=861-4444) | `b9b2b2fb7184e569365ae1d2dc10f8a0fd698cc5` |
| `icon/print` | [884:11898](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=884-11898) | `f142b7ebcca2295605174b9efcb889706fdbbef3` |
| `icon/home` | [891:11927](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=891-11927) | `a2b2dff6fde2a693c095a4a35a2485b4de168f21` |
| `icon/download` | [922:1942](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=922-1942) | `190d8810b18035295b60c0406b3be832853964fa` |
| `icon/send` | [922:2072](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=922-2072) | `31cffd201757adee90b3608c90890709bfda852b` |
| `icon/decline` | [932:2724](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=932-2724) | `a30a126e48ff0ce4c7a4491e5a2f8126beb6df0e` |
| `icon/setting` | [953:6993](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=953-6993) | `9bdad408b33392268c845ee014e787573059edf3` |
| `icon/more` | [953:7179](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=953-7179) | `643117f86b3c071aa7733dc5fb5cf605f6497882` |
| `icon/pin` | [1103:5406](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1103-5406) | `7513e244a39a34051388c2a4f0b9f813053b0ca3` |
| `icon/navigation` | [1103:5414](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1103-5414) | `5a74b415258f5b5dccf35c06ca69d403460ba96d` |
| `icon/column-resize` | [1138:3525](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1138-3525) | `2085604f82e843824b12e65fb69a71d9183a9641` |
| `icon/move` | [1138:3510](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1138-3510) | `2401cafb9db8d7f968ed8525591094a496eb0e32` |
| `icon/devices` | [1237:637](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1237-637) | `6f5f4d20d175345ab0438b98ea0c6458fd1487b1` |
| `icon/laptop` | [1239:645](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1239-645) | `b229649a9482612b0e9e918e3839ade6bd06b8bb` |
| `icon/mobile` | [1239:652](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1239-652) | `ef3ab6a293a44340516945c54045f19c10ad6c50` |
| `icon/duplicate` | [1239:663](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1239-663) | `bcc5ddeac8e992cc64a52d3818deb3c05512a2f2` |
| `icon/add_above` | [1239:668](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1239-668) | `b0423be300083bb4082ffb8e689b57371779e751` |
| `icon/add_below` | [1239:708](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1239-708) | `4cbd1212c9f96223ffdddeafd54e936ed0b74f7f` |
| `icon/clock` | [1282:9056](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1282-9056) | `9bbb15cb84ea7734f74398d486369efaf9f72c8e` |
| `icon/check` | [1749:14266](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1749-14266) | `d03b2d2254432f90f176b5833b077a3eddc3062f` |
| `icon/phone` | [2062:7096](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2062-7096) | `fd6f8f9c3176115bbd732a3dba359c32537d5279` |
| `icon/email` | [2062:7169](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2062-7169) | `e0b135ad10e2bee4d657721b44e7d0f14207892b` |
| `icon/website` | [2062:7187](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2062-7187) | `c75383abed8aadc572ab7090b76927a3d3746d13` |
| `icon/work` | [2378:27256](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2378-27256) | `016138c6144a2e634a5bbda2e8e821f0010acc9b` |
| `icon/renew` | [2424:12154](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2424-12154) | `c13d1be9c36998b6c78edacdd01ea68dd4480d0e` |
| `icon/loading` | [2432:3147](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2432-3147) | `5bfb80d3efcdc96c5dbbaa781770498b1a2e0b3c` |
| `icon/chat` | [2551:15362](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2551-15362) | `c55c66c7deddd433a5957a87e56aaf5ddb424374` |
| `icon/sort` | [2817:1585](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2817-1585) | `7043f4aaf8b5365709d2e5cc7da625128d7112f0` |
| `icon/star` | [2858:5668](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2858-5668) | `742c4ef51ce566a625e79a3b4188b6334fdd70f1` |
| `icon/link` | [3226:820](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3226-820) | `47f5b3efcb2601708192a79b988c31c1ca56dfe4` |
| `icon/faq` | [3229:4131](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3229-4131) | `46b9eb34da2bc2cf18c2cec1c6e9cd2fd356fd0c` |
| `icon/rotate` | [3282:51](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3282-51) | `4ec7b1f62e892336e0fe6449d6c263243be2c619` |
| `icon/padlock` | [3299:92](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3299-92) | `3ce9b53385915f14f531e3acdcab52c963f89d44` |
| `icon/padlock-2` | [4586:111](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4586-111) | `332aa735a74e78ba95e81195fd6b619c6394a11a` |
| `icon/catering` | [3311:1115](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-1115) | `f07076803c51d2b63fec2017e1321515c3081087` |
| `icon/visa` | [3311:1116](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-1116) | `af28351bf9a2ab9f24d8f207db4a44b733f3b7ce` |
| `icon/rating` | [3311:1047](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-1047) | `ffb9498faefc3478347dd266d6a6f4465728d9d2` |
| `icon/health` | [3377:3520](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3377-3520) | `a722f5f06e3aebd3ec500c24700fbb598bf589c3` |
| `icons/rituals` | [3379:85](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3379-85) | `9eb7f2e4ea84428f14dce37a1727b4a03051e7be` |
| `icon/play` | [2584:1857](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=2584-1857) | `f738c65c2597b265b579446c44555f091b9e2e6c` |
| `icon/volume` | [3398:3520](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3398-3520) | `7b26855f9528421cf57b3c0f6649d566bf1c9ac8` |
| `icon/play` | [3398:3527](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3398-3527) | `dc623a14a00823f17b4d4c4e9030ce06cf014c06` |
| `icon/fullscreen` | [3398:3541](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3398-3541) | `c6727273d2c0743b9f136e84e5b6ab607a2b7962` |
| `icon/shield` | [3459:17543](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3459-17543) | `1949f3f9b91b8b4cca211d3a129dc57bc88ee943` |
| `icon/user-group` | [3462:18440](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3462-18440) | `c56c6350469a153585cb5c778dc4e367a5005c7a` |
| `icon/nusuk` | [3462:18450](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3462-18450) | `72fdf735137c14fcfbb4c31c7396c9e6b58b2043` |
| `icon/contactless` | [4326:9152](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4326-9152) | `2ea79e860ba8db9e43a168051c28512f3aac73cd` |
| `icon/bookmark` | [4344:17196](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4344-17196) | `afd180b4c04a130b5eb006350e0fefcb386199ce` |
| `icon/compare` | [4345:88](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4345-88) | `5bffed687271dfd26517015f1f9858502c304d9e` |
| `icon/change` | [4379:1396](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4379-1396) | `9b4406499278e8c727119a7486a184958c0d0417` |
| `icon/favorite` | [4393:15325](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4393-15325) | `afa37f9ecedc0a5f658d8507999c67cc78d64269` |
| `icon/favorite-fill` | [4438:746](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4438-746) | `ee0b612f8c1cb546680d8d5658ee71c751d0142f` |
| `icon/favorite-remove` | [4400:1400](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4400-1400) | `08f6e8a157bf9ac7fecce37f77a1611fd6b86602` |
| `icon/photos` | [4440:832](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4440-832) | `1286532169f3cd072f797bc2f0c01ec713b4736a` |
| `icon/link` | [4519:99](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4519-99) | `fec6bf03716cf134ebb1a0b53ec5a1ec1d1cc958` |
| `icon/link-again` | [5169:680](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5169-680) | `bf2aee570f44fb903e3d91489f1d149a871811b4` |
| `icon/user-added` | [4723:27078](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4723-27078) | `a8b92341245ed26995bb937c1b2781283f5437e2` |
| `icon/apply-doc` | [4725:9492](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4725-9492) | `ff26f0077a7cba5e1c0e60c0560bc577a47bcc13` |
| `icon/compare-add` | [4839:3572](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4839-3572) | `b6e5e09ead03c33dea086f57afe299b261006167` |
| `icon/compare-remove` | [4839:3573](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4839-3573) | `e2c1c3ff7a5af83743d5d50080159b837f383e6b` |
| `icon/configure` | [5175:181](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5175-181) | `2d3ed04aba6270a6d033204fa8c1f5035b7b07dc` |
| `icon/share` | [5177:166](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5177-166) | `dae9d6d3de9e2f5c72cd220e15c1bae76c45c3c3` |
| `icon/burger-menu` | [7309:41085](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=7309-41085) | `09a8a1fb6977d782032074e8ded71ecf9a008f33` |
| `icon/saudi-riyal` | [7547:3247](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=7547-3247) | `7f09cddab072d1982875bfa18079d8f239f2a10a` |
| `icon/scan` | [32737:67146](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=32737-67146) | `cc99539204351d7ba514da9a06e63ed0cf671976` |
| `icon/city` | [3379:98](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3379-98) | `27c876b61fa237cfbe9dbac50d5ad4d126443b83` |
| `icon/saudiarabia` | [3525:7736](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3525-7736) | `d9f7cbddd86da1608ae10fa5bc1a8f0765093770` |
| `icon/bed` | [3311:971](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-971) | `290d1754a1cbefb857d81db282f07bb9a9554503` |
| `icon/double-bed` | [3311:1113](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-1113) | `7011473136d84c523f240a510114aeaca71baf5a` |
| `icon/transportation` | [3311:1114](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3311-1114) | `8e187d0d004d9a24b20fd4954784eb4d434d0087` |
| `icon/train` | [3693:81](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3693-81) | `64d92e64ba9725f5cb6824a1fd824fd56e9062e9` |
| `icon/car` | [3319:14233](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3319-14233) | `eab7f414c7151b0aca01f3ca09ac5a63d129fe76` |
| `icon/boat` | [3319:14234](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3319-14234) | `e0892c939ebd94e97ee1092bb15aba20a462ac4e` |
| `icon/plane` | [3319:14235](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3319-14235) | `1ae6b90d888365f0f7234c4d9675fa8895c63989` |
| `icon/diabetes` | [4296:24617](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4296-24617) | `1a1b48f85bd65a91a5425b1ee8729dbf6024f69c` |
| `icon/high-blood-pressure` | [4298:24618](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24618) | `eee498b4326bbfee2c04827621f4eeba55046435` |
| `icon/heart-diseases` | [4298:24619](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24619) | `c84f24fc471d4ef0bf007ca022c6c1cdd73e5de1` |
| `icon/dialysis` | [4302:24684](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4302-24684) | `b67bfa8b33d21a3a7916c80f979bc3ea30814b05` |
| `icon/asthma` | [4302:24729](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4302-24729) | `fdbbc22b370ef47ec5f62f9a0c180e1bde003dc9` |
| `icon/health-other` | [4298:24620](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24620) | `9aba9a1a42609ef7bbb68b74d6c648becaed47dd` |
| `icon/vegetarian` | [4298:24621](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24621) | `be64ace23c13088e0032eff0b9ff991fefb98655` |
| `icon/pescatarian` | [4298:24622](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24622) | `3113892df22613679c22edf561073f2bd92530f1` |
| `icon/vegan` | [4298:24624](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24624) | `5471ac2f0c00bad6e3e74c81f8e1732182edba0e` |
| `icon/dietary-other` | [4298:24625](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24625) | `f3657ddf9c7c1ec640c03bb59a788db614088404` |
| `icon/fish` | [4298:24626](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24626) | `e00f43ffc3ebfa8e0a0dee63ba45dbe5f6abb63a` |
| `icon/milk` | [4298:24627](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24627) | `09be82c421bc1a965ee93b9984e6d66b598d0bf0` |
| `icon/eggs` | [4298:24628](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24628) | `952151fcbae677a10acfec3215d47d2e561c7026` |
| `icon/wheat` | [4298:24629](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24629) | `74d15521faa6e91360416bc79ce8f160fdd0ff25` |
| `icon/nut` | [4298:24630](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24630) | `9c51ff547ca9b63a686340d0721f6896bcac8fca` |
| `icon/mustard` | [4298:24631](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24631) | `a5a0eff62487229bd6adfa2c1a73a5010c461de5` |
| `icon/shellfish` | [4298:24632](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24632) | `8d125f95f9340aeefc0cade7582b5d60c08a6fba` |
| `icon/peanuts` | [4298:24633](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24633) | `669fdad55d4d64a37220ee812444abe898040e3e` |
| `icon/soybeans` | [4305:95](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4305-95) | `812b75a88af47546f3a3c27b21c86305259e0f7b` |
| `icon/celery` | [4298:24634](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24634) | `5a9f197476ca1e8f4e3bb442d815d9f6ba13cf73` |
| `icon/allergies-other` | [4298:24635](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24635) | `740f8c34b6980009aaea4f293172d9137d3f4050` |
| `icon/wheelchair` | [4298:24636](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24636) | `dce54deef7c464dcd716b9b96c42769c3e294ab1` |
| `icon/braille` | [4298:24637](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24637) | `f1c4dab62b2779f6b4c4903c91e3c86888bdb5d0` |
| `icon/sign-language` | [4298:24638](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24638) | `883c8764bcc8ea3b0e5740c2abf8be32c68c18ac` |
| `icon/accessibility-other` | [4298:24639](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4298-24639) | `492750be14306d7ec3f5c2d40899410b2da27292` |
| `icon/coins` | [4564:852](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4564-852) | `5e1f461ea2675c37baad950a7c5714c4d0e0a00e` |
| `icon/restaurant` | [4575:83](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4575-83) | `38fd5ee1ff04c344af8595cef581017a1fd0944a` |
| `icon/child` | [4581:78](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4581-78) | `ffe7cf893c3ca19b8d9897868dbb8516000579ac` |
| `icon/hospital` | [4993:3637](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4993-3637) | `f2384dcde5df1f4c16cbdd94c97a7a6715f8dee3` |
| `icon/security` | [4993:3673](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4993-3673) | `dcb03166be4aa38eadf8ddc758e6a4ff4f1fdfc9` |
| `icon/camp` | [4993:6949](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=4993-6949) | `0f6946debd179a15cffcadce55e6834781b5425a` |
| `icon/distance` | [5031:4834](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5031-4834) | `6d2bf5247f74108c7be0beae7e8d23f6f590eeb3` |
| `icon/mountain` | [5031:4886](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5031-4886) | `3a688a796b1598166524705b4ae3124f74491f29` |
| `icon/escalator` | [5031:4921](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5031-4921) | `c854dcf959c7e39e05a94a7b387a3f7ba29c1675` |
| `icon/area` | [5031:4960](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5031-4960) | `cf4bb84c53d44011870d65ac407fb313eff75a02` |
| `icon/sink` | [5031:5003](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5031-5003) | `345d2a2a1cdb807bb69bfac9bc3e6cf51bb4ee16` |
| `icon/plane-takeoff` | [5074:1430](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5074-1430) | `a48d980493926ce7ff428a991ed2c1a967040a94` |
| `icon/plane-land` | [5074:1431](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5074-1431) | `be190d3023f2ab528355415456f8d19cb0952289` |
| `icon/round-trip` | [5084:1556](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5084-1556) | `58379ee3b9c14a9c72eb907ec4bffbca349447dd` |
| `icon/baggage` | [5086:742](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5086-742) | `180fd9e6f96130066634088c7994c887847e6725` |
| `icon/social-whatsapp` | [5169:659](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5169-659) | `c99a376799f24acab19eec03a2f1ea71e3f7dda6` |
| `icon/social-instagram` | [5169:660](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5169-660) | `abdd1ebda5c87a3cddb73497069f243533288af2` |
| `icon/social-facebook` | [5169:661](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5169-661) | `df04d6cccb331502e5736065b21fada86e0e56d6` |
| `icon/social-x` | [5169:662](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5169-662) | `7a062d233cd22a9e9692622db62adc1e5ebec411` |
| `icon/transit-city` | [5997:530](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=5997-530) | `5e42ddbf340102afe3882917e63c74c74ff2c9bd` |
| `icon/muslim-woman` | [6207:3175](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6207-3175) | `d7de1094774b2cba15030502e864f205ac360694` |
| `icon/clothes` | [6207:3176](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6207-3176) | `a10774dc44a4b10f4d33194f81dac0b6ec0b3cc5` |
| `icon/cart` | [6431:27734](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6431-27734) | `d1d0bcfdc9da412e2a37ae554382c7ecb871ef44` |
| `icon/coffee` | [34052:649](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=34052-649) | `ba157121a6d70108ab5e4611ccb1a07b546fddcb` |
| `icon/ticket` | [34052:666](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=34052-666) | `b7633b6c8a5a9583ca6eedaf80ce336cca1746ba` |

---

## 2. Icons library
File `STj7RkIfx1VZYgh5Uw0yyr` ([Icons](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons)).
Published, searchable by keyword through `search_design_system` (each set has keyword
descriptions, e.g. search, calendar, edit, delete).

- **Page ❖ ICONS [2019:10](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=2019-10):** **4,032 icon sets** in 61 category frames. Variant axes: `Style`
  Stroke · Twotone · Duotone · Solid · Bulk and `Type` Rounded · Sharp (the sets we sampled have 7
  variants). TODO: which `Style` / `Type` our product uses.
- Categories (sets per category): Award 32 · Arrows 153 · Add + Remove 27 · Alert 27 · Animation 35 ·
  Bookmark 41 · AI 43 · Business 249 · Buildings 66 · Logos 153 · Communications 156 · Check 35 ·
  Crypto 74 · Clothing 58 · Dashboard 21 · Download + Upload 20 · Date + Time 56 · Devices 126 ·
  Education 94 · Editing 261 · Filter + Sorting 27 · Foods 92 · Files Folders 131 · Energy 73 ·
  E-Commerce 127 · Shapes 15 · Git 10 · Furnitures 72 · Games 106 · Gym 45 · Home 8 · Islamic 45 ·
  Image + Camera 67 · Hands 166 · Hierarchy 60 · Kitchen 38 · Layout 43 · Link + Unlink 27 ·
  Login + Logout 16 · Legal 36 · Maps 97 · Community Icons 11 · Media 60 · Menu 26 · Mouse 78 ·
  Mathematics 148 · Presentation 15 · Programming 62 · Notes + Tasks 24 · Security 65 · Medical 77 ·
  Search 15 · Science + Technology 22 · Settings 40 · Space 27 · Emojis 57 · Weather 96 · Users 45 ·
  Wifi 62 · Logistics 69 · Missing 5.
- **Page ❖ MISC ICONS [7:33](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-33):** `Social icon` [7:484](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-484) (75 variants) · `Featured icon`
  [7:748](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-748) (144) · `Payment method icon` [7:1037](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-1037) (60) · `Feedback Icon` [7:4219](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-4219) (48) ·
  `Country Flags` [7:4269](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-4269) (762) · Integration icons frame [7:2573](https://www.figma.com/design/STj7RkIfx1VZYgh5Uw0yyr/Icons?node-id=7-2573) (225 components, 32×32,
  e.g. firefox, safari, chrome).

### Icons-library sets already used in our files
Keys verified in the library; these were recorded in the earlier version of this doc.

| Icon (set) | Key |
|---|---|
| user-group | `d60875a1bc062afb5b924c6760dcee29ae2836db` |
| package | `62b4b2e2ab71a093ee1bceac36f419bb1b4c54a3` |
| megaphone-01 | `faa10328002edf45295a37eaca820319c4f8c9cd` |
| time-04 | `c59ee091ec62069f3c2a1773e9d01c374cd44059` |
| check-list | `ab498ede343e678c6bc15e2fbd0bc4b6d767b928` |
| checkmark-circle-04 | `798cf3fc272df054ebf375c2f5986c7362e641cf` |
| pencil-edit-02 | `cf71ecd3a00997c9a1bb324ccf7ad5f17044dd4d` |
| calendar-07 | `09118ee14265e61eb7462bd07dab3da9ea1a5b90` (seen in the Draft file) |

- `icon/NUSUK/done` (key `e7c474c367d66e4dbe91866998ac76a6e7bc2d31`, listed in the old doc) was not
  found in Nusuk Masar or the Icons library. TODO: its source.

## 3. Rules
- Nusuk Masar icons first (section 1); the Icons library only for what Nusuk Masar lacks.
- No icons from other sources, no drawn icons, no detached icons.
- Country flags: the Nusuk Masar `Flags` set.
