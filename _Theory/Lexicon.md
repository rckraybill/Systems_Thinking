---
type: Theory
tags: lexicon, terminology, definitions
related: Problem_Pattern_Taxonomy, Domain_Theories_and_Frameworks
created: 2026-02-27
updated: 2026-03-09
---

# Lexicon - Terminology Guide

*Clear definitions for terms used throughout the meta-framework*

---

## 🎯 Purpose

Avoid confusion by having consistent terminology when discussing the cognitive operating system. Use these definitions throughout all documents.

---

## 📚 Core Hierarchy

### Domain (Broadest Level)

**Definition**: A general area of professional work or type of activity

**Characteristics**:
- Broad category of work (e.g., Architecture, Communication, Problem-Solving)
- Contains multiple problem patterns
- May span multiple job functions

**Examples**:
- System Architecture Design
- Data & Analysis
- Decision Making
- Writing & Communication
- Innovation & Experimentation

**Usage**: "Which **domain** does this work fall into?"

---

### Problem Pattern (Specific Instance)

**Definition**: A recognizable, recurring problem type within a domain

**Characteristics**:
- Specific enough to be recognizable ("I've seen this before")
- Generic enough to apply across contexts
- Can be mapped to specific frameworks/strategies

**Examples**:
- "Need to choose between 3 vendor options" (Decision Making domain)
- "Production system is failing" (Debugging & Troubleshooting domain)
- "Scattered notes need to become a deliverable" (Documentation domain)
- "Need to understand an unfamiliar codebase" (Code Review domain)

**Usage**: "What **problem pattern** am I dealing with?"

---

### Framework / Theory (Approach)

**Definition**: A structured thinking model, methodology, or established body of knowledge for approaching a problem

**Characteristics**:
- Named, established approach (often from literature/practice)
- Provides conceptual structure
- May have multiple implementation methods

**Examples**:
- Multi-Criteria Decision Analysis (MCDA)
- Hypothesis-Driven Debugging
- Pyramid Principle (Barbara Minto)
- Lean Startup (Build-Measure-Learn)
- MECE (Mutually Exclusive, Collectively Exhaustive)

**Usage**: "Which **framework** should I apply to this problem pattern?"

---

### Method / Strategy (Implementation)

**Definition**: A specific technique, tactic, or execution approach for applying a framework

**Characteristics**:
- Concrete, actionable steps
- "How" you implement the framework
- May be one of several ways to execute the same framework

**Examples**:
- Atomic task decomposition (method for breaking down work)
- Ralph Wiggum loop (strategy for autonomous development)
- 5 Whys technique (method for root cause analysis)
- A/B testing (method for experimentation)
- Weighted scoring (method within MCDA framework)

**Usage**: "What **method** will I use to execute this framework?"

---

### Boilerplate Prompt (Artifact)

**Definition**: A reusable template that kicks off work in a specific problem pattern, pre-filled with the framework structure

**Characteristics**:
- Copy-paste ready
- Fill-in-the-blanks format
- Includes the framework structure
- Can be used with AI or human execution

**Example**:
```
Research [TOPIC] using reduction of unknowns:
1. Known knowns: [list current knowledge]
2. Known unknowns: [specific questions to answer]
3. Exploration zones: [areas to scan for unknown unknowns]

For each unknown:
- Hypothesis
- Investigation method
- Success criteria
```

**Usage**: "What's the **boilerplate prompt** for this problem pattern?"

---

## 🔗 Relationships

### Visual Hierarchy

```
Domain: Decision Making
  ↓
Problem Pattern: "Choose between multiple options with uncertainty"
  ↓
Framework: Multi-Criteria Decision Analysis (MCDA)
  ↓
Method: Weighted scoring with sensitivity analysis
  ↓
Boilerplate Prompt: "Evaluate decision: [DECISION_NAME]..."
```

---

## 📋 Additional Terms

### Intermediate Packet (IM)

**Definition**: An atomic, reusable unit of knowledge that captures a specific concept, decision, or pattern

**Characteristics**:
- Chunked by headers (1-2 paragraphs per section)
- Tagged with YAML frontmatter for RAG retrieval
- Linked to other IMs rather than duplicating content
- Annotated with Decision Lenses and CCCs

**Usage**: Store knowledge in **IMs** for future retrieval and reuse

---

### Decision Lenses

**Definition**: Five mental triggers for analyzing systems and decisions

**The Five Lenses**:
- 🟢 **Patterns**: Recurring shapes, flows, or behaviors
- 🟡 **Tensions**: Forces, tradeoffs, competing priorities
- 🔵 **Levers**: Variables or knobs you can adjust
- 🔴 **Smells**: Early warnings, anti-patterns, signs of trouble
- 🟣 **Revisit Triggers**: Conditions that warrant re-evaluation

**Usage**: Annotate IMs and decisions with **Decision Lenses**

---

### Cross-Cutting Considerations (CCCs)

**Definition**: High-level quality attributes that span multiple domains and systems

**The Six CCCs**:
- Reliability / Fault Tolerance
- Security / Compliance
- Observability / Monitoring
- Cost / Efficiency
- Maintainability / Operability
- Alignment / Standards

**Usage**: Tag IMs with relevant **CCCs** to enable filtering in RAG systems

