---
type: Build Plan
tags: #build-tree #dependencies #roadmap
created: 2026-03-03
---

# Systems Thinking - Layered Build Plan

*A dependency tree showing what to build when - pick up where you left off*

---

## 🎯 How to Use This Plan

**Philosophy**: Not a rigid plan, but a map showing what unlocks what.

**Approach**:
1. Start with Layer 0 (foundation - must do first)
2. Work through layers in order
3. Within each layer, pick what interests you
4. Each completed item unlocks new possibilities

**Notation**:
- ✅ = Done
- 🔄 = In progress
- 📝 = Ready to start (dependencies met)
- 🔒 = Blocked (needs something else first)
- ⭐ = High value (do this early)

---

## Layer 0: Foundation (Must Do First)

These make everything else possible.

```
✅ ⭐ Reorganize Folder Structure
├─ Goal: Clean up folder to new structure (4 Domains + 5 Method Categories)
├─ Deliverable: REORGANIZATION_PLAN.md executed
├─ Files moved: _Reference/, _Archive/, Domains/, Method_Categories/
├─ Unlocks: Clear navigation, reduced confusion
└─ Status: Plan created ✅, execution pending 📝

📝 ⭐ README.md (Navigation Guide)
├─ Goal: High-level map of entire system
├─ Content: What are the 4 domains? What are the 5 method categories? How to navigate?
├─ Deliverable: README.md at root
├─ Depends on: Folder reorganization
├─ Unlocks: Users know where to start
└─ Estimated time: 30 minutes
```

---

## Layer 1: Domain Docs (Lifecycle Navigation)

Light-weight docs explaining each lifecycle phase.

```
📝 ⭐ Domains/01_Ideation.md
├─ Goal: Explain when you're in ideation phase
├─ Content:
│  ├─ When you're here (fuzzy problem, need clarity)
│  ├─ Questions you're answering
│  ├─ Method categories used (Research, Structuring, Decision)
│  ├─ Typical flow (explore → frame → decide)
│  └─ Links to Method Categories
├─ Deliverable: Domains/01_Ideation.md
├─ Depends on: Folder reorganization
├─ Unlocks: Users know what to do in ideation phase
└─ Estimated time: 1 hour

📝 ⭐ Domains/02_Planning.md
├─ Goal: Explain when you're in planning phase
├─ Content:
│  ├─ When you're here (know what to do, need structure)
│  ├─ Questions you're answering
│  ├─ Method categories used (Structuring, Decision, Format)
│  ├─ Typical flow (choose format → populate → decompose)
│  └─ Links to Method Categories and Planning Format Alternatives
├─ Deliverable: Domains/02_Planning.md
├─ Depends on: Folder reorganization
├─ Unlocks: Users know how to plan
└─ Estimated time: 1 hour

📝 Domains/03_Work.md
├─ Goal: Explain when you're in execution phase
├─ Content:
│  ├─ When you're here (have plan, ready to execute)
│  ├─ Questions you're answering
│  ├─ Method categories used (Execution)
│  ├─ Typical flow (pick task → execute → verify → next)
│  └─ Links to Execution Methods and Method Alternatives
├─ Deliverable: Domains/03_Work.md
├─ Depends on: Folder reorganization
├─ Unlocks: Users know execution options
└─ Estimated time: 45 minutes

📝 Domains/04_Documentation.md
├─ Goal: Explain when you're in documentation phase
├─ Content:
│  ├─ When you're here (work done, need to capture/share)
│  ├─ Questions you're answering
│  ├─ Method categories used (Structuring, Format, Research)
│  ├─ Typical flow (consolidate → structure → publish → capture)
│  └─ Links to Format Methods and Documentation Frameworks
├─ Deliverable: Domains/04_Documentation.md
├─ Depends on: Folder reorganization
├─ Unlocks: Users know documentation approach
└─ Estimated time: 45 minutes
```

**Layer 1 Total**: ~3.5 hours

---

## Layer 2: Method Category Docs (Tool Selection)

Medium-weight docs organizing methods by category.

