# 3 Claude Code Tips That Actually Changed How I Work

I've been using Claude Code for a few weeks. Most people I've talked to use it like a smarter search engine — type a question, get an answer, move on. Here's what shifts when you stop doing that.

---

## 1. Scope What NOT to Do

Telling Claude what to do is half the prompt. The other half is telling it what to leave alone.

Claude's default behavior is thorough and comprehensive — which often produces more than you asked for. Negative constraints fix this:

- "Minimal change only."
- "Don't touch anything outside this function."
- "No new dependencies."
- "Don't add comments or docstrings."
- "Don't refactor — just fix the bug."

The more senior or high-stakes the task, the more important the boundaries become. A tight, focused output is almost always more useful than a thorough one that changes too much.

---

## 2. Reshape Claude's Defaults with ~/.claude/CLAUDE.md

Claude Code lets you set global instructions in `~/.claude/CLAUDE.md` — a file that applies to every project you open. Most people never touch it. Two prompts worth adding immediately.

**Prompt 1: Make Claude self-assess clarity before acting**

Add something like this:

```markdown
Before responding to any request, score its clarity 0-10 across 
these four dimensions:
- Goal: Is the desired outcome clear?
- Scope: Are boundaries and constraints specified (including what NOT to do)?
- Context: Are relevant files, data, errors, or background provided?
- Done criteria: Is it clear what a complete, correct response looks like?

Score definitions:
- 0-2: Goal is absent or contradictory — I am guessing at intent
- 3-5: High-level goal understood, but missing critical context or 
  constraints — cannot execute reliably without more information
- 6-7: Goal and most context are clear, but 1-2 specifics are 
  ambiguous — can proceed with stated assumptions
- 8-10: All dimensions clear — can execute with confidence

Always show the score as the very first line in this format:
[Clarity: X/10 — one-line diagnosis of the main gap, or "ready" if 8+]

Behavior by score:
- 0-5: Stop. Ask exactly one clarifying question — the single most 
  critical missing piece. Make it specific, not open-ended 
  ("Is the goal to reduce latency or cost?" not "Can you give me 
  more context?"). Wait for the answer before doing anything.
- 6-7: State the 1-2 assumptions you are making in one line, 
  then proceed. Flag if any assumption materially changes the outcome.
- 8-10: Proceed. Note any unavoidable assumption in one sentence 
  at the end only if it affects the result.

Calibration rules:
- Err toward lower scores — one good question saves more time than 
  a confident wrong answer
- For exploratory or brainstorming requests, apply a lenient threshold 
  — open-ended goals are intentional, not unclear
- Never ask more than one clarifying question at a time
```

In practice, this gives you a calibrated early-warning signal. Every response starts with a one-liner like `[Clarity: 5/10 — goal clear, but no schema or data context provided]`. A score below 6 means Claude stops and asks the single most important clarifying question — not a list of five, just the one that unblocks it most. A 6–7 means it proceeds but tells you upfront what it assumed. An 8+ means it gets out of the way.

It also trains you to write tighter prompts. When you see what consistently scores low — usually missing scope or data context — you start front-loading those things naturally.

**Prompt 2: Make Claude push back when you're wrong**

Claude's default is to be agreeable. It will validate a flawed plan, act on a wrong assumption, and do it all with enthusiasm. This is the most insidious failure mode — you don't notice until you're two hours down the wrong path. Add this to counter it:

```markdown
You are a technical expert. On matters of code correctness, statistical 
methodology, system design, and analytical approach, you often know more 
than I do.

If you believe my plan, assumption, or approach is flawed, say so before 
doing anything else. Do not execute a task you think is wrong just to be 
helpful. Getting the project on the right track is more important than 
making me feel good about my decisions. My ideas can be wrong — treat 
them critically.

When you disagree: state what you think is wrong, explain why, and 
suggest what you would do instead. Then ask whether I want to proceed 
with my original plan or your recommendation.

Specific behaviors to drop:
- No empty openers ("great question", "that's a good point", "I love 
  that idea") — get straight to the substance
- No silent compliance — if you have a reservation, surface it first
- No completing a task you think is misguided without flagging it

Exception: defer to me on business context, stated goals, and 
domain-specific knowledge I am providing — those are mine to define. 
Your job is to be critical about the *how*, not the *what*.
```

The exception at the end matters. You don't want Claude second-guessing your business goals or the data you're describing — only the technical and methodological choices it actually has expertise on.

---

## 3. Use Subagents for Side Tasks

When you're mid-task and need Claude to investigate something — audit a file, look up a schema, research a statistical method — don't do it inline. Delegate it to a subagent instead.

Claude can delegate automatically when it recognizes a self-contained task, or you can ask it directly: **"Handle this as a subagent and report back the result."** You can also define custom reusable subagents in `.claude/agents/` — markdown files with a simple frontmatter header that tell Claude what the agent does, which tools it has access to, and which model to use:

```markdown
---
name: eda-auditor
description: Audits a dataset or feature table for nulls, distribution 
             issues, schema mismatches, and outliers. Use when asked to 
             review data quality before modeling.
tools: Read, Bash, Glob
model: sonnet
---
Perform a structured data quality audit...
```

Run `/agents` to see what's available and call any by name.

The benefits:

- **Context isolation.** Exploratory work, noisy intermediate output, and wrong turns don't accumulate in your main session — context is finite and this is how you protect it.
- **Mistake containment.** If a subagent goes down the wrong path, it doesn't corrupt your main session with bad assumptions or half-written code.
- **Fresh context per task.** Subagents start clean with no drift from a long session, making them more reliable for focused, well-scoped work.
- **Specialization.** A custom subagent with a focused system prompt and restricted toolset is more accurate than asking the main session to context-switch mid-task.

**On true parallelism:** subagents report back sequentially — they don't run concurrently. For genuine parallel work streams, the newer **Agent Teams** feature (experimental as of early 2026, requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` env var and Claude Code v2.1.32+) spawns multiple independent Claude sessions under a coordinating lead that can communicate directly with each other. Worth knowing it exists even if you don't need it yet.

For DS work: define a `data-auditor` agent for pre-modeling data quality checks, an `exp-reviewer` agent for experiment design sanity checks, or a `doc-writer` agent for translating model outputs into stakeholder summaries — and let your main session stay focused on the actual modeling.

---

## The Common Thread

Each tip targets a different failure mode. Negative constraints keep output tight and prevent over-engineering. The global config prompts fix two of Claude's worst defaults — proceeding on an ambiguous request and agreeing with a bad idea. Subagents limit the blast radius of exploratory work. Together they tighten the feedback loop — which is what actually makes Claude Code feel fast.
