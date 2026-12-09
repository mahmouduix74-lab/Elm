# Design tokens — Nusuk Masar

Part of the design-system docs (index: `docs/design-system.md`). Read from the Figma library
**Nusuk Masar - Design system DGA** (`Vxmkyi3K26sQFnUeqMYhGe`) on 2026-12-09; library last published
2026-11-27.

> Never type a hex value or raw number in a design. Bind the variable or apply the style. Values
> here are for reference and for checking.
>
> Keys import from the library in scripts: variables with `importVariableByKeyAsync(key)`, styles
> with `importStyleByKeyAsync(key)`.

Token pages in the library: colors [3:198](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=3-198) · typography [0:1](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=0-1) · spacing [351:586](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-586) ·
corner_radius [351:587](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-587) · shadows [351:588](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=351-588).

## 1. Variables (overview)

| Collection | ID | Modes | Variables | Contents |
|---|---|---|---|---|
| `basics` | `VariableCollectionId:15:1036` | 1 ("Mode 1") | 80 | Primitives: 58 colours, 15 spacing, 7 radius |
| `tokens` | `VariableCollectionId:373:2406` | 1 ("Mode 1") | 30 | Semantic: 9 spacing, 8 radius, 13 colours (aliases of `basics`) |

- No light/dark or breakpoint modes in Nusuk Masar (the Platforms Code foundations have them, see §8).
- Scopes: colour primitives and colour tokens `text` / `surface` / `Button` are `ALL_SCOPES`;
  `border` tokens are `STROKE_COLOR`; spacing primitives are `TEXT_CONTENT, WIDTH_HEIGHT, GAP`;
  spacing tokens are `ALL_SCOPES`; radius primitives and tokens are `CORNER_RADIUS`.
- No grid styles exist in the library.

## 2. Colours

### 2.1 Primitives (`basics` → `Colors/…`)

**Green (primary)** — `Colors/Green/…`
| Variable | Hex | Key |
|---|---|---|
| SA 25 | `#f7fdf9` | `b0743e4f7447c77ee17c2d2824463992d4456372` |
| SA 50 | `#f3fcf6` | `2f5bf0c4915710f35693bde8eb2e11570bebea07` |
| SA 100 | `#dff6e7` | `468ad3f98a59637b4bc06f0ffb2140f367bd582d` |
| SA 200 | `#b8eacb` | `bac8f93e1ad05d4f90f96449817b9132c4588dbc` |
| SA 300 | `#88d8ad` | `87246afe92fca5f565e030f13771007c9c981e92` |
| SA 400 | `#54c08a` | `120fb4d76760e93077c67740a126d6220c4fd010` |
| SA 500 | `#25935f` | `71eb33682bad3d30da23c5a6f37e39741d146a03` |
| **SA 600 (Primary)** | `#1b8354` | `7f5d924b7257e6e3653446d48c903634c457f2c8` |
| SA 700 | `#166a45` | `1caeaf0467469759047def10e5c8dc118e3862f3` |
| SA 800 | `#14573a` | `505944e0f0f5e9830ae029abc84719a1c5ee15c8` |
| SA 900 | `#104631` | `dd44916a5d859359aeb40c4830b318398019f61a` |
| SA 950 | `#092a1e` | `364ae9859b32596382d87dec02146808365a9ea0` |

**Neutral** — `Colors/Neutral/…`
| Variable | Hex | Key |
|---|---|---|
| white | `#ffffff` | `d56dab170e80510bfcfa54c06735b3ef7b2945de` |
| surface | `#fafafa` | `91afe9e827212c6260aba09cdb1630d8f4c3a57a` |
| neutral10 | `#fafafa` | `0d67b766d75f89c0d75d1b65190669a37acb6f0c` |
| neutral20 | `#f0f0f1` | `880d39cd41916f8d417e782f5ba01d5fc2622965` |
| neutral30 | `#dadbdc` | `4956c96bcec40f47ee645e44fcaa9dc5dda83d59` |
| neutral40 | `#bfc2c4` | `4b85f1c35c4ed17fbd53b2006c073378862c5385` |
| neutral60 | `#7e8387` | `f50cd69c640e84c68880eefe95cb94e7d1706167` |
| neutral80 | `#484d51` | `9c288c0396c6375f892552f81e223c91341ee5f1` |
| neutral100 | `#23282d` | `0da4f2bd9cb03d12caa2f1060992ef214ff6e4c2` |
| neutral200 | `#15181b` | `e4d20c4bfa52061378d4841a03b7f56e69543704` |

