# Earnings Quality Score — Quantitative Framework with Letter Grades

The score is a **weighted composite of five dimensions**, each scored 0–100, producing a final 0–100 composite that maps to a letter grade (A+ through F).

---

## Calibration philosophy

The target distribution across all earnings reports is approximately:
- **A (85–100):** 10% of quarters — genuinely exceptional
- **B (65–84):** 30% — good to solid
- **C (45–64):** 30% — mixed, one or more dimensions clearly weak
- **D (25–44):** 20% — bad quarter, multiple failures
- **F (0–24):** 10% — disasters, structural breaks, fraud, catastrophic cuts

**50% of quarters should score below 65.** A system where every report lands in the B range is a participation trophy system.

**Score anchoring by condition severity:**

| Score range | Meaning | Apply when |
|-------------|---------|-----------|
| 85–100 | Exceptional — dimension fired perfectly | Beat >7%, guidance raised >4%, strong beats across segments |
| 68–84 | Good — dimension performed well | Beat 2–7%, guidance raised modestly, segment beat 1–5% |
| 52–67 | Acceptable — neither good nor bad | Inline EPS, guidance maintained as expected, segment inline |
| 35–51 | Weak — dimension underperformed | Miss 2–5%, guidance slightly below, segment miss 1–3% |
| 18–34 | Bad — dimension failed meaningfully | Miss 5–10%, material guidance cut, segment miss 5–10% |
| 0–17 | Catastrophic — reserve for genuine disasters | Restatement, guidance withdrawn, CEO gone without successor, segment collapsed |

**The key distinction:** "Disappointing" lives at 38–52. "Bad" lives at 18–37. "Catastrophic" lives at 0–17. Do not conflate them.

---

## The Five Dimensions and Their Weights

| # | Dimension | Weight | What It Measures |
|---|-----------|--------|-----------------|
| 1 | Earnings Quality & FCF Conversion | 30% | Are the reported numbers real cash or accounting noise? |
| 2 | Forward Picture vs. Prior Expectations | 15% | Did the forward outlook improve, hold, or deteriorate? |
| 3 | Segment Beat/Miss (EV-Weighted) | 25% | Did the segments that drive enterprise value beat or miss? |
| 4 | Management Credibility Signal | 15% | Can you trust what they're saying? |
| 5 | Post-Print Reaction Justification | 15% | Is the stock move warranted by what the report actually showed? |

**Final Score = (D1×0.30) + (D2×0.15) + (D3×0.25) + (D4×0.15) + (D5×0.15)**

---

## Letter Grade Scale

| Grade | Score | What It Means |
|-------|-------|---------------|
| A+ | 93–100 | Once-a-year blowout. Beat and massive raise, clean numbers, broad segment strength. |
| A  | 85–92 | Exceptional quarter. Clean beat, guidance raised materially, all major segments on track. |
| A– | 78–84 | Strong with one minor caveat. |
| B+ | 72–77 | Good quarter. Real beats, manageable risks, guidance constructive. |
| B  | 65–71 | Solid. Doing well, outlook fine, something keeps it from great. |
| B– | 58–64 | Mixed. One major dimension soft. |
| C+ | 52–57 | Inline. Beat one metric, missed another, guidance met but didn't exceed. |
| C  | 45–51 | Weak. Two dimensions below expectations. |
| C– | 38–44 | Disappointing. Clear deterioration in at least two areas. |
| D+ | 30–37 | Bad. Guidance cut + segment miss. Bears in control. |
| D  | 22–29 | Very bad. Multiple failures. Credibility under question. |
| D– | 15–21 | Crisis-adjacent. Major guide cut, accounting concerns, key departure. |
| F  | 0–14 | Disaster. Structural break, going-concern, restatement, fraud. |

---

## Dimension 1: Earnings Quality & FCF Conversion (30%)

**Core question:** Strip every non-recurring item. What did the business actually earn, and is cash backing it up?

### Step 1 — Calculate clean EPS
Remove all non-recurring items: tax releases, unrealized equity gains/losses, legal settlements, asset sales, restructuring charges, one-time impairments. Flag with amber warning if clean EPS differs >10% from reported.

Common traps: Google Q1 2026 ($5.11 → $2.76), Qualcomm Q2 FY26 ($6.88 → $2.65), Meta Q1 2026 ($10.44 → $7.31).

### Step 2 — Score clean EPS beat/miss

| Clean EPS vs. consensus | Score | Grade equivalent |
|------------------------|-------|-----------------|
| Beat ≥7% | 85–100 | A |
| Beat 4–7% | 72–84 | B |
| Beat 2–4% | 62–71 | B– |
| Inline (±2%) | 52–61 | C+ |
| Miss 2–5% | 38–51 | C– to C |
| Miss 5–10% | 22–37 | D to D+ |
| Miss >10% | 10–21 | D– |
| Restatement, fraud, going-concern | 0–9 | F |

### Step 3 — FCF adjustment

Demand-backed capex compression is penalized at half-rate versus operational bleeding.

