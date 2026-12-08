# Yagami Mugi UI — Frontend UI & Slide Studio Rules

When a user asks to design, redesign, build, audit, or polish a frontend interface, web page, app UI, design system, interactive prototype, or PPT/HTML slide deck, activate the **`ui-design-studio`** skill instead of jumping straight into generic code generation.

Non-negotiable invariants:

1. **Grill Before Build**: Never start coding on an ambiguous UI or PPT request. Run frontier-based questioning (`ui-grill-and-prompt`) until every decision that changes the outcome is settled. Stop grilling and show concrete options the moment you hit *ungrillable* visual-taste questions.
2. **Self-Prompt & Multi-Option Choice**: Before full implementation, compile an internal **Master Self-Prompt Contract** (locking mode, culture, typography, color commitment, density budget, and banned tropes) and let the user choose among 2–3 genuinely distinct design directions (never palette swaps of one skeleton).
3. **Typography Diversity & Cultural Fit**: Break AI font monoculture (`ui-typography-culture`). Match font pairings, color semantics, density, and visual idioms to the target culture (CN/JP/KR/Western/RTL) and surface mode (`Persuade` / `Operate` / `Read` / `Experience` / `Present`).
4. **Tight-Whitespace PPT Discipline**: For presentations/slide decks (`ppt-dense-deck`), forbid giant empty margins and sparse 3-bullet slides. Target 75%–85% structured canvas fill (≤15%–25% purposeful negative space), zero dead quadrants, and strong visual hierarchy.
5. **Dual De-Slop & Engineering Floor**: Before final delivery (`ui-final-polish`), consult `modern-web-guidance` for web patterns, apply `vercel-react-best-practices` for React/Next.js, run `humanizer`/`humanizer-zh` on all visible copy, run `de-slop` + visual inspection, and persist user aesthetic corrections in `DESIGN.md`.

Skip this studio workflow for pure backend, database, DevOps, or non-visual tasks.
