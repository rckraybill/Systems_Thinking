# Method Category: Execution Methods

**Thinking Type:** Deductive

**Question Answered:** "How should I execute this work? What method fits this task?"

**When to Use:** Ready to execute, need to choose approach

---

## 🎯 What Are Execution Methods?

Execution methods determine **how you do the work** — manually, AI-assisted, or fully automated.

**Deductive thinking:** Applying frameworks, plans, or methods to specific cases

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on deductive thinking.**

Use these when you need to:

- ✅ Choose how to execute tasks efficiently
- ✅ Decide on human vs AI vs hybrid approach
- ✅ Optimize for speed, quality, or learning
- ✅ Structure AI-assisted workflows
- ✅ Manage context and state during execution
- ✅ Create repeatable execution patterns

---

## 🗺 When to Use Execution Methods

Execution methods are used primarily in the **[Building](../Contexts/Building.md)** context:

| Context | Question | Method Selection |
|---------|----------|-----------------|
| **Starting work** | How should I execute these tasks? | Choose execution method |
| **Mid-execution** | Should I change approach? | Evaluate and pivot |
| **Stuck/blocked** | Why isn't this working? | Try different method |

---

## 🛠 The Execution Methods

### 1. Ralph Loop (Autonomous Agent with Fresh Context)

**What it is:** Iterative loop where AI does one task per iteration with fresh context, storing state in files.

**When to use:**
- Long-running projects (multi-hour or multi-day)
- Well-defined tasks with clear verification
- AI-executable work (code generation, document creation)
- Want to avoid context drift
- "I want autonomous execution without context bloat"

**How it works:**
```
Loop:
1. Read plan.md (task list)
2. Read context files (code, docs)
3. Do ONE atomic task
4. Verify success (pass/fail criteria)
5. Commit result (git, files)
6. Exit → restart fresh
7. Repeat until done
```

**Characteristics:**
- ✅ **Fresh context** each iteration (no drift)
- ✅ **Persistent state** in files (plan.md, git history)
- ✅ **Verifiable tasks** (pass/fail per task)
- ✅ **Fail-safe** (stops if stuck, asks human)
- ❌ **Context reload overhead** (slower per task)
- ❌ **Can lose nuance** (fresh start each time)

**Best for:**
- Code generation
- Document creation
- Multi-file refactoring
- Long-term projects

**See:** [Atomic Task Theory](../_Reference/Atomic Task Theory.md) - Ralph methodology details

---

### 2. Long Context (Single Session, Evolving Context)

**What it is:** Maintain full conversation history in one session, building on prior context.

**When to use:**
- Interactive debugging or design
- Nuanced, evolving discussions
- Learning or exploration
- "I want continuity and context awareness"

**How it works:**
```
Single conversation:
User: "Build authentication"
AI: [analyzes, plans, implements]
User: "Now add OAuth"
AI: [understands context, extends]
User: "Optimize for mobile"
AI: [refines with full history]
... (continues for hours)
```

**Characteristics:**
- ✅ **Continuity** (remembers everything)
- ✅ **Nuance preserved** (understands context)
- ✅ **Interactive** (back-and-forth flow)
- ❌ **Context drift** (quality degrades over time)
- ❌ **Token cost** (long conversations expensive)
- ❌ **Hard to resume** (all state in chat history)

**Best for:**
- Interactive debugging
- Exploratory design
- Complex reasoning
- Pair programming

