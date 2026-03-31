# AI Prompts Library — Gemini (Google)

A curated library of prompts optimized for Gemini (Gemini 1.5 Pro / Gemini Advanced). Adapted for Gemini's distinct strengths: very large context window, strong multi-modal capabilities, and tight integration with Google Workspace.

**Tips for best results with Gemini:**
- Gemini 1.5 Pro supports a 1M+ token context window — ideal for uploading entire research documents, transcripts, or data exports and asking questions across all of them at once
- Gemini integrates natively with Google Docs, Sheets, and Slides via Google Workspace — use this for PM documents you already manage in Workspace
- Gemini Advanced (via Google One AI Premium) gives access to the most capable model and Workspace integration
- For complex reasoning tasks, Gemini 1.5 Pro performs comparably to other frontier models; use the same structured prompt techniques

---

## Workspace Integration: How to Use Gemini in PM Workflows

Unlike Claude and ChatGPT, Gemini can be accessed directly inside:
- **Google Docs** — Summarize, rewrite, generate sections of PRDs or briefs
- **Google Sheets** — Analyze data, generate formulas, summarize spreadsheet data
- **Google Slides** — Generate slide outlines, summarize decks
- **Gmail** — Draft responses to stakeholders
- **Google Meet** — Transcription and summaries (via Workspace)

**PM use case:** Keep your PRD in Google Docs, use Gemini in Docs to generate the first draft, then ask it to "improve the problem statement" or "add acceptance criteria to each user story" inline.

---

## Discovery & Research

### Synthesize a Large Research Corpus

*Gemini's large context window makes this prompt especially powerful — you can paste far more data than other models can handle.*

```
I am uploading [N] user interview transcripts / survey responses / support tickets.

[Paste all content here — Gemini can handle very large inputs]

After reading all of this material:
1. Identify the top 5-7 recurring themes across the full dataset, with frequency estimates
2. Cluster pain points by severity (critical blocker / frequent frustration / minor inconvenience)
3. Identify any themes that appear in only a few responses but are unusually high-severity
4. Surface the most valuable direct quotes for each major theme
5. Identify contradictions or tensions between different user segments
6. Generate a research summary I can share with engineering and design
```

### Analyze a Competitor's Public Documentation

```
I want to understand how [competitor name] approaches [feature area / product strategy].

Please analyze the following public materials:
[Paste competitor blog posts, help docs, pricing pages, job listings, or changelog entries]

From this, infer:
1. Their apparent product strategy and priorities
2. Which user segments they are targeting
3. What they seem to be building next (based on job listings or recent releases)
4. Where their product has visible gaps or weaknesses
5. One thing they are doing that we should learn from
6. One thing they are NOT doing that could be an opportunity for us
```

---

## Strategy & Roadmap

### Build an OKR Set

```
I need to write OKRs for my team for the next quarter.

Context:
- Team focus: [what your team owns]
- Company objective this quarter: [company-level goal]
- Current North Star Metric: [metric and current value]
- Biggest problem to solve: [description]
- Team size and capacity: [rough estimate]

Generate a set of OKRs with:
- 1-2 Objectives (inspiring, qualitative, direction-setting)
- 3-4 Key Results per Objective (specific, measurable, time-bound)
- For each Key Result: current baseline, target, and how it will be measured
- One "stretch" Key Result per Objective that would be a major win

Flag any Key Results that are output metrics (things we ship) vs. outcome metrics (impact on users). Prefer outcome metrics.
```

### Roadmap Scenario Planning

```
I need to plan for uncertainty. My current roadmap assumes [primary scenario].

Alternative scenarios I need to plan for:
- Scenario A: [describe — e.g., "we close the enterprise deal and need to prioritize compliance features"]
- Scenario B: [describe — e.g., "growth slows and we need to focus on retention"]
- Scenario C: [describe — e.g., "a competitor ships a feature that directly competes with our core value prop"]

For each scenario:
1. What is the most important strategic shift required?
2. Which roadmap items should accelerate, and which should deprioritize?
3. What early warning signals would tell us this scenario is unfolding?

Present as a scenario planning table I can use in a leadership discussion.
```

---

## Execution & Writing

### Generate a Spec from a Conversation

*Paste a Slack thread, email chain, or meeting transcript. Gemini's context window makes this viable even for very long conversations.*

