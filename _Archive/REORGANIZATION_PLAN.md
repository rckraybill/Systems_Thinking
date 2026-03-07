# Systems Thinking - Reorganization Plan

**Date**: 2026-03-03
**Purpose**: Clean up folder structure to align with 4 Domains + 5 Method Categories model

---

## 🎯 New Structure

```
Systems_Thinking/
├── README.md (Overview - how to navigate)
├── CLAUDE.md (Claude Code instructions)
├── BUILD_PLAN.md (Layered build document)
│
├── Domains/ (NEW - 4 lifecycle phases)
│   ├── 01_Ideation.md
│   ├── 02_Planning.md
│   ├── 03_Work.md
│   └── 04_Documentation.md
│
├── Method_Categories/ (NEW - 5 cross-cutting methods)
│   ├── Research_Methods.md
│   ├── Structuring_Methods.md
│   ├── Decision_Methods.md
│   ├── Format_Methods.md
│   └── Execution_Methods.md
│
├── _Reference/ (existing theory docs - comprehensive)
│   ├── Problem_Pattern_Taxonomy.md
│   ├── Domain_Theories_and_Frameworks.md
│   ├── Method_Alternatives.md
│   ├── Planning_Format_Alternatives.md
│   ├── Core_10_Frameworks.md
│   ├── Boilerplate_Prompts_Core_10.md
│   ├── Lexicon.md
│   ├── Quick_Reference.md
│   ├── Starting_Workflow.md
│   └── (other reference docs)
│
├── Templates/ (execution-ready templates)
│   ├── README.md
│   └── 01-10 templates
│
├── .claude/ (skills and commands)
│   └── commands/
│       ├── evaluate-planning-options.md
│       ├── start-problem.md
│       └── (other skills)
│
└── _Archive/ (OLD - keep for reference, not active)
    ├── Architecture.md
    ├── Business Drivers.md
    ├── Tradeoffs.md
    ├── (other old docs)
```

---

## 📋 File Movements

### Move to _Reference/

| Current Location | New Location | Reason |
|------------------|--------------|--------|
| _High_Level/Problem Pattern Taxonomy.md | _Reference/Problem_Pattern_Taxonomy.md | Core reference |
| _High_Level/Domain Theories and Frameworks.md | _Reference/Domain_Theories_and_Frameworks.md | Core reference |
| _High_Level/Method Alternatives.md | _Reference/Method_Alternatives.md | Core reference |
| _High_Level/Planning Format Alternatives.md | _Reference/Planning_Format_Alternatives.md | Core reference |
| _High_Level/Core 10 Frameworks.md | _Reference/Core_10_Frameworks.md | Core reference |
| _High_Level/Boilerplate Prompts - Core 10.md | _Reference/Boilerplate_Prompts_Core_10.md | Core reference |
| _High_Level/Lexicon - Terminology Guide.md | _Reference/Lexicon.md | Core reference |
| _High_Level/Quick Reference - Pattern Matching.md | _Reference/Quick_Reference.md | Core reference |
| _High_Level/Starting Workflow - Problem to Execution.md | _Reference/Starting_Workflow.md | Core reference |
| Decision Lenses.md | _Reference/Decision_Lenses.md | Core theory |
| Cross-cutting Considerations.md | _Reference/Cross_Cutting_Considerations.md | Core theory |
| Atomic Task Theory.md | _Reference/Atomic_Task_Theory.md | Core theory |
| Documentation Frameworks.md | _Reference/Documentation_Frameworks.md | Core theory |

### Move to _Archive/

