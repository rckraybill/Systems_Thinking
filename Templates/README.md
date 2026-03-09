---
type: Directory Guide
created: 2026-02-27
---

# Templates Directory

*Execution-ready boilerplate prompts for systematic problem-solving*

---

## Purpose

This directory contains **Level 2 templates** - structured, fill-in-the-blank prompts that provide enough detail to execute a framework without external research.

Templates are the bridge between:
- **Theory** (Domain Theories and Frameworks doc) ← What frameworks exist
- **Execution** (These templates) ← How to apply frameworks
- **Knowledge** (IMs) ← What you learned

---

## Template Structure

Each template follows this standardized format:

```markdown
---
type: Template
domain: [Domain Name]
pattern: [Problem Pattern from Taxonomy]
framework: [Framework Name]
tags: #template #[domain]
---

# [Framework Name] Template

## When to Use This Template
- [Trigger 1: specific scenario]
- [Trigger 2: problem characteristic]
- [Trigger 3: context indicator]

## Prerequisites
- [What you need before starting]

## Template

### Step 1: [Step Name]
**Goal**: [What this step achieves]

[Instructions and structure]

**Fill in**:
- [ ] [Item 1]
- [ ] [Item 2]

---

### Step 2: [Step Name]
...

## Success Criteria
- [ ] [How you know you're done]
- [ ] [What good output looks like]

## Common Pitfalls
- 🔴 [Pitfall 1 and how to avoid]
- 🔴 [Pitfall 2 and how to avoid]

## Worked Example
[Simple example showing template in action]

## Related
- **Frameworks**: [[Framework variations]]
- **IMs**: [[Related IMs]]
- **Other Templates**: [[Alternative approaches]]
```

---

## Current Templates (16 Total)

### ⭐ Core 10 Framework Templates (Complete)

**Essential frameworks to master first:**

1. **[01_Hypothesis_Driven_Debugging](01_Hypothesis_Driven_Debugging.md)** - Core 10 #5
   - Production issues, mysterious bugs, system failures
   - Systematic hypothesis testing approach

2. **[02_Multi_Criteria_Decision_Analysis](02_Multi_Criteria_Decision_Analysis.md)** - Core 10 #8
   - Vendor selection, architecture decisions, multi-factor choices
   - Weighted criteria evaluation

4. **[04_Research_Investigation](04_Research_Investigation.md)** - Core 10 #7 (Reduction of Unknowns)
   - Technology evaluation, unknown unknowns, research planning
   - Classify knowledge state, apply appropriate investigation strategy

5. **[05_Technical_Writing](05_Technical_Writing.md)** - Core 10 #6 (Pyramid Principle)
   - Proposals, documentation, executive communication
   - Conclusion-first structure with supporting arguments

8. **[08_Decision_PreMortem](08_Decision_PreMortem.md)** - Core 10 #4
   - High-stakes decisions, risk identification, planning
   - Imagine failure, work backward to prevent it

12. **[12_Atomic_Task_Decomposition](12_Atomic_Task_Decomposition.md)** ⭐ - Core 10 #1
   - Breaking complex work into executable units
   - Single verb rule, input→output→success format
   - **NEW** 2026-03-09

13. **[13_MECE_Analysis](13_MECE_Analysis.md)** ⭐ - Core 10 #2
   - Organizing information with no overlap and no gaps
   - Mutually Exclusive, Collectively Exhaustive validation
   - **NEW** 2026-03-09

14. **[14_Jobs_to_Be_Done](14_Jobs_to_Be_Done.md)** ⭐ - Core 10 #9
   - Understanding user needs beyond feature requests
   - Situation→Motivation→Outcome framework
   - **NEW** 2026-03-09

15. **[15_First_Principles_Thinking](15_First_Principles_Thinking.md)** ⭐ - Core 10 #3
   - Challenging assumptions for breakthrough solutions
   - Assumption challenge → Fundamentals → Rebuild
   - **NEW** 2026-03-09

16. **[16_Reversibility_Assessment](16_Reversibility_Assessment.md)** ⭐ - Core 10 #10
   - Match decision process to risk/reversibility
   - Two-way vs one-way door framework
   - **NEW** 2026-03-09

