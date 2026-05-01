# Pre-Earnings Scorecard — Scoring Dimensions

Each dimension scored 0–100. Higher = more favorable for the stock to move up post-earnings.

---

## Calibration philosophy

A score of 50 is neutral — the dimension neither helps nor hurts the setup. Most setups will cluster between 30 and 70. Scores above 80 or below 20 require specific justification. A score of 100 means this dimension is as favorable as it could possibly be. A score of 0 means this dimension is a structural headwind regardless of the actual result.

**The composite score tells you the probability the stock moves in your favor — not the probability the company beats.** A stock that is 100% certain to beat can still have a 30/100 setup score if it is priced for perfection.

---

## Dimension 1: Expectations Bar (25%)

**Core question:** How high is the bar the company needs to clear for the stock to move up?

### Step 1 — Implied move calibration

The options market's implied move is the single best proxy for where the bar is set. It reflects the collective wisdom of all market participants about the expected magnitude of the post-earnings reaction.

| Implied move vs. historical avg move | Score | Interpretation |
|--------------------------------------|-------|---------------|
| Implied move significantly below historical avg (>30% below) | 80–95 | Bar is low — easier to surprise |
| Implied move modestly below historical avg (10–30% below) | 65–79 | Slightly low bar |
| Implied move roughly in line with historical avg (±10%) | 45–64 | Neutral — market priced normally |
| Implied move modestly above historical avg (10–30% above) | 30–44 | Slightly elevated bar |
| Implied move significantly above historical avg (>30% above) | 10–29 | Bar is very high — hard to surprise |

If historical avg move is unavailable, use the implied move alone:
- Implied move <5%: likely low bar → 65–80
- Implied move 5–10%: moderate bar → 45–64
- Implied move 10–15%: elevated bar → 30–44
- Implied move >15%: very high bar → 10–29

### Step 2 — Whisper vs. consensus gap

| Whisper vs. consensus EPS | Score adjustment |
|--------------------------|-----------------|
| Whisper significantly above consensus (>10%) | –15 (bar even higher than it appears) |
| Whisper modestly above consensus (5–10%) | –8 |
| Whisper roughly in line (±5%) | 0 |
| Whisper below consensus | +8 (bar lower than it appears) |

### Step 3 — Valuation premium vs. sector

| Forward P/E vs. sector median | Score adjustment |
|------------------------------|-----------------|
| >50% premium to sector | –15 (priced for perfection) |
| 20–50% premium | –8 |
| Within 20% of sector | 0 |
| Discount to sector | +8 |

### Step 4 — YTD run vs. sector ETF

| Stock YTD vs. sector ETF YTD | Score adjustment |
|-----------------------------|-----------------|
| Outperforming sector by >50ppt | –20 (most priced in) |
| Outperforming by 20–50ppt | –12 |
| Outperforming by 0–20ppt | –5 |
| In line with sector (±5ppt) | 0 |
| Underperforming sector | +8 to +20 (less priced in) |

**D1 final score** = implied move base score + whisper adjustment + valuation adjustment + YTD adjustment. Cap 0–100.

---

## Dimension 2: Positioning & Sentiment (15%)

**Core question:** Who is positioned in the stock and what are they expecting? Crowded longs are vulnerable to selling on inline results. Heavy shorts are fuel for upside on any beat.

### Short interest

| Short interest as % of float | Score |
|-----------------------------|-------|
| >20% short | 85–95 (major squeeze fuel) |
| 10–20% short | 65–84 |
| 5–10% short | 45–64 |
| 2–5% short | 30–44 |
| <2% short | 15–29 (no squeeze fuel, crowded long) |

### Analyst sentiment trend (last 30 days)

| Recent analyst activity | Score adjustment |
|------------------------|-----------------|
| 3+ upgrades or price target raises | –10 (bar raised, expectations high) |
| 1–2 upgrades or raises | –5 |
| Neutral — no changes | 0 |
| 1–2 downgrades or cuts | +5 (sentiment low, easier to surprise) |
| 3+ downgrades or cuts | +12 |

### Options flow (calls vs. puts ratio pre-earnings)

| Put/call ratio vs. typical | Score adjustment |
|---------------------------|-----------------|
| Heavily call-skewed (bulls crowded) | –8 |
| Slightly call-skewed | –3 |
| Neutral | 0 |
| Slightly put-skewed | +5 |
| Heavily put-skewed (bears crowded) | +12 (sentiment very bearish = easier to surprise) |