| FCF situation | Adjustment |
|--------------|------------|
| FCF margin expanding YoY | +8 |
| FCF margin stable (±200bps) | 0 |
| FCF compressed 200–400bps, operational | –8 |
| FCF compressed >400bps, operational | –14 |
| FCF compressed 200–400bps, demand-backed capex | –4 |
| FCF compressed >400bps, demand-backed capex | –7 |
| Operating cash diverging materially from net income | –8 additional |

---

## Dimension 2: Forward Picture vs. Prior Expectations (15%)

**Core question:** Did this quarter make the forward outlook better, worse, or unchanged vs. what the market was pricing?

### Step 1 — Classify the guidance profile

| Type | Definition |
|------|-----------|
| **Explicit guider** | Hard numbers every quarter (Microsoft, Qualcomm, Meta, SoFi) |
| **Directional guider** | Commentary on growth/margins/capex, no hard numbers (Alphabet) |
| **Non-guider** | No forward-looking numbers; score on implied estimate revision only |
| **Changed behavior** | Stopping guidance they historically gave = –15 to final D2. Starting = +5. |

### Step 2a — Explicit guiders: score four metrics, average them

| Guidance delta vs. prior consensus | Score | Grade equivalent |
|------------------------------------|-------|-----------------|
| Raised meaningfully (>4% above) | 88–100 | A |
| Raised modestly (2–4% above) | 75–87 | B+ |
| Raised slightly (0–2% above) | 65–74 | B |
| Maintained (±1%, raise not priced) | 58–64 | C+ |
| Maintained when raise was clearly priced | 48–57 | C |
| Slightly below (1–3% miss) | 35–47 | C– to D+ |
| Materially below (3–10% miss) | 20–34 | D |
| Severe miss (>10%) or significant cut | 8–19 | D– |
| Guidance withdrawn or going-concern language | 0–7 | F |

### Step 2b — Directional guiders: score four signals, average them

| Signal | Strong positive | Neutral | Weak/negative | Bad |
|--------|----------------|---------|---------------|-----|
| Implied estimate revision from segments | 82–92 | 52–62 | 35–48 | 18–34 |
| Management commentary direction/specificity | 78–90 | 50–60 | 32–48 | 15–31 |
| Cost/margin trajectory (net of revenue offset) | 72–85 | 50–62 | 32–48 | 15–31 |
| Leading indicators (backlog, bookings, subscribers) | 80–92 | 52–62 | 32–48 | 15–31 |

---

## Dimension 3: Segment Beat/Miss — EV-Weighted (25%)

### Step 1 — Assign EV weights
- High-growth AND high-margin segments: revenue share × 1.4, cap 65%
- High-growth OR high-margin: × 1.2
- Stable: × 1.0
- Declining legacy: × 0.7
- Licensing/IP >60% margin: × 1.2
- Normalize to sum 100%

### Step 2 — Score each segment vs. consensus

| Beat/miss vs. consensus | Score | Grade equivalent |
|------------------------|-------|-----------------|
| Beat >5% | 88–100 | A |
| Beat 3–5% | 75–87 | B+ |
| Beat 1–3% | 65–74 | B |
| Inline (±1%) | 55–64 | C+ |
| Missed 1–3% | 40–54 | C |
| Missed 3–5% | 28–39 | D+ |
| Missed 5–10% | 16–27 | D– |
| Missed >10% or structural decline | 5–15 | F range |
| Segment collapsed or discontinued | 0–4 | F |
| No estimate available | 60 (neutral) |

### Step 3 — Weighted average = dimension score

---

## Dimension 4: Management Credibility Signal (15%)

Score each sub-factor 0–100, weight equally (25% each), then average.

### A — Historical guidance accuracy

| Pattern | Score | Grade equivalent |
|---------|-------|-----------------|
| Genuine outperformance — beats frequently and unpredictably | 85–100 | A |
| Mostly beats, variable magnitude | 70–84 | B |
| Predictable 2–5% beat every quarter (sandbagging) | 50–65 | C+ |
| Mixed — roughly half beats, half inline or miss | 42–52 | C |
| Frequent misses (>30% of recent quarters) | 28–41 | D+ |
| Majority misses in recent quarters | 15–27 | D– |
| Repeated dramatic misses or guidance-related restatements | 0–14 | F |

### B — Disclosure transparency this quarter

| Condition | Score | Grade equivalent |
|-----------|-------|-----------------|
| Added new metrics improving forward visibility | 85–100 | A |
| Maintained all prior disclosures fully | 65–80 | B |
| Reduced detail on a metric without stopping it | 48–62 | C |
| Discontinued a previously reported metric | 32–46 | D+ |
| Changed metric definitions materially | 20–31 | D– |
| Multiple disclosures reduced or stopped simultaneously | 8–19 | F range |

### C — Specificity of forward commentary

| Condition | Score | Grade equivalent |
|-----------|-------|-----------------|
| Quantified timeline + named drivers + cited data | 85–100 | A |
| Specific recovery path with supporting context | 70–84 | B |
| Acknowledged challenges, general recovery framing | 55–68 | C+ |
| General optimism, no supporting data | 40–54 | C |
| Defensive language, no recovery path | 25–38 | D |
| Evasive on direct analyst questions | 10–24 | D– |

