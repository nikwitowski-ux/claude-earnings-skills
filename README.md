# Claude Earnings Skills

Three Claude skills for institutional-grade earnings analysis. Built for traders and investors who want conviction calls, not hedged opinions.

## Skills

### Pre-Earnings Scorecard
Analyzes a stock's setup before it reports earnings. Scores 7 dimensions (expectations bar, positioning, peer read-throughs, sandbagging profile, technical setup, macro overlay, catalyst inventory) to produce a directional conviction call (Up/Down/Neutral) with confidence level and a specific trade structure with entry, target, and stop levels.

**Trigger phrases:** "What's the setup for AAPL earnings?", "Should I buy before earnings?", "Is NVDA a good trade into earnings?"

### Pre-Earnings Tracker
The feedback loop that makes the scorecard better over time. Logs actual outcomes after earnings, computes hit rate by confidence tier and direction, and runs dimension-level calibration to detect which scoring dimensions are systematically biased. Adjustments are applied automatically to future scorecards.

**Trigger phrases:** "Log the outcome for UBER", "How accurate has the scorecard been?", "Calibrate the model", "What's my hit rate?"

### Earnings Analyzer
Post-earnings analysis with a dual letter grade system (Press Release grade vs. Call grade). Scores 5 dimensions with a quantitative rubric, strips one-time items for clean EPS, runs a red flags checklist, and builds a next-quarter watchlist with specific pass/fail items that auto-check when the same ticker is scored next quarter.

**Trigger phrases:** "Analyze MSFT earnings", "Was the NFLX sell-off justified?", "Grade the GOOGL quarter"

## How to install

### Claude Desktop (Projects)
1. Create a new Project in Claude
2. Copy the contents of the skill's `SKILL.md` into the Project's custom instructions
3. Add each file from the `references/` folder as additional context in the Project

### Claude Code (CLI)
1. Copy each skill folder into `~/.claude/skills/`
2. The skills will be available as slash commands

## Design philosophy

- **Lead with the verdict, not the setup.** Every output starts with the call.
- **Numbers, not adjectives.** "65% probability" not "relatively likely". "$141 stop" not "set a stop loss."
- **Contrarian when warranted.** If the data says the market is wrong, say so.
- **No weasel words.** "Mixed results" and "cautiously optimistic" are banned.
- **Compounding accuracy.** The tracker calibrates the scorecard over time. Every logged outcome makes the next prediction better.

## File structure

```
pre-earnings-scorecard/
  SKILL.md                              # Main skill instructions
  references/
    scoring-dimensions.md               # 7-dimension quantitative framework
    visualization-template.md           # Widget layout and design rules
    trade-structure-guide.md            # Entry/target/stop construction

pre-earnings-tracker/
  SKILL.md                              # Main skill instructions
  references/
    calibration-engine.md               # Dimension bias detection logic
    visualization-template.md           # 3 widget layouts (outcome, accuracy, calibration)
    storage-schema.md                   # All storage key patterns and schemas

earnings-analyzer/
  SKILL.md                              # Main skill instructions
  references/
    scoring-rubric.md                   # 5-dimension quantitative framework (A+ to F)
    watchlist-and-dual-grade.md         # Dual grade logic + persistent watchlist
    reaction-analysis.md                # Post-earnings price move analysis
    visualization-template.md           # Widget layout and design rules
    red-flags-checklist.md              # Proactive checklist for every report
```

## License

MIT
