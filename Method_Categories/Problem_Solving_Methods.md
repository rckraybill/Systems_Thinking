# Method Category: Problem-Solving Methods

**Thinking Type:** Varies by pattern (mixed modes)

**Question Answered:** "How do I solve this specific issue?"

**When to Use:** Have a specific problem, need to apply patterns to solve it

**Meta-principle:** Most experts cycle through these fluidly rather than applying mechanically. Skill is in recognizing which pattern fits.

---

## 🧭 About This Category

**These are fundamental problem-solving patterns** used across math, engineering, coding, logic, and everyday decisions.

**Not a checklist:** These aren't steps to follow sequentially. They're patterns to recognize and apply when they fit.

**Source:** Based on core problem-solving patterns conversation (_Work/Problem Solving Patterns Conversation.md)

---

## 📊 Diagnostic Process (Pattern Matching)

### Step 1: Characterize the Problem

Ask these questions to identify the right pattern:

| If the problem is... | Try this pattern |
|---------------------|---------------------|
| Too big to see clearly | Divide and Conquer |
| Know the goal, not the path | Work Backwards |
| Feels familiar but disguised | Reduce/Transform |
| Too many constraints | Constraint Relaxation |
| Direct approach too complex | Inversion or Brute Force first |
| Seeing patterns in examples | Find the Invariant |
| Have precedent | Analogical Reasoning |
| Messy with irrelevant details | Abstraction |
| Distinct cases to handle | Decompose by Cases |
| Unclear what optimal looks like | Brute Force → Optimize |
| Simple version would clarify | Minimum Viable Approach |
| Might have unintended effects | Second-Order Thinking |

### Step 2: Try on Small Version

Don't apply to full problem yet. Test on simplified case.

### Step 3: Notice Progress

If pattern is right, problem opens up. If stays opaque, switch patterns.

---

## 🎯 The 12 Fundamental Patterns

### 1. Divide and Conquer

**Thinking type:** Analytical (breaking down)
**What:** Break large problem into smaller subproblems, solve each, combine
**When:** Problem too large to tackle directly

**How to apply:**
1. Identify natural boundaries in problem
2. Solve each part independently
3. Combine results

**Examples:**
- Debugging complex system (isolate to component)
- Sorting algorithms (quicksort, mergesort)
- Breaking project into phases

**From conversation example:** "Our app is slow" → Divide into database/network/frontend/rendering, isolate the bottleneck

---

### 2. Reduce / Transform

**Thinking type:** Analogical
**What:** Convert unfamiliar problem into one you know how to solve
**When:** Problem feels familiar but in different domain

**How to apply:**
1. Ask: "What problem does this resemble?"
2. Map your problem onto known problem
3. Apply known solution
4. Transform back to original context

**Examples:**
- "This scheduling problem is really graph coloring"
- "This UI state is finite state machine"
- "This is just a sorting problem in disguise"

---

### 3. Work Backwards

**Thinking type:** Linear (but reversed)
**What:** Start from desired outcome, reason in reverse to find path
**When:** You know what success looks like but not how to get there

**How to apply:**
1. Define end state clearly
2. Ask: "What must be true right before this?"
3. Repeat until you reach current state
4. Execute forward

**Examples:**
- Project deadline planning
- Geometry proofs
- Database query optimization

---

### 4. Find the Invariant

**Thinking type:** Inductive (finding patterns), Systems (seeing what stays constant)
**What:** Identify what stays constant through process
**When:** Problem has changing states but underlying structure

**How to apply:**
1. List what changes
2. List what must stay constant
3. Use invariant as anchor for solution

**Examples:**
- Loop invariants in algorithms
- Conservation laws in physics
- **From conversation:** UTC time across timezones (anchor everything to UTC)

**From conversation example:** Hourly/daily data problem → invariant is UTC epoch time, everything anchors to that

---

### 5. Brute Force → Optimize

**Thinking type:** Deductive (first), then Analytical (optimize)
**What:** Solve naively first, then look for patterns to improve
**When:** Unclear what optimal solution looks like

**How to apply:**
1. Solve it the obvious way
2. Measure/profile
3. Identify bottlenecks
4. Apply targeted optimization

**Examples:**
- O(n²) → O(n log n)
- Manual process → automation
- Prototype → production

**From conversation example:** "Our app is slow" → Brute Force→Optimize: measure everything, target worst offender

---

### 6. Abstraction

**Thinking type:** Analytical (removing detail), First Principles (finding essential)
**What:** Ignore irrelevant details, focus on essential structure
**When:** Problem has noise obscuring core pattern

**How to apply:**
1. List all details
2. Ask: "What's essential?"
3. Model with just essential elements
4. Solve abstract version
5. Map back to concrete

**Examples:**
- City traffic as weighted graph
- Data pipeline as workflow
- UI as state machine

**From conversation example:** Hourly/daily data → treat every row as (interval_start, interval_end, value, grain_type), ignore collection method

---

### 7. Analogical Reasoning

**Thinking type:** Analogical
**What:** Ask "Have I seen this before?" and apply what worked
**When:** Problem resembles past problem

**How to apply:**
1. Describe problem at high level
2. Scan memory for similar situations
3. Check if solution transfers
4. Adapt to current context

