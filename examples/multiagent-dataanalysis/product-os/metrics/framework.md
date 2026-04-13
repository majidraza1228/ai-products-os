# Metrics Framework: Multiagent Data Analysis Platform

**Document Type:** Product Metrics Hierarchy  
**Version:** Q2 2026  
**Last Updated:** 2026-04-13  

---

## The Metrics Hierarchy

```
┌─────────────────────────────────────────────────┐
│  North Star: Confidence Score Accuracy (0.71)  │
│  → Does our analysis reliably predict whether   │
│    users think a file is ready to import?       │
└────────────────────┬────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
     Input       Output      Guardrail
   Metrics     Metrics       Metrics
```

---

## North Star Metric

**Name:** Confidence Score Accuracy (Calibration)

**Definition:** For workbooks analyzed by our system, the confidence scores we assign predict whether human data analysts would approve the file for import.

**Measurement:**
- Take 100 random files analyzed in the last week
- Show each to an analyst with our confidence score hidden
- Analyst votes: "ready" or "needs review"
- Calculate: % of time our confidence score aligns with analyst decision
  - High confidence (0.8+) + analyst says ready = ✓ correct
  - Low confidence (0.4-) + analyst says needs review = ✓ correct
  - High confidence + analyst says needs review = ✗ wrong
  - Low confidence + analyst says ready = ✗ wrong

**Current:** 0.71 (71% accuracy)  
**Target Q2:** 0.85  
**Target Q3:** 0.92  

**Why this metric:**
1. **Reflects user value** — Directly measures whether users can trust our analysis
2. **Predicts adoption** — If confidence is accurate, users will integrate us into pipelines
3. **Actionable** — Improvements in calibration come from better heuristics and training data
4. **Defensible moat** — As we collect more files, calibration improves, competitors can't catch up

**Measurement cadence:** Weekly (Mondays, Data Analyst pulls calibration report)

**Owner:** Data Analyst + Agent 1 (Analysis Pipeline)

**Dashboard:** [Link to calibration dashboard — see Appendix A]

---

## Input Metrics (Leading Indicators)

These metrics predict movement in the North Star. Improving these should move confidence calibration.

| Input Metric | How It Drives North Star | Current | Target Q2 | Measurement |
|---|---|---|---|---|
| **Files analyzed per week** | More files = more training data = better heuristics → better accuracy | 1.2K files/week | 10K files/week | Count via API logs |
| **New heuristics tested per sprint** | Testing more rules → finding better ones → higher accuracy | 0 per sprint | 3-5 per sprint | Agent 1 feature flags log |
| **User corrections submitted** | "You got it wrong" feedback → identify heuristic failures → fix them | 12 corrections so far | 100+ per month (at 50 users) | MLflow feedback logs |
| **Training data size** | Larger labeled dataset → better model calibration | 1,000 files | 5,000 files | Count of annotated workbooks |
| **Reanalysis requests** | When users re-analyze same file = signal that our first analysis was wrong | 5/week | <2/week (lower is better) | API logs |

### Input Metric Deep Dives

#### KR1: Files Analyzed Per Week (1.2K → 10K)

**Why this matters:** Each file is training data. With 1,000+ real workbooks, we can retrain confidence models weekly and improve calibration.

**How to move it:**
- User acquisition (KR3.1 — grow to 50 users)
- Integrations (help users pipe files automatically into our API)
- Use case acceleration (target finance month-end close, business quarterly reporting)

**Measurement:** Query API database weekly
```sql
SELECT COUNT(*) FROM api_requests 
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
AND request_type = 'analyze'
```

**Owner:** Data Analyst (tracking) + Research Lead (user growth strategy)

#### KR2: New Heuristics Tested Per Sprint (0 → 3-5)

**Why this matters:** Better heuristics = better accuracy. We need an experimentation culture.

**How to move it:**
- Agent 1 analyzes false positives each week
- Proposes new rules to prevent them
- Implements in feature flag, tests on holdout data
- If improves calibration, merges; otherwise discards

**Measurement:** MLflow experiment log

**Owner:** Agent 1 (implements) + Data Analyst (measures impact)

#### KR3: User Corrections (Feedback Loop)

**Why this matters:** When user corrects us ("you marked OK but it's not"), we learn where heuristics fail.

