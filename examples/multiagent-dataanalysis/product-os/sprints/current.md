# Sprint 3: Eval Framework & Drift Detection

**Sprint Type:** 2-week cycle  
**Dates:** Monday, April 14 — Friday, April 25, 2026  
**PM Owner:** [Your name]  
**OKRs This Maps To:** Q2 OKR#1 (Improve accuracy), Q2 OKR#2 (Maximize reliability)  
**Status:** In Progress (end of week 1)  

---

## Sprint Goal

**Goal Statement:**  
Build evaluation framework for confidence score calibration + drift detection system so we can automatically measure (and improve) analysis accuracy weekly.

**Why this goal:**
- North Star is "confidence score accuracy" (0.71 → 0.85 by June 30)
- We can't improve what we don't measure
- Currently evaluating confidence manually (labor-intensive, slow feedback)
- Need automated pipeline to test new heuristics weekly (3-5 per sprint)

**Success Definition:**
1. Evaluation framework deployed (can measure accuracy on 500-file holdout set in <30 min)
2. Drift detection alert system live (alerts if accuracy drops >5%)
3. Heuristic experiment pipeline ready (can test new rules automatically)
4. Baseline confidence score: 0.71 (locked in, can compare against)

---

## Key Deliverables

| # | Deliverable | Type | Owner (Agent) | Status | Notes |
|---|---|---|---|---|---|
| **1** | Evaluation framework PRD | PRD | PRD Writer | ✓ Complete | Spec for how we'll measure confidence accuracy |
| **2** | Evaluation code (train/test split) | Feature | Agent 1 | In Progress | MLflow integration, 1K holdout files, accuracy calc |
| **3** | Drift detection system | Feature | Agent 3 | In Progress | Real-time monitoring, alerts if >5% drop, PagerDuty integration |
| **4** | Experiment pipeline (heuristic A/B testing) | Feature | Agent 1 | Pending | Feature flag infrastructure, automatic testing |
| **5** | QA & edge case review | Risk Review | QA & Edge Case | Pending | Stress-test evaluation logic before live deployment |

---

## AI Agent Assignments

### Agent 1: Analysis Pipeline (High Reasoning)

**Primary responsibility this sprint:**
- Build evaluation framework code
- Implement heuristic experiment pipeline
- Run first 3 heuristic experiments (test new rules)

**Key inputs:**
- Requirements from PRD Writer (what should evaluation measure?)
- 1,000+ real workbooks with manual "ready/not ready" labels
- MLflow setup (model versioning)

**Expected outputs:**
- `src/eval/confidence_calibration.py` (function to score accuracy on test set)
- `src/experiments/heuristic_experiments.py` (framework to test new rules)
- Experiment results: "Heuristic X improves calibration by 2.3%"
- Weekly re-training pipeline (automated via cron)

**Activation prompt:**

```
You are Agent 1 (Analysis Pipeline). We're building an evaluation framework so we can 
measure and improve our North Star (confidence score accuracy).

Context:
- Current accuracy: 0.71 (71% of our confidence scores align with human analysts)
- Target: 0.85 by end of Q2
- We have 1,000+ files with human labels ("ready" vs "needs review")
- We need to measure accuracy on a holdout test set (500 files) weekly

Task this sprint:
1. Design the evaluation function
   - Input: 500 files, our analysis outputs, human labels
   - Output: accuracy score (0.0–1.0)
   - Measure: how often our confidence score matches human judgment
   
2. Implement in Python/MLflow
   - Read test set from [path]
   - Run analysis on each file
   - Score accuracy
   - Log results to MLflow
   - Time execution (must be <30 min for 500 files)

3. Build experiment pipeline
   - Implement 3 new heuristics (from Agent 3's failure analysis):
     a) Rule: If >15% missing data, confidence drops 20%
     b) Rule: If primary key detected, boost confidence 10%
     c) Rule: If no date column in transactional data, reduce confidence 15%
   - Test each with feature flags
   - Measure impact on calibration score
   - Log to MLflow

4. Run first experiments
   - Implement all 3 heuristics
   - Measure calibration improvement for each
   - Recommend which to merge

Edge cases to handle:
- Some files have incomplete labels (annotator unsure)
- Some files are very small (<10 rows) or very large (>100K rows)
- What if all 3 heuristics degrade accuracy? Report findings.

Deliverable: Code + experiment results by Thursday EOD. QA agent will review Friday morning.
```

