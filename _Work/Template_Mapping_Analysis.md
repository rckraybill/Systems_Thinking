# Template Mapping Analysis

**Purpose:** Map templates to organizational frameworks to understand coverage and identify gaps.

**Date:** 2026-03-09

---

## Current Template Inventory

### Existing Templates (11)

| # | Template | Core 10? | Domain (from Domain Theories) | Method Category | Primary Context | Thinking Type |
|---|----------|----------|-------------------------------|-----------------|-----------------|---------------|
| 01 | Hypothesis-Driven Debugging | ✅ #5 | Debugging & Troubleshooting | Problem-Solving Methods | Building | Mixed (Scientific) |
| 02 | Multi-Criteria Decision Analysis | ✅ #8 | Decision Making | Decision Methods | Designing, Exploring | Convergent, Critical |
| 03 | Problem Statement Canvas | ❌ | Problem Discovery & Framing | Problem-Framing Methods | Exploring | Convergent |
| 04 | Research Investigation | ✅ #7 (Reduction of Unknowns) | Research & Analysis | Research Methods | Exploring | Inductive, Systems |
| 05 | Technical Writing | ✅ #6 (Pyramid Principle) | Writing & Communication | Format Methods | Capturing | Synthetic |
| 06 | 5 Whys Root Cause | ❌ | Problem Discovery & Framing | Problem-Framing Methods | Exploring | Convergent, Linear |
| 07 | Code Review Layered | ❌ | Code Review & QA | Format Methods? | Building | Critical, Analytical |
| 08 | Decision PreMortem | ✅ #4 | Decision Making | Decision Methods | Designing | Convergent, Critical |
| 09 | Exploratory Data Analysis | ❌ | Data & Analysis | Research Methods | Exploring | Inductive, Systems |
| 10 | A/B Test Design | ❌ | Data & Analysis, Innovation | Format Methods | Building | Deductive, Experimental |
| 11 | System Documentation | ❌ | Writing & Communication | Format Methods | Capturing | Synthetic |

**Core 10 Coverage:** 5 of 10 (50%)

---

## Missing Core 10 Frameworks

| # | Framework | Domain | Best Method Category | Primary Context | Priority |
|---|-----------|--------|---------------------|-----------------|----------|
| 1 | Atomic Task Decomposition | Execution | Structuring Methods | Designing | 🔴 **CRITICAL** |
| 2 | MECE | Execution, Organization | Structuring Methods | Capturing, Designing | 🔴 **CRITICAL** |
| 3 | First Principles Thinking | Problem-Solving | Problem-Solving Methods | Exploring | 🟡 **HIGH** |
| 9 | Jobs to Be Done (JTBD) | Problem Discovery | Problem-Framing Methods | Exploring | 🟡 **HIGH** |
| 10 | Reversibility Assessment | Decision Making | Decision Methods | Designing | 🟢 **MEDIUM** |

---

## Template Coverage by Dimension

### By Context

| Context | Templates | Coverage | Gaps |
|---------|-----------|----------|------|
| **Exploring** | 03, 04, 06, 09 | Good (4) | First Principles, JTBD |
| **Designing** | 02, 08 | Fair (2) | Atomic Tasks, MECE, Reversibility |
| **Building** | 01, 07, 10 | Fair (3) | - |
| **Capturing** | 05, 11 | Fair (2) | MECE |

### By Method Category

| Method Category | Templates | Coverage | Gaps |
|-----------------|-----------|----------|------|
| **Problem-Framing Methods** | 03, 06 | Fair | JTBD |
| **Ideation Methods** | 0 | ❌ **NONE** | SCAMPER, Brainstorming |
| **Research Methods** | 04, 09 | Good | - |
| **Problem-Solving Methods** | 01 | Poor | First Principles, 12 fundamental patterns |
| **Structuring Methods** | 0 | ❌ **NONE** | Atomic Tasks, MECE |
| **Decision Methods** | 02, 08 | Good | Reversibility |
| **Format Methods** | 05, 07, 10, 11 | Good | - |
| **Execution Methods** | 0 | ❌ **NONE** | Atomic Tasks (could fit here too) |

