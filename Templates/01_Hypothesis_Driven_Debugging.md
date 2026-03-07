---
type: Template
domain: Debugging & Troubleshooting
pattern: Production system failing, mysterious bugs
framework: Hypothesis-Driven Debugging
tags: #template #debugging #troubleshooting
---

# Hypothesis-Driven Debugging Template

## When to Use This Template

- ✅ Production system is failing or degraded
- ✅ Mysterious bug with unclear root cause
- ✅ Multiple potential causes exist
- ✅ Need systematic investigation (not random guessing)
- ✅ Changes were made recently but causation is unclear

## Prerequisites

- Access to logs, metrics, and system observability
- Ability to test hypotheses (read-only or safe experiments)
- Baseline understanding of system architecture

---

## Template

### Step 1: Observe Symptoms

**Goal**: Gather factual observations about what's broken

**Fill in**:
- **What's failing?** (specific behavior, error, degradation)
  -

- **When did it start?** (timestamp, duration)
  -

- **Where is it failing?** (component, service, layer, region)
  -

- **How often?** (always, intermittent, under load, specific conditions)
  -

- **What changed recently?** (deployments, config, traffic patterns, data)
  -

- **Error messages / stack traces**:
  ```
  [paste here]
  ```

- **Relevant metrics** (latency, error rate, resource usage):
  -

---

### Step 2: Generate Hypotheses (MECE)

**Goal**: List all plausible root causes

**Instructions**: Generate 3-7 hypotheses. Make them mutually exclusive (don't overlap) and collectively exhaustive (cover all possibilities).

**Hypothesis Format**:
1. **Hypothesis**: [What you think is causing it]
   - **Likelihood**: [High / Medium / Low]
   - **Reasoning**: [Why you think this]

**Fill in**:

1. **Hypothesis**:
   - **Likelihood**:
   - **Reasoning**:

2. **Hypothesis**:
   - **Likelihood**:
   - **Reasoning**:

3. **Hypothesis**:
   - **Likelihood**:
   - **Reasoning**:

4. **Hypothesis**:
   - **Likelihood**:
   - **Reasoning**:

5. **Hypothesis**:
   - **Likelihood**:
   - **Reasoning**:

(Add more if needed, but >7 suggests hypotheses aren't MECE)

---

### Step 3: Predict Evidence for Each Hypothesis

**Goal**: Define what you'd expect to see if each hypothesis is true

**Instructions**: For each hypothesis, predict observable evidence. Good predictions are specific and testable.

**Fill in**:

#### Hypothesis 1: [Name]
- **If true, I would expect to see**:
  -
  -

- **If false, I would expect to see**:
  -
  -

#### Hypothesis 2: [Name]
- **If true, I would expect to see**:
  -
  -

- **If false, I would expect to see**:
  -
  -

(Repeat for each hypothesis)

---

### Step 4: Test Hypotheses

**Goal**: Systematically gather evidence to confirm or eliminate hypotheses

**Instructions**: Test highest-likelihood hypotheses first. Design minimal tests that give maximum information.

**Fill in**:

#### Test 1: [Hypothesis being tested]
- **Test method**: [How to check - query, experiment, log inspection]
  -

- **Expected result if hypothesis true**:
  -

- **Actual result**:
  -

- **Conclusion**: ✅ Confirmed / ❌ Eliminated / ⚠️ Inconclusive

---

#### Test 2: [Hypothesis being tested]
- **Test method**:
  -

- **Expected result if hypothesis true**:
  -

- **Actual result**:
  -

- **Conclusion**: ✅ Confirmed / ❌ Eliminated / ⚠️ Inconclusive

---

(Repeat until root cause identified)

---

### Step 5: Identify Root Cause

**Goal**: Converge on the confirmed root cause

**Fill in**:

- **Root cause**: [What's actually causing the problem]
  -

- **Why this happened** (contributing factors):
  -

- **Why it wasn't caught earlier**:
  -

- **Evidence supporting this conclusion**:
  -
  -
  -

---

### Step 6: Fix and Verify

**Goal**: Apply fix and confirm resolution

**Fill in**:

- **Proposed fix**:
  -

- **Fix implementation** (what changed):
  -

- **Verification method** (how to confirm fix worked):
  -

- **Verification result**:
  - ✅ Fixed / ❌ Not fixed / ⚠️ Partially fixed

- **Monitoring plan** (prevent recurrence):
  -

---

## Success Criteria

- [ ] Root cause identified with supporting evidence
- [ ] Hypothesis testing was systematic (not random guessing)
- [ ] Fix applied and verified
- [ ] Confidence that problem won't immediately recur
- [ ] Documented for future reference (postmortem or IM)

---

## Common Pitfalls

- 🔴 **Stopping at first plausible cause**: Test multiple hypotheses, don't assume
- 🔴 **Confirmation bias**: Look for evidence that disproves, not just confirms
- 🔴 **Testing too broadly**: Design minimal, targeted tests
- 🔴 **Changing multiple things at once**: Can't tell what actually fixed it
- 🔴 **Not documenting**: Loses institutional knowledge for next time
- 🔴 **Skipping verification**: Fix might not actually work, or causes new issues

---

## Worked Example

**Scenario**: API response time spiked from 200ms to 2000ms

### Step 1: Observe Symptoms
- What's failing: API latency 10x increase
- When: Started at 2:00 PM today
- Where: /users endpoint specifically
- How often: Every request
- Changed: Deployed new feature at 1:30 PM
- Errors: None, just slow

### Step 2: Generate Hypotheses
1. New code has inefficient DB query - HIGH likelihood
2. Downstream service degraded - MEDIUM
3. Database load increased - MEDIUM
4. Network congestion - LOW

### Step 3: Predict Evidence
Hypothesis 1 (inefficient query):
- If true: Query execution time in logs would be high, DB CPU usage up
- If false: Query time normal, latency elsewhere

### Step 4: Test
Test 1: Check DB query execution time
- Method: SELECT * FROM pg_stat_statements WHERE query LIKE '%users%'
- Expected: >1500ms if hypothesis true
- Actual: Found query taking 1800ms (N+1 problem)
- Conclusion: ✅ Confirmed

### Step 5: Root Cause
- New code introduced N+1 query (loads users, then loops to load related data)
- Contributing factors: Missing eager loading, no query performance tests
- Not caught: Staging had small dataset, didn't reveal performance issue

### Step 6: Fix
- Added eager loading: User.includes(:profile, :settings)
- Verification: Response time back to 180ms
- Monitoring: Added query performance alerts

---

## Related

- **Frameworks**: Change Detection, Fault Isolation, Binary Search
- **IMs**: [[Process Smells]], [[Debugging Patterns]]
- **Other Templates**: [[5 Whys Root Cause Analysis]], [[Decision Pre-Mortem]]

---

*Remember: Debugging is about reducing uncertainty systematically, not guessing randomly. Good hypotheses are falsifiable, and good tests maximize information gain.*
