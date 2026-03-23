# Cognitive Bias Check

**Version:** 1.1.0 | **Purpose:** Detect cognitive biases in decisions, analyses, and strategies — improve decision quality

Check for cognitive biases in: $ARGUMENTS

---

## When to Use

- Before major decisions (investments, hires, strategy pivots)
- When reviewing someone else's analysis or proposal
- When a team seems overly confident or stuck in groupthink
- After a project failure (post-mortem debiasing)
- Composable — use AFTER any other framework (/7s, /five-forces, etc.) to check the analysis itself

---

## Workflow

1. **Understand the decision/analysis** — What's being decided? Who's involved? What's at stake? What's the current preferred option?
2. **Scan for biases** — Systematically check the 20 most dangerous biases (below) against the specific decision
3. **Flag detected biases** — For each detected bias: what evidence suggests it, how severe, what's the impact on the decision
4. **Apply debiasing techniques** — Specific countermeasures for each detected bias
5. **Reframe the decision** — Present the debiased perspective
6. **Source verification** — For each HIGH or CRITICAL severity bias, find at least 1 supporting source (academic paper, case study, or authoritative reference) that documents this bias pattern. Use WebSearch if needed. Include source in output.
7. **Save analysis** — Location logic:
   - If `10-Projects/.current` exists → `10-Projects/<slug>/outputs/analysis/`
   - Otherwise → `outputs/analysis/` in current directory
   - Filename: `bias-check-<subject-slug>-<YYYY-MM-DD>.md`
   - Create directory if needed
   - Write file with YAML frontmatter + body (see Output section)

---

## Top 20 Decision Biases

### Information Processing Biases

**Confirmation Bias** — Seeking information that confirms existing beliefs, ignoring contradictory evidence.
- Detection: "What disconfirming evidence was actively sought? Was there a devil's advocate?"
- Debiasing: Assign someone to argue the opposite. List 3 reasons the preferred option could fail.

**Anchoring** — Over-weighting the first piece of information encountered.
- Detection: "What was the first number/data point? How much did subsequent analysis deviate from it?"
- Debiasing: Generate estimates independently before sharing. Use multiple reference points.

**Availability Heuristic** — Judging probability by how easily examples come to mind (vivid/recent events seem more likely).
- Detection: "Is this fear based on a recent event? Would we worry about this if it hadn't just happened?"
- Debiasing: Use base rates and historical data. Don't extrapolate from single events.

**Framing Effect** — Decisions change based on how options are presented (gain vs loss frame).
- Detection: "How would the decision change if framed as loss instead of gain (or vice versa)?"
- Debiasing: Reframe the same decision both ways. Present in neutral terms.

**Selection Bias / Survivorship Bias** — Drawing conclusions from non-representative samples (studying successes while ignoring failures).
- Detection: "Are we only looking at companies that succeeded? What about those that tried the same thing and failed?"
- Debiasing: Actively seek failure cases. Ask "What's the base rate of success for this type of initiative?"

### Overconfidence Cluster

**Overconfidence Bias** — Excessive confidence in one's own answers, estimates, and abilities.
- Detection: "How wide are the confidence intervals? Has the team been wrong before on similar estimates?"
- Debiasing: Track prediction accuracy over time. Require ranges, not point estimates. Use pre-mortems.

**Planning Fallacy** — Underestimating time, cost, and risk while overestimating benefits.
- Detection: "Is the timeline based on best-case or realistic scenario? What similar projects took in the past?"
- Debiasing: Use reference class forecasting. Look at comparable projects' actual durations.

**Illusion of Control** — Believing you can influence outcomes that are largely determined by chance.
- Detection: "What percentage of the outcome is actually within our control?"
- Debiasing: Distinguish controllable actions from environmental factors. Stress-test assumptions.

### Group Decision Biases

**Groupthink** — Desire for conformity overrides realistic appraisal of alternatives.
- Detection: "Is everyone agreeing too quickly? Is dissent discouraged? Are outsiders' views dismissed?"
- Debiasing: Assign devil's advocate. Use anonymous input. Bring in external perspectives.

**Authority Bias** — Deferring to the most senior/credentialed person regardless of argument quality.
- Detection: "Would this decision be different if the CEO hadn't already expressed a preference?"
- Debiasing: Senior people speak last. Judge arguments, not sources. Blind evaluation where possible.

**Bandwagon Effect** — Adopting beliefs/strategies because others are doing it.
- Detection: "Are we doing this because competitors are? Or because it's actually right for us?"
- Debiasing: Evaluate on first principles. Ask "What would we do if no one else was doing this?"

### Status Quo & Commitment Biases

**Sunk Cost Fallacy** — Continuing to invest because of past investment, not future value.
- Detection: "If we were starting fresh today with no history, would we make this same choice?"
- Debiasing: Evaluate decisions based only on future costs and benefits. Ignore sunk costs explicitly.

**Status Quo Bias** — Preferring the current state simply because it's familiar.
- Detection: "If we were designing from scratch, would we choose the current approach?"
- Debiasing: Frame the status quo as an active choice with costs. Compare to alternatives explicitly.

