# Reframe: Contexts & Tools (Not Sequential Flow)

**Created:** 2026-03-07
**Status:** Planning
**Philosophy:** "Tools for thinking, not 'here's how to think'"

---

## 🎯 Core Insight

**Old framing (implied sequence):**
```
01_Ideation → 02_Planning → 03_Work → 04_Documentation
(Numbers suggest order, implies "start here, go there")
```

**New framing (contexts & tools):**
```
CONTEXTS (where you are)          TOOLS (what you need)
├─ Exploring                      ├─ Problem-Framing (convergent)
├─ Designing                      ├─ Ideation (divergent)
├─ Building                       ├─ Research
└─ Capturing                      ├─ Problem-Solving (12 patterns)
                                  ├─ Structuring
You can enter any context         ├─ Decision
Each may have subflows            ├─ Format
Not sequential                    └─ Execution
```

**Key distinction:**
- **Convergent thinking**: Problem-Framing (narrowing to clarity)
- **Divergent thinking**: Ideation (expanding possibilities)

---

## 📊 Proposed Changes

### 1. Rename Domains → Contexts (Remove Numbers)

**Current:**
```
Domains/
├── 01_Ideation.md
├── 02_Planning.md
├── 03_Work.md
└── 04_Documentation.md
```

**Proposed:**
```
Contexts/
├── Exploring.md     (was Ideation - problem space unclear)
├── Designing.md     (was Planning - solution space)
├── Building.md      (was Work - executing plan)
└── Capturing.md     (was Documentation - extracting knowledge)
```

**Rationale:**
- Remove sequence numbers
- Names reflect "where you are" not "what phase"
- Can jump to any context based on situation

---

### 2. Expand Method Categories (6 → 8)

**Current (5 + proposed additions):**
```
Method_Categories/
├── Research_Methods.md          (conflates framing + research)
├── Structuring_Methods.md
├── Decision_Methods.md
├── Format_Methods.md
└── Execution_Methods.md
```

**Proposed (8 - flat list, tagged with thinking types):**
```
Method_Categories/
├── Problem_Framing_Methods.md   (NEW - thinking: convergent, linear)
├── Ideation_Methods.md          (NEW - thinking: divergent, creative)
├── Research_Methods.md          (UPDATED - thinking: inductive, systems)
├── Problem_Solving_Methods.md   (NEW - thinking: varies by pattern)
├── Structuring_Methods.md       (KEEP - thinking: analytical, synthetic)
├── Decision_Methods.md          (KEEP - thinking: convergent, critical)
├── Format_Methods.md            (KEEP - thinking: synthetic)
└── Execution_Methods.md         (KEEP - thinking: deductive)
```

**Flat structure - no grouping or hierarchy. Thinking types noted for reference.**

---

## 📝 Detailed Changes

### Change 1: Rename Domains/ → Contexts/

**File renames:**
- `Domains/01_Ideation.md` → `Contexts/Exploring.md`
- `Domains/02_Planning.md` → `Contexts/Designing.md`
- `Domains/03_Work.md` → `Contexts/Building.md`
- `Domains/04_Documentation.md` → `Contexts/Capturing.md`

**Content updates for each context:**

```markdown
# Context: Exploring

**Where you are:** Problem space is unclear, need to understand what you're dealing with

**Not a phase** - you can start here or return here at any time

## What You're Trying to Understand

In exploration, you're answering:
- What is the actual problem? (Problem-Framing - convergent)
- What are possible approaches? (Ideation - divergent)
- How does the existing system work? (Research)
- What are the constraints and forces?

## Typical Subflow (not mandatory)

Many people flow through exploration like this:
1. **Frame** the problem (convergent) → use Problem-Framing Methods
2. **Research** existing solutions → use Research Methods
3. **Generate** possibilities (divergent) → use Ideation Methods
4. **Narrow** to approach (convergent) → use Decision Methods

But you might:
- Start with research (learning about domain)
- Start with framing (symptom is clear)
- Jump straight to ideation (problem is obvious)
- Iterate between divergent and convergent

## Tools You'll Use

### Convergent (Narrowing)
- **[Problem-Framing Methods](../Method_Categories/Problem_Framing_Methods.md)** - 5 Whys, JTBD, Problem Canvas
- **[Decision Methods](../Method_Categories/Decision_Methods.md)** - MCDA, Pre-mortem

### Divergent (Expanding)
- **[Ideation Methods](../Method_Categories/Ideation_Methods.md)** - Brainstorming, SCAMPER, Mind Mapping

### Information Gathering
- **[Research Methods](../Method_Categories/Research_Methods.md)** - System mapping, doc review, interviews

### Problem Diagnosis
- **[Problem-Solving Methods](../Method_Categories/Problem_Solving_Methods.md)** - 12 patterns when issue is specific

## When You're Done Exploring

You're done when:
- [ ] You can articulate the problem clearly (convergent success)
- [ ] You've identified possible approaches (divergent success)
- [ ] You know enough to make decisions
- [ ] You're ready to structure work (move to Designing context)

**Or** you might loop back to:
- More research (discovered gaps)
- Deeper framing (problem shifted)
- Building (realized you can just start)

---

**This is a CONTEXT, not a step. You can return here anytime.**
```

