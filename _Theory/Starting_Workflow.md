---
type: Workflow Guide
tags: #startup #decision-automation #workflow
links: [[_Meta-Framework for Cognitive Offloading]], [[Problem Pattern Taxonomy]], [[Method Alternatives]], [[Core 10 Frameworks]], [[Lexicon]]
created: 2026-02-27
---

# Starting Workflow: Problem to Execution

*What to do when you sit down with a problem*

---

## 📚 Before You Start

**New to the framework?**
1. Read [[Lexicon - Terminology Guide]] first (5 min) - get clear on terms
2. Skim [[Core 10 Frameworks]] (10 min) - understand the essential toolkit
3. Come back here and follow this workflow

**Quick Links:**
- [[Core 10 Frameworks]] - The 10 frameworks that handle 80% of problems
- [[Boilerplate Prompts - Core 10]] - Ready-to-use templates
- [[Problem Pattern Taxonomy]] - Full pattern library
- [[Domain Theories and Frameworks]] - 50+ frameworks reference
- [[Quick Reference - Pattern Matching]] - One-page cheat sheet

---

## 🎯 The Core Question

**"I have work to do. How do I start?"**

This document maps the **decision flow** from recognizing a problem to executing with the right method combination.

---

## 🚀 The Starting Prompt (Startup Checklist)

### Phase 1: Capture the Problem

```
PROBLEM INTAKE:

What am I trying to do?
[Brief description in 1-2 sentences]

What triggers this work?
[ ] Someone asked me (email, Slack, meeting)
[ ] I discovered something (bug, opportunity, research finding)
[ ] Scheduled work (sprint task, recurring job)
[ ] Proactive improvement (I want to make something better)

What's the desired outcome?
[What does "done" look like?]

What's the deadline/urgency?
[ ] Urgent (today/tomorrow)
[ ] Normal (this week)
[ ] Backlog (when I get to it)

What's at stake?
[ ] Experimental (low risk, learn mode)
[ ] Normal (standard work quality)
[ ] Critical (high visibility, can't fail)
```

---

## 🔍 Phase 2: Pattern Recognition (Decision Automation)

### The Pattern Matching Prompt

```
Based on my problem description, what pattern am I looking at?

Run through this checklist:
```

### 🎯 Fast-Track Patterns (Skip to Execution)

Some problems are **so common** you can jump directly to execution:

| If you're doing... | Pattern | Fast-track to... |
|--------------------|---------|------------------|
| **PR Review** | Code Review | `/review-pr [url]` (Claude skill) |
| **Debugging production** | Incident Response | Incident runbook + ReAct agent |
| **Writing docs from notes** | Documentation Consolidation | Diátaxis template + consolidation prompt |
| **Daily standup update** | Status Reporting | Template + batch generation |
| **Answering "how does X work?"** | Code Exploration | Long-context conversation |
| **"Can you add [feature]?"** | Code Development | Atomic tasks + Ralph loop |
| **System design discussion** | Architecture Design | 7-step canvas |

**Decision rule**: If it's one of these, **skip pattern matching** and go straight to the method.

---

### 📊 Pattern Identification (For Everything Else)

#### Decision Tree:

```
What's the primary activity?

┌─ DESIGNING something new
│  ├─ Software system? → Architecture Design (7-step canvas)
│  ├─ Process/workflow? → Process Design (event storming)
│  ├─ Product feature? → Product Design (user story mapping)
│  └─ Strategy/plan? → Strategic Planning (OGSM/OKRs)
│
┌─ INVESTIGATING something unknown
│  ├─ Research topic? → Research & Analysis (reduction of unknowns)
│  ├─ Bug/failure? → Debugging (hypothesis-driven)
│  ├─ Performance issue? → Performance Optimization (constraint-based)
│  └─ "Why did this happen?" → Incident Postmortem (5 whys)
│
┌─ DECIDING between options
│  ├─ Architecture choice? → Decision Making (multi-criteria matrix)
│  ├─ Build vs buy? → Trade-off Analysis (decision lenses)
│  └─ Prioritization? → Prioritization (RICE, value/effort)
│
┌─ CREATING content
│  ├─ Documentation? → Documentation (Diátaxis framework)
│  ├─ Communication? → Writing (pyramid principle)
│  ├─ Presentation? → Communication (storytelling)
│  └─ Code? → Development (atomic tasks + Ralph)
│
┌─ IMPROVING something existing
│  ├─ Code quality? → Code Review (layered review)
│  ├─ Process efficiency? → Process Optimization (ToC + smells)
│  ├─ Performance? → Performance Optimization (constraint-based)
│  └─ Team collaboration? → Process Improvement (retrospective)
│
┌─ COORDINATING with others
│  ├─ Running meeting? → Meeting Facilitation (agenda architecture)
│  ├─ Aligning stakeholders? → Stakeholder Management (communication plan)
│  └─ Delegating work? → Task Decomposition (atomic tasks)
│
└─ LEARNING something new
   ├─ New technology? → Learning (deliberate practice)
   ├─ New domain? → Knowledge Acquisition (Feynman technique)
   └─ Building expertise? → Skill Development (deliberate practice)
```

