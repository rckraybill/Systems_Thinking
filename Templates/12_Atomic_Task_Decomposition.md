---
type: Template
domain: Execution, Organization
pattern: Breaking complex work into executable units
framework: Atomic Task Decomposition
method_category: Structuring Methods, Execution Methods
context: Designing, Building
tags: #template #execution #atomicity #decomposition
---

# Atomic Task Decomposition Template

## When to Use This Template

- ✅ Task feels overwhelming or unclear where to start
- ✅ Need to delegate work to others or AI agents
- ✅ Want to enable parallel execution
- ✅ Need clear progress tracking
- ✅ Task keeps growing in scope unexpectedly
- ✅ Examples: Project planning, complex feature implementation, research investigation

## Prerequisites

- High-level goal or outcome defined
- Rough understanding of the work domain
- Ability to break down work (no rigid plan needed yet)

---

## Core Principle

**An atomic task has:**
1. **One verb** (single action)
2. **Clear input** (what you need to start)
3. **Clear output** (what you produce)
4. **Binary success** (pass/fail, done/not done)
5. **No side effects** (doesn't secretly do other things)

**Goal:** Reduce cognitive load, enable iteration, make progress visible.

---

## Template

### Step 1: State the Outcome

**Goal**: Define what "done" looks like at the highest level

**Fill in**:

- **Outcome Statement**: [What needs to exist when this is complete?]
  -

- **Success Criteria**: [How will you know it's done?]
  - [ ]
  - [ ]
  - [ ]

- **Constraints**: [What limitations exist? Time, resources, scope]
  - Time:
  - Resources:
  - Scope:

---

### Step 2: First-Pass Decomposition

**Goal**: Break outcome into major phases or chunks (not atomic yet)

**Instructions**: Don't overthink this. Just identify 3-7 major pieces of work.

**Fill in** (Example format: "Design API" → "Implement backend" → "Test integration"):

1. **Phase**:
   -

2. **Phase**:
   -

3. **Phase**:
   -

4. **Phase**:
   -

5. **Phase**:
   -

---

### Step 3: Apply the Single Verb Test

**Goal**: For each phase, create atomic tasks with ONE verb each

**Instructions**:
- Use action verbs: Identify, Analyze, Design, Write, Test, Review, Deploy
- If a task has multiple verbs (and/or), split it
- Aim for tasks that take 15 min - 2 hours

**Template per task**:
```
- [ ] [VERB] [OBJECT]: [What specifically]
      Input: [What you need to start]
      Output: [What you produce]
      Success: [How you know it's done]
```

**Example**:
```
- [ ] Identify top 3 user pain points from support tickets
      Input: Support ticket database access
      Output: List of 3 pain points with frequency data
      Success: Each pain point has supporting evidence
```

**Fill in for Phase 1**:

**Phase 1**: [Name from Step 2]

- [ ] **VERB** [object]:
      Input:
      Output:
      Success:

- [ ] **VERB** [object]:
      Input:
      Output:
      Success:

- [ ] **VERB** [object]:
      Input:
      Output:
      Success:

(Repeat for each phase)

---

### Step 4: Check Dependencies

**Goal**: Identify which tasks must happen before others

**Instructions**:
- Mark blocking dependencies (Task B needs Task A output)
- Group parallelizable tasks
- Sequence tasks to minimize wait time

**Fill in**:

**Sequential dependencies** (must happen in order):
- [ ] Task A → Task B → Task C
- [ ]

**Parallel work** (can happen simultaneously):
- [ ] Task X, Task Y, Task Z (all independent)
- [ ]

**Blocker identification**:
- Task [name] is blocked by: [dependency]
-

---

### Step 5: Validate Atomicity

**Goal**: Ensure each task passes the atomic test

**Run each task through these questions**:

| Question | Pass? | Fix if No |
|----------|-------|-----------|
| Does it have ONE verb? | ☐ | Split into multiple tasks |
| Can it be done in one sitting? (≤ 2 hours) | ☐ | Break into smaller pieces |
| Is the output clear and measurable? | ☐ | Define concrete deliverable |
| Can you tell if it's 100% done? (binary) | ☐ | Sharpen success criteria |
| Does it mix research + execution? | ☐ | Separate into research task + execution task |
| Does it require multiple decisions? | ☐ | Split decision from execution |

**Tasks that fail atomicity**:
- Task: [name]
  - Problem:
  - Fix:

---

### Step 6: Sequence and Prioritize

**Goal**: Create executable order

**Instructions**:
- Start with tasks that reduce uncertainty (research, discovery)
- Then move to high-risk tasks (validate assumptions early)
- Leave polish/optimization for last

**Fill in**:

**Sprint 1 (First iteration)**:
1. [ ] [Task - reduces uncertainty]
2. [ ] [Task - validates key assumption]
3. [ ] [Task - proves feasibility]

**Sprint 2 (Core implementation)**:
1. [ ]
2. [ ]
3. [ ]

**Sprint 3 (Polish and finalize)**:
1. [ ]
2. [ ]
3. [ ]

---

## Success Criteria

- [ ] Every task has ONE verb
- [ ] Every task has clear input, output, success criteria
- [ ] Dependencies are identified
- [ ] No task takes longer than 2 hours
- [ ] You can start the first task immediately (no blockers)
- [ ] Progress is measurable (% tasks complete = % work done)

---

## Common Pitfalls

🔴 **"Analysis paralysis"**: Spending more time decomposing than executing
- **Fix**: Decompose only the next 3-5 tasks in detail, keep the rest rough

🔴 **Tasks still too big**: "Design the API" is not atomic
- **Fix**: Apply single verb test. "Design API" → "List 5 core endpoints," "Define request/response for endpoint X"

🔴 **Mixing research and execution**: "Research and implement feature X"
- **Fix**: Split into "Research approach for feature X" → "Implement feature X based on research"

🔴 **Unclear success criteria**: "Improve performance"
- **Fix**: Make measurable. "Reduce API latency to <200ms" or "Identify 3 bottlenecks with profiling data"

🔴 **Hidden dependencies**: Starting task B, realizing it needs task A output
- **Fix**: Check inputs explicitly. If input is "TBD," there's a missing task upstream.

🔴 **Over-decomposition**: 50 tiny tasks of 5 minutes each
- **Fix**: Aim for 15 min - 2 hour tasks. Batch tiny tasks.

---

## Worked Example

**Outcome**: Build a user authentication system

**Phase 1 Decomposition**:
1. Design authentication approach
2. Implement backend
3. Build frontend
4. Test and deploy

**Atomic Breakdown (Phase 1 only)**:

- [ ] **List** authentication requirements (sessions, OAuth, MFA?)
      Input: Product requirements doc
      Output: Prioritized list of 5 requirements
      Success: Each requirement has rationale and priority

- [ ] **Compare** 3 authentication libraries (Passport, Auth0, custom)
      Input: Requirements list
      Output: Comparison table (features, cost, complexity)
      Success: Each library scored against requirements

- [ ] **Choose** authentication approach
      Input: Comparison table
      Output: Decision document (which library, why)
      Success: Decision is defensible and documented

- [ ] **Design** database schema for user accounts
      Input: Authentication approach decision
      Output: SQL schema with tables, fields, indexes
      Success: Schema supports all requirements

**Dependencies**:
- Compare libraries → blocked by requirements list
- Choose approach → blocked by comparison table
- Design schema → blocked by approach decision

**Sprint 1 (Reduce uncertainty)**:
1. [ ] List authentication requirements
2. [ ] Compare 3 authentication libraries
3. [ ] Choose authentication approach

(Then continue with implementation phases)

---

## Related

- **Frameworks**: MECE (mutually exclusive decomposition), Work Breakdown Structure
- **Theory**: [[Atomic Task Theory]], Cognitive Load Management
- **Templates**: [[13_MECE_Analysis]] (for ensuring completeness)
- **Skills**: `/build-skill` (can generate tasks), Ralph agents (execute atomic tasks)

---

## Tips

**For AI Delegation**:
- Atomic tasks are perfect for agent handoff
- Each task becomes a focused prompt
- Clear success criteria = easy validation

**For Human Work**:
- Check off tasks as you go (dopamine hits!)
- Parallelizable tasks = delegate to teammates
- Blocked tasks = clear what's holding you up

**For Hybrid (Human + AI)**:
- AI: Research, analysis, drafting, code generation
- Human: Decisions, review, validation, creative leaps
- Atomic tasks make handoff boundaries explicit
