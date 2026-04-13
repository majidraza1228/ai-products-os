# Product Requirements Document: Workbook Analyzer V1

## Document Header

| Field | Value |
|---|---|
| **Feature / Initiative** | Workbook Analyzer Core Feature |
| **PM Owner** | [Your name] |
| **Engineering Lead** | [Agent 2: Deployment] |
| **Design Lead** | [Gradio UI specialist] |
| **Status** | Live (Shipped Q1 2026) |
| **Created** | 2025-12-15 |
| **Last Updated** | 2026-04-13 |
| **Target Launch** | 2026-03-01 (completed) |

---

## 1. Problem Statement

### The Problem

Data analysts and ops teams spend 1-2 hours manually inspecting Excel and CSV files to assess quality before importing to data warehouses or BI tools. This manual process is:

- **Error-prone** — humans miss empty columns, miscount rows, miss data type inconsistencies
- **Unscalable** — teams analyzing 10-50+ files/week lose days to manual inspection
- **No standardization** — each team describes data quality differently, making it hard to automate downstream processes
- **No confidence signals** — analysts don't know how much to trust their own inspection

### Who It Affects

- **Finance ops teams** — Consolidating monthly close data from multiple sources (10-30 files/month)
- **Business analytics** — Preparing raw datasets for BI tools (50+ files/month)
- **Data engineering** — Vetting upstream data quality before loading to warehouse
- **Operations** — Managing supplier/partner data feeds with inconsistent quality

### Evidence / Data Supporting This

- **Beta user research (Q1 2026):** Interviewed 8 data analysts; 8/8 mentioned "manual file checking" as time-consuming
- **Support tickets (Jan-Feb 2026):** 40% of early user questions were "is my file ready to import?" or "why is this column missing?"
- **Competitive analysis:** Alteryx, Talend, Power Query all have data quality modules, but none offer file-level analysis API
- **Opportunity size:** Market research suggests 500K+ data analysts globally; even 1% adoption = 5K users

### Why Now

1. **Generative AI makes this solvable** — LLM-powered heuristics can learn workbook patterns from examples
2. **Remote/distributed work** — Teams can't visually inspect files together; need programmatic quality gates
3. **Data governance trend** — Compliance requirements (SOX, HIPAA) demand audit trails on data provenance
4. **Competitive gap** — First-mover advantage in the "data quality API" space

---

## 2. Goals & Success Metrics

### Primary Goal

**Enable data teams to programmatically assess workbook quality before import, reducing time spent on manual inspection by 80% and improving accuracy of quality judgments.**

| Metric | Current Baseline (Q1 2026) | Target (End of Q2) | Target (End of Q3) | How We Measure |
|---|---|---|---|---|
| **Confidence Score Accuracy** | 0.71 | 0.85 | 0.92 | % of files marked "ready" by our model where analysts agree |
| **API adoption among beta users** | 12 users | 50+ users | 200+ users | Active API keys, API calls/week |
| **Average time saved per file** | N/A (launch baseline) | 45 min/file | 50 min/file | Post-import survey, user interviews |
| **False positive rate** | 18% | 8% | <5% | % of files we mark "OK" but user finds issues |
| **False negative rate** | 6% | 4% | <3% | % of files we mark "risky" but are actually fine |

### Non-Goals (What This Will NOT Achieve)

