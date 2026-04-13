# Launch Checklist — AI Product OS Edition

> **Purpose:** A comprehensive pre-launch → launch day → post-launch playbook for solo PMs and founders. This checklist is designed to be forked, customized, and executed with AI agent assistance. Each task includes a responsible agent from your AI Team Roster.

---

## How to Use This Checklist

1. **Customize for your launch** — Copy this template and fill in your launch details (date, feature, team)
2. **Assign AI agents** — Each section notes which agent from `07_ai_team/ai-team-roster.md` owns the task
3. **Schedule timeline** — Start 2 weeks before launch. Mark completion dates as you go
4. **Review with humans** — Every AI-generated output (announcements, comms, specs) gets human review before ship
5. **Track decisions** — Use the go/no-go template to document the final call
6. **Debrief after** — Complete the post-launch review within 48 hours

---

## LAUNCH BRIEF (Start Here)

Use this 1-pager to align everyone on what's shipping, why, and how you'll know if it works.

| Field | Your Input |
|---|---|
| **Feature Name** | |
| **Launch Date** | |
| **Target User Segment** | |
| **Problem Being Solved** | (1 sentence) |
| **Key Success Metric** | (1 primary metric you'll measure) |
| **Rollback Plan** | (How you'll revert if things go wrong) |
| **Owner** | (You, the PM) |
| **Status** | Not Started / In Progress / Ready for Launch Day |

**AI Agent:** PRD Writer assists with filling this out if you need clarity before launch.

---

---

# PRE-LAUNCH: 2 Weeks Out

## Product & Engineering

### Week 2 (Pre-Launch Minus 14 Days)

- [ ] **Final feature spec review** — Ensure PRD is complete, signed off by engineering lead
  - *Agent: PRD Writer* — Review PRD for any ambiguities that could delay launch
  - [ ] No open questions blocking engineering
  - [ ] All acceptance criteria clearly testable
  - [ ] Dependencies (3rd party APIs, databases, services) confirmed available

- [ ] **Engineering estimates finalized** — Confirm delivery date aligns with launch date
  - *Agent: PRD Writer* — If timeline is slipping, escalate immediately
  - [ ] Build timeline = launch date
  - [ ] QA/testing timeline included
  - [ ] Contingency time identified (or rationale for why there is none)

- [ ] **QA edge case review** — Run through potential failure scenarios
  - *Agent: QA & Edge Case Thinker* — Generate comprehensive edge case list
  - [ ] Edge case document reviewed with QA lead
  - [ ] Test scenarios prioritized by risk
  - [ ] Performance testing plan (if applicable) is scheduled

- [ ] **Rollback procedure documented** — Write the plan you'll execute if launch fails
  - *Agent: PRD Writer* — Help draft the rollback steps in plain language
  - [ ] Rollback steps tested or validated (if possible before launch)
  - [ ] Responsible person identified for executing rollback
  - [ ] Communication template for "we're rolling back" is prepared

- [ ] **Database migrations / data model changes finalized** (if applicable)
  - *Agent: PRD Writer* — Confirm data implications are understood
  - [ ] Migration plan reviewed
  - [ ] Backup strategy confirmed
  - [ ] Data validation rules documented

- [ ] **Monitoring & alerting set up** — Define what you'll watch for on launch day
  - *Agent: Data Analyst* — Help design monitoring dashboard
  - [ ] Error rate alerts configured
  - [ ] Key metric dashboards live and tested
  - [ ] On-call person identified for launch day


### Week 1 (Pre-Launch Minus 7 Days)

- [ ] **Engineering build-out on track** — No surprises, all milestones hit
  - *Agent: PRD Writer* — Daily standup notes, flag blockers
  - [ ] Features implemented
  - [ ] Code reviewed and merged
  - [ ] No critical bugs open

- [ ] **User-facing copy finalized** — All strings, labels, help text approved
  - *Agent: Comms & Stakeholder Writer* — Draft copy if not already done
  - [ ] Marketing copy (if applicable) reviewed by brand/leadership
  - [ ] Error messages are helpful, not scary
  - [ ] Help text added for any confusing UX

- [ ] **Design handoff complete** — Engineers have final design files, no surprises
  - *Agent: PRD Writer* — Confirm design → build alignment
  - [ ] Final design files in Figma/design tool
  - [ ] Responsive behavior for mobile (if applicable) confirmed
  - [ ] Accessibility reviewed (color contrast, keyboard nav, screen readers)

- [ ] **Internal testing (alpha) complete** — You, PM, have used the feature end-to-end
  - *Agent: None (you do this)* — Actually use the product
  - [ ] You've completed the main user flows
  - [ ] Edge cases behave as expected
  - [ ] Performance feels acceptable

---

## Data & Analytics

### Week 2

- [ ] **Baseline metrics captured** — Know the numbers before you launch
  - *Agent: Data Analyst* — Pull current state of all metrics you care about
  - [ ] Baseline dashboard created with pre-launch snapshots
  - [ ] Baseline saved (screenshot or export) for comparison post-launch
  - [ ] Expected metric movement documented (e.g., "we expect signup rate to increase 5-10%")

- [ ] **Success metrics defined & tracked** — You know exactly what "good" looks like
  - *Agent: Data Analyst* — Map launch success metrics to your metrics framework
  - [ ] Primary metric identified (and why it matters)
  - [ ] Secondary metrics identified (guardrail metrics to ensure we don't break existing behavior)
  - [ ] Data pipelines tested (do the metrics update correctly?)
  - [ ] Anomaly detection set up (alerts if something moves unexpectedly)

- [ ] **Experiment plan (if A/B testing)** — How you'll isolate launch impact
  - *Agent: Data Analyst* — Design the experiment structure
  - [ ] Variant assignments randomized and unbiased
  - [ ] Sample size calculation done (do you have enough users to detect the effect?)
  - [ ] Test duration planned (when will you have enough data to decide?)
  - [ ] Success/failure criteria documented

### Week 1

- [ ] **Dashboards live and tested** — You can monitor in real-time on launch day
  - *Agent: Data Analyst* — Verify all dashboards pull correct data
  - [ ] Real-time metrics dashboard accessible
  - [ ] Historical comparison (pre-launch vs. post-launch) set up
  - [ ] Alerts configured for anomalies
  - [ ] You've tested the dashboard (can you read it easily?)

- [ ] **Rollback metrics impact identified** — If you rollback, which metrics confirm success?
  - *Agent: Data Analyst* — Document which metrics should return to baseline after rollback
  - [ ] Rollback success criteria documented
  - [ ] Data latency understood (how long until you see the impact of a rollback?)

---

## Comms & Marketing

### Week 2

- [ ] **Launch narrative defined** — What's the story you're telling customers?
  - *Agent: Comms & Stakeholder Writer* — Draft the "why this matters" narrative
  - [ ] Problem being solved articulated clearly
  - [ ] Value prop in 1 sentence (and 1 paragraph)
  - [ ] Positioning relative to competitors (if applicable) decided
  - [ ] Key messages documented (3-5 things you want people to remember)

- [ ] **Launch announcement drafted** — Full text ready for review
  - *Agent: Comms & Stakeholder Writer* — Use the prompt below to generate first draft
  - [ ] Announcement reviewed and approved by leadership/founder
  - [ ] Links to documentation/help resources embedded
  - [ ] Tone matches brand voice
  - [ ] Announcement tested for typos, broken links

- [ ] **Changelog entry drafted** — Concise summary of what shipped
  - *Agent: Comms & Stakeholder Writer* — Summarize for developers/power users
  - [ ] Written in past tense (as if already shipped)
  - [ ] Technical details for developers included
  - [ ] Links to documentation included

- [ ] **Customer support briefing prepared** — CSM/support team knows what to expect
  - *Agent: Comms & Stakeholder Writer* — Draft FAQ for support team
  - [ ] Common user questions anticipated
  - [ ] Edge case behaviors explained
  - [ ] Known issues documented (if any)
  - [ ] Escalation procedures defined

- [ ] **Internal comms plan** — How you'll keep your team informed
  - *Agent: Comms & Stakeholder Writer* — Draft timeline for internal updates
  - [ ] Slack/email updates scheduled (launch-2h, launch, launch+1h, launch+4h, launch+24h)
  - [ ] Status update template created
  - [ ] Ownership assigned (who sends which updates?)

### Week 1

- [ ] **Marketing assets (if applicable) finalized** — Social, email, press
  - *Agent: Comms & Stakeholder Writer* — Draft social copy, email preview
  - [ ] Social media posts scheduled
  - [ ] Email campaign set up (but not sent yet)
  - [ ] Press release (if applicable) finalized
  - [ ] Product Hunt / HN posts (if applicable) planned

- [ ] **Documentation / Help articles live** — Users can self-serve questions
  - *Agent: Comms & Stakeholder Writer* — Draft docs if not auto-generated
  - [ ] Feature documentation published (where users naturally look)
  - [ ] In-app help text / tooltips live
  - [ ] FAQ or Help article published
  - [ ] Videos (if applicable) uploaded and linked

- [ ] **Announcement scheduled** — Set delivery times (don't send during off-hours)
  - *Agent: Comms & Stakeholder Writer* — Plan delivery schedule
  - [ ] Announcement goes out [date/time]
  - [ ] Email goes out [date/time]
  - [ ] Social posts scheduled
  - [ ] Internal update goes out [date/time]

---

## Support & Ops

### Week 2

- [ ] **Customer support prepared** — Team knows how to help users
  - *Agent: Comms & Stakeholder Writer* — Prepare support runbook
  - [ ] Support team briefed on feature (demo'd if complex)
  - [ ] FAQ/runbook for support created
  - [ ] Escalation path defined (who owns decision if something breaks?)
  - [ ] Monitoring alerts go to support (so they know if something's wrong)

- [ ] **Infrastructure capacity confirmed** — Can your systems handle launch day traffic?
  - *Agent: PRD Writer* — Escalate if infrastructure constraints exist
  - [ ] Database capacity reviewed (and benchmarked if new code impacts queries)
  - [ ] API rate limits checked
  - [ ] CDN / caching strategy confirmed (if applicable)
  - [ ] Third-party API limits confirmed (if you depend on external services)

### Week 1

- [ ] **Incident response plan ready** — What do you do if something breaks?
  - *Agent: None (you plan this)* — Think through failure scenarios
  - [ ] Incident commander assigned (likely you)
  - [ ] Communication templates for "we're experiencing issues" prepared
  - [ ] Rollback procedure tested (or at least reviewed)
  - [ ] On-call rotation set up if you're shipping outside business hours

---

---

# LAUNCH DAY

## Morning of Launch (T-2 hours)

### Final Checks

- [ ] **All team members in Slack / aware of launch time**
  - [ ] Eng, Product, Design, Data, Support all online and ready
  - [ ] Timezone coordination confirmed (if distributed team)
  - [ ] On-call escalation path shared

- [ ] **Databases / migrations finalized** (if any overnight changes)
  - [ ] Migration logs checked (0 errors)
  - [ ] Data integrity spot-checks run
  - [ ] Rollback data backup confirmed

- [ ] **Go/No-Go Decision Meeting** (T-1 hour)
  - [ ] See **GO/NO-GO DECISION FRAMEWORK** section below
  - [ ] Stakeholders review launch readiness
  - [ ] Final decision: **GO** or **NO-GO**
  - [ ] If NO-GO: rollback, identify blockers, reschedule

- [ ] **Monitoring dashboards open and accessible**
  - [ ] Real-time metrics dashboard open in browser
  - [ ] Alerts tested (can you trigger a test alert?)
  - [ ] Slack/PagerDuty notifications working
  - [ ] Backup communication channel (phone? Signal?) identified

- [ ] **Communications templates ready**
  - [ ] Launch announcement copy-pasted into draft email/Slack
  - [ ] Support FAQs open in shared doc
  - [ ] Rollback message drafted (but you won't need it!)

---

## T-0: Launch Moment

- [ ] **SHIP IT** — Deploy to production
  - [ ] Deployment completed successfully (check logs for errors)
  - [ ] Feature flag enabled (if using flags) — or code is live
  - [ ] Initial monitoring shows no errors in first 30 seconds

- [ ] **Send launch announcement** (internal first, then external)
  - [ ] Internal Slack announcement sent
  - [ ] Timestamp noted for future reference
  - [ ] External announcement sent (email, social, etc.)

- [ ] **Support channel aware** — Notify support team it's live
  - [ ] Support team pinged in Slack (feature is live, watch for issues)
  - [ ] Link to support runbook shared

---

## Post-Launch Window (First 4 Hours)

### Minute 0-30: Panic Watch

- [ ] **Critical error monitoring** — Are systems stable?
  - [ ] Error rates normal (compare to baseline)
  - [ ] Database queries performing (not spiking latency)
  - [ ] External API calls succeeding (if applicable)
  - [ ] No cascading failures observed

### Hour 1: Initial Impact Assessment

- [ ] **Metrics tracking correctly?**
  - *Agent: Data Analyst* — Verify data pipeline is capturing events
  - [ ] New feature events being logged
  - [ ] User counts, conversion funnels populating
  - [ ] No null values or corrupted data visible

- [ ] **User feedback triage** — Monitor support, social, app reviews
  - *Agent: Comms & Stakeholder Writer* — Scan for immediate issues
  - [ ] Check support email/Slack for complaints
  - [ ] Monitor Twitter/social for mentions (if public launch)
  - [ ] Review app store reviews (if applicable)
  - [ ] Document any critical issues

### Hour 4: Decide to Hold or Escalate

- [ ] **No critical issues found?** → **Hold steady**, monitor through day
  - [ ] Continue monitoring every 1-2 hours
  - [ ] Gather user feedback

- [ ] **Critical issue discovered?** → **Execute rollback**
  - [ ] Call incident commander (you)
  - [ ] Execute rollback procedure (documented in PRD)
  - [ ] Send "we're investigating" message to customers
  - [ ] Root cause analysis begins (use post-launch review template)

---

## Throughout Launch Day (First 24 Hours)

- [ ] **Hourly status checks** (first 8 hours, then every 4 hours)
  - Agent: Data Analyst — Pull latest metric snapshots, compare to baseline
  - [ ] Primary success metric: on track / ahead / behind?
  - [ ] Error rates: normal range?
  - [ ] User feedback tone: positive / neutral / negative?

- [ ] **Comms updates to team** (scheduled at key milestones)
  - *Agent: Comms & Stakeholder Writer* — Use template to draft update
  - [ ] Launch accomplished ✓
  - [ ] Metrics snapshot (compared to baseline)
  - [ ] User feedback summary (first impressions)
  - [ ] What's next (monitoring windows, decisions to make)

---

---

# POST-LAUNCH: Week 1 & Beyond

## Day 1-2 Post-Launch

- [ ] **Post-Launch Review Meeting scheduled** (within 48 hours)
  - [ ] Use **POST-LAUNCH REVIEW TEMPLATE** below
  - [ ] Attendees: PM, lead engineer, data analyst, comms (all AI agents welcome)
  - [ ] Duration: 60 min
  - [ ] Output: documented learnings + next steps

- [ ] **Critical issues addressed** (if any)
  - [ ] Root cause identified
  - [ ] Fix deployed (or rollback executed)
  - [ ] Customer comms sent explaining issue + fix

- [ ] **Rollback decision made** (if applicable)
  - [ ] If metrics are bad, rollback now (don't wait)
  - [ ] Communicate rollback reason to customers (be honest)
  - [ ] Schedule "retrospective" to understand why it failed

---

## Days 3-7 Post-Launch

- [ ] **Metric deep-dive** (after 3-5 days of data)
  - *Agent: Data Analyst* — Generate detailed metric analysis
  - [ ] Statistical significance check (did the metric really move, or noise?)
  - [ ] Segment analysis (which user cohorts behaved differently?)
  - [ ] Comparison to baseline + historical trends (is this good?)
  - [ ] Recommend next action (ship as-is, iterate, pause?)

- [ ] **User feedback synthesis** (after 3+ days of feedback)
  - *Agent: Research Lead* — Summarize user sentiment + feedback themes
  - [ ] Theme analysis: what are users saying most?
  - [ ] Sentiment: positive, neutral, negative breakdowns
  - [ ] Actionable insights: what should we fix next?

- [ ] **Bug triage and fixes** (if issues emerged)
  - [ ] Critical bugs fixed immediately
  - [ ] Non-critical bugs prioritized
  - [ ] Fixes deployed and monitored

- [ ] **Team retrospective** (optional but recommended)
  - *Agent: None (leadership activity)* — What went well, what didn't?
  - [ ] What surprised you?
  - [ ] What would you do differently?
  - [ ] Update your launch playbook for next time

- [ ] **Success / Failure Decision**
  - [ ] **SUCCESS** — Feature is stable, metrics are moving right direction, users are happy
    - [ ] Plan next iteration / features
  - [ ] **CONDITIONAL SUCCESS** — Feature works but needs tweaks
    - [ ] Schedule follow-up fixes
    - [ ] Decide if fixes block next features or can happen in parallel
  - [ ] **FAILURE** — Rollback needed or feature didn't solve the problem
    - [ ] Complete post-mortem (see template below)
    - [ ] Learn and decide: iterate or shelve?

---

## Week 2+ Post-Launch

- [ ] **Long-term metric monitoring** — Is the impact sustained?
  - *Agent: Data Analyst* — Weekly check-in on key metrics
  - [ ] Success metric still trending right direction (or stabilized)?
  - [ ] Guardrail metrics still healthy?
  - [ ] Any regressions in other features noticed?

- [ ] **Iterate based on feedback** (if needed)
  - *Agent: PRD Writer + QA & Edge Case Thinker* — Scope follow-up work
  - [ ] Feedback-driven improvements logged in backlog
  - [ ] Prioritize by impact + effort

- [ ] **Share learnings** (internal + external)
  - *Agent: Comms & Stakeholder Writer* — Draft learnings post
  - [ ] Write "learnings" post for blog (if applicable)
  - [ ] Share results with team and stakeholders
  - [ ] Update launch playbook with new patterns

---

---

# DECISION FRAMEWORKS

## GO/NO-GO Decision Criteria

**Use this 30 minutes before launch to make the final call.**

### GO Criteria (All must be true to launch)

**Engineering Readiness:**
- [ ] Code deployed to production successfully
- [ ] No critical bugs blocking core user flow
- [ ] Rollback procedure tested and ready
- [ ] Monitoring + alerting live and validated

**Data & Analytics:**
- [ ] Success metrics tracking data correctly
- [ ] Baseline metrics captured
- [ ] Team can interpret real-time data during launch

**Comms & Support:**
- [ ] Support team briefed and has runbook
- [ ] Documentation published and working links confirmed
- [ ] Announcement ready to send
- [ ] Internal team aware of launch window

**Business/Strategy:**
- [ ] Stakeholder alignment confirmed (no last-minute objections)
- [ ] Launch window still makes sense (customer demand, market timing)
- [ ] Rollback plan is acceptable (stakeholders understand downside)

**Team:**
- [ ] All team members available and ready (no key person missing)
- [ ] On-call rotation set
- [ ] Communication channels set up

### NO-GO Criteria (Any one triggers a delay)

**Hard Stops:**
- [ ] Critical bug in core user flow not yet fixed
- [ ] Data pipeline broken (can't measure success)
- [ ] Support team not ready / unavailable
- [ ] Key stakeholder has unresolved blocker
- [ ] Infrastructure capacity concerns unresolved

**Soft Stops (escalate before deciding):**
- [ ] Non-critical bug that might annoy users (escalate for judgment call)
- [ ] Monitoring not fully live (can still launch with manual monitoring)
- [ ] Marketing assets not 100% done (can launch without buzz)

### Decision Template

**Decision Date/Time:** ___________

**Decided by:** _____________ (PM)

**Consensus from:** [ ] Engineering [ ] Data [ ] Comms [ ] Support [ ] Leadership

**Final Decision:** [ ] GO [ ] NO-GO [ ] CONDITIONAL GO (with conditions below)

**If NO-GO, reschedule for:** _____________ and blockers are: _________________

**If CONDITIONAL GO, conditions are:** _________________________________ and assigned to: ________________

**Sign-off:** _________________________ (PM + lead stakeholder)

---

## Post-Launch Review Template

**Complete within 48 hours of launch. Share with team.**

### 1. Launch Summary

- **Feature:** [Name]
- **Launch Date:** [Date]
- **Launched to:** [% of users, e.g., 100% or staged rollout % ]
- **Overall Status:** [ ] Success [ ] Conditional Success [ ] Failure / Rollback

### 2. Metric Results

| Metric | Baseline | Post-Launch | Target | Status |
|---|---|---|---|---|
| [Primary metric] | | | | ✓ / ✗ |
| [Secondary metric] | | | | ✓ / ✗ |
| [Guardrail metric] | | | | ✓ / ✗ |
| Error rate | | | < 0.1% | ✓ / ✗ |

**Data Analyst note:** What does this data tell us?

### 3. User Feedback Highlights

**Positive feedback themes:**
- [ ] [Theme 1] — [# of mentions]
- [ ] [Theme 2] — [# of mentions]

**Negative feedback themes:**
- [ ] [Theme 1] — [# of mentions]
- [ ] [Theme 2] — [# of mentions]

**Surprising feedback:**
- [ ] [What users said that you didn't expect]

**Research Lead note:** Sentiment score [Positive / Neutral / Negative]. Key insight: ________________

### 4. Incident Summary (if applicable)

**Did anything go wrong?**
- [ ] No incidents
- [ ] Minor issue (fixed during launch day): ____________
- [ ] Major issue (rollback executed): ____________

**If incident, root cause:** ________________

**How it was resolved:** ________________

**Prevention for next time:** ________________

### 5. What Went Well

*Be specific. These are your patterns to keep.*

1. ________________
2. ________________
3. ________________

### 6. What Could Be Better

*Actionable improvements for next launch.*

1. ________________ (owned by: ______)
2. ________________ (owned by: ______)
3. ________________ (owned by: ______)

### 7. Decisions

**Ship as-is:** [ ] Yes [ ] No [ ] Pause & iterate

**If iterate, what's the scope?** ________________ (estimate: _____ days)

**Next steps:** [ ] Ship to 100% of users [ ] A/B test further [ ] Iterate then relaunch [ ] Shelve for now [ ] Investigate further

### 8. Post-Launch To-Do List

- [ ] [Follow-up task 1] — Owner: ______ — Due: ______
- [ ] [Follow-up task 2] — Owner: ______ — Due: ______
- [ ] [Follow-up task 3] — Owner: ______ — Due: ______

### 9. Lessons Learned (for next launch)

**Process improvements:**
- [ ] [What we'll do differently next time]

**Checklist updates:**
- [ ] Add item: ________________
- [ ] Remove item: ________________
- [ ] Clarify item: ________________

**Team learning:**
- [ ] [What we learned about our product, users, or process]

---

---

# AI PROMPTS

## Comms Writer: Draft Launch Announcement

Copy the prompt below and feed it to Claude or your Comms Writer agent. Provide the bracketed context, then review output before sending.

```
You are my Comms Writer for a product launch.

I'm launching [FEATURE NAME] on [DATE].

Context:
- What's launching: [1-sentence description of the feature]
- Who it's for: [target user segment, persona]
- Problem solved: [what pain point does this address?]
- Key value prop: [why should users care?]
- Success metric: [primary metric we're measuring]

Your job is to draft a customer-facing launch announcement for:
  [ ] Email to customer list
  [ ] Social media (Twitter, LinkedIn, etc.)
  [ ] Blog post
  [ ] In-app notification

Requirements:
1. Be concise but exciting — this is good news
2. Focus on user benefit, not engineering achievement
3. Include a link to [documentation URL] and [help article URL]
4. Mention when this is live [DATE] if not immediately available
5. For email: subject line must be clickable (no all-caps, no spammy language)
6. For social: include relevant hashtags and @mentions
7. For blog: include context about why we built this, what problem it solves
8. For in-app: keep it under 100 words, use conversational tone

Format:
- First, write the announcement for each channel (separate them clearly)
- Then, flag any assumptions I should validate before sending
- Finally, suggest any supporting assets we might want (video? image? GIF?)

Tone: [celebratory / measured / technical / casual] — should match our brand voice [your voice]
```

---

## Comms Writer: Draft Support FAQ

Use this prompt to prepare your support team.

```
You are my Comms Writer. I'm launching a new feature and need to prepare my support team.

Feature: [FEATURE NAME]
What it does: [1-2 sentence description]
How users access it: [web app, iOS, Android, etc.]
Who can use it: [all users, paid users, beta users, etc.]
Known limitations: [anything that might confuse support?]

Draft a FAQ for my support team covering:
1. What is [FEATURE] and who should use it?
2. How do I [core user action]?
3. What if I see [error message]?
4. Can I undo [action]?
5. Is this available on [platform]?
6. Why isn't it working for me?
7. How is this different from [related existing feature]?

For each answer:
- Be helpful and non-technical (support team is customer-facing)
- Link to documentation where possible
- Flag any edge cases support should know about
- Suggest escalation path if support can't resolve

Also flag: What's the most likely support question you'll get in the first 24 hours?
```

---

## Data Analyst: Design Success Metrics Dashboard

Use this prompt to prepare monitoring for launch day.

```
You are my Data Analyst. I'm launching [FEATURE NAME] and need to design a monitoring dashboard.

Launch details:
- Feature: [name]
- Launch date: [date]
- Expected impact: [what should improve? by how much?]
- User segment: [who this affects]

Design a real-time monitoring dashboard that includes:
1. Primary success metric: [metric] (current value, target, trajectory)
2. Secondary metrics (guardrails to ensure we don't break anything):
   - [guardrail 1] (should stay stable)
   - [guardrail 2] (should stay stable)
3. Health metrics:
   - Error rate (should be < 0.1%)
   - API latency (p95, should be < XXms)
   - Database query latency (if applicable)
4. User engagement breakdown:
   - % of users who've accessed the new feature
   - Cohort: [breakdown by user segment, geography, device]

For each metric:
- Define the "normal" range (what's expected?)
- Define alert thresholds (when should we get worried?)
- Define how frequently it updates (real-time, 5 min, 1 hour?)

Suggest:
- What's the single most important metric to watch?
- What would be an early sign of problems?
- What should we check first if something goes wrong?
```

---

## PRD Writer: Generate Rollback Procedure

Use this prompt to document your escape hatch.

```
You are my PRD Writer. I'm about to launch [FEATURE NAME] and need a detailed rollback plan.

Feature details:
- What's changing: [code, database schema, feature flags, third-party integrations]
- Dependencies: [what else might this affect?]
- Deployment method: [direct code deploy, feature flag, staged rollout, A/B test split]
- Data impact: [are we writing new data? modifying existing data?]

Generate a step-by-step rollback procedure that includes:
1. Trigger criteria (when do we decide to rollback?)
   - Error rates > [threshold]
   - Success metric moving [direction] by > [amount] in [timeframe]
   - Critical user-facing issue confirmed
   - Escalation to me (PM) required

2. Rollback steps (in exact order):
   - Step 1: [specific action]
   - Step 2: [specific action]
   - ...
   - Final step: Confirm rollback completed and metrics returned to baseline

3. Responsible person: [title/name]

4. Communication template: "We rolled back [feature] at [time] because [reason]. We're investigating and will update in [timeframe]."

5. Post-rollback actions:
   - Data validation (confirm no data corruption)
   - Customer communication (status update email)
   - Incident review (within 24 hours)

For each step, note:
- Who executes this step
- How long it takes
- How to confirm success
- What to do if it fails

Also note: What's the fastest way to rollback? (Can you use a feature flag or do you need to revert code?)
```

---

## QA & Edge Case Thinker: Pre-Launch Risk Assessment

Use this prompt 3 days before launch.

```
You are my QA & Edge Case Thinker. I'm shipping [FEATURE NAME] in 3 days and need a risk assessment.

Feature: [name and brief description]
Current status: [engineering says we're 90% done, etc.]
Known issues: [list any open bugs or edge cases already known]

Generate a pre-launch risk assessment that includes:
1. Top 5 risks if we ship this as-is
   - For each: likelihood (high/med/low), impact (high/med/low), mitigation
2. Edge cases we MUST test before launch
   - [case 1]: [why this matters]
   - [case 2]: [why this matters]
3. Accessibility & internationalization concerns
4. Performance risks at scale (if applicable)
5. Data integrity risks (if this feature writes/modifies data)

For each risk, recommend:
- Should we fix this before launch? (yes/no/maybe)
- Can this wait for v1.1? (yes/no/maybe)
- What's our rollback plan if this breaks?

Finally: What's the ONE thing we'll regret most if we ship without testing? (Be honest.)
```

---

---

# QUICK REFERENCE

## Timeline at a Glance

```
2 Weeks Before      1 Week Before       Launch Day          1 Week After
┌────────────┐      ┌────────────┐     ┌────────────┐      ┌────────────┐
│ Eng builds │      │Final tests │     │  SHIP IT   │      │Data review │
│ Data setup │      │Comms draft │     │ Monitoring │      │ Iterate    │
│ Plan launch│      │Dashboards  │     │ Support    │      │ Decide     │
└────────────┘      └────────────┘     └────────────┘      └────────────┘
```

## Responsible Agents by Phase

| Phase | Agent(s) | Key Responsibility |
|---|---|---|
| **Pre-Launch Planning** | PRD Writer, QA & Edge Case Thinker | Spec complete, edge cases identified |
| **Engineering Execution** | PRD Writer (oversight) | Build on schedule, quality gates met |
| **Data & Analytics** | Data Analyst | Success metrics defined, dashboards live |
| **Comms & Marketing** | Comms & Stakeholder Writer | Announcements ready, support briefed |
| **Launch Day** | All (but you orchestrate) | Execute, monitor, communicate |
| **Post-Launch** | Data Analyst (metrics), Research Lead (feedback), Comms (updates) | Results interpreted, learnings documented |

## Common Launch Problems & Solutions

| Problem | Root Cause | Solution |
|---|---|---|
| **Metrics aren't tracking** | Data pipeline broken, not tested | Test metrics pipeline 1 week before launch |
| **Support team blindsided** | Comms gap, didn't brief them | Schedule support briefing 1 week before, send FAQ in writing |
| **Feature works but users hate it** | Didn't test with actual users | Plan user testing 2-3 weeks before launch |
| **Rollback takes too long** | No rollback plan documented | Test rollback procedure once before launch |
| **Post-launch analysis is slow** | Data isn't being captured | Verify data pipeline is live 3 days before launch |
| **Team doesn't know launch happened** | No comms schedule | Create Slack message schedule (launch, launch+1h, launch+4h, launch+24h) |

---

## Checklist for Your First Launch Using This Document

1. **Copy this file** to a new doc with your feature name (e.g., `launch-checklist-dark-mode.md`)
2. **Fill in the Launch Brief** at the top (feature name, date, target user, metric, rollback plan)
3. **Customize the timeline** — if you only have 1 week, remove "2 weeks out" tasks and compress
4. **Assign AI agents** — pick your LLM and use the prompts above when you get to each section
5. **Set calendar reminders** — add each section to your calendar (Week 2, Week 1, Launch Day, Day 1, Week 1)
6. **Run the GO/NO-GO decision** — 1 hour before launch, use the decision framework
7. **Monitor on launch day** — have the metrics dashboard and support chat open
8. **Complete the post-launch review** — do this within 48 hours while it's fresh
9. **Update your playbook** — note what was different, what you'd do next time
10. **Share learnings** — send the post-launch review to your team and stakeholders

---

> **Final thought:** A launch is not a moment, it's a process. Use this checklist to de-risk each step. Your PM job is to orchestrate the team (human and AI) through this process. Review everything AI agents generate — they'll hallucinate, miss context, and need your judgment. But they'll also make the whole thing faster and less lonely.
>
> Good luck. You've got this.
