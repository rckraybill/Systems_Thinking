---
type: Meta-Framework
tags: #alternatives #methodologies #decision-space
links: [[_Meta-Framework for Cognitive Offloading]], [[Atomic Task Theory]], [[Problem Pattern Taxonomy]]
---

# Method Alternatives

*Different approaches to solve similar problems - expanding the method space*

---

## 🎯 Philosophy

Your meta-framework has **choice points**:
1. **Task Decomposition**: How to break down work?
2. **Execution Mode**: How to run the work (human, AI, hybrid)?
3. **State Management**: Where does context/memory live?
4. **Feedback Loops**: How to verify and iterate?

Each choice point has **multiple valid approaches**. The key is knowing **when to use which**.

---

## 1️⃣ Task Decomposition Alternatives

### A. Atomic Task Decomposition (What You Have)
**Philosophy**: Single-verb, input→output, binary success
**Best for**: Well-understood problems, clear success criteria, AI-friendly work
**Trade-off**: Can be too granular for exploratory work

```
Task: "Build authentication system"
Atomic breakdown:
- Define user schema
- Design token structure
- Implement password hashing
- Create login endpoint
- Write tests for login
```

---

### B. Hierarchical Work Breakdown (WBS Style)
**Philosophy**: Top-down decomposition into nested subtasks
**Best for**: Large projects, portfolio management, budget allocation
**Trade-off**: Can lose sight of dependencies, less execution-focused

```
Project: Authentication System
├── 1. Requirements
│   ├── 1.1 User flows
│   ├── 1.2 Security requirements
│   └── 1.3 Performance targets
├── 2. Design
│   ├── 2.1 Architecture
│   └── 2.2 Data model
└── 3. Implementation
    ├── 3.1 Backend
    └── 3.2 Frontend
```

**When to use**: Project planning, resource allocation, Gantt charts

---

### C. Domain-Driven Decomposition
**Philosophy**: Break by **bounded contexts** and **domain boundaries**
**Best for**: Complex systems with multiple domains, microservices
**Trade-off**: Requires deep domain understanding upfront

```
System: E-commerce Platform
Bounded Contexts:
- Product Catalog (entities: Product, Category, Inventory)
- Order Management (entities: Order, Payment, Fulfillment)
- Customer Identity (entities: User, Auth, Profile)
- Recommendations (entities: Preference, Algorithm)
```

**When to use**: System architecture, team organization, API design

---

### D. User Story Mapping (Agile)
**Philosophy**: Organize by **user journey** and **value delivered**
**Best for**: Product development, UX-focused work
**Trade-off**: Less technical granularity

```
User Journey: Online Shopping
┌────────────────────────────────────────┐
│ Browse → Search → View → Add → Checkout│ (backbone)
└────────────────────────────────────────┘
  ↓        ↓        ↓      ↓       ↓
[Stories by priority under each step]
```

**When to use**: Sprint planning, prioritization, stakeholder communication

---

### E. Event Storming
**Philosophy**: Decompose by **domain events** (things that happen)
**Best for**: Event-driven systems, understanding complex workflows
**Trade-off**: Can be overwhelming, requires facilitation

```
Timeline of Events:
OrderPlaced → PaymentProcessed → InventoryReserved → OrderShipped → CustomerNotified
     ↓             ↓                  ↓                   ↓              ↓
  [Commands]   [Commands]        [Commands]          [Commands]    [Commands]
```

**When to use**: Event-sourcing, CQRS, distributed systems

---

### F. Constraint-Based Decomposition (Theory of Constraints)
**Philosophy**: Identify **bottlenecks first**, then work backward
**Best for**: Performance optimization, process improvement
**Trade-off**: Requires measurement, iterative

```
System: Data Pipeline
1. Find bottleneck (profiling shows: database queries = 80% of time)
2. Focus work on constraint (optimize queries)
3. Re-measure
4. Find next bottleneck
```

