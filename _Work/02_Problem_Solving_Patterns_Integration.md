# Problem-Solving Patterns Integration Plan

**Created:** 2026-03-07
**Status:** Planning
**Issue:** We lost actual problem-solving patterns and conflated ideation with research

---

## 🎯 The Problem

### What's Missing:
1. **True "Ideation" patterns** - "What do we actually want? What are we looking at?"
2. **Problem-Solving patterns** - The 12 fundamental patterns from the conversation (Divide & Conquer, Work Backwards, Find Invariant, etc.)

### What's Conflated:
- **Ideation** (problem framing/clarification) mixed with **Research** (information gathering)
- Current "Research Methods" tries to do both

### The Distinction:
| Category | Purpose | Question It Answers |
|----------|---------|---------------------|
| **Ideation** | Problem framing/clarification | "What do we actually want? What's the real problem?" |
| **Research** | Information gathering | "Tell me what that does. How does X work?" |
| **Problem-Solving** | Solution finding | "How do I solve this specific issue?" (using patterns) |
| **Planning** | Work structuring | "How do we organize the work?" |

---

## 📊 Current State Analysis

### Current Method Categories (5):
1. Research Methods - **CONFLATED** (mixes ideation and research)
2. Structuring Methods - OK
3. Decision Methods - OK
4. Format Methods - OK
5. Execution Methods - OK

### What's Actually Needed (6):
1. **Ideation Methods** - Problem framing (5 Whys, JTBD, Problem Canvas)
2. **Research Methods** - Information gathering (system mapping, doc review, interviews)
3. **Problem-Solving Methods** - **NEW** (12 patterns: Divide & Conquer, etc.)
4. Structuring Methods - Keep as-is
5. Decision Methods - Keep as-is
6. Format Methods - Keep as-is
7. Execution Methods - Keep as-is

**Net change:** Split Research → Ideation + Research, Add Problem-Solving

---

## 📝 Proposed Changes

### Option A: 6 Method Categories (Recommended)

```
Method_Categories/
├── 01_Ideation_Methods.md        (NEW - problem framing)
├── 02_Research_Methods.md        (UPDATED - pure information gathering)
├── 03_Problem_Solving_Methods.md (NEW - 12 patterns)
├── 04_Structuring_Methods.md     (KEEP)
├── 05_Decision_Methods.md        (KEEP)
├── 06_Format_Methods.md          (RENAME from Format_Methods.md)
└── 07_Execution_Methods.md       (RENAME from Execution_Methods.md)
```

**Rationale:**
- Separates problem framing from information gathering
- Adds missing problem-solving patterns
- Clear progression: Frame → Research → Solve → Structure → Decide → Format → Execute

### Option B: 5 Method Categories (Keep Current Count)

Merge Problem-Solving into Ideation:
```
Method_Categories/
├── Ideation_and_Problem_Solving_Methods.md (NEW - combined)
├── Research_Methods.md                      (UPDATED)
├── Structuring_Methods.md                   (KEEP)
├── Decision_Methods.md                      (KEEP)
├── Format_Methods.md                        (KEEP)
└── Execution_Methods.md                     (KEEP)
```

**Issue:** Still conflates problem framing (ideation) with solution finding (problem-solving)

**Recommendation:** Option A (6 categories is cleaner)

---

## 🔧 Detailed Changes

### 1. Create `Method_Categories/01_Ideation_Methods.md`

**Content:**
```markdown
# Method Category: Ideation Methods

**Purpose:** Clarify what you actually want and what you're actually looking at.

**Question Answered:** "What's the real problem? What do we actually need?"

## When to Use
- Problem is fuzzy or unclear
- Need to understand user needs
- Framing the right question
- Clarifying scope and constraints

## Key Methods

### 5 Whys (Root Cause)
**Purpose:** Dig beneath surface problem to find root cause
**When:** Problem symptom is clear but cause isn't

### Jobs to Be Done (JTBD)
**Purpose:** Understand what user is trying to accomplish
**When:** Building features, understanding requirements

### Problem Statement Canvas
**Purpose:** Frame problem clearly with constraints
**When:** Starting new project, unclear objectives

### Pre-Mortem Analysis
**Purpose:** Imagine failure to identify what matters
**When:** High-stakes decision, need to understand risks

[More methods...]
```

