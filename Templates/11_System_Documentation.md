# Template: System Documentation (6-File Format)

**Purpose:** Create consistent, investigation-ready documentation for complex systems

**When to use:** Documenting microservices, data pipelines, subsystems, or any complex system

**Output:** 6 numbered files + Reference/ subfolder

---

## Quick Start

1. Copy this template structure to `_Systems/{System_Name}/`
2. Fill in each file using the templates below
3. Add deep-dive content to `Reference/` as needed
4. Follow the templates below for each file

---

## File 1: Overview Template

**File:** `01_Overview.md`

```markdown
---
type: Overview
system: {System_Name}
tags: #system-overview #architecture #{domain-tags}
upstream: [{Upstream_System_1}, {Upstream_System_2}]
downstream: [{Downstream_System_1}, {Downstream_System_2}]
purpose: System position, purpose, technology stack, and responsibilities
---

# {System_Name} - Overview

---

## Purpose

{1-2 sentence description of what this system does}

### What It Does
- {Responsibility 1}
- {Responsibility 2}
- {Responsibility 3}

### What It Does NOT Do
- {Non-responsibility 1 - what other systems handle}
- {Non-responsibility 2}

### Key Responsibilities
1. **{Responsibility Area 1}**: {Description}
2. **{Responsibility Area 2}**: {Description}
3. **{Responsibility Area 3}**: {Description}

---

## System Position

### Where in the Pipeline

**Position**: {Description of where in data/processing pipeline}

```
{ASCII diagram showing:}
- Upstream systems (data sources)
- This system (YOU ARE HERE)
- Downstream systems (data consumers)

Example:
Data Collection → Processing → Storage → 🔵 THIS SYSTEM → API Consumers
```

**Analogy**: {Simple analogy explaining role, e.g., "Like a waiter in restaurant - serves food but doesn't cook"}

---

### Upstream Dependencies (Receives From)

**Primary Data Sources**:
- **{System/Service 1}** → {What data/service it provides}
  - {Detail about data format, freshness, etc.}

**Supporting Services**:
- **{System/Service 2}** → {What data/service it provides}

---

### Downstream Consumers (Delivers To)

**Primary**:
- **{System/Service 1}** → {What they consume}

**Secondary**:
- **{System/Service 2}** → {What they consume}

---

## Key Concepts

{List 3-5 concepts someone needs to understand this system}

### {Concept 1 Name}

{Brief explanation}

**Why it matters**: {Why this concept is important}

---

### {Concept 2 Name}

{...repeat}

---

## Technology Stack

- **Framework**: {Framework/runtime}
- **Language**: {Primary language(s)}
- **Data Stores**: {Databases, caches}
- **External Services**: {APIs, cloud services}
- **Monitoring**: {Monitoring/observability tools}

---

## When You'd Work On This

**Common scenarios**:
- {Scenario 1 - e.g., "Debugging data discrepancies"}
- {Scenario 2 - e.g., "Performance optimization"}
- {Scenario 3 - e.g., "Adding new features"}

---

## Next Steps

- **Understand data flow**: See [[02_Flows]]
- **Investigate issues**: See [[03_Toolkit]]
- **See examples**: See [[04_Tutorials]]
- **Learn patterns**: See [[05_Lenses]]
- **Deep dive**: See [[Reference/]]

---

**Last Updated**: {Date}
**Repository**: {Repo name}
**Team**: {Team name}
```

---

## File 2: Flows Template

**File:** `02_Flows.md`

```markdown
---
type: Flows
system: {System_Name}
tags: #data-flow #systems-engineering #transformations
purpose: Data movement through system using systems engineering concepts
---

# {System_Name} - Flows

This document describes how data flows through {System_Name} using systems engineering concepts: **stocks** (state), **flows** (movement), **feedback loops**, and **state machines**.

---

## Flow 1: {Primary Flow Name} (e.g., "Request Processing Flow")

### Stocks (State Storage)

**{Stock 1 Name}** (e.g., "Request Queue"):
- **Storage type**: {Queue/Database/Cache/Memory}
- **Retention**: {Duration}
- **Purpose**: {Why this state exists}
- **Size**: {Typical size/capacity}

**{Stock 2 Name}**:
- {...}

---

### Flows (Data Movement)

```
{ASCII flow diagram showing stages}

