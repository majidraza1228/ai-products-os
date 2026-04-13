# AI Product OS Blueprint — Portable PM Layer

This is a complete, portable product management system for solo PMs and founders who run their teams through AI agents. Drop this folder into any software project and you have a structured framework for product decisions, execution, and metrics.

---

## Start Here

1. **Read first:** `PRODUCT-CONTEXT.md` — Your product's 360-degree brief. Fill this in once and keep it updated.
2. **Know your team:** `ai-team.md` — Seven AI agent roles with activation prompts and handoff rules. Assign to Claude, ChatGPT, etc.
3. **Use the templates:** Every folder below has fill-in-ready templates. Copy, fill, use.

---

## Folder Structure & What Each Does

### `PRODUCT-CONTEXT.md`
Master briefing document. AI agents read this first. Contains:
- Product identity (name, one-liner, target user)
- Problem & opportunity
- Current phase, OKRs, tech stack
- Team structure (humans + AI agents)
- Key constraints & trade-offs
- Links to active work

**Use it for:** Onboarding any new person or AI agent to the product.

---

### `ai-team.md`
Your virtual product organization. Seven roles:
1. **Research Lead** — User research, discovery, validation
2. **Strategy Advisor** — OKRs, positioning, roadmap, prioritization
3. **Data Analyst** — Metrics, dashboards, performance diagnostics
4. **PRD Writer** — Feature specs, user stories, acceptance criteria
5. **Competitive Intel** — Competitor tracking, positioning, feature parity
6. **Comms Writer** — Release notes, announcements, launch comms
7. **QA Thinker** — Edge cases, failure modes, risk assessment

