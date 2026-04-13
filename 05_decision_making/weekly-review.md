# Weekly Review & Solo PM Cadence

> **Purpose:** A lightweight weekly ritual that keeps a solo PM connected to metrics, decisions, and strategy without becoming a full-time reporting job. Designed for humans working with AI agents as their distributed team.

**Time investment:** 30-60 minutes per week. This is a review cycle, not a planning session.

---

## The Weekly Rhythm (Monday → Friday)

Use this calendar to activate the right AI agent on the right day:

| Day | Focus | Primary Agent | Duration | Output |
|---|---|---|---|---|
| **Monday 9 AM** | Metrics review + OKR check-in | Data Analyst | 15 min | Weekly metrics summary + anomaly flags |
| **Tuesday–Wednesday** | Deep work + execution | PRD Writer, Strategy Advisor | As needed | Features built, decisions logged, PRD refinements |
| **Thursday** | Mid-week sanity check | Data Analyst | 10 min | Intervention check: are we still on track? |
| **Friday 4 PM** | Retrospective + stakeholder comms | Comms Writer | 20 min | Weekly update email/Slack post, lessons learned |
| **Monthly (Last Friday)** | Strategic deep-dive | Strategy Advisor | 60 min | Monthly review (see Section 4 below) |

---

## Weekly Review Template (30 minutes)

Complete this **every Friday at 4 PM**. Copy the template below and fill it in. This becomes your async record of the week.

### Header
- **Week of:** [Monday date, e.g., 2025-01-13]
- **Reviewed by:** [Your name]
- **OKRs in focus this quarter:** [Link to `02_strategy/okrs.md`]

---

### 1. Metrics Check (5 minutes)