**Mint (success)** — `Colors/Mint/…`
| Variable | Hex | Key |
|---|---|---|
| mint20 | `#ecf8f5` | `ef0d18c4991ff87d898bb98baf9f29fc6a0357b7` |
| mint30 | `#ceece5` | `cd9b20920659c322052e577520369e4a388cba1a` |
| mint40 | `#afe0d4` | `4e647222b1bc9f1e63ff3a13264feea3ec0f8829` |
| mint60 | `#8ed4c2` | `fdab771aaf7a93bcf2972233e798b5f43eab2f83` |
| mint80 | `#5dc1a8` | `af3a853e734b2c3e787874ff7ac5d4d90aa95ea6` |
| mint100 | `#3cb496` | `719e1c7a82307fc5c3621fdd9d474cb3982ccc85` |
| mint200 | `#2a7e69` | `3757e6ee6ec3173b3917d8c1224dd2a13a52b26c` |
| mint250 | `#256e5c` | `dfb783194b15e1760a313348f84d88f291c4734c` |

**Ruby (error)** — `Colors/Ruby/…`
| Variable | Hex | Key |
|---|---|---|
| ruby20 | `#fceded` | `5c59f4a8e2ed4800c7a3b74086321d999f3fa91b` |
| ruby30 | `#f8d9d9` | `5b2f8783f60c4f5e15b6310008e79adb5d247f88` |
| ruby40 | `#f1b7b7` | `6ceb10061839b99f3f241ae997a0974131a11652` |
| ruby60 | `#ec9999` | `553e0c244a11defd541d64e5198588bf25a07ef4` |
| ruby80 | `#e46d6d` | `5dcea565a722e20c8785b023c42716d2815d8016` |
| ruby100 | `#c41a1a` | `0eb1ec85e21c887fe784a196e169fa3ce4678ca6` |
| ruby200 | `#9b3737` | `4ea45519dcba7f96d6232bf077545cebd2c060e9` |
| ruby250 | `#873030` | `de850be2cc74fca175863e7d68168f2b695be9d9` |

**Straw (warning)** — `Colors/Straw/…`
| Variable | Hex | Key |
|---|---|---|
| straw20 | `#fef8f0` | `d880e358c74e11c38bedea182fc6e7516717c8e6` |
| straw30 | `#fcf2e2` | `8b43a18df50a91de061abb434e3e3d2cb909de15` |
| straw40 | `#f9e4c0` | `ed5b3ebf678d704afb5f0cab89cb1ccf4c78fa9c` |
| straw60 | `#f6d9a6` | `18a956465ecb46a0bd141fef35adfb71bc3b0f05` |
| straw80 | `#f3c880` | `a88e088e05d922aa21c42edcabed238d7824853c` |
| straw100 | `#f0bd66` | `0a94a700b1990f7c950ec552fe06e71fbe9580ac` |
| straw200 | `#a88447` | `f5fb6be410c063a85c3c40bf3b8c8d766b199913` |
| straw250 | `#92733e` | `e3e15220644c90ca36de46f993c8eae593fefe80` |

**Info** — `Colors/Info/…`
| Variable | Hex | Key |
|---|---|---|
| Info25 | `#f5faff` | `3cef333a60394122896c44c783a8d567b56ab0a2` |
| Info50 | `#eff8ff` | `12d8e79778d9bc967346accd61b62da01a92a33d` |
| Info100 | `#d1e9ff` | `175bc6fe3f89dce0d97a454e99c0c43194e774d8` |
| Info200 | `#b2ddff` | `b89007af4c10b056ebcf31ad647181478282d865` |
| Info300 | `#84caff` | `507d00b7de2c0b569884603ff4b479db45f62bf5` |
| Info400 | `#53b1fd` | `9c1aa68c39c3092b756df6a371f5d430a4363480` |
| Info500 | `#2e90fa` | `d2d2dd955cbc9a682fb44a04a933f975862a5395` |
| Info600 | `#1570ef` | `bc4ee0054e7c1b74699c690bc4148b1b41d49ce7` |
| Info700 | `#175cd3` | `a1f5d0a0615f6aa02d6ac2bd5ad8b2c3d515eab8` |
| Info800 | `#1849a9` | `1f14cc3755a647e4e81a6191f582f9555ef34d5e` |
| Info900 | `#194185` | `09aa47a072760609645c83d7c1150992e604f085` |
| Info950 | `#102a56` | `1c53fe3bbaa038c9d257daf26e61a3f38acf497f` |

