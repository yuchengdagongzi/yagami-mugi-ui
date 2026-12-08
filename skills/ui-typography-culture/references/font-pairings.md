# Curated Expressive Font Pairings (Multi-Script & Anti-Monoculture)

Use these curated pairings to give every option in Phase 3 a **genuinely distinct typographic voice**. Never repeat the same pairing across options. Always put the Latin/Numeric face **before** the CJK face in CSS `font-family` stacks so numbers and mixed English render cleanly.

---

## A. Simplified Chinese (`zh-CN`) + Latin/Numeric Worlds

| World / Scenario | Display / Headline | Body / UI | Numeric / Data | Visual Character |
| :--- | :--- | :--- | :--- | :--- |
| **1. 中国大厂高管汇报 / 硬核科技 PPT** | `"Smiley Sans"`, `"Alibaba PuHuiTi 3.0"`, `"Noto Sans SC"` (Weight 700–900) | `"HarmonyOS Sans SC"`, `"MiSans"`, `"Noto Sans SC"` (400/500) | `"Barlow Condensed"` / `"DIN Alternate"` (`tabular-nums`) | 利落、现代、强数据冲击力，高密排布不糊字 |
| **2. 新中式人文 / 文化策展 / 高端品牌** | `"Noto Serif SC"` (700/900) 或 `"Huiwen-mincho"` (汇文明朝) | `"Noto Sans SC"` (400) 或 `"LXGW WenKai"` (霞鹜文楷，仅适中短文/引言) | `"Cormorant Garamond"` / `"Cinzel"` / `"STIX Two Text"` | 书卷气、克制雕琢、东方纸墨与现代网格张力 |
| **3. 金融 / B2B 精密仪表盘 / 企业中后台** | `"HarmonyOS Sans SC"` / `"OPPO Sans"` / `"MiSans"` (600/700) | `"MiSans"`, `"PingFang SC"`, `"Noto Sans SC"` (400) | `"IBM Plex Sans"` / `"JetBrains Mono"` (`tabular-nums`) | 极高清晰度、等宽数字严格对齐、长时间阅读不疲劳 |
| **4. 独立设计工作室 / 创意海报 / 先锋产品** | `"ZCOOL QingKe HuangYou"` / `"Ma Shan Zheng"` (点缀大字) / `"Syne"`-free `"Unbounded"` + `"Noto Sans SC"` Black | `"Noto Sans SC"` (400/500) | `"Oswald"` / `"Space"`-free `"Archivo Narrow"` | 强烈字重反差与视觉记忆点，拒绝平庸圆润风 |
| **5. 消费零售 / 生活方式 / 温暖社区** | `"LXGW WenKai"` (霞鹜文楷 Bold) 或 `"ZCOOL XiaoWei"` | `"Alibaba PuHuiTi 3.0"` / `"Noto Sans SC"` | `"Rubik"` / `"Nunito Sans"` | 亲和有温度、有人情味，远离冷冰冰 SaaS 感 |

**Reliable Web Font Loading for Chinese (fast & fallback-safe):**
- Google Fonts: `Noto+Sans+SC`, `Noto+Serif+SC`, `ZCOOL+XiaoWei`, `ZCOOL+QingKe+HuangYou`, `Ma+Shan+Zheng`
- Open-source / CN CDN (`fontsapi.zeoseven.com` or `cdn.jsdelivr.net` or self-hosted `.woff2` subset): `LXGW WenKai` (霞鹜文楷), `Smiley Sans` (得意黑), `HarmonyOS Sans SC`, `MiSans`, `Alibaba PuHuiTi 3.0`.
- Always provide graceful local CJK fallbacks (`"PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`) after the expressive primary webfont—never rely on the fallback as the primary hero voice.

---

## B. Traditional Chinese (`zh-TW` / `zh-HK`), Japanese (`ja-JP`) & Korean (`ko-KR`)

