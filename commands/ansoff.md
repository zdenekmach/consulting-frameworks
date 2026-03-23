# Ansoff Matrix

**Version:** 1.0.0 | **Purpose:** Evaluate growth strategy options across products and markets

Analyze growth options for: $ARGUMENTS

---

## When to Use

- "How do we grow?" — choosing between different growth strategies
- New market entry evaluation
- Product portfolio expansion planning
- Diversification vs focus decisions
- Board-level strategy discussions

---

## Workflow

1. **Define current position** — Current products/services and current markets
2. **Map four quadrants** — Generate specific options for each strategy
3. **Assess each option** — Risk, resource requirements, expected return, strategic fit
4. **Recommend strategy mix** — Usually a combination, weighted by risk tolerance
5. **Create action plan** — Phased implementation with milestones
6. **Save analysis**

---

## The Matrix

```
                        Products
                    EXISTING         NEW
                ┌──────────────┬──────────────┐
    EXISTING    │  MARKET      │  PRODUCT     │
                │  PENETRATION │  DEVELOPMENT │
    Markets     │              │              │
                │  Lowest risk │  Medium risk  │
                │  Grow share  │  Innovate    │
                ├──────────────┼──────────────┤
    NEW         │  MARKET      │ DIVERSI-     │
                │  DEVELOPMENT │ FICATION     │
                │              │              │
                │  Medium risk │  Highest risk │
                │  Expand reach│  New territory│
                └──────────────┴──────────────┘
```

### 1. Market Penetration (Existing Products × Existing Markets)
**Lowest risk** — grow within what you know.

Options:
- Increase usage frequency (more use cases, habits)
- Win competitors' customers (better value proposition, switching incentives)
- Convert non-users in current market (education, awareness)
- Increase purchase size (upsell, bundles)

Questions: What's our current market share? Where are we losing to competitors? What's the untapped demand in our current market?

### 2. Product Development (New Products × Existing Markets)
**Medium risk** — you know the customer, not the product.

Options:
- Adjacent products (complementary to current offering)
- Next-generation products (upgrade/replace current offering)
- New features or service tiers
- Technology-enabled innovation

Questions: What else do our current customers need? What are they buying from others? What capabilities do we have that we're not monetizing?

### 3. Market Development (Existing Products × New Markets)
**Medium risk** — you know the product, not the market.

Options:
- New geographies (domestic expansion, international)
- New customer segments (different industry, size, demographics)
- New channels (online, partnerships, wholesale)
- New use cases for existing product

Questions: Where else could our product solve a similar problem? What markets have similar dynamics to our current one? What's the adaptation cost?

### 4. Diversification (New Products × New Markets)
**Highest risk** — everything is new.

Types:
- **Related diversification** — leveraging existing capabilities in new areas
- **Unrelated diversification** — pure portfolio play (financial conglomerate logic)

Questions: Why can we win here when we have no existing advantage? Is this related enough to leverage our capabilities? Would acquisition be better than organic entry?

---

## Option Assessment

| Option | Quadrant | Risk | Investment | Expected Return | Strategic Fit | Timeline | Go/No-Go |
|--------|----------|------|------------|----------------|---------------|----------|----------|
| | MP/PD/MD/D | L/M/H | $$ | | H/M/L | | |

---

## Rules

| Situation | Action |
|---------|------|
| All options in diversification | Red flag — are you avoiding the hard work in existing market? |
| Ignoring market penetration | Always start here — cheapest growth is in current market |
| Diversification without clear synergy | Strongly discourage — unrelated diversification destroys value more often than it creates it |
| Equal resources across all quadrants | Bad strategy — concentrate on 1-2 quadrants based on capability and risk appetite |
| Risk assessment missing | BLOCKER — risk is the primary differentiator between quadrants |

---

## Output

```markdown
# Ansoff Growth Strategy: [Company]

## Current Position
- **Products/Services:** [What we sell today]
- **Markets:** [Who we sell to today]

## Growth Options

### Market Penetration
[3-5 specific options with estimated impact]

### Product Development
[3-5 specific options with estimated impact]

### Market Development
[3-5 specific options with estimated impact]

### Diversification
[1-2 options if applicable, with risk caveat]

## Recommended Strategy Mix
[Which quadrant(s) to prioritize and why]

## Implementation Roadmap
- Phase 1 (0-6 months): [Market Penetration quick wins]
- Phase 2 (6-12 months): [Product/Market Development bets]
- Phase 3 (12-24 months): [Selective expansion]
```

---

## Gates

- [ ] Current products and markets clearly defined
- [ ] At least 3 specific options per quadrant
- [ ] Risk assessed for each option
- [ ] Strategy mix recommended (not "do everything")
- [ ] Implementation phased with market penetration first
