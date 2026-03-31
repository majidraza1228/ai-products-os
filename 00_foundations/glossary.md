# Glossary: AI Product Management OS

Key terms used across this framework. If you're new to a concept, start here.

---

## A

**A/B Test**
A controlled experiment where two versions of a feature (A = control, B = variant) are shown to different user segments simultaneously. The goal is to determine which version produces a better outcome on a defined metric. In an AI Product OS, A/B tests run continuously, not just at launch.

**AI Feature**
A product capability powered by a machine learning model, large language model, or similar system. Examples: recommendations, smart search, auto-complete, anomaly detection, churn prediction.

**AI Product OS**
A framework for running a product organization where AI is embedded into how decisions are made, products are designed, and feedback is processed. Not a single tool — a way of operating. See [`what-is-ai-product-os.md`](what-is-ai-product-os.md).

---

## C

**Collaborative Filtering**
A recommendation technique that predicts what a user will like based on the behavior of similar users. Used by Spotify, Netflix, and Amazon. Does not require understanding *why* users behave a certain way — only *that* similar users behave similarly.

**Confidence Interval**
A statistical range that estimates where the true value of a metric likely falls. A 95% confidence interval means: if you ran the same experiment 100 times, the true value would fall within this range 95 times. Relevant when evaluating A/B test results.

**Continuous Learning Loop**
A system where AI models automatically improve as new user data is collected — without requiring manual retraining by engineers. Products with a continuous learning loop get better between release cycles. See [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md).

---

## D

**DACI**
Decision-making framework: **D**river (owns the process), **A**pprover (has final say), **C**ontributors (provide input), **I**nformed (notified of outcome). Used to resolve unclear decision ownership. See [`../05_decision_making/stakeholder-alignment.md`](../05_decision_making/stakeholder-alignment.md).

**Data Foundation**
Layer 1 of the AI Product OS. Clean, structured, accessible behavioral and feedback data. Without this, AI has nothing to learn from. No data foundation = no AI Product OS.

---

## E

**Embedding**
A numerical representation of data (text, images, user behavior) that allows AI models to understand meaning and similarity. Used in search, recommendations, and personalization. When two items have similar embeddings, they are considered semantically related.

**Experiment Pipeline**
An infrastructure that continuously runs controlled experiments on a product. Instead of one big launch, features ship to small user segments, are evaluated, and either expand or get killed. Netflix, Spotify, and Airbnb run hundreds of experiments simultaneously.

---

## F

**Feature Flag**
A mechanism that enables or disables a feature for specific users or user segments without deploying new code. Enables gradual rollouts, A/B tests, and instant rollbacks. Common in mature engineering organizations.

**Feedback Loop**
A system where product outputs (user behavior, satisfaction signals) feed back as inputs to improve future product decisions or model performance. Fast feedback loops = faster learning.

---

## G

**Guardrail Metric**
A metric that must not degrade when you're optimizing for another metric. Example: when optimizing for engagement, your guardrail might be "user-reported satisfaction must not drop below X." Guardrails prevent optimization from causing harm elsewhere. See [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md).

---

## I

**ICE Score**
Prioritization framework: **(I)mpact × (C)onfidence × (E)ase**, averaged. Simpler and faster than RICE. Best for early-stage teams or experiments. See [`../02_strategy/prioritization-frameworks/ICE.md`](../02_strategy/prioritization-frameworks/ICE.md).

**Input Metric**
A leading indicator — a metric you can directly influence that predicts movement in your North Star Metric. Example: if your North Star is weekly active users, an input metric might be "users who complete onboarding in first session." See [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md).

---

## J

