# Watchlist System & Dual Grade Display

## Overview

Every scorecard has two additions beyond the core grade:

1. **Dual grade** — Press Release grade vs. Call grade shown side by side
2. **Next Quarter Watchlist** — 3–5 specific, time-bounded pass/fail items

These are stored persistently using the artifact storage API so they auto-check when the same ticker is scored next quarter.

---

## Part 1: Dual Grade — Press Release vs. Call

### What each grade represents

**Press Release Grade** — Score the report as if the earnings call never happened. Use only the press release / 8-K / shareholder letter. This grades the reported quarter's financials in isolation: revenue, clean EPS, FCF, segment results, and the written guidance. This is what the business *did*.

**Call Grade** — Re-score D2 (Guidance) and D4 (Management Credibility) after reading the full earnings call transcript. The call can add specificity to guidance, introduce catalysts, name customers, call cycle troughs, or disclose strategic milestones not in the press release. Recalculate only D2 and D4; D1, D3, D5 are fixed from the press release. Recompute the composite. This grades the *investment thesis* after full information.

D1, D3, D5 never change between PR and Call grades — the reported numbers, segment results, and stock price don't change during the call.

### When grades diverge

Most quarters the two grades are identical or within one +/– step. When they diverge meaningfully (more than one full letter step), it signals the call materially changed the investment picture. Display the delta prominently.

| Divergence | What it means |
|-----------|---------------|
| Call > PR by 2+ steps | Call contained material positive disclosures — catalyst, trough call, customer win |
| Call > PR by 1 step | Call added constructive color — recovery timeline, specific data |
| Identical | Call confirmed the press release; no material new information |
| Call < PR by 1 step | Call walked back optimism or added caution not in the release |
| Call < PR by 2+ steps | Management created uncertainty — evasive Q&A, guidance walk-back, surprise departure |

### Visual display

Show as two adjacent grade badges with a directional arrow between them:

```
┌──────────────┐    ┌──────────────┐
│ PRESS RELASE │ →  │     CALL     │
│      D+      │ ↑  │      C       │   ← Qualcomm example
└──────────────┘    └──────────────┘
  What happened       What it means
```

The arrow between them is:
- ↑ green if Call > PR
- → gray if identical
- ↓ coral if Call < PR

Under each badge, one line of context:
- PR badge: "Guidance miss · handsets –13%"
- Call badge: "December shipment confirmed · China trough named"

---

## Part 2: Next Quarter Watchlist

### Purpose

The watchlist translates the call's claims and the thesis's assumptions into specific, observable, pass/fail checkpoints for the NEXT earnings report. Every item must be:

1. **Specific** — a named metric, segment, or event, not a vague theme
2. **Time-bound** — "by [quarter/date]" always included
3. **Consequential** — state what it means if it passes or fails

### Structure of each item

```
[METRIC/EVENT] by [QUARTER/DATE]
Pass: [what confirmation looks like]
Fail: [what a miss means for the thesis]
```

### How many items

- 3 items minimum, 5 maximum
- Prioritize the items that most directly validate or invalidate what the call said
- At least one item must come from D2 (guidance validation) and one from D4 (management credibility)

### Example — Qualcomm Q2 FY26

```
1. Handset revenue sequential growth  by Q3 FY26 (July earnings)
   Pass: QCT handsets > $6.0B — validates China trough call
   Fail: Handsets < $6.0B — trough pushed out, thesis delayed

2. Data center revenue disclosed  by Q3 FY26 (July earnings)
   Pass: Any revenue line for data center/hyperscaler segment
   Fail: No disclosure — treat December shipment as vaporware until Q4

3. Investor Day June 24 — hyperscaler named or second customer disclosed
   Pass: Named customer or signed second engagement confirmed
   Fail: Vague update only — data center narrative loses credibility

4. Automotive exits FY26 above $6B annualized run rate  by Q4 FY26 (Oct)
   Pass: Q4 auto revenue > $1.5B — confirms exit rate guidance
   Fail: < $1.3B — management guidance credibility (D4) takes a hit

5. Non-GAAP EPS recovers toward $2.80+  by Q4 FY26 (Oct)
   Pass: Clean EPS > $2.80 — cycle recovery on track
   Fail: EPS stays below $2.65 — operating leverage story broken
```

---

## Part 3: Persistent Storage

Use the artifact storage API (`window.storage`) to persist watchlist items and prior grades across sessions.

### Storage schema

```javascript
// Key pattern: "earnings:[TICKER]:[QUARTER]"
// e.g., "earnings:QCOM:Q2FY26"

const record = {
  ticker: "QCOM",
  quarter: "Q2 FY26",
  date: "2026-04-29",
  pr_grade: "D+",
  call_grade: "C",
  pr_score: 42,
  call_score: 49,
  watchlist: [
    {
      id: 1,
      item: "Handset revenue sequential growth",
      by: "Q3 FY26 (July earnings)",
      pass: "QCT handsets > $6.0B",
      fail: "Handsets < $6.0B — trough pushed out",
      status: "pending"  // pending | pass | fail
    },
    // ... more items
  ]
}

await window.storage.set("earnings:QCOM:Q2FY26", JSON.stringify(record));
```

