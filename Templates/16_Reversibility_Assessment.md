---
type: Template
domain: Decision Making
pattern: Assessing decision risk and optimizing speed vs thoroughness
framework: Reversibility Assessment (Two-Way Doors)
method_category: Decision Methods
context: Designing, Exploring
tags: #template #decision #risk #speed
---

# Reversibility Assessment Template

## When to Use This Template

- ✅ Deciding how much analysis to do before committing
- ✅ Balancing speed vs thoroughness
- ✅ Choosing between "move fast" vs "go slow and careful"
- ✅ Assessing risk before major decisions
- ✅ Preventing analysis paralysis OR reckless speed
- ✅ Examples: Architecture decisions, vendor selection, process changes, hiring, product launches

## Prerequisites

- Decision to be made (what are you choosing?)
- Basic understanding of options
- Ability to assess consequences of being wrong

---

## Core Principle

**Not all decisions deserve the same deliberation.**

**Two-Way Doors (Reversible)**:
- Make decision quickly
- Learn by doing
- Example: Try new tool for a sprint
- **Strategy: Bias toward speed**

**One-Way Doors (Irreversible)**:
- Go slow, gather data
- Use pre-mortem, scenario planning
- Example: Major vendor lock-in, cloud migration
- **Strategy: Bias toward thoroughness**

**Goal**: Match decision process to reversibility. Don't overthink reversible decisions. Don't rush irreversible ones.

---

## Template

### Step 1: Define the Decision

**Goal**: Clearly state what you're deciding

**Fill in**:

**Decision Statement**:
- What are you deciding?
-

**Options** (2-5 alternatives):
1.
2.
3.

**Decision timeline**:
- Deadline:
- Urgency:

**Who's affected**:
-

---

### Step 2: Assess Reversibility

**Goal**: Determine if this is a one-way or two-way door

**Instructions**: Answer these questions for each option

**Reversibility Test**:

| Question | Answer | Evidence |
|----------|--------|----------|
| **Can we reverse this decision?** | ☐ Yes ☐ No ☐ Partially | |
| **What's the cost to reverse?** | $[amount] + [time] + [effort] | |
| **How long until we'd know it's wrong?** | [Days/weeks/months/years] | |
| **What's locked in if we proceed?** | [Contracts, architecture, skills, etc.] | |
| **Could we run an experiment first?** | ☐ Yes ☐ No | |

**Reversibility Score** (rate 1-5):
- **5 = Fully reversible** (trivial to undo, no cost)
  - Example: Change button color, try new meeting format
- **4 = Mostly reversible** (some effort to undo, low cost)
  - Example: Adopt new internal tool, restructure team
- **3 = Partially reversible** (significant effort, moderate cost)
  - Example: Migrate to new database, hire new role
- **2 = Mostly irreversible** (very hard to undo, high cost)
  - Example: Vendor contract, major architecture, layoffs
