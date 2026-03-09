# Interview-to-Prompt System - Implementation Plan

**Date**: 2026-03-09
**Purpose**: Build system for AI-guided problem scoping that generates reusable, delegatable prompts

---

## 🎯 System Overview

### Problem
User wants to apply systems thinking frameworks but needs:
- Guided scoping (not manual template filling)
- Complete, autonomous prompts (all context for AI execution)
- Reusable prompts (save, iterate, delegate)

### Solution
**Interview → Route → Generate → Save → Execute (optional)**

1. User describes what they're working on (free-form)
2. AI routes to appropriate template using framework
3. AI interviews based on template structure
4. AI generates complete prompt in standard format
5. Prompt saved to `_Work/prompts/`
6. User can review/iterate/delegate/execute

---

## 📋 Complete Flow

```
┌─────────────────────────────────────────────────┐
│ 1. USER INPUT (Free-form)                       │
│    "I need to choose between 3 databases..."    │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 2. AI ROUTING (Uses Framework)                  │
│    - Check context (Exploring/Designing/etc.)   │
│    - Match problem pattern (Taxonomy)           │
│    - Route to template (MCDA, Atomic Tasks...)  │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 3. INTERVIEW (Template-based)                   │
│    - Ask questions from template structure      │
│    - Gather: context, goals, constraints        │
│    - Clarify: scope, success criteria           │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 4. GENERATE PROMPT (Standard Format)            │
│    YAML frontmatter + Markdown sections         │
│    - What We're Doing                           │
│    - Why It Matters                             │
│    - What We Have                               │
│    - How We'll Do It                            │
│    - Rules of Engagement                        │
│    - Out of Scope                               │
│    - Done Looks Like                            │
│    - Template Reference                         │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 5. SAVE PROMPT                                  │
│    _Work/prompts/YYYY-MM-DD_template_topic.md   │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 6. USER CHOICE                                  │
│    A) Execute now (AI runs it)                  │
│    B) Review/iterate (edit and run later)       │
│    C) Delegate (copy to another AI/person)      │
└─────────────────────────────────────────────────┘
```

---

## 🛠 Implementation Tasks

### Task 1: Create Standard Prompt Format Template

**File**: `_Work/prompts/_TEMPLATE_Standard_Prompt.md`

**Purpose**: Reference template for generated prompts

**Content**:
```yaml
---
task_type: [decision_analysis, task_decomposition, research, etc.]
framework: [MCDA, Atomic Tasks, JTBD, etc.]
template: Templates/[NN]_[Name].md
created: YYYY-MM-DD
context: [Exploring, Designing, Building, Capturing]
problem_pattern: [Description from Problem Pattern Taxonomy]
project: [Project name if applicable]
deadline: [YYYY-MM-DD if applicable]
---

# [Task Title]

## What We're Doing
[One sentence objective - the essence of the task]

## Why It Matters
- **Project:** [Project context]
- **Timeline:** [Deadline or timeframe]
- **Impact:** [Why this matters, what's at stake]
- **Stakeholders:** [Who cares about this]

## What We Have
[Inputs, constraints, alternatives, current state]

**Key Information:**
- [Fact 1]
- [Fact 2]

**Constraints:**
- [Constraint 1]
- [Constraint 2]

## How We'll Do It
[Framework/methodology to use]

**Approach:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Rules of Engagement
- [Rule 1 - how to approach the work]
- [Rule 2 - standards to follow]
- [Rule 3 - constraints to respect]

## Out of Scope
- ❌ [Non-goal 1]
- ❌ [Non-goal 2]
- ❌ [Non-goal 3]

## Done Looks Like
- ✅ [Success criterion 1 - specific, measurable]
- ✅ [Success criterion 2]
- ✅ [Success criterion 3]

## Template Reference
Execute following: Templates/[NN]_[Template_Name].md

[Brief instruction on how to use template, or full template content if needed]
```

---

### Task 2: Create `_Work/prompts/` Directory

**Purpose**: Store generated prompts for reuse/delegation

**Structure**:
```
_Work/
└── prompts/
    ├── _TEMPLATE_Standard_Prompt.md (reference)
    ├── .gitkeep (ensure directory is tracked)
    └── [Generated prompts saved here]
```

**Naming convention**: `YYYY-MM-DD_framework_topic.md`
- Example: `2026-03-09_mcda_database_selection.md`
- Example: `2026-03-09_atomic_tasks_api_redesign.md`

---

### Task 3: Create `/start-problem` Skill

**File**: `.claude/commands/start-problem.md`

**Purpose**: Interview user, route to template, generate prompt