- We will NOT automatically clean/fix data — only recommend actions
- We will NOT support all file formats (v1 scope: xlsx, xls, csv only)
- We will NOT handle files >100MB (v1 scope)
- We will NOT provide real-time collaborative editing (that's a different feature)
- We will NOT replace data validation in the warehouse layer (we're a gating layer, not the source of truth)

---

## 3. User Stories

| # | User Story | Priority | Acceptance Criteria |
|---|---|---|---|
| **1** | As a finance analyst, I want to upload a monthly close workbook and instantly see quality metrics so I don't spend 1 hour manually inspecting it | Must | 1. User can upload .xlsx file via API or UI \n 2. System returns analysis within 5 seconds \n 3. Analysis includes: sheet count, row count, column count, data types, null percentages \n 4. User receives confidence score (0.0–1.0) for each metric |
| **2** | As a data engineer, I want to know which columns have missing data and how much so I can decide if I should fill, drop, or flag for manual review | Must | 1. Analysis shows null % for each column \n 2. Columns ranked by null % (high to low) \n 3. Recommendation: "Delete empty_column_5 (100% null)" or "Review customer_id (8% missing)" \n 4. Confidence score for null % detection |
| **3** | As a BI analyst, I want the system to infer what type of data this is (transactional, dimensional, timeseries) so I know how to model it downstream | Should | 1. System classifies dataset as one of: transactional, dimensional, timeseries, metadata \n 2. Confidence score for classification (high/medium/low) \n 3. Brief explanation of why (e.g., "transactional: 15K+ rows, primary key detected, date column present") |
| **4** | As an ops manager, I want a confidence score on the entire workbook readiness so I can decide if it's safe to import or if someone should review first | Must | 1. Overall readiness score (0.0–1.0) based on: null %, type consistency, row count, data quality issues \n 2. Classification: "ready", "ready_with_caveats", "needs_review" \n 3. Explanation of top 3 concerns (if any) |
| **5** | As a data analyst, I want to see numeric statistics (min, max, mean, std dev) for numeric columns so I can spot outliers or unusual distributions | Should | 1. For each numeric column, show: min, max, mean, median, std dev, null % \n 2. Show percentiles (5th, 25th, 75th, 95th) for large columns (>1000 rows) \n 3. Flag if distribution looks skewed or has outliers (e.g., >3 std devs from mean) \n 4. Confidence score for each statistic |
| **6** | As a developer, I want a REST API so I can integrate file analysis into my data pipeline without visiting the UI | Must | 1. POST /api/v1/analyze accepts multipart file upload \n 2. Returns JSON with analysis object \n 3. Includes request_id for tracing and caching \n 4. Rate limiting: 100 requests/day per API key |
| **7** | As a business analyst, I want a simple UI to upload files and explore results interactively | Should | 1. Gradio interface with file upload widget \n 2. Results displayed in collapsible sections (sheets, columns, stats) \n 3. Export results as JSON or CSV \n 4. Show my analysis history (last 10 files) |

---

## 4. Solution Overview

### Description

**Workbook Analyzer V1** is an API + web UI that accepts .xlsx, .xls, or .csv files and returns a structured quality assessment. The system uses a combination of rule-based heuristics (openpyxl/pandas parsing) and learned patterns (MLflow-tracked models) to detect data quality issues and score confidence.

**Core workflow:**

```
User uploads file (.xlsx/.csv)
      ↓
Agent 1 (Analysis Pipeline) parses workbook
      ↓
Heuristics score each metric (null %, type consistency, etc.)
      ↓
Confidence calibration (is our score reliable?)
      ↓
Recommendations generated (ranked by impact)
      ↓
Response returned (API) or displayed (UI)
      ↓
Agent 3 (Reliability) logs results for drift detection
```

### Key Flows / Interactions

#### Flow 1: API Upload (REST)

```
POST /api/v1/analyze
{
  "file": <binary>,
  "user_id": "user_123",
  "format_hint": "xlsx" (optional)
}

Response (200 OK):
{
  "request_id": "req_5d9f8c2a",
  "analysis": {
    "sheets": [...],
    "overall_readiness": "ready_with_caveats",
    "confidence_readiness": 0.78,
    "processing_time_ms": 340,
    "recommendations": [...]
  }
}
```

**Error cases:**
- 400 Bad Request: Invalid file format or corrupted file
- 413 Payload Too Large: File > 100MB
- 429 Too Many Requests: Rate limit exceeded
- 500 Internal Server Error: Analysis failed (rare; returned with fallback metadata)

#### Flow 2: UI Upload (Gradio)

1. User clicks "Upload File" widget
2. Selects .xlsx, .xls, or .csv from filesystem
3. System displays loading spinner (processing time varies by file size)
4. Results displayed in tabs: Sheets, Columns, Numeric Stats, Recommendations
5. User can: export JSON, clear history, start new upload

#### Flow 3: Repeat Analysis / Caching

- If user uploads the same file twice in 24 hours, system returns cached result (same request_id, `cached: true`)
- User can force re-analysis with `force_reprocess: true` flag

### Design Links

- **Gradio UI mockups:** [Link to Figma — this is placeholder]
- **API documentation:** [Link to OpenAPI spec — published in code repo]
- **Example responses:** [Link to docs/examples/ in code]

### Out of Scope for V1

- Async file processing (files >100MB)
- Data cleaning / automatic fixes (recommendations only)
- Custom heuristics per industry (will come in V2)
- Salesforce/Stripe/Shopify connectors (V2/V3)
- Real-time collaborative editing
- Historical version comparison

---

## 5. Technical Considerations

### Key Technical Dependencies

| Component | Technology | Rationale |
|---|---|---|
| **File parsing** | openpyxl (xlsx/xls), pandas (csv) | Industry standard, handles 90% of real-world formats |
| **Heuristics** | Python functions + numpy/scipy | Fast, deterministic, debuggable |
| **ML models** | MLflow + scikit-learn | Version control for model iterations, experiment tracking |
| **API framework** | FastAPI | Fast startup, async-ready, automatic OpenAPI docs |
| **UI** | Gradio | Simple file upload widget, no frontend framework overhead |
| **Logging** | Python logging + MLflow | Structured logs, experiment tracking integrated |

### Data Requirements

**Input data:**
- .xlsx files (OpenXML format)
- .xls files (legacy Excel binary format)
- .csv files (plain text, comma/tab/semicolon delimited)
- File size: 100 bytes — 100MB

**Training data for confidence calibration:**
- 1,000+ real workbooks analyzed in beta (Q1 2026)
- Manual annotations: "ready" vs. "needs review" by human expert
- Used to calibrate confidence scores

**Output data:**
- Analysis object (JSON)
- Logged to MLflow for experiment tracking and drift detection

### APIs / Integrations Required

| Integration | Purpose | Status |
|---|---|---|
| **MLflow API** | Log models, track confidence metrics | Completed (Q1) |
| **User authentication** | API key validation, rate limiting | Completed (Q1) |
| **Logging backend** | Structured logs sent to [your logging service] | Completed (Q1) |

### Known Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **File format variation** | High | Parser fails on edge-case Excel files | Test against 100+ real workbooks; graceful fallback with partial metadata |
| **Performance degradation** | Medium | Analysis takes >10s for large files | Implement timeout; return partial result if full analysis takes >10s |
| **Confidence score miscalibration** | Medium | Users trust our score, but it's wrong | Monthly retraining on user feedback; drift detection alerts |
| **Data drift** | Medium | New Excel versions break parser | Monitor for parsing errors; weekly updates to openpyxl |

---

## 6. AI/ML Considerations

### What AI/ML Is Being Used For

1. **Heuristic confidence scoring** — For each metric (null %, type consistency, etc.), assign a confidence score based on:
   - Data quality indicators (e.g., consistent format = high confidence)
   - File characteristics (e.g., large sample size = higher confidence than small file)
   - Historical accuracy (what % of our predictions were correct for similar files?)

2. **Dataset type inference** — Classify as transactional/dimensional/timeseries/metadata using:
   - Column name patterns (e.g., "order_id" suggests transactional)
   - Data type distribution (e.g., mostly integers → transactional; many string columns → dimensional)
   - Row/column ratios (e.g., many columns, few rows → metadata)

3. **Anomaly detection** — Flag potential issues:
   - Duplicate rows (hash-based, fast)
   - Outliers in numeric columns (z-score > 3)
   - Type inconsistencies (column marked "string" but has numbers)

### Training Data Requirements

**Current (Q1 2026):**
- 1,000+ real workbooks from beta users
- Manual labels: "ready for import" vs. "has issues" (8/10 agreement between 2 annotators)
- Used to calibrate confidence scores

**Target (Q2 2026):**
- 5,000+ workbooks (sample every 100 uploaded files for annotation)
- Stratified by industry/size/format
- Improve confidence calibration from 0.71 → 0.85

**Target (Q3 2026):**
- 10,000+ workbooks
- Dataset type classifiers retrained
- Domain-specific heuristics (finance vs. analytics vs. ops)

### Model Performance Metrics (What "Good" Looks Like)

| Metric | Current | Target Q2 | Target Q3 |
|---|---|---|---|
| **Confidence score calibration** | 0.71 | 0.85 | 0.92 |
| (Does our confidence score match human judgment?) | | | |
| **False positive rate** | 18% | 8% | <5% |
| (File marked OK but has issues) | | | |
| **False negative rate** | 6% | 4% | <3% |
| (File marked risky but is actually fine) | | | |
| **Dataset type inference accuracy** | 84% | 92% | 96% |
| **Null % detection accuracy** | 98% | 99%+ | 99.5%+ |

### Fallback if AI Fails or Is Wrong

1. **Parser fails** → Return partial metadata (sheet count, basic row/column count) with confidence 0.0
2. **Confidence score miscalibrated** → Return analysis but flag confidence as "unverified" until retraining
3. **Dataset type inference fails** → Return "unknown" classification with list of candidate types
4. **Anomaly detection false positive** → User can dismiss via API feedback; logged for retraining

### How Will Users Know When AI Was Involved

- **Confidence scores** are explicitly labeled as ML-driven ("Confidence: 0.89 based on 5K+ similar files")
- **Recommendations** include reasoning ("Delete empty_column_5: 100% null, confidence 0.99")
- **Dataset type inference** shows supporting evidence ("Inferred: transactional, based on: primary key found, date columns, 15K rows")

---

## 7. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Users trust confidence score too much** | High | False positive → user imports bad data, causes downstream issues | (a) Show supporting evidence for each metric (b) Add "human review recommended" threshold (c) Track user corrections as feedback signal |
| **Confidence score is miscalibrated** | Medium | Users distrust the system if it's wrong too often | (a) Monthly retraining on feedback (b) Drift detection alerts (c) Conservative thresholds until calibrated |
| **Parser fails on new Excel formats** | Medium | Graceful degradation, but user loses value | (a) Continuous testing against real files (b) Upgrade openpyxl monthly (c) Partial results fallback |
| **Performance: analysis takes >10s** | Low (currently <1s for avg file) | Poor UX, users abandon tool | (a) Timeout after 10s, return partial result (b) Async processing (Q2/Q3 roadmap) (c) Caching for repeated uploads |
| **User privacy: logging sensitive data** | Medium | Data leaks if logs are compromised | (a) Tokenize sensitive columns in logs (b) No PII in request logs (c) Encrypted storage (d) User consent at sign-up |
| **Drift detection false alarms** | Low | Alert fatigue, team ignores real issues | (a) High threshold (>5% accuracy drop) (b) Manual review before alerting (c) Feedback loop to tune thresholds |

---

## 8. Timeline & Milestones

| Milestone | Owner | Target Date | Status | Notes |
|---|---|---|---|---|
| Design finalized | Gradio UI specialist | 2025-12-20 | ✓ Complete | UI spec signed off by PM |
| Core parser (xlsx, csv) | Agent 1 | 2026-01-15 | ✓ Complete | Handles 95%+ of real workbooks |
| Heuristics (null %, types, stats) | Agent 1 | 2026-01-30 | ✓ Complete | All core metrics implemented |
| API service (FastAPI) | Agent 2 | 2026-02-05 | ✓ Complete | REST endpoints, rate limiting, error handling |
| Gradio UI | Agent 2 | 2026-02-15 | ✓ Complete | File upload, results display, export |
| Testing (unit, integration, e2e) | Agent 3 + QA | 2026-02-20 | ✓ Complete | 200+ test cases, 95%+ coverage |
| Beta launch (12 users) | You + Agent 2 | 2026-03-01 | ✓ Complete | Recruited from early access list |
| Gather 1,000+ files for training | You + Research Lead | 2026-03-31 | ✓ Complete | Every 100 files annotated for calibration |
| Confidence calibration v1 | Agent 1 + Data Analyst | 2026-04-15 | In Progress | Target: 0.85 calibration score |
| GA launch (public API) | You + Agent 2 | 2026-05-01 | Planned | Announce to customers |

---

## 9. Open Questions

| # | Question | Owner | Status | Resolution |
|---|---|---|---|---|
| **1** | Should we support .json and Parquet formats in V1? | You | Open | DECIDED (2026-04-12): No, too many edge cases. Target Q2. |
| **2** | How do we handle multi-sheet workbooks with different schemas per sheet? | Agent 1 | Open | DECIDED: Analyze each sheet independently, flag if inconsistencies detected. |
| **3** | What confidence threshold triggers "needs review" vs. "ready"? | Data Analyst | Open | TBD: Run analysis on 5K files, let data inform threshold. Target: 75%+. |
| **4** | Do we log file contents or only metadata? | You | Open | DECIDED: Metadata only (sheet names, row counts, data types). No PII. |
| **5** | How frequently do we retrain the confidence model? | Agent 1 | Open | DECIDED: Monthly, as we collect user feedback. Triggered by drift detection. |

---

## 10. Appendix

### A. User Research Summary

**Who:** 8 data analysts (finance, analytics, ops)  
**Method:** 45-min interviews  
**Key Findings:**
1. All 8 spend 1-2 hours/week on manual file inspection (time-consuming pain point)
2. 7/8 mentioned "no standardized way to describe data quality" (lacks shared language)
3. 5/8 have had import errors from bad data (costly, embarrassing)
4. All 8 would pay for a tool that automates this

**Quotes:**
- "I open Excel, count rows, check for blanks... it's mind-numbing." — Finance ops manager
- "When I get a file from a vendor, I have no idea if it's clean. I just hope it works." — Analytics lead
- "If I could get a quality score before importing, I'd catch errors earlier." — Data engineer

### B. Competitive Analysis

| Product | File Analysis | Confidence Scoring | API | Price |
|---|---|---|---|---|
| Alteryx | ✓ (visual, not programmatic) | ✗ | Limited | $5K+/mo (enterprise) |
| Talend | ✓ (visual, rule-based) | ✗ | Limited | $4K+/mo (enterprise) |
| Power Query | ✓ (manual) | ✗ | ✗ | Included in Office 365 |
| **Our product** | ✓ API + UI | ✓ 0.71 currently | ✓ REST | Freemium (TBD) |

**Opportunity:** First file-level analysis API with confidence scoring.

### C. Analytics Dashboard

[Placeholder: Dashboard showing daily uploads, avg confidence scores, top issues detected]

---

**Version history:**
- v1.0 (2026-01-15): Initial PRD, launched Q1 2026
- v1.1 (2026-04-13): Updated metrics, added calibration targets