**Examples:**
- New business problem mirrors old one
- Similar bug pattern
- Architectural pattern reuse

---

### 8. Constraint Relaxation

**Thinking type:** Creative (removing constraints), then Convergent (adding back)
**What:** Temporarily remove constraints, solve simpler version, add back
**When:** Constraints make problem intractable

**How to apply:**
1. List all constraints
2. Remove hardest constraint
3. Solve relaxed problem
4. Add constraint back incrementally
5. Adjust solution

**Examples:**
- "What if budget were unlimited?"
- "What if we ignore timezone?"
- "What if data were already clean?"

**From conversation example:** Timezone constraint → strip timezone out, solve clean in UTC, reintroduce timezone as translation layer at edges

---

### 9. Inversion

**Thinking type:** Critical (evaluating failure modes)
**What:** Instead of solving directly, solve for what you want to avoid
**When:** Easier to define failure than success

**How to apply:**
1. List bad outcomes
2. Identify what causes each
3. Design to prevent causes
4. Verify good outcome emerges

**Examples:**
- "What would make this fail?" → eliminate risks
- Pre-mortem analysis
- Test negative cases

**From conversation example:** Hourly/daily data → ask "what would make this go wrong?" → use failure modes as test cases

---

### 10. Decompose by Cases

**Thinking type:** Analytical (breaking down), Deductive (routing)
**What:** Split into exhaustive, non-overlapping cases and handle each
**When:** Problem has distinct scenarios

**How to apply:**
1. Identify decision points
2. Enumerate all cases (MECE - Mutually Exclusive, Collectively Exhaustive)
3. Solve each case independently
4. Route to appropriate case

**Examples:**
- Proofs by cases
- If/else trees
- **From conversation:** Query routing (hourly/daily/spanning)

**From conversation example:** Hourly/daily aggregation → three cases: pure hourly, pure daily, spanning range. Route based on requested range vs threshold.

---

### 11. Minimum Viable Approach

**Thinking type:** Inductive (finding pattern from simple cases)
**What:** Solve simplest version first, then generalize
**When:** Full problem is complex, pattern not obvious

**How to apply:**
1. Strip to absolute minimum
2. Solve that version
3. Add one complexity
4. Adjust solution
5. Repeat until full problem solved

**Examples:**
- Solve for n=1, then n=2, then spot pattern
- MVP then iterate
- Prototype then scale

---

### 12. Second-Order Thinking

**Thinking type:** Systems (seeing indirect effects)
**What:** Ask "And then what?" — trace consequences beyond immediate
**When:** Solution might have unintended effects

**How to apply:**
1. Identify immediate effect
2. Ask: "What happens next?"
3. Trace 2-3 steps ahead
4. Check for negative feedback loops
5. Adjust solution to account for consequences

**Examples:**
- Policy decisions
- System design tradeoffs
- "If I cache this, what breaks?"

**From conversation example:** "If we change X, that affects Y, which feeds back to Z"

---

## 🔄 Pattern Combinations (How They Work Together)

**From the conversation example (hourly/daily aggregation problem):**

1. **Abstraction** → define unified interval model
2. **Find the Invariant** → anchor to UTC
3. **Decompose by Cases** → route by range type (hourly/daily/spanning)
4. **Inversion** → use failure modes as test cases
5. **Constraint Relaxation** → strip timezone, solve clean, reintroduce

**Lesson:** Patterns work together. Use diagnosis to start, then chain patterns.

---

## 💡 When to Use This Category

**Use Problem-Solving Methods when:**
- Have specific issue to solve
- Need systematic approach
- Stuck and need different perspective
- Want to apply proven pattern

**Combine with other categories:**
- **[Problem-Framing Methods](Problem_Framing_Methods.md)** - First frame problem, then solve
- **[Ideation Methods](Ideation_Methods.md)** - Generate options, then apply pattern to evaluate
- **[Research Methods](Research_Methods.md)** - Gather info to inform pattern choice

---

## 🧠 Meta: Pattern Recognition is a Skill

**Experts don't mechanically apply patterns** - they recognize which fits naturally.

**Build pattern recognition:**
- Practice on small problems
- Reflect: Which pattern worked? Why?
- Notice when you switch patterns mid-solution
- Build intuition through repetition

**When stuck:**
- Try different pattern
- Combine patterns
- Simplify problem first (Minimum Viable Approach)
- Step back and reframe ([Problem-Framing Methods](Problem_Framing_Methods.md))

---

## 🔗 Related Resources

**Source material:**
- [_Work/Problem Solving Patterns Conversation.md](../_Work/Problem%20Solving%20Patterns%20Conversation.md)
- [_Work/02_Problem_Solving_Patterns_Integration.md](../_Work/02_Problem_Solving_Patterns_Integration.md)

**Related method categories:**
- [Problem-Framing Methods](Problem_Framing_Methods.md) - Frame before solving
- [Ideation Methods](Ideation_Methods.md) - Generate approaches
- [Structuring Methods](Structuring_Methods.md) - Organize problem/solution

**Thinking modes:**
- [Thinking Modes](../_Reference/Thinking_Modes.md) - How these patterns use different thinking types

---

**Remember:** These are tools for thinking, not rigid procedures. Use what fits, skip what doesn't.