**When to use**: Performance work, scaling, cost optimization

---

### G. Risk-Driven Decomposition
**Philosophy**: Tackle **highest risk/uncertainty** first
**Best for**: Research, prototyping, reducing unknowns
**Trade-off**: May not deliver user value early

```
Project: ML-powered recommendation engine
Risk prioritization:
1. HIGH RISK: Can we get model accuracy above 80%? → Prototype model first
2. MEDIUM RISK: Will inference latency be acceptable? → Build perf test
3. LOW RISK: Can we deploy to production? → Standard deployment (do last)
```

**When to use**: Spike work, proof-of-concepts, de-risking

---

### H. Time-Boxed Iterations (Scrum/Kanban)
**Philosophy**: Fixed time, variable scope
**Best for**: Continuous delivery, adaptability
**Trade-off**: Harder to estimate completion

```
Sprint 1 (2 weeks): Build login + basic profile
Sprint 2 (2 weeks): Add OAuth + password reset
Sprint 3 (2 weeks): Security hardening + audit
```

**When to use**: Agile teams, uncertain requirements, fast feedback

---

### I. Jobs-to-be-Done (JTBD) Decomposition
**Philosophy**: Break down by **user intent**, not features
**Best for**: Product strategy, prioritization
**Trade-off**: Less technical, more product-focused

```
Job: "Help me stay healthy"
Sub-jobs:
- Track my nutrition
- Understand my progress
- Get motivated to exercise
- Find healthy recipes
```

**When to use**: Product roadmaps, feature prioritization, user research

---

### J. Dependency-First Decomposition
**Philosophy**: Map dependencies, then **parallelize what can be parallelized**
**Best for**: Critical path optimization, team coordination
**Trade-off**: Requires dependency analysis upfront

```
Tasks with dependencies:
A → B → E
A → C → E
D → E

Parallel work: (A), then (B+C+D in parallel), then (E)
```

**When to use**: Project scheduling, resource allocation, blocker identification

---

## 📊 Decomposition Decision Matrix

| Method | Best For | Complexity | AI-Friendly | Output |
|--------|----------|------------|-------------|--------|
| **Atomic Tasks** | Execution clarity | Low | ⭐⭐⭐ | Task list |
| **WBS** | Project planning | Medium | ⭐⭐ | Hierarchy |
| **Domain-Driven** | System architecture | High | ⭐⭐ | Bounded contexts |
| **User Stories** | Product dev | Low | ⭐⭐⭐ | Story map |
| **Event Storming** | Event systems | High | ⭐⭐ | Event timeline |
| **Constraint-Based** | Optimization | Medium | ⭐ | Bottleneck analysis |
| **Risk-Driven** | Prototyping | Medium | ⭐⭐ | Spike plan |
| **Time-Boxed** | Agile delivery | Low | ⭐⭐⭐ | Sprint backlog |
| **JTBD** | Product strategy | Low | ⭐⭐ | Job map |
| **Dependency-First** | Scheduling | Medium | ⭐⭐ | Dependency graph |

---

## 2️⃣ Autonomous Agent Execution Alternatives

### A. Ralph Wiggum Loop (What You Have)
**Philosophy**: Fresh context each iteration, one task, persistent artifacts
**Best for**: Code generation, long-running projects, stateless execution
**Trade-offs**: Overhead of reloading context, can lose nuance

```
Loop:
1. Load plan.md
2. Do ONE task
3. Verify
4. Commit
5. Exit → restart fresh
```

---

### B. Long-Context Agentic Workflow
**Philosophy**: Maintain full conversation history, evolving context
**Best for**: Complex reasoning, nuanced decisions, continuity
**Trade-offs**: Context drift, quality degradation over time, token cost

```
Single conversation:
User: "Build authentication"
AI: [thinks through full problem]
AI: [writes code]
User: "Now add OAuth"
AI: [understands context, extends]
... (continues for hours)
```