| Current Location | New Location | Reason |
|------------------|--------------|--------|
| Architecture.md | _Archive/Architecture.md | Old content |
| Business Drivers.md | _Archive/Business_Drivers.md | Old content |
| Tradeoffs.md | _Archive/Tradeoffs.md | Old content |
| Conversation w ChatGPT.md | _Archive/Conversation_w_ChatGPT.md | Old exploration |
| Commands, Skills, Agents.md | _Archive/Commands_Skills_Agents.md | Superseded |
| Documentation Patterns.md | _Archive/Documentation_Patterns.md | Old content |
| Example Workflow.md | _Archive/Example_Workflow.md | Superseded |
| Further Research.md | _Archive/Further_Research.md | Old notes |
| HANDOFF.md | _Archive/HANDOFF.md | Old handoff |
| Information Seeking Behaviors.md | _Archive/Information_Seeking_Behaviors.md | Old notes |
| Intermediate Packet Example.md | _Archive/Intermediate_Packet_Example.md | Superseded |
| RAG Process Smells.md | _Archive/RAG_Process_Smells.md | Old content |
| Starter RAG Folder Structure.md | _Archive/Starter_RAG_Folder_Structure.md | Old content |
| Strategy for RAG.md | _Archive/Strategy_for_RAG.md | Old content |
| _Future_Improvments.md | _Archive/_Future_Improvments.md | Old notes |
| _High_Level/Framework Integration - 2026-02-27.md | _Archive/Framework_Integration.md | Old planning |
| _High_Level/Future Domains - Backlog.md | _Archive/Future_Domains_Backlog.md | Superseded |
| _High_Level/Method Feedback Log.md | _Archive/Method_Feedback_Log.md | Old log |
| _High_Level/PR Review - Method Selection.md | _Archive/PR_Review_Method_Selection.md | Specific use case |
| _High_Level/REORGANIZATION_PROPOSAL.md | _Archive/REORGANIZATION_PROPOSAL_OLD.md | Old proposal |
| _High_Level/_Meta-Framework for Cognitive Offloading.md | _Archive/Meta_Framework_Old.md | Superseded |
| _High_Level/Implementation Plan - Cognitive OS.md | _Archive/Implementation_Plan_Old.md | Superseded |
| _High_Level/Claude Code - Skills vs Commands vs Agents.md | _Archive/Claude_Code_Skills.md | Old notes |

### Keep at Root

| File | Reason |
|------|--------|
| CLAUDE.md | Active instructions for Claude Code |
| Templates/ | Active templates folder |
| .claude/ | Active skills/commands |
| _Work/ | Active work folder |

### Create New

| File | Purpose |
|------|---------|
| README.md | Navigation guide for new structure |
| BUILD_PLAN.md | Layered build document (what to build when) |
| Domains/01_Ideation.md | Domain: Ideation phase |
| Domains/02_Planning.md | Domain: Planning phase |
| Domains/03_Work.md | Domain: Work phase |
| Domains/04_Documentation.md | Domain: Documentation phase |
| Method_Categories/Research_Methods.md | Methods: Research & discovery |
| Method_Categories/Structuring_Methods.md | Methods: MECE, decomposition |
| Method_Categories/Decision_Methods.md | Methods: Decision making |
| Method_Categories/Format_Methods.md | Methods: Planning/doc formats |
| Method_Categories/Execution_Methods.md | Methods: Ralph, etc. |

---

## 🚀 Execution Steps

### Phase 1: Create New Folders
```bash
mkdir -p Domains
mkdir -p Method_Categories
mkdir -p _Reference
mkdir -p _Archive
```

### Phase 2: Move to _Reference
```bash
mv _High_Level/*.md _Reference/
# Then move specific files back out as needed
```

### Phase 3: Move to _Archive
```bash
mv Architecture.md _Archive/
mv "Business Drivers.md" _Archive/
# ... etc
```

### Phase 4: Create New Files
- Create README.md
- Create BUILD_PLAN.md
- Create 4 Domain docs
- Create 5 Method Category docs

### Phase 5: Update Links
- Update CLAUDE.md to reference new structure
- Update skills in .claude/commands/ to reference new paths
- Update any internal links in moved files

---

## ✅ Validation

After reorganization:
- [ ] All files accounted for (nothing lost)
- [ ] _Reference/ contains core theory docs
- [ ] _Archive/ contains old/superseded content
- [ ] Domains/ has 4 files
- [ ] Method_Categories/ has 5 files
- [ ] README.md explains navigation
- [ ] BUILD_PLAN.md shows layered approach
- [ ] CLAUDE.md updated with new structure
- [ ] Skills reference correct paths

---

## 📝 Notes

**Why this structure?**
- **Domains/** = Lifecycle navigation (when am I in this phase?)
- **Method_Categories/** = Tool selection (what method should I use?)
- **_Reference/** = Deep theory (comprehensive details)
- **_Archive/** = Historical context (kept but not active)

**Progressive disclosure:**
1. Start with README (high-level map)
2. Pick Domain (where are you in lifecycle?)
3. Find Method Category (what tool?)
4. Dive into _Reference/ if needed (deep theory)

**Maintenance:**
- Active work happens in Domains/ and Method_Categories/
- _Reference/ changes rarely (theory is stable)
- _Archive/ is read-only (historical reference)