| Culture | Display | Body | Numeric / Accent | Key Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Traditional Chinese (繁體文青/設計)** | `"Noto Serif TC"` (700/900) / `"Chiron Sung HK"` | `"Noto Sans TC"` / `"Chiron Hei HK"` | `"Spectral"` / `"Archivo"` | 适合竖排标语点缀 (`writing-mode: vertical-rl`) 与干净留白边界 |
| **Japanese Editorial (日系杂志/器物)** | `"Shippori Mincho"` / `"Zen Old Mincho"` | `"Zen Kaku Gothic New"` / `"Noto Sans JP"` | `"EB Garamond"` / `"Barlow"` | 标题开 `font-feature-settings: "palt"`，细微字距微调 |
| **Japanese Modern UI / Tech** | `"Zen Kaku Gothic New"` (700/900) / `"M PLUS 1p"` | `"BIZ UDPGothic"` / `"Noto Sans JP"` | `"Roboto Flex"` / `"IBM Plex Mono"` | 极高辨识度，适配日本高信息密度门户或精密工具 |
| **Korean Modern Product (한국어)** | `"Pretendard"` (800) / `"Gowun Batang"` (Editorial) | `"Pretendard"` / `"SUIT"` / `"Noto Sans KR"` | `"Geist"` / `"Barlow Condensed"` | **必须加** `word-break: keep-all;` 防止韩文断词 |

---

## C. Western / Latin Expressive Worlds (Zero AI Cliché Defaults)

| Aesthetic World | Display / Headline | Body / UI | Numeric / Mono | Avoid Instead |
| :--- | :--- | :--- | :--- | :--- |
| **1. Swiss Technical / Industrial Precision** | `"Archivo Black"` / `"Bricolage Grotesque"` (700) | `"Schibsted Grotesk"` / `"Source Sans 3"` | `"Barlow Condensed"` / `"Fira Code"` | `Space Grotesk`, `Inter` |
| **2. Editorial Broadsheet / Long-Form Read** | `"STIX Two Text"` / `"Spectral"` / `"Vollkorn"` | `"Source Serif 4"` / `"Atkinson Hyperlegible"` | `"Barlow"` (`tabular-nums`) | `Playfair Display`, `Fraunces` |
| **3. Bold Neo-Grotesk / Modern Consumer** | `"Clash Display"` / `"Cabinet Grotesk"` / `"Unbounded"` | `"Satoshi"` / `"General Sans"` / `"Onest"` | `"JetBrains Mono"` (data only) | `Outfit`, `DM Sans`, `Plus Jakarta Sans` |
| **4. High-Impact Poster / Keynote / Sports** | `"Big Shoulders Display"` / `"Anton"` / `"Bebas Neue"` | `"Work Sans"` / `"Public Sans"` | `"Oswald"` (`tabular-nums`) | System `Impact` / `Arial Black` |
| **5. Quiet Utilitarian SaaS / Developer Tool** | `"Geist"` / `"Familjen Grotesk"` (600/700) | `"Geist"` / `"Instrument"`-free `"Public Sans"` | `"Geist Mono"` / `"Roboto Mono"` | Bare default Tailwind sans |
| **6. Luxury / Architectural / Fashion** | `"Bodoni Moda"` / `"Cinzel"` / `"Syne"`-free `"Marcellus"` | `"Karla"` / `"Manrope"` | `"Cormorant"` (numerals) | Generic cream + italic serif cliché |

---

## D. Arabic / MENA (`ar` / RTL)

| World | Display | Body | Numeric | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Modern Enterprise / Fintech** | `"IBM Plex Sans Arabic"` (700) / `"Cairo"` (800) | `"IBM Plex Sans Arabic"` / `"Tajawal"` | `"IBM Plex Sans"` (`tabular-nums`) | Use `<html dir="rtl">`, CSS logical properties, generous line-height `1.7` |
| **Editorial / Cultural / Luxury** | `"Amiri"` (700) / `"Reem Kufi"` | `"Noto Naskh Arabic"` / `"IBM Plex Sans Arabic"` | `"Cinzel"` / `"IBM Plex Sans"` | Avoid letter-spacing (`letter-spacing: 0`) on connected Arabic script! |

---

## Typographic Variation Checklist (Before Locking Contract)

- [ ] Are Display, Body, and Numeric voices deliberately contrasted (never one flat uniform font & weight)?
- [ ] For CJK + Latin mixed pages, is the Latin/Numeric face listed first in `font-family`?
- [ ] Are numbers in tables, KPI cards, and PPT charts forced to `font-variant-numeric: tabular-nums`?
- [ ] On Chinese/Japanese/Korean pages, is fake oblique `italic` avoided on CJK body text?
- [ ] On Arabic pages, is `letter-spacing` strictly `0` so connected glyphs never break apart?
