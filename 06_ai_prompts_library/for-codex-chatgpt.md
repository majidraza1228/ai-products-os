# AI Prompts Library — OpenAI Codex / ChatGPT

This library covers prompts optimized for **ChatGPT (GPT-4o / o1)** and **OpenAI Codex** for PM workflows. ChatGPT excels at long-form thinking, structured writing, and multi-turn reasoning. Codex (via the API or GitHub Copilot) is optimized for code-adjacent tasks PMs collaborate on with engineers.

---

## System Prompt (Use as a Custom GPT Instruction)

Set this in ChatGPT's **Custom Instructions** → "How would you like ChatGPT to respond?":

```
You are a senior product management advisor. When helping me:
- Think step by step before answering
- Ask clarifying questions if my request is underspecified
- Ground advice in PM best practices (JTBD, North Star, RICE, probabilistic product thinking)
- Be direct and honest — I prefer critique over flattery
- Format output in clean Markdown I can paste into Notion or GitHub
- Flag assumptions you're making so I can validate them

My product context: [describe your product]
My role: Product Manager
Current challenge: [describe your biggest challenge]
```

---

## Discovery & Research

### Analyze Qualitative Feedback at Scale
```
I have [N] pieces of customer feedback below. Analyze them and:
1. Identify the top 5 themes (with estimated frequency)
2. Surface the 3 most emotionally intense pain points (use direct quotes)
3. Separate "table stakes" problems from "differentiation opportunities"
4. Identify any signals that contradict my current product assumptions
5. Suggest the single most actionable insight for my roadmap

Feedback:
[Paste feedback]
```

### Jobs-to-be-Done Analysis
```
Based on these user research notes:
[Paste notes]

Identify the core Jobs to Be Done using the JTBD framework:
- Functional job: What task is the user trying to accomplish?
- Emotional job: How do they want to feel while doing it?
- Social job: How do they want to be perceived by others?

For each job, rate the current satisfaction level (1–10) and the importance (1–10).
Then identify the highest-opportunity jobs (high importance, low satisfaction).
```

### Competitive Analysis
```
I'm building a product in the [category] space targeting [user segment].

Please analyze the competitive landscape:
1. Who are the top 5-7 competitors?
2. For each, summarize: target user, core value prop, key differentiator, and known weaknesses
3. Where are the gaps in the current market?
4. What would a 10x better solution look like for [specific user pain]?
5. Where should I NOT compete (where incumbents have an unassailable advantage)?
```

---

## Probabilistic Product Thinking (from the AI PM Playbook)

This section applies the "probabilistic products" framework — the key insight that AI products have variable outputs and require different PM thinking than deterministic software.

### Define Your Quality Distribution
```
My AI product does: [describe what the AI does]
The input is: [describe typical inputs]
The output is: [describe what the AI generates]

Help me define:
1. What does "acceptable quality" look like for this output? (P50, P90, P99)
2. What are the most common failure modes?
3. What is the cost of each failure type to the user?
4. How should I measure quality distribution over time?
5. What guardrails should I build for edge cases?
```

### Build-vs-Skip-AI Decision Framework
```
I'm evaluating whether to use AI for [specific feature or decision].

Current approach: [describe how it works today without AI]
Proposed AI approach: [describe the AI-powered version]

Help me decide using this framework:
1. Is the output deterministic (clear rules) or probabilistic (pattern-based)?
2. Do I have enough training data / examples?
3. Is explainability required by users or regulators?
4. What is the cost of a wrong output?
5. What's the faster/cheaper MVP to test this?

Recommend: Use AI / Use rules+heuristics / Do more research first — with rationale.
```

### Context Engineering for Your AI Feature
```
My AI feature works as follows:
- User input: [describe]
- What the AI does: [describe]
- Model used: [GPT-4o / Claude / other]

Help me design the context engineering strategy:
1. Layer 1 — Immediate context: What must always be in the prompt?
2. Layer 2 — Session context: What recent history should persist?
3. Layer 3 — Knowledge context: What retrieved content should be injected (RAG)?
4. What should NOT be included to avoid token waste and degraded performance?
5. How should I evaluate if my context engineering is working?
```

---

## Strategy & Roadmap

### Generate a Strategic Narrative
```
I need to write a strategic narrative for [product / initiative].

Context:
- Problem: [describe]
- Solution: [describe]
- Target user: [describe]
- Market opportunity: [describe]
- Why now: [describe]

Write three versions:
1. One-liner (for a Slack message or tweet)
2. Elevator pitch (30 seconds, for a stakeholder)
3. Strategic memo (1 page, for leadership)

Each version should lead with user value, not features.
```

