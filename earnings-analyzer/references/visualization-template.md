# Visualization Template — Earnings Scorecard

Use `visualize:show_widget`. Call `visualize:read_me` with `modules: ["mockup", "data_viz"]` first.

---

## Design philosophy

The scorecard tells a story, not a dashboard. Every section answers the next logical question the reader has. If a section doesn't serve the story, it doesn't get a pixel.

The story structure, in order:
1. **Verdict** — one sentence, the whole report in plain language
2. **Grade strip** — the tension between what was reported and what the call said
3. **EPS warning** (if applicable) — one line, kills the distortion before it misleads
4. **Flags** — three green, three red, one tight line each. Evidence behind the grades.
5. **Key numbers** — three cells, only the ones that change the thesis
6. **The bet** — expected value, scenario bars, the forward question
7. **Watchlist** — what management promised, dated, pass/fail

---

## Section rules

### Verdict line
One sentence. Present tense. Names the tension directly.
- Good: "Ugly quarter. The call just opened a door the market had been waiting for."
- Good: "Clean beat across the board — this is what a real acceleration quarter looks like."
- Bad: "Results were mixed with both positive and negative factors to consider."

### Grade strip
Single integrated element. Two grade badges with an arrow between them.
- PR badge: letter grade (56px), score below, one-sentence reason below that
- Arrow: direction + "Better" / "Same" / "Worse" — colored accordingly
- Call badge: same structure
- The arrow gap IS the thesis — if PR = Call, the call added nothing

Grade colors: A+/A/A– = #1D9E75 · B+/B = #0F6E56 · B– = #BA7517 · C+/C/C– = var(--color-text-primary) · D+/D/D– = #D85A30 · F = #A32D2D