**How to move it:**
- Simple UI button: "This analysis was wrong"
- Logs file + correction + what we got wrong
- Used to retrain

**Measurement:** API feedback endpoint logs

**Owner:** Agent 3 (logging) + Agent 1 (incorporate feedback)

---

## Output Metrics (Lagging Indicators)

These measure outcomes *after* we ship. They confirm North Star is moving.

| Output Metric | What It Measures | Current | Target Q2 | Measurement |
|---|---|---|---|---|
| **API uptime** | System reliability (users can depend on us) | 97.2% | 99.5%+ | Status page + PagerDuty logs |
| **Response time (p95)** | User experience (not too slow) | 1.2s | <3s | API middleware logs |
| **Error rate** | System health (not crashing) | 0.8% | <0.5% | API error count / total requests |
| **User retention (WAU/MAU)** | Are users coming back? | 80% | 70%+ (accounting for new users) | Login events |
| **NPS score** | User satisfaction | Not measured yet | 40+ | Quarterly survey |
| **Churn rate** | Do users abandon us? | 0% (no paid tier yet) | <5% (at launch) | Account deletion events |
| **Time saved per file** | User value realized | Not measured | 45 min/file | Post-import survey |

### Output Metric Deep Dives

#### KR1: API Uptime (97.2% → 99.5%)

**Why this matters:** Users won't integrate us into pipelines if we crash. 99.5% = ~2 hours downtime per month (tolerable); 97.2% = ~7 hours (not tolerable).

**Current issues:**
- Parser timeout on large files (Agent 1 takes >10s)
- Database connection pooling at peak load

**How to improve:**
- Implement timeout handler (partial results instead of failure)
- Add request queue
- Scale database read replicas
- Monitor continuously

**Measurement:** CloudFlare status page + custom monitoring

**Owner:** Agent 3 (Reliability) + Agent 2 (Deployment)

#### KR2: Response Time p95 (<3s)

**Why this matters:** Slow API = bad UX = users abandon. Target: sub-1s for <10MB files, <10s for 100MB.

**Current:** 1.2s average
- 95th percentile: 8s (too slow for large files)

**How to improve:**
- Caching: if same file uploaded twice, return cached result
- Optimization: Agent 1 heuristics are slow on some files (profile and optimize)
- Async: queue large files, return job ID immediately (Q2/Q3 feature)

**Measurement:** API middleware timestamps

**Owner:** Agent 2 (deployment) + Agent 1 (optimization)

#### KR3: Error Rate (<0.5%)

**Why this matters:** Errors = poor UX + support burden. 0.8% error rate = ~100 errors per 12K files (unacceptable).

**Current:** 0.8% (~100 errors per 12K files)
- 40% = timeout (large file, parser takes >10s)
- 30% = malformed CSV (missing delimiters)
- 20% = .xlsm files (macro-enabled Excel, not standard)
- 10% = other edge cases

**How to improve:**
- Timeout handler (for large files)
- Better CSV dialect detection (pandas.read_csv with infer_delimiter)
- .xlsm conversion to .xlsx
- Comprehensive edge-case testing

**Measurement:** API error logs

**Owner:** Agent 3 (monitoring) + Agent 1 (fixes)

#### KR4: User Retention (70%+)

**Why this matters:** Tells us if users find value. Dropping retention = product doesn't solve problem.

**Definition:** % of users active in week N who are also active in week N+1

**Current:** 80% (12 users, too small to be meaningful)

**Target:** 70%+ at scale (50+ users)

**How to improve:**
- Onboarding: first-run experience (Agent 2 improving Gradio UI)
- Use cases: help users see concrete value (Research Lead interviews for use cases)
- Documentation: clear API docs + examples

**Measurement:** User login events (weekly cohorts)

**Owner:** Data Analyst (tracking) + Research Lead (improvement strategy)

---

## Guardrail Metrics (Don't Degrade)

These metrics protect what matters. We optimize North Star *while protecting guardrails*.