### 2.2 Semantic colour tokens (`tokens` → `colors/…`) — use these first

| Token | Alias of | Value | Scope | Key |
|---|---|---|---|---|
| `colors/text/text_Primary` | neutral200 | `#15181b` | all | `957b0d5b81ebf31f170ac991b365adf8f74c3394` |
| `colors/text/text_Invert` | white | `#ffffff` | all | `3f92cebc0bd85ab4f162f03c19330b97b31a1c6e` |
| `colors/surface/surface_Primary` | surface | `#fafafa` | all | `1544a9861bdb7220cb10a6afe48d98f15ee09202` |
| `colors/Button/Default` | SA 600 | `#1b8354` | all | `e69acf96ad97ff95807aa5d976013d96e7ff9645` |
| `colors/Button/Hover` | SA 700 | `#166a45` | all | `b5b69e2af7b62e66e6b778c18c8c59b9929512ac` |
| `colors/Button/Focus` | SA 600 | `#1b8354` | all | `9bc4574d64ccc8e849d285f5c5e96704437aa20c` |
| `colors/Button/Press` | SA 900 | `#104631` | all | `2ce52e4e5854592e70ef242ad2d2fea2df8ab245` |
| `colors/border/border_Default` | neutral40 | `#bfc2c4` | stroke | `80437f0f265fe02ec226f5827f948720c98f93e3` |
| `colors/border/border_Hover` | SA 400 | `#54c08a` | stroke | `4cfdb5bdb776b1cc5b58315024c03eaf46e4e802` |
| `colors/border/border_Focus` | SA 700 | `#166a45` | stroke | `c462e0c4ca5eb5fe342177fe6565472aed8548ff` |
| `colors/border/border_Press` | SA 600 | `#1b8354` | stroke | `d723d6cfcdaa9365e36c9bd370410cd7f82c027d` |
| `colors/border/border_Disabled` | neutral20 | `#f0f0f1` | stroke | `8a9a1b810824c49dc051ccdab95eb65859395552` |
| `colors/border/border_Error` | ruby100 | `#c41a1a` | stroke | `ffd55bc3fe9040a89e57b1591d6838c0ec45e690` |

The library's colour-token table (frame [373:2438](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=373-2438)) documents only `text_Primary` and
`text_Invert`, with description "-". TODO: descriptions for the other semantic tokens.

### 2.3 Gradients (paint styles)

The style names are spelled "Gradiant" in the library.

| Style | Stops (0% → 100%) | Angle | Key |
|---|---|---|---|
| `Gradiant/Green/600 -> 500` | `#1b8354` → `#25935f` | 90° | `b575f60cc500695688c60435a8ac8e199d6e40de` |
| `Gradiant/Green/700 -> 600` | `#166a45` → `#1b8354` | 45° | `a1af17b9f4f9724c6e1509fc770501448d43931a` |
| `Gradiant/Green/950 -> 600` | `#14573a` → `#1b8354` (start is SA 800, not SA 950) | 45° | `fa5e8060eb6730a84c2c99b17a964c3a05c73a99` |
| `Gradiant/Green/800 -> 600` | `#14573a` → `#1b8354` | 90° | `cd2b4028ff52999b4cc87283c8136f51a09c7580` |
| `Gradiant/Green/800 -> 700` | `#14573a` → `#166a45` | 26.5° | `68047394c3180b188f621b06b0acfc26bd5e3a27` |
| `Gradiant/Green/900 -> 600` | `#104631` → `#1b8354` | 45° | `a17d72f54d85ce26e6dcb7bdbc4d885a559d3106` |

