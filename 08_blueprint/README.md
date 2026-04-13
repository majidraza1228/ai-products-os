# AI Product OS — Blueprint

> Drop this `product-os/` folder into any project to add a full PM management layer that AI agents can read and use.

## What This Is

This is a **portable PM operating system** — a set of markdown templates that gives your project structured product management alongside the code. Instead of managing product work in a separate tool, the PM layer lives in the repo, right next to your CLAUDE.md and AGENTS.md.

## How to Use

### 1. Copy `product-os/` into your project root

```
your-project/
├── .claude/
├── .codex/skills/
├── product-os/           ← drop this in
│   ├── PRODUCT-CONTEXT.md
│   ├── prd/
│   ├── strategy/
│   ├── sprints/
│   ├── launches/
│   ├── metrics/
│   ├── decisions/
│   └── retros/
├── CLAUDE.md
├── AGENTS.md
├── app/
├── tests/
└── ...
```

### 2. Fill in `PRODUCT-CONTEXT.md`

This is the master context file. Every AI agent reads this first to understand what the product is, who it's for, and what phase you're in. Think of it as the CLAUDE.md for your product layer.

### 3. Add product context to your project's CLAUDE.md

Append this to your existing CLAUDE.md:

```markdown
## Product Context

This project is managed using AI Product OS. Product management context lives in `product-os/`.

- Product overview: `product-os/PRODUCT-CONTEXT.md`
- Current sprint: `product-os/sprints/current.md`
- Active PRDs: `product-os/prd/`
- Key metrics: `product-os/metrics/dashboard.md`
- Decision log: `product-os/decisions/log.md`

When making product decisions, consult these documents before proceeding.
```

### 4. Start using the templates

Pick the templates relevant to your current phase:

| Your Phase | Start With |
|---|---|
| Discovery | `product-os/PRODUCT-CONTEXT.md` → `product-os/strategy/competitive-analysis.md` |
| Strategy | `product-os/strategy/okrs.md` → `product-os/strategy/vision.md` |
| Build | `product-os/prd/` → `product-os/sprints/current.md` |
| Launch | `product-os/launches/checklist.md` |
| Growth | `product-os/metrics/dashboard.md` → `product-os/retros/` |

## What's Inside

```
product-os/
├── PRODUCT-CONTEXT.md           ← Master product context (fill this first)
├── ai-team.md                   ← AI agent roles & activation prompts
├── prd/
│   └── TEMPLATE.md              ← PRD template for new features
├── strategy/
│   ├── okrs.md                  ← Quarterly OKR planning
│   ├── vision.md                ← Product vision canvas
│   └── competitive-analysis.md  ← Competitor tracking
├── sprints/
│   ├── TEMPLATE.md              ← Cycle planning template
│   └── current.md               ← Active sprint (update each cycle)
├── launches/
│   └── checklist.md             ← Launch lifecycle checklist
├── metrics/
│   ├── framework.md             ← North Star → Input → Output → Guardrail
│   └── dashboard.md             ← Weekly metrics snapshot
├── decisions/
│   ├── log.md                   ← Decision log
│   └── weekly-review.md         ← Weekly PM review cadence
└── retros/
    ├── TEMPLATE.md              ← Retrospective template
    └── cycle-XX.md              ← One per completed cycle
```

## Design Principles

1. **Lives in the repo** — Product context is version-controlled alongside code
2. **AI-readable** — Every file is structured so AI agents can parse and use it
3. **Human-orchestrated** — You set direction, AI agents do the heavy lifting
4. **Composable** — Use only the pieces you need for your current phase
5. **Portable** — Works with any project, any tech stack, any AI tool
