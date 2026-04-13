# AI Team for Multiagent Data Analysis Platform

**Document Type:** Team Roster & Collaboration  
**Version:** Q2 2026  
**PM Orchestrator:** [Your name]  

---

## Overview: Dual-Layer Agent Architecture

This product uniquely has **two layers of AI agents**:

### Layer 1: Technical Agents (Embedded in Production)

These agents are baked into the codebase and handle core analysis, deployment, and reliability. They run on every file analyzed.

- **Agent 1 (Analysis Pipeline)** — Workbook parsing, heuristic scoring, confidence calibration
- **Agent 2 (Deployment)** — API service, Gradio UI, response handling
- **Agent 3 (Reliability)** — Logging, drift detection, performance grading

### Layer 2: PM Agents (On-Demand, Drive Strategy)

These agents you activate as a solo PM to manage strategy, planning, and decisions. They don't touch production code but shape the roadmap.

- **Research Lead** — Understand users, synthesize feedback, identify pain points
- **Strategy Advisor** — Prioritize work, evaluate trade-offs, competitive positioning
- **Data Analyst** — Track metrics, validate experiments, flag trends
- **PRD Writer** — Draft features, specs, user stories, acceptance criteria

**Your role:** Orchestrate both layers. Layer 1 agents execute; Layer 2 agents advise; you decide.

---

## Layer 1: Technical Agents

### Agent 1: Analysis Pipeline (Codex-Based)

| Field | Details |
|---|---|
| **Role** | Workbook parser, heuristic scorer, confidence calibrator |
| **Codebase Location** | `src/agents/analysis_pipeline.py` |
| **Profile** | High reasoning (complex heuristics, edge cases) |
| **Inputs** | .xlsx/.xls/.csv file, schema templates, training data |
| **Outputs** | Analysis object: {sheet_metadata, dataset_type, row_col_stats, numeric_stats, confidence_scores, recommendations} |
| **Integration** | Runs synchronously in FastAPI request handler |
| **Performance Target** | <1s for files <10MB, <10s for 100MB |
| **Success Metric** | Confidence score calibration ≥0.85 (alignment with human analyst judgment) |

**What it does (in detail):**

1. **Parsing** — Reads file format (openpyxl for xlsx, pandas for csv), extracts metadata
2. **Sheet Analysis** — For each sheet: row count, column count, data types, null percentages
3. **Dataset Type Inference** — Heuristics to classify as transactional, dimensional, timeseries, metadata
4. **Numeric Summaries** — Min, max, mean, std dev for numeric columns; percentiles for key fields
5. **Quality Scoring** — Detects: missing data patterns, type inconsistencies, duplicate rows, outliers
6. **Confidence Calibration** — For each metric, returns confidence score based on heuristic certainty
7. **Recommendations** — Ranked list of cleanup actions (delete empty columns, fix date format, etc.)

**Example output:**

```json
{
  "file": "sales_2026.xlsx",
  "sheets": [
    {
      "name": "Q1 Data",
      "rows": 15420,
      "columns": 8,
      "data_types": ["string", "date", "float", "int", ...],
      "null_percentages": {"col_3": 0.05, "col_7": 0.22},
      "inferred_type": "transactional",
      "confidence_dataset_type": 0.89,
      "numeric_stats": {
        "revenue": {"min": 0, "max": 50000, "mean": 12340, "std": 8900},
        "null_pct": {"confidence": 0.95}
      },
      "quality_issues": [
        {"type": "missing_data", "column": "customer_id", "pct": 0.05, "severity": "high", "confidence": 0.92},
        {"type": "inconsistent_format", "column": "order_date", "pct": 0.03, "severity": "medium", "confidence": 0.87}
      ],
      "recommendations": [
        {"action": "delete_empty_columns", "impact": "high", "effort": "low"},
        {"action": "standardize_date_format", "impact": "medium", "effort": "medium"}
      ]
    }
  ],
  "overall_readiness": "ready_with_caveats",
  "confidence_readiness": 0.78
}
```

**Activation (as PM agent, for strategic planning):**

