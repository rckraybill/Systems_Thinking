# Reorganization Plan - Theory vs Reference Split

**Date**: 2026-03-09
**Goal**: Remove tension, create coherence, fix frontmatter

---

## Proposed Structure

### `_Theory/` (New Folder - Fundamental to Process)

**Definition**: Core concepts integral to the cognitive operating system. If removed, the system doesn't work.

**Contents** (move from `_Reference/`):
1. ✅ **Core_10_Frameworks.md** - Essential frameworks to master
2. ✅ **Domain_Theories_and_Frameworks.md** - Complete framework library
3. ✅ **Problem_Pattern_Taxonomy.md** - Problem recognition system
4. ✅ **Decision_Lenses.md** - Core cognitive tool (🟢🟡🔵🔴🟣)
5. ✅ **Cross_Cutting_Considerations.md** - CCCs framework
6. ✅ **Atomic_Task_Theory.md** - Core decomposition theory
7. ✅ **Thinking_Modes.md** - Core thinking vocabulary
8. ✅ **Lexicon.md** (rename from "Lexicon - Terminology Guide") - Core terminology
9. ✅ **Starting_Workflow.md** (rename from "Starting Workflow - Problem to Execution") - Core workflow

**Total**: 9 foundational theory files

---

### `_Reference/` (Supporting Material - Not Core)

**Definition**: Useful reference material, alternatives, cheat sheets. Helpful but not required for the system to function.

**Keep here**:
1. ✅ **Empirical_vs_Heuristic.md** - Good conceptual reference
2. ✅ **Documentation_Frameworks.md** - Reference for doc approaches
3. ✅ **Method_Alternatives.md** - Alternative approaches reference
4. ✅ **Planning_Format_Alternatives.md** - Planning format reference
5. ✅ **Quick_Reference_Pattern_Matching.md** - Cheat sheet
6. ✅ **Generic_System.canvas** - Reference diagram

**Move to `_Archive/` or delete**:
- ❓ **Meta-Framework Build Tree.md** - Build planning doc (outdated?)
- ❓ **Boilerplate Prompts - Core 10.md** - Could move to Templates/ or _Work/

**Total**: 6 reference files (+ 2 to evaluate)

---

### `_Work/` (Temporary, Ephemeral)

**Definition**: Active work, drafts, notes, analysis. Not permanent.

**Current good examples**:
- Template_Mapping_Analysis.md
- Template_Creation_Summary.md
- Folder_Coherence_Analysis_and_Updates.md
- 01_Reorganization_Plan.md (this file)

---

## Frontmatter Fixes

### Issues Found

1. **Invalid `links:` syntax**: Using `[[Link]]` instead of plain strings
   - ❌ `links: [[Problem Pattern Taxonomy]], [[Core 10]]`
   - ✅ `links: Problem_Pattern_Taxonomy, Core_10_Frameworks`

2. **Tags with special characters**:
   - Some use `#framework`, others use `#meta-framework` (hyphen is OK in some YAML parsers but inconsistent)
   - Better: `#meta_framework` or `#metaframework`

3. **Missing frontmatter**: Some files have no YAML at all

4. **Inconsistent fields**:
   - Some use `type:`, `tags:`, `links:`, `created:`
   - Some use `purpose:`
   - Need to standardize

### Standard Frontmatter Format

