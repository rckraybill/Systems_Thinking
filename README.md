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
1. Identify your **Domain** (which phase are you in?)
2. Pick a **Method Category** (what do you need to do?)
3. Check **[Templates/](Templates/)** for ready-to-use formats
4. Dive into **[_Reference/](_Reference/)** for deep theory

### Want to build something?
- See **[BUILD_PLAN.md](BUILD_PLAN.md)** for the layered roadmap
- See **[REORGANIZATION_PLAN.md](REORGANIZATION_PLAN.md)** for structure details

---

## 📂 Folder Structure

```
Systems_Thinking/
├── README.md                    ← You are here
├── CLAUDE.md                    ← Core concepts and guidance
├── BUILD_PLAN.md                ← What to build when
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
├── Templates/                   ← Ready-to-use templates (10+)
│   ├── 01_Hypothesis_Driven_Debugging.md
│   ├── 02_Multi_Criteria_Decision_Analysis.md
│   └── ... (see Templates/README.md)
│
├── _Reference/                  ← Deep theory and frameworks
│   ├── Thinking_Modes.md
│   ├── Problem_Pattern_Taxonomy.md
│   ├── Domain_Theories_and_Frameworks.md
│   ├── Core_10_Frameworks.md
│   ├── Atomic_Task_Theory.md
│   └── ... (15+ reference docs)
│
├── _Work/                       ← Active project work (ephemeral)
├── _Archive/                    ← Old content (historical reference)
├── Documentation_Guidelines/    ← Execution standards for documentation
└── .claude/                     ← Skills and commands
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

Run these commands in Claude Code:

- `/start-problem` - Framework-guided problem solving
- `/consolidate-work` - Extract knowledge from scattered notes
- `/decision-matrix` - Multi-method decision analysis
- `/evaluate-planning-options` - Analyze and recommend planning formats

See `.claude/commands/` for all available skills.

---

## 📚 Further Reading

- **Core Concepts**: Read [CLAUDE.md](CLAUDE.md) for detailed guidance
- **Problem Patterns**: See [_Reference/Problem_Pattern_Taxonomy.md](_Reference/Problem Pattern Taxonomy.md)
- **Frameworks**: See [_Reference/Core_10_Frameworks.md](_Reference/Core 10 Frameworks.md)
- **Build Roadmap**: See [BUILD_PLAN.md](BUILD_PLAN.md)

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

*Start with the Domain that matches your current phase, then pick the Method Category that fits your need.*
