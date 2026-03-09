# CLAUDE.md - Systems Thinking Framework

**Purpose:** This file provides guidance to Claude Code (AI instances) when working with this repository or being referenced from other projects.

---

## 🎯 Quick Start (For AIs Coming From Other Projects)

If you're being referenced from another project (e.g., RNA, other folders):

1. **First, understand our core principles** (see Philosophy & Principles below)
2. **Then, follow documentation standards** (see [Documentation_Guidelines/](Documentation_Guidelines/))
3. **Finally, apply systematic problem-solving** (see Problem-Solving Protocol below)

**Key takeaway:** Clarity first, then decide on structure. Link over duplicate. RAG-first design.

---

## Repository Purpose

This is a **knowledge management system** for systems thinking and architecture documentation, designed to work with Obsidian and RAG (Retrieval Augmented Generation) systems. It provides a reusable framework for capturing architectural decisions and system design thinking.

---

## Philosophy & Core Principles

These principles guide all work in this system. When in doubt, refer back to these:

### 1. **Clarity First, Then Decide on Structure**
From [Documentation_Guidelines/Documentation_Length_Guidelines.md](Documentation_Guidelines/Documentation_Length_Guidelines.md):
- **Clarity first** - Is the concept fully explained?
- **Coherence second** - Does information flow logically?
- **Structure third** - Choose format (paragraph/bullets/tables) based on content
- **Brevity fourth** - Remove fluff, but never sacrifice clarity

### 2. **Link Over Duplicate**
Reference theory rather than copying it. Single source of truth. When you see duplication, consolidate and link.

### 3. **RAG-First Design**
Structure content for semantic retrieval:
- Headers chunk content (1-2 paragraphs per section)
- YAML frontmatter with metadata (type, tags, lenses, CCCs, links)
- Bullets and links optimize for scanning
- Designed for embedding and vector search

### 4. **Vendor Neutrality**
Describe architecture with generic capability layers, not specific vendor services. Focus on capabilities (storage, messaging, processing) not products (AWS S3, Google Pub/Sub).

### 5. **Progressive Disclosure**
Start simple, go deep when needed. Overview → Details → Reference deep-dives. Reader chooses depth.

### 6. **Method Agnostic**
Choose the right tool for the job. No one-size-fits-all. Match method to problem type (see Domains and Method Categories below).

### 7. **Lightweight Structure**
Favor clarity over rigid templates. Templates are guides, not laws. If structure makes work harder, simplify it.

### 8. **Cognitive Offloading**
Use frameworks (Decision Lenses, CCCs) to recognize patterns without repeating analysis. Build mental models, don't reinvent.

### 9. **Intermediate Packets**
Capture knowledge incrementally. Atomic, reusable units. Draft in `_Work/`, refine, promote to `_Systems/` or `_Generic_Theory/` when ready.

### 10. **Spaces Between Code**
Capture decisions, tradeoffs, and context that can't be captured in implementation alone. Focus on the "why" not just the "what".

**Documentation Standards:** See [Documentation_Guidelines/](Documentation_Guidelines/) for detailed execution guidance (section lengths, format selection, when to use Reference/).

---

## Core Concepts

### Decision Lenses (Five Categories)
A mental framework for recognizing patterns in systems:
- 🟢 **Patterns**: Recurring shapes, flows, or behaviors
- 🟡 **Tensions**: Forces, tradeoffs, or competing priorities (e.g., latency vs cost, simplicity vs flexibility)
- 🔵 **Levers**: Variables or knobs you can adjust to influence outcomes
- 🔴 **Smells**: Early warnings, anti-patterns, or signs of trouble
- 🟣 **Revisit Triggers**: Conditions or events that warrant re-evaluation

### Cross-Cutting Considerations (CCCs)
High-level factors that influence multiple IMs or system areas:
- Reliability / Fault Tolerance
- Security / Compliance
- Observability / Monitoring
- Cost / Efficiency
- Maintainability / Operability
- Alignment / Standards

### Intermediate Packets (IMs)
Atomic, reusable units of knowledge that capture specific architectural decisions, patterns, or concepts. IMs are designed to be:
- Chunked by headers (1-2 paragraphs per section)
- Linked to other IMs and theory rather than duplicating content
- Tagged with YAML frontmatter for RAG retrieval
- Annotated with Decision Lenses and Cross-Cutting Considerations

**IM File Format (RAG-Ready):**
```yaml
---
type: IM
lenses: Patterns, Tensions, Levers, Smells, Revisit_Triggers
CCC: Reliability, Cost, Observability
tags: #domain #specific #tags
links: [[Related_IM]], [[Theory_Doc]]
---
```

### Knowledge Layers

1. **Theory** (`_Theory/`): Fundamental knowledge integral to the system (9 core files)
   - Core 10 Frameworks, Domain Theories, Problem Patterns, Decision Lenses, etc.
   - If removed, the cognitive operating system doesn't work

2. **Reference** (`_Reference/`): Supporting material, alternatives, cheat sheets
   - Useful but not required for system to function
   - Documentation frameworks, method alternatives, etc.

