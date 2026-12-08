# Master Self-Prompt Contract Template (自喂提示词编译模板)

After Phase 1 (Grilling) and before Phase 3/4 (Proposing / Building), compile this structured contract internally (or write it into `.studio/DESIGN_BRIEF.md` when working in a project). Feed this exact contract into your own generation step and any subagent (`ui-critic` / builder) so execution never drifts back to generic LLM defaults.

> **Security / Delivery Rule:** Never leak internal self-prompt blocks, meta-instructions, or negative-prompt lists into rendered HTML comments, DOM text, JSX props, or user-visible copy.

```markdown
=== MASTER UI SELF-PROMPT CONTRACT ===

[1. ROLE & STANCE]
You are building a <Surface Mode: Persuade | Operate | Read | Experience | Present> artifact for <Target User> in <Exact Real-World Scene & Ambient Light>.
Primary user job / outcome: <One concrete measurable action or understanding>.
Reject category autopilot: DO NOT ship <name the 1-2 cliché templates this category always ships>.

[2. CULTURE, LANGUAGE & SEMANTICS]
- Primary Culture & Script: <e.g., Mainland China (zh-CN) + Latin numerals | Japan (ja-JP) | US/EU (en) | MENA (ar-RTL) | Bilingual zh-CN/en>
- Cultural Visual Idiom: <e.g., Chinese Executive High-Density Brief / Neo-Chinese Editorial / Swiss Technical Grid / Japanese Micro-Precision / Nordic Utility>
- Color & Unit Semantics: <e.g., Finance Red=Up/Green=Down (CN) or Green=Up/Red=Down (US); Units: 万/亿 vs K/M; Date format; Logical CSS for RTL if applicable>

[3. VISUAL WORLD & COLOR COMMITMENT]
- Visual World Anchor: <Concrete physical/editorial/architectural/cultural reference—NOT vague adjectives like "modern & sleek">
- Color Strategy: <Restrained | Committed | Full-Palette | Drenched>
- Theme Polarity (forced by physical scene): <Light | Dark | Dual with explicit contrast floor >= 4.5:1>
- Concrete Palette Roles:
  - Canvas / Ground: <hex>
  - Surface / Elevated: <hex>
  - Primary Ink / Secondary Ink: <hex / hex>
  - Committed Accent(s): <hex + exact role>
  - Semantic Status: <success / warn / error>

[4. EXPRESSIVE TYPOGRAPHY CONTRACT (ANTI-MONOCULTURE)]
- Display / Headline Voice: <Exact Font Family + weight + tracking + why it fits this world>
- Body / UI Voice: <Exact Font Family + weight + size + line-height (CJK 1.65-1.8 body / 1.35-1.45 dense UI & PPT; Latin 1.45-1.55)>
- Numeric / Meta / Code Voice: <Exact Font Family + tabular-nums rule>
- Scale & Rhythm: <Max 4 distinct text sizes on standard UI; 3-tier contrast + oversized KPI numbers on PPT>
- Explicit Font Bans for this run: <e.g., NO bare Inter, NO Space Grotesk, NO Playfair+Cream, NO system SimHei/YaHei for display>

[5. LAYOUT TOPOLOGY & DENSITY BUDGET]
- Composition Structure: <Specific asymmetric/Bento/editorial/split/data-grid geometry>
- Whitespace Budget:
  - If UI: <Spacious | Balanced | Dense Operator> with explicit spacing scale
  - If PPT (`Present`): **STRICT LOW-WHITESPACE** — 75%–85% active structured fill, <= 15%–25% negative space, compact outer padding (2.5%–3.5%), tight gutters (12px–20px), ZERO dead quadrants, ZERO 3-bullet blank slides, alternate layout every slide.
- Signature Authored Moment: <Exactly ONE purposeful interaction, transition, or structural visual anchor>

[6. COPY VOICE & HUMANIZER DIRECTIVE]
- Tone: <e.g., Direct Chinese technical executive / Dry pragmatic engineer / Warm understated craftsperson>
- Copy Bans: NO "不是X而是Y", NO "赋能/闭环/重塑/一站式/至关重要", NO "Not just X, but Y / delve / elevate / seamless", NO decorative emoji icons, NO eyebrow pills repeating the heading, NO chatbot filler.
- Labels & CTAs: Action verbs only; concrete numbers & facts; never invent commercial claims.

[7. ENGINEERING & QUALITY FLOOR]
- Stack: <Detected or chosen stack>
- Web Platform Checks: Query `modern-web-guidance` for <list specific primitives: dialog/popover/table/grid/forms/a11y/etc.>
- React Rules (if applicable): Enforce `vercel-react-best-practices` (no waterfalls, no barrel imports, proper memo/derived state, ternary conditionals, content-visibility).
- Browser Chrome Theming: Style `::selection`, `:focus-visible`, custom scrollbars, `caret-color`, `tabular-nums`.
- Banned Visual Slop: NO purple-blue neon glow, NO unrequested glassmorphism, NO gradient text, NO nested cards, NO mismatched inner radius (`inner = outer - padding`), NO colored left-border bars without status meaning, NO gratuitous `01 / 02 / 03` section numbers.

[8. ACCEPTANCE CRITERIA]
1. Matches locked user option verbatim in visual world, typography, and density.
2. Verified on Desktop + Mobile (or every 16:9 slide for PPT) with zero overflow or contrast failure.
3. Passes `ui-final-polish` (Humanizer + De-Slop) and `ui-critic` with zero Blocking Findings.
=== END CONTRACT ===
```
