# AI-Assisted Decision Log Template

Use this template to document significant product decisions. A good decision log creates accountability, captures reasoning at the time of decision, and makes retrospectives more honest.

**When to use this:** Any decision that is hard to reverse, affects multiple teams, or involves a significant resource commitment. Capturing AI assistance makes the reasoning transparent and auditable.

---

## Decision Log Entry

### Decision ID
`DEC-[YYYY-MM-DD]-[short-name]` — e.g., `DEC-2025-08-01-drop-android`

### Decision Owner
Name and role of the PM who owns this decision and is accountable for the outcome.

### Date Made
When was this decision finalized?

### Decision Status
`[ ] Draft` `[ ] Final` `[ ] Superseded by [DEC-ID]`

---

## The Decision

**In one sentence, what was decided?**

> Example: *We will delay the Android launch by one quarter to focus engineering capacity on the iOS onboarding flow.*

---

## Context

**What situation or problem triggered this decision?**

Describe in 3–5 sentences: what changed, what pressure or opportunity you're responding to, and why this decision needed to be made now rather than later.

---

## Options Considered

| Option | Description | Key Upside | Key Downside |
|---|---|---|---|
| Option A | | | |
| Option B | | | |
| Option C (status quo) | Do nothing / delay decision | | |

---

## Decision Criteria

What factors mattered most in this decision? List 3–5 criteria and their relative weight.

| Criterion | Weight (High / Med / Low) | Notes |
|---|---|---|
| Impact on North Star Metric | | |
| Engineering effort required | | |
| Reversibility | | |
| Stakeholder alignment | | |
| Time sensitivity | | |

---

## AI Assistance Used

Document how AI was used in making this decision. This creates an audit trail and helps the team evaluate AI judgment over time.

**Model/tool used:** Claude / ChatGPT / Gemini / internal model

**What I asked it to do:**
> Paste the prompt or describe the task

**What it produced:**
> Summarize the AI output in 2–3 sentences

**How it influenced the decision:**
> Did you follow the AI recommendation? Deviate from it? Why?

**AI prompt used:**
```
I need to make a product decision. Here is the context:

Product: [product name]
Decision to make: [describe the choice]
Options I'm considering: [list options]
Success metric affected: [which metrics matter]
Constraints: [time, budget, team capacity, etc.]
Stakeholder concerns: [list any strong opinions from stakeholders]

Please:
1. Evaluate each option against the stated success metric
2. Identify the option with the best risk-adjusted outcome
3. List the top 3 assumptions embedded in your recommendation
4. Flag any option I might be overlooking
5. Suggest what data I should gather before finalizing this decision
```

---

## Final Recommendation and Rationale

**Chosen option:** Option [A / B / C]

**Primary rationale (3–5 sentences):**
Why this option, over the others. Be honest — include the trade-offs you're accepting.

**Key trade-offs accepted:**
- We are accepting [downside X] because [reason]
- We are deferring [consideration Y] until [trigger condition]

**Biggest assumption this decision rests on:**
> If this assumption is wrong, the decision should be revisited.

---

## Risks and Mitigations

| Risk | Probability (H/M/L) | Impact (H/M/L) | Mitigation |
|---|---|---|---|
| | | | |
| | | | |

---

## Success Metrics

How will we know this decision was right? Define measurable outcomes within a specific time window.

| Metric | Baseline | Target | Review Date |
|---|---|---|---|
| | | | |
| | | | |

---

## Stakeholder Sign-Off

| Name | Role | Status | Date |
|---|---|---|---|
| | | `[ ] Approved` `[ ] Objected` `[ ] Informed` | |
| | | `[ ] Approved` `[ ] Objected` `[ ] Informed` | |

---

## Retrospective Notes

*(Fill in after the decision plays out — typically 4–12 weeks later)*

**Was the decision right?**

**What did we learn that we didn't know at decision time?**

**What would we do differently?**

**Was the AI assistance helpful, misleading, or neutral?**

---

## Completed Example

**Decision ID:** `DEC-2025-07-15-kill-csv-import`

**Decision Owner:** Sarah Chen, Senior PM — Data Platform

**In one sentence:** We will remove the CSV import feature from the roadmap and invest the engineering time in a native Salesforce integration instead.

**Context:** CSV import has been in "backlog" for two quarters. Meanwhile, 68% of enterprise sales calls mention Salesforce integration as a deal blocker. The CSV feature was a workaround for this problem, not a solution to it.

**Options considered:**
- Option A: Build CSV import (2 weeks effort, addresses 30% of integration need)
- Option B: Build Salesforce integration (8 weeks effort, addresses 80% of integration need)
- Option C: Do nothing (lose deals, maintain status quo)

**Chosen option:** Option B

**AI assistance:** Used Claude to model the RICE scores for both options using pipeline data from Salesforce. The AI recommended Option B with high confidence. It also flagged that we should validate whether the Salesforce instances at target accounts are on supported API versions — we had not considered this.

**Biggest assumption:** That 80% of the accounts blocked on Salesforce integration will not churn before the 8-week build completes.

---

## Related Resources

- [`stakeholder-alignment.md`](stakeholder-alignment.md) — When the decision has significant stakeholder disagreement
- [`../02_strategy/prioritization-frameworks/RICE.md`](../02_strategy/prioritization-frameworks/RICE.md) — For scoring options quantitatively
- [`../04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md) — For defining success metrics
