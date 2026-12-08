# Peer Skill & Tool Orchestration Map (Portable)

`yagami-mugi-ui` works **fully standalone** across Antigravity, Claude Code, Codex, and DeepSeek Harness (DSH). When optional companion skills or CLIs are also installed in the user's harness, invoke them at the pipeline stages below for deeper local search and verification; otherwise fall back cleanly to this plugin's built-in rules and matrices.

| Pipeline Stage | Companion Skill / Tool (Optional) | Portable Invocation | Built-in Fallback |
| :--- | :--- | :--- | :--- |
| **Phase 0: Project Context** | `impeccable` | Invoke the installed `impeccable` skill (`impeccable context` via its own `<skill-base-dir>/scripts/impeccable`) from the project root. | Read `PRODUCT.md`, `DESIGN.md`, `package.json`, and CSS tokens directly. |
| **Phase 0 & 2: Design Intelligence** | `ui-ux-pro-max` | Invoke the installed `ui-ux-pro-max` skill's `scripts/search.py "<query>" --design-system [--variance 1-10 --motion 1-10 --density 1-10]` (or `--domain style\|color\|typography\|ux\|chart\|icons\|gsap` / `--stack <stack>`). | Use `ui-typography-culture` + `ui-design-studio` built-in matrices; disclose fallback. |
| **Phase 1: Relentless Interview** | `grill-me` / `grill` | Executed natively via `ui-grill-and-prompt` (fuses frontier-based design tree traversal + grillable/ungrillable boundary + 5 intensity levels). | Self-contained in `yagami-mugi-ui`. |
| **Phase 3: Direction & Comps** | `impeccable` (`new-work` / `shape` / `concept-seed`) | If `impeccable` is installed, optionally run `concept-seed --scope direction --mode <mode>` to break default ranking ruts. | Present 2–3 structured direction proposals + live HTML first-viewport sketches or generated comps directly in chat / preview. |
| **Phase 3 & 4: PPT / Slides** | `slides` + `ppt-dense-deck` | Load `ppt-dense-deck` (overrides airy slide defaults with strict 75%–85% tight-whitespace fill). If a local `slides` skill is installed, combine its narrative arcs (YC, Duarte Sparkline, QBR, Sales, Tech Talk) with `ppt-dense-deck`. | Self-contained in `ppt-dense-deck` + `references/dense-layouts.md`. |
| **Phase 4: Modern Web Standards** | `modern-web-guidance` | Run `npx -y modern-web-guidance@latest search "<2-5 word pattern>"` then `retrieve "<id>"` (or `pnpx modern-web-guidance@latest ...`; `--offline` if offline). | Apply Baseline widely available HTML/CSS/ARIA standards; note offline fallback. |
| **Phase 4: React / Next.js Perf** | `vercel-react-best-practices` | If installed, consult `vercel-react-best-practices` rule files for specific React/Next.js optimizations. | Apply the 8-category checklist embedded in `ui-final-polish`. |
| **Phase 5: Copy De-AI-ification** | `humanizer` & `humanizer-zh` | Apply `ui-final-polish` Gate 1 directly; for long-form articles or essays, also invoke installed `humanizer` (EN) or `humanizer-zh` (ZH) if available. | Self-contained in `ui-final-polish`. |
| **Phase 5: Visual De-Slop & Audit** | `de-slop` + `impeccable` + `ui-critic` | Capture Desktop + Mobile screenshots (or every 16:9 slide) via browser/DevTools → run `ui-final-polish` Deletion Test + spawn `ui-critic` agent → record user aesthetic corrections in `DESIGN.md`. | Self-contained in `ui-final-polish` + `agents/ui-critic.md`. |

## Quick Routing Shortcuts

If the user gives a focused request instead of a full greenfield build, route directly without extra ceremony:
- **"帮我理清楚 UI 需求 / 拷打我 / grill me"** → `ui-grill-and-prompt`
- **"选字体 / 适配中式/日式/欧美/阿拉伯风格"** → `ui-typography-culture`
- **"做个 PPT / HTML 演示文稿（少留白）"** → `ui-grill-and-prompt` (compact) → `ppt-dense-deck` → `ui-final-polish`
- **"这页面 AI 味太重了 / 帮我改改文案和视觉"** → `ui-final-polish` + `ui-critic`
- **"做一个完整的网站 / App / Dashboard"** → Full `ui-design-studio` 6-Phase Pipeline