**Extract from:** Current `Research_Methods.md` + `_Reference/Core 10 Frameworks.md`

---

### 2. Update `Method_Categories/02_Research_Methods.md`

**Content:**
```markdown
# Method Category: Research Methods

**Purpose:** Gather information about existing systems, technologies, or domains.

**Question Answered:** "How does X work? What does Y do?"

## When to Use
- Need to understand existing system
- Learning new technology
- Gathering data about domain
- Exploring documentation

## Key Methods

### System Mapping
**Purpose:** Understand how system components relate
**When:** Need to understand existing architecture

### Documentation Review
**Purpose:** Learn from existing docs
**When:** Onboarding, understanding system

### Stakeholder Interviews
**Purpose:** Gather information from people
**When:** Understanding requirements, system behavior

[More methods...]
```

**Remove from current:** Problem framing methods (move to Ideation)
**Keep:** Pure information gathering methods

---

### 3. Create `Method_Categories/03_Problem_Solving_Methods.md` ⭐

**Content:** Based on the 12 patterns from conversation

```markdown
# Method Category: Problem-Solving Methods

**Purpose:** Apply fundamental patterns to solve specific problems.

**Question Answered:** "How do I solve this specific issue?"

**Meta-principle:** Most experts cycle through these fluidly rather than applying mechanically. Skill is in recognizing which pattern fits.

---

## Diagnostic Process (Pattern Matching)

### Step 1: Characterize the Problem
Ask these questions to identify the right pattern:

| If the problem is... | Try this pattern |
|---------------------|------------------|
| Too big to see clearly | Divide and Conquer |
| Know the goal, not the path | Work Backwards |
| Feels familiar but disguised | Reduce/Transform |
| Too many constraints | Constraint Relaxation |
| Direct approach too complex | Inversion or Brute Force first |
| Seeing patterns in examples | Find the Invariant |

### Step 2: Try on Small Version
Don't apply to full problem yet. Test on simplified case.

### Step 3: Notice Progress
If pattern is right, problem opens up. If stays opaque, switch patterns.

---

## The 12 Fundamental Patterns

### 1. Divide and Conquer
**What:** Break large problem into smaller subproblems, solve each, combine
**When:** Problem too large to tackle directly
**Examples:**
- Debugging complex system
- Sorting algorithms
- Breaking project into phases

**How to apply:**
1. Identify natural boundaries in problem
2. Solve each part independently
3. Combine results

---

### 2. Reduce / Transform
**What:** Convert unfamiliar problem into one you know how to solve
**When:** Problem feels familiar but in different domain
**Examples:**
- "This scheduling problem is really graph coloring"
- "This UI state is finite state machine"

**How to apply:**
1. Ask: "What problem does this resemble?"
2. Map your problem onto known problem
3. Apply known solution
4. Transform back to original context

---

### 3. Work Backwards
**What:** Start from desired outcome, reason in reverse to find path
**When:** You know what success looks like but not how to get there
**Examples:**
- Project deadline planning
- Geometry proofs
- Database query optimization

**How to apply:**
1. Define end state clearly
2. Ask: "What must be true right before this?"
3. Repeat until you reach current state
4. Execute forward

---

### 4. Find the Invariant
**What:** Identify what stays constant through process
**When:** Problem has changing states but underlying structure
**Examples:**
- Loop invariants in algorithms
- Conservation laws in physics
- UTC time across timezones (from conversation example)

**How to apply:**
1. List what changes
2. List what must stay constant
3. Use invariant as anchor for solution

---

### 5. Brute Force → Optimize
**What:** Solve naively first, then look for patterns to improve
**When:** Unclear what optimal solution looks like
**Examples:**
- O(n²) → O(n log n)
- Manual process → automation
- Prototype → production

**How to apply:**
1. Solve it the obvious way
2. Measure/profile
3. Identify bottlenecks
4. Apply targeted optimization

---

### 6. Abstraction
**What:** Ignore irrelevant details, focus on essential structure
**When:** Problem has noise obscuring core pattern
**Examples:**
- City traffic as weighted graph
- Data pipeline as workflow
- UI as state machine

**How to apply:**
1. List all details
2. Ask: "What's essential?"
3. Model with just essential elements
4. Solve abstract version
5. Map back to concrete

---

### 7. Analogical Reasoning
**What:** Ask "Have I seen this before?" and apply what worked
**When:** Problem resembles past problem
**Examples:**
- New business problem mirrors old one
- Similar bug pattern
- Architectural pattern reuse

**How to apply:**
1. Describe problem at high level
2. Scan memory for similar situations
3. Check if solution transfers
4. Adapt to current context

---

### 8. Constraint Relaxation
**What:** Temporarily remove constraints, solve simpler version, add back
**When:** Constraints make problem intractable
**Examples:**
- "What if budget were unlimited?"
- "What if we ignore timezone?"
- "What if data were already clean?"

**How to apply:**
1. List all constraints
2. Remove hardest constraint
3. Solve relaxed problem
4. Add constraint back incrementally
5. Adjust solution

---

### 9. Inversion
**What:** Instead of solving directly, solve for what you want to avoid
**When:** Easier to define failure than success
**Examples:**
- "What would make this fail?" → eliminate risks
- Pre-mortem analysis
- Test negative cases

**How to apply:**
1. List bad outcomes
2. Identify what causes each
3. Design to prevent causes
4. Verify good outcome emerges

---

### 10. Decompose by Cases
**What:** Split into exhaustive, non-overlapping cases and handle each
**When:** Problem has distinct scenarios
**Examples:**
- Proofs by cases
- If/else trees
- Query routing (hourly/daily/spanning from conversation)

**How to apply:**
1. Identify decision points
2. Enumerate all cases (MECE)
3. Solve each case independently
4. Route to appropriate case

---

### 11. Minimum Viable Approach
**What:** Solve simplest version first, then generalize
**When:** Full problem is complex, pattern not obvious
**Examples:**
- Solve for n=1, then n=2, then spot pattern
- MVP then iterate
- Prototype then scale

**How to apply:**
1. Strip to absolute minimum
2. Solve that version
3. Add one complexity
4. Adjust solution
5. Repeat until full problem solved

---

### 12. Second-Order Thinking
**What:** Ask "And then what?" — trace consequences beyond immediate
**When:** Solution might have unintended effects
**Examples:**
- Policy decisions
- System design tradeoffs
- "If I cache this, what breaks?"

**How to apply:**
1. Identify immediate effect
2. Ask: "What happens next?"
3. Trace 2-3 steps ahead
4. Check for negative feedback loops
5. Adjust solution to account for consequences

---

## Pattern Combinations (How They Work Together)

From the conversation example (hourly/daily aggregation problem):

1. **Abstraction** → define unified interval model
2. **Find the Invariant** → anchor to UTC
3. **Decompose by Cases** → route by range type
4. **Inversion** → use failure modes as test cases
5. **Constraint Relaxation** → strip timezone, solve clean, reintroduce

**Lesson:** Patterns work together. Use diagnosis to start, then chain patterns.

---

## Related Resources
- **Templates:** None yet (create as patterns are validated)
- **Skills:** None yet (potential future skills)
- **Domains:** Used across all domains (Ideation, Planning, Work)

---

**Last Updated:** 2026-03-07
**Source:** _Work/Problem Solving Patterns Conversation.md
```

