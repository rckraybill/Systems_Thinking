---
type: Meta-Framework
tags: #patterns #taxonomy #cognitive-offloading
links: [[Atomic Task Theory]], [[Decision Lenses]], [[Documentation Frameworks]], [[Core 10 Frameworks]], [[Domain Theories and Frameworks]], [[Lexicon]]
---

# Problem Pattern Taxonomy

*A meta-framework for recognizing problem types and applying appropriate strategies with boilerplate prompts*

---

## 📚 Quick Navigation

**Essential Reading:**
- [[Core 10 Frameworks]] - Master these 10 frameworks first (80% of problems)
- [[Boilerplate Prompts - Core 10]] - Copy-paste templates for Core 10
- [[Lexicon - Terminology Guide]] - Clear definitions (Domain vs Pattern vs Framework vs Method)

**Deep Reference:**
- [[Domain Theories and Frameworks]] - Full library (50+ frameworks across 11 domains)
- [[Method Alternatives]] - Decomposition & execution methods
- [[Starting Workflow - Problem to Execution]] - How to use this taxonomy

---

## 🎯 Philosophy

Different problems require different cognitive modes. Rather than treating all work the same, this taxonomy maps **problem patterns** → **frameworks** → **boilerplate prompts** for systematic cognitive offloading to AI tools.

**New to frameworks?** Start with [[Core 10 Frameworks]] - the essential toolkit that covers 80% of problems.

---

## 📊 Existing Systems (What You Already Have)

### ✅ 1. System Architecture Design
**Pattern**: Designing vendor-neutral system architectures
**Strategy**: 7-Step Architecture Canvas
**Artifacts**: IMs, Canvas nodes, Decision Lenses, CCCs
**Boilerplate Prompt**:
```
I need to architect [SYSTEM_NAME]. Using the 7-step architecture canvas:
1. Problem Frame: [business drivers, constraints, scale, cost ceiling]
2. System Boundaries: [inputs, outputs, dependencies, ownership]
3. Capability Layers: [interface, messaging, storage, processing, serving - vendor neutral]
4. State & Modeling: [entities, grain, time modeling]
5. Operational Model: [orchestration, observability, cost controls]
6. Tradeoffs: [explicit decisions and why]
7. AI Strategy: [what can be automated, validated, code-generated]

Create IMs for each major component, annotate with Decision Lenses (🟢🟡🔵🔴🟣), and link to relevant CCCs.
```

### ✅ 2. Documentation Consolidation
**Pattern**: Merging scattered research/docs into coherent deliverables
**Strategy**: Diátaxis Framework + MECE + Progressive Disclosure
**Artifacts**: Explanation docs, How-To guides, Reference docs, cross-links
**Boilerplate Prompt**:
```
I have [N] documents covering [TOPIC] that need consolidation:
- Source docs: [list files]
- Target audience: [stakeholders]
- Goal: [deliverable type]

Apply Diátaxis framework:
1. Categorize sections: Explanation / How-To / Reference / Tutorial
2. Apply MECE: eliminate duplication, ensure completeness
3. Create hierarchy: Overview → Details
4. Use Obsidian embeds for DRY principle
5. Produce: [list target documents]

Verification: All source info preserved? No duplication? Clear reading order?
```

### ✅ 3. Task Decomposition (Atomic Tasks)
**Pattern**: Breaking complex work into discrete, verifiable chunks
**Strategy**: Single-verb rule, Input→Output clarity, Binary success, Mode separation
**Artifacts**: Task lists with verification criteria
**Boilerplate Prompt**:
```
Break down [COMPLEX_TASK] into atomic tasks following:
- Single verb per task
- Explicit Input → Output → Success criteria
- Binary pass/fail (countable, measurable)
- Separate modes: Exploration / Evaluation / Execution / Synthesis

For each task:
1. Task name: [single verb + noun]
2. Input: [what goes in]
3. Output: [what comes out]
4. Success: [boolean verification]
5. Dependencies: [what must complete first]

Present as MECE task tree.
```

### ✅ 4. Autonomous Development (Ralph Wiggum Loop)
**Pattern**: Iterative AI-assisted development with fresh context
**Strategy**: Spec-driven, one task per loop, persistent artifacts
**Artifacts**: PRD, task list, activity log, git commits
**Boilerplate Prompt**:
```
Set up Ralph loop for [PROJECT]:
1. Create PRD with:
   - Objective
   - Success criteria
   - Atomic task backlog with verification
2. For each loop iteration:
   - Read plan.md
   - Execute ONE task
   - Verify success (boolean)
   - Commit result
   - Update activity.md
   - Exit
3. Loop restarts with fresh context
4. Block if no progress after [N] attempts

Persistent state: files, not LLM context.
```