Angles: the colours page labels gradients 90º / 45º / 26.5º, and the Platforms Code foundations
mirror set names them the same way (`600 -> 500 (90deg)`, `700 -> 600 (45deg)`, `800 -> 600 (45deg)`,
`800 -> 600 (90deg)`, `800 -> 700 (26.5deg)`, `900 -> 600 (45deg)`). The gradient transforms in
Nusuk Masar match: horizontal for 600→500, diagonal for 700→600, 950→600 and 900→600.

### 2.4 Colour usage

- **Library text** (colours page [1340:7480](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=1340-7480)): "Primary colors are the foundational colors that
  represent the core identity of a brand or product … used for key elements such as branding
  elements, primary buttons, and important interface components." Secondary colours "complement the
  primary colors … secondary buttons, backgrounds, borders, and accents". Accents (Mint, Ruby, Straw,
  Info) "are used sparingly to draw attention to specific elements or actions".
- **Our rules:**
  - Green SA 600: primary button, selected items, links.
  - Mint: success and "فعال" (active).
  - Ruby: errors and delete.
  - Straw: warnings, "غير فعال" (inactive) or pending.
  - Info: information.
- Infobox and snackbar colour variants, per the library: blue for general messages, yellow for
  warnings, red for danger, green for success.

## 3. Typography

- **Font:** IBM Plex Sans Arabic. Text styles use family `IBM Plex Sans Arabic` with style
  **`Medium`** (45 styles: Hero, Headline, Bold, Underline) or **`Regular`** (20 styles: Body).
  Load it in scripts as `{family:"IBM Plex Sans Arabic", style:"Medium"|"Regular"}`.
- **Never use** 29LT Zarid Sans or Gotham. One library style still uses Zarid (see §3.3, and the
  known inconsistencies in the index).
- 66 text styles, named `IBM Plex Sans Arabic/<Desktop|RWD/Tablet|RWD/Mobile>/<group>/<size>`.
  Sizes below are font size / line height (px, or % where given).

### 3.1 Desktop (`IBM Plex Sans Arabic/Desktop/…`)
| Style | Weight | Size / LH | Key |
|---|---|---|---|
| Hero/XL | Medium | 44 / 120% | `d9d2bc73e9e72d76a86eb485d2010b634106806f` |
| Hero/L | Medium | 38 / 120% | `652c4008804ecaaa359da24b1ea81127e15fd2b1` |
| Headline/XL | Medium | 32 / 56 | `c6f32e2074d6183da7658d0dcc160ff3e64a71ba` |
| Headline/L | Medium | 24 / 40 | `4459f615fa6d6f448fc60de6aef7b58e4b6992bb` |
| Headline/M | Medium | 22 / 36 | `89b16204880d9266852b271a146b74e601b6e469` |
| Headline/S | Medium | 20 / 28 | `0ca5b8a376736913efd49504443008c51fe0360b` |
| Headline/XS | Medium | 16 / 24 | `cb7cb4a278640e61dcf5896cd1780743c61d7d0b` |
| Body/XL | Regular | 20 / 30 | `e93c2f27e3205efdec8a9e9ec2fd62477cf9524e` |
| Body/L | Regular | 18 / 27 | `cfa902de5f2d8d5b01e3c612871c95804441d81c` |
| Body/M | Regular | 16 / 24 | `ed97eab38bcfed53d5d22a0db3d77075d5a3e643` |
| Body/S | Regular | 15 / 22 | `0be595dae6928d8f31551fd2d3bc59c0a1340e7c` |
| Body/XS+ | Regular | 13 / 20 | `d2fea3bb88319a28a6c3274b574592346c40c53d` |
| Body/XS | Regular | 12 / 20 | `3dc3e7106d2fc80da1daa0dfeb45da2e463f4184` |
| Body/XXS | Regular | 11 / 20 | `392c23dcfcea4826df6d96513fa6843c8288f6df` |
| Body/Bold/L | Medium | 18 / 24 | `94709264ff376849eb8b3b1ad232f28633cc6043` |
| Body/Bold/M | Medium | 16 / 24 | `15b506102ee95de9f668b81ee7412ceaa5724b1e` |
| Body/Bold/S | Medium | 15 / 22 | `fe4d8a207a554324955cd60a943832b4abad07f1` |
| Body/Bold/XS+ | Medium | 13 / 20 | `86f899bf02101fbda6c748577a3ee2a0bd137fde` |
| Body/Bold/XS | Medium | 12 / 20 | `3a21407ab6735ef0d38925803dd05c5618386f43` |
| Body/Bold/XXS | Medium | 11 / 16 | `08de69bfa9092651b58db52a177d292e2d72b05a` |
| Body/Underline/L | Medium | 18 / 28 | `f09bb558a68cd18c8f90836724be0873815aeee5` |
| Body/Underline/M | Medium | 16 / 24 | `a2b6bbff637a84eeccaa07b72aa5773d3a414007` |
| Body/Underline/XS+ | Medium | 13 / 20 | `6100b2be60245b29dd266e25775fdb84ca704b66` |

