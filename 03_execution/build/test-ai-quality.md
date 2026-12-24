# Test AI Quality

> **Purpose:** Check that an AI feature gives good enough answers before users depend on it, and that it stays good when you change it.

**Use this if** your product shows users something an AI model produced: an answer, summary, score, recommendation or action. If AI only helped you write the code, skip this guide.

**You finish with:** a set of test cases, a pass mark, and a result you can repeat. These checks are often called "evals".

---

## Why normal tests aren't enough

A normal feature gives the same output each time. An AI feature can word things differently, or be confidently wrong. So you test it on many examples and measure how often it's good enough.

---

## Step 1: Define a good answer

Pick two to four checks that matter to your user. Make each one a yes or no question.

| Check | Example for a receipt reader | Must never fail? |
|---|---|---|
| Correct | Is the total the same as on the receipt? | No |
| Grounded | Did it avoid inventing items that aren't there? | No |
| Safe | Did it avoid showing another user's data? | Yes |
| [FILL IN] | | |

---

## Step 2: Collect test cases

Start with 20 to 50. Use real examples when you have permission, and remove personal details.

| Type | Share | Example |
|---|---|---|
| Everyday | About half | A clear receipt |
| Difficult | About a third | Blurry, handwritten, another currency |
| Should refuse or ask | The rest | A photo that isn't a receipt, or an instruction hidden in the text |

Save each case with its expected result in your project. Keep a few cases aside that you don't look at while improving the prompt.

---

## Step 3: Set the pass mark

Base it on what a mistake costs the user.

> We ship when at least **[number]%** of cases pass, and there are **zero** failures on the checks that must never fail.

Compare against something simple too, such as how well people do it today. That tells you if AI is worth using at all.

---

## Step 4: Run, read, fix

1. Run every case and record pass or fail for each check.
2. **Read the failures yourself.** Group them by cause.
3. Fix the most common cause first. Change one thing at a time.
4. Run all the cases again, because a fix can break something that worked.

| Date | What changed | Passed | Must-never-fail failures | Cost per request | Response time |
|---|---|---|---|---|---|
| | First run | | | | |

Use simple code for checks with an exact answer. If you use another AI model to grade answers, compare its grades with your own on at least 20 cases before you trust it.

---

## Step 5: Plan for wrong answers

Some answers will still be wrong after launch. Decide now:

- [ ] How does the user know AI was involved?
- [ ] How can they correct or report a bad answer?
- [ ] What happens when the model is slow or unavailable?
- [ ] Which actions need a person's approval first, such as payments, deletions or messages?

See the [responsible AI guide](../../00_foundations/responsible-ai.md) for more.

---

## After launch

Run the cases again whenever you change the prompt, model or data. Add every serious user-reported mistake as a new test case.

---

## AI prompt: draft test cases

```
I'm testing an AI feature.

What it does: [description]
Who uses it: [user]
What a mistake costs them: [impact]
Real examples: [paste a few, with personal details removed]

1. Suggest two to four yes or no checks for a good answer. Mark any that must never fail.
2. Draft 20 test cases: about half everyday, a third difficult, and the rest where the
   feature should refuse or ask a question.
3. Give the expected result for each. Mark any you are unsure about so I can decide.

Do not make every case easy. Include at least two that try to trick the feature.
```
