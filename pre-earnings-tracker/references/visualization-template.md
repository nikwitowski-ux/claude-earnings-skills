# Pre-Earnings Tracker — Visualization Template

Three widget layouts, one per mode. Use `visualize:show_widget`. Call `visualize:read_me` with `modules: ["mockup", "data_viz"]` before building any widget.

---

## Mode 1: Outcome confirmation widget

Shown immediately after logging an outcome. Compact — just confirms what was logged and shows the running hit rate.

**Layout (top to bottom):**

1. **Header row** — `{TICKER} · Q{N} {YEAR} · Logged {date}`
2. **Prediction vs actual** — two columns side by side:
   - Left: "Predicted" — direction badge + confidence pill + favorability score
   - Right: "Actual" — direction badge (colored by actual direction) + move % (colored green if up, red if down) + EPS beat/miss
3. **Hit/miss verdict** — large text: "HIT ✓" (green) or "MISS ✗" (red), with one sentence explaining what drove the divergence if it was a miss
4. **Running stats strip** — 3 metric cards: Overall hit rate, Last 5 (dots), Record (N hits / N total)

**Color rules:**
- Hit verdict: #1D9E75 text
- Miss verdict: #D85A30 text
- Actual Up badge: background #E1F5EE, text #085041, border #1D9E75
- Actual Down badge: background #FAECE7, text #4A1B0C, border #D85A30
- Actual Flat badge: secondary background and text

---

## Mode 2: Accuracy dashboard widget

Full accuracy review. Shown when Nik asks "how accurate has the scorecard been" or similar.

**Layout (top to bottom):**

1. **Header** — "Pre-earnings scorecard · accuracy review · {N} predictions closed"

2. **Top stat row** — 4 metric cards:
   - Overall hit rate (large %, colored: ≥65% green, 50-64% amber, <50% red)
   - Last 5 results (5 dots, green=hit, red=miss)
   - Best confidence tier (the tier with the highest hit rate)
   - Avg favorability on hits vs misses (e.g., "68 vs 49")

3. **Hit rate by confidence tier** — 3 horizontal bars (Low / Medium / High), each showing hit rate % and record (N/N). Color each bar by how well-calibrated it is vs expected.

4. **Hit rate by direction** — 3 horizontal bars (Up / Down / Neutral), same treatment.

5. **Prediction history table** — one row per closed prediction, sorted most recent first:
   - Ticker | Date | Predicted | Confidence | Actual | Move % | Hit/Miss
   - Color the Hit/Miss cell green/red
   - Max 10 rows shown; if more records exist, show "and N more"

6. **Calibration status** — one line at the bottom:
   - If calibration has been run: "Calibration active · {N} records · Last updated {date}"
   - If not yet run: "Run 'calibrate the model' after 5+ predictions for dimension-level adjustments"

---

## Mode 3: Calibration report widget

Shown after running the calibration engine. More detailed than the accuracy dashboard.

**Layout (top to bottom):**

1. **Header** — "Calibration report · {N} predictions analyzed · Generated {date}"

2. **Dimension adjustment table** — 7 rows (D1–D7), columns:
   - Dimension name + weight
   - Avg score across all predictions
   - Bias detected (plain language, short)
   - Adjustment ("+14" in green, "-8" in red, "0" in gray)
   - Data quality (e.g., "8 records" or "insufficient data")

3. **Directional bias callout** — one card, amber or gray background:
   - Either "No directional bias detected" or "Model is [X]% better at calling [direction] — size up on [direction] calls"

4. **Confidence calibration callout** — one card per tier that is miscalibrated:
   - "High confidence calls: expected ≥72% hit rate, actual {N}% ({N} records) — [status]"

5. **Summary paragraph** — 3–5 sentences, plain English, what changed and why.

6. **Applied badge** — green pill: "These adjustments will be applied to the next scorecard automatically."

---

## Shared design rules

- Follow the same color system as the pre-earnings scorecard: teal for favorable, coral for unfavorable, amber for neutral/caution
- Keep dimension labels consistent with the scorecard: "D1 · Expectations bar (25%)", etc.
- No dark backgrounds on outer containers — transparent only
- All numbers rounded: hit rates to 1 decimal (67.3%), move % to 1 decimal, scores to integers
- Sentence case everywhere, no ALL CAPS

---

## Storage operations in widgets

All widgets must handle storage errors gracefully. Pattern:

```javascript
async function loadData() {
  let log = [], summary = null, calibration = null;
  try {
    const r = await window.storage.get('accuracy:log');
    log = JSON.parse(r.value);
  } catch(e) { log = []; }
  try {
    const r = await window.storage.get('accuracy:summary');
    summary = JSON.parse(r.value);
  } catch(e) { summary = null; }
  try {
    const r = await window.storage.get('accuracy:calibration');
    calibration = JSON.parse(r.value);
  } catch(e) { calibration = null; }
  return { log, summary, calibration };
}
```

Always show a loading state while storage reads resolve — storage calls are async and the widget may briefly render before data is available.
