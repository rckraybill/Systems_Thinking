# Context: Building

**Where you are:** Executing work, doing the actual tasks

**This is not a phase** - you can start here or return here at any time

---

## 🎯 When You're in This Context

You're building when:

- ✅ You're **doing actual work** (coding, writing, building, debugging)
- ✅ You're asking "How should I execute this task?"
- ✅ You're iterating: pick task → do task → verify → next task
- ✅ You're making progress on deliverables
- ✅ You're encountering and resolving blockers
- ✅ You have enough clarity to start (with or without detailed plan)

**Non-sequential entry points:**
- Simple bug with clear fix → Start here directly
- You've done this before → Start here (no planning needed)
- Mid-planning, realized you can just start → Jump here from Designing
- Exploratory work → Start here and learn as you go
- Boss says "just fix it" → Start here

---

## 🧭 What You're Trying to Answer

In building, you're answering:

**Task selection:**
- What should I do next?
- What's unblocked?
- What's highest priority?

**Execution:**
- How should I execute this task?
- Manual vs AI-assisted?
- What method works best? (Ralph, long context, pair programming)

**Verification (deductive thinking):**
- Is this task done?
- Does it meet criteria?
- Are tests passing?

**Learning:**
- What did I learn?
- What blockers emerged?
- Should I pivot?

**Progress:**
- What's the state of overall work?
- What's next?

---

## 🛠 Tools You'll Use

### Execution Methods ⭐

**[Execution Methods](../Method_Categories/Execution_Methods.md)**
- *Thinking type:* Deductive (applying frameworks/plans)
- *When:* Choosing how to do the work
- *Examples:* Ralph Loop, Long Context, Multi-Agent, ReAct, Manual, Pair Programming

**Execution method selection:**

| Context | Recommended Method |
|---------|-------------------|
| **Simple, familiar task** | Manual execution |
| **Complex, multi-step** | Long context AI assistance |
| **Repetitive, well-defined** | Ralph Loop (autonomous) |
| **Research + implementation** | ReAct (reason then act) |
| **Parallel workstreams** | Multi-agent |
| **High uncertainty** | Manual with AI assistance |

---

### Just-in-Time Decomposition

**[Structuring Methods](../Method_Categories/Structuring_Methods.md)**
- *Thinking type:* Analytical (breaking down)
- *When:* Task turns out bigger than expected, need to break down mid-execution
- *Examples:* Atomic task decomposition, MECE breakdown

---

### Mid-Execution Decisions

**[Decision Methods](../Method_Categories/Decision_Methods.md)**
- *Thinking type:* Convergent, Critical
- *When:* Hit a fork in the road, choosing between implementation approaches
- *Examples:* Reversibility assessment, multi-criteria decision, pre-mortem for risky changes

---

### Pattern Application

**[Problem-Solving Methods](../Method_Categories/Problem_Solving_Methods.md)**
- *Thinking type:* Varies by pattern
- *When:* Stuck on specific issue during execution
- *Examples:* Divide & Conquer, Brute Force→Optimize, Inversion (what could break?)

---

## 🔄 Typical Subflow (Optional, Not Mandatory)

Many people flow through building like this:

```
1. PICK TASK
   └─ What's next? What's unblocked? What's priority?

2. VERIFY UNDERSTANDING
   └─ What does "done" look like?
   └─ What are acceptance criteria?
   └─ What dependencies exist?

3. CHOOSE EXECUTION METHOD
   └─ Manual vs AI-assisted?
   └─ Ralph vs long context?
   └─ Solo vs collaborative?

4. EXECUTE
   └─ Do the work
   └─ Track progress
   └─ Resolve blockers

5. VERIFY (Deductive)
   └─ Does it meet criteria?
   └─ Are tests passing?
   └─ Is it complete?

6. COMMIT/CAPTURE
   └─ Save work
   └─ Log learnings
   └─ Update plan if needed

7. LOOP
   └─ Back to step 1 (pick next task)
```

