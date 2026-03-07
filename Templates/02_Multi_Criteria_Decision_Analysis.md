---
type: Template
domain: Decision Making
pattern: Choosing between multiple options with competing criteria
framework: Multi-Criteria Decision Analysis (MCDA)
tags: #template #decision #tradeoffs
---

# Multi-Criteria Decision Analysis Template

## When to Use This Template

- ✅ Multiple viable options exist (3-5 alternatives)
- ✅ Multiple competing criteria matter (cost, speed, quality, risk, etc.)
- ✅ Stakeholders have different priorities
- ✅ Need transparent, defensible decision process
- ✅ Examples: Vendor selection, architecture choice, hiring decision

## Prerequisites

- Clear decision to be made
- List of alternatives to evaluate
- Understanding of what criteria matter
- Ability to score options (data or informed judgment)

---

## Template

### Step 1: Frame the Decision

**Goal**: Clearly define what's being decided and constraints

**Fill in**:

- **Decision Statement**: [What exactly are you deciding?]
  -

- **Decision Deadline**: [When must this be decided?]
  -

- **Who's Affected**: [Stakeholders, users, teams]
  -

- **Reversibility**: [Can this be changed later? Cost of reversal?]
  - ⚪ Two-way door (easily reversible)
  - ⚫ One-way door (hard to reverse)
  - Reversal cost/effort:

- **Context / Constraints**:
  -

---

### Step 2: Define Alternatives (MECE)

**Goal**: List all viable options (mutually exclusive, collectively exhaustive)

**Instructions**: 3-5 alternatives is optimal. <3 = not enough choice, >5 = analysis paralysis

**Fill in**:

1. **Alternative**: [Name / Description]
   -

2. **Alternative**:
   -

3. **Alternative**:
   -

4. **Alternative**:
   -

5. **Alternative**:
   -

(Add "Do Nothing" or "Status Quo" if applicable)

---

### Step 3: Identify Criteria

**Goal**: Define what matters for this decision

**Instructions**: Aim for 4-7 criteria. Too few = oversimplified, too many = noise.

**Common Criteria Categories**:
- Cost (initial, ongoing, TCO)
- Time (speed to implement, time to value)
- Quality (features, reliability, performance)
- Risk (technical, organizational, vendor lock-in)
- Complexity (implementation, maintenance)
- Alignment (strategy, standards, team skills)

**Fill in**:

1. **Criterion**: [What aspect of the decision]
   - **Measurement**: [How to assess - quantitative or qualitative]

2. **Criterion**:
   - **Measurement**:

3. **Criterion**:
   - **Measurement**:

4. **Criterion**:
   - **Measurement**:

5. **Criterion**:
   - **Measurement**:

(4-7 total recommended)

---

### Step 4: Assign Weights

**Goal**: Reflect importance of each criterion (must sum to 100%)

**Instructions**: Weight = how much this criterion matters relative to others. Higher weight = more important.

**Method**: Allocate 100 points across criteria based on priority.

**Fill in**:

| Criterion | Weight (%) | Reasoning |
|-----------|------------|-----------|
| [Criterion 1] | ___ % | [Why this weight?] |
| [Criterion 2] | ___ % |  |
| [Criterion 3] | ___ % |  |
| [Criterion 4] | ___ % |  |
| [Criterion 5] | ___ % |  |
| **TOTAL** | **100%** | |

**Validation**:
- [ ] Weights sum to 100%
- [ ] Weights reflect stakeholder priorities
- [ ] No single criterion dominates (>50%) unless truly paramount

---

### Step 5: Score Each Alternative

**Goal**: Rate how well each alternative performs on each criterion

**Instructions**: Use 1-5 or 1-10 scale. Be consistent. Use data when available, informed judgment when not.

**Scale**: 1 = Poor, 3 = Adequate, 5 = Excellent (or 1-10 for finer grain)

**Fill in**:

| Criterion (Weight) | Alt 1 | Alt 2 | Alt 3 | Alt 4 | Alt 5 |
|--------------------|-------|-------|-------|-------|-------|
| [Criterion 1] (__%) | _ / 5 | _ / 5 | _ / 5 | _ / 5 | _ / 5 |
| [Criterion 2] (__%) | _ / 5 | _ / 5 | _ / 5 | _ / 5 | _ / 5 |
| [Criterion 3] (__%) | _ / 5 | _ / 5 | _ / 5 | _ / 5 | _ / 5 |
| [Criterion 4] (__%) | _ / 5 | _ / 5 | _ / 5 | _ / 5 | _ / 5 |
| [Criterion 5] (__%) | _ / 5 | _ / 5 | _ / 5 | _ / 5 | _ / 5 |

**Justification** (for key scores):
- Why did [Alt X] score [Y] on [Criterion Z]?
  -

---

### Step 6: Calculate Weighted Scores

**Goal**: Combine scores and weights to get total for each alternative

**Formula**: Weighted Score = (Score × Weight) for each criterion, then sum

**Fill in**:

| Alternative | Calculation | Total Score |
|-------------|-------------|-------------|
| [Alt 1] | (score₁ × weight₁) + (score₂ × weight₂) + ... | ___ |
| [Alt 2] | (score₁ × weight₁) + (score₂ × weight₂) + ... | ___ |
| [Alt 3] | (score₁ × weight₁) + (score₂ × weight₂) + ... | ___ |
| [Alt 4] | (score₁ × weight₁) + (score₂ × weight₂) + ... | ___ |
| [Alt 5] | (score₁ × weight₁) + (score₂ × weight₂) + ... | ___ |

**Ranking**:
1. [Highest scoring alternative] - score: ___
2. [Second] - score: ___
3. [Third] - score: ___

---

### Step 7: Sensitivity Analysis

**Goal**: Understand which criteria drive the decision

**Questions to explore**:
- If you doubled the weight of [criterion], would the ranking change?
- How much would [Alt X] score on [criterion Y] need to change to flip the decision?
- Are the weights and scores defensible, or are they close enough to be uncertain?

**Fill in**:

- **Most sensitive criterion**: [Which criterion, if changed, would flip the decision?]
  -

- **How close is the decision**: [Is #1 far ahead, or is it close?]
  - Margin between #1 and #2: ___ points

- **Robustness**: [Would this decision hold if weights or scores varied ±10%?]
  - ✅ Robust / ⚠️ Sensitive / ❌ Unstable

---

### Step 8: Final Recommendation

**Goal**: Make clear recommendation with confidence level

**Fill in**:

- **Recommended Alternative**: [Which option to choose]
  -

- **Confidence Level**: [High / Medium / Low]
  -

- **Key Reasons** (top 3):
  1.
  2.
  3.

- **Key Risks / Downsides**:
  -

- **Mitigations for Risks**:
  -

- **Revisit Triggers** (when to re-evaluate):
  - [Condition 1 that would warrant reconsideration]
  - [Condition 2]

---

## Success Criteria

- [ ] All viable alternatives considered (MECE)
- [ ] Criteria reflect stakeholder priorities
- [ ] Weights are justified and sum to 100%
- [ ] Scores are data-driven or well-reasoned
- [ ] Sensitivity analysis shows decision robustness
- [ ] Recommendation is clear and actionable
- [ ] Decision is documented for future reference

---

## Common Pitfalls

- 🔴 **Too many criteria** (>7): Creates noise, hard to weight meaningfully
- 🔴 **Missing alternatives**: Didn't explore full option space
- 🔴 **Subjective scoring**: Scores don't reflect data or clear reasoning
- 🔴 **Weight bias**: Weights chosen to favor preferred option (work backwards)
- 🔴 **Ignoring sensitivity**: Decision might be fragile if close call
- 🔴 **Not documenting**: Loses rationale for future reference
- 🔴 **Analysis paralysis**: Perfect scoring vs good-enough decision

---

## Worked Example

**Decision**: Choose cloud vendor for new data platform

### Alternatives:
1. AWS
2. GCP
3. Azure

### Criteria & Weights:
- Cost: 25%
- Existing Team Skills: 20%
- Feature Set: 20%
- Vendor Lock-in Risk: 20%
- Migration Ease: 15%

### Scores (1-5 scale):
| Criterion (Weight) | AWS | GCP | Azure |
|--------------------|-----|-----|-------|
| Cost (25%) | 3 | 4 | 3 |
| Team Skills (20%) | 5 | 2 | 4 |
| Features (20%) | 5 | 4 | 4 |
| Lock-in Risk (20%) | 2 | 3 | 3 |
| Migration (15%) | 4 | 3 | 4 |

### Weighted Scores:
- AWS: (3×0.25) + (5×0.20) + (5×0.20) + (2×0.20) + (4×0.15) = **3.75**
- GCP: (4×0.25) + (2×0.20) + (4×0.20) + (3×0.20) + (3×0.15) = **3.25**
- Azure: (3×0.25) + (4×0.20) + (4×0.20) + (3×0.20) + (4×0.15) = **3.55**

### Recommendation: **AWS** (3.75)
- Confidence: Medium (margin over Azure is small: 0.20)
- Key Reason: Strong team skills outweigh modest cost disadvantage
- Risk: Vendor lock-in (scored low)
- Mitigation: Design with abstraction layers, avoid proprietary services where possible

### Sensitivity:
- If Cost weight doubled (50%), GCP would win
- Decision is sensitive to Team Skills weighting
- If team upskilled in GCP (score 4→5), GCP could win

---

## Related

- **Frameworks**: Pugh Matrix, AHP, TOPSIS, Decision Trees
- **IMs**: [[Decision Lenses]], [[Reversibility Assessment]]
- **Other Templates**: [[Decision Pre-Mortem]], [[Problem Statement Canvas]]

---

*Remember: MCDA makes tradeoffs explicit and transparent. It's a tool to structure thinking, not replace judgment. If the "winning" option doesn't feel right, examine your weights and scores - they may not reflect true priorities.*
