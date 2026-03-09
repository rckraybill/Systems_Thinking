---
type: Reference
tags: #thinking-modes #cognitive-tools #meta-cognition
purpose: Vocabulary for different types of thinking - helps match mode to situation
---

# Thinking Modes

**Purpose:** Vocabulary for recognizing and choosing different types of thinking.

**Philosophy:** "Tools for thinking, not 'here's how to think'" - these are descriptive, not prescriptive. Use them to recognize what mode you're in or what mode might help.

---

## Core Thinking Modes

### Divergent vs Convergent

**Divergent Thinking** (Expanding)
- **What:** Generate many possibilities, defer judgment, explore widely
- **When:** Need options, stuck, want creativity
- **Feels like:** Brainstorming, "what if?", opening up
- **Methods:** [Ideation Methods](../Method_Categories/Ideation_Methods.md)
- **Examples:** Brainstorming, SCAMPER, mind mapping

**Convergent Thinking** (Narrowing)
- **What:** Narrow to clarity, focus, make choices, get specific
- **When:** Too many options, need decision, want focus
- **Feels like:** Filtering, "which one?", closing in
- **Methods:** [Problem-Framing Methods](../Method_Categories/Problem_Framing_Methods.md), [Decision Methods](../Method_Categories/Decision_Methods.md)
- **Examples:** 5 Whys, JTBD, MCDA

**Typical pattern:** Diverge → Converge → Diverge → Converge (iterate)

---

### Analytical vs Synthetic

**Analytical Thinking** (Breaking Down)
- **What:** Decompose whole into parts, understand components
- **When:** Complex system, need to understand structure
- **Feels like:** Taking apart, dissecting, "what are the pieces?"
- **Methods:** [Structuring Methods](../Method_Categories/Structuring_Methods.md), Problem-Solving (Divide & Conquer)
- **Examples:** MECE decomposition, breaking problem into subproblems

**Synthetic Thinking** (Building Up)
- **What:** Combine parts into whole, create unified view
- **When:** Have pieces, need integration, want big picture
- **Feels like:** Assembling, connecting, "how do these fit together?"
- **Methods:** [Structuring Methods](../Method_Categories/Structuring_Methods.md), [Format Methods](../Method_Categories/Format_Methods.md)
- **Examples:** Creating architecture from components, writing unified doc from notes

**Relationship:** Often alternate - analyze to understand, synthesize to explain

---

### Inductive vs Deductive

**Inductive Thinking** (Specific → General)
- **What:** Observe patterns in examples, derive general rule
- **When:** Have data/examples, need pattern/rule
- **Feels like:** "I see a pattern here...", generalizing
- **Methods:** [Research Methods](../Method_Categories/Research_Methods.md), Problem-Solving (Find Invariant, Analogical)
- **Examples:** "These 5 bugs all have X in common", "Users always do Y first"

**Deductive Thinking** (General → Specific)
- **What:** Apply general rule to specific case
- **When:** Have rule/framework, need to apply it
- **Feels like:** "Given this rule, then...", applying
- **Methods:** [Execution Methods](../Method_Categories/Execution_Methods.md), Problem-Solving (Decompose by Cases)
- **Examples:** "Since we use REST, this endpoint should...", "Given our principles, we should..."

**Relationship:** Inductive builds rules, deductive applies them

---

### Systems vs Linear

**Systems Thinking** (Holistic)
- **What:** See interconnections, feedback loops, emergent properties
- **When:** Need to understand relationships, indirect effects
- **Feels like:** "Everything affects everything", web of connections
- **Methods:** [Research Methods](../Method_Categories/Research_Methods.md) (system mapping), Decision Lenses
- **Examples:** "If we change X, that affects Y, which feeds back to Z"

**Linear Thinking** (Sequential)
- **What:** Trace cause-effect chains, follow steps
- **When:** Need to understand direct causation
- **Feels like:** "A causes B causes C", straightforward chain
- **Methods:** [Problem-Framing Methods](../Method_Categories/Problem_Framing_Methods.md) (5 Whys), Problem-Solving (Work Backwards)
- **Examples:** "This bug happens because...", step-by-step procedures

**Relationship:** Both useful - linear for tracing paths, systems for seeing whole

---

### First Principles vs Analogical

**First Principles Thinking** (From Fundamentals)
- **What:** Strip to fundamental truths, rebuild from basics
- **When:** Challenging assumptions, want fresh perspective
- **Feels like:** "What MUST be true?", starting from zero
- **Methods:** [Problem-Framing Methods](../Method_Categories/Problem_Framing_Methods.md), Problem-Solving
- **Examples:** "Forget how it's always been done, what's actually required?"

**Analogical Thinking** (From Similarities)
- **What:** Transfer solutions from other domains
- **When:** Have precedent, can leverage existing solutions
- **Feels like:** "This is like...", recognizing patterns
- **Methods:** Problem-Solving (Analogical Reasoning, Reduce/Transform)
- **Examples:** "This is really a graph problem", "Nature solves this with..."

