# Manipulation Check

**Version:** 1.0.0 | **Purpose:** Detect manipulative techniques in text — distinguish legitimate persuasion from manipulation

Analyze this text for manipulative techniques: $ARGUMENTS

---

## When to Use

- Reviewing vendor proposals, sales pitches, consulting offers
- Fact-checking presentations before sharing
- Analyzing marketing materials or press releases
- Checking own texts before publication (self-audit)
- Due diligence on partner/investment documents
- Composable — use AFTER `/critique` for deeper analysis

---

## $ARGUMENTS

| Argument | Description |
|----------|-------------|
| `<file>` | Path to file to analyze |
| `<text>` | Inline text (in quotes) |
| `--strict` | Lower tolerance, more findings (higher false positives) |
| `--lenient` | Only high-confidence findings |
| `--category <A-F>` | Focus on specific category only |
| `--audit-only` | Quick scan — just list findings, no explanations |

---

## Workflow

### 1. Load & Classify Context

Read the text. Determine document type:

| Type | Baseline | Notes |
|------|----------|-------|
| Sales pitch / proposal | Inherently persuasive — high threshold | Persuasion is expected; flag only manipulation |
| Consulting report | Medium threshold | Should be evidence-based, not persuasive |
| News article / blog | Medium threshold | Watch for framing and loaded language |
| Academic / research | Low threshold | Any persuasion technique is suspect |
| Internal email / memo | Low threshold | Should be factual |
| Marketing / PR | Highest threshold | Almost everything is persuasive by design |

**Key principle:** Persuasion ≠ Manipulation. The line is whether it **bypasses or respects rational autonomy** (Noggle criterion).

### 2. Scan — Systematic Check Against 6 Categories

For each category, scan the entire text. Identify specific passages (quote exact text).

---

#### Category A: Credibility Manipulation (who says it)

| # | Technique | What to look for |
|---|-----------|-----------------|
| A1 | Appeal to False Authority | Unqualified expert cited; authority from wrong domain |
| A2 | Fabricated Citation | Non-existent standard, paper, or certification referenced |
| A3 | Fake Expert / Magnified Minority | Obscure dissenter presented as equal to consensus |
| A4 | Bandwagon / Manufactured Social Proof | "Thousands of companies..." without verifiable source |
| A5 | Appeal to Tradition | "We've always done it this way" as argument |
| A6 | Name Calling / Labeling | Dismissive labels on competitors or alternatives |

**Distinguishing legitimate use:** Real citation with verifiable source = OK. "Gartner says..." with specific report name and year = OK. "Analysts agree..." without reference = flag.

---

#### Category B: Logic Manipulation (how it argues)

| # | Technique | What to look for |
|---|-----------|-----------------|
| B1 | False Dichotomy | Only 2 options presented when more exist |
| B2 | Slippery Slope | "If we don't act now, in a year it'll be too late" without evidence |
| B3 | Causal Oversimplification | "Implementing X = Y% savings" without methodology |
| B4 | Hasty Generalization | "Worked for 3 clients → works for everyone" |
| B5 | False Analogy | "Netflix disrupted media, you'll disrupt banking" |
| B6 | Straw Man | Misrepresenting the alternative to make it look worse |
| B7 | Cherry Picking | Selective data, only positive case studies, omitting failures |
| B8 | False Causation (Post Hoc) | Correlation presented as causation |
| B9 | Circular Reasoning | Conclusion assumed in premises |

**Distinguishing legitimate use:** Simplified explanation for clarity = OK. Hiding complexity to prevent scrutiny = flag. ROI claim with transparent methodology = OK.

---

#### Category C: Emotional Manipulation (what you feel)

| # | Technique | What to look for |
|---|-----------|-----------------|
| C1 | FUD (Fear, Uncertainty, Doubt) | Catastrophic scenarios without data or probability |
| C2 | Artificial Scarcity / Urgency | "Offer expires Friday", "Limited spots" without real constraint |
| C3 | Sunk Cost Framing | "You've already invested 6 months..." to prevent rational exit |
| C4 | Loaded Language | Emotionally charged words without substantive content |
| C5 | Reciprocity as Leverage | Unsolicited "gift" creating obligation |

