# Multiagent Data Analysis Platform — AI Product OS Example

This folder demonstrates how the **AI Product OS framework** applies to a real, working product.

## What This Is

**Multiagent Data Analysis Platform** is an end-to-end Excel and CSV analysis system that accepts workbook files and returns structured quality analysis. It's built with FastAPI, Gradio, pandas, and MLflow, and runs 3 parallel Codex agents for analysis, deployment, and reliability.

This example shows:
- How to structure product strategy around a multi-agent architecture
- How to use the PM layer (OKRs, PRDs, metrics) with technical agents
- Real sprint planning for a system with distributed intelligence
- Grounding abstract frameworks in concrete technical details

## What You'll Find Here

```
product-os/
├── PRODUCT-CONTEXT.md          → Product vision, phase, North Star
├── ai-team.md                  → 3 technical agents + PM agents
├── prd/
│   └── workbook-analyzer-v1.md → Feature PRD for core analysis
├── strategy/
│   └── okrs.md                 → Q2 2026 OKRs
├── metrics/
│   └── framework.md            → Metrics hierarchy
└── sprints/
    └── current.md              → Sample filled sprint (Sprint 3)
```

## How to Use This Example

1. **Start with PRODUCT-CONTEXT.md** — Understand the product, user, and strategic direction
2. **Review ai-team.md** — See how technical agents and PM agents collaborate
3. **Read the PRD** — Concrete example of how to spec a feature in this product
4. **Study the OKRs** — How abstract strategic goals map to quarterly targets
5. **Check the sprint** — Real weekly planning with actual agents and deliverables
6. **Use as a template** — Copy these files into your own project and adapt

## The Product at a Glance

| Aspect | Details |
|---|---|
| **What it does** | Accepts .xlsx/.csv files, returns workbook analysis (sheet counts, dataset inference, row/column/missing-cell summaries, confidence scores, cleanup recommendations) |
| **Tech stack** | Python, FastAPI, Gradio, pandas, openpyxl, MLflow, pytest |
| **North Star** | Workbook analysis accuracy (confidence score reliability) |
| **Phase** | Build (actively shipping features, optimizing reliability) |
| **User** | Data analysts, ops teams who need quick workbook quality checks |
| **Agents** | 3 Codex agents (Analysis Pipeline, Deployment, Reliability) + 4 PM agents |

## Key Insight: Technical Agents + PM Agents

This platform has **two tiers of agents**:

**Tier 1: Technical Agents** (embedded in the codebase, production)
- **Agent 1 (Analysis Pipeline):** Workbook parsing, heuristics, MLflow logging — high reasoning
- **Agent 2 (Deployment):** FastAPI, Gradio UI, API tests — fast execution
- **Agent 3 (Reliability):** Logging middleware, drift detection, grading — fast execution

**Tier 2: PM Agents** (activate on-demand, drive strategy)
- **Research Lead:** Analyze user feedback, identify pain points
- **Strategy Advisor:** Prioritize work, evaluate trade-offs
- **Data Analyst:** Track metrics, evaluate experiments
- **PRD Writer:** Draft specs, user stories, acceptance criteria

The **PM orchestrator** (you, the solo PM) uses Tier 2 agents to set direction for Tier 1 agents.

## Who Should Read This

- **Builders adopting the AI Product OS** — See a real example, not templates
- **Solo PMs managing multi-agent products** — Understand how to structure teams
- **Teams moving from traditional PM to AI-driven processes** — Learn the transition
- **Researchers studying AI-human collaboration** — Reference implementation

## Questions?

This example assumes you've read the core AI Product OS docs:
- `00_foundations/principles.md` — Mindsets
- `00_foundations/glossary.md` — Terminology
- `07_ai_team/ai-team-roster.md` — Agent roles

Start there if any term or framework is unfamiliar.

---

**Version:** Q2 2026 (April–June)  
**Last updated:** 2026-04-13  
**Example status:** Active (reflects current product state)
