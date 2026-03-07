# Method Category: Problem-Framing Methods

**Thinking Type:** Convergent, Linear

**Question Answered:** "What do we actually want? What are we actually looking at?"

**When to Use:** Problem space is fuzzy, need to clarify what you're solving

---

## 🧭 Convergent vs Divergent

**This is CONVERGENT thinking:**
- Narrowing possibilities
- Finding the core issue
- Clarifying constraints
- Getting specific

**Contrast with [Ideation Methods](Ideation_Methods.md) (divergent):**
- Ideation expands possibilities
- Framing narrows to the real problem

**Often alternate:** Diverge (ideate) → Converge (frame) → Diverge (explore) → Converge (decide)

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on convergent/divergent thinking.**

---

## 🎯 Key Methods

### 5 Whys (Root Cause)

**Type:** Convergent, Linear
**Purpose:** Dig beneath surface problem to find root cause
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

### Fishbone Diagram (Ishikawa)

**Type:** Convergent, Linear
**Purpose:** Trace causes back to categories
**When:** Multiple potential causes, need systematic analysis

**How it works:**
1. Draw problem at "head" of fish
2. Draw 4-6 "bones" for cause categories (People, Process, Technology, Environment, etc.)
3. For each category, brainstorm contributing causes
4. Trace chains back to root causes

**Convergent aspect:** Systematically narrows from broad categories to specific causes

---

### First Principles Thinking (Problem Framing)

**Type:** Convergent
**Purpose:** Strip to fundamental truths, question assumptions
**When:** Challenging conventional approach, need fresh perspective

**How it works:**
1. Identify current approach and assumptions
2. Ask: "What MUST be true?"
3. Strip away assumptions
4. Rebuild from fundamentals
5. Reframe problem based on what's actually required

**Example:**
- Problem: "How do we make our car batteries cheaper?"
- First principles: "What is a battery? Energy storage. What materials provide that?"
- Reframe: "How do we store energy at lowest cost?" (led to different battery chemistry)

**Convergent aspect:** Narrows from convention to fundamental requirements

---

## 🔗 Relationship to Other Methods

**Often used WITH:**
- **[Research Methods](Research_Methods.md)** - Gather info to frame problem accurately
- **[Decision Methods](Decision_Methods.md)** - Choose between framing options
- **[Ideation Methods](Ideation_Methods.md)** - Alternate between frame (converge) and ideate (diverge)

**Often leads TO:**
- **[Problem-Solving Methods](Problem_Solving_Methods.md)** - Once problem is framed, apply patterns to solve
- **[Structuring Methods](Structuring_Methods.md)** - Structure the framed problem

---

## 💡 When to Use

**Use Problem-Framing when:**
- Problem feels fuzzy or unclear
- Multiple stakeholders have different views
- Symptoms are clear but root cause isn't
- Need to clarify scope and constraints
- Starting new project or investigation

**Don't use when:**
- Problem is crystal clear (just solve it)
- Time is critical and any framing is better than none
- Problem will reveal itself through doing (exploratory work)

---

## 🧠 Meta: Understanding Convergent Thinking

**Convergent thinking (this category) is about:**
- Narrowing from many to one
- Finding the specific from the general
- Clarifying and sharpening
- Eliminating options

**When stuck converging:**
- Try diverging first ([Ideation Methods](Ideation_Methods.md)) to generate options
- Break problem into parts ([Structuring Methods](Structuring_Methods.md))
- Gather more info ([Research Methods](Research_Methods.md))
- Switch to different framing method

**Remember:** This is CONVERGENT. If you need DIVERGENT (expanding possibilities), see [Ideation Methods](Ideation_Methods.md).

---

**See also:**
- [Thinking Modes](../_Reference/Thinking_Modes.md) - Vocabulary for types of thinking
- [Ideation Methods](Ideation_Methods.md) - Divergent thinking (expanding)
- [Decision Methods](Decision_Methods.md) - Convergent decision-making
