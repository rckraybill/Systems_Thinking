# Decision Matrix - Multi-Method Decision Analysis

## Purpose
Evaluate decisions using multiple decision-making frameworks. Makes trade-offs explicit, improves decision quality, and teaches decision-making methodologies.

## Instructions

### 1. Define the Decision Problem

**Input format:**
```
Problem: [Short description]
Context: [Why this matters, constraints, stakeholders]
Options: [List of alternatives - or say "help me identify"]
Timeline: [When decision needed]
```

**Example:**
```
Problem: Choose database for new microservice
Context: Need high throughput, team knows SQL, budget conscious
Options: PostgreSQL, MySQL, DynamoDB, MongoDB
Timeline: Need to decide by end of sprint
```

### 2. Research & Frame the Decision

**Phase A: Clarify the Problem**
- What are we really deciding? (surface vs deep problem)
- What would "good" look like? (success criteria)
- What are the constraints? (budget, time, skills, compatibility)
- Who's affected? (stakeholders)
- What's reversible vs irreversible? (decision weight)

**Phase B: Identify Options**
If not provided, research:
- What are the standard options? (industry norm)
- What are the alternatives? (unconventional approaches)
- Is "do nothing" an option? (status quo)
- Can we combine options? (hybrid approach)

Aim for 3-5 options (not too many, not too few).

**Phase C: Define Evaluation Criteria**
What matters for this decision?
- Technical criteria (performance, scalability, reliability)
- Team criteria (skills, learning curve, maintainability)
- Business criteria (cost, time to market, risk)
- Strategic criteria (alignment, future-proofing, vendor lock-in)

Aim for 4-8 criteria (not too many).

### 3. Apply Multiple Decision Methods

**Run these frameworks in parallel:**

#### Method 1: Weighted Decision Matrix
**Best for:** Quantitative decisions with clear criteria

```markdown
## Weighted Decision Matrix

### Criteria & Weights
| Criterion | Weight | Why this weight? |
|-----------|--------|------------------|
| Performance | 30% | Critical for user experience |
| Cost | 25% | Budget constrained |
| Team Skill | 20% | Faster delivery |
| Scalability | 15% | Future growth |
| Community | 10% | Support matters |

### Scoring (1-10)
| Option | Performance | Cost | Skill | Scalability | Community | **Weighted Score** |
|--------|------------|------|-------|-------------|-----------|-------------------|
| PostgreSQL | 8 | 9 | 9 | 7 | 9 | **8.15** ✓ |
| MySQL | 7 | 9 | 9 | 6 | 8 | 7.60 |
| DynamoDB | 9 | 5 | 4 | 10 | 6 | 6.95 |
| MongoDB | 7 | 7 | 6 | 8 | 7 | 7.05 |

### Winner: PostgreSQL (8.15)
```

---

#### Method 2: Pros/Cons Analysis
**Best for:** Qualitative tradeoffs, nuanced decisions

```markdown
## Pros/Cons Analysis

### PostgreSQL
**Pros:**
- Team already experts (zero learning curve)
- Mature ecosystem (tooling, extensions)
- ACID guarantees (data integrity)
- Cost-effective (open source, cheap hosting)

**Cons:**
- Harder to scale horizontally (vs NoSQL)
- Complex queries can be slow
- Requires careful schema design upfront

**Key Tradeoff:** Familiarity & reliability vs scalability ceiling
```

Repeat for each option.

---

#### Method 3: Decision Tree (Binary Elimination)
**Best for:** Narrowing options quickly

```markdown
## Decision Tree

Need NoSQL flexibility?
├─ YES → Consider MongoDB or DynamoDB
│   └─ Need managed service?
│       ├─ YES → DynamoDB ✓
│       └─ NO → MongoDB
└─ NO → Consider PostgreSQL or MySQL
    └─ Team expertise?
        ├─ PostgreSQL → PostgreSQL ✓
        └─ MySQL → MySQL

Result: PostgreSQL or DynamoDB (depending on data model)
```

---

#### Method 4: Regret Minimization
**Best for:** Long-term, high-stakes decisions

```markdown
## Regret Minimization

**Question:** Which decision would I regret LEAST in 5 years?

### Scenario Analysis
1. **If I choose PostgreSQL:**
   - Regret if: We need to scale horizontally (migration pain)
   - No regret if: Relational model fits perfectly

2. **If I choose DynamoDB:**
   - Regret if: Team struggles with NoSQL, costs balloon
   - No regret if: We scale massively, AWS ecosystem helps

### Regret Score (1-10, lower = less regret)
- PostgreSQL: 3/10 (low regret, safe choice)
- MySQL: 4/10 (similar to PG but less familiar)
- DynamoDB: 6/10 (higher risk, higher regret if wrong)
- MongoDB: 5/10 (learning curve + hosting)

**Minimizes regret:** PostgreSQL
```

