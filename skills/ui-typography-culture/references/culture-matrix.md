# Cross-Cultural & Multi-Scenario Design Matrix

Never assume every user lives in San Francisco using a MacBook Pro on a quiet marketing landing page. Match visual grammar, density, color meaning, and interaction habits to the actual cultural and operational context.

---

## 1. Regional & Cultural Design Idioms

| Culture / Region | Density Expectation | Color & Symbolism Pitfalls | Layout & UX Habits |
| :--- | :--- | :--- | :--- |
| **Mainland China (`zh-CN`)** | **Medium-High to High.** Executive PPTs, B2B consoles, and super-apps favor dense, scannable modular clarity ("一屏看全、结论先行"). Excessive blank space reads as "empty / low effort". | **Finance: Red = Up (涨), Green = Down (跌)!** Vermilion/Crimson (`#C8102E`, `#D9381E`) denotes prestige, official authority, or festivity—not just danger. Avoid stark monochrome black-on-white portraits/borders that evoke mourning aesthetics. | Clear visual hierarchy via top summary banners, compact Bento grids, explicit action labels, WeChat/QR/mobile-first ergonomics, units in `万 / 亿`, dates `YYYY年MM月DD日`. |
| **Taiwan / Hong Kong (`zh-TW` / `zh-HK`)** | **Balanced to Refined Editorial** (consumer/design) or **Structured Dense** (finance/commerce). | Same East Asian finance convention (**Red = Up, Green = Down** in TW; HK often follows Green=Up or user-toggleable—verify!). | Traditional Chinese glyphs need slightly cleaner stroke spacing (`1.65–1.8` line-height); subtle vertical editorial typography (`writing-mode: vertical-rl`) works natively for cultural/design brands. |
| **Japan (`ja-JP`)** | **Polarized by Genre:** Portals/e-commerce/B2B are **very high density** with rich upfront detail & trust badges; craft/luxury/architecture embraces disciplined **`Ma` (間)** precision. | High sensitivity to politeness and trust signals (clear pricing, company info, FAQ, zero aggressive popups). Soft muted earth/indigo/vermilion palettes read authentic; loud neon feels cheap outside gaming/anime. | Micro-typographic alignment, crisp `1px` structural borders, complete upfront explanations (uncertainty hurts conversion), proportional kana (`"palt"`). |
| **Korea (`ko-KR`)** | **Crisp Modern-Dense.** High visual polish, sharp typography, clean mobile-first cards and sticky purchase/action bars. | **Finance: Red = Up, Blue = Down!** Clean bright surfaces with bold typographic hierarchy and ultra-snappy micro-feedback. | **Mandatory `word-break: keep-all`**; high expectation for smooth mobile responsiveness and clear step indicators. |
| **US / Western Europe (`en` / EU)** | **Low-to-Medium** on Persuade marketing; **Medium-High** on Pro SaaS/Developer tools. | **Finance: Green = Up, Red = Down.** High legal awareness for accessibility (WCAG AA / ADA / EAA), cookie/privacy transparency, zero dark patterns. | Progressive disclosure on landing pages, singular primary CTA above the fold, 60–75ch reading measure, +30% text-length tolerance for German/French/Spanish. |
| **Middle East / MENA (`ar` / RTL)** | **Balanced with High Prestige Polish** on luxury/fintech; strong geometric/calligraphic heritage. | Deep emerald, gold, sapphire, ivory, and obsidian communicate heritage & trust; avoid culturally insensitive imagery or left-to-right assumptions. | Full RTL layout mirror via CSS Logical Properties (`inline-start`/`inline-end`), `letter-spacing: 0` on Arabic script, never flip clocks/media controls. |

---

## 2. Scenario & Industry Adaptation

| Scenario | Recommended Mode | Visual Tone & Density | Typography & Color Strategy | Non-Negotiables |
| :--- | :--- | :--- | :--- | :--- |
| **中国大厂述职 / 高管汇报 / 商业计划 PPT** | `Present` | **高密少留白 (75%–85% 填充)**，金字塔原理“结论先行” | 强对比无衬线/得意黑标题 + 等宽大数字 KPI + 1 主品牌色 + 1 强调色 | 每页顶部 1 句结论型 Action Title，零空象限，图文表强锚点 |
| **企业级 B2B SaaS / 数据大屏 / 中后台** | `Operate` | 高密度高效操作，紧凑间距 (`8px–24px`)，信息可快速扫视 | 精密现代无衬线 + `tabular-nums`，`Restrained` 策略（中性灰底 + 语义状态色） | 表格对齐、筛选/排序、快捷键、完备 Empty/Loading/Error 状态 |
| **独立产品 / AI 工具 / 品牌官网** | `Persuade` | 鲜明世界观与视觉锚点，拒绝同质化卡片流 | 高辨识度 Display 字体 + 克制正文，`Committed` 或 `Drenched` 色彩策略 | 首屏 3 秒讲清独特机制，真实产品演示而非抽象光球 |
| **政务 / 医疗 / 工业 / 金融合规系统** | `Operate` / `Read` | 权威、稳重、零歧义、高对比度 | 清晰易读正文（≥15px），严格 WCAG AA/AAA 对比度 | 禁止花哨动效与纯图标无文字按钮，错误提示明确给修复路径 |
| **技术文档 / 深度专栏 / 知识库** | `Read` | 极致阅读舒适度，清晰目录与寻路 | 优雅衬线或人文无衬线 + 真代码等宽字体 | 65–75ch 行宽（中文 32–42 字/行），清晰代码高亮与锚点 |
| **创意作品集 / 文化策展 / 潮牌消费** | `Experience` / `Persuade` | 作品本体主导首屏，UI 退居幕后或高度风格化 | 大胆雕塑感 Display 字体，强烈尺度反差与 1 个标志性动效 | 绝不用安全保守模板，所有控件重建进同一套视觉语言 |
