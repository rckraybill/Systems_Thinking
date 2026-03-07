# Three Experiments in Problem-Solving

*An informal overview of what I've been experimenting with*

---

## 1. Atomic Tasks

**The Core Idea**: Break work into single-purpose, verifiable units that reduce cognitive load.

Think of it like writing pure functions in code — one input, one output, no side effects. Instead of "Design a better onboarding flow" (too fuzzy), you do:
1. Define current onboarding steps
2. Identify 3 drop-off points
3. Hypothesize 1 improvement per drop-off
4. Evaluate each hypothesis

**Why it works:**
- **Cognitive Load Theory**: Your working memory (and LLM context windows) are limited. Atomic tasks reduce branching factors and unknowns
- **Faster Feedback Loops**: Small tasks give you quick wins and course corrections
- **Binary Success**: "List 3 alternatives" beats "make this better" — you know when you're done

**Practical Rules:**
- **Single Verb Rule**: If your task has multiple verbs, it's not atomic
- **Separate Modes**: Never mix exploration + evaluation + execution in one step
- **Clear Input/Output**: Can you write "Input → Process → Output" in one line? If not, scope smaller

**The Payoff**: In AI workflows especially, this prevents that thing where Claude goes off the rails in message 12. Each atomic task is a checkpoint.

**Tradeoffs**
- Sometimes multiple tasks would be done better in the *same context window*.
	- Then what do you do? Give feedback to the next task somewhere? That's the same as context window.

---

## 2. Ralph (Wiggum Methodology)

**The Core Idea**: A loop-based autonomous agent pattern where AI does *one small task at a time* in a *fresh context*, with state stored in files, not in chat history.

Picture a bash script that runs this loop:
```
while not done:
  1. Read plan.md (task list)
  2. Do ONE task
  3. Verify success (pass/fail criteria)
  4. Commit result
  5. Exit and restart fresh
```

**Why this is clever:**
- **No Context Bloat**: Long conversations degrade quality. Ralph resets every iteration
- **Persistent State in Artifacts**: Progress lives in Git + markdown files, not in LLM memory
- **Atomic Verification**: Each task has clear pass/fail criteria (e.g., "curl returns 200 OK")
- **Fail-Safe**: If stuck, the loop stops and asks for human intervention

**Real-World Pattern**: This emerged in 2025-2026 as a community-driven methodology for autonomous coding. It's basically "atomic tasks" operationalized into a programmatic workflow.

**Key Insight**: High performers will design *pipelines of cognition*, not just write good prompts. Ralph is treating AI like microservices.

---

## 3. MECE (Mutually Exclusive, Collectively Exhaustive)

**The Core Idea**: When decomposing a problem, subtasks should:
- **Not overlap** (Mutually Exclusive)
- **Cover everything** (Collectively Exhaustive)

This prevents double-thinking and blind spots.

**Example:**
❌ Bad breakdown of "Improve app performance":
- Make it faster
- Reduce latency
- Optimize code
*(These overlap heavily)*

✅ MECE breakdown:
- Database query optimization
- Frontend bundle size reduction
- API response time improvements
- Caching strategy
*(Each distinct, together they cover the space)*

**Why it matters:**
- Forces you to *think in systems* — what are the true, non-overlapping levers?
- Reveals gaps — if your subtasks don't feel complete, you're missing something
- Pairs beautifully with atomic tasks — MECE gives you the structure, atomicity makes each piece executable

**Consulting Origins**: This comes from McKinsey-style problem-solving. It's how consultants avoid spinning wheels on fuzzy problems.

---

## How They Fit Together

These three aren't separate — they're a stack:

1. **MECE** helps you decompose the problem space cleanly
2. **Atomic Tasks** make each piece executable and verifiable
3. **Ralph** automates the execution loop with fresh context per task

Together, they form a **cognitive operating system** for complex work — whether you're debugging code, designing systems, or writing strategy docs.

---

## The Meta-Pattern

What I'm really experimenting with is this:

> The future of high-leverage work isn't "who writes the best prompt?" — it's "who architects the best pipeline of thinking?"

Scoping becomes the skill. Breaking problems into tight feedback loops becomes the craft.

And these three experiments are all pointing at the same thing:
- Reduce entropy per step
- Make success objective
- Iterate fast with clean state

That's it. That's the whole game.
