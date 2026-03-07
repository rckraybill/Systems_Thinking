---
type: Theory Reference
tags: #frameworks #theories #methods #domains
links: [[Problem Pattern Taxonomy]], [[_Meta-Framework for Cognitive Offloading]]
created: 2026-02-27
---

# Domain Theories and Frameworks

*Structured knowledge of frameworks, theories, and methods across domains - the foundation for choosing the right approach*

---

## 📖 Using This Document

**Purpose**: Reference library of established frameworks and theories for each domain
**Structure**: Domain → Frameworks/Theories → When to use → Key concepts
**Next Step**: Map these to problem patterns in taxonomy for automatic routing

---

## 🔍 Research & Analysis

### Framework: Reduction of Unknowns Model (Rumsfeld Matrix)

**Theory**: Problems exist in different knowledge states. Classify them to apply the right investigation strategy.

**Four Quadrants**:
- **Known knowns**: Facts you have → Document and verify
- **Known unknowns**: Questions you can articulate → Targeted research
- **Unknown unknowns**: Things you don't know to ask → Exploratory scanning
- **Unknown knowns**: Tacit knowledge, intuition → Make explicit

**When to use**: Investigation, research planning, risk assessment

**Key Concepts**:
- Uncertainty reduction as primary goal
- Different strategies per quadrant
- Progressive refinement from unknown → known
- Hypothesis formation and testing

**Related Theories**:
- **Cynefin Framework** (Dave Snowden): Categorize problems as Clear/Complicated/Complex/Chaotic
- **Scientific Method**: Hypothesis → Experiment → Observation → Conclusion
- **Bayesian Updating**: Prior beliefs + evidence → posterior beliefs

---

### Framework: Structured Exploration (Breadth-First vs Depth-First)

**Theory**: Research can be exploratory (wide) or focused (deep). Choose based on problem clarity.

**Breadth-First Search**:
- Cast wide net, scan many sources
- Good for unknown unknowns
- Example: Literature review, market scan, landscape analysis

**Depth-First Search**:
- Deep dive into specific area
- Good for known unknowns
- Example: Technical spike, detailed investigation, expert interview

**Hybrid Approach**:
1. Start breadth-first (survey the space)
2. Identify promising directions
3. Switch to depth-first (deep dive)
4. Resurface and reassess

**When to use**: Early-stage research, problem discovery, due diligence

---

### Framework: Evidence Hierarchy

**Theory**: Not all evidence is equal. Rank sources by reliability.

**Hierarchy** (strongest → weakest):
1. **Meta-analyses & systematic reviews**: Aggregated research
2. **Randomized controlled trials**: Controlled experiments
3. **Cohort studies**: Observational with controls
4. **Case studies**: Single instances
5. **Expert opinion**: Judgment calls
6. **Anecdotal evidence**: Personal stories

**When to use**: Evaluating research quality, building cases, making evidence-based decisions

**Application**: Weight findings based on evidence strength, seek higher-quality sources when stakes are high

---

## 💡 Decision Making Under Uncertainty

### Framework: Multi-Criteria Decision Analysis (MCDA)

**Theory**: Complex decisions involve multiple competing criteria. Make tradeoffs explicit and systematic.

**Steps**:
1. **Define alternatives** (MECE: mutually exclusive, collectively exhaustive)
2. **Identify criteria** (what matters for this decision?)
3. **Assign weights** (how important is each criterion?)
4. **Score alternatives** (how well does each option meet each criterion?)
5. **Calculate weighted scores** (weight × score for each)
6. **Sensitivity analysis** (which criteria drive the outcome?)

**When to use**: Vendor selection, architecture decisions, prioritization with multiple factors

**Variations**:
- **Pugh Matrix**: Compare alternatives to baseline
- **AHP (Analytic Hierarchy Process)**: Pairwise comparisons for weights
- **TOPSIS**: Distance from ideal solution

---

### Framework: Decision Trees & Expected Value

**Theory**: Map out decision paths with probabilities and outcomes. Choose path with highest expected value.

**Components**:
- **Decision nodes**: Points where you choose
- **Chance nodes**: Points where probability determines outcome
- **Outcomes**: Terminal nodes with values
- **Expected value**: Σ(probability × value) for each path

**When to use**: Sequential decisions, uncertain outcomes, investment analysis

