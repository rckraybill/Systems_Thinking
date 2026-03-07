# Method Category: Structuring Methods

**Thinking Type:** Analytical, Synthetic

**Question Answered:** "How do I organize this information? How do I break this down or build this up?"

**When to Use:** Have information that's unorganized or complex, need to structure it

---

## 🎯 What Are Structuring Methods?

Structuring methods help you **organize information, break down complexity, and create mental models** when facing messy, unorganized, or overwhelming information.

**Analytical thinking (breaking down):** MECE decomposition, task breakdown, problem decomposition
**Synthetic thinking (building up):** Creating hierarchies, building architecture, assembling coherent wholes

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on analytical/synthetic thinking.**

Use these when you need to:

- ✅ Organize scattered information
- ✅ Break down complex problems
- ✅ Find the right level of abstraction
- ✅ Create categories or hierarchies
- ✅ Eliminate overlap and fill gaps
- ✅ Make tacit structure explicit

---

## 🗺 When to Use Structuring Methods

Structuring methods appear across multiple contexts:

| Context | Why Structure? | What You're Structuring |
|--------|----------------|------------------------|
| **[Exploring](../Contexts/Exploring.md)** | Organize exploration findings | Research findings, problem space, options |
| **[Designing](../Contexts/Designing.md)** | Break down work, manage complexity (analytical) | Tasks, deliverables, dependencies |
| **[Capturing](../Contexts/Capturing.md)** | Organize knowledge for retrieval (synthetic) | Information architecture, document structure |

Sometimes used in:
- **Work** - Just-in-time decomposition when tasks are bigger than expected

---

## 🛠 The Structuring Methods

### 1. MECE (Mutually Exclusive, Collectively Exhaustive)

**What it is:** Organize information into categories that don't overlap and together cover everything.

**When to use:**
- Breaking down complex problems
- Creating category systems
- Ensuring completeness without redundancy
- "How do I organize this without overlap or gaps?"

**How it works:**
1. List all items/concepts to organize
2. Find natural groupings
3. Check for overlap (Mutually Exclusive)
4. Check for gaps (Collectively Exhaustive)
5. Refine until MECE

**Example - Not MECE:**
```
Improve app performance:
- Make it faster
- Reduce latency
- Optimize code
```
*(These overlap heavily)*

**Example - MECE:**
```
Improve app performance:
- Database optimization
- Frontend bundle size
- API response time
- Caching strategy
```
*(Distinct categories, cover the space)*

**Outputs:**
- Clean category structure
- No blind spots
- Clear boundaries

**Related frameworks:**
- Pyramid Principle (Barbara Minto)
- Issue trees (consulting frameworks)

---

### 2. Decomposition / Work Breakdown Structure (WBS)

**What it is:** Break large problems into progressively smaller, manageable pieces.

**When to use:**
- Planning large projects
- Creating task lists
- Managing complexity
- "This is too big - how do I break it down?"

**How it works:**
1. Start with top-level goal or deliverable
2. Break into major components (what must happen?)
3. Break each component into sub-tasks
4. Continue until tasks are atomic (< 1-2 hours)
5. Identify dependencies

**Decomposition strategies:**
- **By phase**: Setup → Build → Test → Deploy
- **By component**: Frontend → Backend → Database → Infrastructure
- **By feature**: Feature A → Feature B → Feature C
- **By role**: Design → Development → QA → Ops

**Outputs:**
- Hierarchical task structure
- Atomic, executable tasks
- Clear scope per task

**See also:** [Atomic Task Theory](../_Reference/Atomic Task Theory.md) for detailed decomposition principles

---

### 3. Atomic Task Decomposition

**What it is:** Break work into single-purpose, verifiable units (one verb, one outcome).

**When to use:**
- Planning execution
- Creating AI-executable tasks
- Reducing cognitive load
- "How do I make this task clearer?"

**Atomic task rules:**
- **Single Verb Rule**: One action per task (if multiple verbs, split it)
- **Clear Input/Output**: Can describe "Input → Process → Output" in one line
- **Verifiable Success**: Binary pass/fail criteria
- **Time-bounded**: < 1-2 hours (ideally)