Example:
HTTP REQUEST
  ↓ Parameters: {params}
1. VALIDATION & PARSING
   ├─ Parse parameters
   ├─ Validate auth
   └─ Decision: Valid?
       ├─ Yes → Continue
       └─ No → Return 400

2. DATA RETRIEVAL
   ├─ Query Stock 1
   ├─ Transform data
   └─ Decision: Data found?
       ├─ Yes → Continue
       └─ No → Return 404

3. RESPONSE GENERATION
   ├─ Format response
   ├─ Cache result (Stock 2)
   └─ Return 200

RESPONSE (HTTP)
```

**Stage Details:**

#### Stage 1: {Stage Name}
- **Input**: {What comes in}
- **Processing**: {What happens}
- **Output**: {What comes out}
- **Duration**: {Typical time}

#### Stage 2: {Stage Name}
{...repeat}

---

### Decision Points

**Decision 1: {Decision Name}**
- **Condition**: {What is evaluated}
- **If {condition A}** → {path A description}
- **If {condition B}** → {path B description}
- **Default** → {fallback path}

---

### Feedback Loops (if applicable)

**{Feedback Loop Name}** (e.g., "Rate Limiting"):
- **Trigger**: {What causes adjustment - e.g., "Request rate exceeds threshold"}
- **Measurement**: {What is measured - e.g., "Requests per second"}
- **Adjustment**: {How system responds - e.g., "Throttle incoming requests"}
- **Purpose**: {Why this loop exists - e.g., "Prevent resource exhaustion"}

---

## Flow 2: {Secondary Flow Name} (e.g., "Background Job Processing")

{Repeat structure: Stocks, Flows, Decision Points}

---

## Flow 3: {Tertiary Flow Name - State Machine} (if applicable)

**State Machine: {Name}** (e.g., "Report Generation Lifecycle")

```
SCHEDULED → QUEUED → PROCESSING → COMPLETE
                           ↓
                        FAILED
                           ↓
                        RETRY (max 3 times)
                           ↓
                     PERMANENTLY_FAILED
```

**State Descriptions:**

- **SCHEDULED**: {Description, duration}
- **QUEUED**: {Description, duration}
- **PROCESSING**: {Description, duration}
- **COMPLETE**: {Terminal state, what happens}
- **FAILED**: {Error condition, retry logic}

**Transitions:**

- `SCHEDULED → QUEUED`: {Trigger}
- `QUEUED → PROCESSING`: {Trigger}
- `PROCESSING → COMPLETE`: {Trigger}
- `PROCESSING → FAILED`: {Error conditions}
- `FAILED → RETRY`: {Retry conditions}

---

**Last Updated**: {Date}
```

---

## File 3: Toolkit Template

**File:** `03_Toolkit.md`

```markdown
---
type: Toolkit
system: {System_Name}
tags: #investigation #tools #queries #debugging
purpose: Menu of available investigation tools and capabilities
links: [[04_Tutorials.md]]
---

# {System_Name} - Investigation Toolkit

This is the **menu** of investigation tools and capabilities. See [[04_Tutorials.md]] for examples of combining these tools to solve real problems.

---

## Local Execution

### Run {System} Locally

**Prerequisites**:
- {Requirement 1 - e.g., "Docker installed"}
- {Requirement 2 - e.g., "AWS credentials configured"}
- {Requirement 3}

**Setup**:
```bash
# Clone and navigate
git clone {repo_url}
cd {repo_name}

# Install dependencies
{install_command}

# Configure environment
cp .env.example .env
# Edit .env with your credentials
```

**Run**:
```bash
{run_command}
```

**Verify Running**:
```bash
# Check health endpoint
curl http://localhost:{port}/health

