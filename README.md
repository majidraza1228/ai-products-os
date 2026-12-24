# AI Product OS: A Blueprint for Product Builders

> One path for taking a product from a real problem to something people use, with AI helping at every step.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## Who this is for

A **product builder** owns the whole path: choosing the problem, building the product, putting it in front of users, and deciding what to do with the results. You might be a product manager who wants to build, an engineer who wants to own the product, or a founder doing both.

You don't need a team. AI agents can draft, research, code and test. You set the direction, check the work and make the decisions.

---

## The builder path

```
1. FIND ──▶ 2. TEST ──▶ 3. BUILD ──▶ 4. LAUNCH ──▶ 5. MEASURE ──▶ 6. DECIDE
   ▲                                                                 │
   └──────────────── improve, change direction, or stop ◀────────────┘
```

| Stage | Question to answer | Start here | You're done when |
|---|---|---|---|
| **1. Find** | Whose problem is this, and is it real? | [User research](01_discovery/user-research-template.md) | You can name the user and the problem, with evidence from real people |
| **2. Test** | Will this idea solve it? | [Prototype guide](03_execution/build/prototype.md) | Real users have tried a prototype and you have decided to build, change or stop |
| **3. Build** | What is the smallest version worth shipping? | [PRD template](03_execution/PRD-template.md), then the [build guide](03_execution/build/README.md) | Every must-have acceptance criterion passes |
| **4. Launch** | Can real users reach it safely? | [Go-live guide](03_execution/build/go-live.md) | It is live, you can see errors and usage, and you can undo a bad release |
| **5. Measure** | Did it help? | [Metrics framework](04_data_and_feedback/metrics-framework.md) | You have compared real results with the target in your PRD |
| **6. Decide** | Improve it, change direction, or stop? | [Decision log](05_decision_making/decision-log-template.md) | The decision and the reason are written down |

Don't move on until the "done when" is true. If a stage gives you a bad answer, go back. Stopping a weak idea at stage 2 is a good result.

---

## Quick start

**1. Get the blueprint**

```bash
git clone https://github.com/majidraza1228/ai-products-os.git ~/ai-products-os
```

**2. Copy the five-page starter kit into your product's repo**

```bash
cp -r ~/ai-products-os/08_blueprint/product-os ~/your-project/product-os
```

**3. Fill in `product-os/PRODUCT-CONTEXT.md`.** This is the brief that you and your AI agents read first. Write `TBD` for anything you don't know yet.

**4. Find your stage in the table above and start there.** Use only the pages that the stage needs. Sprint plans, OKRs and other templates are [optional extras](08_blueprint/README.md#optional-extras).

For the full walkthrough, see the [developer guidelines](DEVELOPER-GUIDELINES.md). To have an AI agent do the setup, use the [setup prompts](06_ai_prompts_library/setup-agent.md).

---

## Your AI team

You stay responsible for the result. These roles help you get there, and each has a ready-to-use prompt in the [AI team roster](07_ai_team/ai-team-roster.md).

| Stage | AI roles that help | What stays with you |
|---|---|---|
| Find | Research Lead, Competitive Intel Analyst | Talking to users, choosing the problem |
| Test | Strategy Advisor | Watching people use the prototype, the go or stop call |
| Build | PRD Writer, QA & Edge Case Thinker, and your AI coding tool | Scope, reviewing changes, accepting the result |
| Launch | Comms & Stakeholder Writer | Approving the release |
| Measure | Data Analyst | Judging what the numbers mean |
| Decide | Strategy Advisor | The decision |

---

## What's in the repo

```
ai-products-os/
├── 00_foundations/          Principles, glossary, responsible AI
├── 01_discovery/            User research, interviews, competitors
├── 02_strategy/             Vision, OKRs, prioritization (RICE, ICE, Kano)
├── 03_execution/            PRD, sprint planning, launch checklist
│   └── build/               Prototype, build with AI, test AI quality, go live
├── 04_data_and_feedback/    Metrics and retrospectives
├── 05_decision_making/      Decision log, stakeholder alignment, weekly review
├── 06_ai_prompts_library/   Prompts for Claude, ChatGPT, Gemini, Copilot and Codex
├── 07_ai_team/              AI role definitions and prompts
├── 08_blueprint/            The five-page starter kit you copy, plus optional extras
└── examples/                A filled-in project, plus company case studies
```

**Useful when you need more depth:** [prioritization frameworks](02_strategy/prioritization-frameworks/), [OKRs](02_strategy/okrs.md), [sprint planning](03_execution/sprint-planning.md), [full launch checklist](03_execution/launch-checklist.md) and [weekly review](05_decision_making/weekly-review.md).

**See it filled in:** the [data analysis platform example](examples/multiagent-dataanalysis/README-OVERLAY.md) shows a completed brief, PRD, metrics and sprint plan.

---

## What this blueprint believes

- **Evidence before code.** Talk to users before you build for them.
- **Small and live beats big and planned.** Ship the smallest version that solves the problem.
- **AI does the volume, you make the calls.** Check what AI produces before you rely on it.
- **A launch is a question.** The answer is in what users do next.

More in the [core principles](00_foundations/principles.md) and [responsible AI guide](00_foundations/responsible-ai.md).

---

## Contributing

Pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You can share and adapt it, including commercially, if you give credit.

---

*Inspired by [Hannah Stulberg's Team OS concept](https://github.com/in-the-weeds-hannah-stulberg/team-os-example-repo), a shared knowledge base that gives a team and its AI tools the same context.*
