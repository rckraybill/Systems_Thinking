# Method Category: Research Methods

**Thinking Type:** Inductive, Systems

**Question Answered:** "How does X work? What does Y do? What patterns exist?"

**When to Use:** Need to gather information about existing systems, technologies, or domains

---

## 🎯 What Are Research Methods?

Research methods help you **gather information, discover patterns, and build understanding** when facing unknowns. Use these when you need to:

- ✅ Understand a problem space
- ✅ Gather context before making decisions
- ✅ Discover patterns or root causes
- ✅ Learn from stakeholders or systems
- ✅ Reduce uncertainty
- ✅ Validate assumptions

---

## 🗺 When to Use Research Methods

**Pure information gathering** - distinct from problem-framing (which is convergent, narrowing to clarity).

Research methods are commonly used in these contexts:

| Context | Why Research? | What You're Researching |
|--------|---------------|------------------------|
| **[Exploring](../Contexts/Exploring.md)** | Need to understand problem space | Problem domain, constraints, stakeholders, patterns, existing solutions |
| **[Capturing](../Contexts/Capturing.md)** | Need to consolidate scattered knowledge | What happened, what was learned, what decisions were made |

Also used in:
- **Designing** - Research how similar projects were structured
- **Building** - Research implementation approaches mid-execution

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on inductive and systems thinking.**

---

## 🛠 The Research Methods

### 1. Exploratory Research (Breadth-First)

**What it is:** Cast a wide net to discover what you don't know you don't know.

**When to use:**
- Early stages of problem exploration
- Unfamiliar domain or technology
- Looking for patterns across many sources
- "I don't even know what questions to ask"

**How it works:**
1. Scan broadly (literature, docs, codebases, stakeholders)
2. Note recurring themes and patterns
3. Identify promising areas for deep dives
4. Switch to focused research on those areas

**Outputs:**
- List of themes/patterns
- Key questions to investigate further
- Map of the problem space

**Related frameworks:**
- Breadth-First Search (survey the space)
- Unknown Unknowns quadrant (Rumsfeld Matrix)
- Landscape analysis

**Template:** [04_Research_Investigation.md](../Templates/04_Research_Investigation.md)

---

### 2. Focused Investigation (Depth-First)

**What it is:** Deep dive into a specific area once you know where to look.

**When to use:**
- You have specific questions to answer
- Need detailed understanding of one component
- Evaluating a specific hypothesis
- "I know what I need to learn"

**How it works:**
1. Define specific research questions
2. Identify best sources for those questions
3. Deep dive into those sources
4. Document findings and implications

**Outputs:**
- Detailed understanding of specific area
- Answers to targeted questions
- New questions that emerged

**Related frameworks:**
- Depth-First Search (go deep)
- Known Unknowns quadrant (Rumsfeld Matrix)
- Technical spike

---

### 3. System Mapping

**What it is:** Visual representation of system components, relationships, and flows.

**When to use:**
- Understanding complex systems
- Identifying dependencies
- Finding bottlenecks or failure points
- "How does this all fit together?"

**How it works:**
1. Identify system components (services, databases, APIs, teams)
2. Map relationships (data flows, dependencies, communication)
3. Annotate with metadata (latency, throughput, ownership)
4. Identify patterns (single points of failure, bottlenecks)

**Outputs:**
- System architecture diagram
- Dependency map
- Data flow diagrams
- Component inventory

**Related frameworks:**
- C4 Model (Context, Container, Component, Code)
- Systems Thinking (feedback loops, delays, leverage points)

**Skill:** `/map-system` - Generate system architecture understanding

---

### 4. Stakeholder Interviews

**What it is:** Structured conversations with people who know the problem space.

**When to use:**
- Need domain expertise
- Understanding user needs
- Gathering requirements
- Learning organizational context
- "Who knows about this?"

**How it works:**
1. Identify relevant stakeholders
2. Prepare open-ended questions
3. Listen actively, probe deeper
4. Document insights and quotes
5. Synthesize across interviews

**Interview types:**
- **User interviews** - Understanding needs and pain points
- **Expert interviews** - Technical or domain deep dives
- **Stakeholder interviews** - Requirements, constraints, politics

**Outputs:**
- Interview notes
- Synthesized themes
- Requirements or constraints
- Stakeholder map

---

### 5. Evidence Gathering & Synthesis

**What it is:** Collecting and evaluating evidence from multiple sources.

**When to use:**
- Building a case for a decision
- Understanding "what actually happened"
- Validating claims or assumptions
- "What's the evidence?"

**How it works:**
1. Define what you need to know
2. Identify evidence sources (logs, metrics, documents, code)
3. Gather evidence systematically
4. Evaluate evidence quality (strong vs weak)
5. Synthesize into coherent picture

**Evidence hierarchy** (strongest → weakest):
1. Quantitative data (metrics, experiments)
2. Systematic observations
3. Case studies
4. Expert opinion
5. Anecdotal evidence

**Outputs:**
- Evidence inventory
- Findings with supporting data
- Confidence levels per finding

---

## 🧭 Choosing the Right Research Method

Use this decision tree:

