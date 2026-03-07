# Boilerplate Prompts - Core 10 Frameworks

*Copy-paste ready templates for the Core 10 frameworks*

---

## 🎯 How to Use

1. Find your problem pattern
2. Copy the relevant boilerplate
3. Fill in the [BLANKS]
4. Run with AI or use manually

**Tip:** These are starting points. Adjust as needed.

---

## 1. Atomic Task Decomposition 🧩

```markdown
Break down [PROJECT/GOAL] into atomic tasks:

For each task:
- **Single verb**: [What action?]
- **Input**: [What goes in?]
- **Output**: [What comes out?]
- **Success**: [How do I know it's done? Pass/fail]
- **Dependencies**: [What must complete first?]

Rules:
- One verb per task
- Binary success (pass/fail, not "improved" or "better")
- Clear input → output
- No mixing modes (exploration vs execution vs evaluation)

Deliver: Sequenced task list with dependencies
```

---

## 2. MECE Analysis 📊

```markdown
Organize [INFORMATION/PROBLEM] using MECE:

Categories:
1. [Category 1]: [Definition]
2. [Category 2]: [Definition]
3. [Category 3]: [Definition]

For each item in [SOURCE], assign to ONE category.

Validation:
- **Mutually Exclusive**: Can any item fit in multiple categories? (should be NO)
- **Collectively Exhaustive**: If I remove a category, is something missing? (should be YES)

If validation fails, revise categories.

Deliver: Items organized by MECE categories
```

---

## 3. First Principles Thinking 🔬

```markdown
Apply first principles to [PROBLEM]:

**Current approach**: [How is this typically done?]

**Identify assumptions**:
1. What are we assuming? [List assumptions]
2. Which assumptions are inherited (vs fundamental)? [Mark inherited]

**Fundamental truths**:
- What MUST be true for this to work? [List non-negotiables]
- What constraints are real? [List real constraints]
- What constraints are assumed? [List assumed constraints]

**Rebuild from scratch**:
- If we started with a blank slate, what would we build?
- What alternative approaches exist at the fundamental level?
- What becomes possible when we drop assumed constraints?

Deliver: Alternative approach based on first principles
```

---

## 4. Pre-Mortem Analysis 🔮

```markdown
Pre-mortem for [DECISION/PROJECT]:

**Scenario**: It's [TIMEFRAME] in the future. This decision/project has failed spectacularly.

**Brainstorm failure modes**:
1. Why did it fail? [Reason 1]
2. Why did it fail? [Reason 2]
3. Why did it fail? [Reason 3]
... (generate 5-10 failure modes)

**Assess likelihood**:
| Failure Mode | Likelihood (1-10) | Impact (1-10) | Risk Score |
|--------------|-------------------|---------------|------------|
| [Reason 1]   |                   |               |            |
| [Reason 2]   |                   |               |            |

**Mitigation strategies**:
For high-risk failures (likelihood × impact > 50):
- **Failure**: [Mode]
- **Mitigation**: [How to prevent or reduce]
- **Owner**: [Who ensures this doesn't happen]

**Decision adjustment**:
Based on pre-mortem, should we:
- [ ] Proceed as planned (risks acceptable)
- [ ] Proceed with mitigations (add safeguards)
- [ ] Change approach (too risky)
- [ ] Don't proceed (unacceptable risk)

Deliver: Risk assessment + mitigation plan
```

---

## 5. Hypothesis-Driven Debugging 🐛

```markdown
Debug [SYSTEM/ISSUE] using hypothesis-driven approach:

**1. Observe symptoms**:
- **What** is broken? [Describe observable behavior]
- **When** does it occur? [Timing, frequency]
- **Where** does it occur? [Component, environment]
- **How often**? [Intermittent or consistent?]

**2. Generate hypotheses (MECE)**:
| Hypothesis | If true, we'd see... | Likelihood |
|------------|---------------------|------------|
| [Root cause 1] | [Evidence] | [High/Med/Low] |
| [Root cause 2] | [Evidence] | [High/Med/Low] |
| [Root cause 3] | [Evidence] | [High/Med/Low] |

**3. Test highest likelihood hypothesis first**:
- **Hypothesis**: [Which one?]
- **Prediction**: If true, we'd see [X]
- **Experiment**: [How to test?]
- **Result**: [What did we observe?]
- **Conclusion**: [ ] Confirmed [ ] Rejected [ ] Inconclusive

**4. Iterate**:
Repeat step 3 for next hypothesis until root cause found.

**5. Fix and verify**:
- **Root cause**: [What was it?]
- **Fix applied**: [What changed?]
- **Verification**: [How to confirm it's fixed?]

Deliver: Root cause + fix + verification
```