**But you might:**
- Skip verification (small changes, low risk)
- Batch multiple tasks before committing
- Switch to Exploring (realized you don't understand problem)
- Switch to Designing (realized you need better structure)
- Work without a plan (exploratory work)

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on deductive thinking.**

---

## ✅ When You're Done Building

You're done when:

- ✅ All planned tasks completed and verified
- ✅ Deliverables meet acceptance criteria
- ✅ Tests pass (where applicable)
- ✅ Work is committed/saved/deployed
- ✅ Ready to share/document results

**Where you might go next:**
- **[Capturing](Capturing.md)** - Document and share results
- **[Designing](Designing.md)** - Plan fell apart, need to restructure
- **[Exploring](Exploring.md)** - Realized assumptions were wrong
- **More building** - More work to do

**Red flags you're not done:**
- ❌ "It mostly works" (no verification)
- ❌ "I'll fix that later" (incomplete tasks)
- ❌ "I think it's done" (uncertain verification)
- ❌ Work only in local environment (not committed)

---

## 🧠 Decision Lenses for Building

### 🟢 Patterns
- Recurring task types (setup → implement → test)
- Common workflows (branch → code → commit → PR)
- Reusable solutions (design patterns, code snippets)

### 🟡 Tensions
- Speed vs Quality (ship fast vs perfect)
- Manual vs Automated (hands-on vs tooling)
- Focus vs Context Switching (deep work vs responsive)
- Exploration vs Execution (learn more vs get it done)

### 🔵 Levers
- Execution method (Ralph, long context, manual)
- Task size (break down or batch together)
- Verification rigor (quick check vs comprehensive)
- Feedback loop speed (how fast can you validate?)

### 🔴 Smells
- Unclear done state (task "90% done" forever)
- Scope creep (task expanding mid-execution)
- Repeated blockers (same issue keeps coming up)
- Context thrashing (too many tasks at once)
- No verification (assuming it works without checking)
- Over-engineering (complexity beyond requirements)

### 🟣 Revisit Triggers
- Repeated failures (approach isn't working)
- New blockers (missed dependencies)
- Scope change (requirements shifted)
- Better approach discovered (should we pivot?)

---

## 📋 Key Concepts

### Atomic Tasks

Tasks should be:
- **Single-purpose** (one verb, one outcome)
- **Verifiable** (clear pass/fail criteria)
- **Time-bound** (< 1-2 hours ideally)
- **Independent** (minimal dependencies)

See [Atomic Task Theory](../_Reference/Atomic Task Theory.md).

---

### Verification Discipline

Every task should have clear verification:

**Good criteria:**
- ✅ "Tests pass for module X"
- ✅ "Document has all 7 sections from template"
- ✅ "Function returns expected output for 3 test cases"
- ✅ "PR approved and merged"

**Bad criteria:**
- ❌ "Code looks good"
- ❌ "Mostly done"
- ❌ "Should work"

---

## 📋 Templates & Skills

**Templates:**
- [01_Hypothesis_Driven_Debugging.md](../Templates/01_Hypothesis_Driven_Debugging.md) - Systematic debugging
- [07_Code_Review_Layered.md](../Templates/07_Code_Review_Layered.md) - Code review
- [09_Exploratory_Data_Analysis.md](../Templates/09_Exploratory_Data_Analysis.md) - Data exploration

**Skills:**
- `/review-pr` - PR review workflow
- `/review-unfamiliar-pr` - Review unfamiliar code
- `/map-system` - Understand system architecture
- `/consolidate-work` - Organize work artifacts

---

## 💡 Tips

**When execution feels stuck:**
1. **Check task atomicity** - Is it actually 5 smaller tasks?
2. **Verify success criteria** - Do you know what "done" means?
3. **Change execution method** - Try different approach
4. **Recognize thinking mode** - Am I trying to apply rules (deductive) or find patterns (inductive)?
5. **Consider problem-solving pattern** - Would Divide & Conquer help? Work Backwards?

**Execution velocity tips:**
- **Batch similar tasks** - Context switching is expensive
- **Verify early, verify often** - Catch issues fast
- **Commit frequently** - Small, safe checkpoints
- **Log learnings** - Capture insights while fresh
- **Use tight feedback loops** - Test quickly, iterate quickly

**When to switch contexts:**
- **To Designing:** Plan is clearly wrong, need to restructure
- **To Exploring:** Don't understand the problem, need to research
- **To Capturing:** Work is done, ready to document

---

## 🔄 Work Logs & Progress Tracking

**Consider maintaining:**
- **Task list** with checkboxes (progress tracking)
- **Work log** (chronological record)
- **Blocker log** (capture issues)
- **Learning log** (insights, patterns, gotchas)

Store in `_Work/` folder for active projects.

---

## 🔗 Related Contexts

- **[Exploring](Exploring.md)** - When assumptions are unclear
- **[Designing](Designing.md)** - When you need structure
- **[Capturing](Capturing.md)** - When ready to document

**This is a CONTEXT, not a step. You can return here anytime.**