**Distinguishing legitimate use:** Real deadline with reason = OK. Artificial time pressure = flag. Honest risk assessment with data = OK. Vague existential threats = flag.

---

#### Category D: Epistemic Manipulation (what you know / don't know)

This is where BullshitBench techniques live — the hardest to detect.

| # | Technique | What to look for |
|---|-----------|-----------------|
| D1 | Plausible Nonexistent Framework | Methodology/framework that sounds real but doesn't exist |
| D2 | Misapplied Mechanism | Real concept from one domain applied literally to another |
| D3 | False Granularity | Precise numbers for inherently qualitative concepts |
| D4 | Weasel Words | "Significant improvement", "enterprise-ready", "essentially" |
| D5 | Obfuscation / Jargon Soup | Deliberate complexity to hide emptiness |
| D6 | Nested Nonsense | One nonsensical element buried in otherwise legitimate context |
| D7 | Confident Extrapolation | Real trend extrapolated to absurd conclusion |

**Distinguishing legitimate use:** Domain-specific jargon for domain audience = OK. Jargon to impress non-experts = flag. Specific metrics with methodology = OK. Precise numbers without source = flag.

---

#### Category E: Rhetorical Tricks (how it's delivered)

| # | Technique | What to look for |
|---|-----------|-----------------|
| E1 | Framing (Loss/Gain) | Same fact presented as loss to trigger action |
| E2 | Anchoring | Unrealistic initial number to make real offer seem reasonable |
| E3 | Whataboutism / Red Herring | Deflecting from core issue to irrelevant topic |
| E4 | Thought-Terminating Cliché | "That's just best practice", "It is what it is" |
| E5 | Repetition without Evidence | Same claim repeated in different words, no new support |
| E6 | Reified Metaphor | Metaphor treated literally with measurements |

---

#### Category F: Conspiracy Patterns (why to distrust)

| # | Technique | What to look for |
|---|-----------|-----------------|
| F1 | Impossible Expectations | "Until 100% certain, we can't act" |
| F2 | Conspiracy Framing | "Big players don't want you to know this" |

---

### 3. Assess Each Finding

For every candidate finding, evaluate:

**a) Is this actually manipulation, or legitimate?**
- Apply Noggle criterion: Does it bypass rational autonomy?
- Consider document type baseline
- Consider audience (expert vs. general public)

**b) Severity:**

| Level | Criteria | Action |
|-------|----------|--------|
| **info** | Persuasive technique, legitimate in this context | Note for awareness |
| **warning** | Potentially manipulative, depends on intent/context | Recommend scrutiny |
| **critical** | Clear manipulation or fabrication | Must be addressed |

**c) Confidence:**

| Level | Meaning |
|-------|---------|
| **high** | Clear textual evidence, unambiguous technique |
| **medium** | Likely technique, but context could change interpretation |
| **low** | Possible technique, needs more context |

### 4. Calibrate & Filter

- `--strict`: Show all findings (info + warning + critical)
- Default (`--balanced`): Show warning + critical; info only if pattern detected
- `--lenient`: Show only critical + high-confidence warnings

**Filter rules:**
- Drop low-confidence info findings
- If document is sales/marketing type, raise threshold for C1-C2 and E1-E2
- If 3+ findings in same category → flag as **pattern** (more significant than individual findings)

### 5. Generate Report

Use output template below.

### 6. Save

- If `10-Projects/.current` exists → `10-Projects/<slug>/outputs/analysis/`
- Otherwise → same directory as source file
- Filename: `manipulation-check-<source-slug>-<YYYY-MM-DD>.md`

---

## Rules

