---
type: Task Tree
tags: #meta-framework #build-plan #dependencies
links: [[_Meta-Framework for Cognitive Offloading]], [[Problem Pattern Taxonomy]]
created: 2026-02-27
---

# Meta-Framework Build Tree

*A dependency tree for building the cognitive offloading system - pick what makes sense, work layer by layer*

---

## How to Use This Tree

**Philosophy:** Not a rigid plan, but a map showing what unlocks what.

**Approach:**
1. Start anywhere that interests you
2. Work through a layer (similar dependencies)
3. Each item you complete "unlocks" new possibilities
4. Skip what doesn't apply to your work

**Notation:**
- ✅ = Done
- 🔄 = In progress
- 📝 = Ready to start (dependencies met)
- 🔒 = Blocked (needs something else first)
- ⭐ = High value (do this early)

---

## Layer 0: Foundation (Start Here)

These are what you need before anything else works.

```
✅ ⭐ Lexicon - Terminology Guide
├─ Goal: Clear definitions (Domain vs Pattern vs Framework vs Method)
├─ Deliverable: Lexicon doc (DONE ✅)
├─ Unlocks: Consistent terminology, no confusion
└─ Status: Complete - reference anytime

✅ ⭐ Core 10 Frameworks
├─ Goal: Essential toolkit (10 frameworks that handle 80% of problems)
├─ Deliverable: Core 10 Frameworks doc (DONE ✅)
├─ Unlocks: Quick framework selection
└─ Status: Complete - master these first

✅ ⭐ Boilerplate Prompts
├─ Goal: Copy-paste templates for Core 10
├─ Deliverable: Boilerplate Prompts doc (DONE ✅)
├─ Unlocks: Fast execution with frameworks
└─ Status: Complete - ready to use

✅ ⭐ Pattern Recognition Basics
├─ Goal: Can you identify what type of problem you have?
├─ Deliverable: Problem Pattern Taxonomy (DONE ✅)
├─ Unlocks: Everything else
└─ Status: Complete - links to Core 10 and Domain Theories

✅ ⭐ Domain Theories & Frameworks
├─ Goal: Reference library (50+ frameworks across 11 domains)
├─ Deliverable: Domain Theories doc (DONE ✅)
├─ Unlocks: Deep framework knowledge
└─ Status: Complete - comprehensive reference

✅ ⭐ Starting Workflow
├─ Goal: What do you do when you sit down with work?
├─ Deliverable: Starting Workflow doc (DONE ✅)
├─ Unlocks: Knowing which skill/method to use
└─ Status: Complete - links to all foundation docs

✅ Quick Reference Cheat Sheet
├─ Goal: One-page "what pattern for what problem"
├─ Depends on: Pattern Taxonomy ✅
├─ Deliverable: Printable/scannable decision matrix (DONE)
├─ Unlocks: Fast pattern matching
└─ Status: Complete - links to Core 10 and Lexicon
```

---

## Layer 1: Core Skills (High ROI)

Build skills for your most common tasks. Pick 2-3 to start.

```
🔄 ⭐ Weekly Summary Skill
├─ Goal: Generate meeting prep from work folders
├─ Status: DONE ✅ - tested today
├─ Next: Iterate based on real usage
└─ Value: Saves 15-30 min/week

✅ ⭐ PR Review (Unfamiliar Repo)
├─ Goal: Clone, understand, review unfamiliar PRs
├─ Depends on: Nothing (standalone)
├─ Deliverable: /review-unfamiliar-pr command (DONE ✅)
├─ Status: Complete - ready to test on real PRs
├─ Value: Context-first review for unknown codebases
└─ Next: Test on 2-3 actual PRs, iterate based on feedback

✅ ⭐ System Mapping
├─ Goal: Understand system components, functions, interactions
├─ Depends on: Nothing (standalone)
├─ Deliverable: /map-system command (DONE ✅)
├─ Status: Complete - creates AI-readable + human-readable docs
├─ Value: Understand once, reference forever
└─ Next: Test on RNA or another large system

✅ ⭐ Work Consolidation
├─ Goal: Extract knowledge from messy work folders using MECE
├─ Depends on: Nothing (standalone)
├─ Deliverable: /consolidate-work command (DONE ✅)
├─ Status: Complete - creates IMs and domain docs
├─ Value: Prevents knowledge decay, AI-searchable
└─ Next: Consolidate last 30 days of work

✅ ⭐ Decision Matrix
├─ Goal: Multi-method decision analysis (7 frameworks)
├─ Depends on: Nothing (standalone)
├─ Deliverable: /decision-matrix command (DONE ✅)
├─ Status: Complete - teaches decision-making while deciding
├─ Value: Better decisions + learning experience
└─ Next: Use for next architecture/technical decision
```