You don't directly activate Agent 1 from the PM side — it runs automatically on every API call. But when planning accuracy improvements:

```
Agent 1, help me understand: which heuristics are least confident?

Context:
- Last week's analysis errors: [list of 5 files misclassified]
- Current confidence calibration: 0.71
- Target: 0.85

Please:
1. Analyze the 5 failures — what heuristics failed and why?
2. Suggest 3 new heuristics or tweaks that would catch these cases
3. Estimate impact on overall confidence if we add each
4. Recommend which 1 to prioritize for this sprint
```

---

### Agent 2: Deployment (Codex-Based)

| Field | Details |
|---|---|
| **Role** | API service owner, UI maintainer, request/response handling |
| **Codebase Location** | `src/agents/deployment.py` + `src/api/` + `src/ui/` |
| **Profile** | Fast execution (handle requests, validate input, format responses) |
| **Inputs** | HTTP request with file, API contract, UI wireframes |
| **Outputs** | HTTP response (JSON), Gradio UI updates, test results |
| **Integration** | Synchronous request handler; async file upload handling |
| **Performance Target** | <200ms response time (parsing handled by Agent 1) |
| **Success Metric** | API uptime ≥99.5%, zero P0 bugs at launch |

**What it does (in detail):**

1. **Request Handling** — Validates file format, size, API key; sanitizes input
2. **File Upload** — Stores file temporarily, triggers Agent 1 analysis
3. **Response Formatting** — Transforms Agent 1 output into JSON, with request ID for tracing
4. **Error Handling** — Graceful degradation (if confidence too low, returns "uncertain" rather than wrong classification)
5. **Gradio UI** — File upload widget, interactive results display, export options
6. **API Tests** — pytest suite covering happy path, edge cases, error scenarios
7. **Rate Limiting** — Track API calls per user, enforce quotas

**Example request/response:**

```
POST /api/v1/analyze
Content-Type: multipart/form-data

file: (binary .xlsx)
user_id: "user_123"

---

200 OK
{
  "request_id": "req_5d9f8c2a",
  "status": "success",
  "analysis": { ... },
  "processing_time_ms": 340,
  "cached": false
}
```

**Activation (as PM, for deployment planning):**

```
Agent 2, help me plan the next release.

Context:
- Next feature: async file processing (>100MB files)
- Current API: synchronous, 100MB limit
- Gradio UI: currently single-file upload

Please:
1. What's the smallest change to support async?
2. How do we avoid breaking existing API clients?
3. What new tests do we need?
4. What's the deployment risk?
5. How long to implement (estimate)?
```

---

### Agent 3: Reliability (Codex-Based)

| Field | Details |
|---|---|
| **Role** | Logging, monitoring, drift detection, performance grading |
| **Codebase Location** | `src/agents/reliability.py` + `src/middleware/` |
| **Profile** | Fast execution (detect problems, alert, grade quality) |
| **Inputs** | API logs, analysis outputs, user feedback, MLflow metrics |
| **Outputs** | Drift alerts, performance grades, quality reports |
| **Integration** | Runs post-analysis (async logging, periodic drift checks) |
| **Performance Target** | Drift detection <5min latency, logging <50ms per request |
| **Success Metric** | Alert accuracy (true positive >95%), zero undetected P0 issues |

**What it does (in detail):**

1. **Logging Middleware** — Logs every API call: timestamp, file metadata, analysis output, user feedback
2. **MLflow Integration** — Records analysis version, model parameters, confidence scores
3. **Drift Detection** — Compares current accuracy vs. historical baseline; alerts if >5% degradation
4. **Performance Grading** — Tracks API latency, uptime, error rates; assigns grade (A–F)
5. **User Feedback Integration** — When user says "you got this wrong," logs the correction and updates training data
6. **Periodic Reports** — Weekly digest: drift summary, performance grade, top failure modes

**Example drift alert:**

```
[ALERT] Confidence score accuracy dropped from 0.71 → 0.64 in last 24h
Possible causes:
- New Excel format (Excel 365 files with new column types)
- Seasonal pattern (month-end files have different structure)
- Heuristic regression (recent code change broke edge case)

Recommendation: Pause feature rollout, investigate top 10 failure cases
```

