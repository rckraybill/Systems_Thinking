# Systems Thinking - Navigation Guide

**A cognitive operating system for problem-solving and knowledge management**

---

## 🎯 What Is This?

This repository provides a **reusable framework** for:
- Systematic problem-solving across domains
- Architectural decision-making
- Knowledge capture and retrieval (RAG-ready)
- Choosing the right method for the job

Think of it as a **meta-framework** — not prescribing one way to work, but helping you choose the right approach for your current phase and problem type.

---

## 🗺 How to Navigate

**This is not a sequential process.** Think of it as contexts you might be in and tools you can use.

### Contexts (Where You Are)

You can start anywhere based on your situation:

| Context | When You're Here | Common Entry |
|---------|------------------|--------------|
| **[Exploring](Contexts/Exploring.md)** | Problem unclear, need to understand | Fuzzy problem |
| **[Designing](Contexts/Designing.md)** | Solution unclear, need to structure | Have problem, need plan |
| **[Building](Contexts/Building.md)** | Executing, doing the work | Have plan or just starting |
| **[Capturing](Contexts/Capturing.md)** | Extracting and sharing knowledge | Work done |

**"Tools for thinking, not 'here's how to think'"**

### Tools (What You Need)

Pick tools based on what you need right now, regardless of context:

**Thinking Modes:**
- [Problem-Framing Methods](Method_Categories/Problem_Framing_Methods.md) - Convergent (narrow to clarity)
- [Ideation Methods](Method_Categories/Ideation_Methods.md) - Divergent (expand possibilities)

**Information & Solutions:**
- [Research Methods](Method_Categories/Research_Methods.md) - Gather information, discover patterns
- [Problem-Solving Methods](Method_Categories/Problem_Solving_Methods.md) - Apply patterns (12 fundamental)

**Organization & Choice:**
- [Structuring Methods](Method_Categories/Structuring_Methods.md) - Organize info (break down/build up)
- [Decision Methods](Method_Categories/Decision_Methods.md) - Choose between options

**Execution:**
- [Format Methods](Method_Categories/Format_Methods.md) - Templates for plans/docs
- [Execution Methods](Method_Categories/Execution_Methods.md) - How to do work

---

## 🚀 Quick Start

### New to Systems Thinking?
1. Read **[CLAUDE.md](CLAUDE.md)** for core concepts (IMs, Decision Lenses, CCCs)
2. Check **[Contexts](Contexts/)** to see where you are
3. Browse **[Method Categories](Method_Categories/)** to find tools

### Have a specific problem?
1. Identify your **Context** (which phase are you in?)
2. Pick a **Method Category** (what do you need to do?)
3. Check **[Templates/](Templates/)** for ready-to-use formats
4. Dive into **[_Theory/](_Theory/)** for fundamental knowledge

### Want to understand the system?
- Browse **[_Theory/](_Theory/)** for fundamental knowledge
- Check **[Templates/](Templates/)** to see all available frameworks
- Read **[CLAUDE.md](CLAUDE.md)** for AI usage guidance

---

## 📂 Folder Structure

```
Systems_Thinking/
├── README.md                    ← You are here
├── CLAUDE.md                    ← AI instructions and core concepts
│
├── _Theory/                     ← 🆕 Fundamental knowledge (9 files)
│   ├── Core_10_Frameworks.md
│   ├── Domain_Theories_and_Frameworks.md
│   ├── Problem_Pattern_Taxonomy.md
│   ├── Decision_Lenses.md
│   ├── Cross_Cutting_Considerations.md
│   ├── Atomic_Task_Theory.md
│   ├── Thinking_Modes.md
│   ├── Lexicon.md
│   └── Starting_Workflow.md
│
├── Templates/                   ← Ready-to-use templates (17 total)
│   ├── 00_Standard_Prompt_Format.md
│   ├── 01_Hypothesis_Driven_Debugging.md
│   ├── 02_Multi_Criteria_Decision_Analysis.md
│   ├── 12_Atomic_Task_Decomposition.md
│   ├── 13_MECE_Analysis.md
│   ├── 14_Jobs_to_Be_Done.md
│   ├── 15_First_Principles_Thinking.md
│   ├── 16_Reversibility_Assessment.md
│   └── ... (see Templates/README.md)
│
├── Contexts/                    ← Where you are (4 docs, non-sequential)
│   ├── Exploring.md
│   ├── Designing.md
│   ├── Building.md
│   └── Capturing.md
│
├── Method_Categories/           ← Tools you need (8 docs)
│   ├── Problem_Framing_Methods.md
│   ├── Ideation_Methods.md
│   ├── Research_Methods.md
│   ├── Problem_Solving_Methods.md
│   ├── Structuring_Methods.md
│   ├── Decision_Methods.md
│   ├── Format_Methods.md
│   └── Execution_Methods.md
│
├── _Reference/                  ← Supporting reference material (8 files)
│   ├── Documentation_Frameworks.md
│   ├── Empirical_vs_Heuristic.md
│   ├── Method_Alternatives.md
│   └── ... (alternatives and cheat sheets)
│
├── _Work/                       ← Active work, ephemeral notes
│   └── prompts/                 ← 🆕 Generated prompts (reusable)
│
├── Documentation_Guidelines/    ← Documentation standards
└── .claude/commands/            ← Skills (start-problem, etc.)
```

