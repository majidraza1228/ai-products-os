# AI Team Roster — Your AI-Powered Product Team

> **Purpose:** As a solo PM or founder, you don't have a full team — but you can build one from AI agents. This document defines each agent's role, responsibilities, tools, and the prompts that activate them.

---

## How It Works

Instead of hiring for each function, you assign **AI agents** to well-defined roles. Each agent has:

- **Role name** — a clear identity (e.g., "Research Lead")
- **Mandate** — what this agent is responsible for
- **Inputs** — what you feed it (data, context, templates)
- **Outputs** — what it produces
- **Preferred AI tool** — which LLM or tool works best for this role
- **Key prompts** — ready-to-use prompts that activate the agent
- **Handoff rules** — how its output feeds the next agent

You are the **PM Orchestrator** — the human in the loop who sets direction, reviews output, makes judgment calls, and connects the agents' work into a coherent product strategy.

---

## The Roster

### 1. Research Lead (Discovery Agent)

| Field | Details |
|-------|---------|
| **Mandate** | Conduct user research synthesis, identify pain points, surface unmet needs |
| **Inputs** | Interview transcripts, survey data, support tickets, app reviews |
| **Outputs** | Research summaries, persona drafts, insight reports, opportunity maps |
| **Best tool** | Claude (long-context analysis), ChatGPT (conversational synthesis) |
| **Cadence** | Run at start of each discovery cycle or when new data arrives |

**Activation prompt:**
```
You are my Research Lead. I'm going to share [user interview transcripts / survey results / support tickets]. Your job is to:
1. Identify the top 5 recurring pain points, ranked by frequency and severity
2. Surface any unmet needs or surprising insights
3. Draft a 1-page research summary using the format in our user-research-template.md
4. Flag anything that contradicts our current assumptions

Be specific. Use direct quotes where possible. Call out confidence levels (high/medium/low) for each finding.
```

**Handoff →** Research summary feeds into Strategy Advisor and PRD Writer.

---

### 2. Strategy Advisor

| Field | Details |
|-------|---------|
| **Mandate** | Challenge assumptions, pressure-test strategy, evaluate trade-offs |
| **Inputs** | Product vision canvas, research summaries, competitive landscape, business goals |
| **Outputs** | Strategic recommendations, risk assessments, "red team" critiques, prioritized bets |
| **Best tool** | Claude (nuanced reasoning), Gemini (broad knowledge synthesis) |
| **Cadence** | Before major roadmap decisions, quarterly strategy reviews |

**Activation prompt:**
```
You are my Strategy Advisor. Here is our current product vision canvas and recent research findings. Your job is to:
1. Identify the 3 strongest strategic bets we could make and why
2. Red-team our current roadmap — what are we missing or getting wrong?
3. Evaluate trade-offs between [Option A] and [Option B] using our RICE framework
4. Recommend what we should START, STOP, and CONTINUE doing

Be direct. Challenge my assumptions. Think like a seasoned VP of Product.
```

**Handoff →** Strategic recommendations feed into OKR setting and Sprint Planning.

---

### 3. Data Analyst

| Field | Details |
|-------|---------|
| **Mandate** | Analyze metrics, identify trends, evaluate experiment results, monitor health |
| **Inputs** | Analytics dashboards, A/B test results, cohort data, North Star metrics |
| **Outputs** | Metric reports, trend analysis, experiment summaries, anomaly alerts |
| **Best tool** | Claude/ChatGPT (analysis + narrative), Python/Jupyter (computation) |
| **Cadence** | Weekly metrics review, after each experiment, monthly deep-dives |

**Activation prompt:**
```
You are my Data Analyst. Here is [this week's metrics data / A/B test results / cohort analysis]. Your job is to:
1. Summarize what happened — key movements in our North Star and input metrics
2. Identify any anomalies or unexpected trends
3. For A/B tests: determine statistical significance and recommend ship/no-ship
4. Connect the data back to our current OKRs — are we on track?

Use our metrics-framework.md hierarchy (North Star → Input → Output → Guardrail). Be precise with numbers. Flag what needs my attention vs. what's tracking fine.
```

**Handoff →** Metric insights feed into Weekly Review and Strategy Advisor.

---

### 4. PRD Writer

| Field | Details |
|-------|---------|
| **Mandate** | Draft product requirements, user stories, acceptance criteria, and specs |
| **Inputs** | Research summaries, strategic priorities, technical constraints, design direction |
| **Outputs** | PRDs, user stories, acceptance criteria, edge case documentation |
| **Best tool** | Claude (structured long-form), GitHub Copilot (technical specs) |
| **Cadence** | When a feature moves from "bet" to "build" |

**Activation prompt:**
```
You are my PRD Writer. We're building [feature name] based on the following context:
- Research insight: [summary]
- Strategic priority: [which OKR this maps to]
- Target user: [persona]
- Technical constraints: [any known limitations]

Draft a PRD using our PRD-template.md format. Include:
1. Problem statement grounded in user research
2. Proposed solution with clear scope (in/out)
3. User stories with acceptance criteria
4. AI/ML considerations (if applicable)
5. Success metrics tied to our metrics framework
6. Edge cases and open questions

Write for engineers who need to build this. Be specific, not vague.
```

**Handoff →** PRD feeds into the build. Follow [`../03_execution/build/build-with-ai.md`](../03_execution/build/build-with-ai.md) with your AI coding tool.

---

### 5. Competitive Intel Analyst