**Tools:** Claude Code (you're using this now), ChatGPT, Claude Projects

---

### 3. Multi-Agent (Specialized Agents)

**What it is:** Different agents for different tasks, coordinated by orchestrator.

**When to use:**
- Complex workflows with distinct phases
- Need specialized expertise per task
- Parallel work across multiple areas
- "I want specialized agents for different roles"

**How it works:**
```
Orchestrator
├── Research Agent → Gathers information
├── Planning Agent → Creates roadmap
├── Coding Agent → Writes code
├── Review Agent → QA and feedback
└── Documentation Agent → Writes docs

Orchestrator coordinates handoffs between agents
```

**Characteristics:**
- ✅ **Specialization** (each agent optimized)
- ✅ **Parallelization** (agents work simultaneously)
- ✅ **Clear boundaries** (agent responsibilities)
- ❌ **Coordination overhead** (handoffs, context)
- ❌ **Complexity** (orchestration layer)
- ❌ **Tooling required** (framework setup)

**Best for:**
- Large projects
- Team simulation
- Parallel workstreams
- Research → Design → Build pipelines

**Tools:** CrewAI, AutoGen, LangGraph, Semantic Kernel

---

### 4. ReAct (Reasoning + Acting)

**What it is:** Interleave thinking (reasoning) with tool use (acting) in explicit loops.

**When to use:**
- Tool-heavy workflows (APIs, databases, search)
- Research or data analysis
- Multi-step investigations
- "I need to gather information and reason about it"

**How it works:**
```
Thought: "I need to find the latest pricing"
Action: search_database("pricing", date="2026-02")
Observation: [results]
Thought: "Data incomplete, check API"
Action: call_api("pricing_service")
Observation: [results]
Thought: "Now I can synthesize"
Answer: [response]
```

**Characteristics:**
- ✅ **Explicit reasoning** (thought process visible)
- ✅ **Tool integration** (calls APIs, databases)
- ✅ **Error recovery** (can try alternatives)
- ❌ **Can loop** (gets stuck repeating actions)
- ❌ **Verbose** (lots of intermediate steps)
- ❌ **Tool design matters** (bad tools → bad results)

**Best for:**
- Research tasks
- Data analysis
- Debugging with logs/metrics
- Multi-source information gathering

**Tools:** LangChain ReAct, Claude tool use, OpenAI function calling

---

### 5. Tree-of-Thought (Exploration + Backtracking)

**What it is:** Explore multiple reasoning paths, evaluate each, backtrack if needed.

**When to use:**
- Complex decisions (architecture, design)
- Optimization problems
- Creative exploration
- "I want to explore multiple approaches before committing"

**How it works:**
```
Problem: "Design database schema"
├── Path 1: Normalized (3NF)
│   ├── Pros: data integrity, flexibility
│   ├── Cons: join overhead
│   └── Score: 7/10
├── Path 2: Denormalized
│   ├── Pros: query performance
│   ├── Cons: update complexity
│   └── Score: 8/10
└── Path 3: Hybrid
    ├── Pros: balanced tradeoffs
    ├── Cons: more complex
    └── Score: 9/10 ✓ Choose this
```

**Characteristics:**
- ✅ **Explores alternatives** (not just first idea)
- ✅ **Explicit evaluation** (scores, tradeoffs)
- ✅ **Backtracking** (can change mind)
- ❌ **High token cost** (explores many paths)
- ❌ **Slower** (deliberate exploration)
- ❌ **Needs prompting** (doesn't happen automatically)

**Best for:**
- Architecture decisions
- Algorithm optimization
- Creative problem-solving
- When stakes are high

**Tools:** LangChain ToT, custom prompting, Claude with reflection

---

### 6. Manual Execution

**What it is:** Human does the work directly, no AI assistance.

**When to use:**
- Tasks require human judgment
- Too simple to automate
- Learning new skills
- "I need to do this myself"

**Characteristics:**
- ✅ **Full control** (human in the loop)
- ✅ **Nuanced judgment** (context-aware)
- ✅ **Learning** (build skills)
- ❌ **Slower** (human speed)
- ❌ **Manual effort** (cognitive load)
- ❌ **Not scalable** (can't automate)

**Best for:**
- High-stakes decisions
- Creative work
- Learning
- Tasks with human touch

**Still valuable!** Not everything should be automated.

---

### 7. Hybrid (Human + AI Collaboration)

**What it is:** Human and AI work together, each doing what they're best at.

**When to use:**
- Complex tasks with both routine and creative parts
- Want speed + quality
- Learning while producing
- "I want AI to help, but I'll guide"

**Patterns:**

#### Human leads, AI assists:
```
Human: Designs architecture
AI: Generates boilerplate code
Human: Reviews and refines
AI: Writes tests
Human: Final review and commit
```

#### AI leads, human supervises:
```
AI: Proposes solution
Human: Reviews approach
AI: Implements with feedback
Human: Validates and approves
```

**Characteristics:**
- ✅ **Best of both** (speed + judgment)
- ✅ **Learning** (human learns from AI)
- ✅ **Quality control** (human oversight)
- ❌ **Context switching** (back and forth)
- ❌ **Overhead** (coordination cost)

**Best for:** Most real-world work

---

## 🧭 Choosing the Right Execution Method

Use this decision tree:

```
What are you trying to do?

├─ Long-running, well-defined tasks?
│  └─ → Ralph Loop

├─ Interactive, nuanced work?
│  └─ → Long Context

├─ Complex workflow with distinct phases?
│  └─ → Multi-Agent

├─ Research with tool use?
│  └─ → ReAct

├─ Explore alternatives before deciding?
│  └─ → Tree-of-Thought

├─ High-stakes or creative?
│  └─ → Manual (or Hybrid)

└─ Most real-world work?
   └─ → Hybrid (Human + AI)
```

**See:** [Method Alternatives](../_Reference/Method Alternatives.md) - Comprehensive comparison

---

## 🔄 Common Execution Workflows

### Workflow 1: Code Feature Development
```
1. Long Context
   └─ Design and plan feature interactively
2. Ralph Loop
   └─ Generate implementation
3. Manual
   └─ Review and refine
4. Long Context
   └─ Write tests and docs
```

### Workflow 2: Research + Documentation
```
1. ReAct
   └─ Gather information from multiple sources
2. Long Context
   └─ Synthesize findings interactively
3. Manual
   └─ Review and structure
4. Ralph Loop (optional)
   └─ Generate formatted documentation
```

### Workflow 3: Complex System Design
```
1. Tree-of-Thought
   └─ Explore architectural alternatives
2. Long Context
   └─ Refine chosen approach
3. Multi-Agent (optional)
   └─ Implement different components in parallel
```

---

## 🧠 Decision Lenses for Execution

### 🟢 Patterns
- **Recurring execution structures** (plan → code → test → review)
- **Tool-heavy workflows** (APIs, databases, CLI)
- **Interactive vs batch** (real-time vs scheduled)

### 🟡 Tensions
- **Speed vs Quality** (fast execution vs careful review)
- **Autonomy vs Control** (let AI run vs supervise closely)
- **Fresh Context vs Continuity** (Ralph vs Long Context)
- **Simple vs Complex** (one agent vs multi-agent)

### 🔵 Levers
- **Execution method** (Ralph, Long Context, Manual, etc.)
- **Task atomicity** (how small to break tasks)
- **Verification rigor** (quick check vs comprehensive test)
- **Human involvement** (autonomous, hybrid, manual)

### 🔴 Smells
- **Wrong method for context** (using Ralph for interactive debugging)
- **Context drift** (long conversation degrading)
- **Autonomy without verification** (AI running unchecked)
- **Over-automation** (automating what should be manual)
- **Under-automation** (manual work that could be automated)

### 🟣 Revisit Triggers
- **Method isn't working** (stuck, low quality)
- **Task characteristics changed** (became more/less complex)
- **New tools available** (better execution option)
- **Learning goal shifted** (want to learn vs ship fast)

---

## 📚 Related Resources

### Reference Docs
- **[Method Alternatives](../_Reference/Method Alternatives.md)** - Comprehensive execution method comparison ⭐
- **[Atomic Task Theory](../_Reference/Atomic Task Theory.md)** - Ralph Loop methodology and task decomposition ⭐
- [Domain Theories and Frameworks](../_Reference/Domain Theories and Frameworks.md) - Execution theory

### Templates
Execution methods apply to all templates:
- [01_Hypothesis_Driven_Debugging.md](../Templates/01_Hypothesis_Driven_Debugging.md) - ReAct or Long Context
- [07_Code_Review_Layered.md](../Templates/07_Code_Review_Layered.md) - Manual or Hybrid
- [09_Exploratory_Data_Analysis.md](../Templates/09_Exploratory_Data_Analysis.md) - ReAct or Long Context

### Domains That Use Execution
- **[Work](../Domains/03_Work.md)** - Primary domain for execution methods

---

## 💡 Tips for Effective Execution

**Choosing execution method:**
1. **Match to task type** - Exploratory? Defined? Interactive?
2. **Consider stakes** - High risk → manual oversight
3. **Evaluate reversibility** - Easy to undo → try AI autonomy
4. **Check task atomicity** - Well-defined → Ralph Loop works
5. **Be pragmatic** - Most work is hybrid

**During execution:**
- **Verify frequently** - Don't wait until the end
- **Switch methods if stuck** - Not working? Try different approach
- **Log learnings** - What worked? What didn't?
- **Commit often** - Small, safe checkpoints

**Optimizing execution:**
- **Batch similar tasks** - Reduces context switching
- **Tight feedback loops** - Verify quickly, iterate quickly
- **Clear success criteria** - Know when you're done
- **Automate the boring** - Save manual for creative

**When to switch methods:**
- Ralph Loop → Long Context (need interactivity)
- Long Context → Ralph Loop (conversation too long)
- AI → Manual (need human judgment)
- Manual → AI (repetitive, well-defined)

---

## 🎯 Execution Method Selection Matrix

| Method | Task Type | Human Involvement | Context Management | Speed | Quality |
|--------|-----------|-------------------|-------------------|-------|---------|
| **Ralph Loop** | Well-defined | Low (supervised) | Fresh per task | Medium | High (w/ verification) |
| **Long Context** | Interactive | High (collaborative) | Continuous | Fast | High (w/ oversight) |
| **Multi-Agent** | Complex workflow | Medium (orchestration) | Distributed | Fast (parallel) | Variable |
| **ReAct** | Tool-heavy research | Medium (approval) | Iterative | Medium | High (w/ tools) |
| **Tree-of-Thought** | Exploration | Medium (evaluation) | Branching | Slow | Very High |
| **Manual** | Creative/high-stakes | Full | Human memory | Slow | Depends on human |
| **Hybrid** | Most real work | Collaborative | Shared | Balanced | High |

---

## 🔄 When to Use Each Method

### Ralph Loop
- ✅ Multi-hour projects
- ✅ Well-defined tasks
- ✅ Code generation
- ❌ Interactive debugging
- ❌ Highly exploratory work

### Long Context
- ✅ Interactive design
- ✅ Debugging sessions
- ✅ Exploratory work
- ❌ Very long projects (context degrades)
- ❌ Task list execution

### Multi-Agent
- ✅ Distinct phases (research → build → test)
- ✅ Specialized domains
- ✅ Parallel work
- ❌ Simple linear work
- ❌ When overhead > value

### ReAct
- ✅ Tool-heavy workflows
- ✅ Research & analysis
- ✅ Data investigation
- ❌ Pure generation tasks
- ❌ Simple executions

### Tree-of-Thought
- ✅ High-stakes decisions
- ✅ Optimization problems
- ✅ Architecture design
- ❌ Routine work
- ❌ Time-sensitive tasks

### Manual
- ✅ Creative work
- ✅ Learning goals
- ✅ High judgment required
- ❌ Repetitive tasks
- ❌ Large-scale work

### Hybrid
- ✅ Most real-world work
- ✅ Quality + speed
- ✅ Learning while producing
- ❌ Fully routine (just automate)
- ❌ Fully creative (just manual)

---

**Next:** After execution, move to [Documentation](../Domains/04_Documentation.md) to capture results, or loop back to [Planning](../Domains/02_Planning.md) if you need to adjust approach.
