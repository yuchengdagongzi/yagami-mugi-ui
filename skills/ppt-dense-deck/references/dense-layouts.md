# 12 High-Density Low-Whitespace 16:9 Slide Layout Blueprints

All layouts target a **16:9 canvas** (`width: 1280px; height: 720px;` scaled proportionally to viewport, or `1920×1080`) with **compact outer padding (`24px–32px` @ 720p)** and **tight internal gutters (`12px–16px` @ 720p)** to achieve **75%–85% active structured fill** and zero dead quadrants.

---

## Layout Selection Matrix (Alternate Every Slide!)

| # | Blueprint | Best For | Grid Structure (`grid-template-*`) |
| :--- | :--- | :--- | :--- |
| **1** | **Editorial Impact Cover** | Slide 1 Cover (dense, never bare) | Asymmetric `1.45fr 1fr`: Left = Big Display Title + Subtitle + Presenter/Date metadata bar; Right = Executive KPI Teaser Bento or Visual/Diagram Anchor |
| **2** | **Executive Summary Bento (6-Cell)** | Slide 2 "结论先行" Overview | `repeat(12, 1fr)` × 2 rows: Top full-width thesis bar + 3 KPI tiles + 2 insight blocks + 1 risk/action block |
| **3** | **Chart + Insight Split (62/38)** | Data storytelling & trend proof | `1.6fr 1fr`: Left = Full-height Chart.js canvas with callout annotations; Right = 3 compact structured takeaway cards + Bottom KPI strip |
| **4** | **Top KPI Strip + Dual Charts** | Financial / Ops / Growth dashboard | Row 1 (`auto`): 4–5 compact KPI metrics with deltas; Row 2 (`1fr`): `1fr 1fr` side-by-side complementary charts (e.g., Trend + Breakdown) |
| **5** | **3-Column Strategic Pillar Matrix** | Strategy / Product capabilities / Phases | `repeat(3, 1fr)` full-height structured columns, each with header band + 3 concise quantified points + bottom metric/deliverable bar |
| **6** | **Dense Comparison Table + Callout Rail** | Competitor analysis / Model benchmarks | `2.1fr 0.9fr`: Left = Crisp data table (highlighted winner column, `tabular-nums`, status badges); Right = 3 "So What?" decision implications |
| **7** | **Horizontal Architecture / Process Flow** | System design / User journey / Workflow | Top (`58%`): Crisp SVG node-and-arrow flow diagram (4–5 stages); Bottom (`42%`): Matching 4–5 aligned detail/spec cards directly under each stage |
| **8** | **2×2 Strategic Quadrant + Action Legend** | Positioning / Priority / Risk matrix | `1.35fr 1fr`: Left = Labeled 2×2 quadrant plot with positioned items; Right = 4 color-keyed quadrant execution playbooks |
| **9** | **Before vs. After Diagnostic Split** | Problem→Solution / Optimization proof | `1fr 48px 1fr`: Left = Current Pain (quantified bottlenecks); Center = Compact directional bridge; Right = Target State (quantified gains) + Bottom ROI bar |
| **10** | **Multi-Track Roadmap & Milestone Gantt** | Execution plan / Q1–Q4 delivery | Left track labels (`180px`) + `repeat(4, 1fr)` quarter columns with dense Gantt milestone bars + Bottom owner/dependency strip |
| **11** | **Case Study / Evidence Wall (4-Card)** | Proof, customer outcomes, portfolio | `repeat(2, 1fr)` × `repeat(2, 1fr)` structured cards: each combines Concrete Metric + Context + Action + Measured Result |
| **12** | **Actionable Closing & Decision Matrix** | Final slide (never a blank "Thank You"!) | `1.2fr 1fr`: Left = Immediate Next Steps table (Owner / Action / Deadline); Right = Resource Ask / Key Decisions Needed + Contact/QR strip |

---

## Core CSS Foundation for 16:9 Tight-Whitespace HTML Decks

```css
:root {
  --slide-w: 1280px;
  --slide-h: 720px;
  --pad-x: 28px;       /* Compact ~2.2% horizontal outer margin */
  --pad-y: 22px;       /* Compact ~3.0% vertical outer margin */
  --gap: 14px;         /* Tight, crisp internal module gutter */
  --radius-outer: 10px;
  --radius-inner: 6px; /* inner = outer - padding discipline */
}

.slide {
  width: var(--slide-w);
  height: var(--slide-h);
  padding: var(--pad-y) var(--pad-x);
  display: grid;
  grid-template-rows: auto 1fr auto; /* Action Header | Dense Body | Compact Footer */
  gap: 12px;
  overflow: hidden; /* Hard guard: zero scrollbars inside slides */
  box-sizing: border-box;
}

.slide-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 16px;
  padding-bottom: 8px;
  border-bottom: 1.5px solid var(--border-strong);
}

.slide-title {
  font-size: 28px;
  line-height: 1.18;
  font-weight: 800;
  margin: 0;
  letter-spacing: -0.015em;
}

.slide-body {
  min-height: 0; /* Critical so CSS grid children never blow out 720px height */
  display: grid;
  gap: var(--gap);
}

.slide-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  line-height: 1.2;
  opacity: 0.72;
  font-variant-numeric: tabular-nums;
}

/* Dense KPI Metric Typography */
.kpi-value {
  font-size: 40px;
  line-height: 1.05;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
}

/* Print-to-PDF 16:9 Exact Page Output */
@media print {
  @page { size: 16in 9in; margin: 0; }
  body { margin: 0; background: none; }
  .slide {
    width: 16in;
    height: 9in;
    page-break-after: always;
    break-after: page;
  }
  .deck-controls { display: none !important; }
}
```

## Chart.js High-Density Configuration Tips
- Set `responsive: true`, `maintainAspectRatio: false` inside a `position: relative; min-height: 0;` container so the chart fills 100% of its grid cell with zero wasted whitespace!
- Tighten `layout.padding: { top: 6, right: 10, bottom: 4, left: 4 }`.
- Use crisp muted gridlines (`rgba(..., 0.08)`), bold data labels, direct series contrast matching the cultural color semantics (e.g., Red=Up for CN finance), and `animation: false` (or instant print mode) when exporting to PDF.
