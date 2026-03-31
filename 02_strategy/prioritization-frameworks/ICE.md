# ICE Prioritization Framework

ICE is a fast, lightweight scoring model for prioritizing experiments and features when you don't have much data yet.

**Best for:** Early-stage products; experiment pipelines; teams moving fast with limited data.

---

## The Formula

```
ICE Score = Impact + Confidence + Ease
            ─────────────────────────
                        3
```
*(Each scored 1–10, then averaged)*

---

## Scoring Guide

### Impact (1–10)
*How significantly will this improve a key metric if it works?*

- 10 = Directly drives the North Star Metric dramatically
- 5 = Meaningful improvement to an important secondary metric
- 1 = Very marginal effect

### Confidence (1–10)
*How sure are you this will have the predicted impact?*

- 10 = Validated by user research + data
- 5 = A reasonable hypothesis with some supporting evidence
- 1 = Pure gut feeling with no validation

### Ease (1–10)
*How easy is this to implement? (Inverse of effort)*

- 10 = Can be done in a day by one person
- 5 = A standard sprint-sized piece of work
- 1 = Multi-month cross-team effort

---

## ICE Scoring Template

| Initiative | Impact (1–10) | Confidence (1–10) | Ease (1–10) | ICE Score | Priority |
|---|---|---|---|---|---|
| Feature A | 8 | 7 | 6 | **7.0** | High |
| Feature B | 9 | 4 | 3 | **5.3** | Medium |
| Feature C | 5 | 8 | 9 | **7.3** | High |

---

## AI Prompt: ICE Score Your Experiments

```
I'm prioritizing a list of experiments/features using the ICE framework (Impact, Confidence, Ease each scored 1-10).

Here are my items:
[List features or experiments]

Context about my product:
- Stage: [early / growth / mature]
- North Star Metric: [metric]
- Team size: [size]

Score each on Impact, Confidence, and Ease. Calculate ICE scores and give me a recommended priority order with a brief rationale for the top 3.
```

---

## ICE vs. RICE: When to Use Which

| Situation | Use ICE | Use RICE |
|---|---|---|
| Early-stage, limited data | ✅ | ❌ |
| Experiment pipeline | ✅ | ❌ |
| Need speed over precision | ✅ | ❌ |
| Have user reach data | ❌ | ✅ |
| Quarterly planning with stakeholders | ❌ | ✅ |
| Multiple competing large features | ❌ | ✅ |