**When to use**: Interactive debugging, iterative design, exploratory work

**Tools**: Claude Projects, ChatGPT conversations, long-context models (Claude 3.5 Sonnet)

---

### C. Multi-Agent Systems (Specialized Agents)
**Philosophy**: Different agents for different tasks, coordinate via orchestrator
**Best for**: Complex workflows, specialized expertise, parallel work
**Trade-offs**: Coordination overhead, handoff friction

```
Orchestrator
├── Research Agent (gathers info)
├── Planning Agent (creates roadmap)
├── Coding Agent (writes code)
├── Review Agent (QA)
└── Documentation Agent (writes docs)
```

**When to use**: Large projects, specialized domains, team simulation

**Tools**: CrewAI, AutoGen, LangGraph, Semantic Kernel

---

### D. Tree-of-Thought (ToT) / Graph-of-Thought
**Philosophy**: Explore multiple reasoning paths, backtrack if needed
**Best for**: Complex reasoning, optimization problems, exploration
**Trade-offs**: High token cost, slower, needs careful prompt design

```
Problem: "Design database schema"
├── Path 1: Normalized (3NF)
│   ├── Evaluate pros/cons
│   └── Score: 7/10
├── Path 2: Denormalized (for performance)
│   ├── Evaluate pros/cons
│   └── Score: 8/10
└── Path 3: Hybrid approach
    ├── Evaluate pros/cons
    └── Score: 9/10 ✓ (choose this)
```

**When to use**: Architecture decisions, optimization, creative work

**Tools**: LangChain ToT, custom prompting, Claude with reflection

---

### E. ReAct (Reasoning + Acting)
**Philosophy**: Interleave **thinking** (reasoning) with **doing** (tool use)
**Best for**: Tool-heavy workflows, research, data analysis
**Trade-offs**: Can get stuck in loops, needs good tool design

```
Thought: "I need to find the latest pricing data"
Action: search_database("pricing", date="2026-02")
Observation: [results]
Thought: "The data seems incomplete, let me check the API"
Action: call_api("pricing_service")
Observation: [results]
Thought: "Now I can answer the question"
Answer: [synthesized response]
```

**When to use**: Research, data analysis, multi-step investigations

**Tools**: LangChain ReAct, Anthropic tool use, OpenAI function calling

---

### F. AutoGPT-Style Autonomous Loop
**Philosophy**: Self-directed goal pursuit, memory management, long-term execution
**Best for**: Open-ended goals, research, continuous operation
**Trade-offs**: Can derail, expensive, needs guardrails

```
Goal: "Research competitors and create report"
Loop:
1. Break goal into sub-goals
2. Execute sub-goal
3. Evaluate progress
4. Adjust plan
5. Repeat until goal met
```

**When to use**: Long-term research, autonomous agents, exploration

**Tools**: AutoGPT, BabyAGI, AgentGPT

---

### G. BabyAGI (Task Management Agent)
**Philosophy**: Dynamic task generation, prioritization, execution
**Best for**: Complex projects with evolving requirements
**Trade-offs**: Can generate too many tasks, needs pruning

```
Initialize: [objective]
Loop:
1. Pull highest priority task from queue
2. Execute task (via agent)
3. Generate new tasks based on result
4. Reprioritize queue
5. Repeat
```

**When to use**: Research projects, open-ended exploration, adaptive planning

**Tools**: BabyAGI, custom task managers

---

### H. LangGraph State Machines
**Philosophy**: Explicit state transitions, graph-based workflow
**Best for**: Complex workflows, branching logic, observability
**Trade-offs**: Upfront design effort, less adaptive

```
StateGraph:
START → [Plan] → [Code] → [Test] → [Review] → END
                    ↑        ↓
                    └─[Fix]──┘
```

**When to use**: Production systems, predictable workflows, error handling

