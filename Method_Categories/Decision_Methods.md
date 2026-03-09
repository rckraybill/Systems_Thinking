# Method Category: Decision Methods

**Thinking Type:** Convergent, Critical

**Question Answered:** "Which option should we choose? How do we evaluate tradeoffs?"

**When to Use:** Have multiple options, need to choose one

---

## 🎯 What Are Decision Methods?

Decision methods help you **evaluate options, make tradeoffs explicit, and choose with confidence** when facing uncertainty or multiple alternatives.

**Convergent thinking:** Narrowing from many options to one choice
**Critical thinking:** Evaluating quality, finding flaws, assessing merit

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on convergent/critical thinking.**

Use these when you need to:

- ✅ Choose between multiple approaches or options
- ✅ Make tradeoffs explicit and systematic
- ✅ Reduce bias in decision-making
- ✅ Communicate decision rationale
- ✅ Evaluate risks before committing
- ✅ Prioritize work or features

---

## 🗺 When to Use Decision Methods

Decision methods appear primarily in these contexts:

| Context | Why Decide? | What You're Deciding |
|--------|-------------|---------------------|
| **[Exploring](../Contexts/Exploring.md)** | Choose approach after exploration | Which framework, which direction, which hypothesis |
| **[Designing](../Contexts/Designing.md)** | Choose how to structure work | Planning format, task priorities, risk mitigation |

Sometimes used in:
- **Building** - Mid-execution decisions (implementation approach, architecture choice)
- **Documentation** - Format selection, what to document

---

## 🛠 The Decision Methods

### 1. Multi-Criteria Decision Analysis (MCDA)

**What it is:** Systematic evaluation of options against weighted criteria.

**When to use:**
- Multiple options to compare
- Multiple factors matter (not just one dimension)
- Need to make tradeoffs explicit
- "Which option is best overall?"

**How it works:**
1. **Define alternatives** (MECE: mutually exclusive, collectively exhaustive)
2. **Identify criteria** (what matters for this decision?)
3. **Assign weights** (how important is each criterion?)
4. **Score each option** (how well does it meet each criterion?)
5. **Calculate weighted scores**
6. **Analyze results** (what insights emerge?)

**Example:**
```
Choosing a database:
Criteria (weight):
- Performance (0.3)
- Cost (0.2)
- Developer experience (0.25)
- Scalability (0.25)

Options:
- PostgreSQL
- MongoDB
- DynamoDB

Score each option 1-5 per criterion
→ Calculate weighted total
→ Winner: PostgreSQL (3.8)
```

**Outputs:**
- Quantified comparison
- Visible tradeoffs
- Decision rationale

**Template:** [02_Multi_Criteria_Decision_Analysis.md](../Templates/02_Multi_Criteria_Decision_Analysis.md)

**Skill:** `/decision-matrix` - Multi-method decision analysis

---

### 2. Pre-Mortem (Prospective Hindsight)

**What it is:** Imagine the decision failed, then work backward to identify what went wrong.

**When to use:**
- Before committing to a decision
- Evaluating risks
- Identifying blind spots
- "What could go wrong?"

**How it works:**
1. **Assume the decision failed** (imagine worst outcome)
2. **Write the story** of how it failed
3. **Identify failure causes** (what went wrong?)
4. **Assess likelihood** (how probable is each cause?)
5. **Design mitigations** (how to prevent or reduce risk?)

**Example:**
```
Decision: Rewrite the authentication system

Pre-mortem:
"The rewrite failed. We had to roll back after 3 months."

Why?
- Underestimated complexity (high likelihood)
- Breaking changes to existing integrations (medium)
- Security vulnerabilities introduced (low but high impact)

Mitigations:
- Run parallel systems during transition
- Create comprehensive integration tests
- Security audit before launch
```

**Outputs:**
- Risk inventory
- Mitigation strategies
- Failure scenarios

**Template:** [08_Decision_PreMortem.md](../Templates/08_Decision_PreMortem.md)

---

### 3. Reversibility Assessment

**What it is:** Evaluate how hard it is to undo a decision if it's wrong.

**When to use:**
- Choosing between options with different commitment levels
- Deciding how much analysis to do upfront
- Risk management
- "How stuck will we be if this is wrong?"

**How it works:**
1. **Classify decision by reversibility:**
   - **Type 1 (One-way door)**: Hard/impossible to reverse → Need thorough analysis
   - **Type 2 (Two-way door)**: Easy to reverse → Can decide quickly, learn, adjust