---

#### Method 5: First Principles Thinking
**Best for:** Challenging assumptions, finding creative options

```markdown
## First Principles Analysis

**What are we REALLY trying to do?**
Store and query structured data reliably and fast.

**What MUST be true?**
- Data persists (durability)
- Queries complete in < 100ms (performance)
- Team can operate it (maintainability)

**What are we ASSUMING?**
- Assumption: We need a traditional database
- Challenge: Could we use event sourcing + projections?
- Challenge: Could we use embedded SQLite for now?

**Alternative approaches:**
- Start with SQLite (defer decision, reversible)
- Use event store + read models (different paradigm)
- Use managed service (trade cost for simplicity)

**Insight:** Maybe start simple (SQLite), migrate later if needed.
```

---

#### Method 6: Pre-Mortem Analysis
**Best for:** Risk identification, avoiding blind spots

```markdown
## Pre-Mortem: "It's 2027, the decision failed. Why?"

### PostgreSQL Failed Because:
- We hit scaling limits at 10M users
- Complex queries slowed down significantly
- Migration to sharded setup was painful

### DynamoDB Failed Because:
- Team never learned DynamoDB patterns
- Costs spiraled (pay per request)
- Lack of transactions caused data inconsistencies

### Mitigation:
- PostgreSQL: Design for horizontal scaling from day 1
- DynamoDB: Invest in training, set cost alarms, use transactions
```

---

#### Method 7: Opportunity Cost
**Best for:** Understanding what you're giving up

```markdown
## Opportunity Cost Analysis

**If I choose PostgreSQL:**
- Give up: NoSQL flexibility, easy horizontal scaling
- Gain: Team velocity, reliability, ecosystem

**If I choose DynamoDB:**
- Give up: Team expertise, complex queries, cost predictability
- Gain: Scalability, managed service, AWS integration

**Which opportunity cost is acceptable?**
PostgreSQL cost is acceptable (we can scale vertically for now)
DynamoDB cost is NOT acceptable (team velocity matters more)
```

---

### 4. Synthesize Results

**Cross-Method Comparison:**

| Method | Winner | Key Insight |
|--------|--------|-------------|
| Weighted Matrix | PostgreSQL (8.15) | Best overall score |
| Pros/Cons | PostgreSQL | Familiarity wins |
| Decision Tree | PostgreSQL | Matches criteria |
| Regret Minimization | PostgreSQL | Lowest regret |
| First Principles | SQLite → PostgreSQL | Start simple |
| Pre-Mortem | PostgreSQL (with caution) | Mitigate scaling risk |
| Opportunity Cost | PostgreSQL | Acceptable tradeoffs |

**Consensus: PostgreSQL** (6/7 methods)

---

### 5. Final Recommendation

```markdown
## Decision Recommendation

### Choice: PostgreSQL

### Rationale:
1. Team expertise → faster delivery, lower risk
2. Relational model fits use case
3. Mature ecosystem → reliable, well-supported
4. Cost-effective → open source, cheap hosting
5. Acceptable tradeoffs → scalability can be addressed later

### Confidence Level: High (6/7 methods agree)

### Mitigations:
- Design schema for vertical scaling (partitioning)
- Monitor query performance (avoid N+1)
- Plan for horizontal scaling if needed (Citus, sharding)
- Set up read replicas early

### Reversibility: Medium
- Can migrate to another SQL DB easily (MySQL)
- Can migrate to NoSQL later (but painful)
- Not locked in permanently

### Decision Owner: [Name]
### Date: 2026-02-27
### Review Date: 2027-02-27 (check if scaling is an issue)
```

---

### 6. Learning Capture

**What did you learn about decision-making?**

```markdown
## Decision-Making Lessons

### What Worked:
- Multiple methods revealed consensus (high confidence)
- Pre-mortem identified scaling risk early
- First principles challenged "need database" assumption

### What Didn't Work:
- Weighted matrix felt arbitrary (hard to pick weights)
- Regret minimization hard to score objectively

### For Next Time:
- Start with first principles (challenge assumptions)
- Use pre-mortem always (uncover risks)
- Weighted matrix good for tie-breakers, not primary

### Methodology Rating:
| Method | Usefulness (1-10) | When to Use Again |
|--------|-------------------|-------------------|
| Weighted Matrix | 7/10 | Quantitative decisions |
| Pros/Cons | 9/10 | Always (quick framing) |
| Decision Tree | 8/10 | Many options to narrow |
| Regret Minimization | 6/10 | High-stakes, long-term |
| First Principles | 10/10 | Always (challenge assumptions) |
| Pre-Mortem | 9/10 | Always (uncover risks) |
| Opportunity Cost | 8/10 | When tradeoffs unclear |
```

---

## Output Format

**Complete Decision Analysis Document:**