**Example**: Build vs buy decision with uncertain adoption rates

---

### Framework: Pre-Mortem Analysis

**Theory**: Imagine the decision failed catastrophically. Work backward to identify what went wrong.

**Steps**:
1. Assume decision has failed spectacularly
2. Generate reasons why it failed
3. Assess likelihood of each failure mode
4. Add mitigations or change decision
5. Repeat until confident

**When to use**: High-stakes decisions, risk identification, planning

**Cognitive benefit**: Overcomes optimism bias, surfaces hidden risks

---

### Framework: Reversibility Assessment

**Theory**: Distinguish one-way vs two-way doors. Treat them differently.

**Two-Way Doors** (reversible):
- Make decision quickly
- Experiment and learn
- Example: Try a new tool for a sprint

**One-Way Doors** (irreversible):
- Go slow, gather data
- Pre-mortem and scenario planning
- Example: Major architectural choice, vendor lock-in

**When to use**: Any significant decision

**Key Insight**: Most decisions are more reversible than they feel. Bias toward speed.

---

## 🐛 Debugging & Troubleshooting

### Framework: Hypothesis-Driven Debugging

**Theory**: Generate hypotheses about root cause, then systematically test them.

**Steps**:
1. **Observe symptoms**: What's broken? When? Where? How often?
2. **Generate hypotheses** (MECE): Possible root causes
3. **Predict evidence**: If hypothesis X is true, we'd see Y
4. **Test predictions**: Run experiments to confirm/refute
5. **Narrow down**: Eliminate hypotheses until one remains
6. **Fix and verify**: Apply fix, confirm resolution

**When to use**: Production issues, system failures, mysterious bugs

**Related**: Scientific method, binary search (divide and conquer)

---

### Framework: The Scientific Method for Debugging

**Theory**: Treat debugging as an experiment.

**Process**:
1. **Question**: What's causing this behavior?
2. **Research**: What's known about this component/system?
3. **Hypothesis**: I think X is causing Y because Z
4. **Experiment**: If I do A, I expect to see B
5. **Analysis**: Did I see B? Why/why not?
6. **Conclusion**: Hypothesis confirmed/rejected

**When to use**: Complex systems, unclear causality, multiple interacting factors

---

### Framework: Fault Isolation (Divide and Conquer)

**Theory**: Binary search through system layers to isolate failure.

**Approach**:
1. Split system in half (e.g., frontend vs backend)
2. Test which half contains the failure
3. Split that half again
4. Repeat until isolated to smallest component

**When to use**: Large systems, distributed systems, integration issues

**Example**: Request fails → Test at API boundary → Isolate to service A → Isolate to function X

---

### Framework: Change Detection (What Changed?)

**Theory**: Most bugs are introduced by recent changes. Find what changed, find the bug.

**Questions to ask**:
- What code changed recently? (git log, diff)
- What config changed? (environment variables, feature flags)
- What data changed? (schema migrations, new data patterns)
- What dependencies changed? (package updates, external APIs)
- What traffic patterns changed? (load spikes, new use cases)

**When to use**: Regressions, sudden failures, "it was working yesterday"

---

## ✍️ Writing & Communication

### Framework: Pyramid Principle (Barbara Minto)

**Theory**: Start with the answer, then support it with arguments. Top-down, not bottom-up.

**Structure**:
```
Answer/Conclusion (top)
├─ Key argument 1
│  ├─ Supporting point A
│  └─ Supporting point B
├─ Key argument 2
│  ├─ Supporting point C
│  └─ Supporting point D
└─ Key argument 3
   ├─ Supporting point E
   └─ Supporting point F
```

**When to use**: Executive summaries, proposals, technical docs for non-technical audiences

**Key Insight**: Readers want the conclusion first, then details if interested (progressive disclosure)

---

### Framework: SCQA (Situation-Complication-Question-Answer)

**Theory**: Hook readers by establishing context, surfacing a problem, posing a question, then answering it.

