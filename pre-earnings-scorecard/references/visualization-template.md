# Pre-Earnings Scorecard — Visualization Template

Use `visualize:show_widget`. Call `visualize:read_me` with `modules: ["mockup", "data_viz"]` first.

---

## Design philosophy

The card is a trading tool, not a research report. Every element either changes the conviction call or supports the trade structure. If it doesn't do one of those two things, it's not on the card. The reader should be able to absorb the full setup in 15 seconds.

Story structure, in order:
1. **Header** — ticker, earnings date, current price, implied move
2. **Favorability score** — the composite number, colored band, one-line interpretation
3. **Conviction call** — Up/Down/Neutral badge + confidence % + one sentence
4. **Dimension bars** — 7 horizontal bars, score + one-line rationale each
5. **Key data strip** — 4 metric cards (implied move, short interest, YTD vs sector, sandbagging avg)
6. **Peer read-through** — 2–3 tight bullets on what peers signaled
7. **Trade structure block** — direction, entry, target, stop, structure type, position sizing note
8. **Catalyst flags** — what could surprise in either direction (2 green, 2 red max)

---

## Section rules

### Header
Ticker (large), earnings date, current price, implied move %. Keep tight — one line.

### Favorability score
Large number (64px), colored by band:
- 75–100: #1D9E75 (green)
- 65–74: #0F6E56 (dark green)
- 55–64: #BA7517 (amber)
- 45–54: var(--color-text-secondary) (neutral gray)
- 35–44: #D85A30 (coral)
- 0–34: #A32D2D (red)

One line below the number: the plain-language interpretation of the score band.

### Conviction call
Three elements on one row:
- Direction badge: "UP" / "DOWN" / "NEUTRAL" — colored green/red/gray
- Confidence pill: "HIGH 74%" / "MEDIUM 61%" / "LOW 47%"
- One sentence: the single biggest driver of the call

### Dimension bars
Seven horizontal bars. Each bar:
- Label left (D1 label, weight in parens)
- Filled bar — color matches favorability band for that score
- Score right (numeric)
- One-line rationale below in small text

Keep rationale under 10 words. Numbers required. "YTD +348% vs sector +12% — bar very high" is right. "Stock has run a lot" is not.

### Key data strip
Four metric cards in a row:
1. Implied move % — colored amber or red if high (>15%)
2. Short interest % of float
3. YTD stock vs YTD sector ETF (show both)
4. Avg sandbagging beat % (last 4Q EPS)

### Peer read-through
2–3 bullet points only. One sentence each. Must reference a specific company and a specific metric. "Meta beat ad revenue by 5% and stock went up 8% — favorable read for ad-dependent companies" is right. "Peers were generally positive" is not.

### Trade structure block
The most important section. Must include ALL of:
- Structure type (Buy into earnings / Buy the reaction / Sell into strength / Fade / Straddle / Avoid)
- Entry: specific price or condition
- Target: specific price
- Stop: specific price
- Confidence level + position size note
- Gap risk acknowledgment if holding through earnings

Use a distinct background color on this block — `var(--color-background-info)` with info-colored text for Up calls, `var(--color-background-danger)` for Down calls, secondary for Neutral.

### Catalyst flags
Two columns: Bull catalysts (green dot) | Bear catalysts (red dot)
Max 2 each. One sentence, one number. These are the things that could make the call wrong.

---

## What to cut

- Full dimension breakdown narrative (score + one line is enough)
- Historical earnings chart (not relevant to the setup)
- Price target from analysts (absorbed into D1 scoring)
- Long fundamental analysis (that's the post-earnings scorecard)
- Any section that doesn't change the conviction call or trade structure

---

## Color system

Same as earnings-analyzer:
- Green ramp: #1D9E75 / #0F6E56 for Up/favorable signals
- Coral ramp: #D85A30 / #A32D2D for Down/unfavorable signals
- Amber: #BA7517 for neutral/caution signals
- Gray: #888780 for neutral dimension scores

Direction badge colors:
- UP: background #E1F5EE, text #085041, border #1D9E75
- DOWN: background #FAECE7, text #4A1B0C, border #D85A30
- NEUTRAL: background var(--color-background-secondary), text var(--color-text-secondary)

---

## Storage schema

```javascript
const record = {
  ticker: "SNDK",
  earnings_date: "2026-04-30",
  scored_at: "2026-04-29",  // when the pre-earnings scorecard was run
  current_price: 980,
  implied_move_pct: 21,
  favorability_score: 45,
  direction: "Neutral",
  confidence_pct: 50,
  trade_structure: "Straddle or Avoid",
  entry: null,
  target: null,
  stop: null,
  d1: 15, d2: 30, d3: 72, d4: 65, d5: 28, d6: 72, d7: 80,
  outcome: null  // filled in after earnings: "Up X%" or "Down X%"
}

const k = `pre-earnings:${ticker}:${earnings_date.replace(/-/g,'')}`;
await window.storage.set(k, JSON.stringify(record));
await window.storage.set(`pre-earnings:${ticker}:latest`, JSON.stringify(k));
```

After the actual earnings report, retrieve the pre-earnings record and fill in the `outcome` field to track prediction accuracy over time.

---

## Prior prediction review

When running a new pre-earnings scorecard for a ticker that has a prior record in storage, display a compact prior prediction block at the top:

```
Prior prediction: [direction] [confidence]% → Actual: [outcome]  ✓ or ✗
```

One line only. This builds a running track record visible at the top of every card for that ticker.