---

## 6. Pyramid Principle (Conclusion First) 📝

```markdown
Write [DOCUMENT] using Pyramid Principle:

**Top (Conclusion)**:
[One sentence: What's the answer/recommendation?]

**Layer 1 (Key Arguments)**:
Why should reader believe the conclusion?
1. **[Argument 1]**: [One sentence]
2. **[Argument 2]**: [One sentence]
3. **[Argument 3]**: [One sentence]

**Layer 2 (Supporting Details)**:
For each argument, provide 2-3 supporting points:

**Argument 1: [Name]**
- [Supporting detail A]
- [Supporting detail B]
- [Supporting detail C]

**Argument 2: [Name]**
- [Supporting detail D]
- [Supporting detail E]

**Argument 3: [Name]**
- [Supporting detail F]
- [Supporting detail G]

**Appendices** (optional):
- Raw data, code samples, references

Deliver: Structured document (conclusion → arguments → details)
```

---

## 7. Reduction of Unknowns 🔍

```markdown
Classify unknowns for [PROBLEM/RESEARCH]:

**Known Knowns** (Facts we have):
1. [Fact 1]
2. [Fact 2]
3. [Fact 3]
→ Action: Document and verify these

**Known Unknowns** (Questions we can ask):
1. [Question 1]
2. [Question 2]
3. [Question 3]
→ Action: Targeted research to answer each

**Unknown Unknowns** (Don't know what to ask):
- [Area 1 to explore]
- [Area 2 to explore]
→ Action: Exploratory scanning (breadth-first)

**Unknown Knowns** (Tacit knowledge to surface):
- Who has experience with this? [Name experts]
- What intuitions do we have? [List hunches]
→ Action: Make explicit through interviews/reflection

**Investigation Plan**:
1. Document known knowns [30 min]
2. Research known unknowns [2 hours]
3. Scan for unknown unknowns [1 hour]
4. Surface unknown knowns [30 min]

Deliver: Classification + investigation plan + findings
```

---

## 8. Multi-Criteria Decision Analysis (MCDA) ⚖️

```markdown
Evaluate decision: [DECISION NAME]

**Options** (MECE):
1. [Option A]
2. [Option B]
3. [Option C]

**Criteria** (what matters?):
| Criterion | Weight (%) | Why this weight? |
|-----------|------------|------------------|
| [Criterion 1] | [%] | [Reason] |
| [Criterion 2] | [%] | [Reason] |
| [Criterion 3] | [%] | [Reason] |
| [Criterion 4] | [%] | [Reason] |
**Total** | **100%** |

**Scoring** (1-10 scale):
| Option | [Crit 1] | [Crit 2] | [Crit 3] | [Crit 4] | **Weighted Score** |
|--------|----------|----------|----------|----------|-------------------|
| [Option A] |  |  |  |  | [Calculate] |
| [Option B] |  |  |  |  | [Calculate] |
| [Option C] |  |  |  |  | [Calculate] |

**Sensitivity Analysis**:
- If we double the weight of [Criterion X], does the winner change?
- Which criteria drive the outcome most?

**Recommendation**:
- **Winner**: [Option] (score: [X])
- **Rationale**: [Why this option based on scores]
- **Confidence**: [High/Medium/Low] (based on sensitivity)

Deliver: Scored options + recommendation + sensitivity
```

---

## 9. Jobs to Be Done (JTBD) 🎯