**D2 final score** = short interest base + analyst adjustment + options adjustment. Cap 0–100.

---

## Dimension 3: Peer Read-Throughs (15%)

**Core question:** What have comparable companies already told the market about the conditions this company operates in?

### Step 1 — Peer beat/miss rate this cycle

| Peer results | Score |
|-------------|-------|
| All peers beat, stocks up — strong sector tailwind | 75–90 |
| Most peers beat, mixed stock reactions | 55–74 |
| Mixed peer results | 40–54 |
| Most peers missed or disappointed | 20–39 |
| All peers missed — sector-wide headwind | 5–19 |

### Step 2 — Peer commentary relevance

| Peer commentary direction | Score adjustment |
|--------------------------|-----------------|
| Peer explicitly called out strength in this company's key segment | +15 |
| Peer commentary was positive for this company's segment | +8 |
| Peer commentary was neutral or unrelated | 0 |
| Peer commentary raised concerns about this company's segment | –10 |
| Peer explicitly flagged weakness in this company's key market | –18 |

### Step 3 — Peer stock reactions (tells you if good news is priced)

| How did peer stocks react to their beats/misses | Score adjustment |
|------------------------------------------------|-----------------|
| Peers beat AND stocks went up strongly — sector rewarding beats | +10 |
| Peers beat but stocks went flat/down — beats already priced in sector-wide | –12 |
| Peers missed and stocks dropped — sector punishing misses | 0 (neutral for this company) |
| Peers missed but stocks went up — low bar set sector-wide | +15 |

**D3 final score** = peer beat rate base + commentary adjustment + stock reaction adjustment. Cap 0–100.

---

## Dimension 4: Sandbagging Profile (15%)

**Core question:** Does this management team consistently guide conservatively? If so, the street's consensus is almost certainly too low, and the question is just how much they beat by.

### Step 1 — Historical beat rate (last 4 quarters)

| Revenue beat rate | EPS beat rate | Base score |
|------------------|---------------|-----------|
| 4/4 | 4/4 | 75–90 |
| 4/4 | 3/4 | 65–74 |
| 3/4 | 3/4 | 55–64 |
| 3/4 | 2/4 | 45–54 |
| 2/4 | 2/4 | 35–44 |
| Mixed/unknown | Mixed | 40–50 |
| 1/4 or worse | 1/4 or worse | 15–34 |

### Step 2 — Average beat magnitude

| Avg EPS beat % (last 4Q) | Score adjustment |
|--------------------------|-----------------|
| >20% average beat | +10 (heavy sandbagging, consensus very beatable) |
| 10–20% average beat | +5 |
| 5–10% average beat | 0 |
| 0–5% average beat | –5 (barely beats, bar is set accurately) |
| History of misses | –15 |

### Step 3 — Guidance trend this quarter

| Guidance revisions in last 30 days | Score adjustment |
|-----------------------------------|-----------------|
| Company raised guidance mid-quarter | +12 |
| Analyst estimates revised up >5% in last 30 days | –8 (bar raised) |
| Analyst estimates revised up 0–5% | –3 |
| Estimates stable | 0 |
| Analyst estimates revised down | +8 (bar lowered) |

**D4 final score** = historical beat rate base + avg magnitude adjustment + guidance trend adjustment. Cap 0–100.

---

## Dimension 5: Technical Setup (15%)

**Core question:** Is the stock entering earnings at a technically favorable level — or is it stretched, overbought, or sitting at resistance?

### Price position relative to 52-week range

| Position | Score |
|---------|-------|
| Within 5% of 52-week low | 80–92 (maximum fuel for upside surprise) |
| 10–25% off 52-week low | 65–79 |
| Mid-range (25–75% of 52W range) | 45–64 |
| 75–90% of 52W range (near highs) | 30–44 |
| Within 5% of 52-week high | 15–29 (little room to run) |
| At all-time high | 10–20 |

### Moving average alignment

| Price vs. key MAs | Score adjustment |
|------------------|-----------------|
| Above both 20d and 50d MAs with MAs rising | –5 (extended, momentum already captured) |
| Above 20d, below 50d — recovering | +8 |
| Below both MAs — beaten down | +12 |
| Earnings gap fill setup (prior gap nearby) | +8 |

### Volume trend into earnings

| Volume trend (last 5 sessions) | Score adjustment |
|-------------------------------|-----------------|
| Volume increasing — accumulation | +5 |
| Volume flat | 0 |
| Volume declining — distribution | –8 |