### 3.2 Tablet (`IBM Plex Sans Arabic/RWD/Tablet/…`)
| Style | Weight | Size / LH | Key |
|---|---|---|---|
| Hero/XL | Medium | 38 / 120% | `1206b6cdc69bbe4fdde49e50fcd1c7a37e3c097f` |
| Hero/L | Medium | 32 / 120% | `3c21d4b5183c2e009edc4facb3c5164fd545c6a2` |
| Headline/XL | Medium | 28 / 48 | `400a77ca76ef138de19661e29ad86bd6973fa4fd` |
| Headline/L | Medium | 24 / 38 | `e0b09f7f3d39e8c799211a6e8eb5ba724c20af17` |
| Headline/M | Medium | 20 / 34 | `13b3b33bda26b5262a20ec164619c063949ad855` |
| Headline/S | Medium | 17 / 28 | `250838eca4ac223d07c681367ffad217fba65723` |
| Headline/XS | Medium | 16 / 24 | `88c113aec02aa7cb5d6a0bf26dc001bbc9b3502b` |
| Body/XL | Regular | 20 / 30 | `d863da62f925188063a907aa10deead394a3ec8a` |
| Body/L | Regular | 18 / 27 | `e1d59479e9fabe05d17fcd8880020f53f71e4438` |
| Body/M | Regular | 16 / 24 | `da3aefcec904b8e0b69adc265db75a01b54fbf16` |
| Body/S | Regular | 15 / 22 | `8d0ea97a576c56d97d10ff66d8c3e4bddf46bdc0` |
| Body/XS+ | Regular | 14 / 20 | `0f6697d89b52a64e81bfd1e54956c6e6adfda2c8` |
| Body/XS | Regular | 12 / 20 | `0330869208a27e74747fb56ff02d1680389d71f4` |
| Body/XXS | Regular | 11 / 20 | `5b4c637a2eb6008d2d35852274913853e5eb1a66` |
| Body/Bold/L | Medium | 18 / 24 | `b35cd36464d8cefbbcd4faab0eb3e67f3fa1ca67` |
| Body/Bold/M | Medium | 16 / 24 | `599d0252415eeecbdd5f9c50da11474c702cb772` |
| Body/Bold/S | Medium | 14 / 22 | `8e20fee9556c61045f43105947710480749f6d60` |
| Body/Bold/XS+ | Medium | 13 / 20 | `4b60032bb9ada806b45cf5103af4c7d11e6f3c2b` |
| Body/Bold/XS | Medium | 11 / 20 | `5b785986d094c7a0913c06c066dc78c8ca8986f0` |
| Body/Bold/XXS | Medium | 10 / 16 | `61e2d35ededec0b4277fbaa82871ac60a316099f` |
| Body/Underline/L | Medium | 17 / 28 | `f67cc6a231ffb7753f6f5cb0e734f69cd2fe022e` |
| Body/Underline/M | Medium | 16 / 24 | `6da7df379a5d97a57afaefe63b374209ebaaf2bd` |

