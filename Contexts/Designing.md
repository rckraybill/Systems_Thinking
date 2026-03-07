# Context: Designing

**Where you are:** Solution space unclear, need to structure the work

**This is not a phase** - you can start here or return here at any time

---

## 🎯 When You're in This Context

You're designing when:

- ✅ You **know what to do** but need to structure how
- ✅ You have a **chosen approach** and need to break it down
- ✅ You're organizing work into tasks, milestones, or phases
- ✅ You're asking "How do I structure this?"
- ✅ You need to **choose a plan format** (PRD, task list, roadmap, etc.)
- ✅ You're defining scope, dependencies, and success criteria

**Non-sequential entry points:**
- Boss gives you detailed spec → Start here (skip Exploring)
- You've solved this before → Start here
- Mid-work, realized you need structure → Return here from Building
- Plan fell apart, need to restructure → Return here

---

## 🧭 What You're Trying to Answer

In designing, you're answering:

**Format selection:**
- What format should this plan take? (PRD, task list, RFC, etc.)
- Who's the audience? (Just me, team, AI agent?)
- How complex is the work?

**Decomposition (analytical thinking):**
- What are the concrete steps or deliverables?
- What's the sequence and dependencies?
- Are tasks atomic? (Single-verb rule)
- Are they MECE? (Mutually Exclusive, Collectively Exhaustive)

**Synthesis (building up):**
- How do these pieces fit together?
- What's the overall structure?
- How do I communicate this coherently?

**Validation:**
- What are the success criteria?
- What could go wrong? (Pre-mortem)
- What's hard to undo? (Reversibility)

---

## 🛠 Tools You'll Use

### Decomposition & Organization

**[Structuring Methods](../Method_Categories/Structuring_Methods.md)**
- *Thinking type:* Analytical (breaking down), Synthetic (building up)
- *When:* Need to break down work or organize tasks
- *Examples:* MECE decomposition, WBS, dependency mapping

---

### Plan Format Selection

**[Format Methods](../Method_Categories/Format_Methods.md)**
- *Thinking type:* Synthetic
- *When:* Choosing the right structure for communication
- *Examples:* PRD, RFC, Task List, Project Plan, ADR, Roadmap

See **[Planning Format Alternatives](../_Reference/Planning Format Alternatives.md)** for decision tree of 7+ formats.

---

### Choosing & Validating

**[Decision Methods](../Method_Categories/Decision_Methods.md)**
- *Thinking type:* Convergent, Critical
- *When:* Choosing planning approach, prioritizing work, validating plan
- *Examples:* Pre-mortem analysis, reversibility assessment, priority scoring

---

### Problem-Solving Patterns

**[Problem-Solving Methods](../Method_Categories/Problem_Solving_Methods.md)**
- *Thinking type:* Varies by pattern
- *When:* Need to apply pattern to structure work
- *Examples:* Divide & Conquer (break problem down), Work Backwards (from goal to steps)

---

## 🔄 Typical Subflow (Optional, Not Mandatory)

Many people flow through designing like this:

```
1. CHOOSE FORMAT (Format Methods)
   └─ What's the context? Who's reading?
   └─ What format fits best?
   └─ Select planning template

2. DECOMPOSE (Structuring Methods - Analytical)
   └─ What are the deliverables?
   └─ What are the tasks?
   └─ What are dependencies?
   └─ Apply: MECE, atomic tasks, single-verb rule

3. SYNTHESIZE (Structuring Methods - Synthetic)
   └─ How do pieces fit together?
   └─ What's the overall structure?
   └─ Create coherent plan document

4. VALIDATE (Decision Methods)
   └─ Pre-mortem: What could go wrong?
   └─ Assumptions: What are we betting on?
   └─ Reversibility: What's hard to undo?
```

**But you might:**
- Start with format (context is clear)
- Start with decomposition (format is obvious)
- Iterate between analytical and synthetic thinking
- Skip detailed planning (very short tasks)
- Return to Exploring (realized assumptions are wrong)

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on analytical/synthetic thinking.**

---

## ✅ When You're Done Designing

You're done when:

- ✅ Have a written plan in appropriate format
- ✅ Next 3-5 actions are clear and unambiguous
- ✅ Tasks have verifiable success criteria (pass/fail)
- ✅ Dependencies identified (or know there aren't any)
- ✅ Feel confident you can start executing
- ✅ If working with others, they understand the plan

**Where you might go next:**
- **[Building](Building.md)** - Ready to execute
- **[Exploring](Exploring.md)** - Realized assumptions are unclear
- **More designing** - Plan needs iteration

**Red flags you're not done:**
- ❌ "I'll figure it out as I go" (no structure at all)
- ❌ Tasks are vague ("make it better", "optimize")
- ❌ Don't know what success looks like
- ❌ Planning 6 months out in detail (overplanning)
- ❌ Afraid to start because "plan isn't perfect"

---

## 🧠 Decision Lenses for Designing

### 🟢 Patterns
- Similar projects you've planned before
- Common structures (research → design → build → test)
- Reusable task sequences (setup → implementation → validation)

### 🟡 Tensions
- Flexibility vs Structure (adaptive plan vs rigid plan)
- Detail vs Brevity (comprehensive vs lightweight)
- Upfront vs Just-in-Time (plan everything now vs plan as you go)
- Solo vs Team (personal task list vs shared roadmap)

### 🔵 Levers
- Planning format (PRD, task list, RFC, etc.)
- Level of detail (high-level phases vs atomic tasks)
- Update frequency (static plan vs living document)
- Decomposition method (MECE, user stories, milestones)

### 🔴 Smells
- Premature detail (planning uncertain future phases)
- Analysis paralysis (perfect plan prevents starting)
- Scope creep (tasks expanding without bounds)
- Unclear success criteria (don't know when "done")
- Missing dependencies (tasks block each other)
- Mechanical planning (filling template without thinking)

### 🟣 Revisit Triggers
- New information (scope changes, constraints shift)
- Blocked tasks (dependencies weren't clear)
- Format mismatch (wrong plan structure for context)
- Repeated confusion (team keeps asking "what's next?")

---

## 📋 Templates & Skills

**Key Resource:**
- **[Planning Format Alternatives](../_Reference/Planning Format Alternatives.md)** - Decision tree for choosing formats ⭐

**Quick picks:**
- **Simple project, solo work** → Task List format
- **Feature or product work** → PRD format
- **Technical decision** → RFC or ADR format
- **Complex, multi-person** → Project Plan or Roadmap
- **Autonomous AI execution** → Ralph-style PRD with verification

**Skills:**
- `/evaluate-planning-options` - Analyze existing plan, recommend alternatives
- `/start-problem` - Framework-guided problem solving
- `/consolidate-work` - Structure scattered notes into plan

---

## 💡 Tips

**When stuck designing:**
1. **Use a template** - Don't start from blank page
2. **Start lightweight** - Can always add detail later
3. **Make tasks atomic** - Single-verb rule (one action per task)
4. **Verify success criteria** - "How do I know this is done?"
5. **Recognize your thinking mode** - Am I analyzing (breaking down) or synthesizing (building up)?

**Choosing the right format:**
- **Complex, uncertain work** → Adaptive format (Task list, Living roadmap)
- **Well-defined work** → Structured format (PRD, Project plan)
- **Communication-heavy** → Narrative format (RFC, ADR)
- **Autonomous execution** → Verification-heavy format (Ralph PRD)

**You can skip detailed designing if:**
- Very short tasks (< 1 hour total)
- Exploratory work (research spikes)
- You've done this exact work many times before
- → Just start Building

---

## 🔄 Plan Evolution

Plans should evolve:

- **Before work starts** → Structure and dependencies
- **During work** → Update as you learn
- **After work** → Capture what actually happened

**A plan is not a contract** — it's a thinking tool. Adapt it.

---

## 🔗 Related Contexts

- **[Exploring](Exploring.md)** - When assumptions are unclear
- **[Building](Building.md)** - When ready to execute
- **[Capturing](Capturing.md)** - When documenting the work

**This is a CONTEXT, not a step. You can return here anytime.**
