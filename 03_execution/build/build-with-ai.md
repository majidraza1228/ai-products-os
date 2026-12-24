# Build with AI

> **Purpose:** Turn a PRD into working software in small steps, using AI to write the code while you stay in control of what gets built.

**You need:** a [PRD](../PRD-template.md) with acceptance criteria.
**You finish with:** a first version where every "Must" criterion passes.

---

## Step 1: Give the AI the right context

AI tools build the wrong thing when they don't know the product. Before you ask for code, make sure your project has:

- `product-os/PRODUCT-CONTEXT.md`: what the product is and who it's for
- `product-os/prd/[feature].md`: what to build, and what not to build
- An instructions file your tool reads, such as `CLAUDE.md` or `AGENTS.md`: how to run the project, how to test it, and rules to follow

Put the project in version control before the first change, so you can always go back.

---

## Step 2: Cut the work into thin slices

Each slice should be something a user could notice, small enough to review in one sitting.

| Instead of | Build |
|---|---|
| "Build the database" | "A user can save one expense and see it again after a refresh" |
| "Build the whole dashboard" | "A user can see this month's total" |

Build the slice that carries the most value or risk first.

| # | Slice | PRD criterion it meets | Status |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

---

## Step 3: Repeat this loop for each slice

1. **Plan.** Ask the AI for its plan before it writes code. Correct the plan; that's cheaper than correcting code.
2. **Test.** Turn the acceptance criteria into tests, and check that they fail before the feature exists.
3. **Build.** Let the AI write the smallest change that makes the tests pass.
4. **Check.** Run the tests, then use the feature yourself as a user would.
5. **Review.** Read what changed. Ask for an explanation of anything you don't understand.
6. **Save.** Commit the slice with a clear message, then start the next one.

If the AI fails at the same fix two or three times, stop. Go back to the last working version and make the slice smaller or the instructions clearer.

---

## Step 4: Check what AI often gets wrong

- [ ] **Secrets:** no passwords or API keys in the code or its history
- [ ] **Access:** a user can't see or change another user's data. Test it with two accounts
- [ ] **Bad input:** empty, very long and unexpected values are handled
- [ ] **Failures:** the user sees a helpful message when something breaks
- [ ] **Tests:** none were removed, skipped or loosened to get a pass
- [ ] **Packages:** every added package is real, maintained and needed
- [ ] **Scope:** nothing was added that the PRD didn't ask for

If the product handles payments, health data or other sensitive information, have an experienced engineer review it before launch.

---

## Step 5: Protect the scope

New ideas will come up while you build. Write them in a "later" list and keep going. Change the PRD only when you learn something that affects the main success metric, and note why in the decision log.

---

## AI prompt: slice the PRD

```
Read product-os/PRODUCT-CONTEXT.md and product-os/prd/[feature].md.

Split the "Must" stories into thin slices. Each slice must:
- let a user do something they couldn't do before
- be small enough to review in one sitting
- name the acceptance criteria it meets

Put the riskiest or most valuable slice first. List any criterion that is too vague
to test, and any that no slice covers. Do not write code yet.
```

## AI prompt: build one slice

```
Build only this slice: [slice].
It must meet these acceptance criteria: [criteria].

1. Show me your plan and the files you expect to change. Wait for my approval.
2. Write tests for the criteria and show that they fail.
3. Make the smallest change that passes them.
4. Run all the tests and show me the result.

Do not remove or weaken existing tests. Do not add features outside this slice.
If a criterion is unclear, ask me.
```

## AI prompt: independent review

Run this in a new session, so the reviewer isn't defending its own work.

```
Review this change against product-os/prd/[feature].md. You did not write it.

For each acceptance criterion, say whether it is met and point to the evidence.
Then look for: security problems, data one user could see that belongs to another,
unhandled errors, weakened tests, and anything the PRD did not ask for.

List problems by severity, with the file and line. If you could not check something, say so.
```