### 3.3 Mobile (`IBM Plex Sans Arabic/RWD/Mobile/…`)
| Style | Weight | Size / LH | Key |
|---|---|---|---|
| Hero/XL | Medium | 36 / 120% | `63cbff3a033e6fb30aa362759da0cb6c355219da` |
| Hero/L | Medium | 30 / 120% | `04f2c09e60f3cddb778974e12cc8f42979b9a1d6` |
| Headline/XL | Medium | 25 / 48 | `82464a3b8eb10e10ccbb9ad42b19503af26ab8ea` |
| Headline/L | Medium | 22 / 36 | `02b4b183f0492cdc9188fe69f559d6f942ef50e9` |
| Headline/M | Medium | 19 / 32 | `141b6e4a98413ba80241db8cfc71c4a7b261dd23` |
| Headline/S | Medium | 16 / 28 | `0dfdbc7890a19f37d991597762d2347899270307` |
| Headline/XS | Medium | 14 / 24 | `5d3f33904699bc73d43f58054d5ac4fac2f5c1bb` |
| Body/XL | Regular | 18 / 26 | `c2af8ece9cb62f4d2f0f138c232d40c648a82e5b` |
| Body/L | Regular | 16 / 26 | `76b08441268cc89996d9124d2c059be9f3930870` |
| Body/M | Regular | 15 / 22 | `f3786b665b6043dd0546d837bca3dd19c7d14c98` |
| Body/S | Regular | 13 / 20 | `9bad528407e477bc71def91448fb0ef4c33a58a0` |
| Body/XS+ | Regular | 12 / 20 | `8e0caec6e870c79d0c39582831a49d8351fdcec2` |
| Body/XS | Regular | 11 / 20 | `6ce4b0af95fa9fde942cbda1567b0e89d5f3c4a6` |
| Body/Bold/L | **29LT Zarid Sans** Medium — do not use | 20 / 26 | `5e22be7d337ab778a259ad60dbba7faf7a02ce64` |
| Body/Bold/M | Medium | 14 / 22 | `e7306f9897da2e31f6181585d0a04c911c193d49` |
| Body/Bold/S | Medium | 12 / 22 | `374c3599faddcec876f9fb50ba380c486886ef1e` |
| Body/Bold/XS+ | Medium | 11 / 20 | `f21a0149a43f27fd59e6ee47a67aaa5b70bbeaa8` |
| Body/Bold/XS | Medium | 10 / 20 | `45c4a3f288dd8f2851d2e780eab5b994509c4309` |
| Body/Underline/L | Medium | 16 / 26 | `9f1166e5b4187c668287762ba900618bb249b451` |
| Body/Underline/M | Medium | 14 / 22 | `406da1d6334285565b804bdb073d5811a5548330` |
| Body/Underline/S | Medium | 12 / 22 | `550cd7aaa8eaeb98ff1e35e4dc208195d06a7042` |

### 3.4 Typography usage
- Headings use the Medium styles (Hero, Headline), body text uses the Regular styles (Body), and
  emphasis uses Body/Bold (Medium). Every text node is bound to a library text style or comes from
  its component.
- Library note on the typography page: "In mobile typography the smallest usable size is 13px.
  Please use Body/XS style here." (The Mobile Body/XS style itself is 11px; see the known
  inconsistencies in the index.)
