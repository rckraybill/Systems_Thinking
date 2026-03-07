# Folder Reorganization Proposal

## Current Problem
All 16 files mixed together in `_High_Level/` - hard to navigate

---

## Proposed Structure

```
Systems_Thinking/
│
├─ 📖 START_HERE.md ← New: Entry point for new users
│
├─ 🎯 Layer_0_Foundation/
│  ├─ Lexicon - Terminology Guide.md
│  ├─ Core 10 Frameworks.md
│  ├─ Boilerplate Prompts - Core 10.md
│  ├─ Problem Pattern Taxonomy.md
│  ├─ Quick Reference - Pattern Matching.md
│  └─ Starting Workflow - Problem to Execution.md
│
├─ 📚 Layer_0_Reference/
│  ├─ Domain Theories and Frameworks.md
│  ├─ Method Alternatives.md
│  ├─ Future Domains - Backlog.md
│  └─ _Meta-Framework for Cognitive Offloading.md
│
├─ 🛠️ Layer_1_Skills/
│  ├─ Skills_Inventory.md ← New: List of all skills + usage
│  ├─ PR Review - Method Selection.md
│  ├─ Claude Code - Skills vs Commands vs Agents.md
│  └─ → See .claude/commands/ for actual skill files
│
├─ 🔄 Meta/
│  ├─ Meta-Framework Build Tree.md
│  ├─ Meta-Framework Build Tree.canvas
│  ├─ Method Feedback Log.md
│  └─ Framework Integration - 2026-02-27.md
│
├─ .claude/
│  └─ commands/
│     ├─ map-system.md
│     ├─ consolidate-work.md
│     ├─ decision-matrix.md
│     ├─ review-unfamiliar-pr.md
│     ├─ build-skill.md
│     └─ validate-skill.md
│
├─ _Generic_Theory/ ← Existing
├─ _Systems/ ← Existing
├─ _Work/ ← Existing
└─ Atomic Task Theory.md ← Move to Layer_0_Foundation?
```

---

## Rationale

### Layer_0_Foundation/
**"Read these first"** - Essential docs for using the framework
- Core 10, Lexicon, Problem Taxonomy, Quick Ref, Starting Workflow

### Layer_0_Reference/
**"Look these up when needed"** - Deep reference material
- Domain Theories (50+ frameworks), Method Alternatives, Backlog

### Layer_1_Skills/
**"What skills exist and how to use them"** - Skill documentation
- Inventory, method selection, tool clarification
- Points to `.claude/commands/` for actual skills

### Meta/
**"About the framework itself"** - Meta-docs
- Build tree, feedback log, integration notes

---

## Alternative (Simpler)

```
Systems_Thinking/
│
├─ START_HERE.md ← Entry point
│
├─ _Framework/ ← All framework docs
│  ├─ 0_Foundation/
│  │  ├─ Lexicon.md
│  │  ├─ Core 10 Frameworks.md
│  │  └─ ...
│  ├─ 1_Skills/
│  │  └─ Skills_Inventory.md
│  ├─ Reference/
│  │  ├─ Domain Theories.md
│  │  └─ Method Alternatives.md
│  └─ Meta/
│     ├─ Build Tree.md
│     └─ Feedback Log.md
│
├─ .claude/commands/ ← Skills
├─ _Generic_Theory/ ← Knowledge IMs
├─ _Systems/ ← System-specific
└─ _Work/ ← Active work
```

---

## What Gets Moved Where?

### Layer_0_Foundation/ (6 files)
- Lexicon - Terminology Guide.md
- Core 10 Frameworks.md
- Boilerplate Prompts - Core 10.md
- Problem Pattern Taxonomy.md
- Quick Reference - Pattern Matching.md
- Starting Workflow - Problem to Execution.md

### Layer_0_Reference/ (4 files)
- Domain Theories and Frameworks.md
- Method Alternatives.md
- Future Domains - Backlog.md
- _Meta-Framework for Cognitive Offloading.md

### Layer_1_Skills/ (3 files)
- PR Review - Method Selection.md
- Claude Code - Skills vs Commands vs Agents.md
- Skills_Inventory.md (NEW - to be created)

### Meta/ (4 files)
- Meta-Framework Build Tree.md
- Meta-Framework Build Tree.canvas
- Method Feedback Log.md
- Framework Integration - 2026-02-27.md

### Root Level (NEW)
- START_HERE.md (NEW - entry point)

---

## Questions for You

1. **Which structure?**
   - Option A: Layer_0_Foundation/, Layer_0_Reference/, Layer_1_Skills/, Meta/
   - Option B: _Framework/ with subfolders
   - Option C: Keep flat but rename files with prefixes (0_, 1_, Meta_)

2. **What about old files?**
   - Move to _Archive/?
   - Delete?
   - Keep in place?

3. **START_HERE.md?**
   - Create entry point doc?
   - Or just point to Lexicon?

4. **Atomic Task Theory.md?**
   - Currently in root
   - Move to Layer_0_Reference/?
   - Move to _Generic_Theory/?

---

## Impact of Reorganization

**Pros:**
- Clear navigation by layer
- Easy to find "what do I read first?"
- Separates daily-use from reference
- Cleaner structure

**Cons:**
- All internal links will break (need to update)
- Canvas file paths will break (need to fix)
- Some overhead to reorganize

**Estimated time:** 30-60 minutes to move + update links

---

## Recommendation

**Option B (Simpler):** Create `_Framework/` subfolder:
```
_Framework/
├─ 0_Foundation/ (daily use)
├─ 1_Skills/ (skill docs)
├─ Reference/ (look up when needed)
└─ Meta/ (about the framework)
```

**Why:**
- Cleaner than flat structure
- Clear hierarchy
- Easy to navigate
- Framework docs separated from work (_Work/, _Systems/, etc.)

**Then add:** `START_HERE.md` in root pointing to Lexicon → Core 10 → Quick Ref