### By Domain (from Domain Theories)

| Domain | Templates | Coverage |
|--------|-----------|----------|
| Research & Analysis | 04, 09 | ✅ Good |
| Decision Making | 02, 08 | ✅ Good |
| Debugging & Troubleshooting | 01, 06 | ✅ Good |
| Writing & Communication | 05, 11 | ✅ Good |
| Problem Discovery & Framing | 03, 06 | ✅ Good |
| Data & Analysis | 09, 10 | ✅ Good |
| Code Review & QA | 07 | ⚠️ Fair |
| Learning & Skill Development | 0 | ❌ **NONE** |
| Innovation & Experimentation | 10 (partial) | ⚠️ Poor |
| Personal Productivity | 0 | ❌ **NONE** |

---

## Key Insights

### Coverage Strengths
- ✅ **Analytical/Convergent work** well-covered (Research, Decisions, Debugging, Writing)
- ✅ **Format Methods** have good templates
- ✅ **Exploring context** has good support

### Critical Gaps
- ❌ **Structuring Methods** completely missing (Atomic Tasks, MECE)
- ❌ **Ideation Methods** completely missing (creative/divergent thinking)
- ❌ **Execution Methods** missing
- ❌ **Learning & Productivity domains** completely missing

### Strategic Observation
**Templates lean heavily toward ANALYTICAL work (understanding, deciding, documenting).**
**Templates lack support for CONSTRUCTIVE work (structuring, creating, executing).**

This creates an imbalance: Strong at analyzing problems, weak at organizing solutions.

---

## Recommended Template Priorities

### Tier 1: Critical (Create ASAP)
1. **Atomic Task Decomposition** - Foundational for execution, AI orchestration
2. **MECE Analysis** - Core to consolidation, organization, structuring
3. **Jobs to Be Done** - Missing from problem-framing coverage

### Tier 2: High Value (Create Soon)
4. **First Principles Thinking** - Fill problem-solving gap
5. **Reversibility Assessment** - Complete decision methods coverage
6. **SCAMPER or Brainstorming** - Add ideation/divergent thinking support

### Tier 3: Future Expansion
7. **Feynman Technique** - Learning domain
8. **Lean Startup** - Innovation domain
9. **Weekly Review** - Productivity domain
10. **12 Fundamental Problem-Solving Patterns** - Comprehensive problem-solving guide

---

## Domain vs Method Category Tension

**Issue:** Two competing organizational systems:

**Domain (from Domain Theories doc):**
- Topical/subject-based (what you're working on)
- Example: "Debugging," "Writing," "Innovation"
- Reflects skill areas and knowledge domains

**Method Category:**
- Functional/thinking-based (how you're approaching it)
- Example: "Problem-Framing," "Ideation," "Decision"
- Reflects cognitive modes and thinking types

**Reality:** These map many-to-many:
- "Hypothesis-Driven Debugging" is Domain=Debugging, but Method=Problem-Solving (or Research?)
- "MCDA" is Domain=Decision Making, Method=Decision Methods (clean mapping)
- "5 Whys" is Domain=Problem Discovery, Method=Problem-Framing (could also be Research?)

**Recommendation:** Keep both but clarify their purpose:
- **Domain**: Use for organizing reference material (Domain Theories doc structure)
- **Method Category**: Use for guiding method selection based on thinking mode needed
- Templates should tag BOTH to support multiple entry points

---

## Next Actions

1. ✅ Create Tier 1 templates (Atomic Tasks, MECE, JTBD)
2. Update template frontmatter to include both Domain AND Method Category
3. Create cross-reference table in Templates/README.md
4. Consider consolidating Domain Theories sections into Method Category docs (or vice versa)
5. Add "Template Selection Guide" that routes by Context → Thinking Mode → Template
