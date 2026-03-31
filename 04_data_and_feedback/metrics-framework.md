# Metrics Framework for AI Product OS

In an AI Product OS, metrics are not just measurement tools — they are **inputs to the AI learning loop**. What you measure shapes what the system optimizes for.

---

## The Metrics Hierarchy

```
North Star Metric
      │
      ├── Input Metrics (leading indicators)
      │
      ├── Output Metrics (lagging indicators)
      │
      └── Guardrail Metrics (what we protect)
```

---

## Step 1: Define Your North Star Metric

Your North Star Metric is the single number that best represents the value your product delivers to users.

**Criteria for a great North Star Metric:**
- Reflects real user value (not just business value)
- Is predictive of long-term retention and revenue
- Is measurable and understandable by the whole team
- Can be broken down into components the team can influence

**Examples by product type:**

| Product Type | Example North Star |
|---|---|
| SaaS / Productivity | Weekly Active Users completing core action |
| Marketplace | Successful transactions per week |
| Media / Content | Time spent on high-quality content |
| Social | Messages sent between retained users |
| E-commerce | Revenue per customer per year |

**Your North Star Metric:**
**Why this metric:** (How does it represent user value?)

---

## Step 2: Input Metrics (Leading Indicators)

These are the actions users take that *predict* your North Star Metric will improve. Improving these moves the North Star.

| Input Metric | How It Connects to North Star | Current Value | Target |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## Step 3: Output Metrics (Lagging Indicators)

These confirm that value was delivered but are harder to move directly.

| Output Metric | Measurement Frequency | Current | Target |
|---|---|---|---|
| Retention (D7 / D30) | Monthly | | |
| NPS / CSAT | Quarterly | | |
| Revenue / ARR | Monthly | | |
| Churn Rate | Monthly | | |

---

## Step 4: Guardrail Metrics

These are metrics that should NOT degrade when you optimize for the North Star. They protect user trust, product quality, and business health.

| Guardrail Metric | Current Baseline | Alert Threshold |
|---|---|---|
| Page load time | | |
| Error rate | | |
| Support ticket volume | | |
| AI recommendation accuracy | | |

---

## Step 5: The Continuous Learning Loop

In an AI Product OS, metrics feed directly into the AI learning loop:

```
User Action
    ↓
Event Logged (instrumentation)
    ↓
Data Processed (data pipeline)
    ↓
AI Model Updated / Retrained
    ↓
Product Behavior Changes
    ↓
New User Actions Captured
    ↓ (repeat)
```

**For your product, document:**

| Loop Stage | Tool / System Used | Frequency | Owner |
|---|---|---|---|
| Event collection | | | |
| Data pipeline | | | |
| Model updates | | | |
| A/B test evaluation | | | |
| Metric review | | | |

---

## Step 6: AI-Specific Metrics

If your product includes AI/ML features, add these:

| AI Metric | Description | Target |
|---|---|---|
| Model accuracy / precision | How often AI predictions are correct | |
| Recommendation CTR | How often users act on AI suggestions | |
| False positive rate | How often AI is wrong in a costly way | |
| Time to model update | How quickly AI adapts to new data | |
| Human override rate | How often users correct AI output | |

---

## AI Prompts for Metrics Work

### Define Your North Star

```
My product is [description]. It serves [user segment] who use it to [core job to be done].

Help me:
1. Suggest 3 candidate North Star Metrics with pros and cons of each
2. Recommend which to use and why
3. Suggest 5 input metrics that would predict improvement in the North Star
4. Identify 3 guardrail metrics to protect
```

### Analyze Metric Trends

```
Here is data from our key metrics over the last [time period]:
[Paste data or description]

Please:
1. Identify the most important trend I should focus on
2. Suggest 3 hypotheses for why [specific metric] changed
3. Recommend the fastest experiment to test the top hypothesis
4. Flag any metric that looks like a vanity metric I should reconsider
```
