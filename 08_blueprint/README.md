# Starter Kit

> Five short pages to copy into your product's repo. They give you and your AI agents the same picture of what you're building and why.

---

## Set it up

```bash
cp -r ~/ai-products-os/08_blueprint/product-os ~/your-project/product-os
```

Fill in `PRODUCT-CONTEXT.md` first. Fill in the other pages when you reach that stage.

| Page | What it's for | Stage |
|---|---|---|
| [`PRODUCT-CONTEXT.md`](product-os/PRODUCT-CONTEXT.md) | The brief: user, problem, goal | Find, then keep it current |
| [`prd/TEMPLATE.md`](product-os/prd/TEMPLATE.md) | What to build, and how you'll know it works | Build (one copy per feature) |
| [`launches/checklist.md`](product-os/launches/checklist.md) | What must be true before and after launch | Launch |
| [`metrics/dashboard.md`](product-os/metrics/dashboard.md) | Whether it's working | Measure |
| [`decisions/log.md`](product-os/decisions/log.md) | What you decided, and why | Every stage |

For the Test stage, use the [prototype guide](../03_execution/build/prototype.md) and record the result in the decision log. The stages come from the [builder path](../README.md#the-builder-path).

---

## Tell your AI agents about it

Add this to your project's `CLAUDE.md` or `AGENTS.md`:

```markdown
## Product Layer

This project uses AI Product OS. Templates live at `~/ai-products-os/`.
Filled-in product files live in `product-os/` in this repo.

- Product brief:  product-os/PRODUCT-CONTEXT.md   ← read this first
- PRDs:           product-os/prd/
- Launch:         product-os/launches/checklist.md
- Metrics:        product-os/metrics/dashboard.md
- Decisions:      product-os/decisions/log.md

Templates (do not edit): ~/ai-products-os/
```

---

## Optional extras

Add one of these only when you feel the need for it. Copy it to the same place inside your `product-os/` folder.

| When you need to... | Add |
|---|---|
| Plan work in two-week cycles | [`sprints/`](extras/sprints/) |
| Set goals for a quarter | [`strategy/okrs.md`](extras/strategy/okrs.md) |
| Describe the long-term direction | [`strategy/vision.md`](extras/strategy/vision.md) |
| Track competitors | [`strategy/competitive-analysis.md`](extras/strategy/competitive-analysis.md) |
| Define more metrics in detail | [`metrics/framework.md`](extras/metrics/framework.md) |
| Run a weekly review | [`decisions/weekly-review.md`](extras/decisions/weekly-review.md) |
| Look back on a cycle | [`retros/`](extras/retros/) |
| Give AI agents set roles | [`ai-team.md`](extras/ai-team.md) |

For example, to add sprint planning:

```bash
cp -r ~/ai-products-os/08_blueprint/extras/sprints ~/your-project/product-os/
```

The extras sometimes mention each other. If a file points to one you haven't copied, skip that part.

For longer versions of the core pages, see the full [PRD template](../03_execution/PRD-template.md), [launch checklist](../03_execution/launch-checklist.md), [metrics framework](../04_data_and_feedback/metrics-framework.md) and [decision log](../05_decision_making/decision-log-template.md).

---

## Already using the older, longer kit?

You don't need to change anything. The five core pages have the same names and locations as before, so your existing files and links keep working.
