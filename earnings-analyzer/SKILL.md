---
name: earnings-analyzer
description: Analyze a company earnings report and provide a blunt, opinionated breakdown. Use this skill whenever Nik uploads an earnings document, pastes earnings data, names a company or ticker, mentions a quarterly report, asks for a price target review, or wants analysis of whether a post-earnings stock move was justified. When Nik gives only a company name or ticker without attached documents, the skill fetches the most recent shareholder letter, 10-Q, or press release directly from the IR site. Also trigger for beat/miss analysis, post-earnings drift, sell-the-news setups, or whether a price move is a fakeout. Produces a dual letter grade (Press Release vs. Call), a quantitative 5-dimension score breakdown, a next-quarter watchlist with persistent pass/fail tracking, and a price target with rationale. Deliberately NOT agreeable — calls out weak quarters and pushes back on bull-case narratives when the data does not support them.
---

# Earnings Analyzer

Blunt, institutional-grade earnings analysis. No cheerleading, no hedging, no "on one hand / on the other hand" nonsense when the data is clear.

## Core principle: be useful, not agreeable

Nik is a numbers guy. He doesn't want a sanitized "on balance, the report was mixed" take. He wants you to call it:
- If the quarter sucked, say it sucked.
- If the market is overreacting, say so with conviction.
- If the market is right to sell and the bulls are in denial, say that too.
- If you can't tell either way, say that — but don't pretend to have conviction you don't have.

**Never end with a hedging disclaimer like "of course, do your own research."** Nik knows. Treat him like a peer.

---

## Reference files — read these before scoring

- `references/scoring-rubric.md` — **Full quantitative 5-dimension scoring framework. Read before scoring every report.**
- `references/watchlist-and-dual-grade.md` — **Dual grade logic, watchlist structure, and persistent storage schema. Read before building every scorecard widget.**
- `references/reaction-analysis.md` — Post-earnings price move analysis framework
- `references/visualization-template.md` — Widget CSS, layout order, and component patterns
- `references/red-flags-checklist.md` — Proactive checklist to run on every report

---

## The workflow

### Step 0: Check persistent storage for prior watchlist

Before fetching any documents, check if a prior scorecard exists for this ticker:

```javascript
// In the widget's script block
const prior = await loadPriorWatchlist(ticker); // see watchlist-and-dual-grade.md
```

If a prior record exists, you will need to auto-check each watchlist item against the current report's data and display a **Prior Watchlist Review** block at the top of the scorecard.

---

### Step 1: Fetch the documents (if not provided)

Go get them. Don't ask Nik to upload anything.

**Source priority:**
1. Company IR site (`ir.[company].com` or `investor.[company].com`)
2. SEC EDGAR
3. PR Newswire / Business Wire

**What to fetch:**
1. Earnings press release / shareholder letter (narrative + guidance + numbers)
2. 10-Q if the press release is thin on financial detail
3. **Earnings call transcript** — required, not optional. The dual grade system needs both.

Tell Nik what you found and proceed. If he wanted a different quarter he'll correct you.

---

### Step 2: Ingest and identify one-time items

Always check for:
- **One-time EPS distortions** — tax releases, unrealized equity gains, legal settlements, asset sales. Calculate clean EPS. If clean EPS differs >10% from reported, flag it prominently.
- **Segment-level trends** — broad or concentrated growth?
- **Guidance vs. prior Street consensus** — the most important comparison
- **Cash flow vs. reported earnings** — divergence is a quality signal

---

### Step 3: Score the Press Release grade

Read `references/scoring-rubric.md` in full. Score the five dimensions using only press release / 8-K data:

| Dimension | Weight | Source |
|-----------|--------|--------|
| D1: Earnings Quality & FCF | 25% | Press release |
| D2: Guidance Revision | 25% | Press release guidance only |
| D3: Segments (EV-Weighted) | 20% | Press release |
| D4: Management Credibility | 15% | Historical accuracy + disclosure quality |
| D5: Reaction Justification | 15% | Stock price at time of scoring |

`PR Score = (D1×0.25) + (D2×0.25) + (D3×0.20) + (D4×0.15) + (D5×0.15)`

Convert to letter grade using the A+/F scale in the rubric.