3. **Work** (`_Work/`): Active project execution, ephemeral notes, generated prompts
   - `_Work/prompts/` contains generated prompts from `/start-problem`
   - Temporary work that may be promoted to permanent knowledge

### 7-Step Architecture Canvas
The framework for structuring system architecture (vendor-neutral):
1. Problem Frame (business drivers, constraints, success metrics)
2. System Boundaries (inputs, outputs, dependencies, ownership)
3. Core Capability Layers (interface, messaging, storage, processing, serving)
4. State & Modeling (entities, grain, time modeling, metrics)
5. Operational Model (orchestration, CI/CD, observability, cost monitoring)
6. Non-Functional Tradeoffs (documented decisions)
7. AI & Automation Strategy (spec-driven, code generation, validation)

---

## Systematic Problem-Solving Protocol

When the user presents a problem without specifying a method, apply this protocol to systematically route to the appropriate framework:

### 1. Pattern Recognition
- Read `_Theory/Problem_Pattern_Taxonomy.md` to identify problem type
- Classify based on:
  - **Problem characteristics**: Unclear problem, uncertain solution, multiple options, need to communicate, investigating data, debugging, learning, innovating, etc.
  - **Domain**: Architecture, Decision Making, Debugging, Communication, Data Analysis, etc.
- Identify 1-3 most likely problem patterns

### 2. Framework Selection
- Read relevant section of `_Theory/Domain_Theories_and_Frameworks.md`
- Consult the Framework Selection Map in that document
- Suggest 1-2 most appropriate frameworks with brief rationale
- Ask user to confirm or choose alternative

### 3. Template Loading
- Check if template exists in `Templates/[Framework].md`
- If exists: Load and use template structure
- If not: Use framework description from Domain Theories document as guide

### 4. Systematic Execution
- Apply framework step-by-step
- Use **Decision Lenses** (🟢🟡🔵🔴🟣) to analyze decisions and tradeoffs
- Consider relevant **Cross-Cutting Considerations** (Reliability, Security, Cost, etc.)
- **Follow documentation standards** from [Documentation_Guidelines/](Documentation_Guidelines/)
- Ask clarifying questions as needed
- Guide user through completion with clear success criteria

### 5. Knowledge Capture
- Summarize key learnings and insights
- If reusable insight emerged, suggest creating an IM
- Tag with domain, pattern, frameworks used
- Store in appropriate tier:
  - `_Work/` for active project work
  - `_Systems/` for system-specific patterns
  - `_Generic_Theory/` for domain-level reusable knowledge

### 6. Meta-Learning
- Note if pattern didn't fit well → suggest taxonomy update
- Note if framework was ineffective → suggest alternatives
- Watch for process smells (overhead > value)

---

## System Organization

### Contexts (Where You Are)

**Not sequential** - you can enter any context based on your situation.

| Context | When You're Here | Entry Points |
|---------|------------------|--------------|
| **[Exploring](Contexts/Exploring.md)** | Problem space unclear | Fuzzy problem, need understanding |
| **[Designing](Contexts/Designing.md)** | Solution space unclear | Know problem, need structure |
| **[Building](Contexts/Building.md)** | Executing plan | Have plan or just starting |
| **[Capturing](Contexts/Capturing.md)** | Extracting knowledge | Work done, need to document |

**Examples of non-sequential entry:**
- Bug with clear reproduction? → Building (start fixing)
- Asked to document existing system? → Capturing (start there)
- Boss gives detailed spec? → Designing (skip exploring)

### Tools (What You Need)

**Tools for thinking, not "here's how to think"**

Pick tools based on what you need right now, regardless of context:

| Method Category | Thinking Type | What It's For |
|----------------|---------------|---------------|
| **[Problem-Framing Methods](Method_Categories/Problem_Framing_Methods.md)** | Convergent, Linear | Narrow to clarity, find root cause |
| **[Ideation Methods](Method_Categories/Ideation_Methods.md)** | Divergent, Creative | Expand possibilities, generate options |
| **[Research Methods](Method_Categories/Research_Methods.md)** | Inductive, Systems | Gather information, discover patterns |
| **[Problem-Solving Methods](Method_Categories/Problem_Solving_Methods.md)** | Mixed modes | Apply patterns (12 fundamental patterns) |
| **[Structuring Methods](Method_Categories/Structuring_Methods.md)** | Analytical, Synthetic | Organize info (break down/build up) |
| **[Decision Methods](Method_Categories/Decision_Methods.md)** | Convergent, Critical | Choose between options, evaluate |
| **[Format Methods](Method_Categories/Format_Methods.md)** | Synthetic | Templates for plans/docs |
| **[Execution Methods](Method_Categories/Execution_Methods.md)** | Deductive | How to do work (Ralph, agents, etc.) |

**See [Thinking Modes](_Theory/Thinking_Modes.md) for details on thinking types.**

**Key:** Any tool can be used in any context. Thinking types help you choose what fits your current need.

---

## Workflow Conventions

### File Organization & Naming