Similar rewrites for Designing, Building, Capturing contexts.

---

### Change 2: Create Problem-Framing Methods

**File:** `Method_Categories/Problem_Framing_Methods.md`

```markdown
# Method Category: Problem-Framing Methods

**Thinking Type:** Convergent (narrowing to clarity)

**Question Answered:** "What do we actually want? What are we actually looking at?"

**When to Use:** Problem space is fuzzy, need to clarify what you're solving

---

## Convergent vs Divergent

**This is CONVERGENT thinking:**
- Narrowing possibilities
- Finding the core issue
- Clarifying constraints
- Getting specific

**Contrast with [Ideation Methods](Ideation_Methods.md) (divergent):**
- Ideation expands possibilities
- Framing narrows to the real problem

**Often alternate:** Diverge (ideate) → Converge (frame) → Diverge (explore) → Converge (decide)

---

## Key Methods

### 5 Whys (Root Cause)
**Type:** Convergent
**Purpose:** Dig beneath surface problem to root cause
**When:** Symptom is clear but cause isn't

**How it works:**
1. State the problem
2. Ask "Why does this happen?"
3. For that answer, ask "Why?"
4. Repeat 5 times (or until you hit root)
5. Root cause is usually systemic, not superficial

**Example:**
- Problem: Users complaining app is slow
- Why? Database queries taking 5+ seconds
- Why? Missing indexes on large table
- Why? Recent feature added new query patterns
- Why? No performance testing in review process
- Why? No infrastructure for load testing
- **Root:** Process gap, not just missing index

**Convergent aspect:** Each "why" narrows focus, eliminates surface explanations

---

### Jobs to Be Done (JTBD)
**Type:** Convergent
**Purpose:** Understand what user is actually trying to accomplish
**When:** Building features, gathering requirements

**How it works:**
- Format: "When I [situation], I want to [motivation], so I can [outcome]"
- Focuses on user's job, not requested feature
- Reveals true need vs stated want

**Example:**
- User says: "I want faster search"
- JTBD: "When I need to find a document during a meeting, I want instant results, so I can stay credible and not waste time"
- Real problem: Time pressure + credibility, not just speed
- Better solution: Recent/frequent items + instant access, not just faster search

**Convergent aspect:** Narrows from feature request to actual need

---

### Problem Statement Canvas
**Type:** Convergent
**Purpose:** Frame problem with constraints, success criteria, boundaries
**When:** Starting new project, unclear objectives

**Template:**
```
## Problem Statement
[Clear, specific problem description]

## Why It Matters
[Impact, who it affects]

## Constraints
- [Constraint 1: budget, time, tech, etc.]
- [Constraint 2]

## Success Criteria
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]