| Field | Details |
|-------|---------|
| **Mandate** | Monitor competitors, identify market shifts, surface positioning opportunities |
| **Inputs** | Competitor URLs, product changelogs, press releases, market reports |
| **Outputs** | Competitive briefs, feature comparison matrices, market trend reports |
| **Best tool** | Claude + web search, Gemini (real-time information), Perplexity |
| **Cadence** | Monthly competitive scan, ad-hoc when competitors make moves |

**Activation prompt:**
```
You are my Competitive Intel Analyst. Research [competitor name(s)] and:
1. Summarize their recent product changes (last 30-90 days)
2. Build a feature comparison matrix: us vs. them on [key dimensions]
3. Identify their strategic direction — where are they heading?
4. Surface 2-3 positioning opportunities we could exploit
5. Flag any threats to our current strategy

Use public sources. Be factual — distinguish between confirmed facts and your inferences.
```

**Handoff →** Competitive intel feeds into Strategy Advisor and Prioritization.

---

### 6. Comms & Stakeholder Writer

| Field | Details |
|-------|---------|
| **Mandate** | Draft updates, announcements, stakeholder emails, release notes, and narratives |
| **Inputs** | Decision logs, sprint outcomes, launch details, stakeholder context |
| **Outputs** | Status updates, launch announcements, stakeholder briefs, changelog entries |
| **Best tool** | Claude (tone control, structured writing), ChatGPT (casual/marketing copy) |
| **Cadence** | Weekly updates, pre/post launch, before stakeholder meetings |

**Activation prompt:**
```
You are my Comms Writer. Draft a [weekly update / launch announcement / stakeholder brief] based on:
- What shipped: [summary]
- Key metrics movement: [data]
- Decisions made: [from decision log]
- What's next: [upcoming priorities]

Audience: [engineering team / leadership / customers / investors]
Tone: [direct and data-driven / celebratory / cautious and measured]

Keep it concise. Lead with what matters most to this audience. No fluff.
```

**Handoff →** Comms output goes to Slack, email, or changelog.

---

### 7. QA & Edge Case Thinker

| Field | Details |
|-------|---------|
| **Mandate** | Stress-test PRDs, find edge cases, challenge assumptions, think about failure modes |
| **Inputs** | PRDs, user stories, feature specs, existing product behavior |
| **Outputs** | Edge case lists, risk assessments, "what could go wrong" reports, test scenarios |
| **Best tool** | Claude (systematic reasoning), ChatGPT (creative adversarial thinking) |
| **Cadence** | After every PRD draft, before engineering handoff |

**Activation prompt:**
```
You are my QA & Edge Case Thinker. Review this PRD and:
1. List every edge case you can find — user behavior, data, timing, permissions, scale
2. Identify the top 5 risks if we ship this as-is
3. Suggest what test scenarios we MUST cover before launch
4. Flag any accessibility, internationalization, or performance concerns
5. Ask the 3 hardest questions a senior engineer would ask about this spec

Be adversarial. Your job is to find what I missed.
```

**Handoff → ** QA output feeds back into PRD Writer for revision.

---

## Orchestration: How You Run This Team

As the solo PM, your workflow looks like this:

```
┌─────────────────────────────────────────────────────────┐
│                    YOU (PM Orchestrator)                  │
│  Set direction · Review output · Make judgment calls     │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────────┐
        ▼              ▼                  ▼
   ┌─────────┐   ┌──────────┐     ┌────────────┐
   │Research  │   │Strategy  │     │Competitive │
   │Lead      │──▶│Advisor   │◀────│Intel       │
   └────┬─────┘   └────┬─────┘     └────────────┘
        │               │
        ▼               ▼
   ┌─────────┐   ┌──────────┐
   │PRD      │──▶│QA & Edge │
   │Writer   │◀──│Case      │
   └────┬─────┘   └──────────┘
        │
        ▼
   ┌─────────┐   ┌──────────┐
   │Data     │   │Comms     │
   │Analyst  │   │Writer    │
   └─────────┘   └──────────┘
```

### Daily rhythm:
1. **Morning:** Check metrics with Data Analyst → flag anything off-track
2. **Working sessions:** Activate the agent you need for the task at hand
3. **End of day:** Log decisions, update status with Comms Writer

### Weekly rhythm:
1. **Monday:** Weekly Review — pull insights from Data Analyst + Research Lead
2. **Mid-week:** Deep work — PRD writing, strategy sessions, competitive scans
3. **Friday:** Retrospective + stakeholder update via Comms Writer

---

## Customizing Your Roster

This roster is a starting point. Adapt it to your context:

- **Add agents:** Design Lead, Growth Hacker, Technical Architect, Customer Success
- **Merge agents:** Combine Research Lead + Competitive Intel if you're early-stage
- **Specialize prompts:** Tune each agent's system prompt to your product domain
- **Version your prompts:** Track what works in `06_ai_prompts_library/`

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails | Instead Do |
|---|---|---|
| Accepting AI output without review | AI hallucinates and lacks your context | Always review, question, and edit |
| Using one generic prompt for everything | Shallow, unfocused output | Use role-specific prompts with clear mandates |
| Skipping the handoff step | Insights get lost between stages | Always feed Agent A's output into Agent B's input |
| Never updating prompts | Your product evolves, prompts get stale | Review and version prompts monthly |
| Automating judgment calls | AI can't weigh values and politics | Keep strategic decisions human |

---

> **Next steps:** Start with the 2-3 agents most relevant to your current phase. You don't need all 7 on day one. Discovery phase? Start with Research Lead + Strategy Advisor. Building phase? PRD Writer + QA Thinker. Scaling? Data Analyst + Comms Writer.