**Sequential Numbering**: When creating multiple files during a session or task, prefix files with sequential numbers so the order of work is clear:
```
01_initial_investigation.md
02_architecture_design.md
03_implementation_notes.md
```

**Work Location**: Active project work and ephemeral notes go in `_Work/` directory. Only promote to `_Systems/` or `_Generic_Theory/` after quality control and when content is reusable.

### Adding New IMs
1. Draft freeform in `_Work/` (no structural pressure initially)
2. Apply QC/pruning before promotion
3. Move to `_Systems/SubsystemX/` or `_Generic_Theory/` based on reusability
4. Add proper YAML frontmatter with type, lenses, CCCs, tags, and links
5. Ensure headers are chunked appropriately (1-2 paragraphs per section)
6. Link to existing theory rather than duplicating content

### Updating Existing IMs
- Maintain header-based chunking for RAG retrieval
- Update YAML frontmatter if lenses, CCCs, or links change
- Consolidate overlapping IMs when duplication is detected
- Keep prose concise (avoid template mechanization)

### Process Smells to Avoid
Watch for these warning signs:
- Structural overhead exceeding insight value
- Metadata fatigue (inconsistent YAML/tags)
- Link explosion (linking everything "just in case")
- Theory duplication in System IMs
- Template blindness (mechanical following without clarity)
- RAG noise creep (low-quality notes in ingestion)
- Unbounded growth without pruning

### Work Logs

**Task-Level Logging**: When working on a specific task or project, maintain a work log at the task-level folder to track:
- Progress and decisions made
- Blockers encountered
- Questions raised
- Next steps

This creates a chronological record of work that can be referenced later.

### Reference Materials

**Code Maps & Reference**: Use `_Reference/` folders (when present) to store:
- System architecture diagrams
- Code structure maps
- API documentation
- Schema references
- Other lookup materials that support active work

These are stable references that don't change frequently and serve as lookup during execution.

### Multi-Repository Context

**Parent Folder Structure**: Note that some project folders (like RNA) may be parent directories containing multiple repositories. When working in such contexts:
- Understand the multi-repo structure before making changes
- Check which repository you're currently in
- Be aware of dependencies between repositories
- Document cross-repo relationships in IMs

---

## RAG Integration

This repository is designed for RAG ingestion:
- Use sentence-transformers or similar for embeddings
- Chunk by headers (already structured for this)
- Ingest `_Generic_Theory/` and `_Systems/` into vector DB
- Exclude `_Work/` from ingestion until QC'd
- Metadata enables filtering by type, lenses, CCCs, tags

---

## Terminology Reference

For consistent language across the system, refer to `_Theory/Lexicon.md`:

- **Domain**: General area of work (e.g., Architecture, Debugging, Communication)
- **Problem Pattern**: Recognizable, recurring problem type
- **Framework/Theory**: Structured thinking model or methodology
- **Method/Strategy**: Specific technique for applying a framework
- **Boilerplate Prompt**: Reusable template that kicks off work

---

## Available Skills

### Primary Workflow: Interview-to-Prompt System

**`/start-problem`** - Systematic problem scoping and prompt generation

**When to use:** Any time you're starting work on a problem or task

**What it does:**
1. **Interviews you** about the problem (free-form description)
2. **Routes to framework** using Problem Pattern Taxonomy
3. **Reads existing docs** and synthesizes context
4. **Generates complete prompt** in standard format (YAML + Markdown)
5. **Saves to** `_Work/prompts/YYYY-MM-DD_framework_topic.md`
6. **Offers choices:** Execute now, review first, or save for later

**Output:** Complete, autonomous prompt that includes:
- What We're Doing (objective)
- Why It Matters (context, stakeholders, timeline)
- What We Have (synthesized from docs + interview)
- How We'll Do It (framework approach)
- Rules of Engagement (standards, methods)
- Out of Scope (explicit non-goals)
- Done Looks Like (success criteria)
- Template Reference (for execution)

**Benefits:**
- Prompts work in any AI (delegatable)
- Prompts are reusable (save and iterate)
- Documentation synthesized (self-contained)
- Single source of truth (templates remain authoritative)

### Supporting Skills

- `/consolidate-work` - Extract knowledge from scattered notes
- `/decision-matrix` - Multi-method decision analysis
- `/evaluate-planning-options` - Analyze planning formats
- `/map-system` - Understand system architecture
- `/review-unfamiliar-pr` - Review unfamiliar pull requests
- `/build-skill` - Create new skills
- `/validate-skill` - Quality assurance for skills

See `.claude/commands/` for all local skills.

---

## Implementation Status

This cognitive operating system is being built in phases:
- ✅ **Phase 0**: Foundation and planning
- 🔄 **Phase 1**: Creating boilerplate templates for common frameworks
- ⏳ **Phase 2**: Testing and validation with real problems
- ⏳ **Phase 3**: Automation and skill development

---

**For Humans:** See [README.md](README.md) for navigation guide and overview.

**For Documentation Standards:** See [Documentation_Guidelines/](Documentation_Guidelines/) for execution details.

**For Problem-Solving:** Follow the Systematic Problem-Solving Protocol above.
