# Problem Diagnosis & Command Advisor

**Version:** 1.0.0 | **Purpose:** Classify a business problem, recommend the optimal sequence of consulting framework commands

Diagnose this problem: $ARGUMENTS

---

## When to Use

- User describes a vague business problem and doesn't know which framework to use
- "Where do I start?" situations
- Need to orchestrate multiple analyses in the right order
- Explicit `/diagnose` invocation

---

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--auto` | off | Execute recommended commands sequentially (with approval gates) instead of saving recommendation |
| `--approve-all` | off | Skip per-step approval in auto mode (use with caution) |

---

## Workflow

1. **Parse input** — Extract problem description and flags (`--auto`, `--approve-all`)
2. **Clarify if needed** — If input is <20 words, ask 2-3 focused clarifying questions (max). Don't over-interrogate.
3. **Classify** — Match problem to one of 6 categories (see below). Show reasoning for classification.
4. **Build sequence** — Select 3-5 commands from the category template. Pre-fill each command's arguments based on the specific problem.
5. **Manual mode (default):**
   - Save recommendation file with location logic:
     - If `10-Projects/.current` exists → `10-Projects/<slug>/outputs/analysis/`
     - Otherwise → `outputs/analysis/` in current directory
     - Filename: `diagnose-<subject-slug>-<YYYY-MM-DD>.md`
   - Display summary to user → done
6. **Auto mode (`--auto`):**
   - Display full plan with numbered steps
   - Wait for user approval (unless `--approve-all`)
   - Execute each command sequentially
   - Between steps: show brief summary of what was produced, confirm next step
   - If a step fails or user declines: save partial results and stop gracefully

---

## 6 Problem Categories

### VALIDATE — "Will this work?"

**Signals:** doubts, uncertainty, "will this work?", skepticism, untested assumptions, "sounds too good"

**Sequence:**
1. `/bias-check` — Check cognitive biases in the proposed approach
2. `/research` — Find evidence for/against the approach
3. `/mece` — Structure remaining unknowns

**When to use:** Someone proposes a solution and you need to stress-test it before committing resources.

---

### STRUCTURE — "Where do I even start?"

**Signals:** chaos, overwhelm, "don't know where to start", too many moving parts, unclear scope, "everything is connected"

**Sequence:**
1. `/mece` — Break the problem into manageable pieces
2. `/7s` — Check organizational alignment (if org-related)
3. actionable roadmap — Create actionable plan from the structure

**When to use:** The problem feels too big or too vague to attack directly.

---

### COMPETE — "How do we win in the market?"

**Signals:** competition, market entry, competitive pressure, market share, "entering the market", industry dynamics

**Sequence:**
1. `/five-forces` — Map industry competitive dynamics
2. `/ansoff` — Identify growth strategy options
3. `/value-chain` — Find competitive advantage sources

**When to use:** Market-facing decisions about positioning, entry, or competitive response.

---

### DECIDE — "Option A or Option B?"

**Signals:** "option A or B?", build vs buy, trade-off, dilemma, "can't decide", two viable options

**Sequence:**
1. `/mece` — Structure decision criteria exhaustively
2. `/bias-check` — Check for biases favoring one option
3. `/negotiate` — If decision involves stakeholders with conflicting interests

**When to use:** Clear choice between alternatives, need structured evaluation.

---

### TRANSFORM — "We need fundamental change"

**Signals:** transformation, culture change, digital transformation, reorganization, "strategic shift", modernization

**Sequence:**
1. `/7s` — Assess current organizational state and alignment
2. `/mece` — Structure the transformation into workstreams
3. actionable roadmap — Phase the transformation into manageable stages

**When to use:** Large-scale organizational or strategic change initiatives.

---

### PORTFOLIO — "What should we prioritize?"

**Signals:** portfolio, prioritization, resource allocation, "too many projects", "what to cut", investment decisions

**Sequence:**
1. `/bcg` — Map portfolio on growth-share matrix
2. `/value-chain` — Identify where value is actually created
3. `/ansoff` — Align portfolio with growth strategy

**When to use:** Multiple products, projects, or initiatives competing for limited resources.

---

## Classification Logic

1. Scan for signal words/phrases in the problem description
2. If multiple categories match, pick the **primary driver** (what's the core question?)
3. If genuinely ambiguous between 2 categories, mention both and let user choose
4. Always show classification reasoning: "Classified as VALIDATE because [specific signals from input]"

---

## Rules

| Situation | Action |
|---------|------|
| Problem fits no category cleanly | Pick closest + explain. Or suggest starting with `/mece` to structure first |
| User wants different sequence | Respect it — categories are guidance, not rigid |
| Auto mode: step produces unexpected result | Pause, show result, ask user how to proceed |
| Problem is too simple for multi-step | Say so. Recommend single command directly instead of full diagnosis |
| User already ran some commands | Acknowledge previous work, recommend only remaining steps |

---

## Output

**Format:** Markdown with YAML frontmatter
**Location:** `10-Projects/<slug>/outputs/analysis/diagnose-<subject>-<date>.md` or `outputs/analysis/`
**Type:** `framework-analysis`

```yaml
---
title: "Problem Diagnosis: [Short Problem Title]"
type: framework-analysis
subtype: diagnose
date: YYYY-MM-DD
project: <slug-from-.current>
framework: Problem Diagnosis
category: VALIDATE | STRUCTURE | COMPETE | DECIDE | TRANSFORM | PORTFOLIO
steps_count: <number>
mode: manual | auto
status: draft
tags: [diagnose, <category-lowercase>, <domain-tags>]
created_by: claude
---
```

```markdown
# Problem Diagnosis: [Short Problem Title]

## Problem Statement
[Clear restatement of the problem in 1-2 sentences]

## Classification
**Category:** [CATEGORY]
**Reasoning:** [Why this category — reference specific signals from the input]

## Recommended Sequence

### Step 1: /[command] "[pre-filled arguments]"
**Purpose:** [What this step answers]
**Expected output:** [What we'll learn]

### Step 2: /[command] "[pre-filled arguments]"
**Purpose:** [What this step answers]
**Depends on:** Step 1 output
**Expected output:** [What we'll learn]

### Step 3: /[command] "[pre-filled arguments]"
**Purpose:** [What this step answers]
**Depends on:** Steps 1-2
**Expected output:** [What we'll learn]

## Expected Outcome
[What the user will have after completing all steps]

## Alternative Approach
[If a different category was close, mention it: "If the core issue turns out to be more about X than Y, consider CATEGORY sequence instead"]
```

---

## Gates

- [ ] Problem statement clear (clarified if <20 words)
- [ ] Category classified with explicit reasoning
- [ ] 3-5 steps with pre-filled arguments
- [ ] Each step has purpose and expected output
- [ ] Dependencies between steps noted
- [ ] Alternative approach mentioned if classification was close
- [ ] File saved to project `outputs/analysis/` (manual mode) or commands executed (auto mode)
