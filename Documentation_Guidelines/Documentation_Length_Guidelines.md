# Documentation Length Guidelines

**Purpose**: Standards for section and document lengths across different documentation types

 Be concise for summaries, thorough for decisions, and comprehensive for technical design.
 
## Philosophy

- **Summaries are brief**: Executive summaries and overviews have strict limits (500 words per section)
- **Decisions need space**: Technical decision making can exceed one page, but not two (max 900 words per section)
- **Technical design takes the space it needs**: Full technical scoping has no arbitrary limits - clarity over brevity

## Critical Rules for AI

**These are GUIDELINES, not absolute rules. Follow this priority:**

1. **Clarity first** - Is the concept fully explained?
2. **Coherence second** - Does information flow logically?
3. **Brevity third** - Remove fluff, but never sacrifice clarity

**DO NOT:**
- ❌ Split sections just to hit word count targets
- ❌ Pad content to reach word counts
- ❌ Stop mid-explanation because you hit a limit
- ❌ Create subsections for every minor point

**EXAMPLE - Bad Over-Compliance:**
```markdown
❌ WRONG: Splitting to hit 500-word limit
## Migration Scope (200 words)
## Table Analysis (200 words)
## Migration Reasoning (100 words)
↑ Fragmented - related info separated

✅ RIGHT: Keep unified concept together
## Migration Scope and Approach (600 words)
↑ One coherent section - exceeds guideline but clearer
```

