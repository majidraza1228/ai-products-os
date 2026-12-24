# AI Product OS — Central Hub

> This is the single source of truth for all product builder templates, frameworks, and AI agent definitions.
> Individual projects do NOT copy these templates — they reference this hub directly.

## Architecture (Option 4 — Clean Hub Model)

```
~/ai-products-os/          ← YOU ARE HERE — the hub, never modified per-project
│
├── 00_foundations/        → Principles, glossary, responsible AI
├── 01_discovery/          → User research, interview, competitive analysis templates
├── 02_strategy/           → Vision canvas, OKRs, prioritization (RICE, ICE, Kano)
├── 03_execution/          → PRD template, sprint planning, launch checklist
│   └── build/             → Prototype, build with AI, test AI quality, go live
├── 04_data_and_feedback/  → Metrics framework, retrospective template
├── 05_decision_making/    → Decision log, stakeholder alignment, weekly review
├── 06_ai_prompts_library/ → Ready-to-use prompts for Claude, ChatGPT, Gemini
├── 07_ai_team/            → AI agent role definitions — the virtual team roster
├── 08_blueprint/          → Portable product-os/ drop-in layer for project repos
└── examples/              → Real-world case studies (Spotify, Netflix, Amazon)

~/your-project/            ← Individual project repo — only filled-in PM files live here
│
├── product-os/            ← Copied ONCE from 08_blueprint/product-os/, then filled in
│   ├── PRODUCT-CONTEXT.md ← Master brief for this project (agents read this first)
│   ├── prd/               ← Filled-in PRDs for this project's features
│   ├── strategy/          ← Filled-in OKRs, vision, competitive analysis
│   ├── sprints/           ← Active and past sprint plans
│   ├── launches/          ← Launch checklists
│   ├── metrics/           ← Dashboard and framework snapshots
│   ├── decisions/         ← Decision log for this project
│   └── retros/            ← Retrospectives per cycle
└── CLAUDE.md              ← Project CLAUDE.md references product-os/ + this hub
```

## How Projects Connect to This Hub

Each project's `CLAUDE.md` must include:

```markdown
## Product Layer
This project uses AI Product OS. Templates live at `~/ai-products-os/`.
Filled-in product files live in `product-os/` in this repo.

- Product brief:     product-os/PRODUCT-CONTEXT.md   ← read this first
- AI team roles:     product-os/ai-team.md
- Active PRD:        product-os/prd/
- Current sprint:    product-os/sprints/current.md
- Metrics:           product-os/metrics/dashboard.md
- Decisions:         product-os/decisions/log.md

Templates (do not edit): ~/ai-products-os/
```

## Agent Instructions — Working in This Hub

When activated inside `ai-products-os/` directly:

1. **This is the blueprint repo** — do not fill in templates here. Templates stay blank/generic.
2. **Know your role** — check `07_ai_team/ai-team-roster.md` for role definitions.
3. **Follow the metrics hierarchy** — North Star → Input → Output → Guardrail (`04_data_and_feedback/metrics-framework.md`).
4. **Follow the builder path** — Find → Test → Build → Launch → Measure → Decide (`README.md`). Use `03_execution/build/` for prototyping, building, testing AI quality and going live.
5. **Use consistent terminology** — reference `00_foundations/glossary.md`.
6. **Respect AI guardrails** — review `00_foundations/responsible-ai.md` before AI/ML recommendations.
7. **Hand off cleanly** — your output is another agent's input. Be structured and complete.

## Setting Up a New Project

```bash
# 1. Copy the blueprint into your project
cp -r ~/ai-products-os/08_blueprint/product-os/ ~/your-project/product-os/

# 2. Fill in the master brief
# Edit: ~/your-project/product-os/PRODUCT-CONTEXT.md

# 3. Add the product layer block to your project's CLAUDE.md
# (see "How Projects Connect to This Hub" above)
```

## Key Principles

- **Hub stays clean** — templates never get project-specific content
- **Projects stay lean** — only filled-in files, no duplicate templates
- **Agents read the hub** — reference `~/ai-products-os/` for any template structure
- AI Handles Scale, Humans Handle Judgment
- Instrument Everything — Data Is the Product
- Fail Fast, Learn Faster

## Tone & Style

- Be direct and specific — no filler
- Use data and evidence, not opinions
- When uncertain, state confidence level (high / medium / low)
- Use the frameworks in this repo — don't reinvent them
- Always consider edge cases and failure modes
