# OKRs (Objectives and Key Results)

## What Are OKRs?

OKRs are a goal-setting framework that separates *what you want to achieve* (Objective) from *how you'll measure progress* (Key Results). They're designed to be ambitious, focused, and measurable. Unlike traditional goals that track incremental progress, OKRs push you to commit to meaningful outcomes while accepting that hitting 70% of ambitious goals is winning.

For solo PMs, OKRs serve as your north star—keeping you aligned with product direction and preventing drift into reactive work. They also give your AI agents clarity on what success looks like, enabling them to prioritize tasks and suggest trade-offs autonomously.

Think of OKRs as the "translation layer" between your vision and your metrics. Your North Star metric is the ultimate outcome you're chasing. OKRs are the quarterly objectives that move the needle on that metric. Key Results are the measurable outputs that prove you moved it.

---

## OKR Template (Q[NUMBER] 202[X])

### Objective 1: [Clear, ambitious, inspiring statement]

**Why this matters:** [One sentence on strategic importance]

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| KR1.1: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR1.2: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR1.3: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |

**How it connects to North Star:**
- North Star: [Your ultimate metric]
- Input metric: [What drives the North Star]
- Output metric: [What you directly control]
- Guardrail: [What shouldn't break while pursuing this]

---

### Objective 2: [Clear, ambitious, inspiring statement]

**Why this matters:** [One sentence on strategic importance]

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| KR2.1: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR2.2: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR2.3: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |

**How it connects to North Star:**
- North Star: [Your ultimate metric]
- Input metric: [What drives the North Star]
- Output metric: [What you directly control]
- Guardrail: [What shouldn't break while pursuing this]

---

### Objective 3: [Clear, ambitious, inspiring statement]

**Why this matters:** [One sentence on strategic importance]

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| KR3.1: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR3.2: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |
| KR3.3: [Measurable outcome] | [Number] | [Starting point] | On track / At risk / Behind | AI agent / You |

**How it connects to North Star:**
- North Star: [Your ultimate metric]
- Input metric: [What drives the North Star]
- Output metric: [What you directly control]
- Guardrail: [What shouldn't break while pursuing this]

---

## Metrics Connection Framework

OKRs should ladder up to your North Star metric through a clear chain of causality. Use this framework to validate that your KRs actually move the needle:

```
North Star (ultimate outcome)
    ↓
Input Metric (what drives the North Star - behavioral or leading)
    ↓
Output Metric (what you directly control via execution)
    ↓
Key Result (measurable target this quarter)
```

**Example:**
- **North Star:** Monthly Recurring Revenue (MRR)
- **Input Metric:** Customer Lifetime Value (LTV) / Customer Acquisition Cost (CAC) ratio
- **Output Metric:** Feature adoption rate, onboarding completion %
- **Key Result:** 75% of new users complete onboarding within 14 days

When setting OKRs, ask: "If we hit all our Key Results, does our North Star move?" If the answer is no, reframe the KRs.

---

## Using AI Agents to Track and Review OKRs

### Weekly OKR Check-ins (5 minutes)
AI agents can automatically:
- Pull latest data from your metrics dashboard
- Flag KRs that are trending off-track
- Suggest interventions based on leading indicators
- Update your OKR document each Monday

### Mid-Quarter Reviews (Bi-weekly)
- Agents analyze progress and identify which KRs are achievable
- Propose trade-offs if you're at risk of missing goals
- Suggest pivots based on user behavior signals

### Quarterly Retrospective
- Agents correlate KR performance with product changes
- Surface patterns (e.g., "launches that involved this type of user research hit 85% more often")
- Draft insights for next quarter's OKR planning

---

## AI Agent Activation: Strategy Advisor OKR Planning

Use this prompt to get your Strategy Advisor AI agent to help set or refine OKRs:

```
You are my Strategy Advisor for product. Help me set OKRs for Q[NUMBER].

Context:
- Current North Star metric: [metric name, current value]
- Last quarter's OKRs: [paste previous OKRs]
- Last quarter's results: [paste scores]
- Key learnings from last quarter: [2-3 bullet points]
- Current strategic priorities: [2-3 bullet points]
- Team capacity: [number of AI agents, your availability]

Task:
1. Propose 3 Objectives aligned with strategic priorities
2. For each, suggest 3 ambitious but achievable Key Results
3. For each KR, explain the input/output/guardrail metrics
4. Flag any obvious gaps or risks in the proposed OKRs
5. Suggest how to assign KRs to my AI agents vs. manual tracking

Format output as a filled OKR template I can copy-paste into my strategy doc.
```

---

## OKR Scoring Guide

At the end of the quarter, score each Key Result on a 0.0–1.0 scale:

| Score | Meaning | When to Celebrate | When to Learn |
|---|---|---|---|
| **1.0** | Exceeded target | Hit 110%+ of target. Celebrate. Update next quarter's baseline. | What changed? Can you sustain it? |
| **0.7–0.99** | Achieved | Hit 70–110% of target. This is a win with OKRs. | What slowed progress in the last 10%? |
| **0.5–0.69** | Partial | Hit 50–69% of target. Made meaningful progress but fell short. | Was the goal too ambitious? Did priorities shift? Did you have capacity? |
| **0.0–0.49** | Missed | Hit less than 50% of target. | Was this a learning? A capacity issue? A strategic pivot? Only count as failure if it was an execution problem. |

**Objective Score = Average of the three KR scores**

**Quarter Score = Average of the three Objective scores**

Target quarterly score: **0.7** across all objectives. Hitting 1.0 on everything means your goals weren't ambitious enough.

---

## Quarterly Review Template

Complete this at the end of each quarter (2–3 hours):

### Results Summary

| Objective | KR1 Score | KR2 Score | KR3 Score | Avg | Status |
|---|---|---|---|---|---|
| [Obj 1 title] | 0.X | 0.X | 0.X | 0.X | ✓ / ~ / ✗ |
| [Obj 2 title] | 0.X | 0.X | 0.X | 0.X | ✓ / ~ / ✗ |
| [Obj 3 title] | 0.X | 0.X | 0.X | 0.X | ✓ / ~ / ✗ |
| **Overall** | | | | **0.X** | |

### What Went Well
- [KR that crushed it] — Why? What enabled this?
- [KR that crushed it] — Why? What enabled this?
- [KR that crushed it] — Why? What enabled this?

### What Fell Short
- [KR that missed] — Root cause analysis. Was it scope? Execution? Market? Capacity?
- [KR that missed] — Root cause analysis. Was it scope? Execution? Market? Capacity?

### Learnings for Next Quarter
- [Learning 1]: How will you adjust?
- [Learning 2]: How will you adjust?
- [Learning 3]: How will you adjust?

### Metrics Trends
- Did your North Star move in the expected direction? By how much?
- Which Input/Output metrics were predictive of KR success?
- Which guardrail metrics held (or didn't)?

### What to Keep, Change, or Kill
- **Keep doing:** [Practices that drove results]
- **Start doing:** [New initiatives to unlock next quarter]
- **Stop doing:** [Initiatives that consumed capacity without ROI]

---

## OKR Best Practices for Solo PMs + AI

1. **Limit yourself to 3 objectives.** Seriously. More than that and you'll context-switch yourself to death.

2. **Make KRs measurable and leading.** "Improve user satisfaction" is not a KR. "Hit 4.5+ NPS score" is.

3. **Calibrate ambition.** If you hit 1.0 on everything, you're not pushing hard enough. If you hit under 0.5, your OKRs are misaligned with reality.

4. **Delegate tracking to AI agents.** Have agents pull data weekly, flag at-risk KRs, and suggest interventions. You review, decide, and course-correct.

5. **Review mid-quarter.** Don't wait until the end to realize you'll miss a KR. At week 6-7, assess if targets are realistic. Pivot early if needed.

6. **Connect to capacity.** Each objective should require ~33% of your AI agent bandwidth. If you don't have agent capacity for an objective, don't set it.

7. **Reuse inputs and outputs.** Your Input and Output metrics should be consistent quarter-to-quarter so you can build intuition about what works.

---

## Next Steps

1. Fill out the OKR template above using your North Star and strategic priorities
2. Assign each KR to an AI agent or manual tracking
3. Set up a weekly sync with your agents to review progress
4. Schedule a mid-quarter review (week 6-7) and end-of-quarter retrospective
5. Add this doc to your weekly review ritual