# Expected output:
# {"status": "healthy"}
```

**Stop**:
```bash
{stop_command}
```

---

## Investigation Queries

{If system uses SQL/BigQuery/MongoDB/etc., list common investigation queries}

### Query 1: {Query Name}

**Purpose**: {What this query reveals}

**Tool**: {SQL/BigQuery/MongoDB/etc.}

```sql
-- {Brief description}
SELECT {columns}
FROM {table}
WHERE {conditions with placeholders}
LIMIT 100;
```

**Usage**:
- Replace `{placeholder}` with actual value
- Adjust time range as needed

---

### Query 2: {Query Name}

{...repeat}

---

## Code Navigation

### Find {Component Type 1} (e.g., "API Endpoints")

**Location**: `{file_pattern}` (e.g., `src/controllers/*.js`)

**Search pattern**:
```bash
# Find all API endpoints
grep -r "app.get\|app.post" src/controllers/

# Find specific endpoint
grep -r "'/api/analytics'" .
```

---

### Find {Component Type 2} (e.g., "Database Queries")

**Location**: `{file_pattern}`

**Search pattern**:
```bash
{grep/rg command}
```

---

## Monitoring & Metrics

**Dashboard**: [{Dashboard Name}]({link})

**Key Metrics**:
- `{metric_name_1}`: {What it measures, normal range}
- `{metric_name_2}`: {What it measures, normal range}
- `{metric_name_3}`: {What it measures, normal range}

**Alert Thresholds**:
- 🟡 Warning: {condition}
- 🔴 Critical: {condition}

**Logs**:
- **Location**: `{log_path_or_service}`
- **Key patterns**:
  ```bash
  # Find errors
  grep "ERROR" {log_file}

  # Find specific issue
  grep "{pattern}" {log_file}
  ```

---

## Useful Commands

### Debug Command 1: {Purpose}
```bash
{command}
```
**Output**: {What it shows}

### Debug Command 2: {Purpose}
```bash
{command}
```
**Output**: {What it shows}

---

## Testing

### Run Unit Tests
```bash
{test_command}
```

### Run Integration Tests
```bash
{integration_test_command}
```

### Run Specific Test
```bash
{specific_test_command} {test_name}
```

---

**Last Updated**: {Date}
**See Also**: [[04_Tutorials.md]] for examples using these tools
```

---

## File 4: Tutorials Template

**File:** `04_Tutorials.md`

```markdown
---
type: Tutorials
system: {System_Name}
tags: #examples #proven-patterns #investigation
purpose: Proven examples showing successful use of toolkit items
source: Extracted from _Work/ folders after successful completion
links: [[03_Toolkit.md]], [[05_Lenses.md]]
---

# {System_Name} - Tutorials

These are **proven patterns from successful work**. Each tutorial shows:
- Which toolkit items were used
- In what order
- What was learned

**Source**: Extracted from _Work/ folders after successful completion.

---

## Tutorial 1: {Problem Type} (e.g., "Fix Data Discrepancy")

### Problem

{Clear description of the issue}

**Symptom**: {What was observed}
**Impact**: {Who/what was affected}
**Date**: {When this occurred}

---

### Problem Type

**Classification**: {debugging|migration|performance|feature|investigation}

**Pattern**: Matches [[05_Lenses#{Smell or Pattern}]]

---

### Toolkit Items Used (In Order)

1. **[[03_Toolkit#{Tool 1}]]** - {What it was used for}
2. **[[03_Toolkit#{Tool 2}]]** - {What it was used for}
3. **[[03_Toolkit#{Tool 3}]]** - {What it was used for}

---

### Investigation Steps

#### Step 1-2: {Stage Name} (e.g., "Initial Investigation")

**Goal**: {What you were trying to discover}

**Commands/Actions**:
```bash
# {Description of what this does}
{actual command run}

# Output (relevant parts):
{actual output}
```

**Result**: {What was discovered}

---

#### Step 3-4: {Stage Name} (e.g., "Root Cause Analysis")

**Goal**: {What you were trying to discover}

**Commands/Actions**:
```bash
{actual commands}
```

**Result**: {What was discovered}

**Key Insight**: {The "aha!" moment}

---

#### Step 5: {Stage Name} (e.g., "Fix Applied")

**Solution**: {Description of fix}

**Code Change**:
```{language}
// Before:
{old code}

// After:
{new code}
```

**Why this works**: {Explanation}

---

#### Step 6: {Stage Name} (e.g., "Validation")

**Validation Commands**:
```bash
{commands to verify fix}
```

**Result**: {Proof it worked}

---

### BEFORE/AFTER Comparison

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| {Metric 1} | {value} | {value} | {%} |
| {Metric 2} | {value} | {value} | {%} |

---

### Key Learnings

1. **{Learning 1}**: {Description}
2. **{Learning 2}**: {Description}
3. **{Learning 3}**: {Description}

### Pattern Recognition

**🟢 Pattern Identified**: {Recurring pattern name}
- This matches [[05_Lenses#Pattern-{name}]]

**🔴 Smell Detected**: {Early warning sign}
- Add to [[05_Lenses#Smell-{name}]]

**🔵 Lever Found**: {Adjustable variable}
- Document in [[05_Lenses#Lever-{name}]]

---

## Tutorial 2: {Problem Type}

{Repeat structure}

---

## Tutorial 3: {Problem Type}

{Repeat structure}

---

## Common Toolkit Combinations

{List sequences of tools that work well together}

### Pattern 1: {Sequence Name}

**Tools**: {Tool A} → {Tool B} → {Tool C}

**When to use**: {Use case}

**Result**: {What this achieves}

**Example**: See [[#Tutorial-{N}]]

---

### Pattern 2: {Sequence Name}

{...repeat}

---

**Last Updated**: {Date}
**Tutorial Count**: {N} tutorials
```

---

## File 5: Lenses Template

**File:** `05_Lenses.md`

```markdown
---
type: Lenses
system: {System_Name}
tags: #decision-lenses #mental-models #system-thinking
purpose: Quick recognition patterns for understanding system behavior
---

# {System_Name} - Decision Lenses

**Purpose**: High-level lens for "getting a feel" for the system. Not exhaustive - just key patterns to recognize.

**When to use**: Building mental models, recognizing what's happening in the system.

---

## 🟢 Patterns (Recurring Shapes)

### Pattern: {Pattern Name} (e.g., "Cache-Then-Query")

**Shape**: {Brief description of the pattern}

**Where**: {Where in system this appears}

**Structure**:
```
{ASCII diagram or pseudocode showing pattern}
```

**Why it matters**: {Why recognizing this helps}

**Example**: {Concrete example from system}

---

### Pattern: {Pattern Name}

{...repeat 3-5 patterns}

---

## 🟡 Tensions (Competing Forces)

### Tension: {Tension Name} (e.g., "Freshness vs Cost")

**Force A**: {One side of tradeoff - e.g., "Real-time data (expensive)"}

**Force B**: {Other side of tradeoff - e.g., "Cached data (cheaper)"}

**Current Balance**: {How system currently balances - e.g., "10-second cache TTL"}

**Lever to Adjust**: [[#Lever-{name}]] (e.g., "Cache TTL setting")

**When to Reconsider**: [[#Trigger-{name}]] (e.g., "If cost exceeds budget")

---

### Tension: {Tension Name}

{...repeat 3-5 tensions}

---

## 🔵 Levers (Variables You Can Adjust)

### Lever: {Lever Name} (e.g., "Cache TTL")

**Range**: {Min to max value - e.g., "0s (no cache) to 3600s (1 hour)"}

**Current Setting**: {Current value - e.g., "10 seconds"}

**Controls**: {What this affects - e.g., "Freshness vs backend load vs cost"}

**When to Increase**: {Conditions - e.g., "Backend overloaded, staleness acceptable"}

**When to Decrease**: {Conditions - e.g., "Need fresher data, backend has capacity"}

**How to Adjust**: {Where/how to change - e.g., "Environment variable CACHE_TTL_SECONDS"}

**Related Tensions**: [[#Tension-{name}]]

---

### Lever: {Lever Name}

{...repeat 3-5 levers}

---

## 🔴 Smells (Early Warning Signs)

### Smell: {Smell Name} (e.g., "Slow Query Pattern")

**Indicator**: {What you observe - e.g., "Response time > 5s for specific query pattern"}

**Likely Cause**: {Root cause - e.g., "Missing database index on large table"}

**What to Check**:
1. {Check 1 - e.g., "Check query execution plan"}
2. {Check 2 - e.g., "Check table size and indexes"}
3. {Check 3 - e.g., "Check if query can be optimized"}

**Threshold**: {When to worry - e.g., "More than 10 slow queries per hour"}

**Related Tutorial**: [[04_Tutorials#{Tutorial}]]

**Prevention**: {How to avoid - e.g., "Add indexes for common query patterns"}

---

### Smell: {Smell Name}

{...repeat 3-5 smells}

---

## 🟣 Revisit Triggers (When to Reconsider)

### Trigger: {Trigger Name} (e.g., "Traffic Doubles")

**Condition**: {What changes - e.g., "Request volume > 2x current baseline"}

**Question**: {What to reconsider - e.g., "Is current caching strategy sufficient?"}

**Action**: {What to do}
1. {Action 1 - e.g., "Review cache hit rates"}
2. {Action 2 - e.g., "Consider increasing cache capacity"}
3. {Action 3 - e.g., "Evaluate horizontal scaling"}

**Related Tensions**: [[#Tension-{name}]]

**Related Levers**: [[#Lever-{name}]]

---

### Trigger: {Trigger Name}

{...repeat 3-5 triggers}

---

## How to Use These Lenses

### When Building Mental Models
Read through once to get familiar with shapes, tensions, levers.

### When Investigating Issues
1. Check **Smells** - Does the symptom match a known pattern?
2. Identify **Tension** - Which forces are at play?
3. Find **Lever** - What can you adjust?
4. Look for **Pattern** - Is this a recurring shape?

### When Making Decisions
1. Identify **Tension** - What are the competing forces?
2. Check **Revisit Triggers** - What would make you reconsider?
3. Adjust **Levers** - Start with small changes
4. Monitor **Smells** - Watch for warning signs

---

## Relationship to Other Files

- **[[02_Flows.md]]** - Patterns and flows are related (patterns appear in flows)
- **[[03_Toolkit.md]]** - Tools available to investigate lenses
- **[[04_Tutorials.md]]** - Real examples of lenses in action
- **[[06_Cross_Cutting.md]]** - Forces that shape system design

---

**Last Updated**: {Date}
**Purpose**: Quick mental models, not exhaustive catalog
**Lens Count**: 5 lenses (🟢🟡🔵🔴🟣)
```

---

## File 6: Cross-Cutting Template

**File:** `06_Cross_Cutting.md`

```markdown
---
type: Cross_Cutting
system: {System_Name}
tags: #reliability #observability #cost #security #maintainability
purpose: System-wide concerns that cut across components
---

# {System_Name} - Cross-Cutting Concerns

**Purpose**: System-wide concerns that cut across components. Not feature-specific - these are forces that shape many decisions.

**When to use**: Making architectural decisions, evaluating tradeoffs, reviewing designs.

---

## Reliability / Fault Tolerance

### Current State

**Mechanisms**:
- **{Mechanism 1}**: {Description - e.g., "Retry logic with exponential backoff"}
  - Configuration: {Details}
  - Coverage: {What it protects}
- **{Mechanism 2}**: {Description - e.g., "Circuit breaker on external API calls"}

**Failure Modes Handled**:
- {Failure mode 1}: {How system handles}
- {Failure mode 2}: {How system handles}

**Failure Modes NOT Handled**:
- {Known gap 1}: {Why not handled, what happens}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this choice}
- **Tradeoff**: {What was sacrificed}

---

### Watch For (Smells)

- 🔴 {Warning sign 1}: {What to do}
- 🔴 {Warning sign 2}: {What to do}

---

## Observability / Monitoring

### Current State

**Logging**:
- **Level**: {Log level - e.g., "INFO in prod, DEBUG in dev"}
- **Destination**: {Where logs go}
- **Retention**: {How long}
- **Key Events Logged**: {What gets logged}

**Metrics**:
- **Tool**: {Metrics system - e.g., "Datadog, CloudWatch"}
- **Key Metrics**: See [[03_Toolkit#Monitoring]]
- **Dashboards**: [{Dashboard Name}]({link})

**Tracing**:
- **Tool**: {Tracing system if applicable}
- **Coverage**: {What operations are traced}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this choice}
- **Tradeoff**: {What was sacrificed - e.g., "Verbose logging increases cost"}

---

### Tools Available

See [[03_Toolkit#Monitoring]] for full toolkit.

---

## Cost / Efficiency

### Current State

**Resource Usage**:
- **Compute**: {Description - e.g., "2 c5.large instances"}
- **Storage**: {Description - e.g., "100GB Redis, 5TB Bigtable"}
- **Network**: {Description if significant}
- **External Services**: {Third-party costs}

**Cost Optimization Strategies**:
- **{Strategy 1}**: {Description - e.g., "Cache to reduce database queries"}
  - Savings: {Estimate if known}
- **{Strategy 2}**: {Description}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this choice}
- **Tradeoff**: {What was sacrificed - e.g., "More caching = more memory cost"}

---

### Tradeoffs

**{Tradeoff 1}**: {Description - e.g., "Real-time data vs cost"}
- Current balance: {How system handles}
- Related Lever: [[05_Lenses#Lever-{name}]]

---

## Security / Compliance

### Current State

**Authentication**:
- **Method**: {Auth method - e.g., "OAuth 2.0, API keys"}
- **Token expiry**: {Duration}
- **Refresh logic**: {Description}

**Authorization**:
- **Model**: {Auth model - e.g., "Per-account permissions"}
- **Enforcement**: {Where checked}

**Sensitive Data**:
- **{Data type 1}**: {How handled - e.g., "API keys encrypted at rest"}
- **{Data type 2}**: {How handled}

**Compliance**:
- {Compliance requirement 1 if applicable}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this choice}
- **Compliance Impact**: {How this affects compliance}

---

### Watch For (Smells)

- 🔴 {Security smell 1}: {What to do}
- 🔴 {Security smell 2}: {What to do}

---

## Maintainability / Operability

### Current State

**Code Organization**:
- **Structure**: {High-level structure - e.g., "MVC pattern"}
- **Testing**: {Test coverage, approach}
- **Documentation**: {What's documented, where}

**Deployment**:
- **Process**: {How deployed - e.g., "CI/CD via GitHub Actions"}
- **Frequency**: {How often}
- **Rollback**: {How to rollback}

**Operational Complexity**:
- **{Area 1}**: {Description - e.g., "Manual cache invalidation required"}
  - Impact: {Operational burden}
  - Improvement opportunity: {How to reduce}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this choice}
- **Maintenance Impact**: {How this affects maintenance}

---

## Alignment / Standards

### Current State

**Coding Standards**:
- **Language**: {Language standards followed}
- **Style**: {Style guide if applicable}
- **Linting**: {Linter used}

**Architectural Standards**:
- **{Standard 1}**: {Description - e.g., "All APIs follow REST conventions"}
- **{Standard 2}**: {Description}

**Team Conventions**:
- **{Convention 1}**: {Description - e.g., "All config in environment variables"}

---

### Key Decisions

**Decision 1**: {Decision description}
- **Rationale**: {Why this aligns with standards}
- **Exceptions**: {If any standards violated, why}

---

## How These Interact

### Example Scenario: {Scenario 1} (e.g., "Adding New API Endpoint")

{Walk through how all CCCs apply to a specific scenario}

**Reliability**: {Impact - e.g., "Must add retry logic for external calls"}

**Observability**: {Impact - e.g., "Must log endpoint usage, add metrics"}

**Cost**: {Impact - e.g., "Estimate query cost, consider caching"}

**Security**: {Impact - e.g., "Requires authentication, validate inputs"}

**Maintainability**: {Impact - e.g., "Follow existing API patterns, add tests"}

**Alignment**: {Impact - e.g., "Follow team's REST conventions"}

---

### Example Scenario: {Scenario 2}

{...repeat}

---

## Relationship to Other Files

- **[[05_Lenses.md]]** - Lenses help recognize patterns, CCCs explain forces shaping decisions
- **[[02_Flows.md]]** - Each flow stage considers relevant CCCs
- **[[04_Tutorials.md]]** - Tutorials show how CCCs influenced real decisions

---

**Last Updated**: {Date}
**Purpose**: High-level forces, not exhaustive policies
```

---

## Reference/ Folder Template

**File:** `Reference/README.md`

```markdown
# Reference - Deep Dive Documentation

**Purpose**: Comprehensive technical details when main files aren't enough.

**When to use**: You've read the main files (01-06) and need ALL the details on a specific area.

**MECE Principle**: Content here does NOT duplicate main files. Only deep-dive details.

---

## Quick Navigation

### {Topic Area 1} (e.g., "Backend Architecture")

**{File_Name_1.md}**
- {Brief description}
- **Use when**: {When you'd need this}
- **Related main file**: [[{main_file}.md]]

**{File_Name_2.md}**
- {...}

---

### {Topic Area 2} (e.g., "Technical Details")

{...}

---

## Finding What You Need

**"How does {feature} work internally?"**
→ Start: {File_Name.md}

**"What are all the {component} types?"**
→ Start: {File_Name.md}

**"How do I {complex_task}?"**
→ Start: [[04_Tutorials.md]] (main file), if not enough → {File_Name.md}

---

## Relationship to Main Files

| Main File | Related Reference Docs |
|-----------|------------------------|
| [[01_Overview.md]] | {Related files} |
| [[02_Flows.md]] | {Related files} |
| [[03_Toolkit.md]] | {Related files} |
| [[04_Tutorials.md]] | {Related files} |
| [[05_Lenses.md]] | {Related files} |
| [[06_Cross_Cutting.md]] | {Related files} |

---

## Adding New Reference Docs

Before adding a file, verify:

- [ ] Is this content already in one of the 6 main files?
- [ ] Does this add significant new detail? (If not, add to main file)
- [ ] Is this duplicated elsewhere in Reference/?
- [ ] Does this serve a specific deep-dive purpose?

**Only add if**: Unique AND too detailed for main files

---

**Last Updated**: {Date}
**File Count**: {N} reference documents
```

---

## Validation Checklist

After creating all files, verify:

### Structure
- [ ] Exactly 6 main files (01-06) exist
- [ ] Reference/ subfolder exists
- [ ] Reference/README.md exists for navigation
- [ ] Files are numbered 01-06 (clear reading order)

### Content Quality
- [ ] 01_Overview.md has system position diagram
- [ ] 02_Flows.md uses systems engineering terms (stocks, flows, feedback loops, state machines)
- [ ] 03_Toolkit.md is MENU ONLY (no examples, just "what's available")
- [ ] 04_Tutorials.md has PROVEN PATTERNS with examples from successful work
- [ ] 05_Lenses.md has ALL 5 lenses (🟢 Patterns, 🟡 Tensions, 🔵 Levers, 🔴 Smells, 🟣 Revisit Triggers)
- [ ] 06_Cross_Cutting.md covers key concerns (Reliability, Observability, Cost, Security, Maintainability, Alignment)

### YAML Frontmatter
- [ ] All 6 main files have YAML frontmatter
- [ ] Frontmatter includes: type, system, tags, purpose
- [ ] Links included where relevant (toolkit ↔ tutorials, lenses ↔ tutorials)

### MECE Validation
- [ ] No duplication between Toolkit and Tutorials (menu vs recipes)
- [ ] No duplication between main files and Reference/
- [ ] No duplication within Reference/
- [ ] Reference/ only contains deep-dive content

### Cross-References
- [ ] Tutorials link to Toolkit items (using [[03_Toolkit#{anchor}]])
- [ ] Tutorials link to Lenses (using [[05_Lenses#{anchor}]])
- [ ] Main files link to Reference/ where appropriate
- [ ] Reference/ files link back to main files

---

## Common Mistakes to Avoid

### ❌ Separating Patterns from Lenses
**Wrong**: Create Patterns.md as separate file
**Right**: Patterns are 🟢 lens in 05_Lenses.md

### ❌ Mixing Toolkit and Tutorials
**Wrong**: Include examples in 03_Toolkit.md
**Right**: Menu in Toolkit (what's available), Examples in Tutorials (how to use)

### ❌ Wrong Lens Count
**Wrong**: Only 4 lenses or 6 lenses
**Right**: Exactly 5 lenses (🟢🟡🔵🔴🟣)

### ❌ Documenting Failed Work
**Wrong**: Include all investigation attempts in Tutorials
**Right**: Only successful, proven patterns from completed _Work/

### ❌ Missing System Position
**Wrong**: Just describe what system does
**Right**: Show where in pipeline, inputs/outputs, ASCII diagram

### ❌ Generic Flow Descriptions
**Wrong**: "Data comes in, gets processed, goes out"
**Right**: Use stocks, flows, feedback loops, state machines (systems engineering)

### ❌ Dumping into Reference/
**Wrong**: Copy all old docs without MECE analysis
**Right**: Only unique deep-dive content, MECE validated

---

## Next Steps

1. **Copy this template** to `_Systems/{System_Name}/`
2. **Fill in each file** using templates above
3. **Extract tutorials** from successful _Work/ investigations
4. **Validate** using checklist
5. **Test navigation** - Can someone find what they need?

---

**Format Documentation**: [Method_Categories/Format_Methods.md](../Method_Categories/Format_Methods.md#0-system-documentation-format)

**Last Updated**: 2026-03-06
