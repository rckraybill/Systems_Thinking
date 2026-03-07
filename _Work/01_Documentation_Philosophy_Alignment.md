# Documentation Philosophy Alignment Project

**Created:** 2026-03-06
**Status:** Planning - Ready to Execute
**Domain:** Planning
**Method:** Project Plan (light)
**Pattern:** Documentation consolidation & alignment

---

## 🎯 Purpose

Consolidate and align documentation philosophy across three systems:
1. Systems_Thinking/Documentation_Guidelines/
2. Systems_Thinking (root level - CLAUDE.md, README.md)
3. RNA/_Systems/_GUIDE/

**Goal:** Create single source of truth for documentation philosophy that follows its own advice (clarity first, coherence second, structure third, brevity fourth)

---

## 📋 Problem Statement

### Current State
Documentation philosophy is **fragmented** across multiple files and systems:
- `Documentation_Guidelines/Documentation_Length_Guidelines.md` - section-level guidance
- `Documentation_Guidelines/Format_Selection_Guide.md` - format choice
- `CLAUDE.md` - Design Principles section
- `README.md` - Design Philosophy section
- RNA project documentation guides

### Impact
- Users (and AI) don't know where to look for core principles
- Guidelines might conflict subtly
- RNA project references Systems_Thinking but alignment isn't verified
- No single "guiding light" reference

### Desired State
- **Single source of truth** for documentation philosophy
- **Clear hierarchy**: Philosophy → Guidelines → Methods → Templates
- **RNA project aligned** with Systems_Thinking
- **Philosophy document follows its own advice** (concise, clear, coherent)

### Success Criteria
- [ ] Can answer "What's the guiding principle?" with one file reference
- [ ] No contradictions between Guidelines, CLAUDE.md, RNA guides
- [ ] Philosophy document is ≤ 1 page (follows "brevity third" after clarity/coherence)
- [ ] Clear cross-references between all docs
- [ ] **RNA/_Systems/_GUIDE/ REFERENCES (not duplicates) Systems_Thinking philosophy**
- [ ] RNA explains HOW to apply philosophy in RNA context, not WHAT the philosophy is

---

## 🗺 The Three Systems to Align

### System 1: Systems_Thinking/Documentation_Guidelines/
**Files:**
- `Documentation_Length_Guidelines.md` - Section-level guidance (one-screen rule, ~35 lines, ~600 words/section, when to use Reference/)
- `Format_Selection_Guide.md` - When to use paragraphs vs bullets vs tables
- `Overview-Aspect-Domain.md` - Levels concept (less relevant to alignment)

**Key Principles:**
- "Clarity first, coherence second, brevity third"
- One screen = 35 lines = ~350 words
- Reference/ for deep dives (no length limits, accuracy > brevity)

---

### System 2: Systems_Thinking (Root Level)
**Files:**
- `CLAUDE.md` - Design Principles section
- `README.md` - Design Philosophy section
- `Method_Categories/Format_Methods.md` - System Documentation format (newly added)

**CLAUDE.md Principles:**
1. Vendor Neutrality
2. Cognitive Offloading
3. Link Over Duplicate
4. Lightweight Structure (clarity over rigid templates)
5. RAG-First Design
6. Intermediate Packets

**README.md Philosophy:**
1. Progressive Disclosure
2. Method Agnostic
3. RAG-First
4. Link Over Duplicate
5. Vendor Neutral
6. Spaces Between Code

---

### System 3: RNA/_Systems/_GUIDE/
**Location:** `~/Repo/RNA/_Systems/_GUIDE/`

**Files:**
- `SYSTEM_DOCUMENTATION_GUIDE.md` - How to create 6-file system docs
- `MAINTENANCE_GUIDE.md` - How to maintain system docs
- Other prompts and execution guides

**Status:** Likely references Systems_Thinking, but alignment not verified

---

## 📝 Proposed Plan (Project Plan - Light)

### Phase 1: Discovery & Audit (30 min)

**Tasks:**
- [ ] Read all files in Systems_Thinking/Documentation_Guidelines/
- [ ] Read Design Principles in CLAUDE.md
- [ ] Read Design Philosophy in README.md
- [ ] Read RNA/_Systems/_GUIDE/ files
- [ ] Extract core principles from each
- [ ] Identify conflicts, redundancies, gaps
- [ ] Map current state (create table or bullet list)

**Deliverable:** Audit document with findings

---

### Phase 2: Design Philosophy Document (45 min)

**Tasks:**
- [ ] Draft unified documentation philosophy
- [ ] Follow priority order: Clarity → Coherence → Structure → Brevity
- [ ] Keep ≤ 1 page (practice what we preach)
- [ ] Include:
  - The North Star principle
  - Core principles (priority order)
  - When principles conflict (decision rules)
  - Application (links to Guidelines, Methods, Templates)
- [ ] Validate against existing principles (no conflicts)