**Example - Not Atomic:**
```
"Analyze the dataset and propose optimizations and rewrite the pipeline"
```
*(Three verbs, three tasks)*

**Example - Atomic:**
```
1. Analyze dataset characteristics
2. Identify bottlenecks
3. Propose optimizations
4. Rewrite pipeline section X
```
*(One verb each, clear scope)*

**Outputs:**
- Executable tasks
- Clear done state
- Minimal dependencies

**See:** [Atomic Task Theory](../_Reference/Atomic Task Theory.md) - Full theory and examples

---

### 4. Categorization & Tagging

**What it is:** Assign items to categories or apply tags for organization and retrieval.

**When to use:**
- Building knowledge bases
- Organizing information for RAG
- Creating faceted navigation
- "How do I make this findable?"

**How it works:**
1. Identify categorization dimensions (what facets matter?)
2. Define category values for each dimension
3. Apply categories/tags to items
4. Create navigation or filters

**Example - Multi-dimensional tagging:**
```
Document metadata:
- Type: IM, Reference, Template
- Domain: Ideation, Planning, Work, Documentation
- Method: Research, Structuring, Decision
- CCC: Reliability, Security, Cost, Observability
```

**Outputs:**
- Tagged/categorized items
- Faceted navigation
- Filterable collections

**Related concepts:**
- Folksonomy (user-generated tags)
- Taxonomy (hierarchical categories)
- Faceted classification

---

### 5. Hierarchical Structuring

**What it is:** Organize information into parent-child relationships (trees).

**When to use:**
- Creating outlines
- Organizing documentation
- Building navigation structures
- "What's the logical flow from high-level to detail?"

**How it works:**
1. Identify top-level concepts (what are the main buckets?)
2. Nest sub-concepts under parents
3. Verify each level is MECE
4. Ensure consistent depth (where appropriate)

**Example:**
```
Systems Thinking Framework
├── Domains (lifecycle)
│   ├── Ideation
│   ├── Planning
│   ├── Work
│   └── Documentation
├── Method Categories (tools)
│   ├── Research Methods
│   ├── Structuring Methods
│   └── ...
└── Reference (theory)
    ├── Frameworks
    ├── Patterns
    └── ...
```

**Outputs:**
- Tree structure
- Logical navigation
- Clear parent-child relationships

---

### 6. Mind Mapping / Concept Mapping

**What it is:** Visual, non-linear organization of related concepts.

**When to use:**
- Early ideation
- Brainstorming
- Exploring relationships
- "How does this all connect?"

**How it works:**
1. Start with central concept
2. Branch out with related concepts
3. Connect related ideas
4. Add notes and details
5. (Later) Convert to hierarchical structure if needed

**Outputs:**
- Visual concept map
- Relationship web
- Connected ideas

**Tools:**
- Obsidian canvas
- Miro, Mural
- Paper and pen

---

## 🧭 Choosing the Right Structuring Method

Use this decision tree:

```
START: What do you need to organize?

├─ "Break down complex problem without overlap"
│  └─ → MECE

├─ "Break large project into tasks"
│  └─ → Decomposition / WBS

├─ "Make tasks executable and verifiable"
│  └─ → Atomic Task Decomposition

├─ "Make information findable"
│  └─ → Categorization & Tagging

├─ "Create logical document structure"
│  └─ → Hierarchical Structuring

└─ "Explore relationships and connections"
   └─ → Mind Mapping
```

**You may use multiple methods** in sequence.

---

## 🔄 Common Structuring Workflows

### Workflow 1: Ideation → Planning
```
1. Mind Mapping
   └─ Explore problem space
2. MECE
   └─ Organize findings into clean categories
3. Decomposition
   └─ Break into deliverables
4. Atomic Task Decomposition
   └─ Create executable tasks
```

### Workflow 2: Documentation
```
1. Categorization
   └─ Tag and organize content
2. Hierarchical Structuring
   └─ Create outline
3. MECE check
   └─ Verify no overlap or gaps
```

### Workflow 3: Complex Planning
```
1. MECE
   └─ Identify major workstreams
2. WBS (Decomposition)
   └─ Break each workstream into phases
3. Atomic Tasks
   └─ Break phases into executable tasks
```

---

## 🧠 Decision Lenses for Structuring

