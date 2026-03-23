# Porter's Five Forces Analysis

**Version:** 1.0.0 | **Purpose:** Assess industry attractiveness and competitive dynamics through 5 structural forces

Analyze competitive forces for: $ARGUMENTS

---

## When to Use

- Market entry decisions (should we enter this industry?)
- Competitive strategy formulation
- Investment analysis (is this industry structurally attractive?)
- Pricing power assessment
- Understanding why profitability is eroding

---

## Workflow

1. **Define industry** — Precise industry definition matters. Too broad = meaningless. Too narrow = misses dynamics. Define the value chain position.
2. **Analyze each force** — Score 1-5 with evidence. Identify key drivers within each force.
3. **Assess overall industry attractiveness** — Synthesize forces into structural profitability outlook.
4. **Identify strategic positioning** — Where can you influence or exploit the force structure?
5. **Generate strategic options** — Actions to strengthen position given force configuration.
6. **Save analysis** — Save to project context or deliverable folder.

---

## The Five Forces

### 1. Threat of New Entrants (1-5)
- 1: High barriers, almost impossible to enter
- 3: Moderate barriers, new entrants possible but difficult
- 5: Low barriers, easy entry, constant new competitors

**Key drivers to assess:**
- Capital requirements (high = lower threat)
- Economies of scale (large = lower threat)
- Brand identity / switching costs (strong = lower threat)
- Access to distribution channels (limited = lower threat)
- Government policy / regulation (restrictive = lower threat)
- Expected retaliation (fierce = lower threat)
- Proprietary technology / IP (strong = lower threat)

### 2. Bargaining Power of Suppliers (1-5)
- 1: Many suppliers, commoditized inputs, low switching costs
- 3: Moderate supplier concentration, some differentiation
- 5: Few dominant suppliers, unique inputs, high switching costs

**Key drivers:**
- Supplier concentration vs industry concentration
- Availability of substitute inputs
- Importance of volume to supplier
- Differentiation of inputs
- Switching costs to alternative suppliers
- Forward integration threat

### 3. Bargaining Power of Buyers (1-5)
- 1: Many fragmented buyers, high switching costs, low price sensitivity
- 3: Moderate buyer concentration, some alternatives available
- 5: Few large buyers, commoditized product, low switching costs

**Key drivers:**
- Buyer concentration vs firm concentration
- Buyer volume (large = more power)
- Switching costs relative to firm switching costs
- Buyer information availability
- Ability to backward integrate
- Price sensitivity
- Product differentiation

### 4. Threat of Substitute Products/Services (1-5)
- 1: No close substitutes, high switching costs, inferior alternatives
- 3: Some substitutes exist but imperfect, moderate switching
- 5: Many substitutes, low switching costs, improving alternatives

**Key drivers:**
- Relative price performance of substitutes
- Switching costs to substitutes
- Buyer propensity to substitute
- Cross-industry disruption risk (tech, regulation)

### 5. Competitive Rivalry Among Existing Firms (1-5)
- 1: Few competitors, differentiated products, growing market, high margins
- 3: Moderate competition, some differentiation, stable growth
- 5: Many competitors, commoditized, slow/declining growth, high fixed costs

**Key drivers:**
- Number and size of competitors
- Industry growth rate (slow = more rivalry)
- Fixed costs / storage costs (high = price pressure)
- Product differentiation (low = more rivalry)
- Strategic stakes (high = aggressive behavior)
- Exit barriers (high = zombie competitors)

---

## Rules

| Situation | Action |
|---------|------|
| Industry defined too broadly | Narrow down — "financial services" is not an industry, "US regional retail banking" is |
| Score without drivers identified | BLOCKER — each force needs 3+ specific drivers assessed |
| All forces scored 3 | Push harder — forces are rarely all moderate |
| Static analysis only | Consider dynamics — how are forces CHANGING? What shifts are emerging? |
| Ignoring digital disruption | Explicitly assess: tech substitutes, platform dynamics, data network effects |

---

## Output

```markdown
# Porter's Five Forces: [Industry]

## Industry Definition
[Precise definition, geographic scope, value chain position]

## Force Assessment

| Force | Score | Direction | Key Driver |
|-------|-------|-----------|------------|
| New Entrants | X/5 | ↑↓→ | [Primary barrier/enabler] |
| Supplier Power | X/5 | ↑↓→ | [Key supplier dynamic] |
| Buyer Power | X/5 | ↑↓→ | [Key buyer dynamic] |
| Substitutes | X/5 | ↑↓→ | [Primary substitute threat] |
| Rivalry | X/5 | ↑↓→ | [Key rivalry driver] |

**Overall Industry Attractiveness:** [High/Medium/Low]
**Structural Profitability Outlook:** [Improving/Stable/Declining]

## Detailed Analysis
[Force-by-force with evidence and dynamics]

## Strategic Implications
1. [How to position given force structure]
2. [Which force to influence/exploit]
3. [Where to differentiate vs accept commodity dynamics]

## Emerging Changes
[Forces that are shifting — regulatory, technological, demographic]
```

---

## Gates

- [ ] Industry precisely defined (not too broad, not too narrow)
- [ ] All 5 forces scored with evidence and key drivers
- [ ] Direction of change assessed for each force (↑ strengthening, ↓ weakening, → stable)
- [ ] Overall attractiveness synthesized (not just average of scores)
- [ ] Strategic implications are actionable, not generic
