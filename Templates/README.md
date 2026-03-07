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

## Current Templates

### Core Templates (Created)

**11. System Documentation (6-File Format)** ⭐ - [11_System_Documentation.md](11_System_Documentation.md)
- **Purpose**: Document complex systems with consistent structure
- **Use for**: Microservices, data pipelines, subsystems, any complex system
- **Output**: 6 numbered files (01_Overview through 06_Cross_Cutting) + Reference/ folder
- **Pattern**: Combines systems engineering, decision lenses, and investigation tools
- **Created**: 2026-03-06

### High Priority (To Be Created)
1. **Hypothesis-Driven Debugging** - Production issues, system failures
2. **Multi-Criteria Decision Analysis** - Vendor selection, architecture choices
3. **Problem Statement Canvas** - Project kickoffs, unclear requirements
4. **Research Investigation (Reduction of Unknowns)** - Technology evaluation
5. **Technical Writing (Pyramid + SCQA)** - Proposals, documentation
6. **5 Whys Root Cause Analysis** - Retrospectives, incident analysis
7. **Code Review (Layered Review)** - PR reviews, quality assessment
8. **Decision Pre-Mortem** - High-stakes decisions, risk identification
9. **Exploratory Data Analysis** - New datasets, data quality assessment
10. **A/B Test Design** - Feature validation, experiments

### Future Templates
(Add as patterns are validated through real usage)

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
