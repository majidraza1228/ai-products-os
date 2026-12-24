# Go-Live Guide

> **Purpose:** Get your product to real users safely, with a way to see problems and undo them.

**You need:** a finished build that passes the checks in the [build guide](README.md#when-the-build-is-done).
**You finish with:** a live link, working measurement and your first real users.

This is the short version for a small product. For a bigger release with a team, support or marketing, use the full [launch checklist](../launch-checklist.md) too.

---

## Step 1: Put it online

- [ ] Choose hosting that suits your stack and that you can afford if usage grows
- [ ] Keep test and live versions separate, with separate data
- [ ] Store passwords and API keys in the host's secret settings, not in the code
- [ ] Set spending limits or alerts on hosting and AI services
- [ ] Limit how often one user can call anything that costs you money
- [ ] Open the live link on a phone, and in a browser where you aren't signed in

---

## Step 2: Protect people's data

- [ ] Collect only what the product needs
- [ ] Tell users what you store, why, and which AI services receive it
- [ ] Give people a way to ask for their data to be deleted
- [ ] Back up the data, and restore it once to prove the backup works

Privacy rules depend on where your users are. Get advice if you handle health, financial or children's data.

---

## Step 3: Make sure you can see what happens

Set this up before launch. You can't measure what you didn't record.

| You need to know | How you'll know | Working? |
|---|---|---|
| Is it up? | An alert when the site stops responding | |
| Is it breaking? | Error reports with enough detail to fix them | |
| Are people using it? | An event when someone completes the main task | |
| Did it help? | The main success metric from your PRD | |
| What do users think? | A feedback link or an email address you read | |

Test each one: trigger an error, complete the main task, and check that both show up.

---

## Step 4: Practice undoing a release

- [ ] Write down how to return to the previous version
- [ ] Try it once before launch
- [ ] Check what happens to data created by the newer version

---

## Step 5: Open the door slowly

| Step | Who | Move on when |
|---|---|---|
| 1 | You, using the live version as a new user would | The main task works from start to finish |
| 2 | 5 to 10 people from your target group | They finish the main task, and nothing serious is broken |
| 3 | Everyone you want to reach | Errors and costs stay within limits you set |

Talk to the first group directly. You'll learn more from ten people you can speak to than from a hundred you can't.

---

## Step 6: Check in after a week

| Question | Target from the PRD | Actual |
|---|---|---|
| How many people tried it? | | |
| How many completed the main task? | | |
| How many came back? | | |
| What did they ask for or complain about most? | | |

Use real numbers, even when they're small. Then go to [Measure](../../04_data_and_feedback/metrics-framework.md) and [Decide](../../05_decision_making/decision-log-template.md): improve it, change direction, or stop.

---

## AI prompt: pre-launch check

```
Read product-os/PRODUCT-CONTEXT.md and product-os/prd/[feature].md, then look at this project.

I'm about to put it online for its first real users. Check for:
1. Secrets in the code or its history
2. Pages or data that someone could reach without permission
3. Anything one user could run repeatedly that costs me money
4. Errors that would not be reported to me
5. Missing measurement for the PRD's main success metric

For each problem, say how serious it is, where it is and how to fix it.
Say clearly what you could not check. Do not change anything yet.
```