## Out of Scope
- [What we're NOT solving]
- [Boundaries]
```

**Convergent aspect:** Forces specificity, eliminates ambiguity

---

### Pre-Mortem Analysis (Problem Framing variant)
**Type:** Convergent
**Purpose:** Clarify what matters by imagining failure
**When:** High-stakes decision, unclear risks

**How it works:**
1. Imagine decision/project failed spectacularly
2. Brainstorm why it failed
3. Identify what factors matter most
4. Use to frame the real problem

**Example:**
- Project: "Make app faster"
- Pre-mortem failures:
  - "We optimized wrong thing, users still unhappy"
  - "Made it fast but broke features"
  - "Cost of optimization exceeded value"
- **Reframe:** Problem isn't "speed" - it's "user-perceived performance vs cost"

**Convergent aspect:** Eliminates vague goals, surfaces specific risks

---

[More methods: Fishbone Diagram, First Principles, etc.]

---

## Relationship to Other Methods

**Often used WITH:**
- **[Research Methods](Research_Methods.md)** - Gather info to frame problem accurately
- **[Decision Methods](Decision_Methods.md)** - Choose between framing options
- **[Ideation Methods](Ideation_Methods.md)** - Alternate between frame (converge) and ideate (diverge)

**Often leads TO:**
- **[Problem-Solving Methods](Problem_Solving_Methods.md)** - Once problem is framed, apply patterns to solve
- **[Structuring Methods](Structuring_Methods.md)** - Structure the framed problem

---

**Remember:** This is CONVERGENT. If you need DIVERGENT (expanding possibilities), see [Ideation Methods](Ideation_Methods.md).
```

---

### Change 3: Create Ideation Methods

**File:** `Method_Categories/Ideation_Methods.md`

```markdown
# Method Category: Ideation Methods

**Thinking Type:** Divergent (expanding possibilities)

**Question Answered:** "What are all the ways we could approach this?"

**When to Use:** Need to generate possibilities, explore solution space

---

## Divergent vs Convergent

**This is DIVERGENT thinking:**
- Expanding possibilities
- Generating options
- Exploring solution space
- Deferring judgment

**Contrast with [Problem-Framing Methods](Problem_Framing_Methods.md) (convergent):**
- Framing narrows to the problem
- Ideation expands possible solutions

**Typical pattern:** Frame (converge) → Ideate (diverge) → Decide (converge)

---

## Key Methods

### Brainstorming
**Type:** Divergent
**Purpose:** Generate many ideas quickly
**When:** Need creative solutions, stuck in conventional thinking

**Rules:**
1. Defer judgment (no "but that won't work")
2. Quantity over quality
3. Build on others' ideas
4. Encourage wild ideas

**Divergent aspect:** More is better, combine and remix

---

### SCAMPER
**Type:** Divergent
**Purpose:** Generate variations by systematically transforming existing ideas
**When:** Have something that works, need variations

**Prompts:**
- **S**ubstitute: What could we replace?
- **C**ombine: What could we merge?
- **A**dapt: What could we adjust?
- **M**odify: What could we change?
- **P**ut to other use: What else could this do?
- **E**liminate: What could we remove?
- **R**everse: What if we did opposite?

**Divergent aspect:** Each prompt generates new variations

---

### Mind Mapping
**Type:** Divergent
**Purpose:** Explore related concepts, surface connections
**When:** Need to understand relationships, generate associated ideas

**How:**
1. Start with central concept
2. Branch to related ideas
3. Branch from those
4. Look for unexpected connections

**Divergent aspect:** Radiates outward, no linear constraint

---

### Analogical Thinking (Divergent use)
**Type:** Divergent
**Purpose:** Transfer solutions from other domains
**When:** Need fresh perspective

**Prompt:** "What other domain has solved something like this?"

**Examples:**
- "How does nature solve X?"
- "How do other industries handle Y?"
- "What consumer product is similar?"

**Divergent aspect:** Brings in outside ideas

---

[More methods: Six Thinking Hats, Random Input, Provocation, etc.]

---

## Relationship to Other Methods

**Often used AFTER:**
- **[Problem-Framing Methods](Problem_Framing_Methods.md)** - Frame problem first, then ideate solutions

**Often leads TO:**
- **[Decision Methods](Decision_Methods.md)** - Narrow the generated options (converge again)
- **[Structuring Methods](Structuring_Methods.md)** - Organize the ideas

**Alternates WITH:**
- **[Problem-Framing Methods](Problem_Framing_Methods.md)** - Diverge → Converge → Diverge → Converge

---

**Remember:** This is DIVERGENT. If you need CONVERGENT (narrowing to clarity), see [Problem-Framing Methods](Problem_Framing_Methods.md).
```

---

### Change 4: Update CLAUDE.md

Replace Domains section:

```markdown
## System Organization

### Contexts (Where You Are)

**Not sequential** - you can enter any context based on your situation.

| Context | When You're Here | Entry Points |
|---------|------------------|--------------|
| **[Exploring](Contexts/Exploring.md)** | Problem space unclear | Fuzzy problem, need understanding |
| **[Designing](Contexts/Designing.md)** | Solution space unclear | Know problem, need structure |
| **[Building](Contexts/Building.md)** | Executing plan | Have plan, doing work |
| **[Capturing](Contexts/Capturing.md)** | Extracting knowledge | Work done, need to document |

**Examples of non-sequential entry:**
- Bug with clear reproduction? → Building (start fixing)
- Asked to document existing system? → Capturing (start there)
- Boss gives detailed spec? → Designing (skip exploring)

### Tools (What You Need)

**Tools (flat list):**
- **[Problem-Framing Methods](Method_Categories/Problem_Framing_Methods.md)** - Convergent, linear
- **[Ideation Methods](Method_Categories/Ideation_Methods.md)** - Divergent, creative
- **[Research Methods](Method_Categories/Research_Methods.md)** - Inductive, systems
- **[Problem-Solving Methods](Method_Categories/Problem_Solving_Methods.md)** - 12 patterns (mixed modes)
- **[Structuring Methods](Method_Categories/Structuring_Methods.md)** - Analytical, synthetic
- **[Decision Methods](Method_Categories/Decision_Methods.md)** - Convergent, critical
- **[Format Methods](Method_Categories/Format_Methods.md)** - Synthetic
- **[Execution Methods](Method_Categories/Execution_Methods.md)** - Deductive

**See [Thinking Modes](_Reference/Thinking_Modes.md) for details on thinking types.**

**Key:** Any tool can be used in any context. Thinking types help you choose what fits your current need.
```

---

### Change 5: Update README.md

```markdown
## 🗺 How to Navigate

**This is not a sequential process.** Think of it as contexts you might be in and tools you can use.

### Contexts (Where You Are)

You can start anywhere based on your situation:

| Context | When You're Here | Common Entry |
|---------|------------------|--------------|
| **[Exploring](Contexts/Exploring.md)** | Problem unclear, need to understand | Fuzzy problem |
| **[Designing](Contexts/Designing.md)** | Solution unclear, need to structure | Have problem, need plan |
| **[Building](Contexts/Building.md)** | Executing, doing the work | Have plan or just starting |
| **[Capturing](Contexts/Capturing.md)** | Extracting and sharing knowledge | Work done |

**"Tools for thinking, not 'here's how to think'"**

### Tools (What You Need)

Pick tools based on what you need right now, regardless of context:

**Thinking Modes:**
- [Ideation Methods](Method_Categories/Ideation_Methods.md) - Divergent (expand)
- [Problem-Framing Methods](Method_Categories/Problem_Framing_Methods.md) - Convergent (narrow)

**Information & Solutions:**
- [Research Methods](Method_Categories/Research_Methods.md) - Learn about systems
- [Problem-Solving Methods](Method_Categories/Problem_Solving_Methods.md) - Apply patterns

**Organization & Choice:**
- [Structuring Methods](Method_Categories/Structuring_Methods.md) - Organize info
- [Decision Methods](Method_Categories/Decision_Methods.md) - Choose options

**Execution:**
- [Format Methods](Method_Categories/Format_Methods.md) - Templates
- [Execution Methods](Method_Categories/Execution_Methods.md) - Workflows
```

---

## 📋 Implementation Steps

### Phase 1: Restructure Domains → Contexts (2 hours)
- [ ] Rename `Domains/` → `Contexts/`
- [ ] Rename files (remove numbers, new names):
  - `01_Ideation.md` → `Exploring.md`
  - `02_Planning.md` → `Designing.md`
  - `03_Work.md` → `Building.md`
  - `04_Documentation.md` → `Capturing.md`
- [ ] Rewrite each file:
  - Emphasize "context not phase"
  - Add "you can enter here anytime"
  - Show typical subflow but mark as optional
  - Reference tools, not sequence

### Phase 2: Create Thinking Modes Reference (30 min)
- [ ] Create `_Reference/Thinking_Modes.md`
  - Document all thinking modes (divergent/convergent, analytical/synthetic, etc.)
  - Show how they map to methods
  - Provide examples of when each is useful

### Phase 3: Create New Method Categories (3.5 hours)
- [ ] Create `Method_Categories/Problem_Framing_Methods.md` (tag: convergent, linear)
- [ ] Create `Method_Categories/Ideation_Methods.md` (tag: divergent, creative)
- [ ] Create `Method_Categories/Problem_Solving_Methods.md` (tag: varies by pattern)
- [ ] Update `Method_Categories/Research_Methods.md` (tag: inductive, systems)
- [ ] Update all methods to include thinking type tags

### Phase 4: Update References (1.5 hours)
- [ ] Update `CLAUDE.md` (contexts + tools sections)
- [ ] Update `README.md` (contexts + tools sections)
- [ ] Update all context files to reference new method categories
- [ ] Update `_Work/01_Documentation_Philosophy_Alignment.md` if needed

### Phase 5: Update RNA Reference (30 min)
- [ ] Update `RNA/CLAUDE.md` if it references Domains
- [ ] Ensure RNA references Contexts appropriately

### Phase 6: Validation (30 min)
- [ ] Verify no broken links
- [ ] Check: Does it feel non-sequential?
- [ ] Test: Can someone enter "in the middle"?
- [ ] Validate: Convergent vs Divergent clear?

**Total Estimated Time:** ~8 hours

---

## 🎯 Success Criteria

- [ ] No sequence numbers in Contexts
- [ ] Language emphasizes "context not phase"
- [ ] Clear: you can enter any context
- [ ] Convergent (framing) vs Divergent (ideation) distinction clear
- [ ] Method categories grouped meaningfully, not sequentially
- [ ] Philosophy: "Tools for thinking, not 'here's how to think'"
- [ ] Each context shows typical subflow but marks as optional

---

## 💡 Key Phrases to Use

**Avoid:**
- "First, do X"
- "Phase 1"
- "Sequential"
- "After ideation, move to..."

**Use:**
- "You can enter this context when..."
- "Typical subflow (not mandatory)"
- "Often used with..."
- "You might return here from..."
- "Tools for thinking"
- "Context, not phase"

---

**Next:** Review and execute?