**Tools**: LangGraph, LangChain LCEL, custom state machines

---

### I. Human-in-the-Loop (HITL) Hybrid
**Philosophy**: AI proposes, human approves, AI executes
**Best for**: High-stakes decisions, quality control, learning mode
**Trade-offs**: Slower, requires human availability

```
AI: "I'll create the API endpoint for /login"
Human: "Approved"
AI: [writes code]
AI: "I'll deploy to production"
Human: "Wait, let me review first"
AI: [pauses]
Human: "Looks good, proceed"
AI: [deploys]
```

**When to use**: Critical systems, learning new domains, compliance requirements

**Tools**: Claude Code (with permissions), custom approval workflows

---

### J. Swarm Intelligence (Collective Behavior)
**Philosophy**: Many simple agents, emergent behavior
**Best for**: Optimization, exploration, parallelizable work
**Trade-offs**: Harder to predict, needs aggregation

```
Problem: "Find optimal database query"
Swarm: 100 agents each try different query variations
Aggregation: Select best performing query
Iterate: Variations around best query
Converge: Optimal solution
```

**When to use**: Parameter tuning, A/B testing, genetic algorithms

**Tools**: Custom implementations, evolutionary algorithms

---

### K. Batch Processing (Non-Interactive)
**Philosophy**: Collect context, run once, deliver results
**Best for**: Scheduled work, reports, batch transformations
**Trade-offs**: No feedback during execution

```
Cron job:
1. Gather data from last 24h
2. Run analysis
3. Generate report
4. Email stakeholders
```

**When to use**: ETL, reporting, scheduled maintenance

**Tools**: Cron, Airflow, dbt, GitHub Actions

---

## 📊 Agent Execution Decision Matrix

| Method | Context Mgmt | Speed | Token Cost | Autonomy | Best For |
|--------|--------------|-------|------------|----------|----------|
| **Ralph Loop** | Artifacts | Medium | Medium | High | Code gen |
| **Long Context** | In-memory | Fast | High | Medium | Interactive |
| **Multi-Agent** | Distributed | Medium | High | High | Complex projects |
| **Tree-of-Thought** | Branching | Slow | Very High | Medium | Reasoning |
| **ReAct** | Sequential | Medium | Medium | Medium | Tool use |
| **AutoGPT** | Memory DB | Slow | Very High | Very High | Open-ended |
| **BabyAGI** | Task queue | Medium | High | High | Adaptive |
| **LangGraph** | State machine | Fast | Low | Low | Production |
| **HITL** | Hybrid | Slow | Low | Low | High-stakes |
| **Swarm** | Parallel | Fast | Very High | Very High | Optimization |
| **Batch** | None | Fast | Low | Very High | Scheduled |

---

## 3️⃣ Hybrid Approaches (Mix and Match)

### Pattern: Decomposition Method × Execution Method

```
┌──────────────────────┬────────────────────────────────────┐
│ Decomposition        │ Execution                          │
├──────────────────────┼────────────────────────────────────┤
│ Atomic Tasks         │ Ralph Loop (your current setup)    │
│ Risk-Driven          │ Long Context (explore unknowns)    │
│ Domain-Driven        │ Multi-Agent (one per domain)       │
│ Constraint-Based     │ ReAct (measure, act, measure)      │
│ User Stories         │ HITL (validate with user feedback) │
│ Time-Boxed           │ Batch (run sprint tasks nightly)   │
└──────────────────────┴────────────────────────────────────┘
```

### Example Combinations:

**1. Research Project**
- Decomposition: Risk-Driven (tackle unknowns first)
- Execution: Long Context (maintain research thread)

**2. System Architecture**
- Decomposition: Domain-Driven (bounded contexts)
- Execution: Multi-Agent (one architect per domain)

**3. Performance Optimization**
- Decomposition: Constraint-Based (find bottleneck)
- Execution: ReAct (measure → optimize → measure)

