---
type: Feedback Log
tags: #feedback #iteration #process-improvement
links: [[Meta-Framework Build Tree]], [[Problem Pattern Taxonomy]]
created: 2026-02-27
---



## Comments
- I don't know how to use this. 
- The start-problem should probably ask if there is reference documentation on the systems. I should easily point it to avoid friction rather than re-explaining something that I will ideally have documentation generated for.




# Method Feedback Log

*Track what works, what doesn't, iterate the meta-framework based on real usage*

---

## Purpose

**The meta-framework should improve itself.** This log captures:
- Which patterns/methods you actually use
- How well they work
- What needs refinement
- Process smells in the framework itself

**Use this to iterate** - the framework should get better and simpler over time.

---

## Feedback Template

Copy this for each significant use of the framework:

```markdown
## [Date] - [Pattern/Method Used]

**Problem:** [Brief description]

**Pattern Selected:** [Which pattern from taxonomy]
**Method Used:** [Decomposition + Execution]
**Time Spent:** [Actual time]

### What Worked ✅
-
-

### What Didn't Work ❌
-
-

### Process Smells 🔴
(Framework issues, not problem issues)
-
-

### Improvements 💡
-
-

### Would I Use This Again?
[ ] Yes, exactly as-is
[ ] Yes, with modifications
[ ] Maybe, needs refinement
[ ] No, find different approach

**Modifications needed:**
-
```

---

## Quick Feedback (Faster Version)

For quick reflection without full template:

| Date | Pattern | Time | Rating | Notes |
|------|---------|------|--------|-------|
| 2026-02-27 | Weekly Summary | 10m | ⭐⭐⭐⭐⭐ | Worked great, bullet format perfect |
|  |  |  |  |  |

Rating: ⭐ (bad) to ⭐⭐⭐⭐⭐ (excellent)

---

## Aggregate Insights (Update Monthly)

### Most Used Patterns
1.
2.
3.

### Most Effective Methods
1.
2.
3.

### Common Process Smells
1.
2.
3.

### Framework Changes Made
- [Date]: [What changed and why]
-

---

## Process Smells Checklist

Watch for these in the **framework itself**:

**🔴 Overhead > Value**
- [ ] Spending more time on method selection than work
- [ ] Pattern feels forced
- [ ] Too many steps to get started

**🔴 Pattern Mismatch**
- [ ] Problem doesn't fit any pattern
- [ ] Multiple patterns could apply (unclear)
- [ ] Pattern selected feels wrong mid-work

**🔴 Documentation Debt**
- [ ] Can't find the pattern I need
- [ ] Instructions unclear or incomplete
- [ ] Examples don't match real usage

**🔴 Tool Friction**
- [ ] Skills/commands don't work as expected
- [ ] Prompt generation takes too long
- [ ] Too many manual steps

**🔴 Cognitive Load Increase**
- [ ] Framework makes me think MORE not less
- [ ] Can't remember which pattern to use
- [ ] Decision paralysis

**When you see 3+ smells → framework needs simplification**

---

## Example Feedback Entry

```markdown
## 2026-02-27 - Weekly Summary

**Problem:** Prepare for weekly check-in meeting

**Pattern Selected:** Status Reporting
**Method Used:** /summarize-week command
**Time Spent:** 10 minutes

### What Worked ✅
- Scanned work folders automatically
- Generated bullet points from documents
- Two-tier format (quick + detailed) perfect
- Saved 15-20 minutes vs manual

### What Didn't Work ❌
- First version tried to capture my "voice" via interview
- Too much process overhead
- Q&A wasn't needed - I can add context myself

### Process Smells 🔴
- Over-engineering: Tried to automate "spaces in-between"
- Should have started simpler
- User feedback immediately fixed it

### Improvements 💡
- Simplified to just extract facts from documents
- User adds their own context when presenting
- Keep commands simple by default

### Would I Use This Again?
[X] Yes, exactly as-is

**Status:** Command refined and working. Will use weekly.
```

---

## Reflection Questions (Monthly)

Ask yourself quarterly:

**Usage:**
1. Which patterns did I actually use? (vs planned)
2. Which patterns did I never use? (candidates for removal)
3. Did new patterns emerge from practice?

**Effectiveness:**
1. Which methods saved the most time?
2. Which felt natural vs forced?
3. Where did I revert to "just wing it"?

**Framework Health:**
1. Is it getting simpler or more complex over time?
2. Am I reaching for it or avoiding it?
3. Can I explain it to someone in 5 minutes?

**Evolution:**
1. What should be added?
2. What should be removed?
3. What should be simplified?

---

## Framework Iteration Principles

**Add when:**
- New pattern appears 3+ times
- Clear pain point with no solution
- High ROI (saves significant time)

**Simplify when:**
- Pattern rarely used (< 1x/month)
- Too many overlapping patterns
- Decision paralysis increases
- Overhead > value

**Remove when:**
- Pattern never used in 3+ months
- Consistently feels forced
- Simpler alternative emerges

**The framework should CONTRACT over time, not expand.**

---

## Current Feedback Entries

### 2026-02-27 - Weekly Summary Command

**Rating:** ⭐⭐⭐⭐⭐

**What Worked:**
- Automated work folder scanning
- Bullet point extraction
- Quick glance format

**What Improved:**
- V1: Over-engineered with interview Q&A
- V2: Simplified to facts + user adds context
- Lesson: Start simple, add complexity only if needed

**Status:** Active, working well

---

*Add your feedback entries below as you use the framework*

---