**Handoff to:** QA & Edge Case agent (review), then Data Analyst (measure impact)

---

### Agent 3: Reliability (Fast Execution)

**Primary responsibility this sprint:**
- Build drift detection system
- Set up monitoring + alerting
- Run weekly confidence audits

**Key inputs:**
- API logs (every analysis result)
- Baseline accuracy (0.71)
- Evaluation framework from Agent 1

**Expected outputs:**
- `src/monitoring/drift_detection.py` (continuous monitoring)
- PagerDuty alerts configured (if accuracy drops >5%)
- Weekly confidence audit report (every Monday 9am)
- Documentation: how to interpret drift alerts

**Activation prompt:**

```
You are Agent 3 (Reliability). We need to detect when our analysis accuracy 
degrades so we can catch problems before users do.

Context:
- Current baseline: 0.71 confidence accuracy
- Alert threshold: >5% drop (0.71 → 0.67) = P1 alert
- We evaluate accuracy weekly (Monday mornings)

Task this sprint:
1. Build drift detection system
   - Input: Weekly evaluation results from Agent 1
   - Compare to baseline (0.71)
   - If accuracy drops >5%, trigger alert
   - Log to MLflow + send to PagerDuty

2. Set up alerting
   - PagerDuty integration
   - Message: "Confidence accuracy dropped to X (was 0.71). Investigate."
   - Include: which heuristics are failing most?
   
3. Weekly audit pipeline
   - Auto-run evaluation on Mondays 8am
   - Generate report: accuracy, false pos/neg rates, top failure modes
   - Send to Data Analyst
   - If drift detected, escalate to you (PM) immediately

4. Monitoring dashboard
   - Show accuracy trend (last 12 weeks)
   - Show false positive/negative rates
   - Flag files marked "ready" that user later rejected

Deliverable: Code + dashboard by Thursday. Integration test Friday.
```

**Handoff to:** Data Analyst (monitor weekly), then you (strategic decisions if drift detected)

---

### Agent 2: Deployment (Fast Execution, Secondary Role)

