# Product Context: Multiagent Data Analysis Platform

**Document Type:** Product Context  
**Created:** 2026-04-13  
**Last Updated:** 2026-04-13  
**Audience:** AI agents, engineers, PM, stakeholders  

---

## 1. Product Overview

| Field | Details |
|---|---|
| **Product Name** | Multiagent Data Analysis Platform |
| **Short Description** | API + UI for analyzing Excel and CSV files. Returns structured quality assessment: sheet counts, dataset type inference, row/column/cell summaries, numeric stats, confidence scoring, and cleanup recommendations. |
| **Phase** | Build (Q2 2026) — actively shipping features, optimizing reliability |
| **Team Model** | Solo PM + 3 technical Codex agents (Analysis, Deployment, Reliability) + 4 PM agents |
| **Launch Date** | Beta: Q1 2026 (March) / GA: Q2 2026 (May) |

---

## 2. User & Problem

### Target User

**Persona:** Data Analysts & Ops Teams
- Work with 10-50+ workbooks per week
- Need fast quality checks before importing to data warehouse or BI tool
- Currently spend 1-2 hours manually inspecting each file (row counts, missing data, type consistency)
- Often inherit workbooks from non-technical stakeholders with no metadata

**Where They Live:**
- Finance ops teams (consolidating monthly close data)
- Business analytics (preparing raw datasets for BI)
- Data engineering (vetting upstream data quality before pipeline)

### The Problem

**Job to be done:** "I need to assess whether this Excel file is clean enough to load into my system, without manually opening it in Excel and counting rows."

**Friction points:**
1. Manual inspection is error-prone (humans miss empty columns, skip rows, miscount)
2. No standardized way to describe data quality (each team uses different language)
3. Can't programmatically check workbook quality before importing
4. No confidence scoring on analysis (are we sure about what we detected?)

**Evidence:**
- Beta user interviews (8/10 users mentioned "manual checking" as painful)
- Support tickets: 40% ask "is my file ready to import?"
- Competitor analysis: No competitor offers file-level analysis API (they force users to upload to UI)

---

## 3. What We're Building

### Core Capability

**Workbook Analysis API**

```
INPUT: .xlsx, .xls, .csv file
    ↓
[Agent 1: Heuristics + ML parsing]
    ↓
OUTPUT: Analysis object with:
- Sheet metadata (count, names, dimensions)
- Dataset type inference (transactional, dimensional, timeseries)
- Row/column/missing-cell summaries
- Numeric statistics (min, max, mean, null %)
- Data quality metrics (consistency, completeness)
- Confidence score per metric (0.0–1.0)
- Cleanup recommendations (ranked by impact)
```

**Three Interfaces:**
1. **REST API** (FastAPI) — For backend systems, data pipelines
2. **Web UI** (Gradio) — For interactive exploration
3. **MLflow Registry** — Models and experiment tracking (internal)

### What This Enables

- Data teams can validate files **before import** (reduce pipeline errors)
- Automated data quality gates (alert on missing data > 20%, inconsistencies)
- Compliance/audit trail (timestamped analysis logged to MLflow)
- Future: AI-powered data cleaning recommendations

---

## 4. North Star Metric

**Primary:** Workbook Analysis Accuracy (Confidence Score Reliability)

**Definition:** For a given workbook, our confidence scores accurately predict whether a human data analyst would approve the file for import.

| Metric | Current (Mar 2026) | Target Q2 | Target Q3 |
|---|---|---|---|
| **Confidence Score Calibration** | 0.71 | 0.85 | 0.92 |
| Accuracy of "ready to import" classification | 76% | 88% | 95% |
| False positive rate (file marked OK but has issues) | 18% | 8% | <5% |
| False negative rate (file marked risky but is fine) | 6% | 4% | <3% |

**Why this metric:**
- Directly reflects user trust in the system
- Inputs are observable (confidence score) and actionable (improve heuristics, gather training data)
- Optimizing this naturally improves API reliability and user adoption