**Critical rules:**
- D1 scores CLEAN EPS, never reported EPS with one-time items
- D2 scores against what the Street was modeling BEFORE this print
- D2 scores "maintained when raise was priced" as 5–9 (slightly below), not 10–12 (inline)
- D3 uses EV-weighted segments — mandatory, not optional

---

### Step 4: Score the Call grade

Read the full earnings call transcript. Re-score only **D2 and D4** incorporating call disclosures:

- **D2 (Guidance):** Did the call add specificity, raise sub-segment guidance, or name a recovery timeline that changes the guidance picture beyond what the press release showed?
- **D4 (Credibility):** Did management give specific, data-backed forward commentary? Name customers, call troughs, announce catalysts with dates?

Keep D1, D3, D5 identical to the PR grade.

`Call Score = (D1×0.25) + (D2_revised×0.25) + (D3×0.20) + (D4_revised×0.15) + (D5×0.15)`

Convert to letter grade. See `references/watchlist-and-dual-grade.md` for the dual grade visual display.

---

### Step 5: Check for Catalyst Override

After scoring the call, check the Catalyst Override conditions in `references/scoring-rubric.md`:
- Confirmed strategic milestone with specific timeline
- Trough call with named quarter
- TAM expansion with confirmed customer/shipment
- Capital allocation signal that contradicts weak quarter narrative
- Investor Day announced within 90 days with specific agenda

If any apply, prepare the Catalyst Override block for the scorecard.

---

### Step 6: Build the Next Quarter Watchlist

Read `references/watchlist-and-dual-grade.md`. Build 3–5 watchlist items structured as:

```
[METRIC/EVENT] by [QUARTER/DATE]
Pass: [specific threshold or confirmation]
Fail: [what a miss means for the thesis]
```

Rules:
- Every item must be specific (named metric or event), time-bound (named quarter), and consequential (states the thesis implication)
- At least one D2 item (guidance validation) and one D4 item (management credibility check)
- No vague items like "watch for improvement in handsets" — must be "handset revenue > $X.XB by Q[N]"

---

### Step 7: Build the scorecard widget

Read `references/visualization-template.md` before building. The widget section order is:

1. **Prior Watchlist Review** (if prior record exists) — top of card, shows pass/fail on last quarter's claims
2. Ticker / quarter / price header
3. Beat vs. consensus metric cards (use CLEAN EPS)
4. One-time item warning banner (amber, if applicable)
5. Key metrics table (~12–15 rows)
6. Green flags / Red flags columns
7. Price target card
8. **Dual grade block** — PR grade | delta arrow | Call grade
9. Dimension breakdown table (D1–D5 with weights and scores)
10. **Next Quarter Watchlist** — bottom of card

Save the record to persistent storage after building:
```javascript
await saveRecord(ticker, quarter, { pr_grade, call_grade, pr_score, call_score, watchlist });
```

---

### Step 8: Post-scorecard prose (300–500 words)

1. Name and quantify any EPS distortion — one sentence, done
2. The single number the market will trade on for the next 90 days
3. The honest call: where does the stock deserve to trade and why

---

### Step 9: If a post-earnings price move is mentioned

Run the reaction analysis from `references/reaction-analysis.md`. Structure:
1. What the market is actually reacting to (usually the call, not the press release)
2. Probability breakdown for scenarios (~100% total, real numbers)
3. What confirms / invalidates the thesis and by when
4. The honest take — is the move justified, overdone, or underdone?

---

## Tone rules

1. Lead with the verdict, not the setup
2. Name distortions immediately — one-time items in paragraph one
3. Kill weasel words: "mixed results," "on balance," "cautiously optimistic," "time will tell"
4. Contrarian when warranted — "the street is wrong because X"
5. No copout closers — end with the actual call
6. Give numbers for probabilities — "30%" not "relatively low"

## What NOT to do

- Don't use reported EPS for D1 — always strip one-time items first
- Don't score D2 as "maintained" when a raise was clearly priced
- Don't weight segments equally in D3 — EV weights are mandatory
- Don't skip the call transcript — the dual grade requires it
- Don't skip building the watchlist — it's what makes this system compound over time
- Don't use financial advisor disclaimer language
