# Method Category: Format Methods

**Thinking Type:** Synthetic

**Question Answered:** "What format/template should I use? How should I structure this document or plan?"

**When to Use:** Need to choose structure for plans or documentation

---

## 🎯 What Are Format Methods?

Format methods help you **choose the right structure and template** for planning and documentation.

**Synthetic thinking:** Building up coherent wholes, assembling structured documents

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on synthetic thinking.**

Use these when you need to:

- ✅ Choose how to structure a plan or document
- ✅ Match format to audience and purpose
- ✅ Ensure completeness (what sections to include)
- ✅ Communicate effectively
- ✅ Follow established conventions
- ✅ Create consistency across projects

---

## 🗺 When to Use Format Methods

Format methods appear in two main contexts:

| Context | Why Format? | What You're Formatting |
|--------|-------------|----------------------|
| **[Designing](../Contexts/Designing.md)** | Structure how to do work | Plans, roadmaps, PRDs, task lists |
| **[Capturing](../Contexts/Capturing.md)** | Structure knowledge to share | READMEs, RFCs, ADRs, tutorials, references |

---

## 🛠 The Format Methods

### 0. System Documentation Format ⭐ (Preferred for _Systems Folders)

**Theory:** Consistent 6-file structure for documenting complex systems, combining systems engineering, decision lenses, and investigation tools.

**When to use:**
- ✅ Documenting a complex system (microservice, data pipeline, subsystem)
- ✅ Building investigation resources for future work
- ✅ Capturing system knowledge for team onboarding
- ✅ Creating RAG-ready system documentation

**NOT for:**
- ❌ Project plans (use Planning Formats below)
- ❌ General documentation (use Diátaxis)
- ❌ Small utilities or libraries (use README + API docs)

**Structure:**
```
{System_Name}/
├── 01_Overview.md      → Purpose, position in pipeline, tech stack, what/why
├── 02_Flows.md         → Data movement using systems engineering (stocks, flows, feedback loops)
├── 03_Toolkit.md       → Investigation menu (commands, queries, monitoring) - NO examples
├── 04_Tutorials.md     → Proven patterns from successful work - WITH examples
├── 05_Lenses.md        → Decision lenses (🟢 Patterns, 🟡 Tensions, 🔵 Levers, 🔴 Smells, 🟣 Revisit Triggers)
├── 06_Cross_Cutting.md → System-wide concerns (Reliability, Observability, Cost, Security, Maintainability, Alignment)
└── Reference/          → MECE-validated deep-dive docs (when main files aren't enough)
    └── README.md       → Navigation for Reference docs
```

**Key Design Principles:**
- **Numbered ordering (01-06)**: Clear reading path, no decision fatigue
- **Separation of menu vs recipes**: Toolkit = what's available, Tutorials = how to use
- **Systems engineering language**: Stocks, flows, feedback loops, state machines
- **Decision lenses**: Pattern recognition for investigating issues
- **MECE Reference**: No duplication, only deep-dive content

**YAML Frontmatter (all 6 files):**
```yaml
---
type: {Overview|Flows|Toolkit|Tutorials|Lenses|Cross_Cutting}
system: {System_Name}
tags: #{relevant-tags}
purpose: {Brief purpose statement}
---
```

**File Size Management:**

When files grow large, apply these guidelines:

**Toolkit.md (Investigation Menu):**
- ✅ **Keep as single file** if < 500 lines and logically organized
- 🔄 **Use subheadings** extensively (## Category, ### Specific Tool)
- 📂 **Split into subfolders** when > 500 lines OR when natural categories emerge:
  ```
  Toolkit/
  ├── README.md              → Menu of menus (navigation)
  ├── Local_Execution.md     → How to run locally
  ├── Investigation_Queries.md → SQL/BigQuery queries
  ├── Code_Navigation.md     → Finding components
  ├── Monitoring.md          → Dashboards, metrics, logs
  └── Quick_Reference.md     → Common commands
  ```
- 🎯 **Principle**: If you're scrolling more than 3 screens to find a tool, split it

**Tutorials.md (Proven Patterns):**
- ✅ **Keep as single file** if < 5 tutorials (typically < 1000 lines)
- 🔄 **Add navigation header** with anchor links when 5-10 tutorials
- 📂 **Split by problem type** when > 10 tutorials:
  ```
  Tutorials/
  ├── README.md                    → Index with problem types
  ├── Debugging/
  │   ├── Fix_Field_Discrepancy.md
  │   └── Performance_Investigation.md
  ├── Migration/
  │   ├── Backend_Migration.md
  │   └── Schema_Update.md
  └── Feature_Development/
      └── Add_New_Field.md
  ```
- 🎯 **Principle**: If readers can't scan tutorial titles in < 10 seconds, organize by category

**Other Files (01_Overview, 02_Flows, 05_Lenses, 06_Cross_Cutting):**
- ✅ **Keep as single file** (rarely grow unmanageably)
- 🔄 **Use progressive disclosure** (high-level first, details later)
- 📂 **Reference/ subfolder** for deep dives (don't split main files)

**Merging New Information:**

When you discover new information during work:

1. **During investigation** (in _Work/ folder):
   - Create investigation log with findings
   - Note which Toolkit items you used
   - Document what worked

2. **After successful resolution**:
   - **Toolkit.md**: Add any new tools/commands discovered (menu only, no examples)
   - **Tutorials.md**: Extract step-by-step pattern (with examples, before/after)
   - **Lenses.md**: Add new smells/patterns if they're recurring
   - **Reference/**: Add deep technical details if needed (MECE check first)

3. **Avoid duplication**:
   - ✅ Tool description in Toolkit → Example usage in Tutorial → Link between them
   - ❌ Same tool documented in both Toolkit AND Tutorial

4. **MECE validation before adding to Reference/**:
   ```
   Questions to ask:
   - Is this already in one of the 6 main files?
   - Does this add significant new detail?
   - Is this duplicated elsewhere in Reference/?
   - Does this serve a specific deep-dive purpose?

   Only add if: Unique AND too detailed for main files
   ```

**Decision Tree for File Splits:**

```
Is file > 500 lines?
├─ No → Keep as single file
└─ Yes
   ├─ Are there natural categories? (Yes/No)
   │  ├─ Yes → Split into subfolder with README
   │  └─ No → Keep single file, improve navigation with:
   │           - Table of contents at top
   │           - Clear ## Category headers
   │           - Anchor links
   │
   └─ Can readers find what they need in < 30 seconds?
      ├─ Yes → Keep as is (navigation works)
      └─ No → Split by category
```

**Template:** See [Templates/11_System_Documentation.md](../Templates/11_System_Documentation.md) for complete example and detailed creation guide

**Maintenance:**
- Extract successful patterns from _Work/ to Tutorials
- Add new tools to Toolkit as discovered
- Apply MECE analysis to Reference/ periodically
- Split files when navigation becomes difficult (use metrics above)

---

### 1. Planning Formats

Planning formats structure **how you'll do the work**.

**See:** [Planning Format Alternatives](../_Reference/Planning Format Alternatives.md) for detailed decision tree and 7+ formats

**Quick reference:**

| Format | When to Use | Structure |
|--------|-------------|-----------|
| **Task List** | Simple, sequential work | Flat list with checkboxes |
| **PRD** | Product features | Problem → Solution → Requirements → Success |
| **RFC** | Technical proposals | Context → Proposal → Alternatives → Decision |
| **Project Plan** | Complex, multi-person work | Phases → Milestones → Tasks → Dependencies |
| **Roadmap** | Long-term vision | Timeline → Themes → Features |
| **ADR** | Architecture decisions | Context → Decision → Consequences |
| **Ralph PRD** | Autonomous AI execution | Tasks with verification criteria |

**Decision tree:**
```
What kind of work?

├─ Simple, solo, sequential
│  └─ → Task List

├─ Product feature
│  └─ → PRD

├─ Technical design
│  └─ → RFC or ADR

├─ Complex project, multiple people
│  └─ → Project Plan

├─ Long-term strategy
│  └─ → Roadmap

└─ AI-executable work
   └─ → Ralph PRD
```

**Skill:** `/evaluate-planning-options` - Analyze existing plan, recommend format

---

### 2. Documentation Formats

Documentation formats structure **knowledge to share**.

#### Diátaxis Framework (4 Types)

**Theory:** Documentation serves four distinct purposes. Match format to purpose.

| Type | Purpose | Audience | Structure |
|------|---------|----------|-----------|
| **Tutorial** | Teach how to do something | Learning-oriented | Step-by-step, practical |
| **How-To Guide** | Solve a specific problem | Problem-oriented | Goal → Steps → Success |
| **Reference** | Lookup information | Information-oriented | Organized lookup (API docs, commands) |
| **Explanation** | Understand concepts | Understanding-oriented | Context → Theory → Examples |

**Decision tree:**
```
What does the reader need?

├─ "Teach me to use this"
│  └─ → Tutorial

├─ "Help me solve problem X"
│  └─ → How-To Guide

├─ "I need to look up parameter Y"
│  └─ → Reference

└─ "Help me understand why this works"
   └─ → Explanation
```

**Example - Same topic, four formats:**
```
Topic: Git branches

Tutorial: "Your First Git Branch (Tutorial for beginners)"
How-To: "How to Merge a Feature Branch"
Reference: "Git Branch Commands Reference"
Explanation: "Understanding Git Branching Model"
```

---

#### MECE Structure

**Theory:** Organize information into Mutually Exclusive, Collectively Exhaustive categories.

**When to use:**
- Reference documentation
- Knowledge bases
- Category systems

**Structure:**
```
Topic
├── Category A (distinct, complete)
├── Category B (distinct, complete)
└── Category C (distinct, complete)

Together: covers everything
Individually: no overlap
```

**Example:**
```
Cloud Services Documentation
├── Compute (VMs, containers, serverless)
├── Storage (object, block, file)
├── Database (SQL, NoSQL, caching)
└── Networking (VPC, load balancers, CDN)
```

---

#### SCQA (Situation, Complication, Question, Answer)

**Theory:** Narrative structure that builds tension and provides resolution.

**When to use:**
- RFCs
- Decision documents
- Proposals
- Convincing writing

**Structure:**
1. **Situation**: Set the context (what's the current state?)
2. **Complication**: Introduce the problem (why is this an issue?)
3. **Question**: Frame what needs to be answered (what should we do?)
4. **Answer**: Provide the solution (here's what we propose)

**Example:**
```
Situation: Our API response time has been stable at 200ms for 2 years

Complication: User growth increased 10x, and we're now seeing 2s response times during peak

Question: How do we reduce API latency back to acceptable levels?

Answer: Implement caching layer + database indexing (detailed below)
```

**Related:** Pyramid Principle (Barbara Minto)

---

#### Architecture Decision Record (ADR)

**Theory:** Document significant decisions for future reference.

**When to use:**
- Architectural choices
- Technology selections
- Major tradeoffs

**Structure:**
```
# ADR-001: [Decision Title]

## Status
Proposed | Accepted | Deprecated | Superseded

## Context
What forces are at play? What's the situation?

## Decision
What did we decide?

## Consequences
What are the results? Tradeoffs? Implications?

## Alternatives Considered
What else did we evaluate? Why not those?
```

**Example:**
```
# ADR-003: Use PostgreSQL for primary database

Status: Accepted

Context: Need relational database, ACID guarantees, JSON support

Decision: Use PostgreSQL 14+

Consequences:
+ Strong consistency, mature ecosystem
+ JSON support via jsonb
- More operational overhead than managed NoSQL
- Vertical scaling limits

Alternatives: MongoDB (less ACID), DynamoDB (vendor lock-in)
```

---

#### Intermediate Packet (IM) Format

**Theory:** Atomic, reusable units of knowledge optimized for RAG retrieval.

**When to use:**
- Capturing reusable patterns
- Building knowledge base
- RAG-ready documentation

**Structure:**
```yaml
---
type: IM
lenses: Patterns, Tensions, Levers, Smells, Revisit_Triggers
CCC: Reliability, Cost, Observability
tags: #domain #specific
links: [[Related_Doc]]
---

# IM Title

## Context
1-2 paragraphs

## Content
Chunked by headers (1-2 paragraphs each)

## Decision Lenses
🟢 Patterns: ...
🟡 Tensions: ...
🔵 Levers: ...
🔴 Smells: ...
🟣 Revisit Triggers: ...
```

**See:** [CLAUDE.md](../CLAUDE.md) for full IM specification

---

### 3. Specialized Formats

#### README Format
```
# Project Name
Brief description

## Installation
How to set up

## Usage
How to use

## Contributing
How to contribute

## License
```

#### API Documentation
```
# Endpoint Name
Brief description

## Request
Method, URL, parameters

## Response
Status codes, body structure

## Examples
Sample requests/responses

## Errors
Common error cases
```

---

## 🧭 Choosing the Right Format

### For Planning:

```
What are you planning?

├─ Simple task sequence → Task List
├─ Product feature → PRD
├─ Technical design → RFC or ADR
├─ Complex project → Project Plan
├─ Long-term vision → Roadmap
└─ AI-executable → Ralph PRD
```

**See:** [Planning Format Alternatives](../_Reference/Planning Format Alternatives.md) for comprehensive guide

---

### For Documentation:

```
What's the purpose?

├─ Teach someone → Tutorial (Diátaxis)
├─ Solve a problem → How-To (Diátaxis)
├─ Lookup information → Reference (Diátaxis)
├─ Explain concepts → Explanation (Diátaxis)
├─ Document decision → ADR
├─ Propose change → RFC or SCQA
└─ Capture reusable knowledge → IM
```

---

## 🔄 Common Format Workflows

### Workflow 1: Start New Project
```
1. Create README (overview)
2. Create PRD or RFC (what we're building)
3. Create Task List or Project Plan (how we'll build it)
4. (Later) Create ADRs (decisions we made)
```

### Workflow 2: Document Existing System
```
1. Create Explanation (how it works)
2. Create Reference (API/command docs)
3. Create How-To Guides (common tasks)
4. (Optional) Tutorial (onboarding)
```

### Workflow 3: Propose Change
```
1. Write RFC with SCQA structure
2. Create ADR if accepted
3. Update relevant How-To or Reference docs
```

---

## 🧠 Decision Lenses for Formats

### 🟢 Patterns
- **Recurring formats** (READMEs, RFCs, ADRs)
- **Domain conventions** (what's standard in this field?)
- **Audience expectations** (what do they expect to see?)

### 🟡 Tensions
- **Structure vs Flexibility** (rigid template vs freeform)
- **Completeness vs Brevity** (comprehensive vs concise)
- **Standard vs Custom** (follow convention vs create new format)
- **Process vs Content** (form-filling vs thinking)

### 🔵 Levers
- **Format choice** (which template)
- **Section depth** (how detailed per section)
- **Customization** (adapt template to context)
- **Metadata richness** (tags, links, frontmatter)

### 🔴 Smells
- **Wrong format** (tutorial when people need reference)
- **Template blindness** (filling sections mechanically)
- **Missing sections** (incomplete format)
- **Over-customization** (defeats purpose of standard format)
- **Format proliferation** (too many custom formats)

### 🟣 Revisit Triggers
- **Format doesn't fit content**
- **Audience confused** (wrong structure)
- **Missing information** (format incomplete)
- **Better format discovered**

---

## 📚 Related Resources

### Reference Docs
- **[Planning Format Alternatives](../_Reference/Planning Format Alternatives.md)** - Comprehensive planning format guide ⭐
- [Documentation Frameworks](../_Reference/Documentation Frameworks.md) - Deep theory on documentation
- [CLAUDE.md](../CLAUDE.md) - IM format specification

### Templates
All files in [Templates/](../Templates/) are format examples:
- [01_Hypothesis_Driven_Debugging.md](../Templates/01_Hypothesis_Driven_Debugging.md)
- [02_Multi_Criteria_Decision_Analysis.md](../Templates/02_Multi_Criteria_Decision_Analysis.md)
- [03_Problem_Statement_Canvas.md](../Templates/03_Problem_Statement_Canvas.md)
- And more...

### Skills
- `/evaluate-planning-options` - Analyze and recommend planning formats
- `/consolidate-work` - Structure scattered notes into format

### Domains That Use Formats
- [Planning](../Domains/02_Planning.md) - Planning formats
- [Documentation](../Domains/04_Documentation.md) - Documentation formats

---

## 💡 Tips for Using Formats

**Choosing formats:**
1. **Match to purpose** - What are you trying to achieve?
2. **Match to audience** - Who will read this?
3. **Use existing formats** - Don't reinvent wheels
4. **Start with template** - Adapt as needed

**Using templates:**
- **Understand why** each section exists
- **Adapt, don't just fill** - Think while writing
- **Skip irrelevant sections** - Template is guide, not law
- **Add sections if needed** - Template may not cover everything

**Creating consistency:**
- **Pick standard formats** for recurring needs (all PRDs same format)
- **Document your conventions** (what format when?)
- **Update templates** as you learn
- **Balance consistency with flexibility**

**When format feels wrong:**
- Check if you chose right format for purpose
- Consider if you're thinking or just filling template
- Ask "Would a different format work better?"
- Remember: format serves content, not vice versa

---

## 🎯 Format Selection by Context

### For Solo Work
- **Use:** Lightweight formats (Task List, simple PRD)
- **Skip:** Heavy process (detailed project plans)

### For Team Work
- **Use:** Standard formats (RFC, ADR, PRD)
- **Why:** Shared understanding, consistency

### For External Communication
- **Use:** Polished formats (SCQA, Diátaxis)
- **Why:** Audience expects professional structure

### For RAG/Knowledge Management
- **Use:** IM format with metadata
- **Why:** Optimized for semantic retrieval

---

**Next:** After choosing format, use [Structuring Methods](Structuring_Methods.md) to organize content, then [Documentation](../Domains/04_Documentation.md) phase to write and publish.
