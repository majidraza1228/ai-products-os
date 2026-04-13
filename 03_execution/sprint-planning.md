# Sprint/Cycle Planning for Solo PMs with AI Agents

> **Purpose:** A sprint in the AI Product OS is not a traditional scrum ceremony—it's a 2-week cycle where you, as the solo PM, align with your AI agent team around clear goals, ship measurable outputs, and learn fast.

---

## Why 2-Week Cycles?

- **Long enough to ship real work** (1 week is too fragile)
- **Short enough to adapt** (1 month loses momentum)
- **Matches AI iteration pace** (agents can complete full workflows: research → strategy → PRD → review)
- **Sustainable for solo PMs** (rhythm without burnout)

---

## The Cycle at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    2-Week Cycle                              │
├─────────────────────────────────────────────────────────────┤
│ Monday     │ Cycle Planning (1-2 hours)                      │
│ Tue-Wed    │ Deep work with agents (PRD, research, strategy) │
│ Thursday   │ Mid-cycle checkpoint (30 min standup)           │
│ Fri (EOD)  │ Cycle review + stakeholder update              │
│ Fri-Sat    │ Planning buffer for next cycle                  │
└─────────────────────────────────────────────────────────────┘
```

---

## Section 1: Cycle Planning Template

Use this template at the **start of each 2-week cycle** to align your AI team and yourself on the work ahead.

### Cycle Header

| Field | Value |
|-------|-------|
| **Cycle Number** | Spring 2026, Cycle X |
| **Dates** | Mon, [Date] — Fri, [Date] |
| **PM Owner** | [Your name] |
| **OKR(s) this maps to** | [Reference from 02_strategy/okrs.md] |
| **Status** | Planning / In Progress / Complete |
| **Priority Level** | P0 (Critical) / P1 (High) / P2 (Medium) |

---

### Cycle Goal (singular, ambitious)

*What is the ONE most important thing we're trying to accomplish this cycle?*

**Goal Statement:**
- Start with: "By end of this cycle, we will have..."
- Be specific: Ship a feature, validate an assumption, hit a metric, resolve a critical blocker
- Avoid: Multiple conflicting goals, vague outcomes like "progress" or "explore"

**Why this goal? (Context for agents)**
- How does this map to our product vision?
- What user problem or strategic bet does it unlock?
- What happens if we don't do this?

**Success Definition:**
- What does "done" look like? (Be brutally specific)
- What's the measurable outcome?

**Example:**
```
Goal: Ship user invitation system so teams can collaborate in real-time
Why: Currently users work in isolation; sharing requires manual export/import
Success: System shipped, 5+ beta teams added collaborators, zero critical bugs at launch
```

---

### Key Deliverables

*What will we actually ship or complete? (2-4 items, ordered by dependency)*

| # | Deliverable | Type | Owner (Agent) | Status | Notes |
|---|---|---|---|---|---|
| 1 | [Deliverable name] | Feature / Research / PRD / Data Report / Design | [Agent role] | Pending | What it is, not how to do it |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |

**Type Legend:**
- **Feature:** Code shipped to production or staging
- **Research:** User research, competitive analysis, or data study
- **PRD:** Product requirements document, specs, or decision
- **Design:** Wireframes, prototypes, or design system updates
- **Data Report:** Metrics analysis, experiment results, or product health check

**Owner Examples:**
- **PRD Writer** → First drafts, specs, user stories
- **Research Lead** → Interview synthesis, insight reports, personas
- **Strategy Advisor** → Prioritization decisions, roadmap advice
- **Data Analyst** → Metrics analysis, experiment validation
- **Competitive Intel** → Feature comparisons, market positioning
- **QA & Edge Case Thinker** → Risk assessment, edge case documentation
- **Comms Writer** → Updates, announcements, stakeholder briefs

---

### AI Agent Assignments

*Map each agent to their cycle responsibilities. Be explicit about inputs and expected outputs.*

#### [Agent 1 Role] — [Agent name, if you've named them]

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | What are they working on? |
| **Key inputs** | What you'll feed them (research, data, context) |
| **Expected outputs** | Specific deliverables (PRD draft, research summary, report) |
| **Activation prompt link** | Reference from 07_ai_team/ai-team-roster.md |
| **Handoff to** | Which agent receives their output next? |

**Example:**
```
Research Lead
- Primary: Conduct user interviews with 5 current users about collaboration pain points
- Inputs: Interview guide, user list, previous research
- Outputs: 1-page research summary, 3 persona updates, top 5 pain points ranked
- Activation: Use "Discovery Agent" prompt from roster
- Handoff: → Strategy Advisor (prioritize which pain point to solve first)
```

#### [Agent 2 Role]

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | |
| **Key inputs** | |
| **Expected outputs** | |
| **Activation prompt link** | |
| **Handoff to** | |

#### [Agent 3 Role]

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | |
| **Key inputs** | |
| **Expected outputs** | |
| **Activation prompt link** | |
| **Handoff to** | |

---

### Success Criteria (Measurable + Human)

*How will you know the cycle was successful?*

| Criterion | Target | How You'll Measure | Owner |
|---|---|---|---|
| **OKR progress** | % of goal achieved | Data dashboard / manual check | Data Analyst |
| **Deliverables shipped** | All 4 on time | Shipping checklist | You |
| **No critical blockers** | Zero P0 issues remain | Blocker log | You |
| **Stakeholder alignment** | [Stakeholder] approves direction | Written feedback | Comms Writer |
| **Team velocity** | [Number] story points / [metric] | Tracking system | You |
| **Learning captured** | All decisions logged | Decision log entries | You |

**Example targets:**
- ✅ All 3 PRDs approved by engineering
- ✅ Research study with 10+ interviews completed
- ✅ Feature shipped and 5+ beta users onboarded
- ✅ A/B test reaches statistical significance
- ✅ Zero critical bugs post-launch

---

## Section 2: Daily Standup Format (Solo PM + AI Team)

Run this every morning (5-10 minutes) to stay aligned with your agents.

### Daily Standup Template

**Date:** [Day of week, Date]  
**Cycle:** [Cycle X]  

#### What's the Plan Today?

*What are you and your agents shipping today?*

| Agent / Task | Today's Output | Priority |
|---|---|---|
| [Agent name] | [What they'll produce] | P0/P1/P2 |
| [Agent name] | [What they'll produce] | P0/P1/P2 |
| Me (PM) | [Your focus] | P0/P1/P2 |

**Example:**
```
Research Lead | Interview notes from 3 users, synthesis started | P0
PRD Writer | Draft PRD for invitation feature | P1
Me (PM) | Review research, unblock design dependencies | P0
```

#### Blockers / Dependencies

*What's stuck? What are we waiting for?*

| Blocker | Impact | Owner | Unblock by |
|---|---|---|---|
| [Issue] | Delays [deliverable] | [Agent/You] | [Date/Action] |

**Example:**
```
Design spec for buttons not finalized | Blocks PRD Writer from completing specs | You + Design agent | Tuesday EOD
```

#### What Changed Since Yesterday?

*Any scope changes, prioritization shifts, or new info?*

- [Change 1]
- [Change 2]

#### Confidence Check

*Rate your confidence 1-5 that you'll hit the cycle goal:*

**Confidence: [1-5]/5**

*If <3, what do you need to course-correct?*

---

## Section 3: Mid-Cycle Checkpoint (Thursday, 30 min)

Run this **halfway through the 2-week cycle** to course-correct before it's too late.

### Mid-Cycle Checkpoint Template

**Cycle:** [Cycle X]  
**Date:** [Thursday of cycle]

#### Progress Snapshot

| Deliverable | % Complete | On Track? | Notes |
|---|---|---|---|
| [Deliverable 1] | 50% | ✅ / ⚠️ / ❌ | What's on track, what's slipping? |
| [Deliverable 2] | 75% | ✅ / ⚠️ / ❌ | |
| [Deliverable 3] | 25% | ✅ / ⚠️ / ❌ | |

#### Blockers & Fast Fixes

*Are we hitting any snags? How do we fix them before Friday?*

| Blocker | Severity | Fix | Who | Deadline |
|---|---|---|---|---|
| [Issue] | P0/P1/P2 | [Action] | [Agent/You] | [When?] |

#### Agent Performance Check

*Is each agent delivering quality work? Do we need to adjust inputs or prompts?*

| Agent | Quality | Feedback | Adjustment for Next Cycle |
|---|---|---|---|
| [Agent name] | Good / Fair / Poor | What worked? What didn't? | Refine prompt? Change inputs? |
| [Agent name] | | | |

**Example:**
```
Research Lead | Good | Interviews were deep but synthesis took longer than expected | Next cycle: provide template for faster synthesis
PRD Writer | Fair | Draft was solid but had 15+ edge cases missed | Next cycle: add QA & Edge Case agent earlier in flow
```

#### Scope Adjustment: Stay or Cut?

*Can we hit the cycle goal with current scope, or do we need to cut something?*

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Ship everything on time** | All goals met, delivers full value | Risk of low quality or burnout | |
| **Cut 1 deliverable** | Reduce risk, improve quality | Miss part of goal | |
| **Extend cycle by 1 week** | More runway, less stress | Delays other work downstream | |

**Decision: [What will you do?]**

#### Learning So Far

*What are you learning that should shape next cycle?*

- [Insight 1]
- [Insight 2]
- [Insight 3]

**Example:**
```
- Users care more about speed than collaboration breadth — prioritize next
- Design spec clarity directly impacts PRD Writer's output quality
- Research agent works better with annotated transcripts vs. raw audio
```

---

## Section 4: Connecting to OKRs

Your sprint goals should **ladder up** to quarterly/annual OKRs. Reference your 02_strategy/okrs.md document.

### OKR → Sprint Goal Framework

**Quarterly OKR:** [From okrs.md]
```
Objective: [Strategic outcome]
Key Result 1: [Measurable outcome]
Key Result 2: [Measurable outcome]
Key Result 3: [Measurable outcome]
```

**How This Sprint Contributes:**
- **Deliverable 1** → Impacts KR[X] by [specific mechanism]
- **Deliverable 2** → Impacts KR[Y] by [specific mechanism]
- **Deliverable 3** → De-risks assumption needed for KR[Z]

**Example:**
```
Quarterly OKR:
  Objective: Increase user collaboration by 50%
  KR1: 40% of new signups invite teammates
  KR2: Average team size grows from 1.2 → 2.0 members
  KR3: Collaboration feature adoption hits 60%