2. **For each option, ask:**
   - How much effort to reverse?
   - What gets locked in?
   - What's the exit cost?
3. **Weight reversibility in decision**

**Example:**
```
Decision: Choose programming language for new service

Option A: Java
- Reversibility: LOW (infrastructure, team skills, libraries locked in)
- → Need careful evaluation

Option B: Python
- Reversibility: MEDIUM (can rewrite if needed, but costly)
- → Can try and learn, but not trivial to change

Decision: Reversibility matters, so do thorough evaluation
```

**Outputs:**
- Reversibility classification
- Decision confidence level
- Analysis depth needed

**Related framework:**
- Jeff Bezos "Type 1 vs Type 2" decisions
- Real options theory

---

### 4. Decision Trees

**What it is:** Visual representation of decision paths, outcomes, and probabilities.

**When to use:**
- Sequential decisions (decision → outcome → next decision)
- Probabilistic outcomes
- Complex decision chains
- "What are all the possible paths?"

**How it works:**
1. **Start with initial decision** (square node)
2. **Branch by options** (each branch = one choice)
3. **Add chance nodes** (circle nodes for probabilistic outcomes)
4. **Assign probabilities** to chance branches
5. **Calculate expected values** (work backward from leaves)
6. **Choose path with best expected value**

**Example:**
```
Decision: Build feature in-house vs buy solution

Build in-house
├─ Success (60%) → Value: $100k
└─ Failure (40%) → Value: -$50k
Expected value: $40k

Buy solution
├─ Works well (80%) → Value: $60k
└─ Needs customization (20%) → Value: $20k
Expected value: $52k

→ Buy solution (higher expected value)
```

**Outputs:**
- Decision path visualization
- Expected values
- Optimal choice

**Use when:** Decisions involve uncertainty and sequential choices

---

### 5. Prioritization Frameworks

**What it is:** Systematic ranking of options by importance/urgency/value.

