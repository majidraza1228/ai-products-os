# AI Product Management OS

> A complete, forkable framework for Product Managers who want to embed AI into every layer of how they discover, strategize, execute, and learn.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

##  What Is an AI Product Management OS?

An AI Product OS is not a single tool — it's a **framework for running a product organization** where AI is embedded into how decisions are made, products are designed, and feedback is processed.

Think of it like this:

> Just as an operating system manages how everything runs on a computer, an **AI Product OS manages how a product team uses AI across everything it does**.

| Traditional Product Management | AI Product Management OS |
|---|---|
| Static features | Dynamic, evolving features |
| Manual decisions | AI-assisted decisions |
| Slow iteration cycles | Continuous improvement loops |
| One-size-fits-all | Personalized at scale |
| Intuition-driven | Data + AI driven |

---

## 🗺️ How the OS Works (The Flow)

```
Users interact with product
        ↓
   Data is collected
        ↓
  AI analyzes patterns
        ↓
Insights & actions generated
        ↓
 Product updates / personalizes
        ↓
    Cycle repeats ♻️
```

---

## 📁 Repository Structure

```
ai-product-management-os/
│
├── CLAUDE.md                ← AI agent context file (Team OS style)
├── 00_foundations/          ← Core concepts, principles, glossary, responsible AI
├── 01_discovery/            ← User research, interview prompts, competitive analysis
├── 02_strategy/             ← Vision canvas, OKRs, prioritization (RICE, ICE, Kano)
│   └── prioritization-frameworks/
├── 03_execution/            ← PRDs, sprint planning, launch checklist
├── 04_data_and_feedback/    ← Metrics framework, retrospectives
├── 05_decision_making/      ← Decision log, stakeholder alignment, weekly review
├── 06_ai_prompts_library/   ← Ready-to-use prompts for Claude, ChatGPT, Gemini
├── 07_ai_team/              ← AI agent role definitions — your virtual PM team
├── 08_blueprint/            ← Portable PM layer to drop into any project
└── examples/                ← Real-world adoption + filled blueprint examples
```

---

## ⚡ Quick Start

**1. Fork this repo** — click the Fork button in the top right.

**2. Start with the foundations:**
- Read [`00_foundations/what-is-ai-product-os.md`](00_foundations/what-is-ai-product-os.md)
- Review [`00_foundations/principles.md`](00_foundations/principles.md)

**3. Set up your AI team:**
- Define your AI agents → [`07_ai_team/ai-team-roster.md`](07_ai_team/ai-team-roster.md)
- Configure agent context → [`CLAUDE.md`](CLAUDE.md)

**4. Pick your current challenge and jump in:**
- Doing user research? → [`01_discovery/`](01_discovery/)
- Scoping competitors? → [`01_discovery/competitive-analysis.md`](01_discovery/competitive-analysis.md)
- Setting OKRs? → [`02_strategy/okrs.md`](02_strategy/okrs.md)
- Planning a sprint? → [`03_execution/sprint-planning.md`](03_execution/sprint-planning.md)
- Writing a PRD? → [`03_execution/PRD-template.md`](03_execution/PRD-template.md)
- Launching a feature? → [`03_execution/launch-checklist.md`](03_execution/launch-checklist.md)
- Running your weekly review? → [`05_decision_making/weekly-review.md`](05_decision_making/weekly-review.md)
- Need AI prompts? → [`06_ai_prompts_library/`](06_ai_prompts_library/)

**5. Adapt to your product** — every template is designed to be copy-paste ready and customizable.

---

## 🏢 Who Uses This Approach?

Companies operating with an AI Product OS don't just *use* AI — they **run through it**:

- **Spotify** — Processes 500B daily events for hyper-personalization; as of late 2025, AI handles feature development end-to-end
- **Netflix** — AI-driven recommendations that self-improve; PMs define reward signals, not just features
- **Amazon** — AI embedded in pricing, recommendations, and logistics simultaneously
- **Duolingo** — AI-first content generation; PMs act as curators and quality evaluators
- **Notion / Linear** — AI embedded into the core product workflow

See detailed breakdowns in the [`examples/`](examples/) folder.

---

## 🧩 Core Components of the AI Product OS

### 1. Data Foundation
Clean, structured, and accessible user behavior and feedback data. Without this, AI has nothing to learn from.

### 2. AI Intelligence Layer
ML models, LLMs, and recommendation systems that power predictions, automation, and personalization.

### 3. Continuous Learning Loop
AI learns from new data constantly. Products improve automatically or semi-automatically between release cycles.

### 4. AI-Assisted Decision Making
Product decisions backed by data patterns, not just intuition. AI suggests; humans judge.

### 5. Human + AI Collaboration
PMs, designers, and engineers work *with* AI. AI handles scale and speed. Humans handle strategy and ethics.

---

## 🤖 Solo PM + AI Team Model

This OS is designed for a **solo PM or founder** who runs a full product team through AI agents. Instead of hiring for each function, you define AI agents with clear roles, mandates, and prompts.

| Agent Role | What It Does | Key Template |
|---|---|---|
| Research Lead | Synthesizes user data into insights | `01_discovery/user-research-template.md` |
| Strategy Advisor | Challenges assumptions, pressure-tests bets | `02_strategy/okrs.md` |
| Data Analyst | Analyzes metrics, evaluates experiments | `04_data_and_feedback/metrics-framework.md` |
| PRD Writer | Drafts specs, user stories, acceptance criteria | `03_execution/PRD-template.md` |
| Competitive Intel | Monitors competitors, surfaces opportunities | `01_discovery/competitive-analysis.md` |
| Comms Writer | Drafts updates, announcements, stakeholder briefs | `05_decision_making/weekly-review.md` |
| QA Thinker | Finds edge cases, stress-tests specs | `03_execution/launch-checklist.md` |

See the full roster with activation prompts → [`07_ai_team/ai-team-roster.md`](07_ai_team/ai-team-roster.md)

---

## 🤝 Contributing

This is a community-built resource. PRs are welcome! Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting.

Ideas for contributions:
- New templates or frameworks
- Real-world adoption case studies
- AI prompts that work well in practice
- Translations

---

## 📄 License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You're free to share and adapt this material for any purpose, even commercially, as long as you give appropriate credit.

---

*Built for PMs who believe the future of product management is human + AI, not human vs. AI.*

*Inspired by [Hannah Stulberg's Team OS concept](https://github.com/in-the-weeds-hannah-stulberg/team-os-example-repo) — a shared knowledge base that makes your entire team context-rich and autonomous with AI.*