### Roadmap Prioritization with AI Assist
```
Here is my product backlog:
[List items]

And here is my product context:
- North Star Metric: [metric]
- Current biggest user pain: [pain]
- Engineering capacity next quarter: [N sprints]
- Key business constraint: [constraint]

Please:
1. Score each item using RICE (estimate Reach, Impact, Confidence, Effort)
2. Flag any items that are low RICE but high strategic value (explain why)
3. Identify any quick wins (high impact, low effort) to ship early
4. Suggest a sequencing rationale for the top 5 items
```

### Scenario Planning
```
I'm planning for next quarter. Help me build 3 strategic scenarios:

Product: [describe]
Current metrics: [key numbers]
Key unknowns: [list 2-3 things you don't know yet]

For each scenario (Optimistic / Base Case / Pessimistic):
1. Describe the world in which this scenario is true
2. What does our roadmap look like in this world?
3. What is the early signal that tells us we're in this scenario?
4. What decision do we make differently in each?
```

---

## Execution & Writing

### Generate a PRD (Full Draft)
```
Write a complete PRD for the following:

Product: [product name and description]
Feature: [feature name]
Problem: [2-3 sentences describing the problem]
User: [describe target user]
Success metric: [primary metric]
Key user stories:
- [story 1]
- [story 2]
- [story 3]
Constraints: [technical, timeline, team]

Include: problem statement, goals, user stories with acceptance criteria, solution overview, AI/ML considerations (if any), risks, open questions.

Flag every assumption you've made so I can validate them before sharing with the team.
```

### Write a One-Pager for Leadership
```
I need a one-pager to get leadership buy-in for [initiative].

Context:
- What we're proposing: [describe]
- The problem it solves: [describe]
- Expected impact: [describe with metrics if possible]
- What we need (budget / headcount / time): [describe]
- Key risk if we don't do this: [describe]

Write a crisp one-pager with:
- Executive summary (3-4 sentences)
- Problem + opportunity
- Proposed approach
- Expected ROI / impact
- Ask (what you need from leadership)
- Next steps

Keep it under 500 words. Use headers but no bullet points — write in prose.
```

### AI Feature Announcement Email
```
We are shipping an AI-powered feature:
Feature: [name]
What it does: [plain English description]
User benefit: [how it helps them]
How to use it: [brief instructions]
Limitation to be transparent about: [any known edge cases or errors]

Write a customer announcement email that:
- Is honest about what the AI does and doesn't do
- Sets appropriate expectations (it's AI — it's not always perfect)
- Is excited but not hyperbolic
- Includes a clear CTA
- Is under 200 words
```

---

## Agent & AI System Design

### Design a PM AI Agent
```
I want to build an AI agent that helps PMs with [specific task].

The agent should:
- Input: [what information it receives]
- Output: [what it produces]
- Tools it needs access to: [e.g., Notion, Jira, Slack, data warehouse]
- Cadence: [on-demand / scheduled / triggered by event]

Design the agent architecture:
1. Perception layer: how does it receive inputs?
2. Reasoning layer: what model / prompt strategy drives decisions?
3. Execution layer: what tools / APIs does it call?
4. Memory layer: what does it remember across sessions?
5. Evaluation: how do I know the agent is working well?
6. Failure mode: what happens when it's wrong?
```

### RAG System Design for a PM Tool
```
I want to build a RAG (retrieval-augmented generation) system for [use case — e.g., "answering questions about our product roadmap"].

Knowledge sources available:
[List — e.g., Notion docs, Confluence, Jira, Slack messages]

Help me design the RAG pipeline:
1. Ingestion: how should I chunk and index these sources?
2. Storage: what vector DB approach is appropriate at my scale?
3. Retrieval: what retrieval strategy (keyword, semantic, hybrid)?
4. Generation: how should the prompt be structured to use retrieved context?
5. Evaluation: how do I test that retrieval is finding the right content?
6. Refresh: how do I keep the knowledge base up to date?
```

---

## Communication & Influence

### Prepare for a Stakeholder Review
```
I'm presenting [roadmap / strategy / decision] to [audience].

Key information:
[Paste what you're presenting]

Help me prepare:
1. Anticipate the top 5 questions or objections they will raise
2. Draft a crisp answer to each
3. Identify any gaps or weaknesses in my argument I should address proactively
4. Suggest how to open the presentation to get the room on my side
5. Write a closing that makes the ask clearly
```

### Turn Data Into a Story
```
I have the following metrics / data:
[Paste data]

Help me turn this into a narrative for [audience]:
1. What is the headline insight? (one sentence)
2. What is the "so what" for this audience?
3. What story does the data tell from beginning to now?
4. What is the call to action?

Write this as a short narrative (3-5 paragraphs), not a bullet list.
```

### Write a Decision Log
```
We made the following product decision:
Decision: [what was decided]
Options considered: [list alternatives]
Rationale: [why this option]
Trade-offs accepted: [what we gave up]
Who was involved: [roles]
Date: [date]
Review date: [when to revisit]

Format this as a clean decision log entry I can add to Notion or Confluence.
Include a one-sentence "TL;DR" at the top.
```
