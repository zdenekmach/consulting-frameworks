# MECE Problem Structuring

**Version:** 1.1.0 | **Purpose:** Decompose complex problems into Mutually Exclusive, Collectively Exhaustive structures

Structure this problem: $ARGUMENTS

---

## When to Use

- Complex problem with no obvious solution path
- Need to break down a vague challenge into actionable pieces
- Hypothesis-driven consulting engagements
- Root cause analysis when "everything seems connected"
- Scoping a project or initiative
- Preparing for a strategy presentation

---

## Workflow

1. **Define the problem precisely** — One sentence. If you can't state it clearly, you can't solve it.
2. **Choose structure type** — Issue Tree (explore problem) or Hypothesis Tree (test answer)
3. **Build first level** — 3-5 MECE branches. Test: do they cover everything? Do they overlap?
4. **Decompose each branch** — Go 2-3 levels deep. Each sub-branch must also be MECE.
5. **Prioritize** — Which branches matter most? Where's the 80/20?
6. **Assign actions** — What data/analysis is needed for each branch?
7. **Save analysis** — Location logic:
   - If `10-Projects/.current` exists → `10-Projects/<slug>/outputs/analysis/`
   - Otherwise → `outputs/analysis/` in current directory
   - Filename: `mece-<subject-slug>-<YYYY-MM-DD>.md`
   - Create directory if needed
   - Write file with YAML frontmatter + body (see Output section)

---

## MECE Principle

**Mutually Exclusive:** No overlap between categories. Each item belongs in exactly one bucket.
**Collectively Exhaustive:** All possibilities are covered. Nothing falls outside the categories.

### Testing MECE

| Test | Question | If fails... |
|------|----------|-------------|
| ME test | "Could any item fit in more than one category?" | Redefine boundaries |
| CE test | "Is there anything NOT covered by these categories?" | Add a category or redefine |
| 3-5 rule | "Do I have 3-5 branches?" | Fewer = too broad, more = too detailed for this level |

---

## Structure Type 1: Issue Tree

**Purpose:** Break down a problem to understand ALL possible causes or drivers.

**Pattern:**
```
Why is [problem]?
├── Driver A
│   ├── Sub-driver A1
│   ├── Sub-driver A2
│   └── Sub-driver A3
├── Driver B
│   ├── Sub-driver B1
│   └── Sub-driver B2
└── Driver C
    ├── Sub-driver C1
    └── Sub-driver C2
```

**Common first-level structures:**

| Problem Type | MECE Structure |
|-------------|---------------|
| Revenue decline | Volume × Price (algebraic) |
| Profitability | Revenue - Costs (algebraic) |
| Market entry | Market attractiveness × Our ability to win (2×2) |
| Organizational | People, Process, Technology (conceptual) |
| Strategic | Internal factors × External factors (conceptual) |
| Customer problem | Awareness → Consideration → Purchase → Retention (process) |

### Five Decomposition Methods

1. **Algebraic** — Mathematical relationship (Revenue = Volume × Price)
2. **Process** — Sequential steps (Awareness → Consideration → Purchase)
3. **Conceptual** — Logical categories (Internal vs External, People/Process/Tech)
4. **Segmentation** — By customer, geography, product, channel
5. **Opposing forces** — Supply vs Demand, Inflows vs Outflows

---

## Structure Type 2: Hypothesis Tree

**Purpose:** Start with a proposed answer, then identify what must be true for it to work.

**Pattern:**
```
We should [recommendation]
├── Because [Hypothesis A]
│   ├── Evidence needed: [data point]
│   └── Evidence needed: [analysis]
├── Because [Hypothesis B]
│   ├── Evidence needed: [data point]
│   └── Evidence needed: [data point]
└── Because [Hypothesis C]
    └── Evidence needed: [data point]
```

**Hypothesis testing flow:**
1. State hypothesis clearly
2. What would need to be TRUE for this to be the right answer?
3. What EVIDENCE would prove or disprove each condition?
4. Go gather that evidence
5. Revise hypothesis based on findings

---

## Rules

| Situation | Action |
|---------|------|
| Problem statement vague | BLOCKER — refine until crisp. "Revenue is down" → "Revenue declined 15% YoY in Q3 2025 in the EMEA region" |
| First level has 7+ branches | Too granular — consolidate into 3-5 higher-level categories |
| Branches obviously overlap | Redefine boundaries. If "marketing" and "brand" overlap, make them one branch |
| Can't find CE coverage | Add "Other" as explicit last bucket — but it should be small (<10% of problem) |
| Analysis paralysis at level 3+ | Stop decomposing. Prioritize branches, focus on top 2-3 |
| Everything seems equally important | Apply 80/20: which 2-3 branches explain most of the problem? |

---

## Prioritization

After building the tree, rank branches:

| Branch | Impact (1-5) | Evidence Available (1-5) | Priority |
|--------|-------------|------------------------|----------|
| [Branch A] | | | High/Med/Low |

**Priority logic:**
- High impact + High evidence = Analyze first (quick wins)
- High impact + Low evidence = Research needed (important but harder)
- Low impact = Deprioritize regardless of evidence availability

---

## Output

**Format:** Markdown with YAML frontmatter
**Location:** `10-Projects/<slug>/outputs/analysis/mece-<subject>-<date>.md` or `outputs/analysis/`
**Type:** `framework-analysis`

```yaml
---
title: "MECE Analysis: [Problem Statement]"
type: framework-analysis
subtype: mece
date: YYYY-MM-DD
project: <slug-from-.current>
framework: MECE
structure_type: issue-tree | hypothesis-tree
status: draft
tags: [mece, analysis, <domain-tags>]
created_by: claude
---
```

```markdown
# MECE Analysis: [Problem Statement]

## Problem Definition
[One crisp sentence defining the problem]

## Structure Type
[Issue Tree / Hypothesis Tree] — chosen because [rationale]

## Tree

[Full tree with 2-3 levels, formatted as nested list or ASCII]

## MECE Validation
- ME: [Confirmed — no overlaps because...]
- CE: [Confirmed — covers all possibilities because...]

## Prioritized Branches

| Branch | Impact | Evidence | Priority | Next Action |
|--------|--------|----------|----------|-------------|

## Key Questions to Answer
1. [Most critical question for highest-priority branch]
2. [Second question]
3. [Third question]
```

---

## Gates

- [ ] Problem statement is one crisp sentence
- [ ] Structure type chosen with rationale
- [ ] First level is 3-5 branches, provably MECE
- [ ] At least 2 levels of decomposition
- [ ] MECE validated explicitly (not just assumed)
- [ ] Branches prioritized by impact
- [ ] Next actions assigned to top-priority branches
- [ ] Saved to project `outputs/analysis/` with YAML frontmatter