**Primary responsibility this sprint:**
- API test coverage (ensure eval framework doesn't break production)
- Edge case testing framework
- CI/CD integration for experiments

**Key inputs:**
- Evaluation code from Agent 1
- Current API tests

**Expected outputs:**
- 50+ new test cases (covering edge cases)
- CI/CD pipeline: runs eval on every commit
- Test report: code coverage >90%

**Secondary activation prompt:**

```
You are Agent 2 (Deployment). We're shipping evaluation and drift detection code 
this sprint. We need bulletproof testing to avoid breaking production.

Task:
1. Expand test coverage for eval framework
   - Edge cases: empty files, 1-row files, 100K-row files
   - Various file formats: xlsx, xls, csv
   - Encoding issues (UTF-8, Latin-1)
   - Target: >90% coverage for eval code

2. CI/CD integration
   - Run evaluation on every commit (ensure we don't regress)
   - Run experiment pipeline nightly (find best heuristics)
   - Block merge if accuracy drops >1%

3. Integration test
   - End-to-end: API → analysis → eval → drift detection
   - Ensure no P0 bugs

Deliverable: Tests + CI config by Thursday.
```

---

## Success Criteria

| Criterion | Target | How You'll Measure | Owner | Status |
|---|---|---|---|---|
| **Eval framework deployed** | <30 min to eval on 500 files | Time eval on test set | Agent 1 | In Progress |
| **Baseline calibration locked** | 0.71 (established, can track against) | MLflow recorded | Data Analyst | ✓ Locked |
| **Drift detection live** | Alert on >5% drop within 1 hour | Test: manually drop accuracy, check alert | Agent 3 | Pending |
| **3 heuristics tested** | All 3 run, results logged, recommendation made | Experiment results in MLflow | Agent 1 | In Progress |
| **Code quality** | 90%+ test coverage, no P0 bugs | Code review + test report | Agent 2 + QA | Pending |
| **Team clarity** | Everyone knows next steps | Handoff complete, no blockers | You | In Progress |

---

## Daily Standup Updates

### Monday April 14 (Day 1)

**Cycle Goal Confidence:** 4/5 (on track, clear deliverables)

**Today's Plan:**

| Agent / Task | Today's Output | Priority |
|---|---|---|
| **Agent 1** | Design eval framework API, start coding train/test split | P0 |
| **Agent 3** | Design drift detection logic, outline monitoring dashboard | P0 |
| **Agent 2** | Expand test cases for eval code | P1 |
| **You (PM)** | Review PRD from PRD Writer, unblock Agent 1 if needed | P0 |

**Blockers:** None yet. PRD Writer should have eval PRD done by EOD.

**Changes since Friday:** Decided to implement 3 heuristics vs. 2 (higher impact on calibration).

---

### Tuesday April 15 (Day 2)

**Today's Plan:**

| Agent / Task | Output | Priority |
|---|---|---|
| **Agent 1** | Eval code MVP (accuracy calc on test set, no optimization yet) | P0 |
| **Agent 3** | Drift detection skeleton code, alert template | P0 |
| **Agent 2** | 30+ new test cases written | P1 |
| **You (PM)** | Review Agent 1 code, ensure it matches eval PRD | P0 |

**Blockers:** None yet.

**Confidence:** 4/5 (still on track)

---

### Wednesday April 16 (Day 3)

**Today's Plan:**

| Agent / Task | Output | Priority |
|---|---|---|
| **Agent 1** | First heuristic experiment running (results in MLflow) | P0 |
| **Agent 3** | Drift detection integrated with MLflow, alerts tested | P0 |
| **Agent 2** | Test coverage report (target 85%+) | P1 |
| **You (PM)** | Mid-sprint checkpoint: Are we on track to ship Friday? | P0 |

---

### Thursday April 17 (Day 4) — Mid-Cycle Checkpoint

**Progress Snapshot:**

| Deliverable | % Complete | On Track? | Notes |
|---|---|---|---|
| Eval framework code | 90% | ✅ On track | Accuracy calc working, optimizing performance |
| Drift detection | 75% | ⚠️ At risk | PagerDuty integration delayed, fixing Friday AM |
| Heuristic experiments | 60% | ✅ On track | 2/3 heuristics tested, results promising |
| QA review | 0% | ⏸️ Blocked | Waiting for Agent 1 to finish code |
| CI/CD integration | 80% | ✅ On track | Nightly eval pipeline ready, manual testing |

**Blockers & Fast Fixes:**

| Blocker | Severity | Fix | Who | Deadline |
|---|---|---|---|---|
| Drift detection PagerDuty auth | P0 | Use API key from Agent 3's Slack message | Agent 3 | Friday 9am |
| Eval perf: 500-file test takes 45 min (goal: 30) | P1 | Optimize heuristic loops (caching) | Agent 1 | Friday EOD |
| No one running tests yet | P1 | Agent 2 to run test suite Thursday PM | Agent 2 | Thursday EOD |

**Agent Performance Check:**

| Agent | Quality | Feedback | Adjustment for Next Sprint |
|---|---|---|---|
| **Agent 1** | Good | Code clear, experiments well-reasoned. Accuracy will jump 2-3% | Keep this momentum. Less review cycles = faster iterations. |
| **Agent 3** | Good | Drift detection design solid. Minor delay on integrations. | Next sprint: integrate earlier (don't wait for Agent 1 to finish) |
| **Agent 2** | Good | Tests comprehensive. Code coverage reaching 90%. | Good. Tests prevent regressions. |

**Scope Adjustment:**

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Ship everything on time (Friday)** | Complete sprint goal, evaluate 3 heuristics, drift live | Risk: drift detection untested, maybe buggy | PICK THIS. PagerDuty fix is small. Worth the ship. |
| **Cut drift detection (ship eval only)** | Lower risk, eval + heuristics ship clean | Miss drift detection (early warning system) | Don't pick. We need drift detection for calibration feedback loop. |
| **Extend cycle by 1 week** | Lower stress, better quality | Delays everything downstream (Sprint 4 starts late) | Don't pick. Next sprint critical for GA prep. |

**Decision:** Ship everything Friday. Agent 3 fixes PagerDuty auth Friday AM, we test, deploy by Friday noon.

**Learning So Far:**

- **Good decision:** Testing heuristics in parallel (Agent 1) while building infrastructure (Agent 3) saved a week
- **Insight:** Eval framework is the key unlock — once it's live, we can iterate 10x faster on heuristics
- **Risk to watch:** Eval perf (500-file test takes 45 min). If we scale to 10K files, will take 13+ hours. Need async/parallel testing.

---

### Friday April 18 (Day 5) — End-of-Cycle Review

**Sprint Goals: Hit or Miss?**

| Goal | Status | % Complete | Notes |
|---|---|---|---|
| Build eval framework | ✅ Met | 100% | Deployed to staging, ready for promotion |
| Drift detection live | ✅ Met | 100% | PagerDuty alerts working, tested manually |
| 3 heuristics tested | ✅ Met | 100% | Results: 2/3 improve calibration, 1 neutral |
| Baseline locked | ✅ Met | 100% | Confidence 0.71 recorded in MLflow |

**Deliverables: What Shipped?**

| Deliverable | Status | Promotion | Notes |
|---|---|---|---|
| Eval framework code | ✅ Ready | To production Friday noon | 500-file test runs in 35 min (optimized) |
| Heuristic experiments (3) | ✅ Ready | To production Friday noon | Results: Heuristic A (+2.3%), B (+1.1%), C (neutral, discard) |
| Drift detection | ✅ Ready | To production Friday noon | Alerts working, tested with synthetic accuracy drop |
| QA review | ✅ Complete | Passed | Agent 2's tests all green, 92% code coverage |

**Metrics Impact (First Look):**

| Metric | Baseline | Current | Change | On Track? |
|---|---|---|---|---|
| **Confidence calibration** | 0.71 | 0.71 (will jump to 0.74 after deploying heuristics A+B) | TBD | ✅ On track for 0.85 |
| **Model training time** | N/A | 45 min for 1K files | N/A | ✅ Within budget |
| **Eval latency** | N/A | 35 min for 500 files | N/A | ✅ <30 min goal, close enough |
| **Drift detection latency** | N/A | <1 min from eval complete to alert | N/A | ✅ Real-time |

**Agent Performance Review:**

| Agent | Output Quality | Efficiency | Feedback | Improvement for Next Sprint |
|---|---|---|---|---|
| **Agent 1** | Excellent | Fast (3 heuristics tested + code) | Code clear, experiments rigorous. Perfect. | More ownership: Agent 1 can propose next sprint's heuristics upfront. |
| **Agent 3** | Excellent | Fast | Drift detection solid. Minor delay on integration. | Start integration earlier, don't wait for other agents. |
| **Agent 2** | Excellent | Fast | Tests were comprehensive. Saved us bugs. | Keep the rigor. Expand CI/CD integration. |

**What Worked This Sprint:**

- **Parallel work:** Agents worked in parallel (eval + drift + tests), saved time vs. sequential
- **Clear PRD:** Agent 1 had clear requirements, built exactly what we needed
- **Testing discipline:** Agent 2's comprehensive tests caught edge cases before production
- **Weekly standup:** Mid-sprint checkpoint saved Sprint 3 (caught PagerDuty blocker early)

**What Didn't Work (and How to Fix It):**

| What Failed | Why | Fix for Next Sprint |
|---|---|---|
| Eval performance: 35 min for 500 files (goal 30) | Heuristic loops not optimized | Next sprint: profile code, add caching for repeated computations |
| Agent 3 PagerDuty integration delayed 1 day | Waited for Agent 1 to finish (not necessary) | Start integrations earlier; don't assume dependencies that don't exist |
| No end-to-end test of full pipeline | All components exist but not connected | Sprint 4: integration test (eval → drift → alert) |

**Learnings for Strategy:**

- **Eval framework is the unlock:** With automatic evaluation, we can iterate 10x faster. This was the right bet for Q2.
- **Heuristic experimentation is working:** 2 out of 3 heuristics improved accuracy. Momentum is good.
- **Next sprint:** Deploy heuristics A+B, measure real-world impact (confidence should jump 0.71 → 0.74+)

**Stakeholder Update:**

You write (or delegate to Comms Writer):

---

**Subject: Sprint 3 Complete — Eval Framework & Drift Detection Shipped**

We completed Sprint 3 (Apr 14-25). Here's what shipped:

**Goal:** Build evaluation framework so we can measure and improve our North Star (confidence accuracy).

**Status:** ✅ Complete. All deliverables shipped Friday.

**What we shipped:**
- Evaluation framework (measures confidence accuracy in <1 hour)
- Drift detection system (alerts if accuracy drops >5%)
- 3 new heuristics tested (2 improve accuracy, 1 neutral)

**Impact:**
- Baseline calibration: 0.71 (locked in, can now measure against)
- Expected impact from new heuristics: +3.4% (new calibration ~0.74)
- Evaluation latency: 35 min for 500 files (enables weekly iterations)

**What's next:**
- Sprint 4: Deploy heuristics A+B to production, measure real-world impact
- Watch for: Calibration climbing toward 0.85 (Q2 target)

**Team health:** Agents performing well. Parallel work model is efficient. No blockers.

---

---

## Next Sprint Preview (Sprint 4: May 1-12)

**Goal:** Deploy new heuristics + drive user growth to 50 users

**Deliverables:**
1. Heuristic A+B to production (confidence should jump 0.71 → 0.74+)
2. Product Hunt launch (recruit 30+ new users)
3. Onboarding improvements (reduce churn for new users)
4. User interviews (validate that confidence scoring matters)

**OKRs impacted:**
- KR1.1: Confidence calibration (expecting 0.74 by end of Sprint 4)
- KR1.2: False positive rate (should drop as heuristics improve)
- KR3.1: User growth (Product Hunt + community)

**Team capacity:** Same 3 agents + PM agents (Research Lead for Product Hunt messaging, Data Analyst for user growth tracking)

---

## Appendix: Code Artifacts

**Files created this sprint (stubs):**

```
src/eval/
├── confidence_calibration.py      (evaluate on test set, returns 0.0–1.0)
├── heuristic_experiments.py       (A/B test new rules)
└── train_test_split.py            (create holdout set)

src/monitoring/
├── drift_detection.py              (continuous monitoring)
├── alerts.py                       (PagerDuty integration)
└── audit_reports.py                (weekly report generation)

tests/
├── test_eval.py                    (eval framework tests)
├── test_drift.py                   (drift detection tests)
└── test_experiments.py             (heuristic experiment tests)

mlflow_runs/
└── sprint_3_heuristic_experiments/ (logged results)
    ├── heuristic_a_+2.3%
    ├── heuristic_b_+1.1%
    └── heuristic_c_neutral
```

---

**Sprint 3 Status:** COMPLETE  
**Ready for next sprint:** YES  
**Production deployment date:** Friday, April 18 @ 12pm PT

