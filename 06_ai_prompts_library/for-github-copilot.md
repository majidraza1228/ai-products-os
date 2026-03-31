# AI Prompts Library — GitHub Copilot

GitHub Copilot is no longer just for engineers. With **Copilot Chat** in VS Code, GitHub.com, and GitHub Copilot Workspace, PMs can use it to explore codebases, write specs, review PRs, and work alongside engineering teams directly in their dev environment.

This library is organized for PMs who work in or alongside GitHub — not just developers.

---

## Setting Up: How PMs Use GitHub Copilot

**Where to access Copilot as a PM:**
- **GitHub.com Copilot Chat** — Ask questions about any repo, PR, or issue directly in the browser
- **VS Code Copilot Chat** — If you're in the codebase with engineers
- **GitHub Copilot Workspace** (beta) — Describe a task in natural language; Copilot plans and implements it across files
- **GitHub Mobile** — Review PRs and ask Copilot questions on the go

**How to open Copilot Chat on GitHub.com:**
Press `.` on any repo to open VS Code in browser, then open the Copilot Chat panel.

---

## Understanding Your Codebase (No Coding Required)

### Understand What a Feature Does
```
@workspace Explain what the [feature name] does in plain English.
Focus on:
- What user problem it solves
- How data flows through it
- What external services or APIs it depends on
- Any known limitations or tech debt comments in the code
```

### Map a User Flow Through the Code
```
@workspace Trace the user journey for [specific action — e.g., "a user submitting a payment"].
Show me:
1. Where the flow starts (frontend trigger)
2. What happens in the backend
3. Where data is stored or sent
4. Where errors are handled (or not)
Write this as a numbered list a non-engineer can follow.
```

### Explain a Pull Request
```
Summarize this pull request for a non-technical product manager:
- What is being changed and why?
- What user-facing behavior will change?
- What is the risk if something goes wrong?
- Is there anything missing (tests, docs, edge cases)?
```

### Find Where a Feature Lives
```
@workspace Where in the codebase does [feature name] live?
List the key files and give a one-sentence description of what each file does.
```

---

## Writing Better Specs (In GitHub)

### Draft a GitHub Issue from a User Story
```
Convert this user story into a well-structured GitHub Issue:

User story: As a [user], I want to [action] so that [outcome].

The issue should include:
- Title (clear and actionable)
- Problem description (2-3 sentences)
- Acceptance criteria (bullet list, testable)
- Out of scope (what this issue does NOT include)
- Open questions for the team
- Suggested labels: [bug / enhancement / research / chore]
```

### Write a Feature Spec as a GitHub Discussion
```
I want to propose [feature] to the engineering team via a GitHub Discussion.

Feature: [describe it]
User problem: [describe it]
Proposed approach: [rough idea]
Success metric: [how we'll know it worked]

Write a GitHub Discussion post that:
- Is skimmable (use headers and bullet points)
- Leads with the user problem, not the solution
- Invites engineering input on approach and feasibility
- Includes 3 open questions for the team to weigh in on
```

### Refine Acceptance Criteria
```
Here are my draft acceptance criteria for [feature]:
[Paste criteria]

Review them as a QA engineer would. For each criterion:
- Is it testable? If not, rewrite it so it is.
- Is it complete? Flag any edge cases I've missed.
- Is it ambiguous? Clarify the language.

Then add 2-3 criteria I may have overlooked.
```

---

## PR Reviews (PM Perspective)

### Review a PR for User Impact
```
Review this PR from a product manager's perspective:
[Paste PR description or diff summary]

I don't need a code review — I need to understand:
1. What will users experience differently after this merges?
2. Are there any user-facing risks or edge cases not addressed?
3. Does the implementation match the original spec/issue?
4. Is there anything missing before this is production-ready?
```

### Write a PR Description Template
```
Help me write a PR description template for my team that includes:
- What changed (and why)
- Link to the issue or spec
- How to test this change
- Screenshots or recordings (if UI change)
- Rollback plan if something goes wrong
- Checklist: tests written, docs updated, analytics instrumented

Format it as a Markdown template the team can copy-paste.
```

---

## Release & Documentation

### Write Release Notes
```
Here is a list of what shipped in this release:
[Paste merged PR titles or descriptions]

Write release notes in two formats:
1. Technical (for the internal changelog / GitHub Release): detailed, precise
2. User-facing (for the product changelog or email): plain English, benefit-forward, no jargon

Keep each version under 150 words.
```

### Generate a README Section for a Feature
```
Write a README section for the [feature name] feature.

Include:
- What it does (2-3 sentences)
- Who it's for
- How to use it (step-by-step)
- Configuration options (if any)
- Known limitations

Write for a technical user who is new to this feature.
```

---

## Using Copilot Workspace as a PM

Copilot Workspace lets you describe a task in plain English and Copilot plans the implementation across files. PMs can use this to:

**Prototype a spec into a working plan:**
```
I want to add [feature] to this codebase.

User story: As a [user], I want to [action] so that [outcome].

Create an implementation plan that:
1. Lists the files that need to change
2. Describes what changes in each file
3. Identifies any new files to create
4. Flags any dependencies or API changes needed

Do not write the code yet — just the plan for engineering review.
```

**Create a ticket from a bug report:**
```
A user reported: "[paste bug report]"

Based on the codebase, help me:
1. Identify the likely root cause
2. Write a clear bug report with steps to reproduce
3. Draft an acceptance criterion for the fix
4. Estimate the scope of change needed (small / medium / large)
```

---

## Copilot for PM Productivity Hacks

### Summarize a Long Issue Thread
```
Summarize this GitHub issue thread for me:
[Paste comments]

Give me:
- The core problem being discussed
- Key decisions or agreements reached
- Open questions still unresolved
- Recommended next action
Keep it under 150 words.
```

### Generate a Milestone Plan
```
I need to plan a GitHub Milestone for [goal].

Timeframe: [weeks/months]
Team size: [N engineers, N designers]
Key deliverables: [list]

Generate a milestone with:
- Milestone title and description
- 5-10 issues to create (with suggested labels and assignee roles)
- Dependencies between issues flagged
- A suggested sequence/order of work
```