---

### 4. Update Domain Docs

Each domain doc needs updating to reference new structure:

**`Domains/01_Ideation.md`:**
```markdown
## Method Categories You'll Use

### 1. Ideation Methods (NEW reference)
**When:** Clarifying what you actually want, framing the problem
**Examples:** 5 Whys, JTBD, Problem Canvas

### 2. Research Methods (updated reference)
**When:** Gathering information about existing systems
**Examples:** System mapping, doc review

### 3. Problem-Solving Methods (NEW reference)
**When:** Need to apply patterns to solve specific issues
**Examples:** Divide & Conquer, Work Backwards, Find Invariant
```

---

### 5. Update CLAUDE.md

Add Problem-Solving Methods to the Method Categories table:

```markdown
| Method Category | What It's For | Used In |
|----------------|---------------|---------|
| **[Ideation Methods](Method_Categories/01_Ideation_Methods.md)** | Frame the problem, clarify needs | Ideation |
| **[Research Methods](Method_Categories/02_Research_Methods.md)** | Gather information about systems | Ideation, Documentation |
| **[Problem-Solving Methods](Method_Categories/03_Problem_Solving_Methods.md)** | Apply patterns to solve issues | Ideation, Work |
| **[Structuring Methods](Method_Categories/04_Structuring_Methods.md)** | Organize information | All domains |
| **[Decision Methods](Method_Categories/05_Decision_Methods.md)** | Choose between options | Ideation, Planning |
| **[Format Methods](Method_Categories/06_Format_Methods.md)** | Templates and formats | Planning, Documentation |
| **[Execution Methods](Method_Categories/07_Execution_Methods.md)** | How to do work | Work |
```

