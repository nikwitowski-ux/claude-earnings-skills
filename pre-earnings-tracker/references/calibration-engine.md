# Pre-Earnings Tracker — Calibration Engine

How to detect dimension-level bias and compute score adjustments after enough prediction history accumulates. Minimum 5 closed records required before generating any calibration output.

---

## Core principle

The calibration engine answers one question: **which dimensions are systematically wrong?**

A dimension is biased if its score consistently correlates with the wrong outcome. For example, if D2 (positioning) scores low (bearish) but the stock keeps going up regardless — D2 is overstating the bearish signal and needs a positive adjustment.

---

## Step 1: Compute per-dimension hit correlation

For each of D1–D7, split the closed prediction log into two groups:
- Records where the dimension scored **above 55** (favorable signal)
- Records where the dimension scored **below 45** (unfavorable signal)

For each group, compute the hit rate.

```
d2_high_score_records = records where d2 > 55
d2_high_score_hit_rate = hits / total in that group

d2_low_score_records = records where d2 < 45
d2_low_score_hit_rate = hits / total in that group
```

**Expected behavior (well-calibrated dimension):**
- High score → high hit rate (favorable signal = correct)
- Low score → low hit rate (unfavorable signal = correct)

**Bias signals:**
- High score + low hit rate → dimension is **overstating favorability** → negative adjustment
- Low score + high hit rate → dimension is **understating favorability** → positive adjustment
- No meaningful difference between groups → dimension may not be predictive → note but don't adjust

---

## Step 2: Compute adjustment magnitude

Use this scale to translate bias signal strength into an adjustment value:

| Hit rate divergence from expected | Adjustment |
|----------------------------------|------------|
| Dimension well-calibrated (divergence < 10ppt) | 0 |
| Mild bias (10–20ppt divergence) | ±5 |
| Moderate bias (20–35ppt divergence) | ±10 |
| Strong bias (35–50ppt divergence) | ±15 |
| Severe bias (>50ppt divergence) | ±20 |

Sign convention: positive = add to dimension score (was understating favorability). Negative = subtract (was overstating).

**Minimum record threshold per dimension:** require at least 3 records in each group (above/below 55/45) before computing an adjustment for that dimension. If fewer than 3, set adjustment to 0 and note "insufficient data."

---

## Step 3: Directional override check

Before finalizing adjustments, check for a directional bias in overall predictions:

```
up_predictions = records where direction == "Up"
up_hit_rate = hits / total up predictions

down_predictions = records where direction == "Down"
down_hit_rate = hits / total down predictions
```

If one direction has a hit rate >20ppt above the other direction's hit rate with at least 3 records each, flag it:
- "Model is better at calling [direction] — consider sizing up on [direction] calls."

This is informational only — it does not change dimension adjustments.

---

## Step 4: Confidence calibration check

Compare confidence tiers to actual hit rates:

| Confidence tier | Expected hit rate | Actual hit rate | Status |
|----------------|------------------|-----------------|--------|
| Low (40–55%) | ~45–50% | computed | OK / Over / Under |
| Medium (55–70%) | ~60–65% | computed | OK / Over / Under |
| High (70%+) | ~72%+ | computed | OK / Over / Under |

If a tier is significantly miscalibrated (>15ppt off), flag it. For example: "High confidence calls are hitting at 55% — downgrade High to Medium until more data accumulates."

This is also informational — it does not change dimension adjustments.

---

## Step 5: Output format

Write the calibration object to `accuracy:calibration` (see storage-schema.md for the full schema).

For each adjusted dimension, write a plain-language note explaining:
1. What the bias was (e.g., "low D2 scores did not predict misses — stock went up anyway 6/7 times")
2. The adjustment applied
3. What this means for future scoring (e.g., "low short interest will be penalized less in future setups")

---

## Calibration widget output (after computing)

Present as a table of 7 dimension rows:

| Dimension | Raw avg score | Bias detected | Adjustment | Records used |
|-----------|--------------|---------------|------------|--------------|
| D1 Expectations bar | 61 | None | +0 | 8 / 8 |
| D2 Positioning | 28 | Understating favorability | +14 | 6 / 5 |
| D3 Peer read-throughs | 58 | Overstating favorability | -8 | 5 / 4 |
...

Below the table, show the directional bias check and the confidence calibration check as callout blocks.

End with a one-paragraph plain-English summary of what the model has learned and what will change next time.

---

## Example calibration narrative

> "After 12 predictions, D2 (positioning/sentiment) is the most miscalibrated dimension. Low short interest has been a weak signal — stocks with <3% SI went up after earnings 6 out of 7 times regardless of the bearish D2 score. Adding +14 to D2 in future setups where SI < 3%. D3 (peer read-throughs) has been mildly over-optimistic — peer beats translated to Uber beats only 3 of 5 times. Applying -8 to D3 going forward. All other dimensions are within acceptable calibration range. Confidence tiers are well-calibrated at Low and Medium; High confidence calls are 2/2 — too small a sample to draw conclusions."

---

## When not to calibrate

- Fewer than 5 closed records total → tell Nik how many more are needed
- A dimension has fewer than 3 records in both the high-score and low-score group → skip that dimension, mark as "insufficient data"
- All predictions are the same direction (e.g., all "Up") → cannot compute directional bias check, skip it
