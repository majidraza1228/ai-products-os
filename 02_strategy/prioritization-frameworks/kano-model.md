# Kano Model

The Kano Model helps you understand *how* different features affect customer satisfaction — not just *how much*. It stops teams from pouring effort into features that won't move satisfaction and helps identify the ones that create delight.

**Best for:** Understanding which features are must-haves vs. differentiators; evaluating new feature ideas before committing engineering resources; post-discovery prioritization after user research.

---

## The Core Insight

Not all features create satisfaction the same way. The Kano Model identifies five categories:

| Category | Also Called | Description | Effect on Satisfaction |
|---|---|---|---|
| **Basic Needs** | Must-Haves / Threshold | Expected to be there. Users don't mention them — until they're missing. | Absence causes dissatisfaction; presence is neutral |
| **Performance** | Linear / One-Dimensional | More is better. Users explicitly ask for these. | Directly proportional to satisfaction |
| **Delighters** | Excitement / Attractive | Unexpected. Users didn't know they wanted it until they had it. | Absence is neutral; presence creates delight |
| **Indifferent** | — | Users don't care either way. | No effect on satisfaction |
| **Reverse** | — | Some users actively dislike this. More of it = more dissatisfied. | Inversely affects specific segments |

---

## Visualizing the Model

```
Satisfaction
     ↑
     │                          ● Delighters
     │                    ●
     │              ●  ●
     │         ●●
     │    ●●                 ● Performance
     │  ●●           ●
     │         ●●       ●●
─────┼──────────────────────────→ Feature Present / Absent
     │  ●●          ●●
     │      ●●   ●●
     │          ●●          ● Basic Needs
     ↓
Dissatisfaction
```

**Key insight:** Delighters and Basic Needs have an *asymmetric* relationship with satisfaction. A missing Basic Need hurts you more than a present Delighter helps you.

---

## How to Classify Features

Run a Kano survey. For each feature, ask users **two questions**:

1. **Functional:** "If this feature was present, how would you feel?"
2. **Dysfunctional:** "If this feature was absent, how would you feel?"

**Response options for each question:**
- I like it
- I expect it
- I'm neutral
- I can tolerate it
- I dislike it

**Classification matrix:**

| Dysfunctional → | Like | Expect | Neutral | Tolerate | Dislike |
|---|---|---|---|---|---|
| **Functional ↓ Like** | Questionable | Delighter | Delighter | Delighter | Performance |
| **Expect** | Reverse | Indifferent | Indifferent | Indifferent | Basic Need |
| **Neutral** | Reverse | Indifferent | Indifferent | Indifferent | Basic Need |
| **Tolerate** | Reverse | Indifferent | Indifferent | Indifferent | Basic Need |
| **Dislike** | Reverse | Reverse | Reverse | Reverse | Questionable |

---

## Kano Feature Assessment Template

Use this to classify and prioritize features in a workshop or planning session.

| Feature | Functional Response | Dysfunctional Response | Classification | Priority Action |
|---|---|---|---|---|
| [Feature 1] | | | | |
| [Feature 2] | | | | |
| [Feature 3] | | | | |

**Priority Actions by Classification:**

- **Basic Need** → Fix immediately if broken. Don't over-invest once it's "good enough."
- **Performance** → Invest proportionally to differentiation goals.
- **Delighter** → Prioritize 1–2 per cycle. These drive word-of-mouth.
- **Indifferent** → Deprioritize or cut. Don't build what users don't care about.
- **Reverse** → Audit who dislikes it. May be a segment mismatch.

---

## Important: Kano Categories Shift Over Time

Delighters become Performance features become Basic Needs over time. What wowed users in 2020 is expected in 2025.

**Example:**
- 2010: Mobile app for a bank → Delighter
- 2015: Mobile app for a bank → Performance
- 2020: Mobile app for a bank → Basic Need
- 2025: No mobile app → Instant deal-breaker

**PM Lesson:** Re-run Kano analysis annually. What you're over-investing in as a "differentiator" may already be table stakes.

---

## AI Prompt: Classify Your Feature Backlog

```
I want to use the Kano Model to classify my product's feature backlog.

My product: [describe product and user segment]
Stage: [early-stage / growth / mature]

Here is my backlog:
[List features with 1-line descriptions]

For each feature:
1. Classify it as Basic Need, Performance, Delighter, Indifferent, or Reverse
2. Explain your reasoning in 1-2 sentences
3. Flag any features that are likely already Basic Needs but may be assumed to be Delighters
4. Identify which 1-2 features have the highest potential to be Delighters for my specific user segment

Also note any features where classification likely differs significantly across user segments.
```

---

## AI Prompt: Identify Hidden Basic Needs

```
I'm doing discovery for [product name] targeting [user segment].

Common complaints and feedback I've received:
[Paste feedback or themes]

Using the Kano Model framework, help me identify:
1. Which of these represent unmet Basic Needs (things users expect but aren't getting)?
2. Which represent Performance gaps (things users want more of)?
3. Are there any signals of potential Delighters — things users mention as unexpected positives?

For each finding, suggest the minimum viable fix that would move users from dissatisfied to neutral on Basic Needs, so we can allocate remaining capacity to Performance and Delight features.
```

---

## When to Use Kano vs. Other Frameworks

| Situation | Best Framework |
|---|---|
| You have many items competing for a sprint | [RICE](RICE.md) |
| You're early-stage with limited data | [ICE](ICE.md) |
| You want to understand user *satisfaction* across features | **Kano** |
| You're deciding what to build in the next 6 months | Kano to classify, then RICE to score |

**The power move:** Use Kano to sort your backlog into categories, then use RICE to prioritize *within* the Performance and Delighter categories. Never let a Delighter displace an unmet Basic Need.

---

## Related Frameworks

- [`RICE.md`](RICE.md) — Quantitative scoring after Kano classification
- [`ICE.md`](ICE.md) — Faster, simpler alternative to RICE
- [`../product-vision-canvas.md`](../product-vision-canvas.md) — Aligning features to product vision
