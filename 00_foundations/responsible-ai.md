# Responsible AI for Product Managers

AI can improve products dramatically — and create real harm if deployed carelessly. This guide gives PMs a practical framework for building AI features that are fair, accountable, and trustworthy.

This is not a compliance checklist. It's a mindset and a set of questions every PM should ask before shipping AI into a product.

---

## Why This Matters for PMs

Responsible AI isn't just a legal or ethics team problem. As the PM, you define:
- **What the AI optimizes for** (the objective function)
- **Who it affects** (the user population and edge cases)
- **How it is presented** (whether users know AI is involved)
- **What happens when it's wrong** (fallbacks, appeals, corrections)

If you don't think about these questions, no one else will.

---

## The Five Questions to Ask Before Shipping Any AI Feature

### 1. What is this AI optimizing for — and what does that incentivize?

Every AI system has an objective function, even if it's implicit. Before shipping:
- State explicitly what the model is optimizing for
- Identify what behavior the model might exhibit to maximize that objective
- Ask: *Could optimizing for this metric create harm to users, even if it improves our numbers?*

**Example:** An AI that optimizes for "time on app" may keep users engaged by showing emotionally provocative content — technically meeting the metric while harming user wellbeing.

**Rule:** Always pair an optimization objective with at least one guardrail metric that protects user wellbeing or fairness.

---

### 2. Who could be harmed — and is that harm distributed fairly?

AI systems often produce different outcomes for different groups of users. Ask:
- Does the model perform worse for certain demographics, languages, or use cases?
- Who is underrepresented in the training data?
- Are errors (false positives, false negatives) more costly for some users than others?

**Common failure modes:**
- A hiring tool that disadvantages non-native English speakers
- A loan recommendation system trained on historically biased approval data
- A content recommendation engine that creates filter bubbles for politically engaged users

**In practice:** Before launch, test AI feature performance across user segments. Don't assume that aggregate performance metrics hide subgroup failures.

---

### 3. Do users know AI is involved?

Transparency is not just ethical — it builds trust. Users deserve to know:
- When they are interacting with an AI (not a human)
- When an AI-generated recommendation is influencing a significant decision (loan, job application, medical triage)
- How to opt out or get a human review

**Transparency spectrum:**

| Level | Example | When Required |
|---|---|---|
| None | AI ranks search results — no disclosure | Generally acceptable for low-stakes UX improvements |
| Ambient | "Personalized for you" label | Recommended for recommendation systems |
| Explicit | "This decision was made by AI" | Required for high-stakes decisions (credit, hiring, healthcare) |
| Explainable | "You were shown this because..." | Best practice for consequential personalization |

---

### 4. What happens when the AI is wrong?

AI systems make mistakes. The question is: what happens to users when they do?

Before shipping, define:
- **Fallback behavior** — What does the product do if the model fails or returns low-confidence output?
- **Error visibility** — Can users tell when the AI got it wrong?
- **Correction path** — How can users report errors and get them corrected?
- **Human review** — For high-stakes decisions, is there a path to human review?

**Rule:** The higher the stakes of the AI decision, the more robust the fallback and correction path must be.

---

### 5. Who is accountable for this AI's outcomes?

AI doesn't make decisions. People who built, deployed, and approved the AI make decisions. Define accountability before launch:

- Who owns the AI feature's outcomes (the PM, not the data scientist)?
- Who reviews performance and fairness metrics on an ongoing basis?
- Who has authority to shut the feature down if harm is detected?
- How will incidents be documented and investigated?

See [Principle 7: Humans Are Accountable for AI Decisions](principles.md).

---

## Bias in AI Systems: A PM Primer

Bias in AI is not a bug — it's a predictable consequence of how models are built. As a PM, you don't need to fix the math. You need to understand where bias enters and what questions to ask your data science team.

### Where Bias Enters