---

### Three-Tier Knowledge Structure

**Definition**: Organizational system for knowledge based on reusability

**The Three Tiers**:
1. **Generic Theory** (`_Generic_Theory/`): Domain-level reusable knowledge, frameworks, theories
2. **Systems** (`_Systems/`): System-specific IMs that reference generic theory
3. **Work** (`_Work/`): Active project execution, ephemeral notes, ad-hoc work

**Usage**: Store reusable knowledge in **Generic Theory**, system-specific notes in **Systems**, temporary work in **Work**

---

### Process Smell

**Definition**: A warning sign that a process, system, or approach is degrading or problematic

**Characteristics**:
- Observable pattern that signals trouble
- May not be immediately broken but indicates risk
- Triggers investigation or remediation

**Examples**:
- Structural overhead exceeding insight value
- Metadata fatigue (inconsistent tags)
- Link explosion (linking everything "just in case")
- Template blindness (mechanical following without thinking)

**Usage**: Document **process smells** to recognize when systems degrade

---

### RAG (Retrieval Augmented Generation)

**Definition**: AI technique that retrieves relevant documents/chunks before generating responses

**How It Works**:
1. User asks question
2. System retrieves relevant IMs/documents from vector database
3. Retrieved content is injected into AI prompt as context
4. AI generates response using retrieved knowledge

**Usage**: Structure IMs to be **RAG-ready** (headers, metadata, linking)

---

## 🎨 Usage Examples

### Example 1: Architecture Work

- **Domain**: System Architecture Design
- **Problem Pattern**: "Need to design a new data pipeline"
- **Framework**: 7-Step Architecture Canvas
- **Methods**: Vendor-neutral capability layers, Decision Lenses annotation
- **Boilerplate Prompt**: "I need to architect [SYSTEM_NAME]. Using the 7-step canvas..."
- **Artifact**: IMs for each major component, stored in `_Systems/PipelineName/`

---

### Example 2: Research Work

- **Domain**: Research & Analysis
- **Problem Pattern**: "Investigating unfamiliar technology for evaluation"
- **Framework**: Reduction of Unknowns Model
- **Methods**: Breadth-first search (landscape scan), then depth-first (deep dive)
- **Boilerplate Prompt**: "Research [TECH] using reduction of unknowns: 1. Known knowns..."
- **Artifact**: Research IM with findings, confidence levels, revisit triggers

---

### Example 3: Communication Work

- **Domain**: Writing & Communication
- **Problem Pattern**: "Need to write technical proposal for executives"
- **Framework**: Pyramid Principle + SCQA
- **Methods**: Technical storytelling translation layers (exec/manager/technical)
- **Boilerplate Prompt**: "Write [DOC_TYPE] for [AUDIENCE]..."
- **Artifact**: Structured document with conclusion-first, progressive disclosure

---

## 🔄 How Terms Work Together

**Meta-Workflow Using This Lexicon**:

1. **Recognize Domain**: "This is a Communication problem"
2. **Identify Problem Pattern**: "I need to write a technical proposal"
3. **Select Framework**: "I'll use Pyramid Principle + SCQA"
4. **Choose Methods**: "Executive translation layer, conclusion-first structure"
5. **Use Boilerplate Prompt**: Load template, fill in specifics
6. **Execute & Capture**: Do the work, create IMs for learnings
7. **Tag & Store**: Annotate with Decision Lenses, CCCs, store in appropriate tier

---

## 📖 When to Use Which Term

### In Conversation:
- "What **domain** are you working in?" → Broad categorization
- "What **problem pattern** does this match?" → Pattern recognition
- "Which **framework** applies here?" → Choosing approach
- "What **method** will you use?" → Execution details
- "Do you have a **boilerplate** for this?" → Template request

### In Documentation:
- **Domain** headings for organizing theory documents
- **Problem Pattern** as section titles in taxonomy
- **Framework** names when describing approaches
- **Methods** as bullet points or sub-sections
- **Boilerplate Prompts** in templates or code blocks

### In RAG Metadata:
```yaml
---
type: IM
domain: Decision Making
pattern: Vendor Selection
frameworks: [MCDA, Sensitivity Analysis]
methods: [Weighted Scoring, Criteria Mapping]
tags: #decision #vendor #evaluation
---
```

---

## ✅ Quick Reference

| Term | Level | Question It Answers |
|------|-------|---------------------|
| **Domain** | Broadest | What area of work? |
| **Problem Pattern** | Specific | What recurring problem? |
| **Framework** | Conceptual | What approach/theory? |
| **Method** | Tactical | How to execute? |
| **Boilerplate Prompt** | Artifact | Ready-to-use template? |
| **IM** | Knowledge Unit | Reusable insight? |
| **Decision Lenses** | Analysis Tool | What patterns/tensions/levers? |
| **CCCs** | Quality Attributes | What quality concerns? |

---

## 🔄 Evolution of This Lexicon

This lexicon should evolve as the meta-framework matures. Update it when:
- Terms are being used inconsistently
- New concepts emerge that need names
- Existing terms prove confusing or overlapping
- Better terminology is discovered in literature

---

*Use this lexicon consistently to avoid confusion. When in doubt, refer back to this document.*