Each role has:
- Purpose & key outputs
- Activation prompt (copy-paste to Claude/ChatGPT)
- Handoff rules (who receives this role's output next)

**Use it for:** Assigning work to AI agents and understanding who talks to whom.

---

### `prd/TEMPLATE.md`
Feature specification template. Use for every feature.

Sections:
- Problem statement
- Proposed solution
- User stories & acceptance criteria
- AI/ML considerations (if applicable)
- Edge cases & failure modes
- Success metrics
- Launch checklist

**Use it for:** Specifying features clearly so engineers know what to build.

---

### `strategy/` — Your strategic direction

#### `okrs.md`
Quarterly OKR template. 3 objectives × 3 KRs = 9 measurable outcomes.

For each KR:
- Current baseline & target
- Owner (human or AI agent)
- Key initiatives that drive it
- Confidence level
- Progress tracking method

Includes scoring guide (0.0-1.0 scale) and mid-quarter check-in.

**Use it for:** Setting quarterly direction and tracking progress toward goals.

#### `vision.md`
Product vision canvas — one page, updated annually.

Sections:
- For whom (target user)
- What problem (core frustration)
- Why now (market conditions)
- How it works (product description)
- Success metrics & North Star
- Risks & mitigation
- Key differentiator
- 3-year roadmap

**Use it for:** Making trade-off decisions (does this move us toward our vision?).

#### `competitive-analysis.md`
Competitor tracking template.

Sections:
- Competitive set (direct, indirect, substitutes)
- Competitor profiles (strengths, weaknesses, recent moves)
- Feature comparison matrix
- Positioning map (2-axis plot)
- Win/loss analysis
- Feature parity gaps & action items
- Threat assessment

Update monthly. Reference when making positioning or feature trade-off decisions.

**Use it for:** Understanding your competitive landscape and where you win/lose.

---

### `sprints/` — 2-week execution cycles

#### `TEMPLATE.md`
Sprint planning template. Copy, rename to `sprint-[dates].md`, fill in.

Sections:
- Sprint goal (one sentence)
- Deliverables table (feature, owner, PRD, hours, status)
- AI agent assignments (what each agent owns this sprint)
- Success criteria
- Daily standup format
- Risks & blockers
- Dependencies & handoffs
- Metrics to track
- Retrospective (filled in at sprint end)

**Use it for:** Planning and tracking 2-week execution cycles.

#### `current.md`
Active sprint file. Lightweight version of TEMPLATE — headers only, meant to be filled in during the sprint.

**Use it for:** Daily standups and quick reference during the sprint.

---

### `launches/` — Go-to-market execution

#### `checklist.md`
Pre-launch, launch-day, and post-launch checklist.

Sections:
- Product readiness (QA, performance, rollback plan)
- Metrics & data (instrumentation, baselines, alerts)
- Comms & support (release notes, training, FAQ)
- Stakeholder alignment
- Launch day monitoring (2-4 hours before, during, after)
- Go/No-Go criteria
- Rollback plan & procedures
- Post-launch success review (1 week after)

**Use it for:** Shipping features with confidence and minimal risk.

---

### `metrics/` — What you measure & track

#### `framework.md`
Metrics hierarchy template.

Defines:
- **North Star** — Single metric that proves you solved the user's problem
- **Input Metrics** — Levers you pull (things you control)
- **Output Metrics** — Results that follow
- **Guardrail Metrics** — Don't break these while optimizing for North Star

For each metric:
- Definition
- Why it matters
- Current baseline
- Target
- Owner
- How to measure
- Tracking frequency

Includes section on "Metrics by Product Phase" (Discovery, Build, Launch, Growth, Mature).

**Use it for:** Ensuring all work aligns with what matters.

#### `dashboard.md`
Weekly metrics snapshot template. Fill in every Friday.

Sections:
- North Star metric (this week vs. last week)
- Input metrics (levers we pull)
- Output metrics (results)
- Guardrail metrics (don't break these)
- Cohort analysis (if applicable)
- Feature adoption (if launching)
- Support & quality signals
- Actions & follow-ups

**Use it for:** Tracking weekly progress and flagging anomalies early.

---

### `decisions/` — How you decide & review

#### `log.md`
Decision log template. Record every major decision.

For each decision:
- Date & decision statement
- Context & problem
- Alternatives considered
- Decision made & why
- Owner
- Stakeholders
- Evidence/data supporting it
- Confidence level
- Success metrics
- Reversibility
- Outcome (updated later)

**Use it for:** Remembering why you made decisions and learning from outcomes. Reference before re-deciding similar things.

#### `weekly-review.md`
Weekly rhythm & cadence. Structured Monday-Friday.

Sections:
- Monday: Sprint kickoff & context
- Tuesday: Mid-week async standup
- Wednesday: Feature deep-dive (if needed)
- Thursday: Metrics & trends check
- Friday: Sprint wrap-up & retrospective
- Monthly: OKR check-in
- Quarterly: Full review & next quarter planning

Includes decision-making framework and escalation path.

**Use it for:** Staying in sync without too many meetings.

---

### `retros/` — Learning from cycles

#### `TEMPLATE.md`
Retrospective template. Use at end of sprint (2 weeks) or quarter (13 weeks).

Sections:
- What we set out to do
- Did we hit our goals? (scorecard)
- What went well
- What was harder than expected
- Metrics insights (did they move as expected?)
- Feature adoption (if applicable)
- User feedback
- AI agent performance review (how did each agent do?)
- Operational learnings
- What we'd do differently
- Wins to celebrate
- Looking ahead
- Action items

**Use it for:** Learning from every cycle and improving.

---

## How to Use This Blueprint

### Week 1: Fill in the Foundation
1. Fill in `PRODUCT-CONTEXT.md` completely
2. Review `ai-team.md` and decide which roles you'll use (can use fewer than 7)
3. Customize `PRODUCT-CONTEXT.md` to point to your own repos/tools (GitHub, Jira, Amplitude, etc.)

### Each Sprint: Plan, Execute, Review
1. Copy `sprints/TEMPLATE.md` → `sprints/sprint-[dates].md`
2. Fill in sprint goal, deliverables, AI agent assignments
3. Use `sprints/current.md` for daily standups
4. Each Friday, update `metrics/dashboard.md`
5. At sprint end, fill in retro section of sprint file using `retros/TEMPLATE.md`

### Each Feature: Spec, Launch, Track
1. Copy `prd/TEMPLATE.md` → `prd/[feature-name].md`
2. Fill in problem, solution, user stories, edge cases, success metrics
3. Before launching, use `launches/checklist.md`
4. After launch, measure success using `metrics/dashboard.md`

### Quarterly: Set Direction, Review Results
1. Fill in `strategy/okrs.md` for next quarter
2. Update `strategy/vision.md` if pivoting
3. Update `strategy/competitive-analysis.md`
4. At quarter end, run full retrospective + plan next quarter

### Weekly: Stay in Sync
1. Follow cadence in `decisions/weekly-review.md`
2. Run Monday kickoff, Friday wrap-up
3. Data Analyst updates `metrics/dashboard.md` every Friday

---

## AI Agent Integration

Every template includes [FILL IN] placeholders for you to customize. When activating an AI agent:

1. **First time:** Give the agent this blueprint and ask them to read `PRODUCT-CONTEXT.md` + their role in `ai-team.md`
2. **Each task:** Give them the relevant template (PRD, OKR, competitive analysis, etc.) and ask them to fill it in
3. **Handoffs:** Each template says who the output goes to next

Example prompt for AI:
```
You're our Strategy Advisor. Read PRODUCT-CONTEXT.md and your role in ai-team.md.
Now fill in Q2 2026 OKRs using strategy/okrs.md template.
Hand off completed OKRs to Research Lead for validation and to Data Analyst for metric setup.
```

---

## File Structure Summary

```
product-os/
├── README.md                          ← You are here
├── PRODUCT-CONTEXT.md                 ← Master briefing (read first)
├── ai-team.md                         ← 7 AI agent roles
├── prd/
│   └── TEMPLATE.md                    ← Feature spec template
├── strategy/
│   ├── okrs.md                        ← Quarterly objectives & KRs
│   ├── vision.md                      ← Product vision canvas
│   └── competitive-analysis.md        ← Competitor tracking
├── sprints/
│   ├── TEMPLATE.md                    ← 2-week planning template
│   └── current.md                     ← Active sprint (lightweight)
├── launches/
│   └── checklist.md                   ← Go/no-go, launch day, rollback
├── metrics/
│   ├── framework.md                   ← North Star, input, output, guardrail
│   └── dashboard.md                   ← Weekly snapshot
├── decisions/
│   ├── log.md                         ← Decision history & rationale
│   └── weekly-review.md               ← Monday-Friday cadence
└── retros/
    └── TEMPLATE.md                    ← Sprint & quarterly retrospective
```

---

## Key Principles

1. **Data is the product.** Every decision is informed by metrics, research, or user feedback.
2. **AI handles scale, humans handle judgment.** Use AI agents for research, writing, analysis. You (the PM) make judgment calls.
3. **Personalization over perfection.** Customize these templates to your product. Delete what you don't need.
4. **Instrument everything.** Don't ship a feature without metrics instrumentation.
5. **Humans are accountable.** The PM is ultimately responsible for product decisions. AI agents are tools.

---

## Customization Guide

**Which templates can you skip?**
- If you're pre-launch: skip `launches/checklist.md` until you're ready
- If you're solo founder: skip `ai-team.md` assignments, do the work yourself
- If you don't have data: focus on `prd/TEMPLATE.md` + `decisions/weekly-review.md`, add metrics later

**Which should you always keep?**
- `PRODUCT-CONTEXT.md` — Your north star briefing
- `strategy/vision.md` — Your positioning
- `strategy/okrs.md` — Your quarterly direction
- `metrics/framework.md` — What you measure
- `decisions/log.md` — Why you decided what you decided

---

**Created:** 2026-04-13
**Version:** 1.0
**For:** Solo PMs & founders who run product through AI agents