**JTBD — Jobs to Be Done**
A framework for understanding user motivation. Users "hire" products to accomplish a job: a functional job (what they're trying to do), an emotional job (how they want to feel), and a social job (how they want to be perceived). Focus on the job, not the feature. See [`../01_discovery/user-research-template.md`](../01_discovery/user-research-template.md).

---

## K

**Kano Model**
A framework for classifying features by how they affect user satisfaction: Basic Needs (expected), Performance (more = better), Delighters (unexpected wow), Indifferent (users don't care), Reverse (some users dislike). See [`../02_strategy/prioritization-frameworks/kano-model.md`](../02_strategy/prioritization-frameworks/kano-model.md).

---

## L

**Latency**
In AI systems, how fast a model responds to a request. User-facing AI features with high latency (slow response) degrade the experience. A critical AI metric alongside accuracy.

**LLM — Large Language Model**
An AI model trained on large amounts of text that can generate, summarize, classify, and reason about language. Examples: Claude, GPT-4, Gemini. PMs increasingly use LLMs to accelerate writing, research synthesis, and decision support.

---

## M

**ML — Machine Learning**
A type of AI where a system learns patterns from data rather than following explicitly programmed rules. Most AI features in modern products use ML in some form.

**Model**
In an AI context, a trained system that takes inputs (user data, text, images) and produces outputs (predictions, recommendations, classifications). A recommendation engine is a model. A churn predictor is a model.

---

## N

**North Star Metric**
The single metric that best captures the core value your product delivers to users. Everything your team works on should connect to moving the North Star. Examples: Spotify = time spent listening; Airbnb = nights booked; Slack = messages sent per active team. See [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md).

**NPS — Net Promoter Score**
A measure of user loyalty: "How likely are you to recommend this product?" on a 0–10 scale. Promoters (9–10) minus Detractors (0–6) = NPS. A lagging output metric, not a leading indicator. Useful directionally; not a substitute for behavioral data.

---

## O

**Objective Function**
The mathematical goal a machine learning model is optimizing for. Defining the objective function is one of the most important decisions a PM makes on an AI feature. Optimizing for click-through rate is different from optimizing for long-term retention — and can produce very different (sometimes harmful) user experiences.

**Output Metric**
A lagging indicator — measures outcomes after the fact. Examples: retention, NPS, revenue, churn. Output metrics tell you *what happened*; input metrics help you explain *why* and *what to do*. See [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md).

---

## P

**Personalization**
Adapting a product experience to individual users based on their behavior, preferences, or context. Ranges from simple (showing a user's name) to advanced (fully individualized content rankings trained per user).

**PRD — Product Requirements Document**
A document that defines what a feature is, why it's being built, who it's for, how success is measured, and what's in and out of scope. See [`../03_execution/PRD-template.md`](../03_execution/PRD-template.md).

**p-value**
A statistical measure of whether an A/B test result is likely due to chance. A p-value below 0.05 is the standard threshold for "statistically significant" — meaning there's less than a 5% chance the result was random. Low p-value ≠ large effect size.

---

## R

**RICE Score**
Prioritization framework: **(R)each × (I)mpact × (C)onfidence / (E)ffort**. Better than ICE for teams with more data; accounts for scale of reach. See [`../02_strategy/prioritization-frameworks/RICE.md`](../02_strategy/prioritization-frameworks/RICE.md).

**Reward Signal**
In a reinforcement learning or optimization system, the signal that tells the AI whether it did well or poorly. Designing the right reward signal is a core PM responsibility on AI features. The reward signal directly shapes user experience.

---

## S

**Statistical Significance**
A result is statistically significant when the probability it occurred by chance is below a defined threshold (typically 5% / p < 0.05). Statistical significance does not tell you whether the effect is large enough to matter — that's practical significance.

---

## W

**Working Backwards**
Amazon's product development framework. Start by writing the press release and FAQ for the finished product *before* building anything. Forces clarity on the customer benefit before committing engineering resources. The PM writes the narrative; AI can accelerate the first draft.

---

## Related Resources

- [`what-is-ai-product-os.md`](what-is-ai-product-os.md) — Foundational overview
- [`principles.md`](principles.md) — Mindsets for operating in an AI Product OS
- [`responsible-ai.md`](responsible-ai.md) — Ethical and responsible AI practices