**Activation (as PM, for reliability strategy):**

```
Agent 3, help me understand our reliability posture.

Context:
- Current uptime: 97.2%
- Target: 99.5%
- P1 bug rate: 2% (1–2 bugs per 500 files)

Please:
1. What are the top 3 causes of downtime?
2. What are the top 3 failure modes users hit?
3. Which causes are fixable? Effort/impact?
4. What would get us from 97% → 99.5%?
5. What should we fix first?
```

---

## Layer 2: PM Agents (On-Demand Strategic)

### Agent 4: Research Lead

| Field | Details |
|---|---|
| **Mandate** | Understand users, synthesize feedback, identify pain points and opportunities |
| **Activation** | When you need user insights to inform decisions |
| **Inputs** | User interviews, support tickets, feedback forms, usage patterns |
| **Outputs** | Research summaries, persona updates, insight reports, risk assessments |
| **Cadence** | Bi-weekly user interviews, weekly feedback synthesis |

**Research Lead Activation Prompt:**

```
You are my Research Lead for the Multiagent Data Analysis Platform.

Context:
- We serve data analysts and ops teams who analyze 10-50+ workbooks/week
- Current problem: Users can't programmatically check file quality before import
- North Star: Confidence score reliability
- Current friction: Users don't trust our accuracy scores

I've attached:
- Interviews with 5 current users
- Support tickets from last 2 weeks
- Feature requests from beta users

Please:
1. Top 5 pain points, ranked by frequency and severity
2. Any surprises or contradictions in the data?
3. 2–3 unmet needs we could address
4. Risk assessment: What could cause users to churn?
5. 1-page research summary in our format

Be specific. Use direct quotes where possible. Flag your confidence (high/medium/low) for each finding.
```

**Handoff Chain:**
Research Lead → Strategy Advisor (prioritize) + PRD Writer (ground in user insights) + Data Analyst (validate with metrics)

---

### Agent 5: Strategy Advisor

| Field | Details |
|---|---|
| **Mandate** | Pressure-test strategy, evaluate trade-offs, prioritize roadmap |
| **Activation** | When deciding between features, OKR setting, roadmap choices |
| **Inputs** | Research summaries, OKRs, competitive landscape, business goals, metrics |
| **Outputs** | Strategic recommendations, risk assessments, prioritization frameworks |
| **Cadence** | Weekly sprint planning, bi-weekly roadmap reviews |

**Strategy Advisor Activation Prompt:**

```
You are my Strategy Advisor for the Multiagent Data Analysis Platform.

Context:
- North Star: Confidence score accuracy ≥0.85 by end of Q2
- Current: 0.71
- Q2 OKRs: [paste from okrs.md]
- Recent user research: [summary of key findings]
- Competitive landscape: [how competitors are moving]
- Team capacity: 3 technical agents + me (1 PM)

Decision I'm facing:
We can ship ONE of these features in Sprint 3:
A) Confidence score calibration (directly improves North Star)
B) Data cleaning recommendations (high user demand, increases stickiness)
C) Async file processing (enables >100MB files, unlocks new user segment)

Please:
1. Analyze each option: impact on North Star, user adoption, competitive position
2. What are the risks of each choice?
3. Which would you recommend and why?
4. How do we mitigate the risks of NOT doing the others?
5. What should we explicitly NOT do this quarter?

Use our RICE prioritization framework. Be direct.
```

**Handoff Chain:**
Strategy Advisor → PRD Writer (spec the recommendation) + Data Analyst (design success metrics) + Comms Writer (communicate decision)

---

### Agent 6: Data Analyst

| Field | Details |
|---|---|
| **Mandate** | Track metrics, validate experiments, flag trends, measure impact |
| **Activation** | Weekly metrics reviews, post-launch validation, OKR tracking |
| **Inputs** | Analytics dashboard, API logs, user activity, A/B test results |
| **Outputs** | Metric reports, trend analysis, experiment summaries, health assessments |
| **Cadence** | Weekly metrics sync (Monday mornings) |

