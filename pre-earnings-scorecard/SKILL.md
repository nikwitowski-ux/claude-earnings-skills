---
name: pre-earnings-scorecard
description: Run a pre-earnings setup analysis before a company reports earnings. Use this skill whenever Nik wants to analyze a stock before its earnings report, asks "should I buy before earnings", "what's the setup for X earnings", "is X a good trade into earnings", "what does the pre-earnings setup look like for X", or any time a ticker is mentioned alongside an upcoming earnings date. Also trigger when Nik wants to know if a stock will go up or down after earnings, wants a favorability read, or asks about trading earnings. Always trigger this skill before any earnings event discussion — even if the earnings are same-day. The output is a directional conviction call (Up / Down / Neutral with % confidence), a specific trade structure, and entry/target/stop levels. This is not a post-earnings analysis — use the earnings-analyzer skill for that.
---

# Pre-Earnings Scorecard

A world-class analyst framework for evaluating whether a stock is set up to move favorably after an earnings report — independent of whether the company beats or misses. The core insight: the stock trades on the delta between what was priced in and what was delivered, not on the absolute quality of the quarter.

## Core principle

A great quarter does not guarantee an up move. A bad quarter does not guarantee a down move. The setup — expectations, positioning, peer context, technical levels — determines the stock's reaction as much as the actual results. This scorecard quantifies the setup so you can make a conviction call in seconds.

---

## Reference files — read before scoring

- `references/scoring-dimensions.md` — Full quantitative framework for all 7 dimensions. Read before scoring every setup.
- `references/visualization-template.md` — Widget layout, CSS, component rules. Read before building every scorecard.
- `references/trade-structure-guide.md` — How to construct entry/target/stop levels for each setup type.

---

## The workflow

### Step 1: Gather data (all required before scoring)

Fetch the following. Do not ask Nik to provide these — go get them.

**Expectations bar:**
- Current consensus EPS and revenue estimates
- Whisper number (check options-implied move as proxy if whisper unavailable)
- Options implied move % (from options chain or financial data source)
- Forward P/E vs. sector median P/E

**Positioning & sentiment:**
- Short interest as % of float
- YTD return vs. sector ETF YTD return
- Recent analyst rating changes (last 30 days)

**Peer read-throughs:**
- Which comparable companies have already reported this cycle?
- Did they beat or miss? How did their stocks react?
- What does that imply for this company's key metrics?

**Sandbagging profile:**
- Last 4 quarters: actual EPS vs. guidance midpoint (revenue and EPS)
- Average beat magnitude
- Pattern: genuine outperformance or sandbagging?

**Technical setup:**
- Current price vs. 52-week high and low
- Price vs. 20-day and 50-day moving averages
- Volume trend into earnings (expanding or contracting)
- Key support and resistance levels nearest to current price

**Macro overlay:**
- Active sector tailwinds or headwinds
- Rate/tariff sensitivity
- Any macro event in the same week that could dominate

**Catalyst inventory:**
- What new information could the call introduce that is NOT in the current price?
- Any known unknowns: new product, customer win, guidance methodology change, leadership change

---

### Step 2: Score the seven dimensions

Read `references/scoring-dimensions.md` in full before scoring. Each dimension scored 0–100.

| # | Dimension | Weight |
|---|-----------|--------|
| 1 | Expectations bar | 25% |
| 2 | Positioning & sentiment | 15% |
| 3 | Peer read-throughs | 15% |
| 4 | Sandbagging profile | 15% |
| 5 | Technical setup | 15% |
| 6 | Macro overlay | 5% |
| 7 | Catalyst inventory | 10% |

**Favorability Score = weighted composite of all 7 dimensions**

Score interpretation:
- 75–100: Highly favorable setup — stock likely to move up on any beat, limited downside on inline
- 55–74: Moderately favorable — beat likely needed to move it, inline probably flat
- 45–54: Neutral — coin flip, reaction will depend entirely on the actual result
- 25–44: Moderately unfavorable — needs a big beat to move up, high downside on miss or inline
- 0–24: Highly unfavorable — priced for perfection, stock likely down even on beat

---

### Step 3: Build the directional conviction call

Three outputs required:

**1. Direction + confidence**
- Up / Down / Neutral
- Confidence: Low (40–55%) / Medium (55–70%) / High (70%+)
- One sentence stating the primary driver of the call

**2. Trade structure**
Read `references/trade-structure-guide.md`. Construct the specific trade based on the favorability score and direction. Options:
- Buy into earnings (hold through report)
- Buy the reaction (wait for post-earnings move, enter after)
- Sell into strength pre-earnings (take profit before report)
- Fade the move (enter against the initial reaction)
- Avoid — setup too uncertain, risk/reward not favorable

**3. Risk levels**
- Entry: specific price or condition
- Target: specific price with timeframe
- Stop: specific price or condition that invalidates the thesis

---

### Step 4: Build the scorecard widget

Read `references/visualization-template.md` before building.

Widget section order:
1. Ticker / earnings date / current price header
2. Favorability score — large number, colored by band, one-line interpretation
3. Directional conviction call — Up/Down/Neutral badge + confidence %
4. Seven dimension score bars — horizontal bars, label + score + one-line rationale each
5. Key data cards — implied move, short interest, YTD vs sector, sandbagging avg
6. Peer read-through summary — 2–3 bullet points on what peers signaled
7. Trade structure block — direction, entry, target, stop, structure type
8. Catalyst inventory — what could surprise in either direction

Save record to persistent storage after building:
```javascript
await saveRecord(ticker, earningsDate, { favorability_score, direction, confidence, trade_structure });
```

---

### Step 5: Post-scorecard prose (200–300 words)

1. The single biggest factor driving the call
2. The single biggest risk to the call being wrong
3. What would change the conviction from the current direction

---

## Tone rules

Same as earnings-analyzer: lead with the verdict, no weasel words, give numbers for probabilities, end with the actual call. This is a trading tool — be direct.

## What NOT to do

- Never conflate "great company" with "good trade into earnings" — they are different questions
- Never skip the implied move calculation — it anchors the entire expectations bar
- Never give a High confidence call when short interest + YTD run + positioning are all pointing the same direction (crowded trades unwind fast)
- Never ignore peer read-throughs — they are the most underrated input
- Never provide a trade structure without explicit entry, target, and stop levels
