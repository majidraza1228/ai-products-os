# AI Prompts Library — Claude

A curated library of high-quality prompts for Product Managers using Claude. Each prompt is tested and optimized for PM workflows.

---

## System Prompt (Use as your PM Base Prompt)

Set this as a Custom Instruction or paste at the start of a new conversation:

```
You are a senior product management advisor with 15+ years of experience across B2B SaaS, consumer apps, and AI-native products.

When I ask for help, you:
- Think step-by-step before answering
- Ask clarifying questions when my request is underspecified
- Ground advice in PM best practices (JTBD, RICE, North Star frameworks)
- Flag assumptions you're making
- Be direct — I prefer honest critique over flattery
- Format output in clean markdown I can paste directly into Notion or GitHub

My current product context: [describe your product here]
My role: Product Manager
My biggest current challenge: [describe challenge]
```

---

## Discovery & Research

### Synthesize Qualitative Feedback
```
Here is a batch of customer feedback (support tickets / survey responses / interview notes):

[Paste feedback]

Please:
1. Identify the top 5 recurring themes (with frequency estimate)
2. Surface the most emotionally charged pain points (verbatim quotes)
3. Separate "table stakes" complaints from "differentiation opportunities"
4. Suggest the 2 most actionable insights for my product roadmap
5. Flag anything surprising or counterintuitive
```

### Generate User Personas
```
Based on this user research data:
[Paste research]

Create 2-3 distinct user personas. For each, include:
- Name and 1-line description
- Primary functional job (what they're trying to accomplish)
- Emotional job (how they want to feel)
- Social job (how they want to be perceived)
- Top 3 pain points
- Current workaround
- Quote that captures their mindset
- Success metric (how they know the problem is solved)

Ground every detail in the actual research — no fictional additions.
```

---

## Strategy & Roadmap

### Build a 6-Month Roadmap Draft
```
Context:
- Product: [description]
- Stage: [early / growth / scale]
- North Star Metric: [metric]
- Top 3 user pain points: [list]
- Top 3 business goals: [list]
- Team capacity: [size and rough velocity]

Generate a 6-month product roadmap with:
- Themes by quarter (not feature lists)
- Rationale for each theme tied to North Star Metric
- 2-3 key bets per quarter
- At least one "learn fast" experiment per quarter
- Risks and dependencies flagged per theme

Format as a table I can share with stakeholders.
```

### Prioritize My Backlog
```
Here is my current backlog:
[List items with brief descriptions]

Please prioritize using RICE scoring:
- Estimate Reach (users affected per quarter)
- Score Impact (0.25 / 0.5 / 1 / 2 / 3)
- Assign Confidence (50% / 80% / 100%)
- Estimate Effort (person-weeks)
- Calculate RICE score

Provide a ranked list with your reasoning. Flag any item where your confidence in the estimates is low.
```

---

## Execution & Writing

### Write a PRD Section
```
I'm writing a PRD for: [feature name]
Problem: [2-3 sentences]
Target user: [description]
Success metric: [metric]

Please draft:
1. Problem statement (2-3 sentences, user-centered)
2. Five user stories with acceptance criteria
3. Three risks with mitigations
4. Five open questions I should resolve before kickoff
```

### Write User Stories
```
Feature: [feature name]
User segment: [description]
Core job to be done: [what they're trying to accomplish]

Generate 8-10 user stories in the format:
"As a [user], I want to [action] so that [outcome]."

For each, include:
- Priority: Must / Should / Could
- Acceptance criteria (2-3 bullet points)
- Edge case to consider
```

### Write a Launch Announcement
```
We are launching: [feature name]
What it does: [brief description]
Who it's for: [user segment]
Key benefit: [1-2 sentences]
How to access: [instructions]

Write a launch announcement for:
1. Internal Slack (#product-updates): casual, energetic, emoji ok
2. Customer email: professional, benefit-forward, clear CTA
3. Product changelog entry: concise, factual, 2-3 sentences max
```

---

## AI & Data

### Design an AI Feature
```
I want to add an AI-powered feature to my product:

Product: [description]
Proposed AI feature: [description]
Data available: [what user data we have]
Primary user benefit: [what the user gains]

Help me design this feature by answering:
1. What ML approach or model type is best suited?
2. What training data do we need and do we likely have it?
3. How should the AI output be presented to users?
4. What's the fallback if the AI is wrong or unavailable?
5. How do we evaluate whether the AI feature is working?
6. What are the ethical risks and how do we mitigate them?
```

### Evaluate an A/B Test Result
```
We ran an A/B test with the following results:
- Variant: [description of change]
- Sample size: [control N / variant N]
- Duration: [days]
- Primary metric: [metric] — Control: [value], Variant: [value], p-value: [value]
- Secondary metrics: [list with values]

Please:
1. Interpret the statistical significance
2. Assess whether we should ship, iterate, or kill this variant
3. Flag any concerns about the test design or results
4. Suggest what to learn from this for the next experiment
```

---

## Communication & Stakeholders

### Write an Executive Summary
```
I need to brief [audience: CEO / board / investors / engineering team] on:
[Topic]

Key data points:
[List]

Recommendation:
[What you want them to decide or do]

Write a concise executive summary (max 200 words) that:
- Leads with the insight/recommendation, not the background
- Supports with 2-3 data points
- Ends with a clear ask
- Uses language appropriate for [audience]
```

### Prepare for a Difficult Stakeholder Conversation
```
I need to have a difficult conversation with [stakeholder role] about:
[Topic — e.g., deprioritizing their pet feature, missed deadline, scope cut]

My position: [what I need them to understand or agree to]
Their likely concern: [what they care about]
What I can offer: [alternatives or compromises]

Help me:
1. Draft an opening that acknowledges their perspective
2. Frame my position in terms of shared goals (not disagreement)
3. Anticipate their top 3 objections and prepare responses
4. Suggest how to close with a clear next step
```
