---
type: Template
domain: Data & Analysis
pattern: Feature validation, optimization, experimentation
framework: A/B Testing & Experimentation
tags: #template #experimentation #ab-testing
---

# A/B Test Design Template

## When to Use This Template

- ✅ Testing new feature or design variant
- ✅ Optimizing existing flow (checkout, signup, etc.)
- ✅ Need empirical evidence (not just opinions)
- ✅ Change is significant enough to affect user behavior
- ✅ Have enough traffic to detect meaningful difference

## Prerequisites

- Clear hypothesis about what will improve
- Ability to randomize users into groups
- Sufficient traffic (sample size calculation)
- Measurement infrastructure (metrics, analytics)

---

## Template

### Step 1: Hypothesis Definition

**Goal**: State what you're testing and expected outcome

**Fill in**:

- **Hypothesis**: [If we change X, then Y will happen because Z]
  -

- **Metric to Improve**: [Primary success metric]
  -

- **Baseline Value**: [Current performance]
  -

- **Target Value**: [Expected improvement]
  -

- **Minimum Detectable Effect**: [Smallest change worth detecting]
  - Example: "5% relative improvement" or "2 percentage point increase"

---

### Step 2: Test Design

**Goal**: Define variants and traffic split

#### Variants

**Control (A)**: [Current version, baseline]
-

**Treatment (B)**: [New version with one change]
-

**Treatment (C)** (optional): [Another variant]
-

**Key Principle**: Test ONE change at a time (if testing B and C, they differ only in one dimension)

---

#### Traffic Allocation

**Fill in**:

- **Split**: [e.g., 50/50, 80/20, 33/33/33]
  - Control: ___%
  - Treatment B: ___%
  - Treatment C: ___%

- **Randomization Unit**: [User / Session / Device]
  -

- **Targeting**: [All users / Specific segment]
  -

**Rationale for split**:
-

---

### Step 3: Metrics

**Goal**: Define what you'll measure

