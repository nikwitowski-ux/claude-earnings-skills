---
name: pre-earnings-tracker
description: Track pre-earnings scorecard prediction accuracy and calibrate the scoring model over time. Use this skill whenever Nik wants to log the outcome of an earnings report after it happened, check how accurate past predictions have been, review which dimensions are consistently mis-scoring, or get a calibration report on the pre-earnings scorecard. Trigger phrases include: "log the outcome for X", "UBER reported, here's what happened", "how accurate has the scorecard been", "what's my hit rate", "calibrate the model", "which dimensions are off", "scorecard accuracy", "did we get X right", or any time Nik pastes actual earnings results after a pre-earnings scorecard was run. Also trigger when Nik asks "should I adjust the scoring weights" or "what's the scorecard track record". This skill always runs AFTER the pre-earnings-scorecard skill — it is the feedback loop that makes that skill better over time.
---

# Pre-Earnings Tracker

The accuracy layer that sits on top of the pre-earnings scorecard. Every scorecard is a prediction. This skill closes the loop — logging what actually happened, computing hit rate, and surfacing which dimensions are over- or under-weighting favorability so the scoring model improves over time.

## What this skill does

Three modes, all triggered by natural language:

**Mode 1: Log an outcome**
Nik says something like "UBER missed, stock down 6%" or "log the result for UBER". The skill reads the pre-earnings record from storage, fills in the outcome, marks the prediction as hit or miss, and updates the accuracy summary.

**Mode 2: Review accuracy**
Nik says "how accurate has the scorecard been" or "what's my hit rate". The skill reads all closed records from storage and renders an accuracy dashboard widget.

**Mode 3: Calibration report**
Nik says "calibrate the model" or "which dimensions are off". The skill reads the full history and generates a dimension-level bias report — which dimensions are systematically overstating or understating favorability — with adjustment recommendations for future scorecards.

---

## Storage schema

All storage is shared with the pre-earnings scorecard via `window.storage`. Read `references/storage-schema.md` before writing any widget code — it defines every key pattern and field.

---

## Workflow

### When logging an outcome

1. Read the existing pre-earnings record from storage:
   ```
   key: pre-earnings:{TICKER}:{YYYYMMDD}
   ```
   If no record exists for that ticker, tell Nik to run the pre-earnings scorecard first.

2. Extract from Nik's message (or search the web if not provided):
   - Actual EPS vs consensus estimate
   - Actual revenue vs consensus estimate
   - Stock price move on earnings day (%)
   - Direction of move (Up / Down / Flat — use ±2% as the flat threshold)

3. Determine hit/miss:
   - **Hit**: predicted direction matches actual direction (both Up, both Down, or both Neutral/Flat)
   - **Miss**: directions diverge
   - **Neutral predicted**: only counts as a hit if the stock moves ≤ implied move in either direction (i.e., no outsized reaction)
   - **Confidence-weighted**: log the confidence tier (Low / Medium / High) alongside the hit/miss

4. Update the pre-earnings record in storage: fill `outcome`, `actual_eps`, `actual_rev`, `actual_move_pct`, `hit`, `closed_at`.

5. Append to the rolling accuracy log (`accuracy:log`).

6. Recompute and overwrite `accuracy:summary`.

7. Render the outcome confirmation widget (see `references/visualization-template.md`, Mode 1 layout).

---

### When reviewing accuracy

1. Read `accuracy:summary` from storage.
2. Read `accuracy:log` for the full record list.
3. Render the accuracy dashboard widget (see `references/visualization-template.md`, Mode 2 layout).

---

### When generating a calibration report

1. Read `accuracy:log` — require at least 5 closed records before generating a calibration report. If fewer than 5, tell Nik how many are needed and which tickers have been closed.
2. For each closed record, compare each dimension score (d1–d7) against the hit/miss outcome.
3. Run the calibration logic defined in `references/calibration-engine.md`.
4. Render the calibration widget and write the bias adjustments to `accuracy:calibration`.
5. Tell Nik: "Next time I run a pre-earnings scorecard, I'll apply these adjustments automatically."

---

### Applying calibration to future scorecards

When the pre-earnings scorecard skill runs a new setup AND `accuracy:calibration` exists in storage AND has at least 5 records backing it, Claude should:

1. Read `accuracy:calibration` from storage at the start of scoring.
2. Apply the dimension-level bias adjustments to each dimension score before computing the composite.
3. Note in the scorecard widget: "Calibration applied — N predictions tracked."

This is the feedback loop. The scorecard gets better every time an outcome is logged.

---

## Reference files

- `references/storage-schema.md` — All storage key patterns, field definitions, and data types. Read before writing any storage read/write code.
- `references/calibration-engine.md` — The dimension calibration logic: how to detect bias, compute adjustments, and apply them. Read before generating any calibration report.
- `references/visualization-template.md` — Widget layouts for all three modes. Read before building any widget.

---

## Tone rules

Same as pre-earnings scorecard: direct, metric-anchored, no hedging. When a dimension has been systematically wrong, say so plainly. "D2 has misfired in 7 of 9 low-short-interest setups — it's overstating bearishness by ~15 points on average." That's the output that makes the model better.