**Pick 2-3 from Layer 1 based on what you encounter most often.**

---

## Layer 2: Pattern Refinement

Once you have core skills, refine the patterns based on real usage.

```
📝 Validate Pattern Coverage
├─ Goal: Do your 15 patterns cover your actual work?
├─ Depends on: Using Layer 1 skills for 2-4 weeks
├─ Action: Track problems that don't fit patterns
├─ Unlocks: Identifying missing patterns
└─ Effort: Ongoing observation

📝 Create Fast-Track Templates
├─ Goal: Boilerplate prompts for each pattern
├─ Depends on: Pattern validation
├─ Deliverable: Template file per pattern
├─ Value: Faster execution, less thinking
└─ Effort: 15 min per template

📝 Document Pattern Smells
├─ Goal: When does a pattern feel wrong?
├─ Depends on: Real usage of patterns
├─ Action: Note when you force-fit a pattern
├─ Value: Prevents misapplication
└─ Effort: Ongoing capture
```

---

## Layer 3: Method Alternatives (Choose Your Own Adventure)

You have Atomic + Ralph. Add alternatives as needed.

```
📝 Long-Context for Exploration
├─ Goal: When atomic tasks feel too rigid
├─ Depends on: Nothing (you're already using this)
├─ Action: Recognize when you use it vs Ralph
├─ Value: Clarity on when to use what
└─ Effort: Just awareness

🔒 Multi-Agent for Complex Projects
├─ Goal: Specialized agents for domains
├─ Depends on: Having a complex multi-domain project
├─ Tools: CrewAI, AutoGen, LangGraph
├─ Value: Parallelization, specialization
└─ Effort: 4-6 hours to learn + set up

🔒 Tree-of-Thought for Hard Decisions
├─ Goal: Explore multiple reasoning paths
├─ Depends on: Hitting decisions where atomicity fails
├─ Action: Try on architecture decisions
├─ Value: Better reasoning on complex tradeoffs
└─ Effort: 2-3 hours to build template

📝 Batch Processing for Recurring Work
├─ Goal: Scheduled, non-interactive tasks
├─ Depends on: Having recurring tasks
├─ Examples: Weekly reports, data refreshes
├─ Value: Automation, consistency
└─ Effort: 1-2 hours per batch job
```

**Only add these when you hit the need. Don't build speculatively.**

---

## Layer 4: Automation & Tooling

Once patterns are validated, automate the repetitive parts.

```
🔒 Pattern Suggestion Automation
├─ Goal: AI suggests which pattern fits problem
├─ Depends on: Validated patterns + real usage data
├─ Deliverable: CLI tool or skill
├─ Value: Removes pattern-matching overhead
└─ Effort: 4-8 hours (needs prompt engineering)

🔒 Fast-Track Invocation
├─ Goal: One command for common tasks
├─ Depends on: Having fast-track templates
├─ Examples: /review-pr, /summarize-week
├─ Value: Instant execution, no thinking
└─ Effort: 30 min per fast-track

🔒 RAG Integration
├─ Goal: Feed IMs into retrieval system
├─ Depends on: Having substantial IM library
├─ Tools: Obsidian Smart Connections, local RAG
├─ Value: AI retrieves your patterns automatically
└─ Effort: 2-4 hours initial setup

🔒 Measurement System
├─ Goal: Track time saved, quality improved
├─ Depends on: Using framework for 1+ month
├─ Metrics: Time to start, completion time, rework rate
├─ Value: Prove ROI, double down on what works
└─ Effort: 2-3 hours to build tracking
```

