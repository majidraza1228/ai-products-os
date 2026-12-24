# Prototype Guide

> **Purpose:** Find out whether your idea solves the problem before you spend time building it properly. A prototype is a question, not a first version.

**You need:** a named user and a real problem from [user research](../../01_discovery/user-research-template.md).
**You finish with:** a written decision to build, change or stop.

---

## Step 1: Name the riskiest assumption

Every idea depends on things you haven't proved. Find the one that would sink the idea if it's wrong.

| Type | The question | Example |
|---|---|---|
| **Value** | Do people want this enough to change what they do? | "Freelancers will log expenses daily if it takes 10 seconds" |
| **Usability** | Can people work out how to use it? | "Users will understand the match score without help" |
| **Feasibility** | Can it be built well enough? | "AI can read a photographed receipt reliably" |

**Our riskiest assumption:** [FILL IN]

---

## Step 2: Choose the cheapest test

| To test | Build | Leave out |
|---|---|---|
| Value | A landing page, or do the job by hand for a few users | Any real software |
| Usability | A clickable mock-up with sample data | Accounts, database, real integrations |
| Feasibility | A small script or prompt run on real inputs | The user interface |

Aim for days, not weeks. If it's taking longer, test a smaller question.

---

## Step 3: Set the pass mark first

Write this down before anyone sees the prototype, so you can't move the goal later.

> We will build this if **[number] of [number]** people **[do something you can observe]**.

Example: "We will build this if 4 of 5 freelancers log a receipt without help and ask when they can have it."

---

## Step 4: Put it in front of people

Five people from your target group is a practical start. Friends who aren't the target user don't count.

1. Give them a task, not a tour: "You just paid for lunch with a client. Record it."
2. Stay quiet and watch. Note where they stop, guess or give up.
3. Ask what they do about this problem today.
4. Ask for something real: a sign-up, a next session, or a pre-order.

Trust what people do more than what they say. "Looks great!" isn't evidence.

| Person | Completed the task? | Where they got stuck | What they committed to |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

---

## Step 5: Decide

| Result | Decision | Next step |
|---|---|---|
| Met the pass mark | **Build** | Write the [PRD](../PRD-template.md) using what you learned |
| Missed it, but you know why | **Change** | Adjust the idea and test again |
| Missed it, and people don't care | **Stop** | Go back to [user research](../../01_discovery/user-research-template.md) |

Record it in your project's decision log. Then set the prototype aside: its code was written to answer a question, so don't ship it without the checks in [Build with AI](build-with-ai.md).

---

## AI prompt: plan the prototype

```
I want to test a product idea before building it.

User: [who]
Problem: [what they struggle with, and the evidence]
Idea: [one or two sentences]

1. List the assumptions this idea depends on. Mark which one is riskiest and why.
2. Suggest the cheapest prototype that would test that assumption in a few days.
3. Say what to leave out.
4. Suggest a pass mark based on something I can observe people doing.
5. Write three tasks to give testers, without hinting at how to complete them.

Tell me if my evidence for the problem is too weak to start prototyping.
```

## AI prompt: build the prototype

```
Build a throwaway prototype to answer this question: [riskiest assumption].

The tester will try to: [task]
Show only the screens needed for that task.
Use made-up sample data. Do not add accounts, a database or real integrations.
Label anything that is faked, so I don't mistake it for working software.
```