### On scorecard load — auto-check prior watchlist

When scoring ANY ticker, the skill must:

1. Search storage for prior records: `await window.storage.list("earnings:[TICKER]:")`
2. If prior records exist, retrieve the most recent one
3. Check each watchlist item against the current report's data
4. Mark each item as `pass`, `fail`, or `pending` (if not yet determinable)
5. Display a **Prior Watchlist Review** block at the TOP of the scorecard, before the beat/miss row

### Prior Watchlist Review block

Show this block prominently at the top when prior data exists:

```
┌──────────────────────────────────────────────────────────┐
│ PRIOR WATCHLIST REVIEW — from [TICKER] [PRIOR QUARTER]   │
├──────────────────────────────────────────────────────────┤
│ ✓ PASS  Handset sequential growth — $X.XB vs $6.0B floor │
│ ✗ FAIL  Data center revenue disclosed — no segment line  │
│ ⏳ TBD   Investor Day outcome — pending June 24           │
│ ✓ PASS  Automotive exits above $6B annualized            │
│ ✗ FAIL  Non-GAAP EPS recovery to $2.80+ — came in $X.XX  │
├──────────────────────────────────────────────────────────┤
│ Watchlist score: 2/4 resolved (1 TBD) · Thesis: MIXED   │
└──────────────────────────────────────────────────────────┘
```

Watchlist verdict line:
- 4–5 pass: "Thesis CONFIRMED — upgrade D4 credibility +5pts this quarter"
- 3 pass: "Thesis MIXED — execution partial"
- 0–2 pass: "Thesis BROKEN — downgrade D4 credibility –8pts this quarter"

The D4 credibility adjustment from prior watchlist outcomes is the only place where prior history directly feeds into the current quarter's score. It rewards management that does what they say.

### Storage key conventions

```
earnings:[TICKER]:[QUARTER]     — full scorecard record
earnings:[TICKER]:latest        — pointer to most recent quarter key
```

Always update the `latest` key when saving a new record.

---

## Part 4: Scorecard Section Order with These Additions

Updated full widget order:

1. **Prior Watchlist Review** (if prior record exists) ← NEW, top of card
2. Ticker / quarter header
3. Beat vs. consensus row (4 metric cards)
4. One-time item warning (amber banner, if applicable)
5. Key metrics table
6. Green flags / Red flags
7. Price target card
8. **Dual grade block** — PR grade | arrow | Call grade ← NEW
9. Score details — dimension breakdown table
10. **Next Quarter Watchlist** ← NEW, bottom of card

---

## Part 5: Implementation in the Widget

The scorecard widget (via `visualize:show_widget`) handles the display. The storage reads/writes happen in the widget's `<script>` block.

### Load pattern

```javascript
async function loadPriorWatchlist(ticker) {
  try {
    const key = `earnings:${ticker}:latest`;
    const ptr = await window.storage.get(key);
    if (!ptr) return null;
    const priorKey = JSON.parse(ptr.value);
    const record = await window.storage.get(priorKey);
    return record ? JSON.parse(record.value) : null;
  } catch (e) {
    return null;
  }
}

async function saveRecord(ticker, quarter, record) {
  const key = `earnings:${ticker}:${quarter.replace(/\s/g,'')}`;
  await window.storage.set(key, JSON.stringify(record));
  await window.storage.set(`earnings:${ticker}:latest`, JSON.stringify(key));
}
```

### Auto-check logic

Pass each watchlist item's `pass` and `fail` conditions through the current report's data. Use simple threshold checks where the metric is numerical. For qualitative items (e.g., "Investor Day names customer"), default to `pending` unless the current report's transcript explicitly addresses it.

```javascript
function checkWatchlistItem(item, currentData) {
  // currentData contains parsed metrics from the current report
  // Return "pass", "fail", or "pending"
  // Simple example:
  if (item.id === 1 && currentData.handset_revenue) {
    return currentData.handset_revenue > 6.0 ? "pass" : "fail";
  }
  return "pending"; // default for qualitative items
}
```

---

## Summary: What This Adds to Every Scorecard

| Element | Where | What it does |
|---------|-------|-------------|
| Prior Watchlist Review | Top of card | Shows pass/fail on last quarter's specific claims |
| PR Grade | Score block | Grades the reported numbers in isolation |
| Call Grade | Score block | Grades after full call transcript — shows thesis delta |
| Next Quarter Watchlist | Bottom of card | 3–5 pass/fail items to check at next earnings |
| D4 credibility adjustment | Scoring | Prior watchlist outcomes feed into current D4 score |