```
START: What do you need to know?

├─ "I don't know what I don't know"
│  └─ → Exploratory Research (breadth-first)
│
├─ "I have specific questions"
│  └─ → Focused Investigation (depth-first)
│
├─ "How does this system work?"
│  └─ → System Mapping
│
├─ "Who knows about this?"
│  └─ → Stakeholder Interviews
│
└─ "What's the evidence?"
   └─ → Evidence Gathering
```

**Note:** If you're asking "Why is this happening?" (root cause), that's **problem-framing** (convergent), not research (information gathering). See [Problem-Framing Methods](Problem_Framing_Methods.md) for 5 Whys and similar methods.

**You may use multiple methods** in sequence or parallel.

---

## 🔄 Common Research Workflows

### Workflow 1: Unfamiliar Problem
```
1. Exploratory Research (breadth-first)
   └─ Identify key areas
2. Stakeholder Interviews
   └─ Gather domain knowledge
3. System Mapping
   └─ Understand structure
4. Focused Investigation
   └─ Deep dive on specific areas
```

### Workflow 2: Investigating Specific Issue
```
1. Evidence Gathering
   └─ Collect data about the problem
2. Focused Investigation
   └─ Deep dive on specific area
3. Synthesis
   └─ → Draw conclusions

Note: For root cause analysis, see [Problem-Framing Methods](Problem_Framing_Methods.md) (5 Whys)
```

### Workflow 3: Documenting Completed Work
```
1. Evidence Gathering
   └─ Review logs, commits, artifacts
2. Stakeholder Interviews (optional)
   └─ Gather perspectives from team
3. Synthesis
   └─ → Create documentation
```

---

## 🧠 Decision Lenses for Research

### 🟢 Patterns
- **Information-seeking behaviors** (scanning, diving, validating)
- **Recurring research structures** (breadth → depth → synthesis)
- **Common question types** (what, why, how, who)

### 🟡 Tensions
- **Breadth vs Depth** (explore widely or dive deep?)
- **Speed vs Thoroughness** (how much research is enough?)
- **Evidence Quality vs Availability** (perfect data vs good-enough data?)
- **Structured vs Emergent** (follow plan or follow threads?)

### 🔵 Levers
- **Research scope** (how wide, how deep)
- **Time box** (how long to research before deciding)
- **Evidence bar** (what quality evidence is required)
- **Source diversity** (one expert or many perspectives)

### 🔴 Smells
- **Analysis paralysis** (researching forever, never moving forward)
- **Confirmation bias** (only seeking evidence that supports prior belief)
- **Shallow scan** (breadth without any depth)
- **Premature convergence** (deciding before understanding)
- **Source bias** (only listening to one perspective)

### 🟣 Revisit Triggers
- **New information contradicts findings**
- **Research question evolved**
- **Discovered you were researching the wrong thing**
- **Evidence quality is lower than needed**

---

## 📚 Related Resources

### Reference Docs
- [Domain Theories and Frameworks](../_Reference/Domain Theories and Frameworks.md) - Deep theory on research frameworks
- [Problem Pattern Taxonomy](../_Reference/Problem Pattern Taxonomy.md) - When research is needed
- [Starting Workflow - Problem to Execution](../_Reference/Starting Workflow - Problem to Execution.md) - Research in context

### Templates
- [04_Research_Investigation.md](../Templates/04_Research_Investigation.md) - Exploratory research
- [06_5_Whys_Root_Cause.md](../Templates/06_5_Whys_Root_Cause.md) - Root cause analysis
- [01_Hypothesis_Driven_Debugging.md](../Templates/01_Hypothesis_Driven_Debugging.md) - Investigation with hypotheses

### Skills
- `/map-system` - Understand system architecture
- `/consolidate-work` - Synthesize research findings

### Contexts That Use Research
- [Exploring](../Contexts/Exploring.md) - Research to understand problem
- [Capturing](../Contexts/Capturing.md) - Research to consolidate work

### Related Method Categories
- [Problem-Framing Methods](Problem_Framing_Methods.md) - If you need root cause analysis (5 Whys), it's there
- [Problem-Solving Methods](Problem_Solving_Methods.md) - Apply patterns once you have information
- [Thinking Modes](../_Reference/Thinking_Modes.md) - Understand inductive and systems thinking

---

## 💡 Tips for Effective Research

**Starting research:**
1. **Write down your research questions** - Be explicit about what you need to know
2. **Time box exploration** - Set a limit (30 min, 2 hours, 1 day)
3. **Start broad, then narrow** - Breadth-first, then depth-first
4. **Document as you go** - Don't rely on memory

**During research:**
- **Follow interesting threads** - But come back to main questions
- **Note what you don't know** - Track new unknowns you discover
- **Capture sources** - Link to where you found information
- **Look for patterns** - Recurring themes across sources

**Ending research:**
- **Synthesize findings** - What did you learn?
- **Identify confidence levels** - What's certain vs uncertain?
- **Note open questions** - What's still unknown?
- **Decide next steps** - Ready to move forward or need more research?

**When stuck:**
- Change research method (breadth → depth or vice versa)
- Talk to a human (or AI) about what you've learned
- Take a break and let your brain synthesize
- Ask "What would I need to know to move forward?"

---

**Next:** After research, typically move to [Structuring Methods](Structuring_Methods.md) to organize what you learned, or [Decision Methods](Decision_Methods.md) if research revealed options to choose between.
