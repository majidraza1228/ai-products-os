# AI Product OS — Blueprint

> This folder is the one-time bootstrap kit. Copy `product-os/` into a project once, fill it in, and never touch this hub again.
> Templates and frameworks always live in `~/ai-products-os/`. Projects only hold filled-in files.

## The Model (Option 4 — Clean Hub)

```
~/ai-products-os/08_blueprint/product-os/   ← source (never edit per-project)
        ↓  cp -r  (once)
~/your-project/product-os/                  ← destination (fill this in)
```

The hub (`~/ai-products-os/`) is read-only from a project's perspective. AI agents look up templates there. Projects never duplicate template structure — they only store their own filled-in content.

## Setup (3 steps)

### 1. Copy into your project

```bash
cp -r ~/ai-products-os/08_blueprint/product-os/ ~/your-project/product-os/
```

```
your-project/
├── product-os/           ← filled-in PM layer for this project
│   ├── PRODUCT-CONTEXT.md
│   ├── ai-team.md
│   ├── prd/
│   ├── strategy/
│   ├── sprints/
│   ├── launches/
│   ├── metrics/
│   ├── decisions/
│   └── retros/
├── CLAUDE.md
└── ...
```

### 2. Fill in `PRODUCT-CONTEXT.md` first

This is the master brief every agent reads before doing anything. Fill it in completely — product identity, phase, OKRs, team, constraints.

### 3. Add this block to your project's `CLAUDE.md`

```markdown
## Product Layer

This project uses AI Product OS. Templates live at `~/ai-products-os/`.
Filled-in product files live in `product-os/` in this repo.

- Product brief:     product-os/PRODUCT-CONTEXT.md   ← read this first
- AI team roles:     product-os/ai-team.md
- Active PRDs:       product-os/prd/
- Current sprint:    product-os/sprints/current.md
- Metrics:           product-os/metrics/dashboard.md
- Decisions:         product-os/decisions/log.md

Templates (do not edit): ~/ai-products-os/
```

## What's in `product-os/`

```
product-os/
├── PRODUCT-CONTEXT.md           ← Master brief (fill this first)
├── ai-team.md                   ← AI agent roles & activation prompts
├── prd/
│   └── TEMPLATE.md              ← PRD template (copy per feature, don't edit)
├── strategy/
│   ├── okrs.md                  ← Quarterly OKRs
│   ├── vision.md                ← Product vision canvas
│   └── competitive-analysis.md  ← Competitor tracking
├── sprints/
│   ├── TEMPLATE.md              ← Cycle template (copy per sprint)
│   └── current.md               ← Active sprint
├── launches/
│   └── checklist.md             ← Launch lifecycle checklist
├── metrics/
│   ├── framework.md             ← North Star → Input → Output → Guardrail
│   └── dashboard.md             ← Weekly metrics snapshot
├── decisions/
│   ├── log.md                   ← Decision log
│   └── weekly-review.md         ← Weekly PM review
└── retros/
    ├── TEMPLATE.md              ← Retro template (copy per cycle)
    └── cycle-XX.md              ← One per completed cycle
```

## Start by Phase

| Phase | Start With |
|---|---|
| Discovery | `PRODUCT-CONTEXT.md` → `strategy/competitive-analysis.md` |
| Strategy | `strategy/okrs.md` → `strategy/vision.md` |
| Build | `prd/` → `sprints/current.md` |
| Launch | `launches/checklist.md` |
| Growth | `metrics/dashboard.md` → `retros/` |

## Design Principles

1. **Hub stays clean** — templates never get project-specific content
2. **Projects stay lean** — only filled-in files, no duplicate template structure
3. **AI-readable** — every file is structured for agent parsing
4. **Human-orchestrated** — you set direction, agents do the work
5. **Portable** — works with any project, stack, or AI tool
