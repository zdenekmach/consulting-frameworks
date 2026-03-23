# BCG Growth-Share Matrix

**Version:** 1.0.0 | **Purpose:** Portfolio analysis — classify business units/products by market growth and relative market share

Analyze portfolio for: $ARGUMENTS

---

## When to Use

- Portfolio strategy (where to invest, divest, harvest)
- Resource allocation across business units or products
- Product line rationalization
- Strategic planning — balancing growth vs cash generation

---

## Workflow

1. **Define portfolio** — List all business units, product lines, or offerings to analyze
2. **Assess each unit** — Market growth rate + relative market share for each
3. **Plot on matrix** — Classify into Stars, Cash Cows, Question Marks, Dogs
4. **Analyze cash flow dynamics** — Which units generate cash vs consume it?
5. **Determine strategic direction** — Invest, Hold, Harvest, or Divest for each
6. **Check portfolio balance** — Healthy portfolio has all four quadrants represented
7. **Save analysis** — Save to deliverable or project context

---

## The Matrix

```
                    Relative Market Share
                    HIGH              LOW
                ┌─────────────┬─────────────┐
        HIGH    │   STARS     │  QUESTION   │
  Market        │             │   MARKS     │
  Growth        │  High share │  Low share  │
  Rate          │  High growth│  High growth│
                │  → Invest   │  → Invest   │
                │    heavily  │    or exit   │
                ├─────────────┼─────────────┤
        LOW     │  CASH COWS  │   DOGS      │
                │             │             │
                │  High share │  Low share  │
                │  Low growth │  Low growth │
                │  → Harvest  │  → Divest   │
                │    cash     │    or niche  │
                └─────────────┴─────────────┘
```

### Quadrant Definitions

**Stars** (High Growth + High Share)
- Market leaders in growing markets
- Generate revenue but also consume cash (investment needed to maintain position)
- Strategy: Invest to maintain/grow share. Future Cash Cows.

**Cash Cows** (Low Growth + High Share)
- Market leaders in mature markets
- Generate more cash than needed to maintain position
- Strategy: Harvest cash, invest minimally. Fund Stars and Question Marks.

**Question Marks** (High Growth + Low Share)
- Small players in growing markets. Require heavy investment to compete.
- Binary outcome: become Stars or become Dogs
- Strategy: Selectively invest in the best ones, exit the rest.

**Dogs** (Low Growth + Low Share)
- Weak position in stagnant markets
- Neither generate nor consume significant cash
- Strategy: Divest unless they serve a strategic purpose (loss leader, cross-sell enabler).

---

## Assessment Template

| Business Unit | Market Growth (%) | Relative Share | Quadrant | Cash Flow | Strategic Direction |
|---------------|-------------------|----------------|----------|-----------|-------------------|
| [Name] | [X%] | [vs largest competitor] | Star/Cow/QM/Dog | +/- | Invest/Hold/Harvest/Divest |

**Relative Market Share:** Your share / Largest competitor's share
- > 1.0 = You're the leader
- < 1.0 = You're a follower
- 0.5 = You have half the leader's share

**Market Growth Rate:** Industry growth rate
- Threshold: typically 10% separates "high" from "low" (adjust for industry)

---

## Rules

| Situation | Action |
|---------|------|
| Only Cash Cows, no Stars | Danger — short-term cash but no growth pipeline |
| Only Stars, no Cash Cows | Danger — cash drain, no stable funding source |
| Too many Question Marks | Choose — can't fund them all. Pick winners, exit losers |
| "Dog" has strategic value | Label as "Strategic Dog" with explicit justification |
| Growth rate unclear | Use industry reports, analyst estimates, or 3-year CAGR |
| Relative share hard to calculate | Estimate ranges. Precision matters less than directional accuracy |

---

## Portfolio Balance Assessment

**Healthy portfolio:** Cash Cows fund Stars and selected Question Marks. Dogs are being managed down.

| Check | Status |
|-------|--------|
| Cash Cow cash > Star + QM investment needs? | Yes/No |
| At least 1 Star positioned to become next Cash Cow? | Yes/No |
| Question Marks have clear invest/exit criteria? | Yes/No |
| Dogs have explicit exit timeline or strategic justification? | Yes/No |

---

## Output

```markdown
# BCG Matrix Analysis: [Portfolio]

## Portfolio Overview
[Context, number of units, total revenue]

## Matrix Positioning

| Unit | Growth | Rel. Share | Quadrant | Revenue | Direction |
|------|--------|-----------|----------|---------|-----------|

## Cash Flow Dynamics
[Which units fund which? Is the portfolio self-sustaining?]

## Strategic Recommendations
1. **Invest:** [Stars and selected QMs]
2. **Hold:** [Strong Cash Cows]
3. **Harvest:** [Mature Cash Cows]
4. **Divest:** [Dogs without strategic value]

## Portfolio Balance
[Assessment of overall health and 2-3 year outlook]
```

---

## Gates

- [ ] All business units/products listed and assessed
- [ ] Market growth rate sourced (not guessed)
- [ ] Relative market share calculated (vs largest competitor)
- [ ] Strategic direction assigned with rationale
- [ ] Portfolio balance assessed
- [ ] Cash flow dynamics mapped (who funds whom)