**When to use:**
- Too many options, need to pick which to do first
- Resource constraints (can't do everything)
- Roadmap planning
- "What should I do first?"

**Common frameworks:**

#### Eisenhower Matrix (Urgent/Important)
```
            Important
         Yes    |    No
    Yes   Do   | Delegate
Urgent
    No   Plan  | Eliminate
```

#### Value/Effort Matrix
```
         High Value
         +--------+
         | Do     | Quick Wins
Effort   | Later  | Do First
         +--------+
         Low Value
```

#### RICE Scoring
- **Reach**: How many people affected?
- **Impact**: How much impact per person?
- **Confidence**: How sure are you?
- **Effort**: How much work?
- Score = (Reach × Impact × Confidence) / Effort

**Outputs:**
- Ranked list
- Priority buckets
- Clear next actions

---

### 6. Constraint-Based Elimination

**What it is:** Narrow options by applying hard constraints first.

**When to use:**
- Many options to filter
- Clear non-negotiable requirements
- "What can we rule out immediately?"

**How it works:**
1. **List all constraints** (hard requirements, deal-breakers)
2. **Apply constraints** to eliminate options
3. **Remaining options** → Use other decision methods

**Example:**
```
Choosing a cloud provider:

Constraints:
- Must support region: Europe (GDPR)
- Must have managed Kubernetes
- Budget < $5k/month

Eliminated:
- Provider A (no Europe region)
- Provider B (no managed K8s)

Remaining: Provider C, Provider D
→ Use MCDA to choose between them
```

**Outputs:**
- Reduced option set
- Explicit constraints
- Simpler decision

---

## 🧭 Choosing the Right Decision Method

Use this decision tree:

```
START: What kind of decision?

├─ "Compare multiple options on multiple factors"
│  └─ → Multi-Criteria Decision Analysis (MCDA)

├─ "Identify risks before committing"
│  └─ → Pre-Mortem

├─ "Evaluate commitment level"
│  └─ → Reversibility Assessment

├─ "Sequential decisions with uncertainty"
│  └─ → Decision Trees

├─ "Prioritize many options"
│  └─ → Prioritization Frameworks

└─ "Eliminate options by hard constraints"
   └─ → Constraint-Based Elimination
```

**You can combine methods:** Use constraint-based elimination first, then MCDA on remaining options, then pre-mortem on the winner.

---

## 🔄 Common Decision Workflows

### Workflow 1: Major Decision (High Stakes)
```
1. Constraint-Based Elimination
   └─ Filter to viable options
2. Multi-Criteria Decision Analysis
   └─ Quantify tradeoffs
3. Reversibility Assessment
   └─ Evaluate commitment level
4. Pre-Mortem
   └─ Identify risks
5. → Make decision with confidence
```

### Workflow 2: Quick Decision (Low Stakes)
```
1. Reversibility Assessment
   └─ Is this reversible?
      ├─ Yes → Decide quickly, learn, adjust
      └─ No → Use thorough analysis
```

### Workflow 3: Roadmap Planning
```
1. Constraint-Based Elimination
   └─ Remove non-viable options
2. Prioritization Framework (RICE)
   └─ Rank remaining options
3. → Build roadmap from ranked list
```

---

## 🧠 Decision Lenses for Decisions

### 🟢 Patterns
- **Recurring decision types** (build vs buy, speed vs quality)
- **Common tradeoff dimensions** (cost, time, complexity, risk)
- **Decision archetypes** (strategic, tactical, operational)

### 🟡 Tensions
- **Speed vs Thoroughness** (decide fast vs analyze deeply)
- **Consensus vs Autocracy** (involve many vs decide unilaterally)
- **Data vs Intuition** (quantify everything vs trust gut)
- **Perfect vs Good Enough** (optimal choice vs satisficing)

### 🔵 Levers
- **Analysis depth** (how thorough to be)
- **Stakeholder involvement** (who decides)
- **Criteria weights** (what matters most)
- **Risk tolerance** (conservative vs aggressive)

### 🔴 Smells
- **Analysis paralysis** (deciding forever, never acting)
- **Premature commitment** (deciding without sufficient information)
- **Hidden assumptions** (unstated beliefs driving decision)
- **Confirmation bias** (only seeking supporting evidence)
- **Sunk cost fallacy** (staying committed because already invested)
- **HIPPO decision** (Highest Paid Person's Opinion wins without analysis)

### 🟣 Revisit Triggers
- **New information** changes the landscape
- **Assumptions violated** (what we bet on didn't hold)
- **Outcome is worse than expected**
- **Better option discovered**

---

## 📚 Related Resources

### Reference Docs
- [Domain Theories and Frameworks](../_Reference/Domain Theories and Frameworks.md) - Decision theory deep dive
- [Problem Pattern Taxonomy](../_Reference/Problem Pattern Taxonomy.md) - Decision as problem pattern

### Templates
- **[02_Multi_Criteria_Decision_Analysis.md](../Templates/02_Multi_Criteria_Decision_Analysis.md)** - MCDA template ⭐
- **[08_Decision_PreMortem.md](../Templates/08_Decision_PreMortem.md)** - Pre-mortem template ⭐

### Skills
- **`/decision-matrix`** - Multi-method decision analysis ⭐
- `/start-problem` - Framework-guided decision-making

### Contexts That Use Decisions
- [Exploring](../Contexts/Exploring.md) - Choose approach
- [Designing](../Contexts/Designing.md) - Choose format, prioritize work

---

## 💡 Tips for Better Decisions

**Before deciding:**
1. **Frame the decision clearly** - What exactly are you choosing?
2. **Identify constraints first** - What's non-negotiable?
3. **Generate diverse options** - Don't just pick from what's obvious
4. **Make criteria explicit** - What really matters?

**During decision-making:**
- **Separate generation from evaluation** - Brainstorm first, judge later
- **Quantify when possible** - Numbers reveal tradeoffs
- **Check for bias** - Are you favoring status quo? Seeking confirming evidence?
- **Consider reversibility** - How stuck will you be?

**After deciding:**
- **Document rationale** - Why did you choose this?
- **Set review trigger** - When will you revisit this?
- **Monitor assumptions** - What are you betting on?
- **Prepare to pivot** - If reversible, be ready to change course

**When stuck:**
- Sleep on it (let subconscious process)
- Flip a coin and notice your emotional reaction
- Imagine explaining the decision in 6 months
- Ask "What would I advise a friend to do?"

---

## 🎯 Decision Confidence Levels

Not all decisions need the same rigor:

| Stakes | Reversibility | Method |
|--------|---------------|--------|
| **High stakes, irreversible** | Hard to undo | Full workflow (MCDA + Pre-mortem + etc.) |
| **High stakes, reversible** | Can undo | MCDA or Decision Tree |
| **Low stakes, irreversible** | Hard to undo | Reversibility check + Pre-mortem |
| **Low stakes, reversible** | Can undo | Decide quickly, learn, adjust |

**Match analysis effort to decision importance.**

---

**Next:** After making a decision, typically move to [Designing](../Contexts/Designing.md) to structure the chosen approach, or [Building](../Contexts/Building.md) to execute.
