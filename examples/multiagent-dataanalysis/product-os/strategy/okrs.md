# Q2 2026 OKRs: Multiagent Data Analysis Platform

**Quarter:** Q2 2026 (April 1 — June 30)  
**PM Orchestrator:** [Your name]  
**Status:** In Progress (end of week 2)  

---

## Strategic Context

**Current Phase:** Build (from Strategy/PRODUCT-CONTEXT.md)

**Where We Are:**
- Launched beta March 1, 2026 (4 weeks ago)
- 12 active beta users, 1,000+ files analyzed
- Confidence score accuracy: 0.71 (target: 0.85 by end of Q2)
- API uptime: 97.2% (below 99.5% target; Reliability agent debugging)

**What's at Stake:**
- **Success:** Ship a reliable, accurate product by May 1 (GA launch). Build momentum to 50+ users by Q3.
- **Failure:** Confidence scores stay below 0.80, support complaints increase, we miss GA deadline.

**Market Context:**
- No competitor offers file-level analysis API with confidence scoring (first-mover advantage)
- Users are asking for this (8/10 interview mentions "need quality gates before import")
- Differentiation: API-first, confidence scoring, integration into pipelines

---

## Objective 1: Dramatically Improve Analysis Accuracy

**Why this matters:** Confidence score reliability (0.71 → 0.85+) is our North Star. Users won't trust the system until scores are accurate. This is the gating metric for GA launch.

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| **KR1.1: Confidence score calibration** | 0.85+ | 0.71 | At Risk | Agent 1 (Analysis) + Data Analyst |
| **KR1.2: False positive rate** | <8% | 18% | At Risk | Agent 1 + QA |
| **KR1.3: Dataset type inference accuracy** | >92% | 84% | On Track | Agent 1 |