### ✅ 5. Knowledge Management (IM + RAG)
**Pattern**: Building reusable knowledge base for AI retrieval
**Strategy**: Three-tier structure (Generic Theory / Systems / Work), YAML metadata, linking
**Artifacts**: IMs with frontmatter, decision lenses, CCCs
**Boilerplate Prompt**:
```
Create IM for [CONCEPT] in [LAYER: Generic Theory / System / Work]:

YAML frontmatter:
- type: IM
- lenses: [Patterns/Tensions/Levers/Smells/Revisit_Triggers]
- CCC: [Reliability/Security/Cost/Observability/Maintainability/Alignment]
- tags: [domain tags]
- links: [[related IMs]]

Content structure:
- Header-based chunks (1-2 paragraphs)
- Bullets for scanability
- Link to theory, don't duplicate
- Annotate with 🟢🟡🔵🔴🟣 lenses

RAG-ready: embeddable, metadata-filterable.
```

---

## 🆕 Missing Systems (Gaps to Fill)

### 6. Research & Analysis
**Pattern**: Investigating unknowns, synthesizing findings
**Strategy**: *Needs definition*
**Proposed Framework**: **Reduction of Unknowns Model**
- Known knowns → document
- Known unknowns → research plan
- Unknown unknowns → exploration triggers
**Boilerplate Prompt**:
```
Research [TOPIC] using reduction of unknowns:
1. Known knowns: [list current knowledge]
2. Known unknowns: [specific questions to answer]
3. Exploration zones: [areas to scan for unknown unknowns]

For each unknown:
- Hypothesis
- Investigation method
- Success criteria (what answers the question)
- Evidence threshold

Output: Research IM with findings + confidence levels + revisit triggers.
```

### 7. Decision Making Under Uncertainty
**Pattern**: Choosing between options with incomplete information
**Strategy**: *Needs definition*
**Proposed Framework**: **Multi-Criteria Decision Matrix + Sensitivity Analysis**
**Boilerplate Prompt**:
```
Evaluate decision: [DECISION_NAME]

1. Frame the decision:
   - What's being decided?
   - When must it be decided?
   - Who's affected?
   - What's irreversible?

2. Generate options (MECE, 3-5 alternatives)

3. Define criteria with weights:
   - [Criterion 1]: weight [1-10]
   - [Criterion 2]: weight [1-10]
   ...

4. Score each option against criteria

5. Sensitivity analysis: which criteria most affect outcome?

6. Identify reversibility: can we change our mind later?

7. Recommendation with confidence level + revisit triggers
```

### 8. Debugging & Troubleshooting
**Pattern**: Diagnosing and fixing system failures
**Strategy**: *Needs definition*
**Proposed Framework**: **Hypothesis-Driven Debugging**
**Boilerplate Prompt**:
```
Debug [ISSUE] using hypothesis-driven approach:

1. Observe symptoms:
   - What's failing?
   - Error messages?
   - When did it start?
   - What changed?

2. Generate hypotheses (MECE):
   - Hypothesis 1: [cause]
   - Hypothesis 2: [cause]
   - ...

3. For each hypothesis:
   - Prediction: if true, we'd see [evidence]
   - Test: [how to check]
   - Result: [pass/fail]

4. Narrow down to root cause

5. Propose fix with verification

6. Document in IM: Smell (what signaled the issue), Pattern (similar issues), Lever (how to prevent)
```

### 9. Meeting Facilitation & Collaboration
**Pattern**: Running effective meetings, driving alignment
**Strategy**: *Needs definition*
**Proposed Framework**: **Agenda Architecture + Forcing Functions**
**Boilerplate Prompt**:
```
Design meeting for [PURPOSE]:

1. Pre-work (send ahead):
   - Context doc (1-page max)
   - Atomic questions to answer
   - Pre-read time: [N minutes]

2. Agenda structure:
   - Timebox each section
   - Assign facilitator per section
   - Define output artifact per section

3. Forcing functions:
   - Decision: requires [voting/consensus/designated decider]
   - Brainstorm: silent writing first, then share
   - Alignment check: explicit thumb voting

4. Artifacts produced:
   - Decisions made (with rationale)
   - Action items (owner + due date)
   - Open questions (with owner to investigate)

5. Post-meeting:
   - Summary circulated within [N hours]
   - Update relevant IMs
```