**Deliverable:** `Documentation_Guidelines/Documentation_Philosophy.md` (≤ 1 page)

**Location:** Should this be in Documentation_Guidelines/ or root level? (Decision needed)

---

### Phase 3: Update Guidelines Folder (30 min)

**Tasks:**
- [ ] Update `Documentation_Guidelines/Documentation_Length_Guidelines.md`
  - Add reference to Philosophy doc at top
  - Keep specific guidance (one-screen rule, word counts)
  - Remove redundant philosophy statements
- [ ] Update `Documentation_Guidelines/Format_Selection_Guide.md`
  - Add reference to Philosophy doc at top
  - Keep specific format guidance
  - Ensure alignment with philosophy
- [ ] Add cross-references between Guidelines files

**Deliverable:** Updated Guidelines files with clear hierarchy

---

### Phase 4: Update CLAUDE.md & README.md (15 min)

**Tasks:**
- [ ] Update CLAUDE.md Design Principles section
  - Add reference to Philosophy doc
  - Keep specific principles (Vendor Neutrality, RAG-First, etc.)
  - Frame as "applications" of core philosophy
- [ ] Update README.md Design Philosophy section
  - Add reference to Philosophy doc
  - Keep high-level philosophy
  - Link to Guidelines for details
- [ ] Ensure no conflicts between all three

**Deliverable:** Updated root-level docs

---

### Phase 5: Align RNA Project (30 min)

**Core Principle for RNA:** **Link Over Duplicate** - RNA should REFERENCE Systems_Thinking, not repeat it

**Tasks:**
- [ ] Read RNA/_Systems/_GUIDE/SYSTEM_DOCUMENTATION_GUIDE.md
- [ ] Read RNA/_Systems/_GUIDE/MAINTENANCE_GUIDE.md
- [ ] Identify any duplicated philosophy content (to remove)
- [ ] Add clear reference to Systems_Thinking/Documentation_Guidelines/Documentation_Philosophy.md
- [ ] RNA should explain **HOW to apply** the philosophy in RNA context
- [ ] RNA should NOT repeat **WHAT the philosophy is** (that's Systems_Thinking's job)
- [ ] Add pointer at top of RNA guides: "This follows principles from ~/Documents/Professional/__Projects/Systems_Thinking"
- [ ] Verify RNA practices align with philosophy (no conflicts)

**Deliverable:** Aligned RNA documentation guides (with references, not duplication)

---

### Phase 6: Validation & Meta-Learning (30 min)

**Tasks:**
- [ ] Verify all cross-references work (bidirectional)
- [ ] Check for conflicts or contradictions
- [ ] **Verify NO DUPLICATION between RNA and Systems_Thinking** (Link Over Duplicate principle)
- [ ] Test: Can someone new find the philosophy quickly?
- [ ] Test: Does the philosophy follow its own advice?
- [ ] Test: Can RNA user follow link to Systems_Thinking philosophy?
- [ ] Capture learnings as IM (see below)
- [ ] Update planning method docs if insights gained

**Deliverable:**
- Validation checklist (completed)
- IM capturing learnings
- Potential updates to Planning Format Alternatives

---

**Total Estimated Time:** ~3 hours

---

## 🧠 Meta-Learning Opportunities

### Questions to Answer During Execution:

**For Planning Methods:**
- [ ] Is "Project Plan (light)" a useful distinction from full Project Plan?
- [ ] Does "documentation alignment" as a task type need specific guidance?
- [ ] Should we have a "Consolidation" planning format?
- [ ] Did this planning format work well for this type of task?

**For Documentation Philosophy:**
- [ ] Did we actually follow "Clarity first, structure third, brevity fourth" while creating this plan?
- [ ] Is the hierarchy clear: Philosophy → Guidelines → Methods → Templates?
- [ ] Are cross-references working as intended?
- [ ] Is the Philosophy doc itself clear, coherent, and appropriately brief?

**For the System:**
- [ ] Does the Domain → Method Category → Template flow work for meta-tasks (improving the system itself)?
- [ ] Should we have a specific pattern for "align multiple systems"?
- [ ] What did we learn by using the system on itself (dogfooding)?

### Potential IMs to Create:

1. **Pattern: Documentation Consolidation**
   - 🟢 Pattern: Aligning fragmented documentation across systems
   - 🟡 Tension: Completeness vs Brevity when consolidating
   - 🔵 Lever: Hierarchy depth (how many levels?)
   - 🔴 Smell: Philosophy scattered across multiple files
   - 🟣 Revisit Trigger: When new documentation system added

2. **Pattern: Dogfooding (Using System on Itself)**
   - Applying your own frameworks to improve the frameworks
   - Meta-learning from the experience
   - Capturing insights to feed back into the system

---

## 🎯 Decision Points & Open Questions

### Decision 1: Where should Philosophy doc live?

