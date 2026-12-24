# Developer Guidelines — Using AI Product OS on a New Project

> **TL;DR for developers:** This repo (`ai-products-os`) is a **template source**. You don't work inside it. You **copy one folder from it** (`08_blueprint/product-os/`) into your new project, fill in 1 file, and point your AI agents at it. That's it.

---

## 🤖 Easiest Path: Let an AI Agent Do It

**Don't want to do this manually?** We have ready-to-paste AI agent prompts that handle the entire setup for you.

Go to [`06_ai_prompts_library/setup-agent.md`](06_ai_prompts_library/setup-agent.md) and copy one of these prompts into Claude Code, Cursor, or Codex:

| Prompt | What it does |
|---|---|
| **Zero-Input Setup Agent** | Interviews you, installs blueprint, fills everything in |
| **Brief-Driven Setup Agent** | Takes your product notes and fills templates from them |
| **Multi-Agent Setup Team** | 5 specialized agents in parallel (scaffolder, PM, strategy, competitive research, QA) |
| **Existing Project Retrofit Agent** | Adds PM layer to an existing codebase without disturbing anything |

**Recommended:** Start with the Zero-Input Setup Agent. 5 minutes of your time, one prompt, and your project is fully wired up.

If you prefer to do it manually, continue reading below.

---

## 30-Second Manual Version

```bash
# 1. Go to your new project
cd /path/to/your-new-project

# 2. Copy the blueprint folder into it
cp -r ~/ai-products-os/08_blueprint/product-os ./product-os

# 3. Open PRODUCT-CONTEXT.md and fill in the [FILL IN] sections
open product-os/PRODUCT-CONTEXT.md

# 4. Tell Claude/Codex to read product-os/ on every session
# (add a block to your CLAUDE.md — see Step 4 below)
```

Done. You now have a PM layer in your project. Your AI agents can read it and know what the product is for.

---

## How to Think About This Repo

| This repo (`ai-products-os`) is... | This repo is NOT... |
|---|---|
| A **template factory** you pull from | A place to do your actual work |
| The **single source of truth** for PM templates | A tool you run |
| A **reference library** you read when stuck | A dependency you install |
| A thing you update **occasionally** when templates improve | Part of your project's build |

**Mental model:** `ai-products-os` is like your `~/.dotfiles` — you keep it on your machine, pull from it when starting new projects, and occasionally sync updates back.

---

## Decision Tree — What Should I Do?

### Scenario A: I'm starting a brand new project