| Guardrail | Why It Matters | Current | Alert Threshold |
|---|---|---|---|
| **False positive rate** | Users trust us with bad files → downstream errors | 18% | <8% by mid-Q2 |
| **False negative rate** | Users reject good files → lost productivity | 6% | <4% by mid-Q2 |
| **Parsing latency (p50)** | Fast feedback loop (don't make users wait) | 0.8s | <2s |
| **Model training time** | Can retrain weekly without ops burden | 45 min | <4 hours |
| **Support tickets about accuracy** | Are users frustrated? | 2/week | <1/week |

### Guardrail Deep Dives

#### False Positive Rate (File marked OK, but has issues)

**Why it matters:** User trusts our score, imports file, finds issues downstream. Costly + reputation damage.

**Current:** 18%
- Example: File with 8% missing data marked "OK" but user discovers the gaps downstream

**How to manage:**
- Lower confidence threshold for "ready" (more false negatives, fewer false positives)
- Add hard rules ("if >5% missing, always recommend review")
- User feedback loop (when user says we're wrong, log and retrain)

**Target:** <8% by end of Q2

**Owner:** Agent 1 (heuristic tuning) + Data Analyst (tracking)

#### False Negative Rate (File marked risky, but is actually fine)

**Why it matters:** Too conservative = users waste time with false alerts. Too aggressive (low FNR) = might miss real issues.

**Current:** 6% (conservative, acceptable for now)

**Target:** <4% by end of Q2 (more aggressive, but only if FPR is under control)

**Trade-off:** FPR vs. FNR are in tension. We optimize FPR (false positives are more costly), allow higher FNR.

**Owner:** Agent 1 + Data Analyst

#### Model Training Time (<4 hours)

**Why it matters:** If retraining takes >4 hours, we can't do it weekly. Slower feedback loop = slower improvement.

**Current:** 45 minutes (good)

**Target:** <4 hours even as dataset grows to 10K files

**How to manage:**
- Monitor training time as dataset grows
- If approaching 4 hours, optimize feature engineering or use faster algorithm

**Owner:** Agent 1 + DevOps

---

## Continuous Learning Loop

```
User uploads file
    ↓
Agent 1 analyzes, Agent 3 logs results
    ↓
Data Analyst reviews accuracy weekly
    ↓
Agent 1 identifies failures (false positives/negatives)
    ↓
Proposes new heuristic or rule
    ↓
Feature flag test on holdout data
    ↓
If improves calibration, merge; else discard
    ↓
Retrain model with new data
    ↓
[repeat each week]
```

**Weekly Cadence:**

| Day | Activity | Owner | Output |
|---|---|---|---|
| **Monday 9am** | Pull calibration metrics, accuracy breakdown | Data Analyst | Weekly metric report |
| **Tuesday 10am** | Analyze failures (false positives from last week) | Agent 1 | List of top failure patterns |
| **Wednesday** | Propose new heuristic for each pattern | Agent 1 | Feature flag PRs with reasoning |
| **Thursday** | Test new heuristics on holdout data (1K files) | Agent 1 + Data Analyst | A/B test results |
| **Friday** | Decide: merge (if >1% accuracy improvement) or discard | You + Data Analyst | Merged features, decisions logged |
| **Over weekend** | Retrain model with full week's data + new features | Agent 1 | Updated model in MLflow |

---

## AI/ML Specific Metrics

Since our product includes ML (confidence scoring, dataset type inference):

| AI Metric | Definition | Current | Target Q2 |
|---|---|---|---|
| **Model accuracy (confidence calibration)** | % of predictions match human judgment | 0.71 | 0.85 |
| **Recommendation CTR** | % of cleanup recommendations user follows | Not tracked | >30% (baseline) |
| **False positive rate (in ML)** | Model says "ready" but analyst says "not ready" | 18% | 8% |
| **False negative rate (in ML)** | Model says "needs review" but analyst says "ready" | 6% | 4% |
| **Feature importance** | Which heuristics matter most? | TBD | To be measured |
| **Model retraining frequency** | How often do we update the model? | Ad hoc | Weekly |
| **Training data size** | How many examples in training set? | 1,000 files | 5,000 files |
| **Model latency** | How fast can we make predictions? | <1s | <1s (maintain) |

---

## Metrics Dashboard (Appendix A)

### Daily Dashboard (You check Monday mornings)

```
┌────────────────────────────────────────────┐
│ Multiagent Data Analysis — Weekly Snapshot │
├────────────────────────────────────────────┤
│ North Star: Confidence Calibration: 0.71   │
│ Target: 0.85 by June 30                    │
├────────────────────────────────────────────┤
│ Input Metrics                              │
│ • Files analyzed: 1,200 (↑ 5% WoW)        │
│ • New heuristics tested: 0 (↓ risk)       │
│ • User corrections: 3 (↓ good)            │
│ • Training data: 1,000 files              │
├────────────────────────────────────────────┤
│ Output Metrics                             │
│ • API uptime: 97.2% (⚠️ below 99.5%)    │
│ • Response time p95: 8.0s (⚠️ above 3s)  │
│ • Error rate: 0.8% (on track)             │
│ • User retention: 80%                      │
├────────────────────────────────────────────┤
│ Guardrails                                 │
│ • False positive rate: 18% (⚠️ high)     │
│ • False negative rate: 6% (✓)             │
│ • Model training time: 45 min (✓)        │
│ • Support tickets/week: 2 (acceptable)    │
└────────────────────────────────────────────┘
```

**Action items for this week:**
- Uptime at risk: Agent 3 to investigate timeouts
- False positive rate high: Agent 1 to analyze 5 recent failures
- New heuristics: None tested last week, schedule testing for this sprint

### Weekly Metrics Review Agenda (Monday 9am, 30 min)

**Attendees:** You, Data Analyst (virtual)

**Agenda:**
1. (5 min) Quick review: Which metrics are on track? Which at risk?
2. (10 min) Deep dive: North Star (calibration). Any changes in accuracy?
3. (10 min) Blockers: Any metrics requiring action?
4. (5 min) Next actions: What does Agent 1/2/3 do this week based on metrics?

**Output:** Shared document with this week's decisions + next actions

---

## How to Use This Framework

### For Strategic Decisions

When deciding whether to prioritize Feature A or Feature B:

**Ask:** "Which feature moves our input metrics more?"

**Example (Q2 decision):**
- Feature A: Async file processing (improves response time, enables larger files)
- Feature B: Confidence score calibration improvements (improves North Star directly)

Decision: B, because it directly moves North Star (confidence) which is our gating metric for GA.

### For Sprint Planning

When planning a 2-week sprint:

1. **Pick KRs to move** (from OKRs)
2. **Identify input metrics** that ladder up to those KRs
3. **Design sprint work** to move those metrics
4. **Measure at end of sprint** to validate progress

Example sprint:
- Goal: Improve confidence calibration from 0.71 → 0.75
- Input metrics we'll move: # new heuristics tested (0 → 3), # files analyzed (1.2K → 1.5K)
- Deliverables: Analyze 5 recent failures, implement 3 new heuristic feature flags, test on data

### For Weekly Reviews

Every Monday morning:

1. Pull metrics from dashboard
2. Compare to targets
3. If at risk, activate relevant agent to investigate
4. Document action items

---

## Metrics Ops

### Data Sources

| Metric | Source | Refresh | Owner |
|---|---|---|---|
| Confidence calibration | MLflow + manual weekly audit | Weekly | Data Analyst |
| Files analyzed | API request logs | Daily | Data Analyst |
| API uptime | CloudFlare + PagerDuty | Real-time | Agent 3 |
| Response time | API middleware logs | Daily | Agent 2 |
| Error rate | Application logs | Daily | Agent 3 |
| User retention | Analytics database | Daily | Data Analyst |

### Tools

- **MLflow:** Model versioning, experiment tracking, confidence metrics
- **Analytics database:** User events, file uploads, API calls (internal Postgres)
- **CloudFlare:** Uptime monitoring, status page
- **PagerDuty:** Alert on downtime, error spikes
- **Jupyter/Python:** Weekly analysis scripts (Data Analyst runs)

---

## Q2 Metrics Timeline

| Week | Focus | Key Decisions |
|---|---|---|
| **Week 1-2** | Establish baselines, start collecting data | Baseline confidence: 0.71 (locked in) |
| **Week 3-4** | First heuristic tests, community launch | If FPR still 18%, pivot strategy? |
| **Week 5-6** | Mid-quarter review, calibration push | Course-correct if confidence <0.75 |
| **Week 7-8** | Scaling up (50+ users), monitoring | Ensure reliability holds at scale |
| **Week 9-10** | Final push to targets, GA prep | Confidence ≥0.85? Uptime ≥99.5%? |

---

**Next Update:** Monday, April 21, 2026 (mid-sprint)  
**Owner:** Data Analyst (pulls metrics), You (reviews and decides)