**Option A:** `Documentation_Guidelines/Documentation_Philosophy.md`
- Pro: Grouped with other Guidelines
- Pro: Clear it's guidance, not system documentation
- Con: Guidelines folder might feel heavy

**Option B:** Root level `Documentation_Philosophy.md`
- Pro: More prominent, easier to find
- Pro: Clearly the "north star" document
- Con: Root level already has many files

**Recommendation:** Option A (Documentation_Guidelines/) - keeps things organized, and Guidelines already has the related docs

---

### Decision 2: How detailed should Philosophy doc be?

**Goal:** ≤ 1 page (following "brevity third")

**Must include:**
- The North Star principle ("Clarity first, then decide on structure")
- Core principles in priority order (Clarity → Coherence → Structure → Brevity)
- When principles conflict (decision rules)
- Application (links to Guidelines, Methods, Templates)

**Should NOT include:**
- Specific word counts (that's in Documentation_Length_Guidelines)
- Format selection guidance (that's in Format_Selection_Guide)
- Method details (that's in Format_Methods)

---

### Decision 3: How to handle RNA alignment?

**Core Constraint:** Must follow "Link Over Duplicate" principle - RNA should NOT repeat Systems_Thinking content

**Options:**
- ✅ **RNA directly references Systems_Thinking philosophy** (tighter coupling, no duplication)
  - Pro: Single source of truth
  - Pro: RNA stays focused on application, not philosophy definition
  - Pro: Updates to philosophy automatically apply to RNA
  - Con: Requires path to Systems_Thinking folder
- ⚠️ RNA summarizes philosophy with link back (looser coupling)
  - Pro: Some independence
  - Con: Creates duplication (violates Link Over Duplicate)
  - Con: Can drift out of sync
- ❌ RNA embeds philosophy principles (full independence)
  - Con: Complete duplication
  - Con: Will drift and conflict
  - Con: Violates core principle

**Decision:** RNA directly references with link

**Implementation:**
```markdown
# RNA/_Systems/_GUIDE/SYSTEM_DOCUMENTATION_GUIDE.md

## Documentation Philosophy

This guide follows the documentation principles from:
`~/Documents/Professional/__Projects/Systems_Thinking/Documentation_Guidelines/Documentation_Philosophy.md`

**TL;DR:** Clarity first, coherence second, structure third, brevity fourth.

See the full philosophy document for details. The sections below explain HOW to apply
these principles in the RNA system documentation context.
```

---

## 📊 Method Selection Rationale

### Domain: Planning
- ✅ Problem is clear (align 3 documentation systems)
- ✅ Goal is defined (single source of truth)
- ❌ Don't have structured plan yet

→ We're in **Planning** domain

### Method Category: Format Methods
- Need to structure documentation
- Choosing how to organize philosophy
- Consolidating existing content

→ Using **Format Methods**

### Planning Method: Project Plan (Light)

**Why not simpler (Task List)?**
- Multiple dependencies (can't update Guidelines before auditing)
- Need phase milestones
- Time-boxed approach prevents scope creep

**Why not more complex (RFC)?**
- Not proposing major architectural change
- No need for alternatives evaluation
- Not high-stakes decision (can iterate)

**Why "light" Project Plan?**
- Solo work (not coordinating team)
- Bounded scope (3 systems, known structure)
- Short duration (~3 hours)
- Don't need detailed Gantt charts or resource allocation

---

## ✅ Next Steps (When Ready to Execute)

**Immediate:**
1. Read this document to refresh context
2. Start Phase 1: Discovery & Audit
3. Use a separate work file for audit findings

**During Execution:**
- Keep this file as the master plan
- Create additional files for phase deliverables
- Update checkboxes as you complete tasks
- Note any deviations from plan

**After Completion:**
- Mark all checkboxes complete
- Create IM(s) from learnings
- Update Templates or Planning Format Alternatives if insights gained
- Move successful patterns to Documentation domain

---

## 📚 References

**Systems_Thinking Files:**
- [Documentation_Guidelines/Documentation_Length_Guidelines.md](../Documentation_Guidelines/Documentation_Length_Guidelines.md)
- [Documentation_Guidelines/Format_Selection_Guide.md](../Documentation_Guidelines/Format_Selection_Guide.md)
- [CLAUDE.md](../CLAUDE.md)
- [README.md](../README.md)
- [Method_Categories/Format_Methods.md](../Method_Categories/Format_Methods.md)

**RNA Project:**
- `~/Repo/RNA/_Systems/_GUIDE/SYSTEM_DOCUMENTATION_GUIDE.md`
- `~/Repo/RNA/_Systems/_GUIDE/MAINTENANCE_GUIDE.md`

**Planning Method Reference:**
- [Planning Format Alternatives](../_Reference/Planning Format Alternatives.md)
- [Format Methods](../Method_Categories/Format_Methods.md)

---

**Last Updated:** 2026-03-06
**Next Action:** Begin Phase 1 (Discovery & Audit) when ready
