---
type: Meta-Framework
tags: #planning #formats #project-management #decision-space
links: [[Method Alternatives]], [[Problem Pattern Taxonomy]], [[Atomic Task Theory]]
created: 2026-03-02
---

# Planning Format Alternatives

*Different ways to structure project plans - choosing the right format for the work*

---

## 🎯 Philosophy

Plans are **communication artifacts** that serve multiple purposes:
1. **Clarity**: What are we doing and why?
2. **Coordination**: Who does what, when?
3. **Progress tracking**: How do we know we're on track?
4. **Decision making**: What's blocked, what needs attention?

Different formats optimize for different goals. The key is knowing **when to use which format**.

---

## The Format Spectrum

```
Flexible ←──────────────────────────────→ Structured
Narrative                                  Tabular

Exploratory ←──────────────────────────→ Execution-Ready
Discovery                                  Tasks

Outcome-Focused ←──────────────────────→ Activity-Focused
Goals                                      Steps
```

---

## 1️⃣ Outcome-Driven Format

### Philosophy
Start with the **end state**, work backward to tasks. Focus on **what changes** rather than what you do.

### Best For
- Projects with clear success criteria
- When stakeholders care about results, not process
- When multiple paths could achieve the goal
- Strategic initiatives where "how" is flexible

### Trade-offs
- ✅ Forces clarity on what "done" means
- ✅ Allows flexibility in execution
- ❌ Can feel abstract early in planning
- ❌ Less useful for step-by-step coordination

### Format Structure
```markdown
# [Project Name]

## Desired Outcome
[What does "done" look like? What changes in the world?]

## Success Criteria
- [ ] [Measurable criterion 1]
- [ ] [Measurable criterion 2]

## Current State → Target State
**Current**: [Where we are]
**Target**: [Where we want to be]
**Gap**: [What needs to change]

## Approach
[High-level strategy - how we'll close the gap]

## Tasks
1. **[Task Name]**
   - What: [What gets done]
   - Why: [Why this task matters for outcome]
   - Done when: [Verification criteria]
   - Depends on: [Prerequisites]
```

### When to Use This Format

**Use when:**
- 🟢 Success criteria are clear but path is uncertain
- 🟢 Stakeholders need to understand "why" not just "what"
- 🟢 Team has autonomy to choose implementation approach
- 🟢 Multiple solutions could work

**Don't use when:**
- 🔴 Process compliance matters (need explicit steps)
- 🔴 Handoff to someone unfamiliar (need more guidance)
- 🔴 Dependencies are complex (need explicit graph)
- 🔴 Team needs prescriptive instructions

### Cues to Recognize
- "We know what good looks like, but not how to get there"
- "There are multiple ways to solve this"
- "I need to explain the 'why' to stakeholders"
- "The approach might change as we learn"

---

## 2️⃣ Phase-Based with Decision Gates

### Philosophy
Break work into **phases** with explicit **go/no-go decisions** between them. Emphasize learning and risk reduction.

### Best For
- Projects with high uncertainty
- When early phases inform later phases
- Staged rollouts or migrations
- Research → Design → Implementation workflows

### Trade-offs
- ✅ Forces thinking about checkpoints
- ✅ Natural rhythm for progress reviews
- ✅ Easy to stop/pivot if phase fails
- ❌ Can feel bureaucratic for simple projects
- ❌ Artificial boundaries if work is continuous

### Format Structure
```markdown
# [Project Name]

## Overview
[What we're doing and why]

## Phase 1: [Phase Name]
**Goal**: [What this phase achieves]
**Duration**: [Estimate]

### Tasks
- [ ] Task 1.1
- [ ] Task 1.2

### Exit Criteria
- [ ] [Must achieve before proceeding]

### Decision Gate
**Question**: Should we proceed to Phase 2?
**Success**: [What indicates yes]
**Failure**: [What indicates no/pivot]

---

## Phase 2: [Phase Name]
[Repeat structure]
```

### When to Use This Format