---

## 🧩 Phase 3: Method Selection

Once you know the **pattern**, select **decomposition + execution** methods:

### 3A: Choose Decomposition Method

```
Problem characteristics:

Clarity of requirements?
[ ] Crystal clear (detailed spec) → Atomic Tasks
[ ] Mostly clear (some gaps) → WBS or User Stories
[ ] Unclear (exploration needed) → Risk-Driven or Event Storming
[ ] Complex domain → Domain-Driven

What matters most?
[ ] Execution speed → Atomic Tasks
[ ] User value → User Stories (JTBD)
[ ] System architecture → Domain-Driven
[ ] Finding bottleneck → Constraint-Based
[ ] Reducing risk → Risk-Driven
[ ] Team coordination → Dependency-First
[ ] Flexibility → Time-Boxed iterations
```

**Output**: Decomposition method selected

---

### 3B: Choose Execution Method

```
Execution characteristics:

Need for human oversight?
[ ] High (critical decisions) → HITL (human-in-loop)
[ ] Medium (review at checkpoints) → Ralph Loop
[ ] Low (autonomous) → AutoGPT or Multi-Agent

Context management preference?
[ ] Fresh each time (stateless) → Ralph Loop
[ ] Continuous conversation (stateful) → Long-Context
[ ] Structured workflow (explicit states) → LangGraph
[ ] Parallel exploration → Multi-Agent or Tree-of-Thought

Interaction style?
[ ] Iterative back-and-forth → Long-Context (chat)
[ ] Autonomous execution → Ralph Loop or BabyAGI
[ ] Tool-heavy workflow → ReAct
[ ] Scheduled/batch → Batch Processing

Complexity level?
[ ] Simple (1-3 steps) → Long-Context
[ ] Medium (4-10 steps) → Ralph Loop
[ ] Complex (10+ steps) → Multi-Agent or LangGraph
[ ] Open-ended → AutoGPT or BabyAGI
```

**Output**: Execution method selected

---

### 3C: Quick Decision Matrix (Cheat Sheet)

| If you have... | Decomposition | Execution | Why |
|----------------|---------------|-----------|-----|
| **Clear spec, need code** | Atomic | Ralph Loop | ✓ Your sweet spot |
| **Vague requirements** | Risk-Driven | Long-Context | Explore before committing |
| **Complex system design** | Domain-Driven | Multi-Agent | Multiple domains = multiple agents |
| **Need to understand existing code** | - | Long-Context | Conversational exploration |
| **Performance problem** | Constraint-Based | ReAct | Measure → act → measure |
| **Strategic planning** | OGSM | HITL | High stakes need human judgment |
| **Research project** | Risk-Driven | Long-Context | Maintain research thread |
| **ETL pipeline** | Dependency-First | Batch | Scheduled, predictable |
| **PR review** | - | Long-Context | Conversational code review |

---

## 🎨 Phase 4: Prompt Generation

Now that you know **pattern + methods**, generate the prompt:

### Prompt Template Structure:

```
[PATTERN NAME]: [Brief problem description]

DECOMPOSITION METHOD: [method from Phase 3A]
EXECUTION METHOD: [method from Phase 3B]

CONTEXT:
[Relevant background, constraints, prior work]

OBJECTIVE:
[What success looks like]

APPROACH:
[Use the boilerplate prompt from Problem Pattern Taxonomy]
[Customize with specifics from this problem]

SUCCESS CRITERIA:
[How to verify completion]

ARTIFACTS TO PRODUCE:
[ ] [Deliverable 1]
[ ] [Deliverable 2]
[ ] [IM for knowledge capture]
```

---

## ⚡ Phase 5: Execution Handoff

### For Ralph Loop:
```
1. Create plan.md with atomic tasks
2. Set up activity.md for logging
3. Run ralph.sh loop
4. Monitor for blocks
5. Iterate
```

### For Long-Context:
```
1. Start Claude conversation
2. Paste prompt
3. Iterate back-and-forth
4. Capture insights as IMs
5. Continue until done
```

### For Multi-Agent:
```
1. Define agent roles
2. Set up orchestrator
3. Create communication protocol
4. Launch agents
5. Aggregate results
```

---

## 🛠️ Tools & Plugins (Fast-Track Methods)

### Built into Claude Code:

**What you already have:**
- **Long-Context mode**: Regular conversation (what you're doing now)
- **Fresh context mode**: Each new message is independent
- **Skills**: Pre-built workflows like `/review-pr`
- **Tool use**: Can call functions, read files, run commands

**How Claude supports these methods:**
- **Ralph Loop**: Use fresh context + file-based state (plan.md, activity.md)
- **Long-Context**: Just have a conversation (this!)
- **ReAct**: Built-in tool use (Read, Bash, Grep, etc.)
- **HITL**: Permission prompts for high-risk actions

---

### External Tools & Plugins:

#### For Multi-Agent Systems:
- **[CrewAI](https://crewai.com/)** - Role-based multi-agent (Captain, Researcher, Writer, etc.)
- **[AutoGen](https://microsoft.github.io/autogen/)** - Microsoft's multi-agent framework
- **[LangGraph](https://langchain-ai.github.io/langgraph/)** - State machine workflows
- **[Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/)** - Microsoft's AI orchestration

#### For Autonomous Loops:
- **[AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)** - Self-directed goal pursuit
- **[BabyAGI](https://github.com/yoheinakajima/babyagi)** - Task management agent
- **[AgentGPT](https://agentgpt.reworkd.ai/)** - Browser-based autonomous agent
- **[Ralph Builder](https://github.com/digitalsamba/ralph-builder)** - Your current favorite!

#### For Specialized Tasks:
- **[Aider](https://aider.chat/)** - AI pair programming (git-aware)
- **[Cursor](https://cursor.sh/)** - IDE with AI built in (multi-file editing)
- **[Continue](https://continue.dev/)** - VS Code extension (context-aware coding)
- **[Sweep](https://sweep.dev/)** - GitHub issues → PRs automatically

#### For Research & Analysis:
- **[Perplexity](https://perplexity.ai/)** - Research assistant with citations
- **[Elicit](https://elicit.org/)** - Research paper analysis
- **[NotebookLM](https://notebooklm.google/)** - Google's document analysis
- **[Claude Projects](https://claude.ai/projects)** - Long-term context + RAG

#### For Knowledge Management:
- **[Obsidian](https://obsidian.md/)** + **[Smart Connections](https://github.com/brianpetro/obsidian-smart-connections)** - Local RAG
- **[Mem](https://mem.ai/)** - AI-organized notes
- **[Reflect](https://reflect.app/)** - Networked note-taking with AI
- **[Notion AI](https://notion.so/product/ai)** - Built into Notion

#### For Documentation:
- **[Mintlify](https://mintlify.com/)** - Auto-generate docs from code
- **[GitBook](https://gitbook.com/)** - Team documentation with AI
- **[Docusaurus](https://docusaurus.io/)** + AI plugins - Static site with AI features

#### For PR Reviews:
- **[PR-Agent](https://github.com/Codium-ai/pr-agent)** - Automated PR review, summary, suggestions
- **[CodeRabbit](https://coderabbit.ai/)** - AI PR reviews
- **[Sourcery](https://sourcery.ai/)** - Code quality suggestions

---

## 📋 Common Task Fast-Tracks

### PR Review (Your Example)

**Traditional flow**:
1. Recognize pattern: Code Review
2. Select method: Layered review
3. Generate prompt: [boilerplate]
4. Execute

**Fast-track**:
```bash
/review-pr https://github.com/org/repo/pull/123

# Or with Claude Code:
gh pr view 123
claude "Review this PR using layered approach: correctness, performance,
        maintainability, security. Flag any issues."
```

**Even faster with external tools**:
```bash
pr-agent review 123
# → Automatic summary, suggestions, security checks
```

---

### Debugging Production Issue

**Fast-track**:
```
1. Pattern: Incident Response
2. Method: Hypothesis-driven (ReAct style)
3. Auto-generate incident doc from template
4. Run ReAct loop: observe → hypothesize → test → narrow
5. Document as Process Smell IM
```

**With tools**:
- Datadog/New Relic/Honeycomb for observability
- Claude for hypothesis generation
- Automatic postmortem generation

---

### Writing Documentation

**Fast-track**:
```
1. Pattern: Documentation Consolidation
2. Method: Diátaxis framework
3. Template: Load Diátaxis structure
4. Execute: Fill sections (Claude can draft)
5. Review: Check MECE (no duplication, no gaps)
```

**With tools**:
- Mintlify: Auto-generate from code
- Claude: Draft sections from notes
- Grammarly/Vale: Style enforcement

---

### Exploratory Code Investigation

**Fast-track**:
```
1. Pattern: Code Exploration
2. Method: Long-Context
3. Just start talking to Claude:
   "Help me understand how authentication works in this codebase"
4. Claude uses Read/Grep/Glob tools to explore
5. Capture insights as IM
```

This is **literally what long-context means** - just have a conversation!

---

## 🎯 The Minimal Viable Workflow

**For 80% of your work, this might be enough:**

```
┌─────────────────────────────────────────┐
│ Is it a common task? (PR, debug, docs)  │
├─────────────────────────────────────────┤
│ YES → Fast-track (template/tool/skill)  │
│ NO  ↓                                   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Is it exploration or execution?         │
├─────────────────────────────────────────┤
│ EXPLORATION → Long-Context (chat)       │
│ EXECUTION   → Ralph Loop (if code)      │
│             → Task list (if other)      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Capture learnings as IM                 │
│ Feed into RAG                           │
│ Improve process                         │
└─────────────────────────────────────────┘
```

**That's it!** Three decisions:
1. Common task? (fast-track)
2. Explore vs execute? (long-context vs structured)
3. Capture knowledge? (IM + RAG)

---

## 🔮 Future: Fully Automated Decision Flow

**Vision**: You just describe the problem, system suggests the workflow

```
User: "I need to optimize our data pipeline, it's running slow"

AI:
Pattern detected: Performance Optimization
Characteristics: Investigation + execution, medium complexity

Suggested workflow:
1. Decomposition: Constraint-Based (find bottleneck)
2. Execution: ReAct (measure → propose → test)
3. Tools: Profiling + Claude analysis

Generate starter prompt? [Y/n]
```

**To build this:**
1. Train a classifier on problem descriptions → patterns
2. Map patterns → method recommendations (decision tree)
3. Generate prompts automatically
4. Measure effectiveness, refine

**Timeline**: Could prototype in 1-2 months with current tools

---

## 🧪 Experimentation Guide

**How to validate which method works for you:**

### Week 1-2: Baseline
- Track all work for 2 weeks
- Note: time spent, pattern type, quality outcome
- Identify most common patterns

### Week 3-4: Experiment
- Pick ONE alternative method (suggest: Long-Context for exploration)
- Use it for appropriate problems
- Compare: time, quality, cognitive load

### Week 5-6: Refine
- What worked? What didn't?
- Update boilerplate prompts
- Document learnings as Process IMs
- Add to meta-framework

### Rinse & Repeat
- Add new methods incrementally
- Measure everything
- Double down on what works

---

## 💡 Meta-Insights

### 1. Start Simple
You don't need all 15 patterns + 11 execution methods right away.

**Core toolkit** (covers 80% of work):
- Long-Context (exploration)
- Atomic + Ralph (execution)
- Fast-tracks for common tasks

**Add later** as needed:
- Multi-Agent (complex projects)
- Tree-of-Thought (hard decisions)
- Specialized patterns (performance, incidents)

---

### 2. The System Should Be Invisible
Best case: You don't **think** about the system, you just **use** it.

**Good signs:**
- You sit down, immediately know what to do
- Prompts feel natural, not forced
- Knowledge compounds over time
- Work feels easier

**Bad signs (Process Smells):**
- Spending more time on method selection than work
- Constantly context-switching between methods
- System maintenance > value delivered
- Cognitive load increasing

If you see smells, **simplify**.

---

### 3. Fast-Tracks Are Gold
Identify your **top 5 most common tasks** and create fast-tracks:

Example for you:
1. PR review → `/review-pr` skill
2. Code exploration → Long-context "explain this code"
3. Feature development → Atomic tasks + Ralph
4. Architecture discussion → 7-step canvas
5. Doc consolidation → Diátaxis template

**Those 5 might cover 60%+ of your work.**

---

## 📝 Your Immediate Next Actions

### Today (Process Improvement Day):
- [ ] List your last 10 work items
- [ ] Map each to a pattern (use decision tree)
- [ ] Identify your top 3 most common patterns
- [ ] Create fast-track templates for those 3
- [ ] Test one template on a real problem

### This Week:
- [ ] Experiment with Long-Context for one exploratory task
- [ ] Compare vs your usual approach
- [ ] Document what worked / didn't as Process IM

### This Month:
- [ ] Build out fast-tracks for top 5 common tasks
- [ ] Measure time savings
- [ ] Refine prompts based on effectiveness
- [ ] Add 1-2 new patterns as needed

---

## 🤔 Open Questions for Your Exploration

1. **What are your actual top 5 most common tasks?** (Real data, not guesses)

2. **When does your current approach feel wrong?** (Those are opportunities for new methods)

3. **What's your comfort level with automation?** (HITL vs autonomous)

4. **How much time are you willing to invest in the meta-framework vs just doing work?** (ROI tipping point)

5. **Do you want the system to be portable?** (Just for you vs teachable to others)

---

*This is your starting workflow. Update it as you learn what works. The goal: Make starting work **effortless** instead of effortful.*