**Steps**:
1. **Situation**: Set the scene (status quo, background)
2. **Complication**: Introduce the problem (what's wrong, what changed)
3. **Question**: Pose the key question this raises (what should we do?)
4. **Answer**: Provide your recommendation or conclusion

**When to use**: Memos, proposals, presentations, blog posts

**Example**: "We're running on AWS (S). Costs are up 300% (C). How do we reduce costs without sacrificing performance (Q)? Migrate to Spot instances and optimize storage (A)."

---

### Framework: Technical Storytelling (Translation Layers)

**Theory**: Different audiences need different levels of detail. Translate technical concepts to match audience expertise.

**Three Translation Layers**:

1. **Executive Layer** (Why + Impact):
   - Business value, costs, risks, timeline
   - "This saves $2M/year and reduces downtime by 40%"

2. **Manager Layer** (What + How overview):
   - Approach, alternatives considered, resource needs
   - "We'll migrate to Kubernetes, takes 3 months, needs 2 engineers"

3. **Technical Layer** (Implementation details):
   - Architecture, code, APIs, tradeoffs
   - "We'll use StatefulSets with persistent volumes, Helm for deployments..."

**When to use**: Cross-functional communication, technical proposals, architecture docs

---

### Framework: Audience Mapping

**Theory**: Tailor message to audience's needs, expertise, and decision-making role.

**Dimensions to map**:
- **Technical expertise**: Novice / Intermediate / Expert
- **Domain knowledge**: Insider / Outsider
- **Decision role**: Advisor / Decider / Executor / Observer
- **What they care about**: Speed / Cost / Quality / Risk / Innovation
- **Attention span**: Executive summary / Full report / Technical deep-dive

**When to use**: Before writing anything significant

---

## 🧠 Learning & Skill Development

### Framework: Deliberate Practice (Anders Ericsson)

**Theory**: Expertise comes from focused, effortful practice with immediate feedback, not just time spent.

**Components**:
1. **Well-defined goal**: Specific skill to improve
2. **Focused effort**: Full attention, not autopilot
3. **Immediate feedback**: Know if you did it right
4. **Repetition**: Practice the same skill repeatedly
5. **Refinement**: Adjust technique based on feedback

**When to use**: Skill acquisition, mastery development, coaching

**Key Insight**: 10,000 hours ≠ expertise. 10,000 hours of *deliberate* practice = expertise.

---

### Framework: Feynman Technique

**Theory**: You don't truly understand something until you can explain it simply.

**Steps**:
1. **Choose concept**: Pick what you want to understand
2. **Explain it simply**: Write/speak as if teaching a child
3. **Identify gaps**: Where does your explanation break down?
4. **Research gaps**: Go back to source material
5. **Simplify & analogize**: Use metaphors, examples, plain language
6. **Repeat**: Until explanation is clear and complete

**When to use**: Learning complex topics, preparing to teach, knowledge verification

---

### Framework: Spaced Repetition & Interleaving

**Theory**: Spacing practice over time and mixing topics improves retention vs cramming.

**Spaced Repetition**:
- Review material at increasing intervals (1 day, 3 days, 1 week, 1 month)
- Forces retrieval from memory, strengthens recall
- Tools: Anki, spaced repetition systems

**Interleaving**:
- Mix practice of different topics/skills in one session
- Example: Practice debugging, then writing, then architecture (not 3 hours of debugging)
- Improves transfer and discrimination

**When to use**: Long-term knowledge retention, skill building

---

### Framework: Chunking & Mental Models

**Theory**: Experts chunk information into patterns. Build mental models to see patterns faster.

**Chunking**:
- Group related information into single units
- Example: Chess masters see board positions as chunks, not individual pieces
- Frees working memory for higher-level thinking

**Mental Models**:
- Simplified representations of how things work
- Example: "First principles thinking," "systems thinking," "probabilistic thinking"
- Reusable across contexts

**When to use**: Complex domains, pattern recognition, expertise development

---

## 🔬 Code Review & Quality Assurance

### Framework: Layered Review (Correctness → Performance → Maintainability → Security)

**Theory**: Review different quality dimensions sequentially. Each layer has different focus.

**Layer 1: Correctness**
- Does it do what it's supposed to?
- Edge cases handled?
- Tests present and passing?
- Business logic correct?

**Layer 2: Performance**
- Algorithmic complexity appropriate? (O(n) vs O(n²))
- Resource usage (memory, CPU, I/O)?
- Bottlenecks identified?
- Profiling data if relevant?

**Layer 3: Maintainability**
- Is it readable? (naming, structure, comments where needed)
- Is it modular? (separation of concerns, DRY)
- Are abstractions appropriate? (not over/under-engineered)
- Is it testable?

**Layer 4: Security**
- Input validation?
- Injection vulnerabilities? (SQL, XSS, command injection)
- Access control? (authorization checks)
- Secrets management? (no hardcoded keys)

**When to use**: Code review, architecture review, pull request evaluation

---

### Framework: Code Smells (Martin Fowler)

**Theory**: Recognize patterns that signal deeper problems, even if code "works."

**Common Smells**:
- **Duplicated code**: Same logic in multiple places
- **Long methods/functions**: Does too many things
- **Large classes**: Too many responsibilities
- **Feature envy**: Method uses another class's data more than its own
- **Data clumps**: Same group of variables passed together
- **Primitive obsession**: Using primitives instead of domain objects
- **Magic numbers**: Unexplained constants

**When to use**: Code review, refactoring decisions, technical debt assessment

**Response**: Each smell has a refactoring pattern (Extract Method, Extract Class, etc.)

---

### Framework: Testing Pyramid

**Theory**: Balance test types for speed, coverage, and confidence.

**Pyramid Structure** (bottom → top):
1. **Unit tests** (most): Fast, isolated, test single functions/classes
2. **Integration tests** (medium): Test component interactions
3. **E2E/UI tests** (least): Slow, brittle, test full user flows

**When to use**: Test strategy, CI/CD planning, quality assurance

**Key Insight**: Prefer more unit tests, fewer E2E tests. Inverted pyramid = slow, brittle tests.

---

## 🔍 Problem Discovery & Framing

### Framework: 5 Whys (Toyota Production System)

**Theory**: Ask "why" repeatedly to drill from symptom to root cause.

**Process**:
1. Problem: Sales are down
2. Why? → Fewer repeat customers
3. Why? → Poor customer experience
4. Why? → Long response times
5. Why? → Understaffed support team
6. Why? → Budget cuts last quarter
**Root cause**: Budget cuts → understaffed support → poor experience → lost customers → sales down

**When to use**: Root cause analysis, problem diagnosis, retrospectives

**Caution**: Can oversimplify complex systems. Use with other methods.

---

### Framework: Problem Statement Canvas

**Theory**: Well-defined problem is half-solved. Structure problem definition to avoid solutioning too early.

**Template**:
- **Who** is experiencing the problem? (user persona, stakeholder)
- **What** is the problem? (observable symptoms)
- **When** does it occur? (frequency, timing, triggers)
- **Where** does it occur? (context, environment, system)
- **Why** does it matter? (impact, consequences, pain points)
- **Current workarounds**: How are people coping today?
- **Success criteria**: How will we know it's solved?

**When to use**: Project kickoffs, product discovery, requirements gathering

---

### Framework: Jobs to Be Done (JTBD)

**Theory**: People "hire" products/solutions to do a job. Understand the job, not just the feature request.

**Format**: "When I [situation], I want to [motivation], so I can [outcome]"

**Example**:
- User says: "I want a faster search"
- JTBD: "When I need to find a document quickly during a meeting, I want instant search results, so I can stay credible and not waste everyone's time"

**When to use**: Product discovery, user research, requirements elicitation

**Key Insight**: The job reveals the "why" behind the "what," unlocking better solutions

---

### Framework: Fishbone Diagram (Ishikawa Diagram)

**Theory**: Map potential causes of a problem across categories to ensure comprehensive analysis.

**Categories** (for technical problems):
- **People**: Skills, training, communication
- **Process**: Workflows, procedures, documentation
- **Technology**: Tools, infrastructure, architecture
- **Environment**: External dependencies, market conditions
- **Measurement**: Metrics, observability, feedback loops

**Structure**:
```
                People
                  ↓
Process → ← [PROBLEM] ← Technology
                  ↓
              Environment
```

**When to use**: Root cause analysis, brainstorming, complex problem diagnosis

---

## 🎨 Technical Storytelling

### Framework: The Hero's Journey (Adapted for Tech)

**Theory**: Structure technical narratives as a journey: problem → struggle → resolution.

**Arc**:
1. **Ordinary world**: How things were (status quo)
2. **Call to adventure**: Problem emerges (inciting incident)
3. **Crossing threshold**: Decision to act (commit to solving it)
4. **Tests & trials**: Challenges faced (failed attempts, learnings)
5. **Revelation**: Key insight (aha moment, breakthrough)
6. **Transformation**: Solution implemented (new steady state)
7. **Return with wisdom**: Lessons learned (what we'd do differently)

**When to use**: Tech talks, blog posts, postmortems, case studies

**Example**: "We were running monolith on VMs (1). Scaling became impossible (2). We decided to containerize (3). Migration was harder than expected (4). Realized we needed service mesh (5). Successfully deployed on K8s (6). Here's what we learned (7)."

---

### Framework: Metaphor & Analogy

**Theory**: Complex technical concepts become accessible through familiar comparisons.

**Good Technical Metaphors**:
- **Caching** = Library vs going to bookstore every time
- **Load balancer** = Restaurant host seating guests at tables
- **Database index** = Book index vs reading cover to cover
- **API** = Restaurant menu (you order from menu, don't go in kitchen)
- **Microservices** = Specialist doctors vs general practitioner

**When to use**: Explaining to non-technical audiences, teaching, documentation

**Caution**: Acknowledge where metaphor breaks down. "It's like X, except..."

---

### Framework: Progressive Disclosure (Information Architecture)

**Theory**: Reveal information in layers, from high-level to detail. Let reader choose depth.

**Layers**:
1. **Executive summary** (1 paragraph): Problem + solution + impact
2. **Overview** (1 page): Context, approach, key decisions
3. **Details** (sections): Deep dives into technical specifics
4. **Appendices**: Raw data, code samples, reference material

**When to use**: Technical documentation, architecture docs, proposals

**Implementation**: Use collapsible sections, "learn more" links, hierarchical structure

---

## 🌱 Personal Productivity & Well-being

### Framework: Deep Work (Cal Newport)

**Theory**: Quality output = time spent × intensity of focus. Eliminate distractions for high-value work.

**Components**:
- **Deep work**: Cognitively demanding, distraction-free, creates value
- **Shallow work**: Logistical, interruptible, doesn't create much value

**Strategies**:
1. **Schedule deep work blocks**: 2-4 hour chunks, recurring
2. **Eliminate distractions**: Phone off, notifications off, door closed
3. **Ritualize**: Same time, same place, same routine
4. **Train focus muscle**: Start with 60 min, build to 4 hours

**When to use**: Complex problem-solving, design work, writing, coding

---

### Framework: Energy Management (vs Time Management)

**Theory**: Manage energy, not just time. Different tasks require different energy types.

**Four Energy Types**:
1. **Physical**: Health, sleep, exercise, nutrition
2. **Emotional**: Positive vs negative emotional state
3. **Mental**: Focus, concentration, cognitive capacity
4. **Spiritual**: Purpose, meaning, values alignment

**Strategy**:
- Match task energy requirements to your current energy state
- High-energy tasks (deep work) → When fresh (morning for most)
- Low-energy tasks (email, admin) → When drained (afternoon slump)
- Recover energy: Breaks, walks, social connection, sleep

**When to use**: Daily planning, workload management, burnout prevention

---

### Framework: Pomodoro Technique

**Theory**: Work in focused 25-minute sprints with breaks. Prevents burnout, maintains focus.

**Process**:
1. Choose task
2. Set timer for 25 minutes
3. Work with full focus until timer rings
4. Take 5-minute break
5. After 4 pomodoros, take 15-30 minute break

**When to use**: Tasks requiring sustained attention, overcoming procrastination

**Variation**: Adjust intervals (50 min work / 10 min break) based on task

---

### Framework: Weekly Review (Getting Things Done - GTD)

**Theory**: Regular reflection and planning prevents overwhelm and ensures alignment.

**Weekly Review Steps**:
1. **Capture**: Gather loose ends, open loops, random notes
2. **Clarify**: Process inbox items, decide what they are
3. **Organize**: Sort into projects, next actions, someday/maybe
4. **Review**: Check project list, calendar, waiting-for items
5. **Update**: Mark completed items, adjust priorities
6. **Plan**: Identify most important items for next week

**When to use**: End of week routine, staying on top of commitments

---

### Framework: Cognitive Load Management

**Theory**: Working memory is limited (~4 items). Reduce cognitive load to think clearly.

**Types of Cognitive Load**:
1. **Intrinsic**: Inherent complexity of task (can't eliminate)
2. **Extraneous**: Poorly designed process/interface (eliminate this!)
3. **Germane**: Effort building understanding/schema (maximize this!)

**Strategies to Reduce Load**:
- **Externalize memory**: Write things down, don't keep in head
- **Chunk information**: Group related items
- **Reduce context switching**: Batch similar tasks
- **Simplify environment**: Clear desk, close tabs, single focus

**When to use**: Complex problem-solving, learning new topics, avoiding overwhelm

---

## 📊 Data & Analysis

### Framework: Exploratory Data Analysis (EDA)

**Theory**: Understand data before modeling. Look for patterns, anomalies, relationships.

**Steps**:
1. **Summary statistics**: Mean, median, std dev, min/max
2. **Distributions**: Histograms, identify skew, outliers
3. **Relationships**: Scatter plots, correlation matrices
4. **Missing data**: How much? Patterns in missingness?
5. **Segmentation**: Break down by categories (time, region, user type)

**Visualizations**:
- Histograms (distribution of single variable)
- Scatter plots (relationship between two variables)
- Box plots (compare distributions across groups)
- Heatmaps (correlation matrix, patterns in 2D data)

**When to use**: New dataset, before modeling, data quality assessment

---

### Framework: Metric Design (SMART Metrics)

**Theory**: Good metrics are specific, measurable, actionable, relevant, time-bound.

**SMART Breakdown**:
- **Specific**: Clear definition, no ambiguity
- **Measurable**: Can be quantified, observable
- **Actionable**: Informs decisions, drives behavior
- **Relevant**: Tied to goals, matters to stakeholders
- **Time-bound**: Has a timeframe, not eternal

**Metric Types**:
1. **Lagging indicators**: Historical (revenue, NPS score)
2. **Leading indicators**: Predictive (pipeline, engagement)
3. **Input metrics**: Effort (hours worked, features shipped)
4. **Output metrics**: Results (uptime, conversion rate)

**When to use**: Goal setting, dashboard design, performance tracking

---

### Framework: A/B Testing & Experimentation

**Theory**: Compare two variants to determine which performs better. Control for confounds.

**Components**:
- **Hypothesis**: "Changing X will increase Y because Z"
- **Variants**: Control (A) vs Treatment (B)
- **Randomization**: Assign users randomly to A or B
- **Sample size**: Enough to detect meaningful difference
- **Statistical significance**: p < 0.05 (or other threshold)

**When to use**: Feature launches, optimization, product decisions

**Common Pitfalls**:
- **Peeking**: Checking results too early (inflates false positives)
- **Multiple comparisons**: Testing too many variants without correction
- **Sample ratio mismatch**: Unequal split between A and B

---

### Framework: Funnel Analysis

**Theory**: Track users through multi-step process. Identify where drop-off occurs.

**Steps**:
1. Define funnel stages (e.g., landing page → signup → activation → purchase)
2. Measure conversion rate between stages
3. Identify biggest drop-off (largest conversion rate decline)
4. Hypothesize why drop-off occurs
5. A/B test improvements to that stage
6. Repeat for next-biggest drop-off

**When to use**: User onboarding, checkout optimization, conversion improvement

---

### Framework: Cohort Analysis

**Theory**: Group users by shared characteristic (e.g., signup date) and compare behavior over time.

**Example**:
- Cohort 1: Users who signed up in January
- Cohort 2: Users who signed up in February
- Track: 7-day retention, 30-day retention, LTV
- Compare: Are February users retaining better? Why?

**When to use**: Product improvements, feature impact analysis, retention tracking

---

## 🚀 Innovation & Experimentation

### Framework: Lean Startup (Build-Measure-Learn)

**Theory**: Minimize waste by building smallest thing to test hypothesis, measuring results, and learning.

**Loop**:
1. **Build**: Minimum Viable Product (MVP)
2. **Measure**: Collect data on user behavior
3. **Learn**: Did hypothesis hold? Pivot or persevere?

**Key Concepts**:
- **MVP**: Smallest version that tests core hypothesis
- **Validated learning**: Data-driven insights, not opinions
- **Pivot**: Change direction based on learning
- **Persevere**: Double down on what's working

**When to use**: Startups, new products, uncertain environments

---

### Framework: Prototyping Fidelity Spectrum

**Theory**: Match prototype fidelity to learning goal. Higher fidelity = more time/cost.

**Spectrum** (low → high fidelity):
1. **Paper sketch**: Hand-drawn, fastest
2. **Wireframe**: Digital low-fi, grayscale
3. **Mockup**: High-fi visuals, static
4. **Clickable prototype**: Interactive, no backend
5. **Wizard of Oz**: Fake automation (human in loop)
6. **Functional prototype**: Real code, limited scope
7. **Concierge MVP**: Manual service (human does backend work)
8. **Full MVP**: End-to-end working version

**When to use**: Depends on what you're testing
- Testing navigation? → Wireframe or clickable prototype
- Testing value prop? → Concierge MVP
- Testing technical feasibility? → Functional prototype

---

### Framework: SCAMPER (Idea Generation)

**Theory**: Systematic brainstorming by transforming existing ideas.

**Prompts**:
- **S**ubstitute: What can you swap out?
- **C**ombine: What can you merge together?
- **A**dapt: What can you borrow from elsewhere?
- **M**odify: What can you change (size, shape, color)?
- **P**ut to other use: What else could this do?
- **E**liminate: What can you remove?
- **R**everse/Rearrange: What if you flipped it?

**When to use**: Brainstorming, ideation workshops, creative problem-solving

**Example**: Coffee shop → What if we eliminated seating (takeout only)? What if we combined with a bookstore? What if we reversed hours (open at night)?

---

### Framework: Innovation Accounting (Eric Ries)

**Theory**: Measure progress on uncertain projects differently than established projects.

**Three Learning Milestones**:
1. **Establish baseline**: MVP, measure current performance
2. **Tune the engine**: Optimize features, measure improvement
3. **Pivot or persevere**: Decide based on rate of learning

**Metrics for Innovation**:
- Not: Total revenue, total users (premature)
- Instead: Engagement rate, activation rate, NPS, cohort retention
- Focus: Rate of improvement, not absolute numbers

**When to use**: Early-stage products, experimentation, innovation projects

---

## 🗺️ Framework Selection Map

*How to choose the right framework for your problem*

### By Problem Characteristic:

**When problem is unclear**:
- 5 Whys (drill to root cause)
- Problem Statement Canvas (structure problem definition)
- Fishbone Diagram (map potential causes)
- Reduction of Unknowns (classify what you know/don't know)

**When solution is uncertain**:
- Prototyping Fidelity Spectrum (test assumptions cheaply)
- Lean Startup (build-measure-learn loop)
- Pre-Mortem Analysis (anticipate failure modes)
- Decision Trees (map options with probabilities)

**When multiple options exist**:
- Multi-Criteria Decision Analysis (systematic comparison)
- Reversibility Assessment (how risky is each option?)
- A/B Testing (empirical comparison)

**When need to communicate**:
- Pyramid Principle (executive communication)
- SCQA (hook readers with story)
- Technical Storytelling (translate for audience)
- Progressive Disclosure (layer information)

**When investigating data**:
- Exploratory Data Analysis (understand patterns)
- Funnel Analysis (identify drop-offs)
- Cohort Analysis (compare groups over time)

**When debugging**:
- Hypothesis-Driven Debugging (systematic testing)
- Change Detection (what changed recently?)
- Fault Isolation (divide and conquer)

**When learning**:
- Feynman Technique (test understanding)
- Deliberate Practice (skill building)
- Spaced Repetition (long-term retention)

**When innovating**:
- SCAMPER (generate ideas)
- Lean Startup (test hypotheses)
- Innovation Accounting (measure progress)

**When reviewing code/designs**:
- Layered Review (correctness → performance → maintainability)
- Code Smells (pattern recognition)
- Testing Pyramid (balanced test strategy)

**When managing yourself**:
- Deep Work (maximize focus)
- Energy Management (match tasks to energy)
- Weekly Review (stay organized)

---

## 🔄 Next Steps

1. **Map these frameworks to Problem Pattern Taxonomy**: Each pattern should reference specific frameworks
2. **Create boilerplate prompts**: Template for invoking each framework
3. **Build examples**: Real-world case of each framework in action
4. **Validate with use**: Track which frameworks get used, which don't
5. **Refine**: Add frameworks as you discover them, remove those that don't help

---

*This document is the theory layer. The Problem Pattern Taxonomy is the routing layer. Together they form the cognitive operating system.*
