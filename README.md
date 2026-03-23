# consulting-frameworks

**Version:** 1.2.0

Interactive consulting & behavioral science frameworks for [Claude Code](https://code.claude.com). 10 commands that guide structured analytical thinking — not static templates, but interactive tools that ask questions, score dimensions, and produce actionable outputs.

## Installation

```bash
# Option 1: Load directly
claude --plugin-dir ./consulting-frameworks

# Option 2: Install from marketplace (when available)
# /plugin install consulting-frameworks
```

Once loaded, commands are available as `/consulting-frameworks:<command>`.

## Commands

| Command | Framework | Use Case |
|---------|-----------|----------|
| `7s` | McKinsey 7S | Organizational alignment assessment |
| `five-forces` | Porter's Five Forces | Industry attractiveness and competitive dynamics |
| `bcg` | BCG Growth-Share Matrix | Product/business portfolio management |
| `value-chain` | Value Chain Analysis | Competitive advantage identification |
| `ansoff` | Ansoff Matrix | Growth strategy options |
| `mece` | MECE Structuring | Problem decomposition, issue/hypothesis trees |
| `bias-check` | Cognitive Bias Framework | Decision quality, debiasing |
| `negotiate` | Voss + Fisher & Ury | Negotiation preparation and strategy |
| `diagnose` | Problem Diagnosis | Choose the right framework sequence for your problem |
| `manipulation-check` | Multi-framework Detection | Detect manipulative techniques in text (proposals, articles, pitches) |

### Example Usage

```
/consulting-frameworks:diagnose "Should we enter the German market?"
/consulting-frameworks:7s Acme Corp
/consulting-frameworks:manipulation-check vendor-proposal.pdf
/consulting-frameworks:bias-check "decision to acquire competitor"
```

## Design Philosophy

1. **Interactive, not generative** — The tool asks questions, scores dimensions, identifies gaps. It doesn't just dump a template.
2. **Evidence-linked** — Every assessment asks for evidence/rationale, not just ratings.
3. **Actionable output** — Each analysis ends with prioritized strategic actions.
4. **Debiasing built-in** — `bias-check` can be composed with any other framework.
5. **Manipulation detection** — `manipulation-check` synthesizes 5 academic frameworks (BullshitBench, FLICC, Cialdini, SemEval, MAFALDA) into 35 techniques across 6 categories.

## Requirements

- [Claude Code](https://code.claude.com) v1.0.33+

## License

MIT — use freely, attribution appreciated.