**Content**:
```markdown
# Start Problem - Guided Problem Scoping

## Purpose
Guide user through problem scoping using systems thinking framework.
Generate complete, reusable prompt for autonomous AI execution.

## Instructions

### Phase 1: Understand the Problem (Free-form Input)

Ask user to describe what they're working on:
"What are you trying to accomplish? Tell me about the problem or task."

Listen for signals:
- Context clues (exploring, designing, building, capturing)
- Problem characteristics (unclear, multiple options, broken system, etc.)
- Thinking mode needed (convergent, divergent, analytical, etc.)

### Phase 2: Route to Framework

Use the Systems Thinking framework to identify appropriate template:

**Step 1: Identify Context**
Based on user description, determine primary context:
- **Exploring** - Problem unclear, need understanding
- **Designing** - Solution unclear, need structure
- **Building** - Executing work
- **Capturing** - Extracting knowledge

**Step 2: Match Problem Pattern**
Reference: `_Theory/Problem_Pattern_Taxonomy.md`

Look for patterns:
- "Choose between options" → Decision Methods
- "Task feels overwhelming" → Structuring Methods (Atomic Tasks)
- "Don't understand user needs" → Problem-Framing Methods (JTBD)
- "System is broken" → Problem-Solving Methods (Hypothesis-Driven Debugging)
- "Current approach constrained" → Problem-Solving (First Principles)
- "High-stakes decision" → Decision Methods (Pre-Mortem, Reversibility)

**Step 3: Select Template**
Map to specific template in `Templates/`:

| Pattern | Template |
|---------|----------|
| Multiple options, competing criteria | 02_Multi_Criteria_Decision_Analysis |
| Overwhelming task | 12_Atomic_Task_Decomposition |
| Organizing information | 13_MECE_Analysis |
| Understanding user needs | 14_Jobs_to_Be_Done |
| Challenging assumptions | 15_First_Principles_Thinking |
| Assessing decision risk | 16_Reversibility_Assessment |
| System broken | 01_Hypothesis_Driven_Debugging |
| High-stakes decision | 08_Decision_PreMortem |
| Research needed | 04_Research_Investigation |
| Need to communicate | 05_Technical_Writing |

**Confirm with user:**
"This sounds like [Context] work with [Problem Pattern].
I recommend using [Framework Name] ([Template Number]).
Does that fit?"

### Phase 3: Interview Based on Template

Load the selected template from `Templates/[NN]_[Name].md`

Extract interview questions from template structure:
- Read "When to Use This Template" section
- Read "Prerequisites" section
- Read each "Step" and "Fill in:" section

Ask questions to gather:
1. **Objective** - What exactly are you trying to accomplish?
2. **Context** - Why does this matter? Timeline? Stakeholders?
3. **Inputs** - What information/resources do you have?
4. **Constraints** - What limits exist? Budget? Time? Skills?
5. **Success Criteria** - How will you know it's done?
6. **Scope Boundaries** - What's explicitly out of scope?
7. **Rules** - Any standards, principles, or methods to follow?

Be thorough but efficient. Ask clarifying questions.

### Phase 4: Generate Complete Prompt

Using standard format from `_Work/prompts/_TEMPLATE_Standard_Prompt.md`:

**Fill in frontmatter:**
```yaml
---
task_type: [Infer from template type]
framework: [Framework name]
template: Templates/[NN]_[Name].md
created: [Today's date]
context: [Context from Phase 2]
problem_pattern: [Pattern from Phase 2]
project: [If mentioned]
deadline: [If mentioned]
---
```

**Fill in sections:**
- **What We're Doing**: One clear sentence
- **Why It Matters**: Context, timeline, impact, stakeholders
- **What We Have**: Inputs, constraints, alternatives
- **How We'll Do It**: Framework approach
- **Rules of Engagement**: Standards and methods
- **Out of Scope**: Explicit non-goals
- **Done Looks Like**: Specific success criteria
- **Template Reference**: Link to template + brief instructions

### Phase 5: Save Prompt

Generate filename: `YYYY-MM-DD_[framework-slug]_[topic-slug].md`

Save to: `_Work/prompts/[filename]`

Example: `_Work/prompts/2026-03-09_mcda_database_selection.md`

### Phase 6: Offer Choices

Present to user:
"✅ Complete prompt saved to `_Work/prompts/[filename]`

**Your options:**
- **A)** Execute now - I'll work through [Framework] for you
- **B)** Review first - You can edit the prompt and run it later
- **C)** Save for later - You'll handle it yourself or delegate to another AI

What would you like to do?"

**If A (Execute now):**
- Load template from `Templates/[NN]_[Name].md`
- Work through template systematically
- Use interview responses to fill in sections
- Present results

**If B (Review first):**
- Provide path to prompt file
- Explain user can edit and then ask you to execute

**If C (Save for later):**
- Confirm prompt is saved
- Explain it's a complete, standalone prompt for any AI

## Success Criteria

- [ ] User describes problem in their own words
- [ ] AI correctly routes to appropriate template
- [ ] Interview gathers complete context
- [ ] Generated prompt has all sections filled
- [ ] Prompt is saved to `_Work/prompts/`
- [ ] User understands their options
- [ ] If executed, template is followed systematically

## Common Patterns

**Pattern 1: User has clear problem, knows framework**
User: "I need to do MCDA for database selection"
→ Skip routing, go straight to MCDA interview

**Pattern 2: User has fuzzy problem**
User: "I'm not sure where to start with this project..."
→ Use Problem Pattern Taxonomy to narrow down
→ May need more back-and-forth to identify pattern

**Pattern 3: User wants to explore options**
User: "What frameworks could help with X?"
→ Suggest 2-3 templates, let user choose
→ Then proceed with interview

## Integration with Existing System

**Uses these Theory files:**
- `_Theory/Problem_Pattern_Taxonomy.md` - Pattern matching
- `_Theory/Core_10_Frameworks.md` - Framework selection
- `_Theory/Starting_Workflow.md` - Process guidance
- `_Theory/Thinking_Modes.md` - Thinking type identification

**Uses these Templates:**
- All 16 templates in `Templates/` directory

**Generates prompts using:**
- `_Work/prompts/_TEMPLATE_Standard_Prompt.md` - Format reference
```

---

### Task 4: Create Example Generated Prompt

**File**: `_Work/prompts/2026-03-09_mcda_database_selection_EXAMPLE.md`

**Purpose**: Show what a generated prompt looks like

**Content**: [Full example as shown in flow above]

---

### Task 5: Update Documentation

**File**: `README.md` - Add new section

```markdown
## 🚀 Using the Interview-to-Prompt System

**Quick start:**
```bash
/start-problem
```

**What it does:**
1. Interviews you about your problem
2. Routes to the right framework
3. Generates a complete, reusable prompt
4. Saves it to `_Work/prompts/`
5. Optionally executes it for you

**Benefits:**
- ✅ Guided scoping (not manual template filling)
- ✅ Complete prompts (all context for autonomous execution)
- ✅ Reusable (save, iterate, delegate to any AI)
- ✅ Single source of truth (templates remain authoritative)

See `_Work/prompts/` for generated prompts.
```

**File**: `CLAUDE.md` - Add to Available Skills section

```markdown
- `/start-problem` - Interview-based problem scoping and prompt generation
```

---

## ✅ Validation Checklist

After implementation, verify:

- [ ] `_Work/prompts/` directory exists
- [ ] `_Work/prompts/_TEMPLATE_Standard_Prompt.md` exists
- [ ] `.claude/commands/start-problem.md` exists
- [ ] Can run `/start-problem` and get interview
- [ ] Interview routes to correct template
- [ ] Generated prompt has all sections filled
- [ ] Prompt saved to `_Work/prompts/` with correct naming
- [ ] Can execute generated prompt
- [ ] Can copy prompt to another AI and it works
- [ ] README.md updated
- [ ] CLAUDE.md updated

---

## 📊 Success Metrics

**User can:**
- ✅ Describe problem in plain language
- ✅ Get routed to appropriate framework
- ✅ Answer interview questions
- ✅ Receive complete, standalone prompt
- ✅ Save prompt for later use
- ✅ Iterate on prompt before executing
- ✅ Delegate prompt to any AI
- ✅ Execute prompt autonomously

**System provides:**
- ✅ Consistent prompt format
- ✅ Complete context (no missing information)
- ✅ Reusable artifacts (prompts can be run multiple times)
- ✅ Flexibility (execute now or later, human or AI)

---

## 🔄 Future Enhancements

**Phase 2 (Optional):**
1. `/execute-prompt [filename]` - Execute a saved prompt
2. Template analytics - Track which templates are used most
3. Prompt versioning - Iterate on saved prompts
4. Prompt library - Curated collection of common prompts
5. Multi-template workflows - Chain multiple templates together

---

## 📝 Notes

**Design Decisions:**
- **Single generic skill** (`/start-problem`) instead of 16+ skills per template
- **Templates remain authoritative** - single source of truth
- **Prompts are artifacts** - saved, versioned, reusable
- **Context cost acceptable** - 1,600 tokens per template is 0.8% of 200K
- **Human-readable** - Markdown format, not XML or JSON
- **Frontmatter for structure** - YAML for metadata, Markdown for content

**Principle:**
"Templates teach you HOW. Skills guide you to DO. Prompts are WHAT you do."

---

**Ready to execute this plan.**