---

## 📋 Implementation Steps

### Phase 1: Create New Content (2 hours)
- [ ] Create `Method_Categories/01_Ideation_Methods.md` (extract from current Research + Core 10)
- [ ] Create `Method_Categories/03_Problem_Solving_Methods.md` (from conversation)
- [ ] Update `Method_Categories/02_Research_Methods.md` (remove ideation, keep pure research)

### Phase 2: Renumber Existing (30 min)
- [ ] Rename `Structuring_Methods.md` → `04_Structuring_Methods.md`
- [ ] Rename `Decision_Methods.md` → `05_Decision_Methods.md`
- [ ] Rename `Format_Methods.md` → `06_Format_Methods.md`
- [ ] Rename `Execution_Methods.md` → `07_Execution_Methods.md`

### Phase 3: Update References (1 hour)
- [ ] Update `Domains/01_Ideation.md` (reference 3 method categories now)
- [ ] Update `Domains/02_Planning.md` (if needed)
- [ ] Update `Domains/03_Work.md` (reference Problem-Solving Methods)
- [ ] Update `CLAUDE.md` (method categories table)
- [ ] Update `README.md` (method categories table)

### Phase 4: Create Templates (Future)
- [ ] Template for each of 12 problem-solving patterns (as needed)
- [ ] Template for diagnostic process

### Phase 5: Validation (30 min)
- [ ] Check all cross-references work
- [ ] Verify no broken links
- [ ] Test: Can someone new understand the distinction?

**Total Estimated Time:** ~4 hours

---

## 🎯 Success Criteria

- [ ] Clear distinction between Ideation (framing) and Research (gathering)
- [ ] 12 problem-solving patterns documented with examples
- [ ] Diagnostic process for pattern matching included
- [ ] All domains reference appropriate method categories
- [ ] No conflation between problem framing and information gathering

---

## 🧠 Meta-Learning

**What we learned:**
- Ideation ≠ Research (conflated them)
- Missing fundamental problem-solving patterns
- Pattern matching is a skill (diagnostic process)

**For the system:**
- Method categories aren't fixed at 5
- Natural to have 6-7 as system matures
- Clear definitions prevent conflation

---

## 💡 Open Questions

1. **Should we create templates for each pattern?** Or is the pattern description enough?
2. **Should diagnostic process be a skill?** (e.g., `/diagnose-problem`)
3. **Do we need examples for each pattern?** Current doc has some, but could add more
4. **Where do "5 Whys" and "JTBD" live?** Both in Core 10 Frameworks AND method categories?

---

**Next Action:** Review this plan, decide on Option A vs B, then execute Phase 1