### 🟢 Patterns
- **Recurring structures** (hierarchies, networks, sequences)
- **Common decomposition strategies** (by phase, by component, by role)
- **Standard categorization schemes** (MECE, taxonomies)

### 🟡 Tensions
- **Simple vs Complete** (easy to understand vs captures all detail)
- **Rigid vs Flexible** (fixed structure vs adaptive)
- **Upfront vs Emergent** (structure first vs structure as you learn)
- **Breadth vs Depth** (how many levels of hierarchy?)

### 🔵 Levers
- **Granularity** (how small to break things down)
- **Categorization dimensions** (what facets to use)
- **Hierarchy depth** (flat vs deeply nested)
- **Atomicity threshold** (what counts as "atomic enough")

### 🔴 Smells
- **Category overlap** (not mutually exclusive)
- **Gaps in coverage** (not collectively exhaustive)
- **Inconsistent depth** (some branches detailed, others shallow)
- **Over-decomposition** (breaking things down too far)
- **Under-decomposition** (tasks still too vague)
- **Forced fit** (structure doesn't match content)

### 🟣 Revisit Triggers
- **Structure doesn't match reality** (categories are wrong)
- **Overlap discovered** (not actually MECE)
- **Missing pieces** (gaps in coverage)
- **Too complex** (structure itself is overwhelming)

---

## 📚 Related Resources

### Reference Docs
- **[Atomic Task Theory](../_Reference/Atomic Task Theory.md)** - Deep dive on task decomposition ⭐
- [Problem Pattern Taxonomy](../_Reference/Problem Pattern Taxonomy.md) - MECE structure example
- [Domain Theories and Frameworks](../_Reference/Domain Theories and Frameworks.md) - Structuring frameworks

### Templates
Most templates use structuring implicitly:
- [03_Problem_Statement_Canvas.md](../Templates/03_Problem_Statement_Canvas.md) - Structured problem framing
- [02_Multi_Criteria_Decision_Analysis.md](../Templates/02_Multi_Criteria_Decision_Analysis.md) - MECE alternatives

### Skills
- `/consolidate-work` - Structure scattered notes
- `/start-problem` - Framework-guided structuring

### Domains That Use Structuring
- [Ideation](../Domains/01_Ideation.md) - Structure exploration
- [Planning](../Domains/02_Planning.md) - Structure work
- [Documentation](../Domains/04_Documentation.md) - Structure knowledge

---

## 💡 Tips for Effective Structuring

**Starting to structure:**
1. **Dump first, structure later** - Get everything out, then organize
2. **Look for natural groups** - Don't force structure prematurely
3. **Use templates** - Many structures are reusable
4. **Iterate** - First structure rarely perfect

**During structuring:**
- **Check MECE** - No overlap? No gaps?
- **Consistent abstraction level** - Items in same category should be comparable
- **Name categories clearly** - Should be self-evident what goes where
- **Test with examples** - Does structure hold up with real items?

**Validating structure:**
- **Can someone else understand it?**
- **Does it help or just add complexity?**
- **Can you find things easily?**
- **Does it match how people think?**

**When stuck:**
- Try different decomposition strategy (phase → component → feature)
- Switch method (MECE → Mind Map → Hierarchy)
- Look at similar problems - how were they structured?
- Ask "What's the one level up abstraction?"

---

## 🎯 Structuring for Different Contexts

### For Planning
- **Use:** Decomposition → Atomic Tasks
- **Goal:** Executable, verifiable tasks
- **Check:** Can someone pick up a task and do it?

### For Documentation
- **Use:** MECE → Hierarchical Structure → Tagging
- **Goal:** Findable, navigable knowledge
- **Check:** Can someone find what they need?

### For Ideation
- **Use:** Mind Map → MECE → Categories
- **Goal:** Organized exploration
- **Check:** Have we covered the space without overlap?

### For RAG/Knowledge Management
- **Use:** Categorization + Tagging + Hierarchies
- **Goal:** Semantic retrieval
- **Check:** Can RAG find relevant chunks?

---

**Next:** After structuring, typically move to [Decision Methods](Decision_Methods.md) if you need to choose between options, or [Format Methods](Format_Methods.md) if you need to communicate the structure.
