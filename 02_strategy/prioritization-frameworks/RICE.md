# RICE Prioritization Framework

RICE is a scoring model for prioritizing features and initiatives. It stands for **Reach, Impact, Confidence, Effort**.

**Best for:** Teams with moderate data maturity; balancing multiple competing features; quarterly planning.

---

## The Formula

```
RICE Score = (Reach × Impact × Confidence) / Effort
```

---

## Scoring Guide

### Reach
*How many users will this affect in a given time period (e.g., per quarter)?*

Use real data where possible. Estimate conservatively.

- Example: "500 users per quarter will see this feature"
- Unit: Number of users/events per time period

---

### Impact
*How much will this move the needle for each user it reaches?*

| Score | Description |
|---|---|
| 3 | Massive impact |
| 2 | High impact |
| 1 | Medium impact |
| 0.5 | Low impact |
| 0.25 | Minimal impact |

---

### Confidence
*How confident are you in your estimates?*

| Score | Description |
|---|---|
| 100% | High — backed by data and research |
| 80% | Medium — some data, some intuition |
| 50% | Low — mostly gut feel |

---

### Effort
*How many person-weeks will this take across all functions (design, eng, PM)?*

- 1 = one person-week
- 5 = five person-weeks total
- Higher effort = lower score (it's the denominator)

---

## RICE Scoring Sheet Template

| Initiative | Reach | Impact | Confidence | Effort | RICE Score | Notes |
|---|---|---|---|---|---|---|
| Feature A | 500 | 2 | 80% | 3 | **267** | |
| Feature B | 200 | 3 | 50% | 1 | **300** | |
| Feature C | 1000 | 1 | 100% | 5 | **200** | |

---

## AI Prompt: Score Your Backlog

```
I need to prioritize my feature backlog using the RICE framework.

Here is my list of potential features:
[List features with brief descriptions]

For each feature, help me estimate:
- Rough Reach (how many users affected per quarter)
- Impact score (0.25 / 0.5 / 1 / 2 / 3)
- Confidence level (50% / 80% / 100%)
- Effort estimate (person-weeks)

Then calculate a RICE score and recommend a prioritized order. Flag any features where confidence is low and suggest how I might validate the estimates.
```

---

## When RICE Falls Short

RICE doesn't capture:
- Strategic alignment (a low-RICE item might be critical for a key customer)
- Technical debt / platform investments
- Regulatory requirements
- Dependencies between features

Pair RICE with a **strategic lens review** to catch these edge cases.

---

## Related Frameworks

- [`ICE.md`](ICE.md) — Simpler, faster, less data-dependent
- [`kano-model.md`](kano-model.md) — Better for understanding user delight vs. table stakes