### D — Capital allocation signal

| Condition | Score | Grade equivalent |
|-----------|-------|-----------------|
| New buyback + dividend raise (especially in weak quarter) | 85–100 | A |
| Buyback maintained + dividend raised | 70–84 | B |
| Buyback maintained, dividend unchanged | 55–68 | C+ |
| Buyback paused or reduced without explanation | 30–48 | D+ |
| Buyback cancelled entirely | 15–29 | D– |
| Buyback cancelled + dividend cut simultaneously | 0–14 | F |

**Hard adjustments after averaging:**
- CFO departure: –12
- CEO departure without named successor: –20
- Auditor change: –25
- Named executive retirement in a difficult quarter: –8

---

## Dimension 5: Post-Print Reaction Justification (15%)

| Situation | Score | Grade equivalent |
|-----------|-------|-----------------|
| Stock up significantly AND report genuinely justifies it | 82–100 | A |
| Stock flat/up modestly AND report was good — fair pricing | 65–80 | B |
| Stock flat AND mixed report — market correctly neutral | 52–64 | C+ |
| Stock down AND genuinely bad report — market correct | 52–65 | C+ (neutral — market right) |
| Stock down AND report was actually good — market overreacting | 72–88 | B (quality real, better entry) |
| Stock up BUT report doesn't justify it (sandbagged beat, guidance hold when raise priced) | 38–52 | C– |
| Stock up on one-time item beat only, real operations weak | 25–37 | D+ |
| Stock up significantly on clearly manufactured beat | 15–28 | D– |
| Market reaction completely disconnected from fundamentals | 0–14 | F range |

---

## Composite Calculation

**Score = (D1×0.30) + (D2×0.15) + (D3×0.25) + (D4×0.15) + (D5×0.15)**

---

## Calibrated Examples — Today's Reports

| Company | D1 (30%) | D2 (15%) | D3 (25%) | D4 (15%) | D5 (15%) | Score | Grade |
|---------|----------|----------|----------|----------|----------|-------|-------|
| Amazon Q1 2026 | 78 | 80 | 82 | 70 | 70 | **77** | B+ |
| Google Q1 2026 | 70 | 68 | 78 | 72 | 65 | **71** | B |
| Microsoft Q3 FY26 | 72 | 52 | 78 | 66 | 70 | **70** | B |
| Meta Q1 2026 | 78 | 50 | 68 | 60 | 62 | **67** | B |
| SoFi Q1 2026 | 58 | 48 | 68 | 56 | 65 | **61** | B– |
| Qualcomm Q2 FY26 | 60 | 38 | 52 | 60 | 72 | **58** | B– |

**Distribution check — typical real-world examples:**

| Scenario | Approximate score | Grade |
|----------|------------------|-------|
| NVDA Q2 FY24 — massive beat, guidance nearly doubled | 94 | A+ |
| Apple strong beat, raised guidance, all segments | 86 | A |
| Microsoft solid beat, Azure reacceleration, minor guide miss | 70–73 | B |
| Meta beat on ops, capex raised, DAP miss | 66–68 | B |
| SoFi good ops quarter, guidance hold when raise priced | 59–62 | B– |
| Qualcomm cycle trough, guidance cut 8%, data center catalyst | 56–60 | B– |
| Company misses EPS 4%, guides down 5%, key segment weak | 42–48 | C |
| Company misses EPS 8%, guides down 10%, credibility questioned | 28–36 | D+ |
| Fraud alleged, guidance withdrawn, CEO gone | 8–14 | F |

---

## Common Scoring Mistakes

**The most important rule:** Match the grade to the severity. A 5% EPS miss is a C, not a D–. A material guidance cut is a D, not a C. Fraud is an F, not a D. The scale only works if every condition is scored at its honest level.

**D1:** Never score reported EPS — always strip one-time items. FCF compression from demand-backed capex is half-rate penalty.

**D2:** A guidance hold when a raise wasn't priced is C+ (58–64). A hold when a raise was priced is C (48–57). A slight miss is C– to D+ (35–47). Only below 20 for genuine catastrophic cuts or withdrawals.

**D3:** EV-weighting is mandatory. A segment missing 6% scores 22–28 (D range). Disappointing but not catastrophic.

**D4:** Predictable sandbagging scores C+ (~55–65) on sub-A, not failing. A discontinued metric is D+ (32–46). Evasive management is D– (10–24).

**D5:** Stock down on a good quarter = higher D5. Stock up on a manufactured beat = lower D5. Neutral market on mixed results = C+.

---

## Catalyst Override

When the call contains a thesis-changing disclosure not in the press release, display a Catalyst Override block — not baked into the score, but displayed prominently.

**Triggers:** Confirmed strategic milestone with specific timeline, named-quarter trough call, new market with confirmed customer/shipment, capital allocation signal contradicting weak quarter narrative, Investor Day within 90 days with specific agenda.

**Action mapping:**
- Grade C + Catalyst Override = Speculative Buy / Watch
- Grade B + Catalyst Override = Buy with conviction
- Grade F + Catalyst Override = Still avoid