#### Primary Metric (Success Criterion)
- **Metric**: [What you're trying to improve]
- **Measurement**: [How calculated]
- **Goal**: [Increase / Decrease]
- **Target**: [Specific improvement expected]

#### Secondary Metrics (Additional Context)
1. **Metric**:
   - **Why tracking**: [Provides context or checks side effects]

2. **Metric**:
   - **Why tracking**:

3. **Metric**:
   - **Why tracking**:

#### Guardrail Metrics (Must Not Degrade)
1. **Metric**: [Critical metric that shouldn't get worse]
   - **Threshold**: [Acceptable degradation limit]

2. **Metric**:
   - **Threshold**:

---

### Step 4: Sample Size & Duration

**Goal**: Determine how many users and how long to run test

#### Sample Size Calculation

**Inputs**:
- **Baseline conversion rate** (or metric value): ___%
- **Minimum detectable effect**: ___%
- **Statistical power** (typically 80%): ___%
- **Significance level** (typically 5%): ___%

**Calculation** (use online calculator or formula):
- **Required sample size per variant**: ___ users
- **Total sample needed**: ___ users

**Traffic**:
- **Daily traffic**: ___ users
- **Traffic allocated to test**: ___% = ___ users/day

**Duration**:
- **Days to reach sample size**: ___ days
- **Account for weekly cycles**: Round up to full weeks
- **Total test duration**: ___ days / ___ weeks

**Validation**:
- [ ] Duration is reasonable (not too short, not indefinitely long)
- [ ] Covers full week cycles (avoid day-of-week bias)
- [ ] Accounts for seasonality (avoid holiday spikes/dips if possible)

---

### Step 5: Implementation Plan

**Goal**: How to build and launch the test

**Fill in**:

- **Randomization method**: [Client-side / Server-side / Feature flag]
  -

- **Variant assignment**: [Sticky (user always sees same variant) / Non-sticky]
  -

- **How to track**: [Analytics tool, event logging]
  -

- **QA plan**: [How to verify variants work correctly]
  -

- **Ramp plan** (optional): [Start small, scale up if no issues]
  - Phase 1: 10% traffic for 24 hours (check for errors)
  - Phase 2: 50% traffic for remainder

---

### Step 6: Analysis Plan

**Goal**: Define how you'll analyze results (before seeing data)

#### Success Criteria (Pre-Registered)

- [ ] **Primary metric improves by ≥[X]%** with statistical significance (p < 0.05)
- [ ] **Guardrail metrics don't degrade** by more than [threshold]
- [ ] **No unexpected negative effects** on secondary metrics

**Decision Rules**:
- If success criteria met → **Ship Treatment**
- If no significant difference → **Keep Control**
- If guardrails violated → **Kill Treatment** (even if primary metric improved)

---

#### Statistical Test

- **Test type**: [Two-sample t-test / Chi-square / Mann-Whitney U]
  -

- **Significance level**: [typically α = 0.05]
  -

- **Confidence interval**: [95%]
  -

---

#### Common Pitfalls to Avoid

**Pre-commit to avoid**:
- [ ] No peeking at results early (wait for sample size)
- [ ] No cherry-picking metrics (analyze pre-defined metrics only)
- [ ] No multiple testing without correction (if testing many metrics, use Bonferroni)
- [ ] No switching hypothesis mid-test ("actually, let's measure X instead")

---

### Step 7: Monitoring During Test

**Goal**: Watch for issues without contaminating results

**Daily Checks** (without looking at primary metric):

- [ ] **Sample Ratio Mismatch**: Are variants getting expected traffic split?
  - Expected: ___% / ___% / ___%
  - Actual: ___% / ___% / ___%
  - Acceptable deviation: ±2%

- [ ] **Technical Errors**: Any bugs, crashes, or errors reported?
  - Check error logs, support tickets

- [ ] **Guardrail Metrics**: Any violations or severe degradations?
  - If yes → pause test, investigate

**Kill Switch Triggers**:
- Guardrail metric degrades >X%
- Error rate spikes
- User complaints surge
- Sample ratio mismatch detected

---

### Step 8: Results & Analysis

**Goal**: Analyze data and make decision

#### Results Summary

**Primary Metric**:
| Variant | Sample Size | Metric Value | Change vs Control | Statistical Significance |
|---------|-------------|--------------|-------------------|-------------------------|
| Control | [n] | [value] | - | - |
| Treatment B | [n] | [value] | [+X%] | [p-value] |
| Treatment C | [n] | [value] | [+Y%] | [p-value] |

**Statistical Significance**:
- [ ] p < 0.05 (statistically significant)
- [ ] p ≥ 0.05 (not statistically significant)

**Confidence Interval**: [lower bound, upper bound]

---

**Secondary Metrics**:
| Metric | Control | Treatment B | Change | Significant? |
|--------|---------|-------------|--------|--------------|
| [metric1] | | | | |
| [metric2] | | | | |

**Guardrail Metrics**:
| Metric | Control | Treatment B | Change | Violated? |
|--------|---------|-------------|--------|-----------|
| [metric1] | | | | ✅/❌ |

---

#### Decision

**Based on pre-registered criteria**:

- [ ] ✅ **Ship Treatment** - Success criteria met, ship to all users
- [ ] ❌ **Keep Control** - No significant improvement, keep current version
- [ ] ⚠️ **Iterate** - Promising but not conclusive, test refined version
- [ ] 🛑 **Kill Treatment** - Guardrails violated or negative impact

**Rationale**:
-

---

### Step 9: Learnings & Next Steps

**Goal**: Capture insights for future tests

**What Worked**:
-

**What Didn't Work**:
-

**Surprises**:
-

**Hypotheses for Next Test**:
1.
2.
3.

**Document as IM**:
- [ ] Test results and decision
- [ ] User behavior insights
- [ ] Patterns applicable to future tests

---

## Success Criteria

- [ ] Hypothesis clearly stated upfront
- [ ] Sample size calculated and achieved
- [ ] Test ran for sufficient duration
- [ ] Variants correctly implemented and tracked
- [ ] Analysis plan pre-registered (not p-hacking)
- [ ] Decision made based on data, not opinions
- [ ] Learnings captured for future reference

---

## Common Pitfalls

- 🔴 **Peeking early**: Checking results before sample size reached (inflates false positives)
- 🔴 **Testing multiple things**: Can't tell what caused the change
- 🔴 **Sample ratio mismatch**: Unequal split indicates implementation bug
- 🔴 **Stopping too early**: Declaring winner before statistical power achieved
- 🔴 **Ignoring guardrails**: Primary metric up but key metric down (net negative)
- 🔴 **Novelty effect**: Users engage with new thing just because it's new (wears off)
- 🔴 **Not accounting for seasonality**: Running test over Black Friday (not representative)

---

## Worked Example

**Hypothesis**: If we add social proof ("1,234 people bought this today") to product page, then conversion rate will increase by ≥5% because users will trust the product more.

**Design**:
- Control: Product page without social proof
- Treatment: Product page with social proof badge

**Metrics**:
- Primary: Add-to-cart rate (currently 8%)
- Secondary: Time on page, bounce rate
- Guardrail: Overall purchase rate (must not drop)

**Sample Size**: 10,000 users per variant (80% power to detect 5% relative lift)

**Duration**: 100,000 visitors/day, 20% in test = 20k/day → 1 week test

**Results**:
| Variant | Users | Add-to-Cart Rate | Change | p-value |
|---------|-------|------------------|--------|---------|
| Control | 10,045 | 8.1% | - | - |
| Treatment | 10,123 | 8.9% | +9.9% | p=0.02 |

**Decision**: ✅ Ship Treatment
- Primary metric improved significantly
- Guardrails not violated
- Effect size larger than minimum (5%)

**Learning**: Social proof is effective on product pages. Next test: experiment with different copy ("X people viewing" vs "X people bought")

---

## Related

- **Frameworks**: Statistical Hypothesis Testing, Bayesian A/B Testing, Multi-Armed Bandit
- **IMs**: [[Experimentation Patterns]], [[Metric Design]]
- **Other Templates**: [[Exploratory Data Analysis]], [[Research Investigation]]

---

*Remember: A/B testing is about learning, not just "winning." Even a null result (no difference) is valuable information. Design tests carefully, resist peeking, and let the data guide decisions.*
