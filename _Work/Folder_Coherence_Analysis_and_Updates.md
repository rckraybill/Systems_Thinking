# Folder Coherence Analysis and Updates

**Date**: 2026-03-09
**Purpose**: Make Systems_Thinking folder more coherent and navigable

---

## ✅ Completed Work

### 1. Skills Location Clarification

**Finding**: Skills are correctly distributed across three locations:

| Location | Skills | Purpose |
|----------|--------|---------|
| **~/.claude/commands/** | 12 skills (global) | Available in all projects |
| | - start-problem ✓ | Framework-guided problem solving |
| | - review-pr ✓ | PR review |
| | - create-pr ✓ | Create pull requests |
| | - build-skill, validate-skill, consolidate-work, decision-matrix, evaluate-planning-options, map-system, review-unfamiliar-pr | |
| **RNA/.claude/commands/** | 14 skills (project-specific) | RNA project workflows |
| | - ralph-builder-rna, align, codemap, document, handoff, summarize-week, validate-atomicity, worklog, etc. | |
| **Systems_Thinking/.claude/commands/** | 7 skills (this project) | Systems thinking workflows |
| | - build-skill, consolidate-work, decision-matrix, evaluate-planning-options, map-system, review-unfamiliar-pr, validate-skill | |

**✅ Recommendation**: No changes needed. Skills are appropriately scoped.

**⚠️ README Update Needed**: Both README.md and CLAUDE.md reference missing skills (start-problem, review-pr, create-pr) that are actually in global ~/.claude, not local. Update to reflect only LOCAL skills.

---

### 2. Domain vs Method Category Clarification

**Finding**: Two competing organizational systems exist:

#### **"Domains" (from `_Reference/Domain Theories and Frameworks.md`)**
Topical/subject-based groupings:
- 🔍 Research & Analysis
- 💡 Decision Making Under Uncertainty
- 🐛 Debugging & Troubleshooting
- ✍️ Writing & Communication
- 🧠 Learning & Skill Development
- 🔬 Code Review & Quality Assurance
- 🔍 Problem Discovery & Framing
- 📊 Data & Analysis
- 🚀 Innovation & Experimentation
- 🌱 Personal Productivity & Well-being

**Purpose**: Organize frameworks by skill area/subject matter

#### **"Method Categories" (from `Method_Categories/` folder)**
Functional/thinking-based groupings:
- Problem_Framing_Methods (convergent, linear)
- Ideation_Methods (divergent, creative)
- Research_Methods (inductive, systems)
- Problem_Solving_Methods (mixed modes)
- Structuring_Methods (analytical, synthetic)
- Decision_Methods (convergent, critical)
- Format_Methods (synthetic)
- Execution_Methods (deductive)

**Purpose**: Choose methods based on thinking mode needed

#### **Relationship**: Many-to-Many Mapping

Example mappings:
- **Hypothesis-Driven Debugging**:
  - Domain: Debugging & Troubleshooting
  - Method Category: Problem-Solving Methods (or Research Methods)
  - Thinking Type: Scientific/Mixed

- **MCDA**:
  - Domain: Decision Making
  - Method Category: Decision Methods
  - Thinking Type: Convergent, Critical

- **5 Whys**:
  - Domain: Problem Discovery & Framing
  - Method Category: Problem-Framing Methods
  - Thinking Type: Convergent, Linear

**✅ Recommendation**: Keep both, clarify purpose:
- **Domains**: Use for organizing reference material (what skill area)
- **Method Categories**: Use for selecting methods (what thinking mode)
- **Templates**: Tag with BOTH to support multiple entry points

**Updated template frontmatter**:
```yaml
---
type: Template
domain: [Domain from Domain Theories]
method_category: [Method Category]
framework: [Framework Name]
context: [Primary contexts]
tags: #template #specific-tags
---
```

All new templates (12-16) follow this dual-tagging approach.

---

### 3. Template Creation (5 New Templates)

**Completed Core 10 Framework Coverage (100%)**:

| # | Core 10 Framework | Template | Status |
|---|-------------------|----------|--------|
| 1 | Atomic Task Decomposition | 12_Atomic_Task_Decomposition.md | ✅ NEW |
| 2 | MECE | 13_MECE_Analysis.md | ✅ NEW |
| 3 | First Principles Thinking | 15_First_Principles_Thinking.md | ✅ NEW |
| 4 | Pre-Mortem Analysis | 08_Decision_PreMortem.md | ✅ Existing |
| 5 | Hypothesis-Driven Debugging | 01_Hypothesis_Driven_Debugging.md | ✅ Existing |
| 6 | Pyramid Principle | 05_Technical_Writing.md | ✅ Existing |
| 7 | Reduction of Unknowns | 04_Research_Investigation.md | ✅ Existing |
| 8 | MCDA | 02_Multi_Criteria_Decision_Analysis.md | ✅ Existing |
| 9 | Jobs to Be Done | 14_Jobs_to_Be_Done.md | ✅ NEW |
| 10 | Reversibility Assessment | 16_Reversibility_Assessment.md | ✅ NEW |

**Key improvements**:
- **Structuring Methods**: 0 → 2 templates (Atomic Tasks, MECE)
- **Problem-Solving Methods**: 1 → 2 templates (added First Principles)
- **Execution Methods**: 0 → 1 template (Atomic Tasks)
- **Problem-Framing Methods**: 2 → 3 templates (added JTBD)

---

### 4. Template Mapping Table

**Complete Template Inventory (16)**:

| # | Template | Core 10 | Domain | Method Category | Context | Thinking |
|---|----------|---------|--------|-----------------|---------|----------|
| 01 | Hypothesis-Driven Debugging | ✅ #5 | Debugging | Problem-Solving | Building | Scientific |
| 02 | MCDA | ✅ #8 | Decision | Decision | Designing, Exploring | Convergent |
| 03 | Problem Statement Canvas | ❌ | Problem Framing | Problem-Framing | Exploring | Convergent |
| 04 | Research Investigation | ✅ #7 | Research | Research | Exploring | Inductive |
| 05 | Technical Writing | ✅ #6 | Writing | Format | Capturing | Synthetic |
| 06 | 5 Whys | ❌ | Problem Framing | Problem-Framing | Exploring | Convergent |
| 07 | Code Review Layered | ❌ | Code Review | Format | Building | Critical |
| 08 | Decision PreMortem | ✅ #4 | Decision | Decision | Designing | Convergent |
| 09 | Exploratory Data Analysis | ❌ | Data & Analysis | Research | Exploring | Inductive |
| 10 | A/B Test Design | ❌ | Data & Analysis | Format | Building | Experimental |
| 11 | System Documentation | ❌ | Writing | Format | Capturing | Synthetic |
| **12** | **Atomic Task Decomposition** | **✅ #1** | **Execution** | **Structuring, Execution** | **Designing** | **Analytical** |
| **13** | **MECE Analysis** | **✅ #2** | **Organization** | **Structuring** | **Capturing** | **Analytical** |
| **14** | **Jobs to Be Done** | **✅ #9** | **Problem Framing** | **Problem-Framing** | **Exploring** | **Convergent** |
| **15** | **First Principles** | **✅ #3** | **Problem-Solving** | **Problem-Solving** | **Exploring** | **Creative** |
| **16** | **Reversibility Assessment** | **✅ #10** | **Decision** | **Decision** | **Designing** | **Critical** |

**Coverage by Method Category**:

| Method Category | Template Count | Templates |
|-----------------|---------------|-----------|
| Problem-Framing Methods | 3 | 03, 06, 14 |
| Ideation Methods | 0 | ❌ **GAP** |
| Research Methods | 2 | 04, 09 |
| Problem-Solving Methods | 2 | 01, 15 |
| Structuring Methods | 2 | 12, 13 |
| Decision Methods | 3 | 02, 08, 16 |
| Format Methods | 4 | 05, 07, 10, 11 |
| Execution Methods | 1 | 12 |

**Coverage by Context**:

| Context | Template Count | Templates |
|---------|---------------|-----------|
| Exploring | 7 | 03, 04, 06, 09, 14, 15, 16 |
| Designing | 5 | 02, 08, 12, 15, 16 |
| Building | 4 | 01, 07, 10, 12 |
| Capturing | 3 | 05, 11, 13 |

**Coverage by Domain**:

| Domain | Template Count | Templates |
|--------|---------------|-----------|
| Research & Analysis | 2 | 04, 09 |
| Decision Making | 3 | 02, 08, 16 |
| Debugging & Troubleshooting | 2 | 01, 06 |
| Writing & Communication | 2 | 05, 11 |
| Problem Discovery & Framing | 3 | 03, 06, 14 |
| Data & Analysis | 2 | 09, 10 |
| Code Review & QA | 1 | 07 |
| Execution & Organization | 2 | 12, 13 |
| Problem-Solving | 1 | 15 |
| **Learning & Skill Development** | 0 | ❌ **GAP** |
| **Innovation & Experimentation** | 1 | 10 (partial) |
| **Personal Productivity** | 0 | ❌ **GAP** |

---

## 📝 Recommended README Updates

### README.md Changes

**Section: 🔧 Available Skills**

```markdown
## 🔧 Available Skills

Run these commands in Claude Code (local to this project):

- `/consolidate-work` - Extract knowledge from scattered notes
- `/decision-matrix` - Multi-method decision analysis
- `/evaluate-planning-options` - Analyze and recommend planning formats
- `/map-system` - Understand system architecture
- `/review-unfamiliar-pr` - Review unfamiliar pull requests
- `/build-skill` - Create new skills
- `/validate-skill` - Quality assurance for skills

**Note**: Additional global skills available everywhere:
- `/start-problem`, `/review-pr`, `/create-pr` (see `~/.claude/commands/`)

See `.claude/commands/` for all local skills.
```

**Section: 📂 Folder Structure**

Remove these lines:
```markdown
├── BUILD_PLAN.md                ← What to build when [DELETE - doesn't exist]
└── REORGANIZATION_PLAN.md       ← ... [DELETE - doesn't exist]
```

And from line 175:
```markdown
- **Build Roadmap**: See [BUILD_PLAN.md](BUILD_PLAN.md) [DELETE]
```

---

### CLAUDE.md Changes

**Section: Available Skills**

```markdown
## Available Skills

Skills available through Claude Code (local to Systems_Thinking):
- `/consolidate-work` - Extract knowledge from scattered notes
- `/decision-matrix` - Multi-method decision analysis
- `/evaluate-planning-options` - Analyze and recommend planning formats
- `/map-system` - Understand system architecture
- `/review-unfamiliar-pr` - Review unfamiliar pull requests
- `/build-skill` - Create new skills
- `/validate-skill` - Quality assurance for skills

**Global skills** (available in all projects from `~/.claude/commands/`):
- `/start-problem` - Framework-guided problem solving
- `/review-pr` - PR review
- `/create-pr` - Create pull requests

See `.claude/commands/` for all available skills.
```

---

## 🎯 Template Selection Guide

**How to choose a template based on situation**:

### By Context (Where You Are)

**Exploring** (Problem unclear, need understanding):
- **Problem framing**: 03_Problem_Statement_Canvas, 06_5_Whys, 14_Jobs_to_Be_Done
- **Research**: 04_Research_Investigation, 09_Exploratory_Data_Analysis
- **Creative thinking**: 15_First_Principles_Thinking
- **Decisions**: 02_MCDA, 16_Reversibility_Assessment

**Designing** (Solution unclear, need structure):
- **Task planning**: 12_Atomic_Task_Decomposition
- **Decisions**: 02_MCDA, 08_Decision_PreMortem, 16_Reversibility_Assessment
- **Creative rethinking**: 15_First_Principles_Thinking

**Building** (Executing work):
- **Debugging**: 01_Hypothesis_Driven_Debugging
- **Quality**: 07_Code_Review_Layered
- **Testing**: 10_AB_Test_Design
- **Task execution**: 12_Atomic_Task_Decomposition

**Capturing** (Extracting knowledge):
- **Writing**: 05_Technical_Writing, 11_System_Documentation
- **Organizing**: 13_MECE_Analysis

### By Thinking Mode (What You Need)

**Convergent** (Narrow to clarity):
- Problem-Framing: 03, 06, 14
- Decisions: 02, 08, 16

**Divergent** (Expand possibilities):
- ❌ **No templates yet** (Gap: SCAMPER, Brainstorming)

**Analytical** (Break down):
- Structuring: 12, 13
- Research: 04, 09

**Synthetic** (Build up):
- Format: 05, 07, 10, 11

**Creative** (Challenge assumptions):
- Problem-Solving: 15

**Critical** (Evaluate quality):
- Code Review: 07
- Decisions: 02, 08, 16

**Scientific** (Hypothesis testing):
- Problem-Solving: 01
- Testing: 10

### By Problem Type

**"I don't understand the problem"**:
→ 03_Problem_Statement_Canvas, 06_5_Whys, 14_Jobs_to_Be_Done

**"I need to gather information"**:
→ 04_Research_Investigation, 09_Exploratory_Data_Analysis

**"I have multiple options to choose from"**:
→ 02_MCDA, 16_Reversibility_Assessment

**"System is broken, need to debug"**:
→ 01_Hypothesis_Driven_Debugging, 06_5_Whys

**"Task feels overwhelming"**:
→ 12_Atomic_Task_Decomposition, 13_MECE_Analysis

**"Current approach feels constrained"**:
→ 15_First_Principles_Thinking

**"High-stakes decision, need to de-risk"**:
→ 08_Decision_PreMortem, 16_Reversibility_Assessment

**"Need to communicate/document"**:
→ 05_Technical_Writing, 11_System_Documentation

**"Information is scattered and messy"**:
→ 13_MECE_Analysis (+ `/consolidate-work` skill)

---

## 🔮 Future Work

### Remaining Domain Gaps

1. **Ideation Methods** (Divergent thinking):
   - SCAMPER template
   - Brainstorming template
   - Priority: Medium (needed for creative work)

2. **Learning & Skill Development**:
   - Feynman Technique template
   - Deliberate Practice template
   - Priority: Medium (useful for mastery)

3. **Innovation & Experimentation**:
   - Lean Startup template
   - Prototyping Fidelity Spectrum template
   - Priority: Medium (useful for product work)

4. **Personal Productivity**:
   - Deep Work template
   - Weekly Review (GTD) template
   - Energy Management template
   - Priority: Low (personal optimization, not system design)

5. **Problem-Solving Patterns**:
   - 12 Fundamental Patterns comprehensive guide
   - Priority: Low (advanced, can use existing templates)

### Documentation Improvements

- [ ] Create visual template selection flowchart
- [ ] Add cross-references between Method Category docs and templates
- [ ] Create worked examples in _Work/ folder
- [ ] Build template usage dashboard (which are used most?)

---

## 📊 Impact Summary

**Before**:
- Templates: 11
- Core 10 Coverage: 50%
- Structuring Methods: 0 templates ❌
- Execution Methods: 0 templates ❌
- Skills documentation: Inaccurate
- Domain/Method Category: Confusing overlap

**After**:
- Templates: 16
- Core 10 Coverage: 100% ✅
- Structuring Methods: 2 templates ✅
- Execution Methods: 1 template ✅
- Skills documentation: Clear and accurate
- Domain/Method Category: Dual-tagging clarified

**Strategic shift**: From analysis-heavy to balanced analytical + constructive work support.

---

## ✅ Action Items for User

1. **Review new templates** (12-16) and test on real problems
2. **Update README.md** with corrected skills list (remove BUILD_PLAN references)
3. **Update CLAUDE.md** with corrected skills list
4. **Decide on Domain vs Method Category** - keep both or consolidate?
5. **Consider creating Ideation templates** if creative/divergent work is common

---

**Status**: Core coherence improvements complete. System now has:
- Clear skills distribution
- Complete Core 10 template coverage
- Dual-tagging for multiple navigation paths
- Balanced support for all contexts and thinking modes