#### For Theory Files:
```yaml
---
type: Theory
tags: tag1, tag2, tag3
related: File_Name_1, File_Name_2
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

#### For Reference Files:
```yaml
---
type: Reference
tags: tag1, tag2, tag3
related: File_Name_1, File_Name_2
created: YYYY-MM-DD
---
```

#### For Templates:
```yaml
---
type: Template
domain: Domain_Name
pattern: Problem pattern description
framework: Framework_Name
method_category: Category_Name
context: Context1, Context2
tags: tag1, tag2, tag3
---
```

### Tag Naming Conventions

**Use underscores, not hyphens or spaces**:
- ✅ `cognitive_tools`, `problem_solving`, `meta_framework`
- ❌ `cognitive-tools`, `problem solving`, `meta framework`

**No special characters**:
- ✅ `core10`, `mcda`, `jtbd`
- ❌ `core-10`, `m.c.d.a.`, `j:t:b:d`

---

## File Renaming

**Principle**: Use underscores for spaces, no special characters

### Theory Files (rename):
- `Atomic Task Theory.md` → `Atomic_Task_Theory.md`
- `Core 10 Frameworks.md` → `Core_10_Frameworks.md`
- `Domain Theories and Frameworks.md` → `Domain_Theories_and_Frameworks.md`
- `Decision Lenses.md` → `Decision_Lenses.md` ✓ (already good)
- `Cross_Cutting_Considerations.md` → ✓ (already good)
- `Thinking_Modes.md` → ✓ (already good)
- `Lexicon - Terminology Guide.md` → `Lexicon.md`
- `Problem Pattern Taxonomy.md` → `Problem_Pattern_Taxonomy.md`
- `Starting Workflow - Problem to Execution.md` → `Starting_Workflow.md`

### Reference Files (rename):
- `Empirical vs Heuristic.md` → `Empirical_vs_Heuristic.md`
- `Documentation Frameworks.md` → `Documentation_Frameworks.md`
- `Method Alternatives.md` → `Method_Alternatives.md`
- `Planning Format Alternatives.md` → `Planning_Format_Alternatives.md`
- `Quick Reference - Pattern Matching.md` → `Quick_Reference.md`
- `Meta-Framework Build Tree.md` → Evaluate (move to _Archive?)
- `Boilerplate Prompts - Core 10.md` → Evaluate (move to Templates or _Work?)
- `Generic System.canvas` → ✓ (already good)

---

## Execution Plan

### Phase 1: Create Structure
1. [x] Create `_Theory/` folder
2. [ ] Move files from `_Reference/` to `_Theory/` (9 files)
3. [ ] Rename files (use git mv to preserve history)

### Phase 2: Fix Frontmatter
1. [ ] Update all `_Theory/` file frontmatter
2. [ ] Update all `_Reference/` file frontmatter
3. [ ] Verify all Templates/ frontmatter is correct

### Phase 3: Update Links
1. [ ] Update CLAUDE.md references to new paths
2. [ ] Update README.md references
3. [ ] Update Templates/ internal links
4. [ ] Update Method_Categories/ references
5. [ ] Update Contexts/ references

### Phase 4: Validate
1. [ ] Check all files have valid frontmatter
2. [ ] Check no broken links
3. [ ] Test that agents can read the structure

---

## Migration Checklist

### Theory Files to Move:
- [ ] Atomic_Task_Theory.md
- [ ] Core_10_Frameworks.md
- [ ] Domain_Theories_and_Frameworks.md
- [ ] Problem_Pattern_Taxonomy.md
- [ ] Decision_Lenses.md
- [ ] Cross_Cutting_Considerations.md
- [ ] Thinking_Modes.md
- [ ] Lexicon.md
- [ ] Starting_Workflow.md

### Files to Archive or Relocate:
- [ ] Meta-Framework Build Tree.md → Decision: Archive or keep?
- [ ] Boilerplate Prompts - Core 10.md → Decision: Move to Templates/?

---

## Expected Outcome

**After reorganization**:

```
Systems_Thinking/
├── _Theory/              ← 9 fundamental files (NEW)
│   ├── Atomic_Task_Theory.md
│   ├── Core_10_Frameworks.md
│   ├── Cross_Cutting_Considerations.md
│   ├── Decision_Lenses.md
│   ├── Domain_Theories_and_Frameworks.md
│   ├── Lexicon.md
│   ├── Problem_Pattern_Taxonomy.md
│   ├── Starting_Workflow.md
│   └── Thinking_Modes.md
├── _Reference/           ← 6 reference files (cleaned)
│   ├── Documentation_Frameworks.md
│   ├── Empirical_vs_Heuristic.md
│   ├── Generic_System.canvas
│   ├── Method_Alternatives.md
│   ├── Planning_Format_Alternatives.md
│   └── Quick_Reference.md
├── _Work/                ← Temporary work
├── Templates/            ← 16 templates with clean frontmatter
├── Method_Categories/    ← 8 method category docs
├── Contexts/             ← 4 context docs
├── Documentation_Guidelines/ ← Doc standards
└── _Archive/             ← Old/deprecated material
```

**Clarity achieved**:
- ✅ Clear separation: Theory (core) vs Reference (supporting)
- ✅ Consistent frontmatter across all files
- ✅ No broken links using `[[]]` in YAML
- ✅ Underscored filenames (no spaces)
- ✅ Valid tags (no special characters)
- ✅ Clean, navigable structure for agents