### 10. Writing & Communication
**Pattern**: Creating clear, persuasive written content
**Strategy**: *Needs definition*
**Proposed Framework**: **Pyramid Principle + Audience Mapping**
**Boilerplate Prompt**:
```
Write [DOCUMENT_TYPE] for [AUDIENCE]:

1. Audience analysis:
   - Who reads this?
   - What do they care about?
   - What action do they need to take?
   - Technical level?

2. Structure (Pyramid Principle):
   - Conclusion first (SCQA: Situation, Complication, Question, Answer)
   - Supporting arguments (MECE)
   - Evidence for each argument

3. Draft sections atomically:
   - Executive summary (standalone)
   - Context & motivation
   - Recommendation/conclusion
   - Supporting detail (progressive disclosure)

4. Verification:
   - Can reader take action after reading?
   - Is recommendation clear?
   - Are alternatives addressed?
   - Is it scannable? (headers, bullets)
```

### 11. Process Optimization
**Pattern**: Improving workflows, reducing waste
**Strategy**: *Needs definition*
**Proposed Framework**: **Theory of Constraints + Process Smells**
**Boilerplate Prompt**:
```
Optimize process: [PROCESS_NAME]

1. Map current state:
   - Steps in sequence
   - Handoffs
   - Wait times
   - Manual vs automated

2. Identify constraints (Theory of Constraints):
   - Where's the bottleneck?
   - What limits throughput?

3. Detect process smells:
   - 🔴 Waste: unnecessary steps
   - 🔴 Rework: quality issues
   - 🔴 Wait time: blocking dependencies
   - 🔴 Context switching: fragmentation
   - 🔴 Manual toil: automation opportunities

4. Propose improvements:
   - Eliminate bottleneck
   - Remove waste
   - Automate toil
   - Reduce handoffs

5. Measure: before/after metrics

6. Document as Process IM with Levers (what can be tuned) and Revisit Triggers
```

### 12. Learning & Skill Development
**Pattern**: Acquiring new knowledge or capabilities efficiently
**Strategy**: *Needs definition*
**Proposed Framework**: **Deliberate Practice + Feynman Technique**
**Boilerplate Prompt**:
```
Learn [SKILL/TOPIC]:

1. Define learning objective:
   - What can I do after learning this?
   - How will I verify I've learned it?

2. Decompose skill (atomic sub-skills):
   - Sub-skill 1: [discrete capability]
   - Sub-skill 2: [discrete capability]
   - ...

3. For each sub-skill:
   - Find resources (tutorials, docs, examples)
   - Practice with immediate feedback
   - Verify mastery (can I do it without reference?)

4. Feynman technique:
   - Explain concept in simple terms
   - Identify gaps in explanation
   - Research gaps
   - Simplify explanation

5. Create learning IM:
   - Patterns: key insights
   - Smells: common mistakes
   - Levers: what to adjust
   - Revisit triggers: when to refresh
```

### 13. Strategic Planning
**Pattern**: Setting direction, allocating resources
**Strategy**: *Needs definition*
**Proposed Framework**: **OGSM (Objectives, Goals, Strategies, Measures) + OKRs**
**Boilerplate Prompt**:
```
Create strategy for [INITIATIVE]:

1. Objective (qualitative, directional):
   - Where are we going?
   - Why does it matter?

2. Goals (quantitative, time-bound):
   - Goal 1: [metric] from [baseline] to [target] by [date]
   - Goal 2: ...

3. Strategies (how we'll achieve goals):
   - Strategy 1: [approach]
   - Strategy 2: [approach]
   - Trade-offs: [what we're NOT doing]

4. Measures (leading indicators):
   - Measure 1: [trackable metric]
   - Measure 2: ...

5. Key Results (OKRs):
   - For each goal, define 3-5 key results
   - Make them measurable and time-bound

6. Resource allocation:
   - People
   - Budget
   - Time

7. Risk mitigation:
   - Top 3 risks
   - Mitigation per risk
   - Revisit triggers

8. Quarterly check-ins with Decision Lenses (are we seeing Smells? Revisit Triggers?)
```