```markdown
Understand job for [USER/STAKEHOLDER]:

**User says they want**: [Feature/solution they requested]

**Dig deeper with JTBD format**:
"When I [SITUATION], I want to [MOTIVATION], so I can [OUTCOME]"

**Questions to ask**:
1. **When** does this need arise? (Situation)
   - [Specific context/trigger]

2. **What** are you trying to accomplish? (Motivation)
   - [Real goal, not requested feature]

3. **Why** does this matter? (Outcome)
   - [What success looks like]

4. **How** do you do this today? (Current workaround)
   - [Existing process, pain points]

**JTBD Statement**:
"When I [SITUATION], I want to [MOTIVATION], so I can [OUTCOME]"

**Insights**:
- **Real problem**: [What's the actual job?]
- **Current solution inadequacy**: [Why current approach fails]
- **Success criteria**: [How will we know we solved the job?]

**Alternative solutions** (now that we know the job):
1. [Solution A] (different from requested feature)
2. [Solution B] (different from requested feature)
3. [Original request] (may or may not be best)

Deliver: JTBD statement + insights + alternative solutions
```

---

## 10. Reversibility Assessment (Two-Way Doors) 🚪

```markdown
Assess reversibility for [DECISION]:

**Decision**: [What are we deciding?]

**Reversibility Analysis**:

| Factor | Assessment |
|--------|------------|
| **Can we undo this?** | [Yes/No/Partially] |
| **Cost to reverse** | [Time/Money/Effort] |
| **Data/state impact** | [Lost? Preserved?] |
| **Team impact** | [Easy to reverse? Painful?] |
| **External commitments** | [Contracts? Promises?] |
| **Technical lock-in** | [Vendor? Platform? Data format?] |

**Classification**:
- [ ] **Two-Way Door** (Reversible)
  - Characteristics: Low cost to undo, minimal lock-in, experimental
  - Strategy: **Move fast**, make decision quickly, learn from it

- [ ] **One-Way Door** (Irreversible)
  - Characteristics: High cost to undo, major commitments, hard to reverse
  - Strategy: **Go slow**, gather data, use pre-mortem, get consensus

**Decision Approach**:
Based on reversibility:
- If Two-Way Door: [Fast decision process, low ceremony]
- If One-Way Door: [Thorough analysis, pre-mortem, stakeholder buy-in]

**Timeline**:
- Two-Way Door: Decide in [hours/days]
- One-Way Door: Decide in [weeks/months]

Deliver: Classification + recommended decision process
```

---

## 🔗 Framework Combinations

### Decision-Making Combo
```markdown
Evaluate [DECISION] comprehensively:

1. **Reversibility Assessment** → Determine decision speed
2. **JTBD** → Understand real need
3. **MCDA** → Evaluate options systematically
4. **Pre-Mortem** → Identify risks
5. **First Principles** → Challenge assumptions

Deliver: Comprehensive decision analysis
```

### Problem-Solving Combo
```markdown
Solve [PROBLEM]:

1. **Reduction of Unknowns** → Classify what we know/don't know
2. **Hypothesis-Driven** → Generate and test hypotheses
3. **First Principles** → Find root cause
4. **Atomic Tasks** → Break solution into steps

Deliver: Root cause + solution plan
```

### Communication Combo
```markdown
Write [DOCUMENT] for [AUDIENCE]:

1. **JTBD** → Understand audience needs
2. **Pyramid Principle** → Structure (conclusion first)
3. **MECE** → Organize arguments
4. **First Principles** → Challenge assumptions in content

Deliver: Clear, structured document
```

---

## 📋 Usage Tips

**For AI Agents**:
- Copy boilerplate into prompt
- Fill in [BLANKS] with specifics
- Agent follows structure automatically

**For Human Use**:
- Use as checklist
- Don't fill every blank mechanically
- Adapt to situation

**For Teams**:
- Share boilerplates as standards
- Everyone uses same structure
- Easier to review/collaborate

---

## ✅ Quality Checks

**Good use of boilerplate:**
- [ ] Filled in all required fields
- [ ] Didn't skip steps
- [ ] Output is actionable
- [ ] Followed framework logic

**Bad use of boilerplate:**
- [ ] Mechanical fill-in without thinking
- [ ] Skipped key steps ("not relevant")
- [ ] Output is vague
- [ ] Didn't challenge own assumptions

---

*These boilerplates are training wheels. Once you've internalized the frameworks, you won't need them. But they're invaluable for building the muscle memory.*