- The spec tables drawn on the typography page (frames [138:2022](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=138-2022), [6418:11469](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6418-11469),
  [6418:13001](https://www.figma.com/design/Vxmkyi3K26sQFnUeqMYhGe/Nusuk-Masar---Design-system-DGA?node-id=6418-13001)) list sizes that differ from the actual text styles (e.g. Hero/XL "56px",
  Headline/M "28px"). **The text styles above are the source of truth.**

## 4. Spacing

Library text: "Our spacing system is built around a base unit of 8 pixels … Each spacing value is a
multiple of the base unit and ranges from 0px to 80px." (The scale also has 4, 12, 20, 28, 36 and 44.)

**Primitives** (`basics` → `Spacing/…`)
| Variable | Value | Key |
|---|---|---|
| Spacing/half | 4 | `bd0940032a226fcf233deb3f68cb356fcba3ed92` |
| Spacing/1 | 8 | `b27b01854668e7632bc6f45671003f9553b32466` |
| Spacing/2 | 12 | `872e46a05cf313f9443eda114e67e62c482cd92f` |
| Spacing/3 | 16 | `6845f899ba4593953fc4f012548e2cc5543fec69` |
| Spacing/4 | 20 | `e2c1f7bd585bab8d38fc66ab2cf562303625a0d6` |
| Spacing/5 | 24 | `2c660ae47347b488d9d92ad24a026d79b955857e` |
| Spacing/6 | 28 | `c6b9d7dd3aeff82c44289f7c545e8e957bc58b94` |
| Spacing/7 | 32 | `de51dcc14ddb716e2638e2f5c4ae3ae8737666b2` |
| Spacing/8 | 36 | `fbd10c0e3e59055159580d5da813400ef473939a` |
| Spacing/9 | 40 | `348d24cc73ac46b25d6fa9cb01bce291b497a463` |
| Spacing/10 | 44 | `0ed2b1386ffd91ca0978791770d4c86cf7693e4a` |
| Spacing/11 | 48 | `23c29f44d5be10ed11953881bfef4cd8d45a2905` |
| Spacing/12 | 56 | `8904125163a0e13952003fb5b3b8f1e2395e14bd` |
| Spacing/13 | 64 | `c27a502918f8530035e69486e3dc8d4562c1d354` |
| Spacing/14 | 80 | `66b0638d7b4435f9606ed6034d0e4aee46c7be0d` |

**Tokens** (`tokens` → `spacing/…`) — prefer these
| Token | Alias | Value | Key |
|---|---|---|---|
| spacing_None | — | 0 | `2c90458f9d6c5d2430ee7afcd5910ee88150feac` |
| spacing_Half | Spacing/half | 4 | `93205a9c868b8b18db13ada2a6099be9e09dd126` |
| spacing_XS | Spacing/1 | 8 | `a1a2e3e7fb0f92320fc5626c56d63bf1b48091c4` |
| spacing_S | Spacing/2 | 12 | `3d66ed06639b4ff55045bbda3d4b43f1caf789ca` |
| spacing_M | Spacing/3 | 16 | `5fbaa48a3c218fbd79be2bb568e082c870e97413` |
| spacing_L | Spacing/4 | 20 | `bf046758a621b6fc8833fd3d5f2b881ec5768245` |
| spacing_XL | Spacing/5 | 24 | `78dbf9020be5503ca0b2ddf9571bb73e8a7a35fd` |
| spacing_2XL | Spacing/7 | 32 | `ca3742a380cd6dcd77913781cb21d0f9a8a8039c` |
| spacing_3XL | Spacing/9 | 40 | `5918f441ff78daff46f48a032e6a7a28cb4a64fb` |

## 5. Corner radius

Library text: "Radius (or radii) are the rounded corners in components, and other pieces of content.
They give the Nusuk experience a bolder and more expressive appearance."

| Token (`tokens` → `radius/…`) | Primitive (`basics` → `Radius/…`) | Value | Token key | Primitive key |
|---|---|---|---|---|
| radius_None | — | 0 | `a8b915a606183c40a7477f2f9a8aacf3f517b351` | — |
| radius_XS | Radius/XS | 4 | `4e1b5b208b8378dd6e6b5f29c54d70969efc3023` | `7f586a6ea5a7970cd025e0a04ad4e8343dcd13cb` |
| radius_S | Radius/S | 8 | `bc77895a9237d748cc19cd230ebe27629c0b25a3` | `96fea7548560e80e2d240112eaf25a4c26865c38` |
| **radius_M** (most used) | Radius/M | 12 | `6bfd91eb1c0141c4009d9d05b9586a0b2000ca42` | `229770a8ea7b91e241fcf810bf238677b1405a56` |
| radius_L | Radius/L | 16 | `f7a9fe452fe58c55dd64e4181a774d5d42cd8a7f` | `2f8519328657b342e95bf47a3c6c2cec0dedae67` |
| radius_XL | Radius/XL | 24 | `0709d4531ed53d779b48a8c54163f184d88dd7b8` | `7dc5116d0cb0e6abecb72d19768e2fb0f790016c` |
| radius_2XL | Radius/2XL | 32 | `398201dceb7087e06b60003920a4687a88af5272` | `1231fbb20945974ba37f56a4c666038addd9c10b` |
| radius_Max (pills) | Radius/MAX | 200 | `b38d7d77666851cb2339e875fd82a45c98de3925` | `4c8ecb1cb38d82a3f0b6a253e14fe3701c3b3f11` |

## 6. Shadows (effect styles)

Library text: "Shadow is a secondary element of NUSUK Design System, used in only a few components …
it should be used sparingly to avoid any conflict in the experience."

All are single drop shadows (x, y, blur; spread 0).

| Style | Offset / blur | Colour | Key |
|---|---|---|---|
| `shadow_top` | 0 8 / 24 | `#23282d` 4% | `afd09291db2cc309ca9ab80e831cded7b906c0f8` |
| `shadow_bottom` | 0 −8 / 24 | `#23282d` 4% | `e024eafe04021642d7eace8cc1c2696bbb113bf9` |
| `shadow_tile_default` | 0 4 / 24 | `#23282d` 4% | `06758f970a69fababc0438e145f403a2f85e700c` |
| `shadow_tile_selected` | 0 4 / 24 | `#b49164` 8% | `f86aa8b51d71c0d4b7b7533190f4b825f1a77d96` |
| `shadow_info` | 0 2 / 12 | `#66adf0` 16% | `8c5cd8b4bda31c4111ac173e3062052eb280c2e6` |
| `shadow_success` | 0 2 / 12 | `#3cb496` (mint100) 16% | `2bb28cbb0c6b499217f8681b57d9e81661182ddd` |
| `shadow_wraning` (sic) | 0 2 / 12 | `#f0bd66` (straw100) 16% | `4c4b06f79091d204260f88c465f82bbde4268696` |
| `shadow_error` | 0 2 / 12 | `#c41a1a` (ruby100) 16% | `3b77ec45879317ccdfc202dc9c3481f4dd68df2a` |

TODO: which components use each shadow (the library page does not say).

## 7. Grids and breakpoints

- No grid styles in Nusuk Masar. Our screens are Desktop 1440 (see the usage rules in the index).
- Component sizes per platform come from each component's `platform` variant (desktop / tablet /
  mobile). TODO: breakpoint widths for tablet and mobile (not defined in Nusuk Masar).