### 14. Code Review & Quality Assurance
**Pattern**: Evaluating code/systems for quality, correctness, maintainability
**Strategy**: *Needs definition*
**Proposed Framework**: **Layered Review (Correctness → Performance → Maintainability → Security)**
**Boilerplate Prompt**:
```
Review [CODE/SYSTEM]:

1. Correctness layer:
   - Does it do what it's supposed to?
   - Edge cases handled?
   - Tests present and passing?

2. Performance layer:
   - Algorithmic complexity appropriate?
   - Resource usage (memory, CPU, I/O)?
   - Bottlenecks identified?

3. Maintainability layer:
   - Is it readable?
   - Is it modular?
   - Are abstractions appropriate?
   - Is it documented?

4. Security layer:
   - Input validation?
   - Injection vulnerabilities?
   - Access control?
   - Secrets management?

5. Cross-cutting concerns (CCCs):
   - Reliability: fault tolerance?
   - Observability: logging, metrics?
   - Cost: resource efficiency?

6. Code smells (🔴):
   - Duplication?
   - God objects/functions?
   - Tight coupling?
   - Magic numbers?

7. Recommendations prioritized by impact

8. Document patterns (🟢) worth reusing elsewhere
```

### 15. Incident Response & Postmortems
**Pattern**: Responding to failures, learning from them
**Strategy**: *Needs definition*
**Proposed Framework**: **Blameless Postmortem + 5 Whys**
**Boilerplate Prompt**:
```
Postmortem for [INCIDENT]:

1. Timeline:
   - Detection: when/how discovered
   - Response: actions taken
   - Resolution: when/how resolved
   - Impact: users affected, duration

2. Root cause analysis (5 Whys):
   - What happened?
   - Why did that happen? (1st why)
   - Why did that happen? (2nd why)
   - ... (continue to root cause)

3. Contributing factors:
   - Technical factors
   - Process factors
   - Human factors (blameless!)

4. What went well:
   - Detection mechanisms
   - Response effectiveness
   - Communication

5. What went poorly:
   - Detection delays
   - Response gaps
   - Communication breakdowns

6. Action items (atomic, owned, dated):
   - Prevent recurrence
   - Improve detection
   - Improve response
   - Improve process

7. Document as Process Smell IM:
   - Smell: early warning signs we missed
   - Pattern: similar incidents to watch for
   - Revisit trigger: conditions to check postmortem actions
```

---

## 🔗 System Interconnections

### How Systems Work Together

```
Problem Recognition
       ↓
Pattern Matching → [Problem Pattern Taxonomy]
       ↓
Strategy Selection → [appropriate framework above]
       ↓
Boilerplate Prompt → [kick off AI workflow]
       ↓
Execution → [Atomic Tasks, Ralph Loop, etc.]
       ↓
Artifacts → [IMs, docs, code, decisions]
       ↓
Knowledge Base → [RAG for future retrieval]
       ↓
Continuous Improvement → [Process Smells, Revisit Triggers]
```

### Meta-Workflow

1. **Recognize** the problem type (use this taxonomy)
2. **Select** the appropriate framework/strategy
3. **Generate** context-specific prompt from boilerplate
4. **Execute** with atomic task decomposition
5. **Capture** learnings as IMs with Decision Lenses
6. **Feed** into RAG for future pattern matching
7. **Iterate** based on Process Smells and Revisit Triggers

---

## 🎨 Pattern Recognition Cheat Sheet

| If your problem is... | Use this system... |
|----------------------|-------------------|
| Designing a new system | Architecture Canvas |
| Consolidating scattered docs | Documentation Frameworks |
| Breaking down complex work | Atomic Task Theory |
| Automating development | Ralph Wiggum Loop |
| Building knowledge base | IM + RAG System |
| Investigating unknowns | Research & Analysis |
| Choosing between options | Decision Making Framework |
| System not working | Debugging Framework |
| Running a meeting | Meeting Facilitation |
| Writing a document | Writing & Communication |
| Process is inefficient | Process Optimization |
| Need to learn something | Learning Framework |
| Setting direction | Strategic Planning |
| Reviewing quality | Code Review Framework |
| Responding to incident | Incident Response |

---

## 🚀 Next Steps

1. **Validate** these frameworks with real use cases
2. **Refine** boilerplate prompts based on what works
3. **Create** templates in `/Templates/` for each pattern
4. **Build** Claude Code skills for each pattern (automated invocation)
5. **Measure** effectiveness (time saved, quality improved)
6. **Iterate** based on Process Smells

---

## 📌 Meta-Insight

You're not just building **tools** — you're building a **cognitive operating system** that:
- Recognizes problem patterns automatically
- Routes to appropriate strategies
- Generates context-specific prompts
- Executes with AI augmentation
- Captures institutional knowledge
- Improves continuously

This is **architecture for human-AI collaboration**.
