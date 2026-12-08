---
name: ui-grill-and-prompt
description: >-
  Relentless frontier-based design interview (inspired by Matt Pocock's grill-me + local grill)
  and Self-Prompt Contract compiler for UI, web, app, and PPT design. Repeatedly questions the
  user branch-by-branch until every consequential unknown is resolved, stops automatically at
  ungrillable visual-taste questions to present concrete selectable options, and compiles an
  internal Master Self-Prompt Contract before any build.
---

# Relentless UI Grill & Self-Prompt Engine (`ui-grill-and-prompt`)

The #1 cause of mediocre, AI-looking UI is **building on unstated assumptions**. When a prompt is vague ("做个好看的 AI 产品官网" / "做个汇报 PPT"), an unguided model fills every blank with statistical averages: generic cards, `Inter`, purple gradients, bloated whitespace, and hollow copy.

This skill fuses **Matt Pocock's `grill-me`** (frontier-based decision tree traversal, *grillable vs ungrillable* discipline, anti-passivity) with **structured multi-round questioning** and **Self-Prompt Compilation** ("自己喂给自己提示词").

---

## Core Rules of Grilling

1. **Inspect First, Never Ask What You Can Verify**:
   - Check repo files (`package.json`, `DESIGN.md`, `PRODUCT.md`, screenshots, existing copy) before asking.
   - Never ask questions the codebase already answers.
2. **Walk the Frontier in Rounds (逐层推进决策树)**:
   - Each round asks **only the current frontier**—questions whose prerequisites are already settled (typically **2–4 sharp, high-leverage questions per round**; use 1 question at a time if the user prefers).
   - Questions that depend on answers you haven't heard yet MUST wait for the next round.
   - Do not dump 20 low-value questions at once.
3. **Always Provide Concrete Options + Your Recommendation**:
   - Use structured cards (or `ask_question` when discrete choices fit cleanly):
   ```markdown
   ❓ Q1｜问题标题
   具体问题内容（必要时给 2–4 个清晰选项，避免抽象形容词）。
   ➡️ 建议：简短给出你的默认推荐和理由（用户可直接回“按建议”或反驳）。
   ```
4. **Fight Passivity (反“好好好”敷衍)**:
   - If the user answers every question with "都行 / 你决定", surface **one concrete trade-off or sharp contrast** ("如果要在这两种极端里二选一，你更不能接受哪种？") so the user actually owns the direction.
   - If the user says "我也不知道", treat it as a signal that the question is **ungrillable**—stop talking and show visual/structural options!
5. **Grillable vs. Ungrillable Boundary (何时停止追问)**:
   - **Grillable (must resolve by asking):** Who uses this? In what culture/language/scene? What action or decision must happen? What real content/data exists vs needs placeholders? What is the delivery format/stack? What existing brand rules or hard dislikes ("绝对不要什么") exist?
   - **Ungrillable (NEVER debate in pure text):** "Which shade of red feels more authoritative?", "Editorial serif vs geometric neo-grotesque?", "Asymmetric split vs dense Bento?" → **STOP grilling immediately**, compile the Self-Prompt Contract, and generate **2–3 concrete selectable options** in Phase 3!
6. **Optional Intensity Control**:
   - Default intensity for UI design is **细问 / 深挖 (Thorough)**: uncover goals, cultural context, density expectations, trade-offs, and anti-references without dragging into 50 tedious questions (typically **2–4 rounds total**).
   - If the user asks for "轻量快问" (Shallow) → 1 round of blockers only. If "往死里拷打" (Relentless) → challenge every vague premise, conflicting constraint, and hidden edge case until the frontier is empty.

---

## UI & PPT Design Decision Tree (4 Frontiers)

Walk through only the frontiers that aren't already settled by the user's prompt or codebase:

### Frontier 1: Artifact, Goal & Content Truth
- **What are we actually making?** (Marketing page / SaaS workspace / Docs / Portfolio / Mobile screen / PPT or HTML Slide Deck / Component system)
- **Who is the audience, and what is the ONE outcome?** (Buy / Sign up / Complete a complex task fast / Approve a budget in a 10-minute meeting)
- **What content is real vs synthetic?** (Real copy, metrics, screenshots, brand assets vs illustrative demo content we must clearly flag)

### Frontier 2: Culture, Language & Real-World Scene
- **Target culture & script**: Mainland China (`zh-CN`), Taiwan/HK (`zh-TW`), Japan (`ja-JP`), Korea (`ko-KR`), US/EU (`en`), MENA (`ar`/`he` RTL), or multi-locale?
- **Usage environment & light**: Bright daylight office / conference-room projector / mobile outdoor commute / dim developer studio? (This determines Light vs Dark—never guess by industry cliché.)
- **Cultural register & brand personality**: Formal government/enterprise / high-density Chinese Big-Tech reporting / refined Neo-Chinese editorial / Swiss precision / playful Gen-Z consumer / luxury restraint?

### Frontier 3: Density, Typography Feel & Anti-References
- **Density expectation**:
  - For **PPT / Slides**: Confirm our default **少留白高密度 (75%–85% structured canvas fill, executive/infographic density)** unless they explicitly want a keynote-stage sparse deck.
  - For **Web/App UI**: Spacious persuasion vs balanced product vs high-density operator console?
- **Typography character**: Sharp technical / warm editorial / bold brutalist / authoritative serif-sans mix / clean CJK modern?
- **Anti-references (最有效的一题)**: "有没有哪种你一看就觉得廉价、太 AI、或者绝对不想像的风格/网站/PPT？"

### Frontier 4: Engineering, Format & Interaction Constraints
- **Target stack / deliverable**: React + Tailwind, Next.js App Router, Vue, pure single-file HTML/CSS/JS, 16:9 interactive HTML deck (with PDF print), or native `.pptx`?
- **Responsive / viewport priority**: Desktop-first, mobile-first, 16:9 fixed slide canvas, or adaptive?
- **Must-have interactive states / data viz**: Charts (Chart.js / Recharts / SVG), filters, dark-mode toggle, modals/drawers, print export, animations?

---

## Closing the Grill → Self-Prompt Compilation (自己喂给自己提示词)

When the grillable frontier is empty (or hits ungrillable visual taste):

1. **Summarize Alignment Briefly**:
   - **已确定 (Locked)**
   - **待通过视觉方案决策 (Ungrillable — moving to options)**
2. **Run Self-Prompt Compilation**:
   - Load `ui-typography-culture` (and `ppt-dense-deck` if building slides).
   - Optionally query `ui-ux-pro-max` (`--design-system`) for fresh style/palette/UX seeds.
   - Fill out the **Master Self-Prompt Contract** (`../ui-design-studio/references/self-prompt-template.md`) internally—explicitly writing out:
     - Locked visual world candidates
     - Distinct font families per option (explicitly banning generic AI defaults)
     - Cultural color/unit semantics
     - Whitespace & density ceiling
     - Humanizer copy rules + negative visual bans
3. **Present 2–3 Distinct Options for User Selection**:
   - Use the compiled Self-Prompt Contract to propose **2–3 genuinely different directions** (each with its own world, font pairing, color strategy, layout topology, and honest trade-off).
   - Ask the user to **pick one, combine elements, or steer/re-roll** before full implementation begins.
   - **Never proceed to full production coding until the user selects or confirms a direction.**