**Data Analyst prompt result:** [Paste summary from Monday's metrics analysis]

| Metric | Target | Current | Status | Notes |
|---|---|---|---|---|
| North Star | [X] | [Y] | On track / At risk / Off track | [Explain variance] |
| Input Metric 1 | [X] | [Y] | On track / At risk / Off track | [Explain variance] |
| Input Metric 2 | [X] | [Y] | On track / At risk / Off track | [Explain variance] |
| Guardrail Metric | [X] | [Y] | Healthy / Warning / Critical | [Explain if needed] |

**Key anomalies this week:** [Anything unexpected? Attribution?]

---

### 2. Wins This Week (3 minutes)

What shipped, launched, or completed that moved the needle?

- **Win 1:** [Shipped feature / completed research / resolved blocker]
  - *Impact:* Connected to [which OKR/metric]
  
- **Win 2:** [Shipped feature / completed research / resolved blocker]
  - *Impact:* Connected to [which OKR/metric]

- **Win 3:** (optional)

---

### 3. Blockers & Risks (5 minutes)

What's slowing us down or could derail us next week?

| Blocker | Status | Impact | Mitigation | Owner |
|---|---|---|---|---|
| [Blocker 1] | Open / In progress / Resolved | [Which OKR?] | [What's the plan?] | You / [Agent] |
| [Blocker 2] | Open / In progress / Resolved | [Which OKR?] | [What's the plan?] | You / [Agent] |

---

### 4. Decisions Made (3 minutes)

What non-trivial decisions did you finalize this week? Log them in the decision log (see note below).

| Decision ID | Decision | Owner | Status | Next Review |
|---|---|---|---|---|
| `DEC-YYYY-MM-DD-[name]` | One-line decision statement | You | Final / Draft | [Date] |
| `DEC-YYYY-MM-DD-[name]` | One-line decision statement | You | Final / Draft | [Date] |

**Note:** For detailed decision rationale, expand the decision in `05_decision_making/decision-log-template.md`. This table is just the TL;DR.

---

### 5. Next Week Priorities (5 minutes)

What are the 3 things you're committing to next week?

1. **Priority 1:** [Feature/research/task]
   - *Why:* [Ladder to which OKR?]
   - *Agent(s) involved:* [Data Analyst / PRD Writer / etc.]

2. **Priority 2:** [Feature/research/task]
   - *Why:* [Ladder to which OKR?]
   - *Agent(s) involved:* [Data Analyst / PRD Writer / etc.]

3. **Priority 3:** [Feature/research/task]
   - *Why:* [Ladder to which OKR?]
   - *Agent(s) involved:* [Data Analyst / PRD Writer / etc.]

---

## Monday Morning: Activate the Data Analyst

**Time: 9 AM, 15 minutes**

Paste this prompt into Claude/ChatGPT to get your weekly metrics summary:

```
You are my Data Analyst. Here is this week's metrics data:

[Paste data from your analytics dashboard / CSV / JSON]

Your job:
1. Summarize what happened — movements in our North Star and input metrics
   (Reference: 04_data_and_feedback/metrics-framework.md)
2. Identify any anomalies or unexpected trends — flag things that look off
3. For any KR associated with this week's work: is it tracking to hit the quarter target?
   (Reference: 02_strategy/okrs.md)
4. Suggest what I should pay attention to vs. what's normal noise

Use this format:
- **North Star movement:** [% change, direction]
- **Input metrics:** [List top 2-3 changes]
- **At-risk KRs:** [Any KRs trending away from target?]
- **What needs my attention this week:** [1-2 action items]
- **What's tracking well:** [Reassurance on 2-3 metrics]

Be concise. Use numbers. Avoid fluff.
```

**Action:** Paste this Data Analyst summary into Section 1 of your weekly review template above.

---

## Thursday: Mid-Week Check-In

**Time: 2 PM, 10 minutes**

Quick sanity check: are the three priorities you set for this week still on track?

| Priority | Status | Risk Level | Adjustment Needed? |
|---|---|---|---|
| [Priority 1] | On track / Slipping / Blocked | Low / Medium / High | No / Yes — [What?] |
| [Priority 2] | On track / Slipping / Blocked | Low / Medium / High | No / Yes — [What?] |
| [Priority 3] | On track / Slipping / Blocked | Low / Medium / High | No / Yes — [What?] |

If any priority is blocked or slipping, decide now: fix it, defer it, or ask for help from an AI agent.

---

## Friday Evening: Comms Writer Stakeholder Update

**Time: 4 PM, 20 minutes**

Use this prompt to generate a stakeholder update (email, Slack post, or changelog):

```
You are my Comms Writer. Draft a weekly update based on:

What shipped this week: [List features/fixes from Wins section above]
Key metrics movement: [From metrics check above]
Decisions made: [List from decisions section, link to decision logs]
What's next: [From next week priorities]

Audience: [Engineering team / Leadership / Investors / Customers]
Tone: [Direct and data-driven / Celebratory / Cautious / Transparent]

Write in this format:
- **What happened:** 1 paragraph on key wins
- **By the numbers:** 3-5 key metrics
- **Decisions we made:** 1-2 bullets (with links to full decision logs)
- **What's coming:** 3 bullets on next priorities
- **Blockers we're watching:** 1-2 if relevant

Keep it under 300 words. Lead with what matters most to this audience. No corporate fluff.
```

**Action:** Post this update to your team's async channel or email it to stakeholders.

---

## Monthly Review Template (60 minutes)

**Schedule:** Last Friday of each month at 3 PM

This is a deeper strategic check-in. Use the Data Analyst and Strategy Advisor agents for this.

### Part 1: Metrics Deep-Dive (15 minutes)

Run this prompt with your Data Analyst:

```
You are my Data Analyst. It's end of month. Help me understand:

Here is our performance against the OKRs set for this quarter:
[Paste OKR table from 02_strategy/okrs.md with current status]

Here is 4 weeks of metrics data:
[Paste weekly summaries or dashboard export]

Analyze:
1. For each KR: are we on pace to hit our quarter target? Show the math.
2. Which input metrics are the strongest predictors of KR success?
3. Spot any leading indicators that suggest we'll miss a KR before EOQ?
4. Which guardrail metrics held up? Any drift?
5. Correlate product changes to metric movements: what shipped and what was the impact?

Format as:
- **OKR Status Summary** [% on pace for each]
- **Correlation Insights** [What product work drove the most metric movement?]
- **EOQ Forecast** [Will we hit 0.7 across objectives?]
- **Guardrail Health** [Any concerns?]
- **Recommend Action** [Anything to course-correct now?]
```

**Output:** Paste into Monthly Review Section 1 below.

---

### Part 2: Strategic Review (20 minutes)

Run this prompt with your Strategy Advisor:

```
You are my Strategy Advisor. It's month-end. Help me think strategically:

Our North Star metric: [from metrics-framework.md]
This quarter's OKRs: [from okrs.md]
Month 1 results: [paste OKR scores so far]

Our biggest wins this month:
- [Win 1 and why it mattered]
- [Win 2 and why it mattered]

Our biggest learnings:
- [Learning 1: what did we discover about users/market/execution?]
- [Learning 2: what did we discover about users/market/execution?]

Questions I'm wrestling with:
- [Strategic question 1]
- [Strategic question 2]

Analyze:
1. Are we still betting on the right OKRs or should we pivot?
2. What did our month 1 wins teach us about what works?
3. Red-team our remaining months: what could stop us from hitting our targets?
4. For next quarter, what should we START/STOP/CONTINUE based on month 1?

Format as:
- **Strategic Assessment** [Are OKRs still sound?]
- **Patterns from Month 1** [What's working?]
- **Course Corrections for Months 2-3** [What should we change?]
- **Early Signals for Next Quarter** [What should we start thinking about now?]
```

**Output:** Paste into Monthly Review Section 2 below.

---

### Part 3: Monthly Review Scorecard

| Objective | KR1 Score | KR2 Score | KR3 Score | OKR Score | Forecast EOQ |
|---|---|---|---|---|---|
| [Obj 1] | 0.X | 0.X | 0.X | 0.X | On pace / At risk / Off track |
| [Obj 2] | 0.X | 0.X | 0.X | 0.X | On pace / At risk / Off track |
| [Obj 3] | 0.X | 0.X | 0.X | 0.X | On pace / At risk / Off track |
| **Avg** | | | | **0.X** | |

---

### Part 4: Decisions Made This Month

| Decision ID | Decision | Owner | Status | Impact | Notes |
|---|---|---|---|---|---|
| `DEC-YYYY-MM-DD-[name]` | One-line statement | You | Final | Which OKR? | [Link to full decision log] |
| `DEC-YYYY-MM-DD-[name]` | One-line statement | You | Final | Which OKR? | [Link to full decision log] |

---

### Part 5: Learning Summary

**What are the top 3 learnings from this month?**

1. **Learning:** [Insight about users / market / execution]
   - *How we discovered it:* [What data/feedback triggered this?]
   - *Impact on next month:* [What are we changing?]

2. **Learning:** [Insight about users / market / execution]
   - *How we discovered it:* [What data/feedback triggered this?]
   - *Impact on next month:* [What are we changing?]

3. **Learning:** [Insight about users / market / execution]
   - *How we discovered it:* [What data/feedback triggered this?]
   - *Impact on next month:* [What are we changing?]

---

### Part 6: What to Keep / Start / Stop

**Keep doing:** [Practices, experiments, or initiatives that worked]

**Start doing:** [New experiments or initiatives for next month]

**Stop doing:** [Things consuming energy without ROI]

---

## Integration with Other Templates

These templates work together:

| Template | When to use | Connection to Weekly Review |
|---|---|---|
| `02_strategy/okrs.md` | Quarterly planning | Weekly review checks progress; monthly review tracks pacing |
| `04_data_and_feedback/metrics-framework.md` | Setting metrics hierarchy | Weekly review pulls data from this framework |
| `05_decision_making/decision-log-template.md` | Logging non-trivial decisions | Weekly review links to decision logs; monthly review assesses impact |
| `07_ai_team/ai-team-roster.md` | Assigning AI agents | Weekly rhythm activates specific agents on specific days |

---

## Sample Completed Weekly Review

**Week of:** 2025-01-13
**Reviewed by:** Sarah Chen

### 1. Metrics Check

| Metric | Target | Current | Status | Notes |
|---|---|---|---|---|
| Weekly Active Users (North Star) | 2,500 | 2,380 | At risk | Down 2.4% from last week. Likely due to partial outage Wed 1-15. Recovered by Thursday. |
| Onboarding completion rate (Input) | 65% | 62% | On track | New onboarding flow variant B showing +5% vs. control |
| Feature adoption (Input) | 40% | 41% | On track | Exceeded target — good sign |
| API error rate (Guardrail) | < 1% | 0.3% | Healthy | No concerns |

**Key anomalies:** Wed outage caused 1.2k DAU dip. Incident logged. New onboarding variant outperforming control — KR1.1 tracking strong.

### 2. Wins This Week
- **Win 1:** Shipped onboarding redesign (variant B). 62% completion vs. 57% baseline.
  - *Impact:* Direct contribution to KR1.1 (onboarding completion to 65%)
  
- **Win 2:** Resolved API timeout issue that caused Wed outage.
  - *Impact:* Guardrail metric (error rate) protected; customer trust maintained

- **Win 3:** Completed competitive analysis on 3 new entrants in our space.
  - *Impact:* Input to next quarter strategy planning

### 3. Blockers & Risks

| Blocker | Status | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Slow analytics pipeline delays Monday metrics pull | In progress | Mid KR pacing visibility | Escalated to engineering; ETA fix Thursday | Engineering lead |
| New infrastructure cost 2x budget projection | Open | Q2 planning / revenue assumptions | Reviewing usage patterns; may need to optimize | You |

### 4. Decisions Made

| Decision ID | Decision | Owner | Status | Next Review |
|---|---|---|---|---|
| `DEC-2025-01-15-rollout-variant-b` | Roll out onboarding variant B to 100% (from 20% test) | Sarah | Final | 2025-01-22 |

### 5. Next Week Priorities

1. **Priority 1:** Monitor onboarding variant B rollout and validate 62% completion holds at scale
   - *Why:* Direct path to KR1.1 (70% completion by EOQ)
   - *Agent(s) involved:* Data Analyst (daily tracking), QA Thinker (edge cases)

2. **Priority 2:** Finish competitive analysis report and share with Strategy Advisor for positioning recommendations
   - *Why:* Input to Q2 strategic planning
   - *Agent(s) involved:* Competitive Intel, Strategy Advisor

3. **Priority 3:** Align with engineering on API scaling plan for Q2
   - *Why:* Guardrail metric (error rate) protection; OKR2 success depends on infrastructure reliability
   - *Agent(s) involved:* PRD Writer (spec out scaling requirements)

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails | Instead Do |
|---|---|---|
| Weekly review becomes a venting session | Complaints without data or actions → nothing changes | Anchor every point in metrics / decisions / next steps |
| Metrics check without context | Numbers without narrative → false alarms | Always ask why: What shipped? What changed? Is this expected? |
| Too many priorities | 10 priorities = 0 priorities → chaos | Strictly limit to 3 priorities. If something urgent comes up, swap it with a lower-priority item. |
| Stakeholder updates buried in email | Leadership doesn't stay informed → surprises later | Short, regular Friday updates. Keep async. Link to full decision logs for anyone who wants detail. |
| Monthly review skipped | Strategy drifts; OKRs become disconnected from reality | Schedule it. Treat it like a board meeting. Non-negotiable. |
| Decision logs never reviewed | Decisions pile up; no accountability; same mistakes repeat | Monthly: review 2-3 decisions made and assess impact (right/wrong? Key assumptions hold?) |

---

## Prompts Library

### Data Analyst: Weekly Metrics Summary

```
You are my Data Analyst. Here is this week's metrics data:

[Paste CSV / JSON / dashboard screenshot]

Summarize:
1. **North Star movement:** [% change and direction]
2. **Top input metric changes:** [2-3 biggest movers]
3. **At-risk OKRs:** [Any KRs trending away from target?]
4. **Anomalies:** [Unexpected data points with hypotheses]
5. **What needs attention:** [1-2 things I should focus on]
6. **What's tracking well:** [Reassurance on 2-3 metrics — these are fine]

Format:
- Use bullet points, not paragraphs
- Include actual numbers (% change, trends)
- Flag statistical significance where relevant
- Connect to OKRs: which KR does each metric inform?

Be concise and data-driven. Assume I know our metrics framework. No fluff.
```

### Data Analyst: Monthly Pacing Check

```
You are my Data Analyst. End of month check.

Our OKRs for the quarter:
[Paste OKR table from 02_strategy/okrs.md]

Month 1 results (paste actual values for each KR):
[Paste current scores]

Analysis:
1. Calculate: for each KR, am I on pace to hit the quarter target? Show the math.
   - If I'm at X after 1 month, I should be at Y after 3 months. Am I on track?
2. Which input metrics are predictive of hitting this KR?
3. Any early warning signs that I'll miss a KR if I don't course-correct?
4. Should I adjust my plan for months 2-3?

Format:
- **OKR Pacing:** [Summarize for each]
- **Forecast:** Will I hit 0.7 across the quarter?
- **Recommend Action:** [If not on pace, what should I change?]
```

### Strategy Advisor: Monthly Strategic Check-in

```
You are my Strategy Advisor. End of month strategic review.

Our North Star: [metric name, target for year]
This quarter's OKRs: [paste OKRs]
Month 1 pacing: [paste OKR scores]

Month 1 surprises:
- User feedback: [what did users tell us?]
- Competitive moves: [what did competitors do?]
- Metric surprises: [what moved unexpectedly?]

Questions I'm wrestling with:
- [Strategic question]
- [Strategic question]

Analyze:
1. Are these OKRs still the right bets, or should we pivot?
2. What patterns from month 1 tell us about what works?
3. What should we START/STOP/CONTINUE based on early signals?
4. For next quarter, what should we keep thinking about?

Think like a seasoned VP. Be direct. Challenge assumptions.
```

### Comms Writer: Weekly Stakeholder Update

```
You are my Comms Writer. Draft a weekly update for leadership/team/customers.

What shipped this week:
- [Feature 1: brief description and impact]
- [Feature 2: brief description and impact]

Key metrics:
- North Star: [actual → target] ([% change])
- [Input metric 1]: [actual → target] ([% change])
- [Input metric 2]: [actual → target] ([% change])

Decisions made:
- [Decision 1: one-liner with link to decision log]
- [Decision 2: one-liner with link to decision log]

What's next:
- [Priority 1]
- [Priority 2]
- [Priority 3]

Audience: [Engineers / Leadership / Investors / Customers]
Tone: [Direct / Celebratory / Cautious]

Write concisely (< 300 words). Lead with what matters to this audience. Use numbers. Link to detailed docs.
```

---

## Next Steps

1. **Bookmark this page.** You'll reference it weekly.
2. **Copy the Weekly Review template** into your notes/wiki and do it every Friday at 4 PM.
3. **Set up recurring calendar blocks:**
   - Monday 9 AM: Metrics check (15 min)
   - Thursday 2 PM: Mid-week check-in (10 min)
   - Friday 4 PM: Full review + comms (20 min)
   - Last Friday of month 3 PM: Monthly deep-dive (60 min)
4. **Create a folder** for your weekly reviews so you build a historical record. (Patterns over time are gold for retrospectives.)
5. **Link from your OKRs document** so you're reviewing progress toward quarterly goals every week.

---

## Related Resources

- [`02_strategy/okrs.md`](../02_strategy/okrs.md) — Quarterly OKR setting and tracking
- [`04_data_and_feedback/metrics-framework.md`](../04_data_and_feedback/metrics-framework.md) — Metrics hierarchy (North Star → Input/Output → Guardrail)
- [`05_decision_making/decision-log-template.md`](decision-log-template.md) — Log decisions and track outcomes
- [`07_ai_team/ai-team-roster.md`](../07_ai_team/ai-team-roster.md) — AI agents and their activation prompts
- [`stakeholder-alignment.md`](stakeholder-alignment.md) — When decisions have stakeholder disagreement