- **1 = Fully irreversible** (can't undo, permanent consequences)
  - Example: Sell company, shut down product line, regulatory filing

**This decision is**:
- [ ] **Two-way door** (Score 4-5): Reversible, low cost to change
- [ ] **One-and-a-half-way door** (Score 3): Partially reversible, moderate cost
- [ ] **One-way door** (Score 1-2): Irreversible or very costly to reverse

---

### Step 3: Assess Impact if Wrong

**Goal**: Understand consequences of making the wrong choice

**Instructions**: Imagine you choose wrong. What happens?

**Fill in**:

**If we choose wrong**:

**Financial Impact**:
- Cost: $[amount]
- Lost opportunity: $[amount]
- Total: $[total financial impact]

**Time Impact**:
- Wasted time: [hours/weeks/months]
- Delay to goals: [timeline impact]

**Organizational Impact**:
- Team morale: [ ] None [ ] Minor [ ] Moderate [ ] Severe
- Reputation: [ ] None [ ] Minor [ ] Moderate [ ] Severe
- Relationships: [ ] None [ ] Minor [ ] Moderate [ ] Severe

**Technical Impact**:
- Technical debt: [ ] None [ ] Minor [ ] Moderate [ ] Severe
- System complexity: [ ] None [ ] Minor [ ] Moderate [ ] Severe
- Future flexibility: [ ] None [ ] Minor [ ] Moderate [ ] Severe

**Strategic Impact**:
- Competitive position: [ ] None [ ] Minor [ ] Moderate [ ] Severe
- Market opportunity: [ ] None [ ] Minor [ ] Moderate [ ] Severe

**Overall Impact if Wrong**:
- [ ] **Low**: Minor inconvenience, easy to recover
- [ ] **Medium**: Noticeable setback, takes effort to recover
- [ ] **High**: Major setback, significant damage
- [ ] **Critical**: Existential threat, company/project at risk

---

### Step 4: Map Decision to Matrix

**Goal**: Plot decision on reversibility vs impact matrix

**Instructions**: Use scores from Steps 2-3 to classify

**Decision Matrix**:

```
High Impact │
           │  🟥 SLOW         🟧 CAREFUL
           │  (One-way door,  (Two-way door,
           │   high impact)    high impact)
           │  Max analysis    Moderate analysis
           │  Pre-mortem      Quick experiment
           │
───────────┼─────────────────────────────────
           │  🟨 THOUGHTFUL   🟩 FAST
Low Impact │  (One-way door,  (Two-way door,
           │   low impact)    low impact)
           │  Some analysis   Minimal analysis
           │  Document        Just decide
           │
           └─────────────────────────────────
             Irreversible    Reversible
             (One-way)       (Two-way)
```

**This decision falls in**:
- [ ] 🟩 **FAST** (Reversible + Low Impact): Decide quickly, learn by doing
- [ ] 🟧 **CAREFUL** (Reversible + High Impact): Quick experiment, then commit
- [ ] 🟨 **THOUGHTFUL** (Irreversible + Low Impact): Some analysis, document reasoning
- [ ] 🟥 **SLOW** (Irreversible + High Impact): Maximum deliberation, pre-mortem, data gathering

---

### Step 5: Choose Decision Process

**Goal**: Match process to decision type

**Based on Step 4, follow appropriate path**:

---

#### **🟩 FAST Decisions** (Reversible + Low Impact)

**Process**:
1. [ ] Gather basic info (30 min - 2 hours)
2. [ ] Make call based on intuition/experience
3. [ ] Set review checkpoint (when will you revisit?)
4. [ ] Document decision briefly (1 paragraph why)
5. [ ] Move forward

**Timeline**: Hours to 1 day

**Don't**:
- ❌ Create decision matrix
- ❌ Involve many stakeholders
- ❌ Delay for perfect information

**Example**: Choose button placement on UI, pick meeting time, select library for small feature

---

#### **🟧 CAREFUL Decisions** (Reversible + High Impact)

**Process**:
1. [ ] Define success criteria clearly
2. [ ] Run small experiment or prototype (1-2 weeks)
3. [ ] Gather feedback/data from experiment
4. [ ] If successful, commit; if not, pivot quickly
5. [ ] Document learnings

**Timeline**: 1-3 weeks

**Don't**:
- ❌ Commit fully without testing
- ❌ Overthink the experiment (it's reversible!)

**Example**: Try new framework on one service, pilot new process with one team, A/B test new feature

---

#### **🟨 THOUGHTFUL Decisions** (Irreversible + Low Impact)

**Process**:
1. [ ] Gather information (1-2 days)
2. [ ] Consider alternatives systematically
3. [ ] Document reasoning (why this choice)
4. [ ] Get input from affected parties
5. [ ] Commit

**Timeline**: 2-5 days

**Don't**:
- ❌ Rush without documentation (future you will forget why)
- ❌ Overthink (impact is low even if wrong)

**Example**: Choose folder structure, select naming convention, pick communication tool for small team

---

#### **🟥 SLOW Decisions** (Irreversible + High Impact)

**Process**:
1. [ ] Frame decision clearly (use Problem Statement Canvas)
2. [ ] Identify all viable options (MECE)
3. [ ] Gather comprehensive data (weeks)
4. [ ] Run Pre-Mortem (imagine failure)
5. [ ] Use MCDA or Decision Matrix
6. [ ] Get stakeholder alignment
7. [ ] Sleep on it (literally—wait 24-48 hours)
8. [ ] Document decision + rationale extensively
9. [ ] Commit with confidence

**Timeline**: Weeks to months

**Don't**:
- ❌ Rush because of pressure (irreversible!)
- ❌ Decide alone (too risky)
- ❌ Skip documentation (critical for future)

**Example**: Choose cloud provider, select database architecture, hire executive, merge companies

---

### Step 6: Execute and Learn

**Goal**: Implement decision process and capture learnings

**Fill in**:

**Decision made**:
- Choice:
- Date:
- Process used: [ ] Fast [ ] Careful [ ] Thoughtful [ ] Slow

**Rationale** (why this choice):
-

**Success criteria** (how we'll know it worked):
- [ ]
- [ ]

**Review checkpoint** (when will we revisit this?):
- Date:
- What we'll evaluate:

**If it goes wrong, we will**:
-

---

## Success Criteria

- [ ] Decision classified correctly (one-way vs two-way)
- [ ] Impact assessed realistically
- [ ] Decision process matches decision type
- [ ] Fast decisions made quickly, slow decisions deliberated appropriately
- [ ] Reasoning documented for future reference
- [ ] No analysis paralysis on reversible decisions
- [ ] No reckless speed on irreversible decisions

---

## Common Pitfalls

🔴 **Treating all decisions the same**: Every decision gets a 3-hour meeting
- **Fix**: Use this template to right-size process. Most decisions are reversible!

🔴 **Overestimating irreversibility**: "We can never change databases!"
- **Fix**: Ask "Has anyone done this migration? What did it cost?" Often less scary than it feels.

🔴 **Underestimating lock-in**: "We can always migrate off AWS"
- **Fix**: Ask "What would it ACTUALLY take to migrate?" Include hidden costs (retraining, rebuild time, feature parity).

🔴 **Analysis paralysis on two-way doors**: Spending 2 weeks choosing a button color
- **Fix**: Set time limits. "30 minutes to decide, then commit."

🔴 **Reckless speed on one-way doors**: "Let's just try this vendor and see!"
- **Fix**: If reversing would take months and cost $$$$, slow down.

🔴 **Ignoring gradual lock-in**: "Just try AWS Lambda" → 3 years later, deeply entrenched
- **Fix**: Assess lock-in VELOCITY. How quickly does reversibility decrease?

---

## Worked Example

**Decision**: Should we adopt TypeScript for our JavaScript codebase?

**Step 2: Reversibility**:
- Can we reverse? **Partially** (can remove types, but effort grows over time)
- Cost to reverse: Moderate (rewrite type annotations, lose type safety benefits)
- Time to know if wrong: 2-3 months (team productivity, bug rates)
- What's locked in: Team learning curve, build tooling, dependencies
- Experiment possible? **Yes** (convert one module, measure impact)

**Reversibility Score**: **3** (Partially reversible, moderate cost)

**Step 3: Impact if Wrong**:
- Financial: Low (no vendor lock-in, just time investment)
- Time: Moderate (learning curve, slower development initially)
- Organizational: Low (team can learn TypeScript)
- Technical: Low-Medium (adds complexity, but improves type safety)
- Strategic: Low (not a competitive differentiator)

**Overall Impact**: **Medium**

**Step 4: Decision Matrix**:
- Reversibility: 3 (Partially reversible)
- Impact: Medium

**Classification**: **🟧 CAREFUL** (Reversible-ish + Medium Impact)

**Step 5: Decision Process**:
- **Experiment first**: Convert 1-2 modules to TypeScript
- **Measure**: Developer velocity, bug rate, team feedback
- **Timeline**: 2-week trial
- **Decision checkpoint**: After trial, commit or rollback

**Outcome**: Trial showed 30% fewer runtime type errors, team liked autocomplete. Impact was positive → Committed to gradual migration (not all-at-once).

**Key insight**: Treating this as reversible-ish allowed us to experiment rather than debate for months.

---

## Related

- **Frameworks**: Pre-Mortem (for one-way doors), Lean Startup (experiment on two-way doors), Risk Assessment
- **Templates**: [[08_Decision_PreMortem]] (use for 🟥 slow decisions), [[02_Multi_Criteria_Decision_Analysis]] (use for 🟨🟥 decisions)
- **Origin**: Jeff Bezos (Amazon) - "Most decisions are two-way doors"

---

## Tips

**Quick Reversibility Heuristics**:
- **Vendor contracts**: Usually one-way (cancellation penalties, switching costs)
- **Open source tools**: Usually two-way (can fork or replace)
- **Hiring**: One-way (firing is costly and painful)
- **Architecture**: Depends (microservices more reversible than monolith choices)
- **Feature launches**: Mostly two-way (can deprecate) unless customer expectations set
- **Process changes**: Very two-way (just change the process back)

**Common Mistake**:
Thinking "We can reverse it in theory" vs "We WOULD reverse it in practice"
- Theory: "We can rewrite the codebase"
- Practice: "No one will prioritize a full rewrite"

**Reality check**: Would you ACTUALLY reverse this if it failed? Or would you live with it?