**Escalation of Commitment** — Increasing investment in a failing course of action to justify past decisions.
- Detection: "Are we doubling down because evidence supports it, or because we can't admit failure?"
- Debiasing: Set kill criteria in advance. Have someone uninvolved evaluate continuation.

### Causal & Pattern Biases

**Narrative Fallacy** — Creating coherent stories from random events. Finding patterns where none exist.
- Detection: "Is the causal chain verified, or is it a plausible story we're telling ourselves?"
- Debiasing: Demand data, not stories. Test causal hypotheses. Consider alternative explanations.

**Halo Effect** — Letting one positive trait color judgment of everything else.
- Detection: "Are we assuming everything about this option is good because one aspect is strong?"
- Debiasing: Evaluate each dimension independently. Score criteria before forming overall judgment.

**Recency Bias** — Over-weighting recent events and experiences.
- Detection: "Would we make this decision differently if last quarter's results were different?"
- Debiasing: Use longer time horizons. Weight historical data appropriately.

### Emotional & Social Biases

**Loss Aversion** — Feeling losses ~2x as intensely as equivalent gains, leading to excessive caution.
- Detection: "Are we avoiding action because of potential loss, even when expected value is positive?"
- Debiasing: Quantify both gains and losses. Frame in expected value terms.

**Affect Heuristic** — Making decisions based on current emotions rather than careful analysis.
- Detection: "Would we make this decision differently if we weren't stressed/excited/frustrated right now?"
- Debiasing: Delay important decisions during emotional states. Use structured decision frameworks.

**Not-Invented-Here** — Rejecting ideas or solutions because they originated externally.
- Detection: "Are we dismissing this approach because it's genuinely wrong for us, or because we didn't think of it?"
- Debiasing: Evaluate ideas on merit, regardless of source. Actively seek external solutions.

**Dunning-Kruger Effect** — The less you know about something, the more confident you tend to be.
- Detection: "How much actual experience does the decision-maker have in this specific domain?"
- Debiasing: Seek domain expert input. Be especially careful when entering unfamiliar territory.

---

## Rules

| Situation | Action |
|---------|------|
| No biases detected | Suspicious — check harder, especially for blind spots |
| More than 5 biases flagged | Prioritize top 3 by impact on decision quality |
| Decision-maker gets defensive | Normal — biases are uncomfortable. Focus on the decision, not the person |
| Post-mortem context | Focus on systemic biases (groupthink, escalation), not individual blame |
| Composing with another framework | Run bias-check on the OUTPUTS of the other framework |

---

## Severity Scale

| Level | Impact | Action |
|-------|--------|--------|
| **Low** | Minor influence, doesn't change the decision | Note and monitor |
| **Medium** | Materially affects analysis but decision might still hold | Apply debiasing, re-evaluate |
| **High** | Likely driving the decision in the wrong direction | STOP — apply debiasing before proceeding |
| **Critical** | Decision is primarily bias-driven, not evidence-driven | ESCALATE — bring in external perspective |

---

## Output

**Format:** Markdown with YAML frontmatter
**Location:** `10-Projects/<slug>/outputs/analysis/bias-check-<subject>-<date>.md` or `outputs/analysis/`
**Type:** `framework-analysis`

```yaml
---
title: "Bias Check: [Decision/Analysis]"
type: framework-analysis
subtype: bias-check
date: YYYY-MM-DD
project: <slug-from-.current>
framework: Cognitive Bias Check
biases_detected: <count>
max_severity: low | medium | high | critical
sources_count: <count>
status: draft
tags: [bias-check, decision-quality, <domain-tags>]
created_by: claude
---
```

```markdown
# Bias Check: [Decision/Analysis]

## Decision Context
[What's being decided, who's involved, what's at stake]

## Biases Detected

| Bias | Severity | Evidence | Impact on Decision | Debiasing Action | Source |
|------|----------|----------|-------------------|------------------|--------|
| [Name] | High/Med/Low | [What suggests this bias is present] | [How it's distorting the decision] | [Specific countermeasure] | [Citation] |

## Debiased Perspective
[How the decision looks after accounting for biases]

## Recommendation
[Proceed / Pause and re-evaluate / Seek external input]

## Pre-Mortem
If this decision fails, the most likely reasons are:
1. ...
2. ...
3. ...

## Sources & Bibliography
1. [Author (Year). Title. Source. — supporting which bias finding]
2. ...
```

---

## Gates

- [ ] Decision/analysis clearly defined
- [ ] All 20 biases systematically checked (not just the obvious ones)
- [ ] Each detected bias has evidence, severity, and specific debiasing action
- [ ] HIGH/CRITICAL biases have at least 1 cited source
- [ ] Debiased perspective articulated
- [ ] Pre-mortem completed (3+ failure scenarios)
- [ ] Sources & Bibliography section present
- [ ] Saved to project `outputs/analysis/` with YAML frontmatter