### Additional Templates

3. **[03_Problem_Statement_Canvas](03_Problem_Statement_Canvas.md)**
   - Project kickoffs, unclear requirements
   - Who/What/When/Where/Why/How framework

6. **[06_5_Whys_Root_Cause](06_5_Whys_Root_Cause.md)**
   - Retrospectives, incident analysis
   - Drill from symptom to root cause

7. **[07_Code_Review_Layered](07_Code_Review_Layered.md)**
   - PR reviews, quality assessment
   - Correctness → Performance → Maintainability → Security

9. **[09_Exploratory_Data_Analysis](09_Exploratory_Data_Analysis.md)**
   - New datasets, data quality assessment
   - Summary stats, distributions, relationships, missing data

10. **[10_AB_Test_Design](10_AB_Test_Design.md)**
   - Feature validation, experiments
   - Hypothesis-driven experimentation

11. **[11_System_Documentation](11_System_Documentation.md)**
   - Complex system documentation
   - 6-file format (Overview through Cross-Cutting Concerns)

### Future Templates (Domain Gaps)
- **Ideation**: SCAMPER, Brainstorming
- **Learning**: Feynman Technique, Deliberate Practice
- **Innovation**: Lean Startup, Prototyping Fidelity
- **Problem-Solving Patterns**: 12 fundamental patterns guide

---

## Usage

### For Users
1. Identify your problem pattern (use Problem Pattern Taxonomy)
2. Find relevant template in this directory
3. Copy template structure
4. Fill in the blanks for your specific context
5. Execute systematically
6. Capture learnings as IMs

### For Claude
When user presents a problem:
1. Run pattern recognition (read Problem Pattern Taxonomy)
2. Identify appropriate framework (read Domain Theories doc)
3. Check if template exists in this directory
4. If exists: Load template and guide user through it
5. If not: Use framework description from Domain Theories as guide

---

## Template Development Guidelines

### When to Create a Template
- ✅ Framework used 3+ times
- ✅ Framework complex enough to benefit from structure
- ✅ Users struggle to apply framework without guide
- ❌ Don't create speculatively - wait for real need

### Template Design Principles
1. **Self-Contained**: Should be executable without external research
2. **Fill-in-the-Blank**: Clear spaces for user's specific context
3. **Success-Oriented**: Include success criteria so users know when done
4. **Pitfall-Aware**: Document common mistakes to avoid
5. **Example-Rich**: Show it in action, don't just describe
6. **Concise**: No template mechanization - just enough structure

### Template Quality Checks
- [ ] Can someone unfamiliar with framework execute this?
- [ ] Are success criteria clear and measurable?
- [ ] Does example clarify rather than confuse?
- [ ] Is it <2 pages? (If longer, consider splitting)
- [ ] Are common pitfalls documented?

---

## Template vs IM vs Framework Doc

**Framework Doc** (`Domain Theories and Frameworks.md`):
- Theory and concepts
- When to use framework
- High-level overview
- Multiple frameworks per domain

**Template** (this directory):
- Execution structure
- Step-by-step procedure
- Fill-in-the-blank format
- One template per framework

**Detailed IM** (`_Generic_Theory/[Domain]/[Framework].md`):
- Comprehensive explanation
- Theory background
- Multiple worked examples
- Variations and alternatives
- Common pitfalls in depth
- Only for complex frameworks worth deep investment

**Use the right level**:
- Quick reference? → Framework Doc
- Execution guide? → Template
- Deep understanding? → Detailed IM

---

## Maintenance

Templates should be:
- **Updated** when better approaches are discovered
- **Simplified** when users find them too rigid
- **Removed** if not used after 3 months
- **Versioned** in git to track evolution

Templates should NOT:
- Become mechanistic rituals
- Replace thinking with checkbox-filling
- Grow unbounded with edge cases
- Duplicate framework documentation

---

## Contributing

When creating new templates:
1. Use existing template as starting point
2. Follow standard structure above
3. Test on real problem before committing
4. Get feedback from at least one other person
5. Iterate based on actual usage

---

*Templates are tools, not rules. Adapt them to your needs. If a template makes work harder, skip it or simplify it.*