| Stage | Source of Bias | What to Ask |
|---|---|---|
| Data collection | Training data reflects historical human decisions (which may be biased) | "Who is underrepresented in our training data?" |
| Feature selection | Proxy features (zip code, device type) can encode demographic bias | "Are any of our model inputs proxies for protected characteristics?" |
| Objective function | What we optimize for defines who benefits | "Who benefits from this objective, and who doesn't?" |
| Evaluation | Aggregate metrics hide subgroup failures | "How does performance differ across user segments?" |
| Deployment | Some users interact with AI differently (trust, literacy, language) | "Are edge case users being harmed at higher rates?" |

---

## Privacy Considerations

### What PMs Must Know

1. **Collect only what you need.** Every data point you collect is a liability. If you don't have a clear use case for a data type, don't collect it.

2. **Know where your data goes.** If user data is used to train a shared model, users may be unintentionally sharing behavior with competitors or influencing each other in ways they haven't consented to.

3. **Retention limits matter.** Personal data that isn't needed should be deleted. Define retention policies before, not after, you collect data.

4. **AI outputs can leak training data.** Large language models can memorize and surface personal information from training data. If you're fine-tuning on user data, work with your security team on data isolation.

5. **Understand your regulatory context.** GDPR (EU), CCPA (California), and emerging AI-specific regulations vary by geography. Know which apply to your product and users.

---

## The Responsible AI Pre-Launch Checklist

Run through this before any AI feature goes to production:

```
OBJECTIVE & INCENTIVES
[ ] We have stated explicitly what the AI is optimizing for
[ ] We have identified at least one guardrail metric
[ ] We have asked "what behavior does this incentivize?" and are comfortable with the answer

FAIRNESS & HARM
[ ] We have tested model performance across key user segments
[ ] We have identified which errors are most costly and for whom
[ ] We have reviewed training data for representation gaps

TRANSPARENCY
[ ] Users know AI is involved at an appropriate level of disclosure
[ ] High-stakes AI decisions have an explainability mechanism
[ ] Users have a clear opt-out path

FALLBACKS & CORRECTION
[ ] A fallback behavior exists if the model fails or returns low confidence
[ ] Users can report errors
[ ] High-stakes decisions have a human review path

ACCOUNTABILITY
[ ] A named PM owns this feature's outcomes
[ ] Ongoing performance and fairness metrics are defined and owned
[ ] There is a clear incident response plan
[ ] Shutdown criteria are defined in advance
```

---

## AI Prompt: Responsible AI Review

```
I am about to ship an AI feature and want to do a responsible AI review.

Feature description: [describe the AI feature]
What the AI optimizes for: [objective function]
Data used: [what user data the model relies on]
User population affected: [describe who will interact with it]
Stakes: [low / medium / high — what happens if AI is wrong?]

Please help me:
1. Identify the top 3 potential harms this feature could cause to users
2. Identify any user segments who might be disproportionately harmed or underserved
3. Suggest the minimum transparency disclosure appropriate for this feature
4. Recommend the most important fallback behavior to implement
5. Flag any privacy risks I should discuss with my legal/security team
6. Suggest 2-3 guardrail metrics to pair with the primary optimization objective
```

---

## When to Slow Down or Stop

Some situations warrant pausing AI deployment regardless of the business pressure to ship:

- The model cannot be adequately tested across affected user segments before launch
- The error rate is acceptable on average but catastrophic for a specific subgroup
- There is no fallback if the AI fails
- Users have no way to know AI is involved in a consequential decision
- The team cannot answer "who is accountable for this feature's outcomes?"

Shipping fast is a virtue in product management. Shipping fast when you don't understand the harm profile is not.

---

## Related Resources

- [`principles.md`](principles.md) — Principle 7: Humans Are Accountable for AI Decisions
- [`what-is-ai-product-os.md`](what-is-ai-product-os.md) — Layer 5: Human + AI Collaboration
- [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md) — Guardrail metrics
- [`../06_ai_prompts_library/for-claude.md`](../06_ai_prompts_library/for-claude.md) — "Design an AI Feature" prompt (AI & Data section)