**Use when:**
- 🟢 Early work informs later decisions (research → design)
- 🟢 Significant risk or uncertainty
- 🟢 Stakeholder approvals needed at milestones
- 🟢 Pilot/experiment before full rollout
- 🟢 Long project that needs periodic check-ins

**Don't use when:**
- 🔴 All work is already well-understood
- 🔴 Tasks are independent (no learning between phases)
- 🔴 Need to move fast without gates
- 🔴 Phases would be artificial/forced

### Cues to Recognize
- "We should validate this before going further"
- "Let's do a pilot first"
- "We need a checkpoint to decide if we continue"
- "This is a multi-stage rollout"
- "Research will tell us what to build"

---

## 3️⃣ Dependency Graph / Bottom-Up

### Philosophy
Map **task dependencies explicitly**, identify critical path, **parallelize** what can be parallelized.

### Best For
- Complex projects with many interdependencies
- Team coordination (who's blocked by whom)
- Critical path optimization
- Resource allocation across parallel tracks

### Trade-offs
- ✅ Visualizes bottlenecks immediately
- ✅ Enables parallel work
- ✅ Shows critical path clearly
- ❌ Upfront effort to map dependencies
- ❌ Can be overwhelming for large projects
- ❌ Maintenance burden if scope changes

### Format Structure
```markdown
# [Project Name]

## Objective
[What we're accomplishing]

## Task Graph

### Foundation (No Dependencies)
T1: [Task] → Enables: T4, T5
T2: [Task] → Enables: T3, T6

### Mid-Layer (Depends on Foundation)
T4: [Task] → Depends: T1 → Enables: T8
T5: [Task] → Depends: T1 → Enables: T8

### Integration (Depends on Mid-Layer)
T8: [Task] → Depends: T4, T5

## Execution Order
**Parallel Track 1**: T1 → T4 → T8
**Parallel Track 2**: T2 → T3 → T7 → T9
**Critical Path**: [Longest path - determines timeline]

## Parallelization Opportunities
- T4, T5, T6 can run simultaneously (after T1, T2, T3)
```

### When to Use This Format

**Use when:**
- 🟢 Multiple people/teams working on same project
- 🟢 Dependencies are complex and non-obvious
- 🟢 Need to optimize timeline (find critical path)
- 🟢 Resources constrained (need to allocate carefully)
- 🟢 High coordination overhead

**Don't use when:**
- 🔴 Project is sequential by nature (step 1 → 2 → 3)
- 🔴 Solo work (no parallelization benefit)
- 🔴 Dependencies are obvious
- 🔴 Scope is very fluid (graph will change constantly)

### Cues to Recognize
- "Who's blocking whom?"
- "Can we parallelize this work?"
- "What's the critical path?"
- "When can person X start their part?"
- "We have 3 engineers, how do we split this?"

---

## 4️⃣ Hypothesis-Driven / Experiment

### Philosophy
Treat plan as a **series of experiments** to validate approach. Emphasize **learning** over execution.

### Best For
- Research projects
- Prototyping/proof-of-concepts
- High uncertainty about feasibility
- Exploring new technologies or approaches

### Trade-offs
- ✅ Makes assumptions explicit
- ✅ Forces thinking about validation
- ✅ Easy to pivot when assumptions wrong
- ✅ Scientific rigor
- ❌ Overhead for well-understood work
- ❌ Can feel over-engineered for simple projects

### Format Structure
```markdown
# [Project Name]

## Problem Statement
[What problem are we solving?]

## Hypothesis
"We believe that [approach] will [outcome] because [reasoning]"

## Assumptions to Validate
1. **Assumption**: [Key assumption]
   - **Test**: [How we'll validate]
   - **If wrong**: [What we'd do instead]

## Experiments (in order)

### Experiment 1: [Name]
**Question**: [What are we testing?]
**Method**: [How we'll test it]
**Success looks like**: [Criteria]
**If successful**: → Proceed to Experiment 2
**If failed**: → [Pivot plan]

### Experiment 2: [Name]
[Repeat structure]
```

### When to Use This Format

**Use when:**
- 🟢 High technical uncertainty (Will this even work?)
- 🟢 Evaluating new technologies or approaches
- 🟢 Research or exploration work
- 🟢 Proof-of-concept or spike work
- 🟢 Need to de-risk before committing resources

**Don't use when:**
- 🔴 Approach is well-understood (no hypotheses to test)
- 🔴 Just executing known work
- 🔴 No meaningful decision points
- 🔴 Assumptions are already validated

### Cues to Recognize
- "We need to validate that X is possible"
- "I'm not sure if this approach will work"
- "Let's spike this first"
- "We're exploring whether..."
- "This is a proof-of-concept to see if..."

---

## 5️⃣ Context-Action-Result (CAR)

### Philosophy
For each task, define **context** (starting state), **action** (what we do), and **result** (ending state).

### Best For
- Handoff documentation
- Complex sequential work
- When each step transforms state
- Teaching/training (shows thinking process)

### Trade-offs
- ✅ Makes state transitions explicit
- ✅ Easy to verify completion (check result state)
- ✅ Good for handoffs (recipient knows starting point)
- ✅ Shows risks per task
- ❌ Verbose (more writing than other formats)
- ❌ Can feel heavy for simple tasks

### Format Structure
```markdown
# [Project Name]

## Goal
[Ultimate goal]

## Tasks

### 1. [Task Name]
**Context**: [Starting conditions, what exists now]
**Action**: [What we'll do]
**Result**: [What will exist after, how we verify]
**Effort**: [Estimate]
**Risks**: [What could go wrong]

### 2. [Task Name]
**Context**: [Including: "After completing Task 1..."]
**Action**: [What we'll do]
**Result**: [What will exist after]
**Effort**: [Estimate]
**Risks**: [What could go wrong]
```

### When to Use This Format

**Use when:**
- 🟢 Handing off to someone else (context helps them start)
- 🟢 Complex state transformations
- 🟢 Each step depends on previous state
- 🟢 Need to document risks per task
- 🟢 Training or documentation purposes

**Don't use when:**
- 🔴 Tasks are independent (context doesn't change)
- 🔴 Simple, obvious work
- 🔴 Need brevity over detail
- 🔴 Doing the work yourself (you know the context)

### Cues to Recognize
- "Someone else will do this, I need to explain it"
- "Each step transforms the system state"
- "We need to document what good looks like at each stage"
- "There are risks we should call out"
- "This is complex sequential work"

---

## 6️⃣ Jobs-to-be-Done / Capability-Focused

### Philosophy
Organize by **capabilities** or **outcomes**, not tasks. Focus on what the system can do after each piece of work.

### Best For
- Product development
- Building platforms or tools
- When stakeholders care about capabilities, not implementation
- Incremental delivery of value

### Trade-offs
- ✅ Aligns with user/stakeholder value
- ✅ Natural incremental delivery
- ✅ Easy to prioritize (most important capability first)
- ❌ Less prescriptive about implementation
- ❌ Can hide complexity of individual tasks
- ❌ Requires translating capabilities → tasks

### Format Structure
```markdown
# [Project Name]

## Jobs to Be Done
When [situation], we need to [capability], so that [benefit]

## Capabilities to Build

### Capability 1: [Name]
**Current State**: [What we can't do now]
**Target State**: [What we'll be able to do]

**Work Required**:
- [ ] [Atomic work item 1]
- [ ] [Atomic work item 2]

**Verification**: [How we test this capability works]

### Capability 2: [Name]
[Repeat structure]
```

### When to Use This Format

**Use when:**
- 🟢 Building products or platforms
- 🟢 Incremental delivery matters (ship capability 1, then 2, etc.)
- 🟢 Stakeholders think in terms of "what can it do?"
- 🟢 Prioritization based on user value
- 🟢 Multiple features/capabilities in one project

**Don't use when:**
- 🔴 Single-purpose project (only one capability)
- 🔴 Internal refactoring (no user-visible capabilities)
- 🔴 Implementation details matter more than outcomes
- 🔴 Not building a system with capabilities

### Cues to Recognize
- "What can users do after this?"
- "We're building a platform/tool/system"
- "We want to ship value incrementally"
- "Prioritize by user impact"
- "When X happens, the system should be able to Y"

---

## 7️⃣ Table-Based / Tabular

### Philosophy
Tasks as **rows**, attributes as **columns**. Scannable, sortable, trackable.

### Best For
- Progress tracking
- Multi-person coordination
- When you need to sort/filter (by owner, status, priority)
- Dashboards and status reports

### Trade-offs
- ✅ Extremely scannable
- ✅ Easy to track progress (% complete)
- ✅ Good for status updates
- ✅ Tools support (spreadsheets, project mgmt software)
- ❌ Loses narrative context
- ❌ Doesn't show dependencies well
- ❌ Can feel mechanical/soulless

### Format Structure
```markdown
# [Project Name]

## Objective
[Brief description]

## Tasks

| ID | Task | Owner | Status | Dependencies | Verification | Est |
|----|------|-------|--------|--------------|--------------|-----|
| T1 | [Task name] | Alice | Done | - | [Criteria] | 2d |
| T2 | [Task name] | Bob | In Progress | T1 | [Criteria] | 3d |
| T3 | [Task name] | Alice | To Do | T1, T2 | [Criteria] | 5d |
| T4 | [Task name] | - | Blocked | T3 | [Criteria] | 1d |

## Status Summary
- Total: 10 tasks
- Done: 4 (40%)
- In Progress: 3 (30%)
- Blocked: 1 (10%)
- To Do: 2 (20%)
```

### When to Use This Format

**Use when:**
- 🟢 Multiple people need to track progress
- 🟢 Regular status updates required
- 🟢 Need to sort/filter (by owner, by status, by priority)
- 🟢 Project management tools (Jira, Asana, Notion)
- 🟢 Large number of tasks (easier to scan)

**Don't use when:**
- 🔴 Solo work (overhead not worth it)
- 🔴 Narrative/context matters (tables lose story)
- 🔴 Complex dependencies (hard to represent in table)
- 🔴 Exploratory work (too rigid)

### Cues to Recognize
- "We need a dashboard"
- "Who's working on what?"
- "What's the % complete?"
- "Show me all blocked tasks"
- "I need to report status to stakeholders"

---

## 📊 Format Decision Matrix

| Format | Best For | Narrative | Trackable | Flexible | Handoff-Ready | Tool Support |
|--------|----------|-----------|-----------|----------|---------------|--------------|
| **Outcome-Driven** | Strategy | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Phase-Based** | Staged rollouts | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Dependency Graph** | Team coordination | ⭐ | ⭐⭐ | ⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Hypothesis-Driven** | Research | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| **Context-Action-Result** | Documentation | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐ |
| **Jobs-to-be-Done** | Product dev | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Table-Based** | Status tracking | ⭐ | ⭐⭐⭐ | ⭐ | ⭐⭐ | ⭐⭐⭐ |

---

## 🤔 Format Selection Decision Tree

```
What's the primary purpose?

┌─ Communicate strategy/why
│  └─> Outcome-Driven or Jobs-to-be-Done
│
┌─ Coordinate team
│  └─> Dependency Graph or Table-Based
│
┌─ Track progress
│  └─> Table-Based or Phase-Based
│
┌─ Handoff to someone else
│  └─> Context-Action-Result or Phase-Based
│
┌─ Validate approach
│  └─> Hypothesis-Driven
│
└─ Execute known work
   └─> Any format (choose by team preference)
```

---

## 🔄 Hybrid Approaches

You can **combine formats**:

### Example 1: Phase-Based + Dependency Graph
```markdown
## Phase 1: Foundation
[Dependency graph for Phase 1 tasks]

## Decision Gate
[Go/no-go]

## Phase 2: Integration
[Dependency graph for Phase 2 tasks]
```

### Example 2: Outcome-Driven + Table
```markdown
## Desired Outcome
[Clear success criteria]

## Tasks to Achieve Outcome
[Table with task tracking]
```

### Example 3: Hypothesis-Driven + CAR
```markdown
## Experiment 1: Validate Approach
[Hypothesis and test plan]

### Tasks
1. [Task with Context-Action-Result format]
```

---

## 🎯 Format Selection by Project Type

| Project Type | Recommended Format | Alternative |
|--------------|-------------------|-------------|
| **Strategic Initiative** | Outcome-Driven | Jobs-to-be-Done |
| **Research/Spike** | Hypothesis-Driven | Phase-Based |
| **Migration/Rollout** | Phase-Based | Context-Action-Result |
| **Team Project (3+ people)** | Dependency Graph | Table-Based |
| **Product Feature** | Jobs-to-be-Done | Outcome-Driven |
| **Documentation Work** | Context-Action-Result | Phase-Based |
| **Refactoring** | Outcome-Driven | Dependency Graph |
| **Bug Investigation** | Hypothesis-Driven | Context-Action-Result |
| **Ongoing Maintenance** | Table-Based | Kanban (not listed, but similar) |

---

## 🚦 When to Switch Formats

Plans evolve. You might **start with one format and switch to another**:

### Scenario 1: Research → Execution
- **Start**: Hypothesis-Driven (validate approach)
- **Switch to**: Dependency Graph or Table-Based (execute validated plan)

### Scenario 2: Solo → Team
- **Start**: Outcome-Driven (solo planning)
- **Switch to**: Dependency Graph (team coordination needed)

### Scenario 3: Exploration → Handoff
- **Start**: Any format
- **Switch to**: Context-Action-Result (prepare for handoff)

### Signals to Switch:
- 🚦 Team size changes (solo → team, or vice versa)
- 🚦 Uncertainty reduces (research → execution)
- 🚦 Stakeholder needs change (strategy → status updates)
- 🚦 Handoff required (working format → documentation format)

---

## 💡 Meta-Insight: Format is a Tool, Not a Constraint

**Key Principles:**
1. **Start simple**: Don't over-engineer the plan format
2. **Match format to need**: Different projects need different formats
3. **Iterate**: It's okay to rewrite the plan in a different format
4. **Mix and match**: Hybrid formats are valid
5. **Format serves content**: If format makes planning harder, change it

**Warning Signs (Format Smell)**:
- 🔴 Spending more time formatting than planning
- 🔴 Format obscures important information
- 🔴 Team can't understand the plan
- 🔴 Plan format doesn't match how work actually happens

---

## 🎨 Boilerplate: Format Selection Prompt

When starting a new plan, use this prompt:

```
I need to plan [PROJECT].

Project characteristics:
- Purpose: [communicate strategy / coordinate team / track progress / handoff / validate approach]
- Team size: [solo / 2-3 people / 4+ people]
- Uncertainty: [high / medium / low]
- Stakeholders: [who needs to read this?]
- Primary need: [clarity on why / coordination / status tracking / documentation]

Recommended format: [format from this doc]
Rationale: [why this format fits]

Alternative format: [backup option]
When to switch: [signal to reconsider]
```

---

## 📚 Related Frameworks

- [[Atomic Task Theory]] - How to decompose tasks (fits inside any format)
- [[Method Alternatives]] - Execution methods (Ralph, Long-Context, etc.)
- [[Problem Pattern Taxonomy]] - When to plan vs. when to just do
- [[Documentation Frameworks]] - How to document the plan's outcome

---

## 🔮 Future Extensions

Potential formats to add:
- **Story Mapping** (Jeff Patton) - User journey-based planning
- **Kanban/Flow** - WIP limits, continuous flow
- **OKR-Based** - Objectives and Key Results structure
- **Shape Up** (Basecamp) - 6-week cycles with appetite
- **PERT Chart** - Probabilistic time estimates
- **Gantt** - Timeline-based (though less useful for knowledge work)

Add these as you encounter projects where existing formats don't fit.

---

*Plans should clarify, not constrain. Choose the format that makes the work easier, not harder.*