### EPS warning banner
Only render if clean EPS differs >10% from reported GAAP.
Amber background (#FAEEDA), amber text (#633806), one sentence only.
Format: "GAAP EPS of $X.XX includes a $X.XB [item type] — non-recurring. Clean EPS is $X.XX, [YoY direction]."

### Flags — 3 green, 3 red
Two-column grid. Each flag is a pill: colored dot + one tight line of text.
Rules:
- One sentence per flag. No second sentence.
- Every flag must have a number in it.
- No flag can be longer than the width allows — if it wraps to 3 lines, it's too long, rewrite it.
- "Auto hit $1.33B record — $5B+ annualized, $6B+ FY exit guided" is the right length.
- "The automotive segment demonstrated strong performance with record revenues" is not a flag, it's a press release.

### Key numbers — 3 cells only
Pick the three numbers that most directly determine whether the investment thesis is valid or broken. Label, value (colored by direction), delta below.
- For most reports: the core segment (what pays the bills), the growth segment (what the bulls are buying), and the forward signal (guidance, new business, or the key unknown)
- EV weight label where relevant (e.g. "Handsets (45% of EV)")

### The forward section — two distinct parts

Separated by a divider. Labeled **"What analysts expect next"** followed by **"Outcome scenarios over the next 90 days"**. Never label it "The bet you are making tomorrow" — that implies a personal recommendation rather than an analytical view.

**Part 1 — What analysts expect next**
A brief framing line explaining why estimates are moving in the direction they are — and whether that's driven by explicit guidance, directional signals, or implied estimate revision from the segment results. Then three revision cards:
- Next quarter or full-year EPS consensus: was → expected now → direction note
- Key segment growth estimate: was → expected now → why it's moving
- Analyst price targets: range before → expected range after, with a note on the split

For directional guiders (companies that don't give hard numbers), note explicitly that the revision direction is implied from segment results and management commentary — not from a formal guidance number. This section is observational. It is not a personal call.

**Part 2 — Outcome scenarios over the next 90 days**
Three elements:
1. **Expected value headline** — the number left, current price context right (is it above or below expected value?)
2. **Scenario bars** — three scenarios, horizontal bar showing probability width, price target and probability right-aligned
3. **EV math** — the calculation in one line, with a clear statement of what the current price requires

Scenario construction rules:
- Bull: a specific, named trigger that has to happen — not vague optimism
- Base: management delivers on its trough call but the new story stays unconfirmed
- Bear: the trough gets pushed out or the new story falls apart
- Probabilities must sum to 100%. Assign them honestly.
- Expected value = (bull_prob × bull_pt) + (base_prob × base_pt) + (bear_prob × bear_pt)
- The EV math line ends with what the current price requires — e.g. "$181 AH requires the bull case to pay off" — not a recommendation, just the math made explicit

### Watchlist — 3 items max
Labeled "What management promised — check at Q3 earnings" (or equivalent quarter).
Each item: title (bold, 12px), pass/fail on one line below, date right-aligned.
Rules:
- Three items only. If you have five, cut the two least specific ones.
- Every item must be a specific claim management made ON THE CALL, not in the press release.
- Pass and Fail are both stated. No open-ended watchlist items.
- Date is always a specific quarter (Jul '26) or event (Jun 24), never "next quarter."

---

## What to cut

These sections existed in earlier versions and were cut. Do not bring them back:
- Full dimension breakdown table (lives in storage, informs the grades, not on the card)
- Analyst rating distribution (absorbed into the bet section narrative)
- Institutional positioning block (one line in the bet section if relevant)
- Catalyst override block (absorbed into the grade strip call-grade reason)
- Metrics table / chips grid (three key numbers is the limit)
- Price target card (absorbed into the scenario table)

---

## Storage

Save record after widget loads. See `watchlist-and-dual-grade.md` for full schema.

```javascript
const record = {
  ticker, quarter, date,
  pr_grade, call_grade, pr_score, call_score,
  watchlist: [{ id, item, by, pass, fail, status: 'pending' }]
};
async function save() {
  try {
    const k = `earnings:${ticker}:${quarter.replace(/[\s\/]/g,'')}`;
    await window.storage.set(k, JSON.stringify(record));
    await window.storage.set(`earnings:${ticker}:latest`, JSON.stringify(k));
  } catch(e) {}
}
save();
```

---

## Prior watchlist review (when prior record exists)

When `loadPriorWatchlist(ticker)` returns a record, render a compact review block
at the TOP of the card — before the verdict line — showing pass/fail on last quarter's
watchlist items. Keep it tight: one row per item, icon + item text + result.
Green for pass, red for fail, gray for pending/TBD.
A verdict line below: "2/3 delivered · Thesis [CONFIRMED / MIXED / BROKEN]"
If broken: D4 credibility –8pts applied this quarter (note inline).

---

## Abbreviation rules — spell out jargon, not investor vocabulary

The test: would a regular investor who reads financial news recognize this instantly? Common investor vocabulary is fine. Finance-shop shorthand is not.

### Always spell out — not common investor knowledge
| Banned | Use instead |
|--------|-------------|
| DC | data center |
| EV weight / EV wt | share of company value |
| NIM | net interest margin |
| RPO / cRPO | revenue backlog / current revenue backlog |
| CC | constant currency |
| LTM / NTM | trailing 12 months / forward 12 months |
| bps | basis points |
| EBT | pre-tax profit |
| Op profit | operating profit |

### Fine to use — common investor knowledge
| Abbreviation | Why it's fine |
|-------------|---------------|
| YoY | Every investor knows this |
| QoQ | Every investor knows this |
| AH | After hours — universally understood in markets |
| EPS | Universal earnings vocabulary |
| FCF | Free cash flow — standard investor term |
| GAAP / non-GAAP | Universal in earnings context |
| FY / Q1–Q4 | Universal |
| EV (expected value) | Fine when context is clear |
| CEO / CFO / COO | Universal |
| AI / IPO / R&D | Universal |
| EBITDA | Standard investor term |
| TTM | Trailing twelve months — widely understood |
| AWS / Azure / GCP | Named products |

### One firm rule regardless of the above
Never abbreviate a term the first time it appears on a scorecard if there's any chance of ambiguity. DC meaning "data center" versus "District of Columbia" versus "direct current" is the clearest example — always write "data center."
