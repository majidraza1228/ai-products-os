# AI Prompts Library — ChatGPT (GPT-4o)

A curated library of prompts optimized for ChatGPT (GPT-4o and GPT-4o mini). Each prompt is adapted for ChatGPT's strengths: strong instruction-following, good with structured output, and effective with the GPT-4o model's broad general knowledge.

**Tips for best results with ChatGPT:**
- Use Custom Instructions (Settings → Personalization → Custom Instructions) to set your PM context once, so you don't repeat it every session
- GPT-4o performs best with clear, structured prompts — use numbered steps and explicit output format requests
- Use the Canvas feature for long-form documents (PRDs, roadmaps) that you want to iteratively edit

---

## Custom Instructions (Set Once)

Paste into **"What would you like ChatGPT to know about you?"**:

```
I am a product manager working on [describe your product]. My company is [stage: early-stage / growth / enterprise]. My users are [describe user segment]. My current North Star Metric is [metric]. I prefer direct, structured responses formatted in clean markdown. I don't need preamble or disclaimers — get to the point.
```

Paste into **"How would you like ChatGPT to respond?"**:

```
- Lead with the answer or recommendation, not background
- Use numbered lists and tables when presenting multiple options
- Flag your assumptions explicitly
- When I give you a draft to critique, be honest — not flattering
- Format output I can paste directly into Notion, Linear, or Confluence
```

---

## Discovery & Research

### Synthesize Customer Interviews

```
I just completed [N] user interviews. Here are my notes:

[Paste notes]

Analyze these notes and give me:
1. Top 5 recurring themes (with estimated frequency across interviews)
2. The 3 most emotionally charged pain points (use direct quotes)
3. Jobs to Be Done (functional, emotional, social) that emerged
4. 2-3 insights that surprised me or challenged my assumptions
5. The most important question these interviews leave unanswered

Format as a structured report I can share with my team.
```

### Generate Competitor Analysis

```
I am building [product description] for [target user].

My top competitors are: [list competitors]

For each competitor, analyze:
1. Their core value proposition (1 sentence)
2. Their apparent target user segment
3. Key strengths (what they do well)
4. Key weaknesses (where they fall short)
5. How they use AI or data in the product (if known)

Then identify:
- The clearest whitespace opportunity none of them are addressing
- The one competitor I should study most carefully, and why
```

---

## Strategy & Roadmap

### Critique My Roadmap

```
Here is my current product roadmap:

[Paste roadmap — can be table, list, or prose]

Please critique it by:
1. Identifying any themes or quarters that feel overloaded or underspecified
2. Flagging items that seem like solutions looking for problems (vs. problems driving solutions)
3. Checking whether the roadmap connects clearly to a North Star Metric
4. Identifying dependencies or sequencing risks I may have missed
5. Suggesting 1-2 items I might be missing given the stated goals

Be direct. I'd rather hear hard feedback now than discover it in a planning meeting.
```

### Write a Strategy One-Pager

```
I need to write a one-page strategy document for [initiative / product area].

Context:
- Problem we're solving: [description]
- Target user: [segment]
- Business goal: [goal]
- Time horizon: [3 months / 6 months / 1 year]
- Key constraints: [list]

Write a one-pager with:
1. Problem statement (2-3 sentences)
2. Strategic bet (what we believe and why)
3. Key initiatives (3-5 bullets)
4. Success metrics (North Star + 2 input metrics)
5. What we are explicitly NOT doing (and why)
6. Biggest risk

Format it to fit on a single page. No fluff.
```

---

## Execution & Writing

### Generate a PRD First Draft

```
I need a first draft PRD for the following feature:

Feature name: [name]
Problem: [describe the user problem]
Target user: [segment]
Success metric: [primary metric]
Constraints: [time, tech, budget]
Out of scope: [what we're not building]

Generate a complete PRD with these sections:
- Problem Statement
- Goals & Non-Goals
- User Stories (Must Have, Should Have, Could Have)
- Solution Overview
- Technical Considerations
- Risks & Mitigations
- Open Questions

Use clear, concise language. Write it as if a new engineer on the team will read it.
```

### Write a Sprint Goal

```
Our team is starting a new sprint. Here is our planned work:

[List sprint tickets or tasks]

Our team's North Star Metric is: [metric]

Write a sprint goal that:
1. Is 1-2 sentences
2. Connects the work to the user outcome (not just the output)
3. Is specific enough to evaluate at the end of the sprint
4. Would make sense to a non-technical stakeholder
```

---

## Data & AI

### Design AI Feature Specs

```
I want to add an AI-powered feature to my product.

Product: [description]
Proposed AI feature: [description]
User benefit: [what the user gains]
Data available: [what behavioral or structured data we have]

For this feature, help me write:
1. The objective function — what exactly should the AI optimize for?
2. The input signals — what data will the model use?
3. The output format — how should results be presented to users?
4. Evaluation criteria — how will we know the AI is working well?
5. Guardrail metrics — what must not get worse as we optimize?
6. Fallback behavior — what happens when the AI is unavailable or low-confidence?
```

### Interpret Experiment Results

```
We ran a product experiment with these results:

Experiment description: [what we tested]
Hypothesis: [what we expected]
Primary metric: [metric] — Control: [value], Variant: [value]
Statistical significance: p = [value], n = [sample size], duration = [days]
Secondary metrics: [list with changes]

Please:
1. Interpret whether this result is statistically and practically significant
2. Identify any secondary metric movements that should change our interpretation
3. Give a clear recommendation: ship / iterate / kill — with reasoning
4. List what we should test next, based on what we learned
```

---

## Communication

### Prepare Exec Briefing

```
I need to brief [CEO / board / VP of Engineering / investors] on:
[Topic]

Key facts:
[Bullet list of relevant data and context]

My recommendation:
[What I want them to decide or do]

Write an executive briefing (max 150 words) that:
- Opens with the bottom line, not the setup
- Supports with 2-3 hard data points
- Acknowledges the main risk or trade-off honestly
- Ends with a specific ask and proposed next step
```

### Write a Post-Mortem

```
We had an incident / missed a goal / shipped a failed experiment.

What happened: [describe briefly]
Root cause: [your current understanding]
Impact: [who was affected and how]
What we did to resolve it: [actions taken]

Write a post-mortem document with:
1. Summary (2-3 sentences)
2. Timeline of events
3. Root cause analysis (5 Whys format)
4. Impact assessment
5. What we learned
6. Action items with owners and due dates

Keep it factual and blameless.
```

---

## Comparison: ChatGPT vs. Claude for PM Work

| Task | ChatGPT (GPT-4o) | Claude |
|---|---|---|
| Structured output (tables, lists) | Excellent | Excellent |
| Long-form document drafting | Good (use Canvas) | Excellent |
| Nuanced critique / pushback | Good | Excellent |
| Code generation | Excellent | Excellent |
| Multi-step reasoning | Very good | Very good |
| Browsing / web search | Yes (with plugin) | Yes (with tool) |
| System prompt (Custom Instructions) | Yes | Yes |
| Best for rapid iteration | Canvas feature | Artifacts feature |

**Bottom line:** Both tools are capable for most PM tasks. Claude tends to give more nuanced analysis and honest critique. ChatGPT's Canvas is excellent for collaborative document editing. Try both for high-stakes tasks.

---

## Related Resources

- [`for-claude.md`](for-claude.md) — Claude-specific prompts (recommended starting point)
- [`for-gemini.md`](for-gemini.md) — Gemini-specific prompts
- [`../01_discovery/ai-assisted-interview-prompts.md`](../01_discovery/ai-assisted-interview-prompts.md) — Discovery-specific prompts