---

## 5. Strategic Position

### Market Context

**Competitor Landscape:**
- Larger vendors (Alteryx, Talend) have data quality modules but focus on transformation, not analysis
- No dedicated workbook analysis API — most force users to upload to web UI
- Opportunity: Be the "data quality gate for Excel before data warehouse"

**Differentiation:**
- API-first (integrate into pipelines, not just UI)
- Confidence scoring (users know how much to trust the analysis)
- Fast parsing (sub-1s for files <100MB)
- Open-source (lower friction to adoption)

### Product Moat

**Defensible by:**
1. Domain expertise (building accurate heuristics is hard; requires lots of real workbooks)
2. Network effects (more files analyzed → better training data → better accuracy)
3. Integration (becoming the de facto quality gate in data pipelines)

---

## 6. Key Features (V1 → V2 Roadmap)

### ✅ Shipped (Q1 2026)

- [x] Core workbook parser (xlsx, xls, csv)
- [x] Basic dataset type inference
- [x] Row/column/cell counting
- [x] REST API (FastAPI)
- [x] Gradio UI (interactive exploration)
- [x] MLflow experiment tracking

### In Progress (Q2 2026)

- [ ] Confidence score calibration (eval framework)
- [ ] Drift detection (alert when analysis accuracy drops)
- [ ] Extended numeric summaries (percentiles, outliers, skewness)
- [ ] Error categorization (missing data patterns)
- [ ] API rate limiting + logging middleware

### Planned (Q3 2026)

- [ ] Data cleaning recommendations (automated fixes)
- [ ] Custom heuristics (per-industry templates)
- [ ] Async file processing (>100MB files)
- [ ] Salesforce/Stripe/Shopify connectors (export workbooks)

---

## 7. Metrics Hierarchy

```
North Star: Confidence Score Accuracy
    ├── Input Metrics:
    │   ├── Files analyzed per day
    │   ├── Reanalysis requests (user corrections)
    │   ├── Feature flag adoption (new heuristics)
    │   └── Model training data volume
    │
    ├── Output Metrics:
    │   ├── API uptime
    │   ├── Response time (<1s, <10s)
    │   ├── Error rate (<0.5%)
    │   └── User retention (returning users)
    │
    └── Guardrail Metrics:
        ├── False positive rate (file marked OK, user finds issues)
        ├── API latency p95 (users won't tolerate >5s)
        ├── Support ticket volume
        └── Model training time (must be <4 hours)
```

---

## 8. Technical Constraints & Decisions

### Architecture Decisions

| Decision | Rationale | Trade-offs |
|---|---|---|
| 3 parallel Codex agents | Decouple analysis logic from deployment and reliability — different optimization profiles | Coordination overhead, eventual consistency |
| FastAPI + Gradio | Fast iteration, easy to prototype UI changes | Less mature than Django for large scale |
| MLflow for experiment tracking | Track model versions, confidence calibration, drift | Added operational complexity |
| pandas for parsing (not custom binary reader) | Faster to build, covers 90% of use cases | Not optimal for very large files (>500MB) |

### Known Constraints

- **File size limit:** 100MB (current implementation)
- **Parsing speed:** Best-effort sub-1s for <10MB, <10s for 100MB
- **Supported formats:** .xlsx, .xls (openpyxl), .csv (pandas)
- **Inference time:** Must fit in <3s API response budget

---

## 9. Success Criteria for Build Phase

By end of Q2 2026 (June 30), we consider Build phase successful if:

| Criterion | Target | Current | Owner |
|---|---|---|---|
| **Accuracy** | Confidence score calibration ≥0.85 | 0.71 | Agent 1 (Analysis) + Data Analyst |
| **Reliability** | API uptime ≥99.5% | 97.2% | Agent 3 (Reliability) |
| **Adoption** | 50+ beta users actively using API | 12 | Agent 2 (Deployment) |
| **Quality** | Zero P0 bugs, <2 P1 bugs in production | 1 P0, 3 P1 | All agents + PM |
| **Velocity** | Ship 2+ features per sprint (2-week) | 1.5 avg | PM + Research Lead |