```
Below is a conversation between [PMs / engineers / stakeholders] about a potential feature:

[Paste conversation]

From this conversation, generate a structured feature spec with:
1. Problem statement (what we're trying to solve)
2. Proposed solution (what was agreed upon)
3. What's in scope vs. out of scope
4. Open questions that were raised but not resolved
5. Decisions that were made with their rationale
6. Suggested next steps with owners

Format it as a Confluence or Notion page outline.
```

### Generate a Weekly Status Update

```
Here is the work my team completed this week:

[Paste a dump of completed tickets, Slack updates, or meeting notes]

Generate a weekly status update for stakeholders that includes:
1. Key wins this week (3-5 bullets, outcome-focused not output-focused)
2. What we're focused on next week
3. Blockers or risks to flag
4. Decisions needed from leadership

Keep it to under 300 words. Write for an audience that doesn't read long updates.
```

---

## Data & AI

### Analyze a Data Dump (Sheets Integration)

*When using Gemini in Google Sheets:*

```
I have a spreadsheet with [describe data: user activity logs / survey responses / funnel data].

Please:
1. Summarize the key patterns you see in this data
2. Identify any anomalies or outliers worth investigating
3. Suggest the 3 most important metrics to track based on what's here
4. Identify any cohorts or segments that behave differently from the average
5. Generate a short narrative summary I could include in a product review
```

### Evaluate AI Model Outputs for Quality

```
I am evaluating AI-generated outputs for my product's [feature: e.g., product descriptions / recommendations / summaries].

Here are 10 examples of AI output from our system:

[Paste outputs]

Please evaluate these outputs on:
1. Accuracy — are there any factual errors or hallucinations?
2. Relevance — does each output match the user's intent?
3. Tone — is the tone appropriate for [our user segment]?
4. Consistency — are there quality differences across outputs that suggest model instability?
5. Edge cases — identify the 2-3 outputs that are most likely to cause user confusion or frustration

Recommend an evaluation rubric I can use to assess new batches of AI outputs systematically.
```

---

## Communication

### Turn Meeting Notes into Action Items

*Best used with Gemini in Google Docs or Meet summaries.*

```
Below are notes from a [planning meeting / design review / stakeholder sync]:

[Paste meeting notes or transcript]

From these notes, extract:
1. Decisions made (with rationale if captured)
2. Action items (owner, task, due date)
3. Open questions that need follow-up
4. Any disagreements or unresolved tensions that need a separate discussion

Format as a clean follow-up email I can send to attendees.
```

### Create a Slide Outline for a Product Review

```
I am presenting at our monthly product review. My audience is [leadership / engineering / investors].

Here is the context I want to cover:
- Product area: [description]
- Period: [time range]
- Key metrics: [list with values and trends]
- What we shipped: [list]
- What we learned: [insights]
- What's coming next: [roadmap highlights]
- Ask: [what I need from the audience]

Generate a slide-by-slide outline (8-12 slides) with:
- Slide title
- 3-5 bullet points of content per slide
- Suggested chart or visual for slides where data is relevant

Keep it executive-friendly — fewer words, more impact.
```

---

## Comparison: Gemini vs. Claude vs. ChatGPT for PM Work

| Task | Gemini | Claude | ChatGPT |
|---|---|---|---|
| Analyzing large docs / transcripts | **Best** (1M token context) | Very good | Good |
| Google Workspace integration | **Native** | Via extensions | Via extensions |
| Long-form document drafting | Good | **Best** | Good (Canvas) |
| Structured output / tables | Good | Excellent | Excellent |
| Nuanced critique | Good | **Best** | Good |
| Multi-modal (images, audio) | Excellent | Good | Excellent |
| Coding / technical specs | Good | Excellent | Excellent |

**Bottom line:** Use Gemini when you have large amounts of data to analyze, when your team lives in Google Workspace, or when you need multi-modal analysis. Use Claude or ChatGPT for nuanced writing, critique, and iterative document work.

---

## Related Resources

- [`for-claude.md`](for-claude.md) — Claude-specific prompts (most comprehensive)
- [`for-chatgpt.md`](for-chatgpt.md) — ChatGPT-specific prompts
- [`../01_discovery/ai-assisted-interview-prompts.md`](../01_discovery/ai-assisted-interview-prompts.md) — Discovery-specific prompts for any AI tool
