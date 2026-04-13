# 5 Claude Code Tips That Actually Changed How I Work

I've been using Claude Code for a few weeks. Most people I've talked to use it like a smarter search engine — type a question, get an answer, move on. Here's what shifts when you stop doing that.

---

## 1. CLAUDE.md — Give Claude Permanent Project Memory

Drop a file called `CLAUDE.md` at the root of any repo. Claude reads it automatically at the start of every session — no prompt needed.

This is where you stop re-explaining yourself. Put in your stack, your conventions, the decisions you've already made. But the real value isn't the obvious stuff like "we use Python 3.11." It's the judgment calls:

> "Prefer Presto over Spark for queries under 100M rows."
> "All experiments must define a randomization unit before touching metrics."
> "Don't suggest adding new dependencies without flagging it."

For data scientists: metric definitions, data warehouse conventions, experiment standards. For engineers: architecture decisions, forbidden patterns, PR checklist items. One file, every session, no repetition.

One underrated habit: treat it as a living document. Whenever Claude makes the same mistake twice, add it. A line like "never suggest dropping nulls without checking if null means a real user state" encodes a judgment call that would otherwise cost you a correction every single session. Also worth keeping a `next_steps.md` in the same repo — Claude will reference it and stay oriented toward where the project is actually going, not just where it is now.

---

## 2. ~/.claude/CLAUDE.md — Your Global Personal Preferences

Same idea, but at your home directory. This one applies across *every* project you open, not just one repo.

This is where you encode who you are as an engineer or DS so Claude doesn't start from zero each time:

> "Keep responses concise. No bullet points unless I ask."
> "Always explain your reasoning before making a change."
> "I'm a data scientist — default to pandas and scipy, not custom implementations."

Think of it as a standing brief you'd give a new teammate on day one. Write it once, benefit from it indefinitely.

---

## 3. Plan Before You Execute

Before Claude writes a single line, ask it to tell you what it's going to do.

Add this to any complex request: **"Before doing anything, outline your approach."** Or use Claude Code's built-in `/plan` mode, which explicitly prevents Claude from making changes until you approve the plan.

Why this matters: Claude's default is to be helpful immediately, which means it will start executing the moment it has enough to go on. That's fine for simple tasks. For anything with multiple valid approaches — a refactor, an experiment design, a pipeline change — catching misalignment at the plan stage is far cheaper than unwinding a full implementation.

---

## 4. Scope What NOT to Do

Telling Claude what to do is half the prompt. The other half is telling it what to leave alone.

Claude's default behavior is thorough and comprehensive — which often produces more than you asked for. Negative constraints fix this:

- "Minimal change only."
- "Don't touch anything outside this function."
- "No new dependencies."
- "Don't add comments or docstrings."
- "Don't refactor — just fix the bug."

The more senior or high-stakes the task, the more important the boundaries become. A tight, focused output is almost always more useful than a thorough one that changes too much.

---

## 5. Skills — Reusable Workflows for Repeated Work

If you find yourself giving Claude the same type of task repeatedly, turn it into a skill. Create a folder at `.claude/commands/` in any repo and save a markdown file describing the task — each file becomes a named skill you invoke with `/skill-name`.

A file at `.claude/commands/exp-design.md` becomes `/exp-design`. A file at `.claude/commands/eda-report.md` becomes `/eda-report`.

The markdown file isn't just a prompt — it's a full workflow definition. Describe the goal, the expected inputs, the output format, and any constraints. For DS teams: an EDA report template, an experiment design skeleton, a model evaluation checklist. For engineering teams: a code review checklist, a deploy runbook, an API design review.

The skill compounds over time. The first version gets you 70% of the way. Each time you use it and notice something off, update the file. After a few iterations it reliably produces output you'd actually send. And when you commit `.claude/commands/` to your repo, the whole team gets it — your best workflows become team infrastructure, not personal tribal knowledge.

---

## The Common Thread

The highest-leverage moves in Claude Code aren't about finding the perfect phrasing in the moment. They're about the upfront investment: a `CLAUDE.md` that carries your context, a global config that carries your preferences, and skills that carry your best workflows forward. Pair that with the discipline to plan before acting and constrain the output scope — and you spend a lot less time correcting Claude and a lot more time using what it produces.