---

## 10. Handoff to Next Phase

### Growth Phase Triggers (Q3 2026)

We transition from Build → Growth when:
- Confidence score ≥0.85 (North Star threshold)
- 50+ paying/active beta users
- <5% P1 bug rate
- API response times stable <2s p95

### Growth Phase Priorities

- Data cleaning recommendations (new feature, increases stickiness)
- Async processing (enable >100MB files)
- Custom connectors (Salesforce, Stripe, Shopify)
- Community/marketplace (user-contributed heuristics)

---

## 11. PM Role & AI Team

### You (PM Orchestrator)

- **Monday:** Check metrics with Data Analyst → prioritize blockers
- **Tue–Thu:** Deep work with Strategy Advisor (roadmap), PRD Writer (specs), Research Lead (user feedback)
- **Friday:** Stakeholder update via Comms Writer, Sprint retro

### AI Agents You Work With

#### Tier 1: Technical Agents (embedded in product)
1. **Agent 1 (Analysis Pipeline)** — Codex-based workbook parsing, heuristics, confidence scoring
2. **Agent 2 (Deployment)** — Codex-based API testing, gradio UI updates
3. **Agent 3 (Reliability)** — Codex-based logging, drift detection, grading

#### Tier 2: PM Agents (activate on-demand)
1. **Research Lead** — User interviews, feedback synthesis, pain point discovery
2. **Strategy Advisor** — Roadmap decisions, trade-off analysis, competitive positioning
3. **Data Analyst** — Metrics tracking, experiment validation, trends
4. **PRD Writer** — Feature specs, user stories, acceptance criteria

---

## 12. Key Principles for This Product

**Principle 1: Data Is the Product**  
Every file analyzed generates training data. Each analysis error teaches us to improve heuristics. By Q3, we'll have 50K+ real workbooks — a defensible moat.

**Principle 2: AI Handles Scale, Humans Handle Judgment**  
Agents parse workbooks at scale and flag anomalies. You decide: is this a heuristic update? A user education moment? A product limitation we accept?

**Principle 3: Instrument Everything**  
From day one, every API call is logged: file size, sheet count, time taken, confidence score, user feedback. This is our data foundation for drift detection.

**Principle 4: Fail Fast, Learn Faster**  
Confidence score wrong on some file? Don't wait for next sprint — log it, learn from it, update heuristics. Fast feedback loop.

---

## 13. References & Artifacts

- **OKRs:** `product-os/strategy/okrs.md`
- **Metrics Framework:** `product-os/metrics/framework.md`
- **Core PRD:** `product-os/prd/workbook-analyzer-v1.md`
- **Current Sprint:** `product-os/sprints/current.md`
- **AI Team Roster:** `product-os/ai-team.md`
- **Code Repo:** `https://github.com/ai-products-os/multiagent-dataanalysis` (private)

---

## 14. Glossary (Product-Specific Terms)

| Term | Definition | Used by |
|---|---|---|
| **Confidence score** | 0.0–1.0 probability that our analysis is correct for a given metric | PM, analysts, API users |
| **Heuristic** | Rule-based logic to infer dataset type, detect patterns, score quality | Agents 1 & 3 |
| **Drift detection** | Monitoring whether analysis accuracy degrades over time (e.g., new Excel format breaks parser) | Agent 3 |
| **Dataset type** | Classification: transactional, dimensional, timeseries, metadata | Agent 1 output |
| **Reanalysis request** | User-submitted correction ("you marked this as OK, but it's not") — signals where heuristic failed | Input metric |

---

**End of Product Context**

*This document is a living artifact. Update it when strategic direction changes, North Star shifts, or we learn something fundamental about users or market.*
