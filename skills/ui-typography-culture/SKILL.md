---
name: ui-typography-culture
description: >-
  Expressive typography variation, CJK/multilingual font pairing, and cross-cultural UI/PPT
  adaptation playbook. Use whenever choosing fonts, designing typographic hierarchy, breaking
  AI font monoculture, or adapting interfaces and slide decks across cultures (Chinese, Japanese,
  Korean, Western, MENA/RTL) and scenarios (enterprise, consumer, editorial, finance, keynote,
  dashboard).
---

# Expressive Typography & Cross-Cultural Adaptation (`ui-typography-culture`)

Typography and cultural grammar are what separate a genuine product made for real people from a generic AI template. Never ship the same font stack or Western SaaS layout assumptions across different cultures, audiences, and scenes.

## 1. Break AI Font Monoculture (拒绝字体单一化)

### Overused AI Defaults (Do NOT Reach for Automatically)
Unless explicitly pinned by an existing brand or `DESIGN.md`, avoid defaulting to these training-data clichés on `Persuade`, `Experience`, or `Present` surfaces:
- **Latin clichés**: Bare `Inter` as display, `Space Grotesk`, `DM Sans`, `Outfit`, `Plus Jakarta Sans`, `Syne`, `Fraunces` / `Playfair Display` on warm cream, `JetBrains Mono` / `Space Mono` used as decorative "tech costume" when there is no real code/data.
- **Chinese (CJK) clichés**: Plain system `Microsoft YaHei` / `PingFang SC` / `SimHei` for hero headlines or PPT cover titles with zero weight/family contrast.

### The 3-Voice Dynamic Typography Rule (字体的变化)
Every surface must create deliberate typographic contrast across **at least 2 axes** (family contrast, weight jump, width/condensed vs regular, optical size, tracking, or serif-vs-sans pairing):

1. **Display / Headline Voice (表达性格)**: Carries the cultural world and emotional punch. Tight tracking (`-0.02em` to `-0.04em` for Latin; `0` to `0.02em` for CJK), strong weight or sculptural serif/condensed contrast, `text-wrap: balance`.
2. **Body / UI Voice (保障易读)**: Built for sustained scanning and reading—clean x-height, clear diacritics/CJK stroke clarity, restrained weight (`400` / `500`).
3. **Numeric / Data / Meta Voice (强化精密感)**: Distinct tabular numeric treatment (`font-variant-numeric: tabular-nums`) using a condensed grotesque, geometric numeric, or real monospace—crucial for dashboards, pricing, tables, and PPT KPIs.

> Consult [references/font-pairings.md](references/font-pairings.md) for curated, real-world font pairings across **Simplified Chinese, Traditional Chinese, Japanese, Korean, Latin/Western, and Arabic/RTL** worlds.

---

## 2. Script-Specific Typesetting Mechanics

Apply exact technical typography rules for the target script—never reuse Latin CSS defaults for CJK or RTL:

| Script | Body Line-Height | Dense UI / PPT Line-Height | Critical CSS Mechanics |
| :--- | :--- | :--- | :--- |
| **Simplified / Traditional Chinese** | `1.65 – 1.80` | `1.35 – 1.50` | Put Latin/numeric font **first** in `font-family`, CJK font **second** so numbers & English look razor-sharp (`"Barlow Condensed", "HarmonyOS Sans SC", "Noto Sans SC", sans-serif`). Avoid `italic` on Chinese body text (fake slant blurs strokes); use weight, color, or Kai (`楷体`) contrast instead. |
| **Japanese (`ja-JP`)** | `1.70 – 1.85` | `1.40 – 1.55` | Enable proportional kana metrics (`font-feature-settings: "palt"`) on headings; use `line-break: strict` / `overflow-wrap: anywhere`; vertical accents (`writing-mode: vertical-rl`) work natively on editorial/cultural surfaces. |
| **Korean (`ko-KR`)** | `1.60 – 1.75` | `1.35 – 1.50` | **Mandatory:** `word-break: keep-all; overflow-wrap: break-word;` so Hangul words never break mid-syllable. |
| **Latin (`en` / EU)** | `1.45 – 1.55` | `1.25 – 1.40` | Body measure `60ch – 75ch` on Read surfaces; display max `6rem`; tracking floor `-0.04em`. Buffer +30% container width for German/French localization. |
| **Arabic / Hebrew (RTL)** | `1.65 – 1.80` | `1.45 – 1.55` | Set `<html dir="rtl">`; use **CSS Logical Properties** everywhere (`margin-inline`, `padding-inline`, `inset-inline-start`, `text-align: start`, `border-inline-start`). Mirror directional icons (arrows, chevrons, back), **never** mirror clocks, media play buttons, or checkmarks. |

---

## 3. Cross-Cultural & Multi-Scenario Adaptation

Before picking palette, density, or layout, consult [references/culture-matrix.md](references/culture-matrix.md) and align on 4 axes:

1. **Color Semantics**:
   - **Mainland China / Taiwan / Japan Finance**: **Red = Up / Gain (`涨`)**, **Green = Down / Loss (`跌`)**.
   - **Korea Finance**: **Red = Up**, **Blue = Down**.
   - **US / EU Finance**: **Green = Up / Gain**, **Red = Down / Loss**.
   - **Cultural Symbolism**: Vermilion/Crimson (`朱红/中国红`) carries authority, celebration, or flagship prestige in CN contexts (not just "error"); Pure white + stark black can read ceremonial/somber in East Asian contexts unless warmed with paper grain/ink tones; Deep gold + emerald/obsidian signals luxury in MENA & global prestige.
2. **Information Density by Culture & Scene**:
   - **East Asian Consumer / Super-App / Chinese Executive Reporting**: Users expect high information richness, scannable modular cards, clear categorical pills/badges, and immediate conclusions ("结论先行"). Over-sparse Western minimalism can feel empty or unfinished.
   - **Swiss / Nordic / Western SaaS Marketing**: Structured hierarchy, clean grid discipline, clear singular CTA funnel.
   - **Japanese Web / Editorial**: Meticulous micro-alignment, fine hairline rules (`1px`), thoughtful categorization, quiet precision (`Ma` spacing in luxury; rich structured density in portals/commerce).
   - **Government / Industrial / Enterprise Ops**: Unambiguous navigation, WCAG AA/AAA high contrast, zero trendy blur/gimmicks, explicit labels on every icon.
   - **Gen-Z / Gaming / Streetwear / Creative**: High typographic tension, kinetic contrast, unapologetic saturated color commitment (`Committed` / `Drenched`).
3. **Formatting & Units**:
   - Numbers: `万 / 亿` (CN) vs `K / M / B` (EN) vs `만 / 억` (KR).
   - Dates: `YYYY年MM月DD日` (CN/JP), `DD.MM.YYYY` (EU), `MM/DD/YYYY` (US), ISO `YYYY-MM-DD` (technical).
   - Currency position & spacing (`¥1,280`, `$1,280`, `1 280 €`).

---

## 4. Bundled `ui-ux-pro-max` Pairing Search

This plugin bundles `ui-ux-pro-max` directly under `skills/ui-ux-pro-max/`. Query its local typography database for additional verified Google Fonts pairings:
```bash
python "<plugin-root>/skills/ui-ux-pro-max/scripts/search.py" "<mood or industry>" --domain typography
python "<plugin-root>/skills/ui-ux-pro-max/scripts/search.py" "<type style>" --domain google-fonts
```
Always pair search results with the script and cultural rules above before locking the Self-Prompt Contract.