---

## Layer 5: Refinement & Scale

Once the system is working, make it better.

```
🔒 Simplify (Contraction Phase)
├─ Goal: Remove what doesn't work, consolidate
├─ Depends on: 2-3 months of usage
├─ Action: Identify process smells in the framework itself
├─ Value: System should get simpler over time, not more complex
└─ Effort: Ongoing pruning

🔒 Share with Team
├─ Goal: Make it teachable to others
├─ Depends on: Validated, simplified system
├─ Deliverable: Onboarding guide
├─ Value: Team adoption, institutional knowledge
└─ Effort: 4-6 hours

🔒 One-Page System Diagram
├─ Goal: Visualize entire framework at a glance
├─ Depends on: Simplified, stable system
├─ Deliverable: Visual map of patterns, methods, skills
├─ Value: Quick reference, teaching tool
└─ Effort: 2-3 hours
```

---

## Current State (Your Progress)

**Layer 0: COMPLETE ✅**
- ✅ Problem Pattern Taxonomy (15+ patterns)
- ✅ Starting Workflow guide
- ✅ Quick Reference Cheat Sheet (one-page guide)

**Supporting Foundation:**
- ✅ Method Alternatives (decomposition × execution)
- ✅ Atomic Task Theory
- ✅ Documentation Frameworks
- ✅ Decision Lenses
- ✅ Cross-Cutting Considerations

**Layer 1: Started (1 of 5)**
- ✅ `/summarize-week` skill (tested today!)
- 📝 4 more skills available to build

**What's Unlocked (Layer 1-2):**
- 📝 Build 2-3 more core skills (PR review, system mapping, consolidation)
- 📝 Create fast-track templates for patterns
- 📝 Validate patterns with real work (2-4 weeks)
- 📝 Document what doesn't fit

**What's Blocked (Layer 3-5):**
- 🔒 Multi-agent, Tree-of-Thought (need complexity first)
- 🔒 Automation (need validated patterns first)
- 🔒 Simplification (need usage data first)

---

## Suggested Next Actions (Pick 1-2)

### Option A: Build Next Core Skill
**Pick ONE that solves a real pain point:**
- `/review-unfamiliar-pr` (you mentioned this)
- `/map-system` (RNA system complexity)
- `/consolidate-work` (scattered knowledge problem)

**Time:** 1-2 hours
**Value:** Immediate productivity gain

---

### Option B: Validate with Real Usage
**Use what you have for 2-4 weeks:**
- Track problems that don't fit patterns
- Note when patterns feel forced
- Identify missing fast-tracks
- Document process smells

**Time:** Ongoing observation
**Value:** Real data for refinement

---

### Option C: Create Fast-Track Templates
**For your top 5 patterns:**
- Architecture Design
- Documentation Consolidation
- Debugging
- Research & Analysis
- Decision Making

**Time:** 1-2 hours total (15 min each)
**Value:** Faster execution every time

---

## Decision Framework: What to Build Next?

**Ask yourself:**

1. **What problem do I encounter weekly?**
   → Build that skill (Layer 1)

2. **What pattern do I use most often?**
   → Create fast-track template (Layer 2)

3. **What feels clunky or forced?**
   → Document as process smell, refine (Layer 2)

4. **What would save the most time?**
   → Prioritize high-ROI skills (Layer 1)

5. **What am I curious about?**
   → Explore method alternatives (Layer 3)

**No wrong answers** - the tree shows dependencies, you choose the path.

---

## Meta-Observation

**This tree IS the meta-framework philosophy:**
- Not rigid (pick what makes sense)
- Dependency-aware (know what unlocks what)
- Value-focused (high ROI first)
- Iterative (build, validate, refine)
- Simple > complex (only add what you need)

**The tree will change as you use it** - that's the point. It's a living document.

---

## Update Log

- 2026-02-27: Initial tree created
- Future: Track what you actually build vs what you skip

---

*Next: Pick one thing from Layer 1 and build it, or spend 2 weeks validating what you have.*
