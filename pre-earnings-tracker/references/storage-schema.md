# Pre-Earnings Tracker — Storage Schema

All keys live in `window.storage`. The pre-earnings scorecard writes the initial record; this skill fills in the outcome fields and maintains the accuracy log.

---

## Key patterns

### Pre-earnings records (written by scorecard, updated by tracker)

```
pre-earnings:{TICKER}:{YYYYMMDD}
```

Example: `pre-earnings:UBER:20260506`

**Full record schema:**
```json
{
  "ticker": "UBER",
  "earnings_date": "2026-05-06",
  "scored_at": "2026-05-01",
  "closed_at": null,
  "current_price": 74.47,
  "implied_move_pct": 7.5,
  "favorability_score": 52,
  "direction": "Neutral",
  "confidence_pct": 48,
  "confidence_tier": "Low",
  "trade_structure": "Straddle or Avoid",
  "entry": null,
  "target": null,
  "stop": null,
  "d1": 73, "d2": 17, "d3": 35, "d4": 55, "d5": 72, "d6": 17, "d7": 60,
  "outcome": null,
  "actual_move_pct": null,
  "actual_direction": null,
  "actual_eps": null,
  "actual_rev": null,
  "hit": null
}
```

**Fields written by the tracker:**
- `closed_at` — ISO date string when outcome was logged
- `outcome` — Human-readable string, e.g. `"Up 8.2%"` or `"Down 6.1%"`
- `actual_move_pct` — Numeric, signed. Positive = up. E.g. `8.2`, `-6.1`
- `actual_direction` — `"Up"` / `"Down"` / `"Flat"` (use ±2% threshold for Flat)
- `actual_eps` — Actual reported EPS (numeric)
- `actual_rev` — Actual reported revenue in billions (numeric)
- `hit` — Boolean. True if predicted direction matches actual direction.

---

### Latest pointer (written by scorecard)

```
pre-earnings:{TICKER}:latest
```

Value: the full key of the most recent scorecard for that ticker.
Example: `"pre-earnings:UBER:20260506"`

Use this to quickly find the active record for a ticker without knowing the exact date.

---

### Accuracy log (written by tracker)

```
accuracy:log
```

Value: JSON array of closed prediction summaries. Append-only — never remove entries.

```json
[
  {
    "ticker": "UBER",
    "earnings_date": "2026-05-06",
    "scored_at": "2026-05-01",
    "favorability_score": 52,
    "direction": "Neutral",
    "confidence_pct": 48,
    "confidence_tier": "Low",
    "actual_direction": "Down",
    "actual_move_pct": -6.1,
    "hit": false,
    "d1": 73, "d2": 17, "d3": 35, "d4": 55, "d5": 72, "d6": 17, "d7": 60
  }
]
```

---

### Accuracy summary (written by tracker, recomputed on every log)

```
accuracy:summary
```

```json
{
  "total": 12,
  "hits": 8,
  "misses": 4,
  "hit_rate": 0.67,
  "last_updated": "2026-05-07",
  "by_confidence": {
    "Low": { "total": 5, "hits": 2, "hit_rate": 0.40 },
    "Medium": { "total": 5, "hits": 4, "hit_rate": 0.80 },
    "High": { "total": 2, "hits": 2, "hit_rate": 1.00 }
  },
  "by_direction": {
    "Up": { "total": 6, "hits": 4, "hit_rate": 0.67 },
    "Down": { "total": 4, "hits": 3, "hit_rate": 0.75 },
    "Neutral": { "total": 2, "hits": 1, "hit_rate": 0.50 }
  },
  "avg_favorability_on_hit": 68.2,
  "avg_favorability_on_miss": 49.1,
  "recent_5": [true, false, true, true, false]
}
```

---

### Calibration adjustments (written by tracker after calibration report)

```
accuracy:calibration
```

```json
{
  "generated_at": "2026-05-07",
  "records_used": 12,
  "adjustments": {
    "d1": 0,
    "d2": 14,
    "d3": -8,
    "d4": 0,
    "d5": 5,
    "d6": 0,
    "d7": -6
  },
  "notes": {
    "d2": "Overstating bearishness in low-short-interest setups. Adjusted +14.",
    "d3": "Peer read-throughs have been overly optimistic. Adjusted -8.",
    "d7": "Catalyst inventory overstated in AV/tech names. Adjusted -6."
  }
}
```

Positive adjustment = add to raw dimension score before composite calculation.
Negative adjustment = subtract from raw dimension score.
Adjustments are bounded: final adjusted dimension score cannot exceed 100 or go below 0.

---

## Reading and writing patterns

**Reading the latest record for a ticker:**
```javascript
const latestKey = await window.storage.get('pre-earnings:UBER:latest');
if (!latestKey) { /* no record */ }
const record = await window.storage.get(JSON.parse(latestKey.value));
```

**Reading the accuracy log:**
```javascript
let log = [];
try {
  const result = await window.storage.get('accuracy:log');
  log = JSON.parse(result.value);
} catch(e) {
  log = [];
}
```

**Appending to the accuracy log:**
```javascript
log.push(newEntry);
await window.storage.set('accuracy:log', JSON.stringify(log));
```

**Always use try/catch** — storage throws on missing keys, does not return null.
