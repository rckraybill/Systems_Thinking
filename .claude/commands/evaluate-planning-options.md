---
description: "Evaluate existing plan format and recommend alternatives"
argument-hint: "<plan-path> [--optimize-for <purpose>]"
---

# Evaluate Planning Options

## Purpose
Analyze an existing project plan's format and recommend alternative planning formats based on project characteristics using the Planning Format Alternatives framework.

## Instructions

### 1. Parse Input
```
Required: Path to existing plan file
Optional: --optimize-for [handoff|coordination|tracking|strategy|validation]
```

### 2. Read Required Files
- Read the existing plan file at provided path
- Read framework: `/Users/rkraybill/Documents/Professional/__Projects/Systems_Thinking/_High_Level/Planning Format Alternatives.md`

### 3. Analyze Project Characteristics

Extract and characterize:

**Purpose**: What is this plan for?
- Strategy communication (explain why/approach)
- Team coordination (who does what when)
- Progress tracking (status updates)
- Handoff documentation (someone else will execute)
- Validation/experimentation (test approach)

**Team Size**:
- Solo work
- Small team (2-3 people)
- Large team (4+ people)

**Uncertainty Level**:
- High (research, exploration, unknowns)
- Medium (some unknowns, mostly clear)
- Low (well-understood, execution-ready)

**Dependencies**:
- Simple (sequential or independent tasks)
- Complex (many interdependencies, critical path matters)

**Stakeholders**:
- Who reads this plan?
- What do they care about? (outcomes, process, status, risks)

**Current Format Analysis**:
- What format is currently used?
- What does it optimize for?
- What are its strengths?
- What are its weaknesses?

### 4. Apply Decision Framework

Use the decision tree from Planning Format Alternatives:

```
What's the primary purpose?
├─ Communicate strategy/why → Outcome-Driven or Jobs-to-be-Done
├─ Coordinate team → Dependency Graph or Table-Based
├─ Track progress → Table-Based or Phase-Based
├─ Handoff to someone else → Context-Action-Result or Phase-Based
└─ Validate approach → Hypothesis-Driven

Is it high-stakes?
├─ YES: Add explicit verification, gates, rollback plans
└─ NO: Simpler format acceptable

Is it exploratory?
├─ YES: Hypothesis-Driven or Outcome-Driven
└─ NO: More structured format

Is it parallelizable?
├─ YES: Dependency Graph or Table-Based
└─ NO: Sequential format (Phase-Based, CAR)

Is domain complex?
├─ YES: Context-Action-Result (more detail needed)
└─ NO: Simpler format (Outcome-Driven)

Is it recurring?
├─ YES: Table-Based (track status over time)
└─ NO: One-time format
```

### 5. Recommend 2-3 Formats

For each recommended format, provide:

**Format Name**: [Name from framework]

**Why This Fits**:
- 🟢 Signal 1: [Specific characteristic that matches]
- 🟢 Signal 2: [Another match]
- 🟢 Signal 3: [Another match]

**Structure Example** (applied to their project):
```markdown
[Show actual structure with their task names/phases]
```

**Strengths**:
- ✅ [Benefit 1]
- ✅ [Benefit 2]

**Weaknesses**:
- ❌ [Limitation 1]
- ❌ [Limitation 2]

**Ranking**:
- Primary: [Best fit format]
- Secondary: [Good alternative]
- Skip: [Why not recommend third option]

### 6. Offer to Rewrite

Conclude with:
```
Would you like me to rewrite your plan in:
1. [Primary format]
2. [Secondary format]

So you can compare them side-by-side?
```

## Output Format