```
🔒 Method_Categories/Research_Methods.md
├─ Goal: Organize research/discovery methods
├─ Content:
│  ├─ When to use research methods (ideation, documentation)
│  ├─ Method list: Interviews, 5 Whys, System Mapping, Exploratory Research
│  ├─ Decision framework: Which method when?
│  ├─ Links to Domain Theories for details
│  └─ Links to Templates where applicable
├─ Deliverable: Method_Categories/Research_Methods.md
├─ Depends on: Layer 1 (Ideation, Documentation domains)
├─ Unlocks: Users can choose research methods
└─ Estimated time: 2 hours

🔒 Method_Categories/Structuring_Methods.md
├─ Goal: Organize structuring/organization methods
├─ Content:
│  ├─ When to use (ideation, planning, documentation)
│  ├─ Method list: MECE, Decomposition, Categorization, Hierarchies
│  ├─ Decision framework: Which method when?
│  ├─ Links to Atomic Task Theory, Problem Pattern Taxonomy
│  └─ Links to Templates
├─ Deliverable: Method_Categories/Structuring_Methods.md
├─ Depends on: Layer 1 (all domains reference this)
├─ Unlocks: Users can choose structuring approaches
└─ Estimated time: 2 hours

🔒 Method_Categories/Decision_Methods.md
├─ Goal: Organize decision-making methods
├─ Content:
│  ├─ When to use (ideation, planning)
│  ├─ Method list: Multi-Criteria, Pre-Mortem, Reversibility, Decision Trees
│  ├─ Decision framework: Which method when?
│  ├─ Links to Domain Theories
│  └─ Links to Templates (decision-matrix skill)
├─ Deliverable: Method_Categories/Decision_Methods.md
├─ Depends on: Layer 1 (Ideation, Planning domains)
├─ Unlocks: Users can choose decision methods
└─ Estimated time: 1.5 hours

✅ Method_Categories/Format_Methods.md
├─ Goal: Organize formatting/template methods
├─ Content:
│  ├─ When to use (planning, documentation)
│  ├─ Planning formats (link to Planning Format Alternatives)
│  ├─ Documentation formats (Diátaxis, MECE, SCQA)
│  ├─ Decision framework: Which format when?
│  └─ Links to Templates
├─ Deliverable: Method_Categories/Format_Methods.md
├─ Depends on: Planning Format Alternatives (DONE ✅)
├─ Unlocks: Users can choose formats
└─ Estimated time: 1.5 hours (can reference existing docs)

✅ Method_Categories/Execution_Methods.md
├─ Goal: Organize execution methods
├─ Content:
│  ├─ When to use (work phase)
│  ├─ Method list: Ralph Loop, Long Context, Multi-Agent, ReAct, etc.
│  ├─ Decision framework (from Method Alternatives)
│  ├─ Links to Method Alternatives doc
│  └─ Links to Templates
├─ Deliverable: Method_Categories/Execution_Methods.md
├─ Depends on: Method Alternatives (DONE ✅)
├─ Unlocks: Users can choose execution approaches
└─ Estimated time: 1 hour (can reference existing docs)
```

**Layer 2 Total**: ~8 hours

---

## Layer 3: Enhanced Skills (Optional - Improve Existing)

Skills that use the new structure.

```
🔒 Update start-problem skill
├─ Goal: Reference new Domains and Method Categories
├─ Changes: Route to Domain → suggest Method Categories
├─ Depends on: Layers 1 & 2 complete
└─ Estimated time: 30 minutes

✅ evaluate-planning-options skill
├─ Status: Created ✅
├─ References: Planning Format Alternatives
└─ No changes needed (already references correct doc)

🔒 Create: ideate-problem skill (NEW)
├─ Goal: Guide user through ideation phase
├─ Process:
│  ├─ Characterize problem
│  ├─ Suggest Research/Structuring/Decision methods
│  ├─ Guide through exploration → framing → decision
│  └─ Output: Problem statement + chosen approach
├─ Depends on: Ideation.md, Research/Structuring/Decision Methods
└─ Estimated time: 2 hours

🔒 Create: create-plan skill (NEW)
├─ Goal: Create plan from scratch using Planning Format Alternatives
├─ Process:
│  ├─ Characterize project
│  ├─ Choose format
│  ├─ Populate template
│  └─ Output: Project plan
├─ Depends on: Planning.md, Format Methods, Planning Format Alternatives
└─ Estimated time: 2 hours
```

**Layer 3 Total**: ~5 hours

