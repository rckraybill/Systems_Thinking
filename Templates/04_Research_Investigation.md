---
type: Template
domain: Research & Analysis
pattern: Investigating unknowns, technology evaluation, landscape analysis
framework: Reduction of Unknowns (Rumsfeld Matrix)
tags: #template #research #investigation
---

# Research Investigation Template

## When to Use This Template

- ✅ Evaluating unfamiliar technology or approach
- ✅ Investigating a new problem domain
- ✅ Due diligence on vendor/tool/framework
- ✅ Exploring "unknown unknowns" (don't know what you don't know)
- ✅ Need systematic research plan (not random Googling)

## Prerequisites

- Clear research objective (what question are you answering?)
- Time allocated for investigation
- Access to information sources (docs, experts, trial access)

---

## Template

### Step 1: Define Research Objective

**Goal**: Clarify what you're trying to learn

**Fill in**:

- **Research Question**: [What are you trying to answer?]
  -

- **Decision Context**: [What decision does this research inform?]
  -

- **Success Criteria**: [How will you know research is sufficient?]
  -

- **Time Budget**: [How long to invest in research?]
  -

---

### Step 2: Classify Knowns and Unknowns

**Goal**: Map out knowledge landscape (Rumsfeld Matrix)

#### Known Knowns (Facts You Have)
**What do you already know for certain?**

-
-
-

#### Known Unknowns (Specific Questions)
**What questions can you articulate?**

1.
2.
3.
4.
5.

#### Unknown Unknowns (Exploration Zones)
**What areas should you scan for surprises?**

-
-
-

---

### Step 3: Research Strategy

**Goal**: Choose approach based on knowledge state

**For Known Unknowns** (targeted research):
- [ ] Specific questions to answer: [List from above]
- [ ] Information sources: [Docs, experts, trials, case studies]
- [ ] Research method: [Read, interview, experiment, analyze]

**For Unknown Unknowns** (exploration):
- [ ] Breadth-first scan: [Survey landscape, many sources]
- [ ] Areas to explore: [List from above]
- [ ] Scanning method: [Literature review, expert interviews, community forums]

---

### Step 4: Execute Research (Known Unknowns)

**Goal**: Answer specific questions systematically

#### Question 1: [Restate question]

**Hypothesis**: [What do you expect to find?]
-

**Information Sources**:
-
-

**Findings**:
-

**Confidence**: [High / Medium / Low]

**Supporting Evidence**:
-

---

#### Question 2: [Restate question]

**Hypothesis**:
-

**Information Sources**:
-

**Findings**:
-

**Confidence**: [High / Medium / Low]

**Supporting Evidence**:
-

---

(Repeat for each known unknown)

---

### Step 5: Execute Exploration (Unknown Unknowns)

**Goal**: Scan for surprises and things you didn't know to ask

#### Exploration Zone 1: [Area]

**What I expected to find**:
-

**What I actually found**:
-

**Surprises** (things I didn't anticipate):
-

**New questions raised**:
-

---

#### Exploration Zone 2: [Area]

**What I expected to find**:
-

**What I actually found**:
-

**Surprises**:
-

**New questions raised**:
-

---

(Repeat for each exploration zone)

---

### Step 6: Evidence Quality Assessment

**Goal**: Evaluate reliability of findings

**For each key finding, assess evidence quality**:

| Finding | Evidence Type | Quality | Notes |
|---------|---------------|---------|-------|
| [Finding 1] | [Blog / Paper / Expert / Trial] | [High/Med/Low] | |
| [Finding 2] | | | |
| [Finding 3] | | | |

**Evidence Hierarchy** (strongest → weakest):
1. ✅ Direct experimentation (tried it ourselves)
2. ✅ Systematic reviews / meta-analyses
3. ⚠️ Case studies from similar context
4. ⚠️ Expert opinion
5. ❌ Anecdotal evidence / marketing claims

---

### Step 7: Synthesis & Recommendations

**Goal**: Convert findings into actionable insights

**Summary of Findings** (3-5 key takeaways):
1.
2.
3.
4.
5.

**Recommendation**:
-

**Confidence Level**: [High / Medium / Low]
-

**Key Risks / Uncertainties**:
-

**What would increase confidence**:
-

---

### Step 8: Knowledge Capture

**Goal**: Document for future reference and decision-making

**Create IMs for**:
- [ ] Key findings (reusable insights)
- [ ] Decision rationale (why this recommendation)
- [ ] Patterns discovered (applicable elsewhere)
- [ ] Lessons learned (what would you do differently)

**Revisit Triggers** (when to re-research):
- [Condition 1]
- [Condition 2]

---

## Success Criteria

- [ ] Known unknowns answered with evidence
- [ ] Unknown unknowns explored (found surprises or confirmed expectations)
- [ ] Evidence quality assessed (not just accepting claims)
- [ ] Findings synthesized into actionable recommendation
- [ ] Confidence level and risks clearly stated
- [ ] Knowledge captured for future reference

---

## Common Pitfalls

- 🔴 **Confirmation bias**: Only seeking evidence that supports preferred option
- 🔴 **Analysis paralysis**: Research forever, never decide
- 🔴 **Surface research**: Only reading marketing materials, not trying it
- 🔴 **Ignoring unknowns**: Not exploring beyond initial questions
- 🔴 **No evidence assessment**: Treating all sources as equally reliable
- 🔴 **Not documenting**: Losing findings when decision time comes

---

## Worked Example

**Objective**: Evaluate Kubernetes vs Cloud Run for new service

### Known Knowns:
- Team knows Docker
- Service is stateless, low traffic initially
- Budget constraint: <$500/month

### Known Unknowns:
1. What's operational overhead for Kubernetes? → Research: 2-3 engineers needed
2. What's cost at our scale? → Found: K8s ~$300/mo, Cloud Run ~$50/mo
3. Can Cloud Run handle our requirements? → Tested: Yes, meets needs

### Unknown Unknowns (Exploration):
- Expected: straightforward choice
- Found: Cloud Run vendor lock-in risk (GCP-specific)
- Found: K8s ecosystem is massive, steep learning curve
- Surprise: Cloud Run has cold start latency we didn't anticipate

### Evidence Quality:
- Cost estimates: HIGH (actual pricing calculator)
- Operational overhead: MEDIUM (based on case studies, not direct experience)
- Lock-in risk: MEDIUM (theoretical, depends on future needs)

### Recommendation: **Cloud Run**
- Confidence: HIGH for first 6 months, MEDIUM for long term
- Rationale: Lower cost, lower ops overhead, meets current needs
- Risk: Vendor lock-in if we outgrow Cloud Run
- Mitigation: Design with abstraction layer, revisit in 6 months

---

## Related

- **Frameworks**: Scientific Method, Evidence Hierarchy, Breadth-First Search
- **IMs**: [[Research Methods]], [[Evidence Assessment]]
- **Other Templates**: [[Multi-Criteria Decision Analysis]], [[Problem Statement Canvas]]

---

*Remember: Good research converts unknowns into knowns systematically. Balance depth (answering specific questions) with breadth (scanning for surprises). Know when to stop researching and start deciding.*