```markdown
## 🔍 Project Analysis

**Current Format**: [Identified format or "Custom"]
**Project Characteristics**:
- Purpose: [Primary purpose]
- Team: [Solo/Small/Large]
- Uncertainty: [High/Medium/Low]
- Dependencies: [Simple/Complex]
- Stakeholders: [Who and what they care about]

**Current Format**:
- Optimizes for: [What it does well]
- Strengths: [List]
- Weaknesses: [List]

---

## 🎯 Decision Framework Application

[Walk through decision tree, showing reasoning at each step]

---

## 📋 Recommended Formats

### ✅ Format 1: [Name] (Primary Recommendation)
[Full analysis with Why/Structure/Strengths/Weaknesses]

### ✅ Format 2: [Name] (Alternative)
[Full analysis]

### ❌ Format 3: [Name] (Skip)
[Why this doesn't fit as well]

---

## 🎲 My Recommendation

Primary: [Format 1] because [concise reasoning]

Secondary: [Format 2] because [concise reasoning]

---

## 🤔 Next Steps

Would you like me to rewrite your plan in [Format 1] and [Format 2] so you can compare them side-by-side?
```

## Usage Examples

### Example 1: Basic Evaluation
```
/evaluate-planning-options /Users/rkraybill/Repo/RNA/_Work/37_Bigtable_Migration/07_Research_Refactor/ralph-builder/plan.md
```

### Example 2: Optimize for Specific Purpose
```
/evaluate-planning-options /path/to/plan.md --optimize-for handoff
```

### Example 3: For Strategic Planning
```
/evaluate-planning-options /path/to/strategy.md --optimize-for strategy
```

## Tips

**Reading the Current Plan**:
- Look for implicit format patterns (numbered tasks, phases, tables, dependencies)
- Note what's present (verification criteria, estimates, owners, phases)
- Note what's missing (context, dependencies, success criteria)

**Applying the Framework**:
- Use the decision tree systematically (don't skip steps)
- Look for multiple signals (one signal isn't enough)
- Consider the user's stated goals vs. what the plan reveals

**Making Recommendations**:
- Always recommend 2-3 formats (gives user choice)
- Show structure examples with their actual content (not generic templates)
- Be honest about trade-offs (no perfect format)
- Rank clearly (primary/secondary/skip)

**Common Pitfalls**:
- Don't assume current format is wrong (might be optimal)
- Don't recommend formats just because they're interesting
- Don't over-engineer simple plans
- Do ask about optimization goals if unclear

**When Format is Already Good**:
If current format is optimal, say so! Then suggest minor improvements rather than full rewrites.

## Framework Reference

This skill uses: **Planning Format Alternatives.md**
Location: `/Users/rkraybill/Documents/Professional/__Projects/Systems_Thinking/_High_Level/Planning Format Alternatives.md`

**7 Formats Available**:
1. **Outcome-Driven** - Start with end state, work backward
2. **Phase-Based with Gates** - Staged execution with go/no-go decisions
3. **Dependency Graph** - Map dependencies, parallelize work
4. **Hypothesis-Driven** - Experiment-based validation
5. **Context-Action-Result** - Explicit state transitions for handoffs
6. **Jobs-to-be-Done** - Capability-focused, value-driven
7. **Table-Based** - Scannable, trackable, status-oriented

## Philosophy

**Format Serves Content, Not Vice Versa**
- If format makes planning harder, it's wrong
- Simple plans don't need complex formats
- Complex projects benefit from structured formats
- One size does NOT fit all

**Iterate, Don't Perfect**
- It's okay to switch formats mid-project
- Start simple, add structure as needed
- Plans evolve, formats should too

**Match Format to Phase**
- Research phase: Hypothesis-Driven
- Execution phase: Table-Based or Dependency Graph
- Handoff phase: Context-Action-Result
- Strategy phase: Outcome-Driven

## Related Tools

- **create-plan** (future): Create plans from scratch using format framework
- **start-problem**: Problem-solving framework (includes planning patterns)
- **consolidate-work**: Extract learnings from completed work

## Note

This skill is for **evaluating existing plans only**. For creating plans from scratch, use a different workflow (TBD).

---

*Format is a tool, not a constraint. Choose what makes the work easier.*
