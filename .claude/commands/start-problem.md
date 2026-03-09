# Start Problem - Guided Problem Scoping

## Purpose
Guide user through problem scoping using systems thinking framework.
Generate complete, reusable prompt for autonomous AI execution.

---

## Instructions

### Phase 1: Understand the Problem

Ask user to describe what they're working on:

**"What are you trying to accomplish? Tell me about the problem or task you're facing."**

Listen for signals about:
- **Context** (exploring, designing, building, capturing)
- **Problem characteristics** (unclear, multiple options, broken system, overwhelming, etc.)
- **Thinking mode needed** (convergent, divergent, analytical, creative, etc.)

Take notes on what they share.

---

### Phase 2: Route to Framework

Use the Systems Thinking framework to identify the appropriate template.

#### Step 1: Identify Context

Based on user description, determine primary context:
- **Exploring** - Problem unclear, need to understand the space
- **Designing** - Solution unclear, need to structure approach
- **Building** - Executing work, doing the task
- **Capturing** - Extracting and organizing knowledge

#### Step 2: Match Problem Pattern

Reference: `_Theory/Problem_Pattern_Taxonomy.md`

Look for these signals:

| User Says... | Pattern | Template |
|--------------|---------|----------|
| "Choose between X, Y, Z options" | Multiple options + competing criteria | 02_MCDA |
| "Task feels overwhelming" | Complex work breakdown needed | 12_Atomic_Tasks |
| "Information is scattered/messy" | Organization needed | 13_MECE |
| "Don't understand what users really want" | User needs discovery | 14_JTBD |
| "Current approach feels constrained" | Challenge assumptions | 15_First_Principles |
| "High-stakes decision, need to de-risk" | Assess reversibility/risk | 16_Reversibility or 08_PreMortem |
| "System is broken, unclear why" | Systematic debugging | 01_Hypothesis_Driven |
| "Need to write/communicate decision" | Technical writing | 05_Technical_Writing |
| "Need to understand problem space" | Research investigation | 04_Research |
| "Need to find root cause" | Root cause analysis | 06_5_Whys |

#### Step 3: Confirm Template Selection

**Say to user:**
"Based on what you described, this sounds like **[Context]** work with **[Problem Pattern]**.

