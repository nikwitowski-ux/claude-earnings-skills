# Pre-Earnings Scorecard — Trade Structure Guide

How to construct specific trade recommendations based on the favorability score and directional call. Every trade structure requires explicit entry, target, and stop levels — no exceptions.

---

## Core principle

The trade structure is not just a direction. It tells Nik exactly how to express the view, when to get in, where to get out if right, and where to get out if wrong. A directional call without levels is an opinion. A directional call with levels is a trade.

---

## The six trade structures

### 1. Buy into earnings (hold through report)
**When to use:** Favorability score 65+, Up direction, Medium or High confidence
**Profile:** You believe the setup is favorable enough that the expected value of holding through the report is positive. You're willing to accept gap risk.

**Entry:** Current price or limit below (specify)
**Target:** Current price + (implied move × 1.5) — you're betting on a larger-than-expected move
**Stop:** Current price – (implied move × 0.75) — you exit if it gaps down more than 75% of the implied move

**Example:**
- Stock at $150, implied move 8% ($12)
- Entry: $150
- Target: $168 (+12%, 1.5× implied)
- Stop: $141 (–6%, 0.75× implied downside)

---

### 2. Buy the reaction (wait for post-earnings move, enter after)
**When to use:** Favorability score 55–74, Up direction, Low or Medium confidence — OR — when you expect volatility but are unsure of direction
**Profile:** You believe the stock will go up eventually but want to see the reaction first before committing. You sacrifice the initial pop but avoid the binary gap risk.

**Entry:** Specify the condition — e.g., "if stock opens down >5%, buy at market open" or "if stock stabilizes within 2% of close within first 30 min, enter"
**Target:** Prior resistance level or a specific % move from entry
**Stop:** Below the post-earnings low of the first session

**Example:**
- Stock at $150, you expect up but want to wait
- Entry condition: If opens flat to down (–3% to +2%), buy within first 30 minutes
- Target: $165 (+10% from entry)
- Stop: Below first-hour low (approximately –4% from entry)

---

### 3. Sell into strength pre-earnings (take profit before report)
**When to use:** Favorability score 25–44, Down or Neutral direction — OR — stock already up large YTD and you have an existing position
**Profile:** You own the stock or are considering buying it but the setup is unfavorable. Better to take/avoid the trade before the binary event than risk a large gap down.

**Action:** Reduce or close position at current price before earnings
**Re-entry trigger:** Specify the condition under which you'd buy back — typically a post-earnings pullback to a key support level
**Re-entry target and stop:** Same as Buy the Reaction structure above

**Example:**
- You own stock at $150, up 40% from cost basis, setup score is 32
- Action: Sell at current price (~$150) before earnings
- Re-entry: If stock drops to $130 support on bad reaction, re-enter
- Re-entry target: $155, stop: $124

---

### 4. Fade the move (enter against the initial reaction)
**When to use:** Favorability score is highly divergent from initial post-earnings reaction — e.g., stock drops 10% on a beat, or stock rips 15% on weak guidance
**Profile:** You believe the market is overreacting to the headline and the initial move will partially reverse. This is highest-risk structure — do not use without high conviction on the overreaction.

**Entry:** Wait for the initial move to exhaust (typically 30–60 minutes after open). Enter when momentum stalls.
**Target:** 50–60% retracement of the initial gap move
**Stop:** Extension of the initial move by 30% (if it keeps going, you're wrong)

**Example:**
- Stock gaps down 12% on good quarter (overreaction)
- Wait for first 45 minutes
- Entry: At first sign of stabilization
- Target: 50% retracement of gap (recover 6% of the 12% drop)
- Stop: Gap extends to –16%

---

### 5. Straddle / don't pick a direction
**When to use:** Favorability score 45–54 (neutral), OR implied move >20%, OR D1 and D2 strongly conflict
**Profile:** The setup is genuinely uncertain. Rather than forcing a directional call, acknowledge the binary risk. If expressing a trade, a straddle (buy both call and put) captures large moves in either direction.

**Note:** This is the honest call when the setup is neutral. Do not force a direction when the score doesn't support one.

**If using options straddle:**
- Entry: Current at-the-money straddle price
- Profit condition: Stock moves > straddle cost in either direction
- Loss condition: Stock stays within implied move range (theta decay)

---

### 6. Avoid — no trade
**When to use:** Implied move >25% (too binary), conflicting signals across all dimensions, first earnings as public company with no track record, or macro event same week that dominates
**Profile:** The risk/reward is not favorable regardless of direction. The honest call is to sit out.

---

## Stop loss rules — non-negotiable

Every trade structure includes a stop. The stop is not optional. Rules:

1. **Never use a mental stop.** The stop level must be explicitly stated.
2. **Size stops to implied move.** For binary earnings trades, stops should be expressed as a multiple of the implied move, not as an arbitrary % from entry.
3. **Gap risk acknowledgment.** For Buy into earnings structures, explicitly note: "Gap risk is present — stock can open beyond the stop level. Position size accordingly."
4. **Stop on thesis invalidation, not on price alone.** Where possible, state the condition that invalidates the thesis (e.g., "if guidance is cut, exit regardless of price") in addition to the price stop.

---

## Position sizing guidance

For earnings trades specifically:
- **High confidence (70%+):** Normal position size
- **Medium confidence (55–70%):** Half normal position size
- **Low confidence (40–55%):** Quarter size or options only (defined risk)
- **Neutral / Avoid:** No position

Gap risk modifier: If implied move is >10%, reduce position size by 25% regardless of confidence level. You cannot control where it opens.

---

## Trade structure summary table

| Favorability score | Direction | Confidence | Recommended structure |
|-------------------|-----------|-----------|----------------------|
| 75–100 | Up | High | Buy into earnings |
| 65–74 | Up | Medium | Buy into earnings (half size) or Buy the reaction |
| 55–64 | Up | Low | Buy the reaction only |
| 45–54 | Neutral | — | Straddle or Avoid |
| 35–44 | Down | Low | Sell into strength / Avoid new long |
| 25–34 | Down | Medium | Sell into strength, consider short via puts |
| 0–24 | Down | High | Short / buy puts, or aggressive sell into strength |

---

## Price level construction

### Target levels
Priority order:
1. Prior earnings gap fill level
2. Key round number or psychological level
3. Prior swing high/low
4. Measured move from the implied move (entry ± implied move × multiplier)

### Stop levels
Priority order:
1. Below/above key support/resistance
2. Prior day low/high
3. A specific % of implied move beyond entry (as described per structure above)

Always state the stop level as a specific price, not just a % — e.g., "$141" not "–6%".
