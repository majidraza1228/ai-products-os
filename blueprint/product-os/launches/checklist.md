# Launch Checklist

Use this before every feature or product launch. Complete in order.

---

## Launch Header

**Feature Name:** [FILL IN]

**PRD Link:** [FILL IN]

**Planned Launch Date:** [FILL IN]

**Launch Lead (PM):** [FILL IN]

**Engineering Lead:** [FILL IN]

**QA Lead:** [FILL IN]

**Comms Lead:** [FILL IN]

---

## Pre-Launch (1-2 weeks before)

### Product Readiness

- [ ] PRD complete and approved by all stakeholders
- [ ] All acceptance criteria met and tested
- [ ] Edge cases reviewed and handled (see PRD edge case section)
- [ ] Rollback plan documented and tested
- [ ] Performance testing completed (load test if applicable)
- [ ] Security audit completed (if handling PII or payments)
- [ ] Database migrations tested on staging
- [ ] Feature flags set up to enable/disable remotely
- [ ] Monitoring & alerting set up for new code paths

### Metrics & Data

- [ ] Metrics instrumentation code deployed to staging
- [ ] Baseline metrics captured (what's the "before" state?)
- [ ] Alert thresholds configured (what metric movement is "bad"?)
- [ ] Dashboard view created or updated (see `../metrics/dashboard.md`)
- [ ] Data Analyst has checklist of what to monitor post-launch

### Comms & Support

- [ ] Release notes written (Comms Writer)
- [ ] Release notes reviewed by PM & Engineering
- [ ] Customer-facing announcement written (if needed)
- [ ] Blog post or in-app message drafted (if major feature)
- [ ] Support team briefed on new feature (demo call scheduled)
- [ ] FAQ prepared for support team
- [ ] Support tickets templated for common issues
- [ ] Customer segments identified for beta/rollout (if phased)

### Stakeholder Alignment

- [ ] PM has presented feature to leadership
- [ ] Customer advisory board or power users notified (if applicable)
- [ ] Sales team briefed (if B2B)
- [ ] Customer success team briefed (if enterprise)
- [ ] Go/No-Go decision criteria documented

---

## Launch Day Checklist

### Pre-Deploy (2-4 hours before)

- [ ] All team members online and available
- [ ] Slack/communication channel open for real-time updates
- [ ] Rollback procedure reviewed with Engineering
- [ ] Comms content approved and ready to post
- [ ] Customer support team standing by
- [ ] Monitoring dashboard open (Data Analyst watching)
- [ ] Post-launch check-in time scheduled (see Post-Launch below)

### Deploy & Monitoring (During deploy, +2 hours after)

- [ ] Code deployed to production
  - [ ] Deployment logged with date, time, version
  - [ ] Canary deployment or phased rollout (if applicable)
  - [ ] All services healthy post-deploy
- [ ] Error rate normal (no spike in errors)
- [ ] Performance metrics normal (no latency spike)
- [ ] No critical bugs reported
- [ ] Feature working as expected in production
- [ ] All instrumentation firing correctly (data flowing)

### Communications (After successful deploy)

- [ ] Release notes posted to changelog/blog (if applicable)
- [ ] In-app announcement triggered (if applicable)
- [ ] Customer announcement sent (email, Slack, etc.)
- [ ] Social media post (if applicable)
- [ ] Internal team celebration slack post (wins count!)

### Escalation Path (If problems)

- [ ] Critical bug discovered → immediate rollback decision
- [ ] Performance degradation → scale infra or rollback
- [ ] Data corruption risk → rollback, investigate
- [ ] Who decides rollback? [FILL IN — PM or Engineering Lead]

---

## Post-Launch (First 48 hours)

### Monitoring & Metrics

- [ ] Monitor for first 24 hours continuously
- [ ] Check guardrail metrics (don't break these, see PRD):
  - [ ] [FILL IN — e.g., error rate <0.1%]
  - [ ] [FILL IN — e.g., page load time <2s]
  - [ ] [FILL IN — e.g., support tickets <X]
- [ ] Primary success metric trending (check 12h, 24h, 48h)
- [ ] Cohort analysis: which users adopted first? (Data Analyst)
- [ ] Identify any unexpected behavior or usage patterns

### Support & Feedback

- [ ] Monitor support tickets for new issues
- [ ] Reach out to early adopters for feedback
- [ ] Check social media / forums for user reactions
- [ ] Document any workarounds users are finding
- [ ] If critical issue found: decide patch or accept known issue

### Data Quality Check

- [ ] Verify all metrics are flowing (Data Analyst)
- [ ] Check for data gaps or anomalies
- [ ] Confirm cohorts are tracking correctly
- [ ] Any data issues discovered? Escalate immediately

### Team Debrief (End of Day 1)

- [ ] What went smoothly?
- [ ] What caused friction?
- [ ] Any surprises in how users adopted it?
- [ ] Any metrics behaving unexpectedly?
- [ ] Do we need a patch or hotfix?

---

## Post-Launch (Week 1)

- [ ] Success metrics trending as expected?
- [ ] No regressions in other features?
- [ ] Customer feedback positive overall?
- [ ] Support team handling questions smoothly?
- [ ] Any follow-up fixes shipped?

---

## Go/No-Go Criteria

**Go-live only if ALL are met:**

- [ ] Zero critical bugs in QA
- [ ] All acceptance criteria met
- [ ] Rollback plan documented and tested
- [ ] Metrics instrumented and baseline captured
- [ ] Support team trained & FAQ prepared
- [ ] No blockers from dependencies

**No-go if ANY of these apply:**

- [ ] Critical dependency incomplete (e.g., API not ready)
- [ ] Data migration incomplete or untested
- [ ] Security audit incomplete (if needed)
- [ ] Support team indicates they're not ready
- [ ] PM decides timing is wrong (market, competitive, internal)

---

## Rollback Plan

**When to rollback:**
- [FILL IN — e.g., error rate >1%, data corruption, major regression]
- [FILL IN]

**How to rollback (procedure):**
[FILL IN — step-by-step: revert code commit, run migrations backward, clear cache, notify users]

**Rollback time estimate:** [FILL IN — how long to revert? 5 min? 30 min? 2 hours?]

**Data impact of rollback:** [FILL IN — will we lose user data? Require data cleanup?]

**Comms after rollback:** [FILL IN — do we announce to users? How?]

---

## Post-Launch Success Review (1 week after)

**Did the feature ship?** [FILL IN — Yes/No]

**Success metrics:**
| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| [FILL IN] | [FILL IN] | [FILL IN] | [On track / At risk / Off track] |
| [FILL IN] | [FILL IN] | [FILL IN] | [On track / At risk / Off track] |

**Guardrail metrics held?** [FILL IN — Yes/No. Any regressions?]

**User feedback:** [FILL IN — mostly positive? Any common complaints?]

**What we'd do differently next time:**
- [FILL IN]
- [FILL IN]

**For next sprint:** [FILL IN — follow-up improvements, customer requests, tech debt]

---

**Launch Owner:** [FILL IN]
**Launch Date:** [FILL IN]
**Status:** [FILL IN — Planned / In Progress / Shipped / Rolled Back]