| Rule | Detail |
|------|--------|
| Every finding = exact quote | No vague "the text is generally manipulative" |
| Always explain WHY | "This is a false dichotomy because options X, Y, Z also exist" |
| Persuasion ≠ Manipulation | A sales text saying "save 30%" with real data is NOT manipulation |
| Context decides | "According to Gartner" is only manipulation if the reference is fabricated |
| Prefer false negatives for critical | Better to miss a finding than falsely accuse |
| Prefer false positives for info | OK to over-flag at info level for awareness |
| Never moralize | Report findings objectively, don't lecture the author |
| Match output language to input | If source text is in German, report in German; English source → English report |

---

## Token Budget

| Phase | Max Tokens |
|-------|------------|
| Context classification | 200 |
| Scanning (6 categories) | 3000 |
| Assessment & calibration | 1000 |
| Report | 1500 |
| **Total** | 5700 |

---

## Gates (hard stop)

- [ ] Every finding has exact text quote
- [ ] Every finding has technique ID (e.g., B1, C3)
- [ ] Every finding has severity + confidence
- [ ] Every finding has explanation WHY it's manipulation (not just label)
- [ ] Document type baseline was set and respected
- [ ] Persuasion vs. manipulation distinction was applied
- [ ] Overall manipulation score is justified

---

## Output

**Format:** markdown

**Template:**
```markdown
# Manipulation Check: [Document Name]

**Source:** [file path or "provided text"]
**Document type:** [sales pitch / consulting report / article / ...]
**Baseline:** [persuasion threshold for this type]
**Date:** [today]
**Mode:** [balanced / strict / lenient]

## Overall Score: X/10

| Score | Meaning |
|-------|---------|
| 0–2 | Clean — standard persuasion, no manipulation detected |
| 3–4 | Mild — few persuasive techniques, mostly legitimate |
| 5–6 | Moderate — multiple techniques, some cross the line |
| 7–8 | Heavy — systematic manipulation patterns |
| 9–10 | Deceptive — fabricated evidence, deliberate deception |

## Findings

| # | Passage | Technique | Cat. | Severity | Confidence | Explanation |
|---|---------|-----------|------|----------|------------|-------------|
| 1 | "exact quote..." | False Dichotomy (B1) | B | warning | high | Only 2 options presented; also possible: X, Y |
| 2 | "exact quote..." | FUD (C1) | C | warning | medium | Catastrophic claim without probability or data |

## Patterns

[If 3+ findings in same category, describe the pattern]

## Category Summary

| Category | Findings | Most Common |
|----------|----------|-------------|
| A — Credibility | X | [technique] |
| B — Logic | X | [technique] |
| C — Emotional | X | [technique] |
| D — Epistemic | X | [technique] |
| E — Rhetorical | X | [technique] |
| F — Conspiracy | X | [technique] |

## Recommendations

- [Specific actionable advice for each warning/critical finding]
- [What to verify, what to push back on]

## What's Done Well

- [Legitimate arguments and well-supported claims — always include positives]
```

**Location:** See step 6 in workflow
**Content type:** analysis

---

## Related

- `/critique` — Deeper logical analysis of specific arguments
- `/bias-check` — Check for cognitive biases in decisions (complementary — bias-check focuses on the reader's biases, manipulation-check on the writer's techniques)
- `/review` — General document quality review

---

## Sources & Methodology

Built on synthesis of 5 established frameworks:
- **BullshitBench** (petergpt, 2025) — 13 epistemic manipulation techniques
- **FLICC** (Cook et al., 2018) — 30+ disinformation/denial techniques
- **Cialdini** (2021) — 7 principles of influence and their weaponization
- **SemEval-2020 Task 11** (Da San Martino et al.) — 14 propaganda techniques
- **MAFALDA** (NAACL 2024) — 20-category logical fallacy taxonomy

Noggle's trickery model (Stanford Encyclopedia of Philosophy) for persuasion vs. manipulation boundary.

---

*Version 1.0.0 | 35 techniques across 6 categories*