Go to [Quickstart: New Project](#quickstart-new-project) below.

### Scenario B: I have an existing project with code but no PM layer

Same as Scenario A. Copy `08_blueprint/product-os/` into your project, fill in PRODUCT-CONTEXT.md to describe what you've built so far, and add the CLAUDE.md block. Existing code won't be affected.

### Scenario C: My project already has a `product-os/` folder

You already adopted it. Run the [Compliance Checklist](#compliance-checklist) to see what's missing.

### Scenario D: I want to update templates across multiple projects

See [Syncing Template Updates](#syncing-template-updates) at the bottom.

---

## Quickstart: New Project

**Time budget: 30–45 minutes total.** Don't skip steps. Each one matters.

### Step 1 — Copy the blueprint (1 min)

From anywhere on your machine:

```bash
# Make sure ai-products-os is cloned locally first
# git clone https://github.com/YOUR_USERNAME/ai-products-os.git ~/ai-products-os

# Then copy the blueprint into your new project
cp -r ~/ai-products-os/08_blueprint/product-os /path/to/your-project/product-os
```

Your project now has this structure:

```
your-project/
├── CLAUDE.md               (you already have this)
├── AGENTS.md               (if you use it)
├── product-os/             ← NEW — just copied
│   ├── PRODUCT-CONTEXT.md
│   ├── ai-team.md
│   ├── prd/
│   ├── strategy/
│   ├── sprints/
│   ├── launches/
│   ├── metrics/
│   ├── decisions/
│   └── retros/
└── (your code)
```

### Step 2 — Fill in PRODUCT-CONTEXT.md (15–20 min)

This is the **one file that matters most**. Everything else is optional at the start. Open it and answer these questions — just prose, no jargon:

1. **What is this product?** One sentence.
2. **Who is it for?** Target user in specific terms.
3. **What problem does it solve?** The pain it removes.
4. **What phase are you in?** Discovery / Strategy / Build / Launch / Growth
5. **What does success look like?** One North Star metric + 2–3 input metrics.
6. **What's the tech stack?** So AI agents know what tools to use.
7. **Who is on the team?** Which roles are human, which are AI agents.
8. **What trade-offs are you accepting?** (e.g., "speed over polish", "quality over quantity")

If you don't know an answer yet, write `TBD — will update by [date]`. Don't leave `[FILL IN]` placeholders — they signal incomplete context to AI agents.

**Pro tip:** You can give Claude your rough notes and ask it to draft this file for you. Use this prompt:

```
Read /path/to/your-project/product-os/PRODUCT-CONTEXT.md as a template.
Here is rough info about my product: [paste notes here]
Fill in the template based on this info. Mark anything uncertain as "TBD".
```

### Step 3 — Update your project's CLAUDE.md (2 min)

Add this block to the bottom of your existing `CLAUDE.md`:

```markdown
## Product Context

This project uses AI Product OS for product management.
All product management context lives in `product-os/`.

**Read these before making product decisions:**
- `product-os/PRODUCT-CONTEXT.md` — what this product is, who it's for, current phase
- `product-os/sprints/current.md` — what we're working on right now
- `product-os/prd/` — feature specifications
- `product-os/strategy/okrs.md` — current quarter's objectives
- `product-os/metrics/dashboard.md` — how we measure success
- `product-os/decisions/log.md` — past decisions and why
- `product-os/ai-team.md` — AI agent roles for PM work

**When you (the AI agent) are working on this project:**
1. Check `product-os/sprints/current.md` for the active sprint goal
2. Reference `product-os/prd/` for feature specs
3. Tie your work back to metrics in `product-os/metrics/`
4. Log non-trivial decisions to `product-os/decisions/log.md`
```

### Step 4 — Update AGENTS.md if you use one (2 min)

If you have AGENTS.md (like `multiagent-dataanalysis` does), add product awareness:

```markdown
## Product-Aware Agent Routing

Before spawning any agent:
1. Read `product-os/sprints/current.md` for the sprint goal
2. Read the relevant PRD in `product-os/prd/` for the feature being built
3. Pass that context into the agent's system prompt

After agent completion:
- Update `product-os/metrics/dashboard.md` with any measurable outcomes
- Log decisions to `product-os/decisions/log.md` if non-trivial
```

### Step 5 — Do your first product activity (10–15 min)

Pick **one** based on your project phase:

| If you're here... | Do this first |
|---|---|
| 🔍 Discovery | Fill in `product-os/strategy/competitive-analysis.md` |
| 🎯 Strategy | Fill in `product-os/strategy/okrs.md` |
| 🛠️ Build | Copy `product-os/prd/TEMPLATE.md` → `product-os/prd/your-first-feature.md` and fill it in, then follow the hub's [build guide](03_execution/build/README.md) |
| 🚀 Launch | Fill in `product-os/launches/checklist.md` |
| 📈 Growth | Fill in `product-os/metrics/dashboard.md` for this week |

**Done.** You now have a working PM layer. Commit and push.

```bash
git add product-os/ CLAUDE.md AGENTS.md
git commit -m "Add AI Product OS layer"
git push
```

---

## What You'll Actually Use Week to Week

Once set up, here's how developers interact with the PM layer day-to-day:

| When | File | Who updates it |
|---|---|---|
| Starting a feature | `product-os/prd/feature-name.md` | You + AI (PRD Writer agent) |
| Every Monday morning | `product-os/sprints/current.md` | You |
| When a metric moves | `product-os/metrics/dashboard.md` | You + AI (Data Analyst agent) |
| After any tough decision | `product-os/decisions/log.md` | You |
| End of sprint (every 2 weeks) | `product-os/retros/cycle-XX.md` | You + AI (Strategy Advisor) |
| Every quarter | `product-os/strategy/okrs.md` | You (with AI help) |

You don't fill all of these out manually. You **ask the right AI agent** (see `product-os/ai-team.md`) to draft them, then you review and approve.

---

## How to Ask AI for Help

Once `product-os/` is in place, your AI prompts become much more powerful because the agent has full product context. Example prompts:

**Starting a new feature:**
```
Read product-os/PRODUCT-CONTEXT.md and product-os/sprints/current.md.
I want to build [feature idea]. 
Draft a PRD using product-os/prd/TEMPLATE.md and save it to product-os/prd/[feature-name].md.
```

**Planning a sprint:**
```
Read product-os/strategy/okrs.md and product-os/sprints/current.md.
The last sprint we finished was [summary]. 
Propose the next 2-week sprint plan using product-os/sprints/TEMPLATE.md.
```

**Reviewing metrics:**
```
Read product-os/metrics/framework.md and product-os/metrics/dashboard.md.
Here's this week's data: [paste numbers]. 
Update the dashboard, flag anomalies, and recommend what to focus on.
```

**End-of-sprint retro:**
```
Read product-os/sprints/current.md and product-os/retros/TEMPLATE.md.
The sprint ended. Here's what shipped: [summary]. 
Draft the retro — what worked, what didn't, what to change, AI agent performance.
```

The pattern is always: **tell the AI which files to read first**, then give it the task. This keeps every AI session grounded in your product's actual context.

---

## The Two-Layer Mental Model

Every project with AI Product OS has two context layers feeding every AI agent:

```
┌─────────────────────────────────────────────┐
│           YOUR PROJECT REPO                  │
├─────────────────────────────────────────────┤
│                                             │
│  CODE LAYER (how to build)                  │
│  ├── CLAUDE.md         — code conventions   │
│  ├── AGENTS.md         — agent routing      │
│  ├── .codex/skills/    — tech playbooks     │
│  └── .agent_memory/    — session state      │
│                                             │
│  PRODUCT LAYER (what to build & why)        │
│  └── product-os/                            │
│      ├── PRODUCT-CONTEXT.md                 │
│      ├── ai-team.md                         │
│      ├── prd/                               │
│      ├── strategy/                          │
│      ├── sprints/                           │
│      ├── metrics/                           │
│      ├── decisions/                         │
│      └── retros/                            │
│                                             │
│  CODE (actual implementation)               │
│  ├── app/, src/, lib/                       │
│  └── tests/                                 │
│                                             │
└─────────────────────────────────────────────┘
```

**The key insight:** Most teams only give AI agents the code layer. That's why AI output so often needs heavy rework — the agent doesn't know what matters. With both layers, AI agents make decisions that align with your product strategy automatically.

---

## Compliance Checklist

Before you call a project "fully adopted", verify:

```
[ ] product-os/ folder exists at project root
[ ] PRODUCT-CONTEXT.md is filled in (no [FILL IN] placeholders left)
[ ] At least one AI agent role defined in product-os/ai-team.md
[ ] CLAUDE.md references product-os/ in a "Product Context" section
[ ] At least one PRD exists in product-os/prd/
[ ] Current sprint is documented in product-os/sprints/current.md
[ ] Metrics framework has a named North Star metric
[ ] Decision log has at least one entry explaining a trade-off
```

Minimum acceptable state = first 4 boxes checked within Day 1.
Full state = all 8 boxes checked by end of first sprint.

---

## Common Questions

**Q: Do I need to use all the templates?**
No. Start with `PRODUCT-CONTEXT.md` + the one relevant to your current phase. Add the rest as you need them.

**Q: What if my project isn't agentic? Should I still use this?**
Yes, but you'll use less. The PRD template, OKRs, metrics framework, and decision log work for any project. The AI-agent-specific parts (like `ai-team.md`) are only relevant if you use AI agents in your workflow.

**Q: Where do I commit this? In my project repo or somewhere else?**
In your project repo. `product-os/` is project-specific and version-controlled alongside your code. The `ai-products-os` repo is just the template source.

**Q: What if my team doesn't use Claude? Does this still work?**
Yes. The `product-os/` layer is plain markdown. It works with ChatGPT, Copilot, Cursor, Codex, Gemini — any AI tool that reads files. The prompts in `06_ai_prompts_library/` cover multiple tools.

**Q: How do I know if I'm "doing it right"?**
When you open a new AI session and don't have to re-explain what your product is, who it's for, what matters, and what phase you're in — you're doing it right. The agent just reads `product-os/` and knows.

**Q: What happens if I skip the PM layer?**
AI agents will make locally-correct decisions that are globally wrong. They'll build features that don't serve users, make trade-offs without knowing your priorities, and produce output that needs heavy rework. You'll spend more time fixing AI output than you save using AI.

---

## Syncing Template Updates

When you improve a template in the hub (`ai-products-os/08_blueprint/product-os/`), propagate it to your active projects:

```bash
# See what changed
diff -r ~/ai-products-os/08_blueprint/product-os/ /path/to/your-project/product-os/

# Pull a specific updated template
cp ~/ai-products-os/08_blueprint/product-os/sprints/TEMPLATE.md \
   /path/to/your-project/product-os/sprints/TEMPLATE.md

# Or pull all templates (careful — this overwrites, doesn't merge)
cp -rn ~/ai-products-os/08_blueprint/product-os/* /path/to/your-project/product-os/
```

**Important:** Only sync `TEMPLATE.md` files and framework docs. Never overwrite project-specific files like `PRODUCT-CONTEXT.md`, `sprints/current.md`, filled PRDs, or the decision log — those contain your project's real data.

---

## Where to Look When Stuck

| Need | Go to |
|---|---|
| How to prototype, build, test and go live | `03_execution/build/` |
| Template source | `08_blueprint/product-os/` |
| Filled-in example of the whole thing | `examples/multiagent-dataanalysis/` |
| AI prompts for each role | `06_ai_prompts_library/` and `07_ai_team/ai-team-roster.md` |
| Philosophy & principles | `00_foundations/principles.md` |
| Deeper dive on any framework | The numbered folders (`00_` to `07_`) |
| Visual of the Hub + Spoke model | `architecture.html` (open in browser) |

---

> **Remember:** The goal isn't paperwork. The goal is giving AI agents enough product context to be genuinely useful team members. A well-filled PRODUCT-CONTEXT.md (one file, 15 minutes of your time) beats 20 empty templates every time.
