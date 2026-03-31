# Stakeholder Alignment Framework

Misaligned stakeholders are one of the most common reasons good product decisions fail. This framework gives you a repeatable process for getting alignment — and using AI to prepare for it.

**When to use this:** Before presenting a major roadmap decision, a scope cut, a priority shift, or any initiative where two or more stakeholders have competing interests.

---

## Why Alignment Fails

Most alignment failures are not about logic — they're about one of these:

1. **Different information** — Stakeholders are working from different data sets
2. **Different success metrics** — Sales optimizes for ARR; engineering optimizes for stability; they both think they're right
3. **Unspoken concerns** — The stated objection is not the real objection
4. **Timing** — The right decision presented at the wrong moment
5. **Feeling left out** — People resist decisions they weren't part of making

AI can help you diagnose which of these is at play and prepare accordingly.

---

## Step 1: Map Your Stakeholders

Before any alignment conversation, build a stakeholder map. Be honest — especially about power and resistance.

| Stakeholder | Role | What They Care About Most | Current Position | Influence Level |
|---|---|---|---|---|
| [Name] | [Role] | [Their primary metric or concern] | `Support / Neutral / Resist` | `High / Med / Low` |
| | | | | |
| | | | | |

**AI Prompt: Stakeholder Analysis**
```
I'm preparing for a stakeholder alignment discussion on the following product decision:

Decision: [describe the decision]
Key stakeholders involved: [list names and roles]
What I know about each stakeholder's priorities: [describe]

For each stakeholder, help me:
1. Identify their likely primary concern about this decision
2. Identify the secondary / unstated concern they might not voice directly
3. Suggest how to frame the decision in terms of their specific goals
4. Flag any stakeholder whose concern I may be underestimating
```

---

## Step 2: Diagnose the Type of Disagreement

Not all disagreements need the same response. Use this matrix to categorize the conflict before choosing your approach.

| Type | Description | How to Address |
|---|---|---|
| **Information gap** | They'd agree if they had the same data | Share data; give time to absorb |
| **Values conflict** | They have a genuinely different view of what matters | Escalate or negotiate trade-offs explicitly |
| **Relationship/trust issue** | They don't trust your judgment or process | Slow down; involve them earlier |
| **Risk tolerance gap** | You're more willing to accept the risk than they are | Quantify risk; propose mitigations |
| **Authority ambiguity** | It's unclear who owns this decision | Clarify DACI before proceeding |

---

## Step 3: Prepare Your Alignment Narrative

A good alignment narrative is not a presentation — it's a story with a clear recommendation, honest trade-offs, and a specific ask.

**Structure:**

1. **Start with shared goals** — What does everyone in the room agree they want?
2. **Name the tension** — What is the real trade-off at the center of this decision?
3. **Show the data** — What does the evidence say?
4. **State your recommendation clearly** — Don't bury the lead
5. **Acknowledge what you're giving up** — Being honest about trade-offs builds trust
6. **Make a specific ask** — "I need a decision by Friday" is better than "I wanted to share an update"

**AI Prompt: Alignment Narrative Draft**
```
I need to present a product recommendation to stakeholders who have conflicting interests.

My recommendation: [describe what you want to do]
Primary supporter: [name/role and why they support it]
Primary resistor: [name/role and why they resist it]
The core tension: [describe the competing priorities]
Key data I have: [list 2-3 data points]

Please draft an alignment narrative that:
1. Opens by acknowledging both parties' goals as valid
2. Frames the decision around shared objectives
3. Presents the data in a way that is hard to dismiss
4. Clearly states the recommendation and what it trades off
5. Anticipates the top 2 objections and pre-empts them
6. Ends with a specific, time-bound ask

Keep it concise — this will be presented verbally in 10 minutes or less.
```

---

## Step 4: Run the DACI for Contested Decisions

When alignment is stuck, the real problem is often unclear decision ownership. Use DACI to force clarity.

| Role | Name | Responsibility |
|---|---|---|
| **Driver** | | Owns the process; responsible for getting a decision made |
| **Approver** | | Has final say; the decision cannot proceed without their sign-off |
| **Contributors** | | Provide input; do not have veto power |
| **Informed** | | Notified of the outcome; not part of the decision |

**Rule:** There can only be **one Approver**. Multiple approvers = no approver.

If two people both believe they are the Approver on the same decision, this must be escalated and resolved before the decision can move forward.

---

## Step 5: Handle Objections

Use this framework to categorize and respond to objections:

| Objection Type | Example | Response Approach |
|---|---|---|
| **Data objection** | "I don't believe those numbers" | Validate or update data; agree on shared source of truth |
| **Risk objection** | "This feels too risky" | Quantify the risk; propose a reversible version or pilot |
| **Priority objection** | "We have more important things to do" | Show the opportunity cost of not doing this |
| **Trust objection** | "We've tried this before and it failed" | Acknowledge the history; explain what is different now |
| **Scope objection** | "This is too big / too small" | Offer a phased approach |

**AI Prompt: Objection Prep**
```
I am going to present the following recommendation:
[Describe recommendation]

The stakeholder most likely to object is [name/role]. Their typical concerns are [describe].

Generate the 5 most likely objections they will raise, ranked by likelihood. For each:
1. State the objection clearly (in their voice, not mine)
2. Identify whether it is a data, risk, priority, trust, or scope objection
3. Give me a 2-3 sentence response that acknowledges their concern before countering it
4. Suggest a concession or compromise I could offer without abandoning the core recommendation
```

---

## Step 6: Document the Outcome

After the alignment conversation, document:

- **What was decided** — Even a "no decision" is a decision
- **Who agreed / who objected** — Don't hide disagreement; note it with their specific concern
- **Conditions on the decision** — "Approved, subject to X"
- **Next steps with owners and dates**

Pair with the [`decision-log-template.md`](decision-log-template.md) for major decisions.

---

## Common Mistakes

| Mistake | Why It Fails | Better Approach |
|---|---|---|
| Presenting a recommendation without a recommendation | Stakeholders fill the vacuum with their own agenda | Always have a clear point of view |
| Seeking consensus instead of alignment | Consensus requires everyone to agree; alignment requires everyone to commit | Get commitment, not agreement |
| Resolving objections in the room on the spot | Improvised concessions create new problems | Pre-plan your concessions; don't ad-lib |
| Skipping the informal conversations | Surprises in a meeting cause resistance | Align 1:1 before the group meeting |
| Using AI output directly without adapting it | Stakeholders can tell when something wasn't written by you | Use AI to prepare, then make it yours |

---

## Related Resources

- [`decision-log-template.md`](decision-log-template.md) — Document the decision after alignment
- [`../03_execution/PRD-template.md`](../03_execution/PRD-template.md) — The PRD is often the artifact that triggers alignment
- [`../06_ai_prompts_library/for-claude.md`](../06_ai_prompts_library/for-claude.md) — Communication and stakeholder prompts