### Key level proximity

| Price vs. nearest key level | Score adjustment |
|---------------------------|-----------------|
| Sitting on strong support (favorable for long) | +10 |
| Near strong resistance (headwind for long) | –10 |
| In open air — no nearby key levels | 0 |

**D5 final score** = 52W position base + MA adjustment + volume adjustment + key level adjustment. Cap 0–100.

---

## Dimension 6: Macro Overlay (5%)

**Core question:** Is the macro environment a tailwind, headwind, or neutral for this company's earnings reaction?

| Macro condition | Score |
|----------------|-------|
| Strong sector tailwind active (AI capex, rate cuts, etc.) | 70–85 |
| Mild tailwind | 55–69 |
| Neutral macro | 45–54 |
| Mild headwind (tariffs, rate uncertainty) | 30–44 |
| Active sector headwind (rate hikes into financial, tariffs into consumer) | 10–29 |

**Additional adjustments:**
- Major macro event in same week (Fed meeting, CPI print, geopolitical) that could overshadow earnings: –15
- Company recently pre-announced / lowered guidance: –20
- Company recently pre-announced upside: +15

**D6 final score** = macro condition base + adjustments. Cap 0–100.

---

## Dimension 7: Catalyst Inventory (10%)

**Core question:** Is there a specific piece of new information that could emerge on the call that is NOT currently priced in? Unknown unknowns create the biggest moves.

### Known catalyst potential

Score 0–100 based on the inventory of plausible unpriced catalysts:

| Catalyst inventory | Score |
|------------------|-------|
| Multiple high-quality unpriced catalysts (new product, new market, new customer, business model change) | 75–95 |
| One clear unpriced catalyst | 55–74 |
| Possible catalyst but uncertain | 40–54 |
| No obvious unpriced catalysts — quarter likely confirms existing thesis only | 20–39 |
| All catalysts already widely known and priced | 5–19 |

### Surprise direction asymmetry

If the primary unpriced catalyst is positive (e.g., new customer win, M&A, buyback): +0 to score (already reflected above)
If the primary unpriced risk is negative (e.g., regulatory action, loss of major customer): apply as an explicit bearish risk note — do not lower D7, but flag it prominently in the scorecard prose.

**D7 final score** = catalyst inventory score. Cap 0–100.

---

## Composite Calculation

**Favorability Score = (D1×0.25) + (D2×0.15) + (D3×0.15) + (D4×0.15) + (D5×0.15) + (D6×0.05) + (D7×0.10)**

| Score | Interpretation | Default directional lean |
|-------|---------------|------------------------|
| 75–100 | Highly favorable | Up — High confidence |
| 65–74 | Favorable | Up — Medium confidence |
| 55–64 | Slightly favorable | Up — Low confidence |
| 45–54 | Neutral | Neutral |
| 35–44 | Slightly unfavorable | Down — Low confidence |
| 25–34 | Unfavorable | Down — Medium confidence |
| 0–24 | Highly unfavorable | Down — High confidence |

### Confidence override rules

Even if the composite score suggests a direction, downgrade confidence to Low or Neutral if:
- D1 and D2 are pointing in opposite directions (expectations vs. positioning conflict)
- Implied move is >20% (high uncertainty — outcome too binary)
- Major macro event same week that could overshadow earnings
- Company is in first year as public company (limited sandbagging history)

Upgrade confidence to High only if:
- At least 5 of 7 dimensions agree on direction
- D1 (expectations) and D4 (sandbagging) both strongly favor the same direction
- Technical setup aligns with fundamental setup

---

## Calibrated Examples

| Setup | D1 | D2 | D3 | D4 | D5 | D6 | D7 | Score | Call |
|-------|----|----|----|----|----|----|----|----|------|
| SNDK Q3 FY26 (pre-print) | 15 | 30 | 72 | 65 | 28 | 72 | 80 | 45 | Neutral |
| Reddit Q1 2026 (pre-print) | 68 | 62 | 65 | 72 | 55 | 58 | 70 | 65 | Up — Medium |
| Stock down 40% YTD, heavy short interest, low bar | 82 | 85 | 55 | 60 | 75 | 50 | 55 | 72 | Up — High |
| Stock up 300% YTD, low short interest, at all-time high | 18 | 22 | 55 | 65 | 18 | 55 | 45 | 35 | Down — Medium |