**When to IGNORE guidelines:**
- A concept naturally needs 700 words (don't force to 500)
- Splitting would separate related information
- You're in technical scoping (no limits apply)
- Clarity requires more space

**When guidelines STRICTLY apply:**
- Executive summaries (250-500 words total - must be brief)
- Overview document sections (~500 words - one screen rule)

**Tiebreaker rule (when uncertain):**
- **Default to keeping content together** - unified sections are better than fragmented ones
- If you're considering splitting and aren't sure, DON'T split
- Err on the side of completeness over brevity

---

## Core Principle: One Screen = One Complete Thought

**One screen = 35 lines visible** (safe for all devices)
- **Prose**: ~300-350 words
- **Table**: Header + 20-25 rows
- **Mixed content**: Adjust proportionally

**If content exceeds one screen**, reader should not need to scroll to understand the concept. Either:
- Split into multiple sections
- Add a summary at the top
- Move details to reference appendix

## When to Move Content to Reference Documents

**Core philosophy**: If you can't make it short enough while still describing it clearly, put it in a reference doc and let accuracy drive the length.

### Move to Reference When:
- ✅ **Accuracy requires detail** - shortening would sacrifice correctness
- ✅ **Complete specifications needed** - schemas, field lists, API endpoints
- ✅ **Optional deep-dive** - reader doesn't need it to understand main point
- ✅ **Lookup material** - referenced as needed, not read linearly
- ✅ **You're choosing between clarity and brevity** - choose clarity, move to reference

### Keep in Main Document When:
- ✅ **Essential for understanding** - can't make decision without it
- ✅ **Core narrative** - part of the main argument/story
- ✅ **Context is critical** - removing creates confusion
- ✅ **Comparison drives decision** - reader needs to see it to choose

### Pattern: Summary + Reference
```markdown
## Main Document (Overview/Decision)
Brief summary of concept (200-400 words) with key points.

See [[Reference/Detailed_Spec#Section]] for complete specifications.

## Reference Document (No length limits)
Complete, accurate description. Tables can be 50-200 rows.
Accuracy > brevity. Let technical requirements drive length.
```

### Example Decision:
**Question**: "I need to document 9 MetricSet structures with 50+ fields each. That's 2,000+ words."

**Answer**:
- **Main doc**: Summary table (10-15 rows) showing MetricSet names, purposes, field counts
- **Reference doc**: Complete field-by-field documentation (2,000+ words, full accuracy)
- **Link**: `See [[Reference/Schema_Reference#MetricSets]] for complete field specifications`

---

## Document Type Standards

### 1. Summarizing Documents

**Purpose**: Quick overview for executives, stakeholders, or newcomers

#### Executive Summary
- **Total length**: 250-500 words (half to one page)
- **Sections**: 3-5 bullet points or 2-3 short paragraphs
- **Screen rule**: Entire summary fits on one screen
- **Tables**: Max 5-8 rows (key metrics only)

**Example structure:**
```markdown
## Executive Summary (300 words max)

**Problem**: [2 sentences]

**Solution**: [3 bullet points, 1 line each]

**Impact**: [2 sentences with key metrics]

| Metric | Current | Proposed | Savings |
|--------|---------|----------|---------|
[5-8 rows max]
```

#### Overview Documents
- **Total length**: 2,000-3,000 words (4-6 pages)
- **Per section**: Max 500 words (one page equivalent)
- **Screen rule**: Each major section fits on one screen
- **Tables**: 10-15 rows per table (split if larger)

**Section breakdown:**
- Introduction: 200-300 words
- Context/Background: 300-400 words
- High-level approach: 400-500 words
- Key decisions: 300-400 words (or table with 10-12 rows)
- Next steps: 200-300 words

**Visual rule**: No scrolling required to see:
- A complete concept
- An entire comparison table
- A single diagram with caption

---

### 2. Technical Decision Making Documents

**Purpose**: Evaluate options, document trade-offs, make recommendations

#### Decision Documents (RFCs, ADRs, Evaluations)
- **Total length**: 1,500-2,500 words (3-5 pages)
- **Per section**: 500-900 words (max 2 pages per section)
- **Screen rule**: Each option fits on 1-2 screens
- **Comparison tables**: Max 15 rows × 5 columns

**Structure:**
```markdown
## Problem Statement (250 words)
One screen, no scrolling

## Option A: [Name] (400 words)
- Overview: 150 words
- Pros/Cons: 10 bullet points total
- Cost: Table with 8-10 rows

## Option B: [Name] (400 words)
[Same structure]

## Comparison (300 words + table)
| Criteria | Option A | Option B | Winner |
|----------|----------|----------|--------|
[10-15 rows: cost, speed, complexity, risk, etc.]

## Recommendation (200 words)
One screen with rationale
```

#### Technical Evaluation Documents
- **Total length**: 2,000-4,000 words (4-8 pages)
- **Per alternative**: 500-1,000 words (max 2 pages per alternative)
- **Screen rule**: Each evaluation criterion fits on 1-2 screens
- **Tables**:
  - Summary comparison: 10-15 rows
  - Cost breakdown: 12-20 rows
  - Risk matrix: 8-12 rows

**Key sections:**
- Context: 300-400 words (one screen)
- Option 1 evaluation: 500-900 words (up to 2 pages)
- Option 2 evaluation: 500-900 words (up to 2 pages)
- Side-by-side comparison: Table with 12-15 criteria rows
- Recommendation: 400-600 words with decision rationale

**Table guidelines:**
- **Comparison tables**: One screen (15 rows × 4-5 columns)
- **Cost tables**: 20 rows max (group by category if larger)
- **If more data needed**: Link to reference appendix

---

### 3. Full Technical Scoping Documents

**Purpose**: Complete technical specifications, architecture docs, implementation plans

**Core Principle**: Technical scoping takes the space it needs. No arbitrary word limits.

**Only rule**: Each concept must fit on one screen (35 lines)

#### Architecture Documents (Arc42, C4, System Design)
- **Total length**: As needed (typically 5,000-15,000 words, but can be longer)
- **Per section**: No limit - use the space required for clarity
- **Screen rule**: Each architectural component/concept fits on one screen
- **Tables**: Size as needed for completeness
  - Component inventory: 20-50+ rows acceptable
  - API reference: As many endpoints as exist
  - Data model: Complete schema (30-100+ rows acceptable)

**Guidelines (not limits):**
- Introduction & Goals: State the problem clearly (typically 500-1,000 words)
- Context & Scope: As detailed as needed (600-2,000+ words acceptable)
- Solution Strategy: Explain thoroughly (800-2,000+ words acceptable)
- Building Blocks (per component): One screen per component concept
- Design Decisions (per decision): One screen per decision
- Risk Assessment: Complete risk catalog (table size unlimited)

**For reference sections:**
- Data schemas: Complete schemas (tables can be 50-200+ rows)
- API endpoints: Document all endpoints (no limit)
- Configuration reference: Comprehensive (length unlimited)

#### Implementation Plans
- **Total length**: As needed (typically 3,000-10,000+ words)
- **Per phase**: No limit - describe what's needed
- **Per task**: As detailed as required (typically 150-400 words)
- **Screen rule**: Each phase overview fits on one screen
- **Tables**: Size as needed for complete plan
  - Task list: As many tasks as exist (30-100+ rows acceptable)
  - Timeline: Complete milestone list (no limit)
  - Resource allocation: All resources (no limit)

**Structure:**
```markdown
## Phase 1: [Name] (800 words total)

### Overview (250 words)
One screen, no scrolling

### Tasks (400 words + table)
| Task | Owner | Duration | Dependencies |
|------|-------|----------|--------------|
[20-25 rows max per phase]

### Risks (150 words)
5-8 bullet points

## Phase 2: [Name]
[Repeat structure]
```

#### Technical Reference Documents
- **Total length**: Unlimited (5,000-20,000+ words acceptable)
- **Per entry**: 200-400 words
- **Screen rule**: Each API/function/schema fits on one screen
- **Tables**: 30-50 rows acceptable (reference data)

**Examples:**
- API Reference: 300 words per endpoint
- Schema Documentation: 250 words per table/entity
- Configuration Guide: 200 words per parameter

**Table flexibility:**
- Field reference tables: 40-60 rows OK (expected for complete specs)
- Enum/constant tables: 30-100 rows OK (comprehensive lists)
- **Rule**: Add table of contents if table exceeds 30 rows

---

## Table-Specific Guidelines

### Summary Tables (Executive/Overview docs)
```markdown
**Max rows**: 10-15
**Max columns**: 3-5
**Purpose**: At-a-glance comparison
**Example**: Top 10 metrics, 5 options compared
```

### Decision Tables (Evaluation docs)
```markdown
**Max rows**: 15-20
**Max columns**: 4-6
**Purpose**: Compare alternatives across criteria
**Example**: 15 evaluation criteria × 3 options
```

### Reference Tables (Technical docs)
```markdown
**Max rows**: 30-50 (add TOC if > 30)
**Max columns**: 6-8
**Purpose**: Comprehensive data lookup
**Example**: API endpoints, schema fields, config params
```

### Data Tables (Scoping docs)
```markdown
**Max rows**: 20-30
**Max columns**: 5-7
**Purpose**: Detailed technical data
**Example**: Task lists, timelines, inventory
```

---

## Visual Layout Rules

### One Screen Test
**For any section, reader should NOT need to scroll to:**
- Understand the main point
- See all options in a comparison
- Read the entire summary
- View a complete diagram

### Progressive Disclosure
```
Executive Summary (1 screen)
    ↓
Section Overview (1 screen)
    ↓
Section Details (1-2 screens)
    ↓
Reference Appendix (unlimited)
```

### When to Split Content

**Split a section if:**
- Word count exceeds 600 words (1.2 pages)
- Table exceeds 25 rows (decision/summary) or 50 rows (reference)
- Reader must scroll more than 1.5 screens to finish
- Multiple distinct concepts are covered

**How to split:**
- Create subsections with clear headers
- Add "See [Section]" cross-references
- Move detailed data to appendix/reference
- Use Obsidian-style embeds: `![[Reference/Doc#Section]]`

---

## Quick Reference Card

| Document Type | Total Length | Section Length | Table Rows | Screens per Section |
|---------------|--------------|----------------|------------|---------------------|
| **Executive Summary** | 250-500 words | 100-200 words | 5-8 rows | 0.5 screens |
| **Overview** | 2,000-3,000 words | Max 500 words | 10-15 rows | 1 screen |
| **Decision Doc** | 1,500-2,500 words | Max 900 words | 15 rows | 1-2 screens |
| **Evaluation** | 2,000-4,000 words | Max 1,000 words | 15-20 rows | 1-2 screens |
| **Architecture** | As needed | No limit* | As needed | 1 screen per concept* |
| **Implementation** | As needed | No limit* | As needed | 1 screen per concept* |
| **Reference** | As needed | 200-400 words | As needed | 1 screen per entry |

**\* One screen per concept rule still applies** - technical scoping takes the space it needs, but each individual concept should fit on one screen.

---

## Measurement Conversions

### Words to Pages
- **250 words** = 0.5 pages (half page)
- **500 words** = 1 page (single-spaced)
- **1,000 words** = 2 pages
- **2,500 words** = 5 pages

### Words to Screens
- **350 words** = 1 screen (35 lines, prose only)
- **Table with 20 rows** = 1 screen
- **200 words + 10-row table** = 1 screen

### Reading Time
- **250 words** = 1 minute
- **500 words** = 2 minutes (one page)
- **1,000 words** = 4 minutes
- **2,500 words** = 10 minutes

---

## Anti-Patterns (What NOT To Do)

### ❌ Anti-Pattern 1: Artificial Fragmentation
**Bad** (split to hit word limits): 
```markdown
## Migration Context (250 words)
Brief context only

## Migration Goals (250 words)
Just goals

## Migration Challenges (200 words)
Just challenges
```

**Good** (unified concept):
```markdown
## Migration Overview (700 words)
Context, goals, and challenges flow together logically.
Reader gets complete picture without jumping between sections.
```

### ❌ Anti-Pattern 2: Premature Subsectioning
**Bad** (subsection for every point):
```markdown
## Cost Analysis
### Infrastructure Cost
[100 words]
### Development Cost
[100 words]
### Operational Cost
[100 words]
### Total Cost
[100 words]
```

**Good** (natural flow):
```markdown
## Cost Analysis (400 words)
Infrastructure ($X), development ($Y), and operational ($Z) costs
combine to $Total. [Explanation flows naturally in paragraphs with
embedded table showing breakdown]
```

### ❌ Anti-Pattern 3: Stopping Mid-Explanation
**Bad** (hits 500-word limit, incomplete):
```markdown
## Two-Realm Architecture (500 words)
Explains recent data handling... [stops abruptly, historical data not covered]
```

**Good** (complete explanation):
```markdown
## Two-Realm Architecture (750 words)
Covers both recent (BigQuery) and historical (BigTable) data handling.
Complete picture even though it exceeds 500-word guideline.
```

### ✅ When Exceeding Guidelines Is Correct
- Unified concept needs thorough explanation (600-800 words for decision section)
- Breaking would separate related information
- Technical scoping requires comprehensive detail
- Completeness trumps arbitrary length target

## Examples from Your Project

### ✅ Good Length (Technology_Evaluation.md)
- **Total**: 2,029 words (~4 pages)
- **Fits**: Technical Decision Making standard
- **Sections**: Each alternative fits on 1-1.5 screens

### ⚠️ Too Long (Migration_Overview.md)
- **Total**: 9,164 words (~18 pages)
- **Issue**: Should be 2,000-3,000 words for overview
- **Fix**: Add 500-word executive summary at top, move details to appendices

### ✅ Good Length (Cost_ROI_Analysis.md)
- **Total**: 3,309 words (~7 pages)
- **Fits**: Technical Evaluation standard
- **Tables**: Cost breakdowns fit on screen with grouping

---

## Application Guide

### Before Writing
1. Identify document type (Summary, Decision, or Scoping)
2. Understand target ranges (not absolute limits)
3. Plan logical section breaks (concepts, not word counts)

### While Writing
1. **Write naturally** - explain concepts completely
2. **Check coherence** - does information flow logically?
3. **One screen test** - does each concept fit on one screen? (~35 lines)
4. **Avoid premature splitting** - keep related info together

### Decision Points While Writing
**"This section is 700 words, guideline says 500. Should I split?"**
- ✅ Split if: Two distinct concepts covered
- ❌ Don't split if: One unified concept, flows logically

**"This table has 35 rows, guideline says 20-25. Should I split?"**
- ✅ Split if: Multiple categories that make sense separately
- ❌ Don't split if: Single cohesive data set (add TOC instead)

**"I'm at 400 words but haven't finished explaining. Should I stop?"**
- ❌ NEVER stop mid-explanation
- ✅ Finish the thought, then check if it needs splitting

### After Writing
1. **Clarity check**: Can a reader understand each section standalone?
2. **Flow check**: Does information progress logically?
3. **Screen check**: Do concepts fit on one screen?
4. **Word count check**: Are summaries brief? (strict 500-word limit)
5. **Refactor only if**: Clarity improves or summaries exceed limits

**Remember**: Guidelines prevent bloat and fragmentation. If a section is 20% over guideline but clear and unified, that's better than splitting it arbitrarily.

---

**Last Updated**: 2026-02-25
**Status**: Active guideline for documentation projects