This Sprint:
- Ship invitation system → Directly enables KR1 (can't invite if no system)
- User research on team composition → De-risks assumption that 2.0 is the right target
- Design collaboration UX → Enables KR3 adoption tracking
```

### Impact Hypotheses

*For each deliverable, state your hypothesis about how it impacts your OKRs.*

| Deliverable | Hypothesis | How You'll Know | Timeline |
|---|---|---|---|
| [Deliverable] | "If we ship X, then Y will happen because Z" | What metric will move? | How long to see impact? |

**Example:**
```
User Invitation System | If we ship invitations, 30%+ of new users will invite teammates because collaboration is a natural behavior | Track % of users who send invites within 7 days of signup | 2-3 weeks post-launch
```

---

## Section 5: AI Prompts for Sprint Planning

### Prompt 1: Strategy Advisor — Sprint Prioritization

Use this to decide **what goes into the sprint**.

```
You are my Strategy Advisor. Help me plan the next 2-week sprint.

Here's my context:
- Quarterly OKRs: [Paste from okrs.md]
- Product Vision: [Link to vision canvas or 1-2 sentence description]
- Current blockers: [What's preventing progress?]
- Capacity: [# of AI agents available, estimated capacity]
- Market/user context: [Recent competitive moves, user feedback, metrics]

Backlog of possible work:
[List 6-10 potential sprint goals]

Please recommend:
1. The SINGLE most impactful goal for this sprint (explain why)
2. The 3-4 deliverables required to achieve that goal
3. Which OKR(s) this sprint ladders up to and how
4. The biggest risk to delivering this goal — how do we mitigate?
5. What should we explicitly NOT do this sprint (and why)?

Be direct. Optimize for velocity and learning, not perfection.
```

### Prompt 2: PRD Writer — Fast PRD Generation

Use this to **quickly convert a sprint goal into a working PRD**.

```
You are my PRD Writer. Generate a PRD for this sprint deliverable.

Context:
- Sprint goal: [Goal statement]
- Target user: [Persona or user description]
- Problem: [What user problem does this solve?]
- Desired outcome: [What should change for users?]
- Technical constraints: [Any limitations?]
- Timeline: [2-week sprint]

Using our PRD-template.md, generate:
1. Problem statement (2-3 sentences, grounded in research)
2. Solution overview (how it works, 1 page)
3. User stories (5-7, must-haves only for MVP)
4. Success metrics (map to our metrics-framework.md)
5. Edge cases & risks (top 5)
6. Open questions to resolve

Flag any assumptions I should validate before we build.
Keep it concise — this is a sprint document, not a thesis.
```

### Prompt 3: Research Lead — Validate Sprint Assumptions

Use this to **pressure-test if you have enough evidence to sprint**.

```
You are my Research Lead. Help me validate if we have enough evidence to proceed with this sprint goal.

Sprint goal: [Goal statement]
Current evidence:
- User research: [What do we know about user behavior?]
- Metrics: [What does current data show?]
- Competitive landscape: [What are competitors doing?]
- Team feedback: [What does our team think?]

Please analyze:
1. What assumptions are we making that could be wrong?
2. Which assumption is the riskiest? How confident are we (1-10)?
3. What's the fastest way to validate the riskiest assumption?
4. If the assumption is WRONG, what happens to the sprint goal?
5. Should we proceed as-planned, or do a quick validation sprint first?

Be conservative. If confidence is <6/10 on a critical assumption, flag it.
```

### Prompt 4: Data Analyst — Sprint Baseline Metrics

Use this to **understand your current metrics before the sprint**, so you can measure impact after.

```
You are my Data Analyst. Set up the baseline metrics for this sprint.

Sprint goal: [Goal statement]
Success metrics (from PRD): [List the metrics we want to improve]

Please:
1. Get current baseline for each metric (as of today)
2. Identify what data sources we'll need to monitor during the sprint
3. Flag any metrics that might be noisy or slow-moving
4. Recommend sample size for any A/B tests planned this sprint
5. Create a simple dashboard design we can check weekly

Use our metrics-framework.md hierarchy (North Star → Input → Output → Guardrail).
```

### Prompt 5: QA & Edge Case Thinker — Pre-Build Risk Review

Use this to **stress-test the PRD before engineering handoff**.

```
You are my QA & Edge Case Thinker. Review this PRD before we build.

[Paste PRD from sprint]

Please identify:
1. The top 5 edge cases users might hit
2. Scenarios where this feature could fail or frustrate users
3. Data, permissions, or scale risks
4. The one thing we might ship that we'll regret (be blunt)
5. Test scenarios we MUST cover before launch

Assume the engineering team won't catch everything — help me catch it now while it's cheap to fix.
```

---

## Section 6: End-of-Cycle Review & Retro

Run this on **Friday EOD** to capture learnings and handoff to next cycle.

### Cycle Review Template

**Cycle:** [Cycle X]  
**Dates:** [Mon—Fri]

#### Cycle Goals: Hit or Miss?

| Goal | Status | % Complete | Notes |
|---|---|---|---|
| [Primary goal] | ✅ Met / 🟡 Partial / ❌ Missed | [%] | Why? What changed? |

#### Deliverables: What Shipped?

| Deliverable | Status | Launch Date | Bugs/Issues | Next Steps |
|---|---|---|---|---|
| [Delivered 1] | ✅ / 🟡 / ❌ | [Date] | [Any issues found?] | What's in next cycle? |
| [Delivered 2] | | | | |

#### Metrics Impact (First Look)

*This is early data; full impact takes weeks/months to measure.*

| Metric | Baseline | Current | Change | On Track for KR? |
|---|---|---|---|---|
| [Metric 1] | [Before] | [After] | [+X%] | ✅ / 🟡 / ❌ |
| [Metric 2] | | | | |

#### Agent Performance Review

*How did each agent perform? What should we improve next cycle?*

| Agent | Output Quality | Efficiency | Feedback | Improvement for Next Cycle |
|---|---|---|---|---|
| [Agent name] | Good/Fair/Poor | Fast/On-time/Slow | What worked well? | Change inputs, refine prompt, etc. |
| [Agent name] | | | | |

#### What Worked This Cycle

- [Success 1]
- [Success 2]
- [Success 3]

#### What Didn't Work (and How to Fix It)

| What Failed | Why | Fix for Next Cycle |
|---|---|---|
| [Issue] | Root cause | Action |

**Example:**
```
Research synthesis took too long | Agent generated 5 pages when we needed 1 | Next time: provide concise template upfront; ask for "1-page summary only"
PRD had many review rounds | Unclear acceptance criteria in early draft | Next time: add QA & Edge Case agent at PRD draft stage, not after
Sprint scope crept | Added 2 deliverables mid-cycle | Next time: freeze scope by Wednesday; anything else goes to next cycle
```

#### Learnings for Strategy

*What did you learn about users, the product, or the market this cycle?*

- [Learning 1] — How it changes strategy
- [Learning 2]
- [Learning 3]

#### Stakeholder Update

*Draft a 2-3 paragraph update for investors, leadership, or your team.*

Use Comms Writer prompt:

```
You are my Comms Writer. Draft a brief cycle update for [stakeholder].

Cycle results:
- Goal: [What we aimed for]
- Status: [Did we hit it?]
- What shipped: [List deliverables]
- Metrics: [Early impact data]
- What's next: [Next cycle direction]
- Any surprises: [Market moves, user feedback shifts]

Tone: [Direct and data-driven / Celebratory / Cautious]
Keep it to 2-3 paragraphs. Lead with outcomes, not activities.
```

---

## Section 7: Sprint Planning Checklist

Use this before **every cycle kickoff** to make sure you're ready.

### Pre-Cycle Checklist (Friday before sprint)

- [ ] **OKRs reviewed** — Current OKRs are clear and aligned (see 02_strategy/okrs.md)
- [ ] **Backlog prioritized** — Top 5-10 items ranked by impact
- [ ] **Research available** — Recent user research, metrics, or competitive intel to inform sprint
- [ ] **Agents briefed** — Each agent understands their role for this cycle
- [ ] **Risks identified** — Potential blockers documented and mitigations planned
- [ ] **Success metrics defined** — How we'll measure if the sprint worked
- [ ] **Stakeholders aligned** — Key stakeholders know what's coming and support the goal
- [ ] **Capacity checked** — We're not overcommitting; agents have realistic workload

### Cycle Kickoff (Monday morning)

- [ ] **Cycle Planning doc complete** — Use template in Section 1
- [ ] **Agent assignments clear** — Each agent knows what they're building, inputs ready
- [ ] **Daily standup scheduled** — Set calendar recurring event
- [ ] **Mid-cycle checkpoint scheduled** — Thursday 30-min standup
- [ ] **End-of-cycle retro scheduled** — Friday EOD review
- [ ] **Blockers logged** — Any known dependencies or risks tracked
- [ ] **Team on same page** — Kick-off sync with all agents (even if async, post written summary)

---

## Section 8: Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails | Instead Do |
|---|---|---|
| **Too many sprint goals** | Agents get confused, nothing ships well | Pick ONE primary goal per cycle |
| **Vague deliverables** | "Improve collaboration" is not a deliverable | "Ship user invitation system" is |
| **Agent assignments mid-sprint** | Wasted time, context-switching | Assign agents before sprint starts |
| **Skipping mid-cycle checkpoint** | Problems go undetected until Friday | 30-min Thursday check-in to course-correct |
| **No OKR connection** | Sprints drift from strategy | Explicitly map each sprint goal to OKRs |
| **Reviewing output without requesting revisions** | Low quality ships | Always give feedback, ask for refinement |
| **Overloading agents** | Burnt-out prompts, mediocre output | Estimate conservatively; agents are tools, not infinite |
| **Not capturing learnings** | Same mistakes next cycle | Log what you learned, update prompts/processes |

---

## Example: Complete Sprint (Filled-In Template)

### Cycle Header

| Field | Value |
|---|---|
| **Cycle Number** | Spring 2026, Cycle 3 |
| **Dates** | Mon, Apr 14 — Fri, Apr 25 |
| **PM Owner** | You |
| **OKR(s) this maps to** | Q2 OKR#2: Increase team collaboration adoption to 50% |
| **Status** | In Progress |
| **Priority Level** | P0 (Critical) |

### Cycle Goal

**Goal Statement:**
Ship a user invitation system so teams can start collaborating in real-time.

**Why this goal?**
- Currently 90% of users work in isolation; there's no native way to invite teammates
- User research shows "sharing" is a top blocker (mentioned in 8/10 interviews)
- Competitors all have team features; we're at risk of losing team deals to them

**Success Definition:**
- Invitation system ships to production
- 5+ beta teams successfully add collaborators
- Zero critical bugs at launch (only Minor/Trivial)

### Key Deliverables

| # | Deliverable | Type | Owner (Agent) | Status | Notes |
|---|---|---|---|---|---|
| 1 | User invitation PRD | PRD | PRD Writer | In Progress | Spec for invite UI, permissions, email notifications |
| 2 | User research: Why teams fail to invite | Research | Research Lead | Complete | Interviewed 5 users, 3 key findings |
| 3 | Invitation feature design | Design | You + Design feedback | In Progress | Wireframes done, handing to design agent for spec |
| 4 | Edge case & risk review | Risk Review | QA & Edge Case Thinker | Pending | Will review PRD before final handoff |

### AI Agent Assignments

#### Research Lead

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | Understand why users don't invite teammates — barriers to adoption |
| **Key inputs** | List of 5 active users, interview guide on team workflows |
| **Expected outputs** | 1-page research summary, 3 key findings, risk assessment on adoption |
| **Activation prompt link** | Discovery Agent prompt (07_ai_team/ai-team-roster.md) |
| **Handoff to** | Strategy Advisor (prioritize which findings shape design) + PRD Writer (ground solution in research) |

#### PRD Writer

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | Draft complete PRD for invitation system, user stories, acceptance criteria |
| **Key inputs** | Research findings, product vision, technical constraints from eng team |
| **Expected outputs** | PRD draft (use PRD-template.md), user stories, acceptance criteria |
| **Activation prompt link** | PRD Writer prompt (Prompt 2 in Section 5 above) |
| **Handoff to** | QA & Edge Case Thinker (review for risks), then Engineering (build) |

#### QA & Edge Case Thinker

| Field | Details |
|---|---|
| **Primary responsibility this cycle** | Review PRD, identify edge cases before handoff to engineering |
| **Key inputs** | Draft PRD, user stories |
| **Expected outputs** | Edge case list, risk assessment, test scenarios, 5 hardest questions |
| **Activation prompt link** | QA & Edge Case prompt (Prompt 5 in Section 5 above) |
| **Handoff to** | PRD Writer (revise), then Engineering (test plan) |

### Success Criteria

| Criterion | Target | How You'll Measure | Owner |
|---|---|---|---|
| **PRD quality** | Eng approves without major rework | Written sign-off from eng lead | PRD Writer |
| **Research depth** | 5+ interviews completed | Check transcript notes | Research Lead |
| **Design clarity** | Design spec clear enough to code | No "what do you mean?" questions in review | You + Design |
| **Risk mitigation** | All P0 risks have mitigations | QA & Edge Case output lists mitigations | QA Agent |
| **On-time delivery** | All deliverables done by Friday EOD | Shipping checklist | You |

---

## Next Steps

1. **Create your first cycle** — Use the template in Section 1. Pick your primary goal from your backlog.
2. **Assign agents** — Use Section 2 (AI Agent Assignments) to clarify what each agent builds.
3. **Run daily standups** — Use Section 2 (Daily Standup Template) each morning.
4. **Mid-cycle checkpoint** — Thursday 30-min review to course-correct.
5. **End-of-cycle retro** — Friday review using Section 6 to capture learnings.
6. **Iterate the process** — After 2-3 cycles, update your sprint templates based on what works.

---

## Appendix: Templates to Copy-Paste

### Cycle Planning Doc (Blank)

```markdown
# Sprint Cycle [X] Planning

## Cycle Header
| Field | Value |
|-------|-------|
| Cycle Number | |
| Dates | |
| PM Owner | |
| OKR(s) | |
| Status | Planning / In Progress / Complete |
| Priority | P0 / P1 / P2 |

## Cycle Goal
**Goal Statement:**

**Why this goal?**

**Success Definition:**

## Key Deliverables
| # | Deliverable | Type | Owner | Status | Notes |
|---|---|---|---|---|---|

## AI Agent Assignments
[For each agent, complete their assignment table]

## Success Criteria
| Criterion | Target | How You'll Measure | Owner |
|---|---|---|---|
```

### Daily Standup (Blank)

```markdown
# Daily Standup — [Date]

**Cycle:** Cycle [X]
**Confidence:** [1-5]/5

## Today's Plan
| Agent / Task | Output | Priority |
|---|---|---|

## Blockers
| Blocker | Impact | Owner | Unblock by |
|---|---|---|---|

## Changes Since Yesterday
-

## Confidence Check
Why [X]/5? What do we need?
```

---

> **Version history:** This template is a working document. As you run cycles, update based on what works for your team. Share improvements via 06_ai_prompts_library/ or CONTRIBUTING.md.
