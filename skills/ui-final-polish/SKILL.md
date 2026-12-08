---
name: ui-final-polish
description: >-
  Final pre-delivery quality gate for frontend UIs, web pages, apps, and PPT/HTML slide decks.
  Combines visual de-slop (screenshot inspection + subtraction checklist), bilingual copy
  humanization (humanizer & humanizer-zh), impeccable craft-floor checks, modern-web-guidance
  and Vercel React performance verification, adversarial ui-critic review, and persisting user
  aesthetic preferences into DESIGN.md.
---

# Final Polish & Dual De-Slop Gate (`ui-final-polish`)

AI flavor usually comes from **too much**, not too little—extra eyebrow tags, extra glow, extra hollow buzzwords, extra wrapper cards, and unexamined engineering defaults. This gate focuses on **subtraction, precision, real verification, and memory**.

Run these **5 Gates** in order before handing any finished UI or PPT deck to the user.

---

## Gate 1: Bilingual Copy De-AI-ification (`humanizer` + `humanizer-zh`)

Audit **every visible string** (headings, subheadings, button labels, card descriptions, slide titles, bullets, empty states, error messages, tooltips) while preserving all real facts, numbers, and scope:

### Chinese Copy (`humanizer-zh` Core Rules)
- **Cut fake contrasts (“不是 X，而是 Y”)**: ❌ "这不仅是一个看板，更是效率的革命" → ✅ "实时追踪 12 项核心交付指标"。
- **Cut hollow buzzwords & sales fluff**: Delete empty "赋能、闭环、重塑、全方位、一站式、至关重要、无缝、深入探讨、彰显了……、开启新时代" unless they are concrete technical terms (e.g., "闭环反馈控制").
- **Cut redundant setups & forced triads**: Remove "让我们看看 / 以下是核心亮点"; don't pad 2 real features into 3 padded slogans; merge stacked "的" and "进行 + 动词" ("进行配置调整" → "调整配置").
- **Direct action microcopy**: Buttons name the concrete action ("导出 CSV" / "发起审批", not "立即开启智能体验"); errors name the exact cause + recovery step.
- **No fabricated claims**: Never invent fake testimonials, percentages, customer counts, or authority quotes to make copy sound concrete; flag placeholders explicitly.

### English Copy (`humanizer` Core Rules)
- **Kill staging & inflation**: Cut "Not just X, but Y", one-line dramatic closers ("That is the real win."), aphorisms ("Design is the language of trust"), and staged run-ups ("Let's dive in", "Here's the thing").
- **Kill overused AI vocabulary**: `delve`, `pivotal`, `crucial`, `underscore`, `showcase`, `tapestry`, `landscape`, `vibrant`, `seamless`, `elevate`, `robust` (figurative), `testament`, `boasts`, `nestled`.
- **Kill decorative formatting**: No gratuitous `—` em-dashes everywhere, no Title Case on every heading when sentence case fits, no `🚀 **Launch:** ...` emoji-bold-colon lists, no repeating the heading in the first sentence.

---

## Gate 2: Visual De-Slop & Craft Floor (`de-slop` + `impeccable`)

1. **Read `DESIGN.md` first** (if present in project root)—project-recorded user preferences override defaults.
2. **Capture real renders** (Desktop + Mobile widths for web/app; 16:9 render of every slide for PPT). Batch fixes per look instead of re-screenshotting after every tiny tweak.
3. **Run the Subtraction & Craft Checklist**:
   - **Deletion Test**: For every eyebrow pill, helper line, badge, divider, or ornament—if deleted, is any real information lost? If not, delete it. **Hard ban:** eyebrow/kicker tags above headings that echo the heading.
   - **Gradients & Glow**: Remove unrequested purple-blue glows, neon borders, gradient text, and gratuitous glassmorphism blur. Keep surface hierarchy clean and committed to the chosen palette.
   - **Icons**: Replace every UI emoji (`🚀✨💡🔥`) with one consistent icon library (Lucide / Phosphor / Tabler) or clean uniform-stroke SVG. Never mix icon styles.
   - **Cards & Radii**: Never nest cards inside cards; group by spacing first, subtle ground tint second, hairline dividers last. Enforce `inner-radius = outer-radius - padding`. Delete colored `border-left` bars that don't encode real status.
   - **Typography & Numbers**: Max 4 clear type sizes on standard UI (≥12px floor); check no AI font monoculture fallback; verify `tabular-nums` on numbers, CJK line-height, and zero overflow/clipping at every breakpoint.
   - **Browser Surfaces & States**: Verify themed `::selection`, `:focus-visible`, custom scrollbar, `caret-color`, contrast (≥4.5:1 body, ≥3:1 large), and all states (`hover`, `disabled`, `loading`, `empty`, `error`).
   - **Motion**: Keep at most ONE authored signature motion moment; routine frequent clicks stay instant; respect `prefers-reduced-motion`.
   - **PPT Whitespace Audit (`Present` Mode Only)**: Confirm 75%–85% active structured canvas fill, ≤15%–25% negative space, zero dead quadrants, conclusive Action Titles, and varied consecutive slide layouts.

---

## Gate 3: Modern Web & React Engineering Gate

### Modern Web (`modern-web-guidance`)
- Confirm native HTML/CSS primitives were checked and applied where appropriate (`<dialog>`, Popover API, CSS Grid/Container Queries, CSS Logical Properties for RTL, native form validation, accessible labels & keyboard nav) with Baseline-appropriate fallbacks.
- Disclose any `modern-web-guidance` guide IDs that shaped implementation choices.

### React / Next.js (`vercel-react-best-practices` — when applicable)
Scan modified React/Next.js files for high-impact regressions:
- [ ] **No async waterfalls**: Parallelize independent fetches with `Promise.all()`; defer `await` into used branches; use `<Suspense>` boundaries.
- [ ] **No bundle bloat**: Direct imports instead of giant barrel files; lazy/dynamic import heavy charts, editors, or modal payloads.
- [ ] **Clean RSC / SSR boundaries**: Minimize serialized props passed to Client Components; guard `window`/`document` in SSR; avoid hydration flicker.
- [ ] **No wasteful re-renders**: Derive state during render (not `useEffect`); never define child components inline inside render; use ternary `? :` instead of `count && <El />`; pass functional `setState`; apply `content-visibility: auto` on long lists.

---

## Gate 4: Adversarial Subagent Review (`ui-critic`)

For any substantial UI deliverable, redesign, or multi-slide PPT deck:
1. Invoke the **`ui-critic`** subagent (`invoke_subagent` with `TypeName: "ui-critic"`), supplying:
   - The locked **Master Self-Prompt Contract**
   - Rendered screenshot paths (or HTML/code paths)
   - Target culture, language, and surface mode
2. Fix every **Blocking Finding** reported by `ui-critic`, re-verify the render, and confirm zero regressions before presenting to the user.

---

## Gate 5: Deliver & Lock Preferences into `DESIGN.md`

1. Deliver with concise evidence: rendered screenshots (before/after for redesigns/de-slop), key changes made, and any synthetic data flagged for replacement.
2. **Aesthetic Memory Rule**: Every time the user corrects an aesthetic detail ("不要这种圆角", "PPT 字体再大一号", "按钮太宽了", "换成深墨绿"), apply the change AND immediately record **"What to do + Why"** in project root `DESIGN.md` so the user never has to say the same preference twice.
