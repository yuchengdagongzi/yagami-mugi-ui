---
name: ppt-dense-deck
description: >-
  High-density, low-whitespace ("少留白") strategic PPT and 16:9 HTML presentation deck design
  skill. Combines structured slide storytelling (YC, Duarte Sparkline, Chinese executive pyramid,
  QBR, technical defense) with tight canvas utilization (75%-85% structured content fill, <=15%-25%
  negative space), zero dead quadrants, expressive typography, Chart.js/SVG data visuals, and
  anti-AI-slop copy hygiene.
---

# Tight-Whitespace High-Density PPT & Slide Studio (`ppt-dense-deck`)

Most AI-generated slides fail in the exact same way: a tiny centered title, 3 generic bullet points floating in a 65% blank void, pastel gradients, and zero real information structure.

This skill enforces **Executive High-Density Craft ("少留白、高密而不乱")**: fill the 16:9 canvas with crisp, scannable, structured insight—the discipline of McKinsey/Bain strategy decks, top-tier Chinese tech executive briefings, and editorial infographics.

*(Only relax the tight-whitespace ceiling if the user explicitly asks for a sparse stage-keynote "one word per slide" style.)*

---

## 1. The Low-Whitespace Density Law (少留白铁律)

Measure every content slide against these exact spatial targets on a 16:9 canvas (`1920×1080` or `1280×720` viewport-scaled):

1. **Canvas Fill Target: 75% – 85% Active Content Area**:
   - **Negative space ceiling: ≤ 15% – 25%**, spent strictly on crisp structural gutters (`12px–20px`) and tight outer margins (`2.5%–3.5%` / `28px–40px` on 1080p) so modules breathe without wasting real estate.
   - **FORBIDDEN**: Giant `80px–120px` empty outer margins, huge vertical gaps below titles, or sparse slides that leave entire quadrants empty.
2. **Zero Dead Quadrants (零空象限原则)**:
   - Divide every content slide mentally into 4 quadrants (TL, TR, BL, BR). **Every quadrant must carry meaningful structure** (data chart, KPI strip, framework diagram, comparison table, timeline, annotated UI visual, or structured takeaway card).
   - If a slide has only 3 short bullets → **DO NOT render it as a lonely bullet slide.** Merge it with its data/evidence/visual counterpart, expand into a 2-column Evidence + Implication split, or convert into a structured matrix/process flow.
3. **Dense ≠ Wall of Text (高密不等于文字墙)**:
   - High density comes from **structured modular grids, visual anchors, tables, charts, and bold scannable labels**—never long 8-line prose paragraphs.
   - Keep bullets concise (≤ 18–25 Chinese chars or ≤ 12–15 English words per point), lead with concrete numbers or verbs, and let visual hierarchy guide the eye in 3 seconds.

---

## 2. Mandatory Slide Anatomy

Every content slide (except Cover and Section Divider) follows this disciplined vertical budget (100% height = 1080px / 100vh):

- **Top Action Header (~10%–13% height)**:
  - **Conclusive Action Title** (not a lazy topic label! ❌ "Q3 市场分析" → ✅ "华东区 Q3 复购率提升 18%，渠道下沉贡献 64% 增量").
  - Optional tight right-aligned meta pill (section name + slide number `04 / 12` — clean small tabular numerals, never decorative rainbow pills).
  - Compact 1-line subtitle/executive takeaway strip only when it adds new data/scope.
- **Core Structured Canvas (~78%–83% height)**:
  - Populated by one of the **12 Dense Layout Blueprints** in [references/dense-layouts.md](references/dense-layouts.md).
  - **Mandatory Visual Anchor**: Every content slide MUST include at least one non-prose visual structure (Chart.js chart, structured comparison table, SVG architecture/flow diagram, Bento KPI deck, 2×2 matrix, or milestone bar).
- **Bottom Footer Strip (~4%–6% height)**:
  - Compact data source note / methodology footnote (`数据来源：2026 Q3 内部 BI 统计，N=14,200`) + subtle deck title. Zero wasted empty band.

---

## 3. Expressive Slide Typography & Rhythm

Apply `ui-typography-culture` rules specifically tuned for 16:9 high-density decks:

- **3-Tier Typographic Contrast + Oversized KPI Voice**:
  1. **Action Title**: Expressive bold Display face (`28px–34px` @ 720p / `40px–48px` @ 1080p), tight leading (`1.15–1.22`).
  2. **Module Headers**: Crisp medium-bold (`15px–18px` @ 720p / `20px–24px` @ 1080p), clear visual separation from body.
  3. **Dense Body / Table / Chart Labels**: Compact, razor-sharp (`12px–14px` @ 720p / `16px–19px` @ 1080p), tight line-height (`1.35–1.45` CJK, `1.28–1.38` Latin). Never drop below readable legibility (`11px` @ 720p / `14px` @ 1080p).
  4. **Oversized Tabular KPIs**: Condensed/bold numeric face (`36px–56px` @ 720p / `52px–76px` @ 1080p) with `font-variant-numeric: tabular-nums` and crisp unit contrast (`+18.4%`, `¥2.4亿`).
- **Layout Alternation Rule**: **Never repeat the exact same slide layout two slides in a row.** Alternate grid topology (e.g., Cover → Executive Bento 6-Cell → 60/40 Chart+Insight Split → 3-Column Comparison Matrix → Horizontal Architecture Flow → KPI Strip + Dual Charts → 2×2 Matrix → Roadmap Timeline → Dense Action Closing).

---

## 4. Narrative Strategy & Cultural Deck Adaptation

Consult the bundled sibling `../slides/references/slide-strategies.md` and `../slides/references/copywriting-formulas.md` for narrative arcs (YC Seed 10-slide, Duarte Sparkline, Sales Pitch, QBR, Board Meeting, Technical Defense), then adapt to culture:

- **中文高管汇报 / 大厂述职 / 商业方案 (Chinese Executive)**:
  - **金字塔原理 · 结论先行**：第 2 页直接放全篇核心结论 Bento 总览（Executive Summary），再按 MECE 拆解现状→归因→方案→ROI→排期。
  - 色彩克制权威（如深墨蓝 + 朱红强调、深石板灰 + 琥珀金、或客户品牌主色）；金融类严格遵守 **红涨绿跌**；数据单位用 `万 / 亿 / 同比 / 环比`。
- **欧美 VC Pitch / 国际发布 (Western Pitch / Global)**:
  - 强叙事弧（Problem → Cost of Inaction → Solution → Proof/Traction → Moat → Ask），保持高密信息视觉锚点（绝不空洞），金融数据 **绿涨红跌**，单位 `K / M / B`。
- **学术答辩 / 技术架构评审 (Technical / Research)**:
  - 系统架构 SVG 图 + 消融实验对比表（最佳值加粗标注） + 延迟/吞吐曲线 + 明确工程权衡与局限。

---

## 5. Delivery Formats & Verification

### Format A: Interactive 16:9 HTML5 Deck (Default)
- Lock exact 16:9 aspect ratio with responsive viewport scaling (`aspect-ratio: 16 / 9`, zero clipped overflow, zero inner scrollbars).
- Include keyboard navigation (`ArrowLeft`, `ArrowRight`, `Space`, `Home`, `End`, `F` fullscreen, `G` overview grid toggle) + minimal corner slide indicator.
- Include real **Chart.js** (or crisp inline SVG charts/diagrams) with animation disabled in `@media print` and exact print-to-PDF CSS (`@page { size: 16in 9in; margin: 0; }`, `break-after: page`).

### Format B: Native `.pptx` Export (When Requested)
- If the user asks for an editable `.pptx` file, generate via Python `python-pptx` (or HTML-to-PPTX pipeline) enforcing the exact same 16:9 tight-margin geometry (`0.35"–0.45"` margins on `13.333" × 7.5"` widescreen canvas), real native tables/charts, and explicit font notes—then convert/render slides to PNGs to inspect visually.

### Mandatory Slide QA Check (Before Delivery)
1. Inspect every slide rendered at 16:9 (`1280×720` or `1920×1080`).
2. Verify **zero text overflow/clipping** and **zero dead empty quadrants** (75%–85% active fill).
3. Run `ui-final-polish` copy humanization on every slide headline and bullet (zero "赋能/闭环/全面升级/不仅...而且...").
4. Confirm consecutive slides vary in layout and typography creates crisp 3-tier contrast.
