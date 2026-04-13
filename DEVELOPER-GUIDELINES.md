# Developer Guidelines — AI Product OS Adoption

> **Mandate:** Every new agentic project must include an AI Product OS layer. This document explains why, how, and what's required.

---

## Why This Exists

When you build agentic projects, the code is only half the picture. Without structured product context, AI agents make decisions in a vacuum — they don't know what the product is for, who uses it, what success looks like, or what trade-offs matter.

AI Product OS solves this by embedding a **product management layer directly in the repo**. It gives every AI agent (Claude, Codex, Copilot) the product context they need to make better decisions.

**The rule is simple: if the project has a CLAUDE.md, it also gets a `product-os/` folder.**

---

## What's Required for Every New Project

### Minimum Viable PM Layer (Day 1)

Every new agentic project MUST have these on day one:

```
your-project/
├── CLAUDE.md                      ← Already doing this ✓
├── AGENTS.md                      ← Already doing this ✓
├── product-os/
│   ├── PRODUCT-CONTEXT.md         ← REQUIRED: Fill this in at project start
│   ├── ai-team.md                 ← REQUIRED: Define which AI agent roles this project uses
│   └── prd/
│       └── TEMPLATE.md            ← REQUIRED: Use for every new feature
```

**Time to set up: 30 minutes.**

### Full PM Layer (By Sprint 2)

By the second sprint cycle, the project should have the complete blueprint:

```
product-os/
├── PRODUCT-CONTEXT.md             ← Master product context
├── ai-team.md                     ← AI agent roster & prompts
├── prd/
│   ├── TEMPLATE.md                ← PRD template
│   └── feature-name.md            ← One PRD per feature
├── strategy/
│   ├── okrs.md                    ← Quarterly objectives
│   ├── vision.md                  ← Product vision canvas
│   └── competitive-analysis.md    ← Competitor tracking
├── sprints/
│   ├── TEMPLATE.md                ← Cycle planning template
│   └── current.md                 ← Active sprint
├── launches/
│   └── checklist.md               ← Launch lifecycle
├── metrics/
│   ├── framework.md               ← Metrics hierarchy
│   └── dashboard.md               ← Weekly snapshot
├── decisions/
│   ├── log.md                     ← Decision history
│   └── weekly-review.md           ← Weekly review cadence
└── retros/
    ├── TEMPLATE.md                ← Retrospective template
    └── cycle-01.md                ← One per completed cycle
```

---

## How to Adopt (Step by Step)

### Step 1: Copy the blueprint

```bash
# From the ai-products-os repo
cp -r 08_blueprint/product-os/ /path/to/your-project/product-os/
```

### Step 2: Fill in PRODUCT-CONTEXT.md

This is the most important file. Open `product-os/PRODUCT-CONTEXT.md` and fill in every `[FILL IN]` section. This becomes the single source of truth that all AI agents read.

At minimum, answer these:
- What is this product?
- Who is it for?
- What problem does it solve?
- What phase are we in? (Discovery / Strategy / Build / Launch / Growth)
- What does success look like? (North Star metric)

### Step 3: Update your project's CLAUDE.md

Add this section to the bottom of your existing CLAUDE.md:

```markdown
## Product Context

This project is managed using AI Product OS.
Product management context lives in `product-os/`.

Before making product decisions, consult:
- Product overview: `product-os/PRODUCT-CONTEXT.md`
- Current sprint: `product-os/sprints/current.md`
- Active PRDs: `product-os/prd/`
- Key metrics: `product-os/metrics/dashboard.md`
- Decision log: `product-os/decisions/log.md`
- AI team roles: `product-os/ai-team.md`
```

### Step 4: Connect to your AGENTS.md

If your project uses AGENTS.md (like multiagent-dataanalysis), add product awareness to agent routing:

```markdown
## Product-Aware Agent Routing

Before spawning any agent, check `product-os/sprints/current.md` for:
- Current sprint goal
- Feature priorities
- Success criteria

Agents should reference `product-os/prd/` for the feature they're working on.
After completion, update `product-os/metrics/dashboard.md` with any measurable outcomes.
```

### Step 5: Run your first cycle

1. Set OKRs → `product-os/strategy/okrs.md`
2. Plan sprint → copy `product-os/sprints/TEMPLATE.md` → `product-os/sprints/current.md`
3. Write PRDs → copy `product-os/prd/TEMPLATE.md` → `product-os/prd/feature-name.md`
4. Weekly review → follow `product-os/decisions/weekly-review.md`
5. End-of-cycle retro → copy `product-os/retros/TEMPLATE.md` → `product-os/retros/cycle-01.md`

---

## How AI Product OS Connects to Your Existing Agentic Setup

```
┌──────────────────────────────────────────────────────────┐
│                    YOUR PROJECT REPO                      │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  CLAUDE.md          ← Code context for AI agents         │
│  AGENTS.md          ← Agent routing & profiles           │
│  .codex/skills/     ← Technical execution playbooks      │
│  .agent_memory/     ← Session state & grading            │
│                                                          │
│  product-os/        ← PRODUCT context for AI agents      │
│    PRODUCT-CONTEXT  ← What we're building & why          │
│    ai-team.md       ← PM-level agent roles & prompts     │
│    prd/             ← Feature specs                      │
│    sprints/         ← What we're working on NOW          │
│    metrics/         ← How we measure success             │
│    decisions/       ← Why we chose what we chose         │
│                                                          │
│  app/               ← Application code                   │
│  tests/             ← Test suite                         │
│  model/             ← ML models                          │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

The relationship is:
- **CLAUDE.md + AGENTS.md** = how to build (technical execution)
- **product-os/** = what to build and why (product direction)

Both layers feed into AI agents. Together, they give agents complete context — technical AND product.

---

## Compliance Checklist

Use this to verify any project meets the standard:

```
[ ] product-os/ folder exists at project root
[ ] PRODUCT-CONTEXT.md is filled in (no [FILL IN] placeholders remaining)
[ ] ai-team.md defines at least 3 active AI agent roles
[ ] CLAUDE.md references product-os/ in its context section
[ ] At least one PRD exists in product-os/prd/
[ ] Current sprint is documented in product-os/sprints/current.md
[ ] Metrics framework defines a North Star metric
[ ] Decision log has at least one entry
```

---

## What Happens If You Skip This

Without the product-os layer, AI agents will:
- Write features that don't connect to user needs
- Make trade-off decisions without knowing what matters
- Miss edge cases because they don't understand the user
- Produce output that requires heavy human rework
- Lack continuity between sessions (no product memory)

With the product-os layer, AI agents will:
- Reference user research and personas before making decisions
- Connect their work to OKRs and success metrics
- Follow the sprint plan and prioritize correctly
- Build on previous decisions instead of starting from scratch
- Produce output that fits the product's strategic direction

---

## Updating the Blueprint

The master blueprint lives in the `ai-products-os` repo under `08_blueprint/product-os/`. When templates improve, update them there first, then propagate to active projects.

To update an existing project:
```bash
# Compare your project's templates with the latest blueprint
diff -r your-project/product-os/ ai-products-os/08_blueprint/product-os/

# Pull in specific updated templates
cp ai-products-os/08_blueprint/product-os/sprints/TEMPLATE.md your-project/product-os/sprints/TEMPLATE.md
```

---

> **Remember:** The goal is not paperwork. The goal is giving AI agents enough product context to be genuinely useful team members. A well-filled PRODUCT-CONTEXT.md is worth more than a dozen empty templates.