---

## 🧠 Core Concepts (Quick Reference)

### Decision Lenses (Pattern Recognition)
- 🟢 **Patterns**: Recurring shapes, flows, behaviors
- 🟡 **Tensions**: Tradeoffs, competing priorities
- 🔵 **Levers**: Variables you can adjust
- 🔴 **Smells**: Early warnings, anti-patterns
- 🟣 **Revisit Triggers**: Conditions for re-evaluation

### Cross-Cutting Considerations (CCCs)
High-level factors: Reliability, Security, Observability, Cost, Maintainability, Alignment

### Intermediate Packets (IMs)
Atomic, reusable units of knowledge with YAML frontmatter, optimized for RAG retrieval

---

## 🎯 Design Philosophy

**Core Principle:** Clarity first, then decide on structure.

**Key Principles:**
1. **Link Over Duplicate**: Reference theory, don't copy it - single source of truth
2. **RAG-First**: Structured for semantic retrieval (headers, bullets, metadata)
3. **Progressive Disclosure**: Start simple, go deep when needed
4. **Method Agnostic**: Choose the right tool for the job - no one-size-fits-all
5. **Vendor Neutral**: Generic capability layers, not vendor services
6. **Spaces Between Code**: Capture decisions, tradeoffs, context

**For AI Instances:** See [CLAUDE.md](CLAUDE.md) for detailed principles and problem-solving protocol.

**For Documentation Standards:** See [Documentation_Guidelines/](Documentation_Guidelines/) for execution details (section lengths, format selection, clarity-first approach).

---

## 🔧 Available Skills

### Interview-to-Prompt System 🆕

**`/start-problem`** - Guided problem scoping with AI
- Interviews you about your problem
- Routes to appropriate framework automatically
- Reads existing documentation and synthesizes context
- Generates complete, reusable prompt
- Saves to `_Work/prompts/` for iteration/delegation
- Optionally executes the framework for you

**How it works:**
1. You describe what you're working on
2. AI routes to correct template (MCDA, Atomic Tasks, etc.)
3. AI interviews you with template-specific questions
4. AI reads and synthesizes existing documentation
5. Complete prompt saved to `_Work/prompts/YYYY-MM-DD_framework_topic.md`
6. You choose: Execute now, review first, or save for later

**Benefits:**
- ✅ Guided scoping (don't manually fill templates)
- ✅ Complete prompts (all context for autonomous execution)
- ✅ Reusable (save, iterate, run multiple times)
- ✅ Delegatable (copy to any AI or team member)

### Other Skills

- `/consolidate-work` - Extract knowledge from scattered notes
- `/decision-matrix` - Multi-method decision analysis
- `/evaluate-planning-options` - Analyze planning formats
- `/map-system` - Understand system architecture
- `/review-unfamiliar-pr` - Review unfamiliar pull requests
- `/build-skill` - Create new skills
- `/validate-skill` - Quality assurance for skills

See `.claude/commands/` for all local skills.

---

## 📚 Further Reading

- **Core Concepts**: Read [CLAUDE.md](CLAUDE.md) for detailed guidance
- **Problem Patterns**: See [_Theory/Problem_Pattern_Taxonomy.md](_Theory/Problem_Pattern_Taxonomy.md)
- **Frameworks**: See [_Theory/Core_10_Frameworks.md](_Theory/Core_10_Frameworks.md)
- **All Theory**: Browse [_Theory/](_Theory/) for fundamental knowledge

---

## 💡 When to Use What

**Fuzzy problem, need to explore?**
→ [Exploring](Contexts/Exploring.md) → [Research Methods](Method_Categories/Research_Methods.md) or [Problem-Framing](Method_Categories/Problem_Framing_Methods.md)

**Know what to do, need a plan?**
→ [Designing](Contexts/Designing.md) → [Format Methods](Method_Categories/Format_Methods.md)

**Ready to execute?**
→ [Building](Contexts/Building.md) → [Execution Methods](Method_Categories/Execution_Methods.md)

**Stuck making a decision?**
→ [Decision Methods](Method_Categories/Decision_Methods.md) → `/decision-matrix`

**Need to organize information?**
→ [Structuring Methods](Method_Categories/Structuring_Methods.md) → [Atomic Task Theory](_Reference/Atomic Task Theory.md)

---

*Start with the Context that matches your current phase, then pick the Method Category that fits your need.*
