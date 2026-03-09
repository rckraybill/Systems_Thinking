---
type: Quick Reference
tags: #cheat-sheet #pattern-matching #decision-guide
links: [[Problem Pattern Taxonomy]], [[Starting Workflow - Problem to Execution]], [[Core 10 Frameworks]], [[Lexicon]]
created: 2026-02-27
---

# Quick Reference: Pattern Matching

*One-page guide for "I have X problem → use Y pattern/method"*

---

## 📚 Essential Links

**Start Here:**
- [[Core 10 Frameworks]] - Master these 10 frameworks first (handles 80% of problems)
- [[Boilerplate Prompts - Core 10]] - Copy-paste templates
- [[Lexicon - Terminology Guide]] - Clear definitions (confused by terms? Start here!)

**Detailed Guides:**
- [[Problem Pattern Taxonomy]] - Full pattern library
- [[Domain Theories and Frameworks]] - 50+ frameworks reference
- [[Starting Workflow - Problem to Execution]] - How to use this framework

---

## Fast Pattern Matching

### If you're doing... → Use this pattern

| Your Work | Pattern | Decomposition | Execution | Time |
|-----------|---------|---------------|-----------|------|
| **PR review** | Code Review | - | Long-context | 30-60m |
| **Unfamiliar repo PR** | Code Review | - | Long-context + exploration | 1-2h |
| **"Why is X slow?"** | Performance Optimization | Constraint-Based | ReAct | 2-4h |
| **System architecture** | Architecture Design | Domain-Driven | Multi-Agent or HITL | 4-8h |
| **"How does X work?"** | Code Exploration | - | Long-context | 30m-2h |
| **New feature (clear spec)** | Code Development | Atomic Tasks | Ralph Loop | Varies |
| **Bug in production** | Incident Response | Hypothesis-Driven | ReAct | 1-4h |
| **Consolidate docs** | Documentation | Diátaxis + MECE | Task list | 2-4h |
| **Large-scale planning** | Strategic Planning | Dependency-First | Multi-Agent or HITL | 4-8h |
| **Research unknown** | Research & Analysis | Risk-Driven | Long-context | 2-8h |
| **Choose between options** | Decision Making | Multi-Criteria | Tree-of-Thought | 1-2h |
| **Meeting prep** | Status Reporting | - | `/summarize-week` | 5-10m |
| **Understanding large system** | System Comprehension | - | Long-context + mapping | 2-4h |
| **Scattered work folders** | Knowledge Consolidation | MECE | Task list | 2-4h |

---

## Decision Tree (Visual)

```
What are you doing?

├─ EXPLORING / UNDERSTANDING
│  ├─ Code? → Long-context conversation
│  ├─ System? → System mapping + long-context
│  ├─ Research? → Risk-driven + long-context
│  └─ Decision? → Multi-criteria matrix
│
├─ BUILDING / EXECUTING
│  ├─ Clear spec? → Atomic tasks + Ralph Loop
│  ├─ Vague spec? → Risk-driven exploration first
│  ├─ Architecture? → 7-step canvas + HITL
│  └─ Large project? → Dependency-first + multi-agent
│
├─ FIXING / INVESTIGATING
│  ├─ Bug? → Hypothesis-driven + ReAct
│  ├─ Performance? → Constraint-based + ReAct
│  └─ Production incident? → Incident response
│
├─ ORGANIZING / DOCUMENTING
│  ├─ Consolidate docs? → Diátaxis framework
│  ├─ Scattered work? → MECE consolidation
│  └─ Weekly summary? → /summarize-week skill
│
└─ REVIEWING / EVALUATING
   ├─ PR? → Long-context review
   ├─ Code quality? → Layered review
   └─ Decision? → Decision matrix
```

---

## Method Combinations Cheat Sheet

### Common Combinations

**Clear Execution (your default)**
- Decomposition: Atomic Tasks
- Execution: Ralph Loop
- When: Well-scoped code work

**Exploration Mode**
- Decomposition: Risk-Driven
- Execution: Long-context
- When: Unclear requirements, research

**Complex Architecture**
- Decomposition: Domain-Driven
- Execution: Multi-Agent or HITL
- When: Multiple domains, high stakes

**Performance Work**
- Decomposition: Constraint-Based
- Execution: ReAct (measure → fix → measure)
- When: Finding bottlenecks

**Strategic Planning**
- Decomposition: Dependency-First
- Execution: HITL
- When: Large-scale, many dependencies

---

## Fast-Track Checklist

### Do you have one of these? → Skip pattern matching

- [ ] PR review → `/review-pr` or long-context
- [ ] Weekly check-in → `/summarize-week`
- [ ] Unfamiliar repo → Exploration mode
- [ ] "How does X work?" → Long-context
- [ ] Feature with spec → Atomic + Ralph
- [ ] Production bug → Incident response
- [ ] Docs to consolidate → Diátaxis template

---

## Your Personal Top 5 (Customize This)

Track your most common patterns and customize:

1. _________________ → Pattern: _______ Method: _______
2. _________________ → Pattern: _______ Method: _______
3. _________________ → Pattern: _______ Method: _______
4. _________________ → Pattern: _______ Method: _______
5. _________________ → Pattern: _______ Method: _______

Once you know your top 5, create fast-tracks for them.

---

## When Pattern Doesn't Fit

**Red flags:**
- Pattern feels forced
- Too much setup overhead
- Spending more time on method than work
- Can't clearly state success criteria

**What to do:**
- Step back to long-context exploration
- Document the mismatch (new pattern?)
- Simplify - maybe you don't need a pattern

**Remember:** Not every problem needs a framework.

---

## Quick Decision Rules

**Use Long-Context when:**
- Exploring or learning
- Unclear requirements
- Interactive debugging
- Need to maintain thread of thought

**Use Atomic + Ralph when:**
- Clear spec
- Code generation
- Repeatable tasks
- Need fresh context per iteration

**Use HITL when:**
- High stakes
- Needs human judgment at decision points
- Learning/validating approach

**Use Fast-Track when:**
- You've done this before
- Pattern is obvious
- Have a template/skill

---

## The "Spaces In-Between" Test

**If you can answer these, pattern will work:**
1. What's the input?
2. What's the output?
3. How do I verify success?
4. What decisions need my judgment vs AI can handle?

**If you can't answer → back to exploration mode**

---

## Meta-Tip

**Start simple:**
1. Try long-context first (just talk it through)
2. If that feels messy → pick a pattern
3. If pattern feels heavy → simplify

**The pattern should make work easier, not harder.**

---

*Print this. Pin it up. Reference when stuck on "what do I do next?"*
