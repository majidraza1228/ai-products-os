# Metrics Framework — What Matters

Define your product's North Star metric once, then align everything else to it. Update annually.

---

## Metrics Hierarchy

```
NORTH STAR (the user's outcome you're optimizing for)
    ↓
INPUT METRICS (leading indicators — things you control)
    ↓
OUTPUT METRICS (lagging indicators — results that follow from inputs)
    ↓
GUARDRAIL METRICS (don't break these while optimizing for North Star)
```

---

## North Star Metric

**Definition:** [FILL IN — single metric that proves your product solves the user's problem]

**Why this metric?**
[FILL IN — how does this directly measure user value? Why not [alternative metric]?]

**How we measure it:**
[FILL IN — which tool? Calculation? Frequency of measurement?]

**Owner:** [FILL IN — Data Analyst role]

**Current baseline:** [FILL IN — what's the current state?]

**Target (quarterly):** [FILL IN — where do we want to move this?]

---

## Input Metrics (What We Control)

These are the levers we pull. If we move these, the North Star should follow.

### Input Metric 1: [FILL IN]
- **Definition:** [FILL IN]
- **Why it drives North Star:** [FILL IN]
- **Owner:** [FILL IN — which team/agent owns this?]
- **Current baseline:** [FILL IN]
- **Target:** [FILL IN]

### Input Metric 2: [FILL IN]
- **Definition:** [FILL IN]
- **Why it drives North Star:** [FILL IN]
- **Owner:** [FILL IN]
- **Current baseline:** [FILL IN]
- **Target:** [FILL IN]

### Input Metric 3: [FILL IN]
- **Definition:** [FILL IN]
- **Why it drives North Star:** [FILL IN]
- **Owner:** [FILL IN]
- **Current baseline:** [FILL IN]
- **Target:** [FILL IN]

[Add more as needed]

---

## Output Metrics (Results That Follow)

These are the outcomes you expect to see if input metrics move in the right direction.

### Output Metric 1: [FILL IN]
- **Definition:** [FILL IN]
- **Relationship to North Star:** [FILL IN]
- **Baseline:** [FILL IN]
- **Target:** [FILL IN]

### Output Metric 2: [FILL IN]
- **Definition:** [FILL IN]
- **Relationship to North Star:** [FILL IN]
- **Baseline:** [FILL IN]
- **Target:** [FILL IN]

### Output Metric 3: [FILL IN]
- **Definition:** [FILL IN]
- **Relationship to North Star:** [FILL IN]
- **Baseline:** [FILL IN]
- **Target:** [FILL IN]

[Add more as needed]

---

## Guardrail Metrics (Don't Break These)

These are metrics we care about but are NOT optimizing for North Star. Keep them healthy while chasing North Star.

### Guardrail 1: [FILL IN — e.g., Error Rate]
- **Definition:** [FILL IN]
- **Danger zone:** [FILL IN — e.g., >1% error rate = bad]
- **Current:** [FILL IN]
- **Acceptable range:** [FILL IN — e.g., 0-0.5%]

### Guardrail 2: [FILL IN — e.g., Page Load Time]
- **Definition:** [FILL IN]
- **Danger zone:** [FILL IN — e.g., >5s = bad]
- **Current:** [FILL IN]
- **Acceptable range:** [FILL IN]

### Guardrail 3: [FILL IN — e.g., Support Ticket Volume]
- **Definition:** [FILL IN]
- **Danger zone:** [FILL IN]
- **Current:** [FILL IN]
- **Acceptable range:** [FILL IN]

### Guardrail 4: [FILL IN — e.g., Churn Rate]
- **Definition:** [FILL IN]
- **Danger zone:** [FILL IN]
- **Current:** [FILL IN]
- **Acceptable range:** [FILL IN]

[Add more as needed]

---

## Metrics by Product Phase

Adjust emphasis as your product matures.

### Discovery Phase
**Focus on:** Problem validation, user research, market sizing
- [FILL IN — which metrics matter most?]

### Build Phase
**Focus on:** Product-market fit signals, initial adoption
- [FILL IN]

### Launch Phase
**Focus on:** Growth, retention, word-of-mouth
- [FILL IN]

### Growth Phase
**Focus on:** Viral coefficient, unit economics, expansion revenue
- [FILL IN]

### Mature Phase
**Focus on:** Profitability, churn reduction, feature engagement
- [FILL IN]

---

## Metrics Tracking & Cadence

| Metric | Frequency | Owner | Tool | Dashboard |
|--------|-----------|-------|------|-----------|
| [FILL IN — North Star] | Daily / Weekly | Data Analyst | [e.g., Segment, Amplitude] | [Link to dashboard] |
| [FILL IN — Input metric] | Weekly | [FILL IN] | [FILL IN] | [Link] |
| [FILL IN — Output metric] | Weekly | [FILL IN] | [FILL IN] | [Link] |
| [FILL IN — Guardrail] | Daily | [FILL IN] | [FILL IN] | [Link] |

---

## How to Read the Data

**Anomaly detection:**
- North Star moved 20%+? → Investigate immediately (good or bad?)
- Input metric trending down? → Feature work not driving adoption
- Guardrail metric spiking? → Rollback or emergency fix needed

**Cohort analysis:**
- New users vs. power users: do they have different behavior?
- Users who adopted feature X vs. didn't: what's the difference?
- [FILL IN — other cohorts to track?]

**Seasonality:**
- Does this metric have weekly/seasonal patterns? [FILL IN]
- Do we have a baseline for "normal" vs. "anomaly"? [FILL IN]

---

## How AI Agents Use This Framework

1. **Research Lead:** Use these metrics to evaluate if research findings are correct
2. **Strategy Advisor:** Align OKRs to North Star; input metrics should drive KRs
3. **Data Analyst:** Instrument and track these metrics weekly
4. **PRD Writer:** Every feature should move at least one input metric
5. **Competitive Intel:** Track competitor's equivalent metrics (if visible)
6. **Comms Writer:** Celebrate metric wins in announcements
7. **QA Thinker:** Ensure feature doesn't degrade guardrail metrics

---

## Instrumentation Checklist

Before shipping any feature:

- [ ] Identify which input/output metrics this feature should move
- [ ] Instrumentation code in place (events firing to analytics tool)
- [ ] Tested in staging (events flowing correctly?)
- [ ] Baseline captured before launch (what's the "before" state?)
- [ ] Alert set up if guardrails break
- [ ] Dashboard updated to show new metric
- [ ] Data Analyst knows what to watch for

---

## Metrics Reviews

**Weekly:** Data Analyst reviews with PM
- Are we on track to OKRs?
- Any anomalies to investigate?
- Any guardrails broken?

**Monthly:** Strategy Advisor reviews with team
- Are input metrics aligned with roadmap?
- Do we need to adjust course?
- Any new risks based on data?

**Quarterly:** Full team retrospective
- Did we hit KRs? Why or why not?
- What surprised us?
- For next quarter, do we need different metrics?

---

**Framework Version:** [FILL IN — v1.0, v2.0, etc.]
**Created:** [FILL IN DATE]
**Last Updated:** [FILL IN DATE]
**Owner:** [FILL IN — Data Analyst or PM]