**Data Analyst Activation Prompt:**

```
You are my Data Analyst for the Multiagent Data Analysis Platform.

Context:
- North Star: Confidence score accuracy
- Input metrics: Files analyzed/day, reanalysis requests, new users
- Output metrics: API uptime, response time, error rate
- Guardrails: User retention, false positive/negative rates

Here's last week's data: [paste or describe metrics]

Please:
1. Summarize what happened (key movements)
2. Are we on track for Q2 OKRs? [paste current OKRs]
3. Any anomalies or unexpected trends?
4. What metric needs my attention most?
5. What should I celebrate? What should I fix?

Use our metrics-framework.md hierarchy. Be precise with numbers.
```

**Handoff Chain:**
Data Analyst → You (decision-making) + Strategy Advisor (inform roadmap) + Comms Writer (stakeholder updates)

---

### Agent 7: PRD Writer

| Field | Details |
|---|---|
| **Mandate** | Draft product specs, user stories, acceptance criteria, edge cases |
| **Activation** | When a feature moves from "decision" to "build" |
| **Inputs** | Research summaries, strategic priorities, technical constraints, design direction |
| **Outputs** | PRDs, user stories, acceptance criteria, edge case lists |
| **Cadence** | On-demand (typically 1–2 PRDs per sprint) |

**PRD Writer Activation Prompt:**

```
You are my PRD Writer. We're building [feature name] for the Multiagent Data Analysis Platform.

Context:
- User research insight: [summary]
- Strategic priority: This moves [which OKR]
- Target user: [persona]
- Technical constraints: [known limits, file size, performance budget]
- Timeline: Must ship by [date]

Draft a PRD using our standard template. Include:
1. Problem statement (grounded in research)
2. Solution overview with clear scope (in/out of V1)
3. User stories with acceptance criteria (must-haves only)
4. Success metrics tied to our metrics framework
5. Top 5 edge cases and risks
6. Open questions I need to resolve

Write for engineers. Be specific, not vague. Flag assumptions I should validate.
```

**Handoff Chain:**
PRD Writer → QA & Edge Case agent (stress-test) → You (review + refinement) → Engineering (build)

---

## How You Orchestrate Both Layers

### Daily Rhythm

**Morning (15 min):**
1. Check metrics with Data Analyst → Any P0 issues overnight?
2. Scan Slack for blockers from technical agents
3. Prioritize your focus for the day

**Working Sessions (2–4 hours):**
- Activate PM agents as needed
  - Monday: Data Analyst (metrics) + Strategy Advisor (sprint planning)
  - Tue–Wed: PRD Writer (specs) + Research Lead (user insights)
  - Thu: Data Analyst (mid-cycle check)
  - Fri: Comms Writer (stakeholder update)

**End of Day (15 min):**
1. Log decisions in decision log
2. Update OKR progress
3. Check agent outputs for quality

### Weekly Rhythm

| Day | Agent | Activity | Output |
|---|---|---|---|
| **Monday AM** | Data Analyst | Weekly metrics review | Trend report, action items |
| **Monday PM** | Strategy Advisor | Sprint planning, roadmap review | Prioritized sprint goal |
| **Tue–Wed** | PRD Writer + Research Lead | Deep work — specs, research synthesis | Draft PRD, research summary |
| **Thursday AM** | Data Analyst | Mid-cycle checkpoint (metrics, velocity) | Course-correction recommendations |
| **Friday PM** | Comms Writer | Stakeholder update, sprint retro | Summary for leadership |

### Quarterly Rhythm

| Milestone | Agents | Activity | Output |
|---|---|---|---|
| **OKR Setting** | Strategy Advisor + Data Analyst | Review last quarter, set ambitious goals | Filled OKR template |
| **Baseline Metrics** | Data Analyst | Record current state of all metrics | Baseline dashboard |
| **Competitive Scan** | Strategy Advisor | Review competitor moves | Threat/opportunity assessment |
| **Roadmap Planning** | All agents (coordinated) | Multi-agent roadmap brainstorm | Prioritized roadmap for next quarter |

