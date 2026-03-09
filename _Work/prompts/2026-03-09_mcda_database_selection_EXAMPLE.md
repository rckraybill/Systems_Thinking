---
task_type: decision_analysis
framework: Multi-Criteria Decision Analysis (MCDA)
template: Templates/02_Multi_Criteria_Decision_Analysis.md
created: 2026-03-09
context: Designing
problem_pattern: Multiple options with competing criteria
project: Analytics Platform
deadline: 2026-03-15
---

# Database Selection Using MCDA

## What We're Doing
Choose optimal database from 3 alternatives (PostgreSQL, MongoDB, DynamoDB) for new analytics platform.

## Why It Matters
- **Project:** New analytics platform launch for customer behavior analysis
- **Timeline:** Decision needed by March 15 for Q2 launch
- **Impact:** Foundation for data architecture - affects cost, team velocity, and scalability for 2+ years
- **Stakeholders:** Engineering (implementation), Finance (budget), Operations (maintenance), Product (features)

## What We Have
**Alternatives:**
1. **PostgreSQL (self-hosted)** - Open source relational database on AWS EC2
2. **MongoDB Atlas (managed)** - Managed NoSQL document database
3. **Amazon DynamoDB (serverless)** - Fully managed serverless NoSQL

**Evaluation Criteria:**
1. **Cost** (weight: 0.30) - Total cost of ownership (infrastructure + ops + licensing)
2. **Performance** (weight: 0.30) - Query speed, throughput, latency at scale
3. **Team expertise** (weight: 0.25) - Learning curve, existing skills, hiring market
4. **Scalability** (weight: 0.15) - Ability to grow with data volume and query complexity

**Key Information:**
- Expected data volume: 10TB in year 1, growing to 50TB by year 3
- Query patterns: Mix of OLTP (transactional) and OLAP (analytical)
- Team: 4 backend engineers (2 SQL experts, 2 NoSQL experience)
- Current stack: Python, AWS infrastructure

**Constraints:**
- Budget: Maximum $5,000/month for database costs
- Timeline: Must be production-ready by June 1
- Compliance: Must support data encryption at rest and in transit
- Recovery: RPO ≤ 1 hour, RTO ≤ 4 hours

## How We'll Do It
Use Multi-Criteria Decision Analysis (MCDA) framework to systematically evaluate options:

**Approach:**
1. **Define evaluation criteria** (already done above)
2. **Assign weights** to each criterion based on business priorities (already done)
3. **Score each option** 1-5 on each criterion (objective scoring based on research)
4. **Calculate weighted scores** (weight × score for each cell)
5. **Perform sensitivity analysis** (test if changing weights affects outcome)
6. **Document decision rationale** (make reasoning transparent and defensible)

## Rules of Engagement
- Score objectively using defined scale (1=Poor, 2=Fair, 3=Good, 4=Very Good, 5=Excellent)
- Show all calculations transparently
- Base scores on research and data, not assumptions or preferences
- Include sensitivity analysis to test decision robustness
- Document assumptions explicitly (e.g., "assuming 10TB data volume")
- Consider qualitative factors alongside quantitative scores
- Get technical validation on performance scores (don't guess)

## Out of Scope
- ❌ Don't implement the selected database (just make the decision)
- ❌ Don't design detailed schema or data model
- ❌ Don't run actual performance benchmarks (use vendor specs and case studies)
- ❌ Don't negotiate vendor contracts or pricing
- ❌ Don't plan migration strategy (that's post-decision)
- ❌ Don't evaluate hybrid approaches (pick one primary database)

## Done Looks Like
- ✅ Clear winner emerges with documented rationale
- ✅ All 3 options scored on all 4 criteria with justification
- ✅ Weighted scores calculated and compared in decision matrix
- ✅ Sensitivity analysis shows decision is robust (doesn't flip with small weight changes)
- ✅ Decision is defensible to all stakeholders (Engineering, Finance, Ops, Product)
- ✅ Tradeoffs are explicit and understood (what we're giving up)
- ✅ Assumptions documented (so we can revisit if they change)
- ✅ Implementation risks identified (next steps after decision)

## Template Reference
Execute following: Templates/02_Multi_Criteria_Decision_Analysis.md

Work through the MCDA template systematically:
1. Frame the decision (already done above)
2. Define alternatives MECE (already done)
3. Identify criteria (already done)
4. Score each option on each criterion (1-5 scale)
5. Calculate weighted scores
6. Perform sensitivity analysis
7. Document decision and rationale

---

**Instructions for AI:**
You are executing a Multi-Criteria Decision Analysis for database selection.

Use the context and constraints above to guide your analysis. Research each database option to score them accurately on the four criteria (Cost, Performance, Team expertise, Scalability).

Present results in a clear decision matrix with:
- Scores for each option on each criterion
- Weighted calculations shown
- Sensitivity analysis results
- Final recommendation with rationale

The stakeholders need to understand WHY this is the right choice and WHAT we're trading off.