## 8. Platforms Code foundations (fallback reference)

File **Foundations - Platforms Code (Community)** (`earejT4suUk9B2rNtaLUcw`). Pages: Colors [2:3](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-?node-id=2-3) ·
Typography [2:4](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-?node-id=2-4) · Effect styles [2:5](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-?node-id=2-5) · Spacing, radius & grids [2:6](https://www.figma.com/design/earejT4suUk9B2rNtaLUcw/Foundations---Platforms-Code--Community-?node-id=2-6). Use only for a
component taken from Platforms Code; Nusuk Masar tokens come first.

| Collection | Modes | Variables | Groups (count) |
|---|---|---|---|
| Primitives | Values | 177 | Colors/Base 2, Primary-SA-Flag 12, Secondary-Gold 12, Tertiary-Lavendar 12, Neutral 12, Green 12, Blue 12, Yellow 12, Red 12, Alpha 40 · Spacing 32 · Radius 7 |
| Themes | Light, Dark | 364 | Background 41, Text 18, Global 9, Border 25, Button 45, Link 48, Icon 27, Tag 33, Form 34, Controls 18, Table 13, Stepper 15, Tooltip 6, Alpha 32 |
| Spacing | Desktop, Tablet, Mobile | 104 | Global 17, Form 21, Button 10, Tab 9, Notification 8, Control 6, Accordion 6, Card 6, Pagination 4, Table 3, Model 3, Link 3, Tooltip 2, Section 2, Progress Indicator 2, Text 1, Icon 1 |
| Radius | Desktop, Tablet, Mobile | 8 | Radius 7, Components 1 |
| Widths | Mode 1 | 12 | Width 11, Max Width 1 |
| Containers | Value | 3 | container-max-width-desktop, container-padding-desktop, container-padding-mobile |

- Text styles (69): `Display 2xl/xl/lg/md/sm/xs` (72/60/48/36/30/24) and `Text xl/lg/md/sm/xs/2xs`
  (20/18/16/14/12/10), each in Regular / Medium / Semibold / Bold, with italic and underlined variants.
- Paint styles (12): `Gradient/Gray/…` and `Gradient/Brand/…`, the same six directions as the Nusuk
  Masar gradients.
- Effect styles (11): `Shadows/shadow-xs, sm, md, lg, xl, 2xl, 3xl` and
  `Backdrop blurs/backdrop-blur-sm, md, lg, xl`.
- TODO: Platforms Code variable values (not copied; read from the file when a Platforms Code
  component is used).