---

## Communication Protocol

### When Agents Hand Off Work

**Rule:** Always provide the next agent with context, not just raw output.

**Example (Good):**

```
Research Lead → PRD Writer

Research summary (attached). Key findings:
- Users say "confidence score is the #1 blocker" (mentioned in 8/10 interviews)
- They want to know WHICH columns are uncertain (not just overall score)
- Current UI shows confidence per sheet, but they need per-column breakdown

PRD Writer, draft a feature spec for "per-column confidence display" that:
- Shows confidence score next to each column's stats
- Explains why confidence is high/low for that column
- Suggests user actions if confidence is low

Grounded assumptions (you should validate):
- Per-column view won't overwhelm users (currently only 50% use API, 50% UI)
- This feature will increase adoption (medium confidence from research)
```

**Bad (Don't Do This):**

```
Research summary attached. Use it for PRD.
```

### When You Review Agent Output

**Always ask:** "Is this high enough quality to pass to the next stage?"

**Quality bar by agent:**

| Agent | Quality Bar | Signs of Good Work |
|---|---|---|
| Research Lead | Research is grounded in 5+ interviews, specific quotes, confidence flags | Identifies surprises, contradictions, caveats |
| Strategy Advisor | Reasoning is clear, considers trade-offs, flags risks explicitly | Recommends boldly; explains why; shows thinking |
| Data Analyst | Numbers are precise, source cited, anomalies explained | Connects data back to strategy, flags what needs action |
| PRD Writer | User stories are testable, acceptance criteria are clear, edge cases identified | Grounded in research, risks flagged, open questions listed |

---

## Conflict & Decision Resolution

When two agents disagree:

**Scenario:** Strategy Advisor says "prioritize accuracy (North Star)" but Research Lead says "users want cleaning recommendations (adoption)."

**Your role:**
1. Have both agents write a 1-page position
2. Ask Data Analyst: "Which would move our metrics more?"
3. Make the call and log the reasoning
4. Update OKRs if needed

**Anti-pattern:** Letting agents debate endlessly. You're the PM — make the call.

---

## Agent Customization & Iteration

As you work with agents, you'll learn what works:

- **Adjust prompts** if you get output that's too generic/too narrow
- **Change activation frequency** if agents feel over/under-utilized
- **Combine agents** if you find they always work together (e.g., Research Lead + PRD Writer)
- **Version your prompts** in `06_ai_prompts_library/` so you can improve over time

**Example improvement loop:**

Week 1: PRD Writer gives vague acceptance criteria  
→ Add to PRD prompt: "Acceptance criteria must be testable without ambiguity"  
Week 2: PRD Writer includes acceptance criteria, but too granular  
→ Refine: "3–5 acceptance criteria per user story, not 10+"  
Week 3: Perfect granularity

---

## Measuring Agent Quality

Track these metrics per agent:

| Metric | How to Measure | Goal |
|---|---|---|
| **Output quality** | How many revisions needed before handoff? | 0–1 revision cycles |
| **Specificity** | Are outputs specific enough to act on? | No "add features" without detail |
| **Accuracy** | Do recommendations pan out? | >80% of suggested actions deliver expected impact |
| **Speed** | Time from activation to delivery | <24h for most tasks |

---

## Summary: The Dual-Agent Model

You now have a powerful setup:

**Layer 1 (Technical):** 3 agents run simultaneously in production, analyzing workbooks, serving requests, monitoring quality.

**Layer 2 (PM):** 4 agents activate on-demand to help you decide strategy, prioritize work, understand users, and plan launches.

**Your job:** Connect the layers. Use PM insights to improve technical performance. Use technical metrics to validate PM decisions.

**Output:** A product that is both strategically sound (researched, user-informed) and technically excellent (fast, reliable, accurate).

---

**Next Steps:**
1. Read the current sprint (`sprints/current.md`) to see agents in action
2. Review OKRs (`strategy/okrs.md`) to see where agent work ladders up
3. Run your first weekly sync with your PM agents (Monday morning, 30 min)