---

## Layer 4: Deep Theory Updates (Optional - Fill Gaps)

Expand reference docs with missing content.

```
🔒 Ideation Method Alternatives.md
├─ Goal: Create doc similar to Planning Format Alternatives for ideation
├─ Content: 7+ ideation methods with when to use each
├─ Methods: Exploratory Research, Stakeholder Interviews, Problem Canvas, JTBD, SCAMPER, 5 Whys, System Mapping
├─ Format: Same as Planning Format Alternatives (decision tree, examples, trade-offs)
├─ Deliverable: _Reference/Ideation_Method_Alternatives.md
├─ Depends on: Research Methods doc (Layer 2)
└─ Estimated time: 4 hours

🔒 Update Problem Pattern Taxonomy
├─ Goal: Add "Planning" as explicit pattern (#16)
├─ Content: Add section for Planning pattern with link to Planning Format Alternatives
├─ Depends on: Planning Format Alternatives (DONE ✅)
└─ Estimated time: 30 minutes

🔒 Expand Core 10 Frameworks
├─ Goal: Add planning and ideation to Core 10 (if applicable)
├─ Review: Are planning/ideation methods "core" enough?
├─ Depends on: Usage data (use for a while first)
└─ Estimated time: TBD (wait and see)
```

**Layer 4 Total**: ~5 hours (optional)

---

## Summary by Layer

| Layer | Focus | Total Time | Status |
|-------|-------|------------|--------|
| **Layer 0** | Foundation | 30 min | Plan done ✅, execution pending 📝 |
| **Layer 1** | Domain Docs | 3.5 hours | Ready 📝 |
| **Layer 2** | Method Categories | 8 hours | Blocked 🔒 (needs Layer 1) |
| **Layer 3** | Skills | 5 hours | Blocked 🔒 (needs Layer 2) |
| **Layer 4** | Deep Theory | 5 hours | Optional, blocked 🔒 |

**Total Estimated Work**: ~17 hours core, ~5 hours optional

---

## 🎯 Recommended Next Steps

### Today (Immediate)
1. ✅ Execute REORGANIZATION_PLAN.md (move files to new structure)
2. 📝 Create README.md (30 min - navigation guide)
3. 📝 Start Layer 1: Create Ideation.md (1 hour)

### This Week
4. Complete Layer 1: Create Planning.md, Work.md, Documentation.md (2.5 hours)
5. Test navigation: Does new structure make sense?
6. Start Layer 2: Create Research_Methods.md (2 hours)

### Next Week
7. Complete Layer 2: All Method Category docs (6 hours remaining)
8. Update skills to reference new structure
9. Start using it for real work (validation!)

### Future
10. Build Layer 3 skills as needed (when you feel the pain)
11. Expand Layer 4 theory docs when gaps are obvious

---

## 🔄 Validation Checkpoints

**After Layer 0**:
- [ ] Can I find things easily?
- [ ] Is structure clear?

**After Layer 1**:
- [ ] Do I understand each domain?
- [ ] Do I know when to use each?

**After Layer 2**:
- [ ] Can I pick a method quickly?
- [ ] Do links work?

**After Layer 3**:
- [ ] Do skills use new structure?
- [ ] Is workflow smoother?

---

## 📝 Notes

**Don't over-build**: Stop when it's "good enough." Use it, find gaps, then fill them.

**Iterate**: This plan will change as you use the system. That's expected.

**Focus on high-value**: Layer 0-1 are essential. Layer 2 is high-value. Layer 3-4 are "nice to have."

**Time estimates**: Rough guides, not commitments. Some docs will be faster (can reference existing), others slower (need to think through content).

---

## 🎨 Where You Are Now

**Completed**:
- ✅ Planning Format Alternatives doc
- ✅ evaluate-planning-options skill
- ✅ REORGANIZATION_PLAN.md
- ✅ BUILD_PLAN.md (this doc)

**Next Up** (pick one):
1. Execute reorganization (30 min) - gets everything in right place
2. Create README.md (30 min) - navigation guide
3. Create Ideation.md (1 hour) - first domain doc

**Recommendation**: Execute reorganization first, then create README, then start Domain docs.

---

*Remember: This is a map, not a mandate. Build what you need, when you need it.*