**How it connects to North Star:**
- North Star: Workbook analysis accuracy (confidence score reliability)
- Input metric: # files analyzed/week (more data → better calibration)
- Output metric: Accuracy of "ready for import" classification
- Guardrail: Response time must stay <3s (don't optimize accuracy at expense of speed)

**Detailed Plan:**

**KR1.1 — Confidence Score Calibration (0.71 → 0.85)**

What we're doing:
1. Collect 5,000+ real workbooks from beta users + manual annotations (ready vs. needs review)
2. Retrain confidence models using new data (weekly, in MLflow)
3. Implement per-metric confidence calibration (null % confidence independent from type consistency confidence)
4. A/B test new heuristics: try 3-5 new rules per sprint, measure calibration improvement

Timeline:
- Week 1-2 (Apr 1-14): Gather 1,500 annotated files, retrain baseline
- Week 3-4 (Apr 15-28): Test 3 new heuristics, measure impact
- Week 5-6 (May 1-12): Deploy best heuristic, retrain full model
- Week 7-8 (May 13-26): Monitor, iterate, aim for 0.82+
- Week 9-10 (Jun 2-16): Final push to 0.85+

Owner: Agent 1 (Analysis Pipeline) executes; Data Analyst measures; you review trade-offs weekly.

**KR1.2 — False Positive Rate (<8%)**

What we're doing:
1. Analyze every reanalysis request ("you marked this OK but it's not") — these are false positives
2. For each, identify which heuristic failed
3. Add hard rules or confidence penalties to prevent

Example:
- Pattern: Files with >20% missing data, but we marked "OK" — heuristic misses sparse datasets
- Fix: Add rule "if any column >15% null, require human review"

Timeline:
- Weekly: Review all false positives, pattern detection (you + Agent 3)
- Per sprint: Implement 1-2 fixes per sprint

Owner: Agent 3 (Reliability) + Agent 1 (implement fixes)

**KR1.3 — Dataset Type Inference Accuracy (>92%)**

What we're doing:
1. Collect hand-labels for "what type is this dataset?" from users
2. Train classifier on 5K+ examples
3. Test against holdout test set

Current approach: Rule-based (column name patterns + data types + row/col ratio). Good but not great.

Potential improvement: Add ML classifier (sklearn logistic regression) trained on labeled data.

Timeline:
- Week 1-2: Gather 500 labeled examples
- Week 3-4: Implement ML classifier
- Week 5+: Test and iterate

Owner: Agent 1 + Data Analyst

---

## Objective 2: Maximize Reliability & User Trust

**Why this matters:** 99.5% uptime + zero P0 bugs = users trust the system to run their pipelines. Right now we're at 97.2% (2-3 hours downtime/month). By GA launch, we need to be bulletproof.

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| **KR2.1: API uptime** | 99.5%+ | 97.2% | At Risk | Agent 3 (Reliability) |
| **KR2.2: P0 bug count** | Zero | 1 (parser crash on xlsm) | On Track | Agent 3 + QA |
| **KR2.3: Support quality** | <2 P1 bugs in GA | 3 P1 bugs | At Risk | Agent 3 + Comms Writer |

**How it connects to North Star:**
- North Star: Confidence score reliability (hard to trust if system crashes)
- Input metric: Error rate, latency p95
- Output metric: User retention, churn
- Guardrail: Performance must not degrade (analysis time must stay <3s)

**Detailed Plan:**

**KR2.1 — API Uptime 99.5%**

Current state:
- 2 outages in March (1.5 hours each)
- Root cause: Parser timeout on large files (Agent 1 takes >10s, FastAPI timeout kicks in)

Fixes:
1. Implement timeout handler: if parsing takes >8s, return partial result (metadata only) instead of failing
2. Add request queue: if >20 concurrent requests, queue the rest (SLA: <30s wait)
3. Monitoring: MLflow + PagerDuty alerts for error rate >0.5%

Timeline:
- Week 1-2: Implement timeout handler
- Week 3-4: Implement request queue + monitoring
- Ongoing: Weekly uptime review with Agent 3

Owner: Agent 2 (Deployment) + Agent 3

**KR2.2 — Zero P0 Bugs**

Current: 1 P0 (parser crashes on .xlsm files — Excel macro-enabled, not standard xlsx)

Plan:
1. Detect .xlsm format, convert to .xlsx before parsing (openpyxl can read, but we'll avoid macros)
2. Comprehensive edge-case testing: 100+ malformed Excel files
3. Code review before GA

Timeline:
- Week 1: Fix .xlsm handling
- Week 2-3: Comprehensive testing
- Week 4-5: Code review + fixes

Owner: Agent 1 + QA & Edge Case agent

**KR2.3 — <2 P1 Bugs by GA (May 1)**

Current: 3 P1 bugs:
1. Gradio UI doesn't display long column names (truncated)
2. CSV parsing fails on files with Windows line endings (\r\n)
3. Confidence score sometimes negative (calculation bug)

Plan:
- Week 1: Fix #3 (critical, calculation bug)
- Week 2: Fix #1 and #2
- Week 3-4: Regression testing, code review

Owner: Agent 2 + QA

---

## Objective 3: Drive User Adoption & Gather Feedback

**Why this matters:** We need 50+ beta users by Q3 to have enough feedback data to improve. Right now at 12. Also need to validate that users actually find value (not just curiosity).

| Key Result | Target | Current | Status | Owner |
|---|---|---|---|---|
| **KR3.1: Beta user growth** | 50+ active users | 12 | On Track | Research Lead + Comms Writer |
| **KR3.2: Files analyzed per week** | 10K files/week | 1.2K files/week | On Track | (Tracked by Data Analyst) |
| **KR3.3: User retention** | 70% weekly active | 80% (but small sample) | On Track | Data Analyst |

**How it connects to North Star:**
- North Star: Confidence score accuracy (more files = better training data = better calibration)
- Input metric: # new users, files analyzed
- Output metric: User retention, NPS
- Guardrail: Don't sacrifice quality for user count (50 users with confidence 0.7 < 20 users with 0.85)

**Detailed Plan:**

**KR3.1 — Grow to 50+ Active Users**

Current approach: Word-of-mouth (12 users from early access list)

Scaling approach:
1. **Product Hunt launch** (week 3-4 of Q2) — Target: 100+ signups, 30+ active
2. **Community outreach** — Data engineering Slack communities, Reddit r/dataengineering
3. **Content marketing** — Write "Guide to Workbook Quality Checks" (Research Lead ghostwrites)
4. **Direct outreach** — Email to finance/analytics folks we interviewed (8 users)

Timeline:
- Week 1: Prep Product Hunt launch, messaging
- Week 2-3: Launch Product Hunt + community outreach
- Week 4+: Monitor signups, convert to active users

Owner: Research Lead (research + messaging) + Comms Writer (content) + you (outreach)

**KR3.2 — 10K Files/Week by Mid-Q2**

Current: 1.2K files/week (12 users, ~100 files/user/week)

Growth drivers:
- If we get to 50 users and each analyzes 200 files/week, = 10K files/week
- Requires strong product-market fit (users must find value)

How we'll achieve:
1. Onboarding improvements (Gradio UI better UX — Agent 2)
2. Use case acceleration (finance closes, business end-of-month reporting)
3. API integration customers (we help them automate)

Timeline:
- Week 3-4: Monitor file upload velocity
- Week 5+: If below 8K/week, debug with users

Owner: Data Analyst (tracking) + Research Lead (user interviews)

**KR3.3 — 70% Weekly Active Users**

Current: 80% (small sample, 12 users)

Risk: If we add 40 more users, retention might drop (new users are less engaged).

Plan:
1. Segment by cohort (early adopters vs. new users)
2. For new users, measure engagement at day 3, day 7
3. If <50% day-7 retention, improve onboarding (Agent 2)

Timeline:
- Ongoing: Weekly tracking by Data Analyst
- If dips below 70%, debug immediately

Owner: Data Analyst (tracking) + Research Lead (qualitative feedback)

---

## OKR Status & Cadence

### Weekly Review (Every Monday, 15 min)

Data Analyst pulls:
- Confidence score accuracy (current week)
- API uptime (99.5% check)
- # files analyzed
- # P0/P1 bugs
- # new users

You review and decide: on track? at risk? needs intervention?

### Mid-Quarter Review (May 6 — Week 6 of 10)

Full retrospective on all KRs:
- What's tracking well? Why?
- What's at risk? What do we need to do?
- Do we need to pivot any goals or timelines?

### End-of-Quarter Retrospective (June 30)

Score each KR:
- KR1.1: 0.71 → 0.85? (0.0–1.0 scale)
- KR1.2: 18% → 8% false positive rate?
- And so on...

**Objective score = average of 3 KRs**  
**Quarter score = average of 3 Objectives**

Target: 0.7 overall (hitting 70% of ambitious goals = winning)

---

## Team Capacity & Assignments

### Agent 1 (Analysis Pipeline): ~40% capacity

- Primary: KR1.1 (confidence calibration), KR1.2 (false positives)
- Secondary: KR1.3 (dataset type inference)
- Not: User growth, reliability

### Agent 2 (Deployment): ~35% capacity

- Primary: KR2.1 (uptime), KR2.2 & KR2.3 (bugs)
- Secondary: Onboarding improvements (KR3.1)
- Not: Accuracy tuning

### Agent 3 (Reliability): ~25% capacity

- Primary: KR2.1 (monitoring, uptime), KR2.2 & KR2.3 (bug tracking)
- Secondary: Drift detection setup
- Not: Feature building

### You (PM) + PM Agents:

- **Data Analyst:** Weekly metrics tracking, KR status updates
- **Research Lead:** User research (KR3.1 growth), feedback synthesis
- **Strategy Advisor:** Weekly sprint prioritization, trade-off decisions
- **Comms Writer:** Product Hunt launch messaging (KR3.1)

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Confidence score stays below 0.80** | Medium | Miss North Star, can't ship GA | Weekly calibration reviews; if stuck, pivot to simpler heuristics (e.g., hard rules) |
| **User growth stalls at <30** | Low | Not enough data to improve accuracy | Boost community outreach, offer freemium tier sooner |
| **Uptime issues persist** | Low | Users lose trust, churn | Assign Agent 2 full-time to reliability (Q2 sprint 2) |
| **Parser still crashes on edge cases** | Low | P0 bugs block GA | Comprehensive edge-case testing, hire QA contractor if needed |

---

## Success Criteria for Q2

By June 30, 2026, we consider Q2 successful if:

- ✅ Confidence score calibration ≥0.85 (North Star threshold for GA)
- ✅ API uptime ≥99.5% (reliability baseline)
- ✅ Zero P0 bugs in production
- ✅ 50+ active beta users (feedback data for Q3)
- ✅ 10K+ files analyzed per week (scale validation)

If we hit 3/5, we proceed to GA. If we hit <3/5, we extend Build phase into early Q3.

---

## Appendix: OKR Scoring Guide

### Grading Each Key Result

| Score | Meaning | Example |
|---|---|---|
| **1.0** | Exceeded target | Target: 0.85 confidence, achieved 0.88 |
| **0.7–0.99** | Achieved | Target: 0.85 confidence, achieved 0.83 (83% of goal) |
| **0.5–0.69** | Partial | Target: 0.85, achieved 0.78 (92% of 85 = 78%) |
| **0.0–0.49** | Missed | Target: 0.85, achieved 0.71 (no improvement) |

**Our target: 0.7 average across all KRs (hitting 70% of ambitious goals).**

---

**Document Status:** In progress (week 2 of 10)  
**Next Review:** Monday, April 21 (mid-sprint check-in)  
**Next Major Milestone:** Product Hunt launch (week 3-4)

