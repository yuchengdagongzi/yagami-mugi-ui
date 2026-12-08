# Bundled Skill Orchestration Map

All 9 upstream skills and 5 studio orchestration skills are **bundled directly inside this plugin's `skills/` directory**. No separate installation is required. Invoke the bundled sibling skills at the pipeline stages below:

| Pipeline Stage | Bundled Sibling Skill | Direct Invocation (Relative to `skills/`) | Fallback if Script/Network Unavailable |
| :--- | :--- | :--- | :--- |
| **Phase 0: Project Context** | `../impeccable/` | Run `../impeccable/scripts/impeccable context` (or `impeccable.cmd context` on Windows) from the project root; read `../impeccable/SKILL.md` and `../impeccable/reference/new-work.md`. | Read `PRODUCT.md`, `DESIGN.md`, `package.json`, and CSS tokens directly. |
| **Phase 0 & 2: Design Intelligence** | `../ui-ux-pro-max/` | Run `python "<plugin-root>/skills/ui-ux-pro-max/scripts/search.py" "<query>" --design-system [--variance 1-10 --motion 1-10 --density 1-10]` (or `--domain style\|color\|typography\|ux\|chart\|icons\|gsap` / `--stack <stack>`). | Use `ui-typography-culture` + `ui-design-studio` built-in matrices; disclose fallback. |
| **Phase 1: Relentless Interview** | `../ui-grill-and-prompt/` + `../grill/` | Load `ui-grill-and-prompt` (combining Matt Pocock's frontier-based `grill-me` + grillable/ungrillable rule with bundled `../grill/SKILL.md` intensity levels). | Self-contained in `yagami-mugi-ui`. |
| **Phase 3: Direction & Comps** | `../impeccable/` (`new-work` / `shape` / `concept-seed`) | Run `../impeccable/scripts/impeccable concept-seed --scope direction --mode <mode>` to break default ranking ruts, or consult `../impeccable/reference/shape.md`. | Present 2–3 structured direction proposals + live HTML first-viewport sketches or generated comps directly in chat / preview. |
| **Phase 3 & 4: PPT / Slides** | `../ppt-dense-deck/` + `../slides/` | Load `ppt-dense-deck` (enforces 75%–85% tight-whitespace fill) together with bundled `../slides/references/slide-strategies.md` (YC, Duarte Sparkline, QBR, Sales, Tech Talk) & `../slides/references/copywriting-formulas.md`. | Self-contained in `ppt-dense-deck` + `references/dense-layouts.md`. |
| **Phase 4: Modern Web Standards** | `../modern-web-guidance/` | Follow `../modern-web-guidance/SKILL.md`: run `npx -y modern-web-guidance@latest search "<2-5 word pattern>"` then `retrieve "<id>"` (or `--offline` when offline). | Apply Baseline widely available HTML/CSS/ARIA standards; note offline fallback. |
| **Phase 4: React / Next.js Perf** | `../vercel-react-best-practices/` | Load `../vercel-react-best-practices/SKILL.md` and read matching `../vercel-react-best-practices/rules/<prefix>-*.md` files when writing/reviewing React or Next.js UI. | Apply the 8-category checklist embedded in `ui-final-polish`. |
| **Phase 5: Copy De-AI-ification** | `../humanizer/` & `../humanizer-zh/` | Apply `ui-final-polish` Gate 1; load full `../humanizer-zh/SKILL.md` (Chinese) or `../humanizer/SKILL.md` (English) for deep editorial or marketing copy passes. | Self-contained in `ui-final-polish`. |
| **Phase 5: Visual De-Slop & Audit** | `../de-slop/` + `../impeccable/reference/craft-floor.md` + `ui-critic` | Capture Desktop + Mobile screenshots (or every 16:9 slide) → run `../de-slop/SKILL.md` + `ui-final-polish` Deletion Test + spawn `ui-critic` agent → persist user aesthetic corrections in `DESIGN.md`. | Self-contained in `ui-final-polish` + `agents/ui-critic.md`. |

## Quick Routing Shortcuts

If the user gives a focused request instead of a full greenfield build, route directly to the matching bundled skill:
- **"帮我理清楚 UI 需求 / 拷打我 / grill me"** → `ui-grill-and-prompt` / `grill`
- **"选字体 / 适配中式/日式/欧美/阿拉伯风格"** → `ui-typography-culture` + `ui-ux-pro-max`
- **"做个 PPT / HTML 演示文稿（少留白）"** → `ui-grill-and-prompt` → `ppt-dense-deck` + `slides` → `ui-final-polish`
- **"这页面 AI 味太重了 / 改视觉和文案"** → `ui-final-polish` + `de-slop` + `humanizer-zh` / `humanizer` + `ui-critic`
- **"做一个完整的网站 / App / Dashboard"** → Full `ui-design-studio` 6-Phase Pipeline