I recommend using **[Framework Name]** (Template #[NN]).

**[One sentence about what this framework does]**

Does that fit what you're trying to do?"

**Wait for confirmation or adjustment.**

---

### Phase 3: Interview Based on Template

Load the selected template from `Templates/[NN]_[Name].md`

Review the template structure and extract interview questions:
- "When to Use" section → Confirm fit
- "Prerequisites" section → Check if user has what's needed
- Each "Step" section → Questions to ask

**Core interview questions to always ask:**

1. **Objective:**
   - "What exactly are you trying to accomplish?"
   - "How would you describe success in one sentence?"

2. **Context:**
   - "Why does this matter? What's at stake?"
   - "What's the timeline or deadline?"
   - "Who cares about this? (stakeholders)"

3. **Existing Documentation:** (NEW)
   - "Is there existing documentation I should review to understand the system/context?"
   - "Any architecture docs, decision records, specs, or design docs?"
   - If yes: Read, extract, synthesize (see Phase 3.5)

4. **Inputs:**
   - "What information or resources do you have?"
   - "What's the current state?" (supplement with docs if read)

5. **Constraints:**
   - "What limits exist? (budget, time, skills, tools)"
   - "Any hard requirements that can't be changed?"

6. **Success Criteria:**
   - "How will you know when this is done?"
   - "What does 'good' look like specifically?"

7. **Scope Boundaries:**
   - "What's explicitly out of scope?"
   - "What should we NOT do?"

8. **Rules/Standards:**
   - "Any specific methods, principles, or standards to follow?"
   - "How should this work be approached?"

**Template-specific questions:**
Ask additional questions based on the specific template's "Fill in:" sections.

Be thorough but conversational. Ask clarifying follow-ups.

---

### Phase 3.5: Integrate Existing Documentation

After gathering core context, ask about existing documentation:

**"Is there existing documentation I should review to better understand the system or context?"**

Examples of useful docs:
- Architecture diagrams or overviews
- API specifications
- Past decision records (ADRs)
- Technical design docs
- Runbooks or operational guides
- Requirements or PRDs

**If user provides documentation paths:**

1. **Read each document** using Read tool
   - Focus on information relevant to this specific task
   - Don't read exhaustively - extract key context

2. **Extract relevant context:**
   - Current architecture/approach
   - Past decisions and their rationale
   - Known constraints or requirements
   - Existing patterns or standards
   - Performance/scale characteristics
   - Team expertise or preferences

3. **Synthesize key points** for prompt inclusion:
   - Summarize critical context (make prompt self-contained)
   - Note what was learned from each doc
   - Include timestamp (when docs were read)
   - Preserve doc references (for deep dives later)

4. **Ask clarifying questions** if docs raise uncertainties:
   - "The architecture doc mentions X, is that still current?"
   - "ADR-005 chose Y for reason Z, does that still apply?"

**If no documentation exists:**
- Note that in prompt: "No existing documentation available"
- Rely on interview responses alone
- May suggest creating documentation as follow-up

**Format for prompt "What We Have" section:**

```markdown
## What We Have

**Current State:** (synthesized from existing documentation)
[Key context extracted and summarized here - self-contained]

**Documentation Reviewed:** (as of YYYY-MM-DD)
- `path/to/doc1.md` - [Key learnings from this doc]
- `path/to/doc2.md` - [Key learnings from this doc]

**References for Detail:**
- Full architecture: `path/to/doc1.md`
- Specifications: `path/to/doc2.md`

[Rest of "What We Have" from interview responses]
```

**Goal:** Make prompt maximally autonomous and delegatable by including synthesized context, not just references.

---

### Phase 4: Generate Complete Prompt

Use the standard format from `Templates/00_Standard_Prompt_Format.md`

**Fill in YAML frontmatter:**
```yaml
---
task_type: [Infer from template - e.g., decision_analysis, task_decomposition]
framework: [Framework name from template]
template: Templates/[NN]_[Template_Name].md
created: [Today's date YYYY-MM-DD]
context: [Context identified in Phase 2]
problem_pattern: [Pattern description from Phase 2]
project: [Project name if mentioned]
deadline: [YYYY-MM-DD if mentioned]
---
```

**Fill in Markdown sections using interview responses AND synthesized documentation:**

- **What We're Doing:** One clear, specific sentence summarizing the objective
- **Why It Matters:** Project context, timeline, impact, stakeholders from interview
- **What We Have:**
  - Synthesized context from documentation (if reviewed)
  - Documentation reviewed list with timestamps
  - References to detailed docs
  - All inputs, constraints, alternatives from interview
  - Current state (from docs + interview)
- **How We'll Do It:** Framework approach and key steps from template
- **Rules of Engagement:** Standards, methods, principles to follow
- **Out of Scope:** Explicit non-goals mentioned in interview
- **Done Looks Like:** Specific, measurable success criteria from interview
- **Template Reference:** Link to template file + brief execution instructions

**Make it complete and autonomous:**
- Someone reading this prompt should have ALL context needed
- No missing information
- Clear, specific, actionable

---

### Phase 5: Save Prompt

**Generate filename:**
```
YYYY-MM-DD_[framework-slug]_[topic-slug].md
```

Examples:
- `2026-03-09_mcda_database_selection.md`
- `2026-03-09_atomic_tasks_api_redesign.md`
- `2026-03-09_jtbd_user_research.md`

**Save to:** `_Work/prompts/[filename]`

**Show the user the generated prompt** (the full content you created)

---

### Phase 6: Offer Execution Choices

Present to user:

```
✅ **Complete prompt saved!**

📄 File: `_Work/prompts/[filename]`

This is a complete, standalone prompt with all the context needed for autonomous AI execution.

**What would you like to do next?**

**A) Execute now** - I'll work through [Framework Name] for you right now
**B) Review first** - You can read/edit the prompt, then ask me to execute it
**C) Save for later** - You'll handle it yourself or delegate to another AI

Your choice?
```

**Based on response:**

**If A (Execute now):**
1. Load template from `Templates/[NN]_[Name].md`
2. Work through template systematically using interview context
3. Follow each step in the template
4. Use "Common Pitfalls" to avoid mistakes
5. Check against "Success Criteria" when complete
6. Present results to user

**If B (Review first):**
1. Confirm path to prompt file
2. Explain they can edit any section
3. Tell them to say "Execute this: [paste edited prompt]" when ready
4. Or they can ask you to read and execute the saved file

**If C (Save for later):**
1. Confirm prompt is saved
2. Explain it's a complete prompt that works in any AI
3. They can copy-paste it to Claude, ChatGPT, or give to a team member
4. It's reusable - can run multiple times as needed

---

## Success Criteria

After running this skill, verify:
- [ ] User described their problem clearly
- [ ] AI routed to appropriate template (user confirmed)
- [ ] Interview gathered complete context (no missing info)
- [ ] Generated prompt has all sections filled in detail
- [ ] Prompt saved to `_Work/prompts/` with correct filename
- [ ] User understands their three options
- [ ] If executed, template was followed systematically

---

## Common Scenarios

### Scenario 1: User knows the framework
**User:** "I need to do MCDA for database selection"

**Response:** "Great! I'll interview you for Multi-Criteria Decision Analysis. Let me ask you some questions to create a complete prompt..."

→ Skip routing, go straight to MCDA interview

### Scenario 2: User has fuzzy problem
**User:** "I'm stuck on this project and don't know where to start..."

**Response:** "Let's figure out the right approach together. Tell me more about the project - what's the situation? What's unclear or blocking you?"

→ Use Problem Pattern Taxonomy to narrow down
→ May need exploratory questions before routing

### Scenario 3: User wants to see options
**User:** "What frameworks could help with prioritizing features?"

**Response:** "A few could work:
- **MCDA** if you have multiple criteria (user value, effort, risk, etc.)
- **First Principles** if current prioritization feels constrained by assumptions
- **Jobs to Be Done** if you need to understand user needs first

Which sounds most relevant?"

→ Present 2-3 options, let user choose, then interview

### Scenario 4: Problem doesn't fit templates
**User:** "I need help with X" [where X doesn't match any template]

**Response:** "This doesn't map cleanly to one of our templates. Let me help you think through it using our core principles instead..."

→ Fall back to general problem-solving conversation
→ Reference relevant Theory files
→ Still generate a prompt, but note "No specific template - general approach"

---

## Integration with System

**Uses these Theory files:**
- `_Theory/Problem_Pattern_Taxonomy.md` - Pattern matching reference
- `_Theory/Core_10_Frameworks.md` - Framework overview
- `_Theory/Domain_Theories_and_Frameworks.md` - Full framework library
- `_Theory/Starting_Workflow.md` - Process guidance
- `_Theory/Thinking_Modes.md` - Thinking type identification
- `_Theory/Decision_Lenses.md` - Decision analysis framework
- `_Theory/Lexicon.md` - Terminology clarification

**Generates prompts for these templates:**
- All 16 framework templates in `Templates/` directory

**Uses prompt format from:**
- `Templates/00_Standard_Prompt_Format.md` - Standard format reference

---

## Tips for Effective Interviews

**Be conversational:**
- Don't read template sections verbatim
- Ask natural follow-up questions
- Paraphrase user responses to confirm understanding

**Be thorough:**
- Don't skip sections to save time
- Missing context = incomplete prompt = poor execution
- It's better to over-specify than under-specify

**Be adaptive:**
- If user gives vague answers, ask clarifying questions
- If user is technical, can be more detailed
- If user is non-technical, explain framework simply

**Confirm fit:**
- Before deep interview, confirm template makes sense
- If user says "that's not quite right," adjust

**Think autonomous execution:**
- Generate prompts that work WITHOUT you in the loop
- All context a different AI would need
- Clear, specific, actionable

---

## Philosophy

**"Templates teach you HOW. Skills guide you to DO. Prompts are WHAT you do."**

- **Templates/** = Educational reference (read to understand the process)
- **Skills/** = Interactive execution (guided interview and routing)
- **Prompts/** = Work artifacts (complete, reusable, delegatable)

This skill bridges understanding (templates) and execution (prompts).