```
Decision_[ProblemName]_[Date].md

Sections:
1. Problem Definition
2. Research & Framing
3. Method 1: Weighted Matrix
4. Method 2: Pros/Cons
5. Method 3: Decision Tree
6. Method 4: Regret Minimization
7. Method 5: First Principles
8. Method 6: Pre-Mortem
9. Method 7: Opportunity Cost
10. Synthesis & Recommendation
11. Learning Capture
```

**Location:**
- Save to: `_Work/Decisions/` (active decisions)
- Archive to: `_Generic_Theory/Decision_Making/` (after implementation, as reference)

---

## Usage Examples

**Full analysis:**
```bash
/decision-matrix "Choose database for microservice"
# Runs all 7 methods, creates full report
```

**Quick analysis (fewer methods):**
```bash
/decision-matrix "Should we refactor or rewrite?" --methods "pros-cons,regret,first-principles"
# Runs only 3 methods
```

**Interactive mode:**
```bash
/decision-matrix
# Will prompt for: problem, context, options, criteria
```

**Template only (fill it yourself):**
```bash
/decision-matrix --template
# Creates blank template with all methods
```

---

## Tips

**Choosing Methods:**
- **Always use:** Pros/Cons, First Principles, Pre-Mortem (core 3)
- **Quantitative decisions:** Add Weighted Matrix
- **Many options:** Add Decision Tree
- **High stakes:** Add Regret Minimization
- **Unclear tradeoffs:** Add Opportunity Cost

**Avoiding Analysis Paralysis:**
- Don't use all 7 methods for small decisions
- Set time limit (1 hour for medium decisions)
- If methods disagree, dig into WHY
- If methods agree, decide quickly

**Increasing Confidence:**
- More methods agree → higher confidence
- Methods disagree → more research needed
- Weak signals → reversible decision, move fast
- Strong signals → high confidence, document why

**For Learning:**
- Note which methods were most useful
- Track which methods revealed insights
- Build intuition over time
- Adapt methods to your style

---

## Decision Method Reference

### When to Use Each Method:

| Method | Best For | Time | Difficulty |
|--------|----------|------|------------|
| **Weighted Matrix** | Quantitative, clear criteria | 20min | Medium |
| **Pros/Cons** | Quick framing, qualitative | 10min | Easy |
| **Decision Tree** | Many options, binary choices | 15min | Easy |
| **Regret Minimization** | Long-term, high stakes | 15min | Medium |
| **First Principles** | Challenging assumptions | 20min | Hard |
| **Pre-Mortem** | Risk identification | 15min | Medium |
| **Opportunity Cost** | Understanding tradeoffs | 10min | Easy |

---

## Philosophy

**Good decisions come from good process, not gut feelings.**

Decision-making is a learnable skill. Each decision:
- Teaches you about the problem domain
- Improves your methodology
- Builds decision-making intuition
- Documents reasoning for later

**Key principles:**
1. **Make implicit explicit**: Write down reasoning
2. **Challenge assumptions**: Use first principles
3. **Identify risks**: Use pre-mortem
4. **Show your work**: Multiple methods reveal blind spots
5. **Learn from it**: Capture what worked

**Bad decisions usually come from:**
- Hidden assumptions
- Unclear criteria
- Single perspective (one method)
- No risk analysis
- Rushed process

**Test:** Can you explain your decision to a skeptic and defend it?

---

## Time Estimates

- **Quick decision** (2-3 methods): 30-45 minutes
- **Medium decision** (4-5 methods): 1-2 hours
- **Major decision** (all 7 methods): 2-3 hours
- **Template creation**: 5 minutes

**Return on investment:**
- Prevents expensive mistakes
- Documents reasoning (for later review)
- Teaches decision-making
- Increases confidence

**Rule:** Spend time proportional to decision reversibility and impact.

---

## Integration

**Works well with:**
- Problem Pattern Taxonomy (recognize decision patterns)
- Method Alternatives (choose decomposition method)
- Feedback Log (track decision quality over time)

**When to use:**
- Architecture decisions
- Technical choices (frameworks, databases, tools)
- Process decisions (workflows, methodologies)
- Strategic decisions (roadmap, priorities)
- Career decisions (job offers, projects)

**When NOT to use:**
- Trivial decisions (analysis paralysis)
- Obvious decisions (waste of time)
- Decisions already made (retrospective justification)
- Decisions others will make (respect boundaries)

---

## Advanced: Build Decision Library

After using this skill 5-10 times:

**Extract patterns:**
- Common decision types (database choice, architecture pattern, etc.)
- Reusable criteria
- Typical tradeoffs
- Best methods for each type

**Create templates:**
```
Decision_Template_Database_Choice.md
Decision_Template_Architecture_Pattern.md
Decision_Template_Framework_Selection.md
```

**Build intuition:**
- Which methods work for you
- Which reveal insights
- Which are worth the time
- Your decision-making style