**Relationship:** First principles when no good analog, analogical when similar problem solved

---

### Critical vs Creative

**Critical Thinking** (Evaluating)
- **What:** Assess quality, find flaws, judge merit
- **When:** Need to evaluate options, ensure quality
- **Feels like:** "Is this good?", "What's wrong with this?", skeptical
- **Methods:** [Decision Methods](../Method_Categories/Decision_Methods.md), code review, pre-mortem
- **Examples:** Evaluating proposals, finding edge cases, assessing tradeoffs

**Creative Thinking** (Generating)
- **What:** Generate novel ideas, combine unexpectedly
- **When:** Need innovation, stuck in conventional thinking
- **Feels like:** "What if we...", playful, experimental
- **Methods:** [Ideation Methods](../Method_Categories/Ideation_Methods.md)
- **Examples:** Brainstorming, lateral thinking, novel solutions

**Relationship:** Separate them - don't critique while generating, don't generate while evaluating

---

## How to Use This

### Recognizing Your Current Mode
Ask yourself:
- Am I expanding options (divergent) or narrowing to one (convergent)?
- Am I breaking things apart (analytical) or putting together (synthetic)?
- Am I finding patterns (inductive) or applying rules (deductive)?
- Am I seeing connections (systems) or tracing chains (linear)?
- Am I starting from scratch (first principles) or using precedent (analogical)?
- Am I judging (critical) or creating (creative)?

### Switching Modes When Stuck
**If stuck because:**
- Too many options → Try convergent thinking
- No options → Try divergent thinking
- Can't see structure → Try analytical thinking
- Parts don't connect → Try synthetic thinking
- No pattern clear → Try systems thinking (step back)
- Too complex → Try linear thinking (trace one path)
- Assumptions feel wrong → Try first principles
- Reinventing wheel → Try analogical
- Everything looks good → Try critical
- Nothing works → Try creative

### Matching Mode to Context

| Context | Useful Modes |
|---------|--------------|
| **Exploring** | Divergent, inductive, systems, first principles |
| **Designing** | Convergent, synthetic, deductive, systems |
| **Building** | Deductive, analytical, linear |
| **Capturing** | Synthetic, analytical, convergent |

**But:** Any mode can be useful in any context - these are tendencies, not rules.

---

## Combining Modes

Most effective thinking combines modes:

**Example: Debugging**
1. Systems thinking → understand context
2. Analytical → isolate component
3. Inductive → pattern from symptoms
4. First principles → what must be true?
5. Convergent → narrow to root cause
6. Creative → generate fixes
7. Critical → evaluate fixes
8. Deductive → apply solution

**Example: Architecture Decision**
1. Divergent → generate options
2. Analogical → find precedents
3. Analytical → break down tradeoffs
4. Systems → see indirect effects
5. Critical → evaluate each
6. Convergent → choose one
7. Synthetic → document unified design

---

## Modes Aren't Fixed

**You're not "a divergent thinker" or "a systems thinker"** - you use different modes at different times.

**Skill is in:**
- Recognizing what mode you're in
- Recognizing what mode would help
- Switching deliberately

**Don't force a mode** - if it's not helping, try another.

---

## Relationship to Method Categories

| Method Category | Primary Modes | Why |
|----------------|---------------|-----|
| **Problem-Framing** | Convergent, Linear | Narrowing to clarity, tracing causes |
| **Ideation** | Divergent, Creative | Expanding possibilities, generating |
| **Research** | Inductive, Systems | Finding patterns, seeing connections |
| **Problem-Solving** | Mixed | Different patterns use different modes |
| **Structuring** | Analytical, Synthetic | Breaking down and building up |
| **Decision** | Convergent, Critical | Choosing, evaluating |
| **Format** | Synthetic | Combining into coherent whole |
| **Execution** | Deductive | Applying frameworks/plans |

**See individual method categories for specific mode tags.**

---

## Further Reading

**Classic sources:**
- **Divergent/Convergent:** Guilford (1956), creativity research
- **Systems Thinking:** Peter Senge, Donella Meadows
- **First Principles:** Richard Feynman, Elon Musk
- **Fast/Slow Thinking:** Daniel Kahneman (Thinking, Fast and Slow)
- **Critical Thinking:** Cognitive biases, logic, skepticism

**Not included here (but related):**
- Fast vs Slow (intuitive vs deliberate) - Kahneman's System 1/System 2
- Concrete vs Abstract (specific vs general)
- Lateral vs Vertical (Bono's lateral thinking)

**Why not included:** The modes above are most actionable for choosing methods. The others are useful but less directly tied to method selection.

---

**Last Updated:** 2026-03-07
**Purpose:** Vocabulary for thinking about thinking - helps match mode to situation
**Philosophy:** Descriptive, not prescriptive. Tools for thinking.