**4. Product Feature**
- Decomposition: User Story Mapping
- Execution: HITL (validate UX at each step)

**5. ETL Pipeline**
- Decomposition: Dependency-First (data flow)
- Execution: Batch (scheduled runs)

---

## 4️⃣ Decision Framework: Which Method When?

### Questions to Ask:

**About the problem:**
- Is it well-understood or exploratory?
- Is it critical or experimental?
- Is it one-time or recurring?
- Is success criteria clear or evolving?

**About resources:**
- How much time do you have?
- What's the token budget?
- Is human oversight available?
- Can work be parallelized?

**About output:**
- Code, docs, decisions, analysis?
- Final or iterative?
- High-stakes or experimental?

### Decision Tree:

```
Is success criteria clear?
├─ YES: Atomic Tasks + Ralph Loop
└─ NO: Risk-Driven + Long Context

Is it high-stakes?
├─ YES: HITL (any decomposition)
└─ NO: Autonomous (Ralph or AutoGPT)

Is it exploratory?
├─ YES: Long Context or ReAct
└─ NO: Ralph Loop or Batch

Is it parallelizable?
├─ YES: Multi-Agent or Swarm
└─ NO: Single-agent (Ralph or Long Context)

Is domain complex?
├─ YES: Domain-Driven + Multi-Agent
└─ NO: Atomic Tasks + Ralph

Is it recurring?
├─ YES: Batch processing
└─ NO: Interactive agent
```

---

## 5️⃣ Evolution Strategy

### How to Expand Your Method Portfolio:

1. **Start with what you have**: Atomic + Ralph works well
2. **Identify friction**: When does it feel wrong?
3. **Experiment with alternative**: Try one from this doc
4. **Measure**: Did it improve time/quality/ease?
5. **Document**: Add to Problem Pattern Taxonomy
6. **Refine**: Create boilerplate prompt for new method

### Suggested Expansion Order:

**Phase 1: Solidify current (0-3 months)**
- Master Atomic + Ralph for well-scoped work
- Document patterns, smells, success cases

**Phase 2: Add exploration mode (3-6 months)**
- Add Long Context for research/exploration
- Combine with Risk-Driven decomposition
- Use for unknowns, prototypes, investigations

**Phase 3: Add specialized agents (6-9 months)**
- Experiment with Multi-Agent for complex projects
- Try ReAct for tool-heavy workflows
- Use HITL for high-stakes decisions

**Phase 4: Add optimization (9-12 months)**
- Add Constraint-Based for performance work
- Try Tree-of-Thought for complex reasoning
- Use Batch for recurring workflows

---

## 6️⃣ Meta-Prompt: Method Selection

**Boilerplate for choosing the right approach:**

```
I need to [OBJECTIVE].

Problem characteristics:
- Clarity: [well-defined / exploratory / unknown]
- Stakes: [experimental / normal / critical]
- Complexity: [simple / medium / complex]
- Timeframe: [one-time / recurring]
- Parallelizable: [yes / no]

Recommended decomposition: [method from section 1]
Recommended execution: [method from section 2]

Rationale: [why this combination]

Alternative considered: [other option]
Why not chosen: [trade-off]
```

---

## 🎯 Key Insight

**Your meta-framework isn't rigid** - it's a **decision space**:

```
Problem
  ↓
Pattern Recognition → [Problem Pattern Taxonomy]
  ↓
Method Selection → [This Document: Decomposition × Execution]
  ↓
Prompt Generation → [Boilerplate Prompt]
  ↓
Execution → [AI + Human]
  ↓
Knowledge Capture → [IM + RAG]
```

The **method layer** gives you flexibility while maintaining structure.

You're not locked into one way of working - you're building a **toolkit** where each tool has clear use cases.

---

*Next: Pick one alternative to experiment with. Suggest starting with **Long-Context for exploration** as a complement to **Ralph Loop for execution**.*
