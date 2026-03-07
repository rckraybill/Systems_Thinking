# Format Selection Guide: Paragraphs, Lists, and Tables

**Purpose**: When to use each format and how to recognize the intent

---

## Core Principle: Match Format to Information Structure

**Format follows function** - the structure of your content dictates the format:
- **Relationships and flow** → Paragraph
- **Independent items** → Bullet list
- **Comparisons and attributes** → Table

---

## Paragraphs: For Flow and Relationships

### Intent
- Explain **connections** between ideas
- Show **causality** (because, therefore, however)
- Provide **context** and **transitions**
- Build **narrative** or **argument**

### Use Paragraphs When
- ✅ Ideas build on each other (A leads to B leads to C)
- ✅ You need transition words (however, therefore, in addition)
- ✅ Explaining **why** or **how** something works
- ✅ Concepts require context to understand
- ✅ The **order matters** and items **depend on previous items**

### Characteristics
- **Linear reading flow** (sentence 2 builds on sentence 1)
- **Connective tissue** between ideas (transitions, references)
- **Narrative arc** (beginning → middle → end)

### Example: When Paragraph Is Right
```markdown
The migration requires a two-stage approach. First, we export data from
BigTable to Cloud Storage using Data Boost to avoid production impact.
Once the export completes, we can transform and load into BigQuery without
time pressure. This staging approach also provides a rollback point if the
transformation fails.
```
↑ Each sentence builds on the previous. "Once" and "also" show dependencies.

### Example: When Paragraph Is Wrong
```markdown
The system has three components. The first component is the API gateway.
The second component is the processing engine. The third component is the
storage layer.
```
↑ This should be bullets - items don't build on each other.

---

## Bullet Lists: For Independent Items

### Intent
- **Enumerate** distinct items
- Show items are **parallel** (same type/category)
- Enable **scanning** (reader can jump to relevant item)
- Present items that **stand alone**

### Use Bullet Lists When
- ✅ Items are **independent** (removing one doesn't affect others)
- ✅ Order doesn't matter (or matters for clarity but items aren't dependent)
- ✅ All items answer the same question (What are the components? What are the risks?)
- ✅ You want readers to **scan quickly**
- ✅ Each item is **self-contained** (no "and then" or "because of this")

### Characteristics
- **Parallel structure** (each bullet starts same way: verb, noun, phrase)
- **Scannable** (eye can jump down list)
- **Self-contained** (each item makes sense alone)

### Example: When Bullet List Is Right
```markdown
Migration includes these tables:
- production-reconciled-20171025 (29.6 TB)
- production-reconciled-20180420 (2.2 TB)
- production-alltime-20171025 (43 GB)
- production-alltime-20180420 (2 GB)
```
↑ Independent items, parallel structure, scannable.

### Example: When Bullet List Is Wrong
```markdown
The migration process:
- First, we export data from BigTable
- Then we need to wait for the export to complete
- After that, we can start the transformation
- Finally, we load into BigQuery
```
↑ These are sequential steps with dependencies - should be numbered list or paragraph.

### Numbered Lists vs Bullet Lists
- **Numbered**: Order matters (steps, priority, ranking)
- **Bullets**: Order doesn't matter or is just for clarity

---

## Tables: For Comparison and Attributes

### Intent
- **Compare** items side-by-side
- Show **multiple attributes** across **multiple items**
- Reveal **patterns** (all Option A rows are cheap, all Option B rows are slow)
- Enable **lookup** (find item, read its attributes)

### Use Tables When
- ✅ Comparing **2+ things** across **2+ dimensions**
- ✅ Each item has **same set of attributes**
- ✅ Reader needs to **compare** (which is faster? which is cheaper?)
- ✅ Data has **consistent structure** (every row has same columns)
- ✅ Showing **options**, **alternatives**, or **specifications**

### Characteristics
- **Two-dimensional structure** (rows × columns)
- **Structured data** (cells have same type of content)
- **Enables comparison** (scan row, scan column, compare cells)

### Example: When Table Is Right
```markdown
| Option | Cost | Speed | Complexity |
|--------|------|-------|------------|
| Dataflow | $2,500 | 250 GB/hr | Low |
| Airflow | $8,500 | 200 GB/hr | High |
```
↑ Comparing two options across three attributes - perfect for table.

### Example: When Table Is Wrong
```markdown
| Attribute | Value |
|-----------|-------|
| The migration will take 3-5 days | |
| We use Dataflow for processing | |
| Cost is estimated at $2,500 | |
```
↑ This is just a list with extra structure - should be bullets or paragraph.

---

## Decision Tree: Choosing Format

### Start Here: What's the Information Structure?

```
Do ideas build on each other or need context?
├─ YES → PARAGRAPH
└─ NO → Continue...

Do you have multiple items to list?
├─ NO → PARAGRAPH (single concept)
└─ YES → Continue...

Do items have multiple attributes you need to compare?
├─ YES → TABLE
└─ NO → Continue...

Are items independent (can be understood alone)?
├─ YES → BULLET LIST
└─ NO → PARAGRAPH (shows dependencies)

Does order matter sequentially (step 1 → step 2)?
├─ YES → NUMBERED LIST (if steps) or PARAGRAPH (if complex dependencies)
└─ NO → BULLET LIST
```

---

## Format Switching Rules

### Paragraph → Bullets
**Switch when**: You hit "there are X things" or list connector words

**Before (paragraph):**
```markdown
The system has three risks we need to address. The first risk is data
loss during export. The second risk is transformation errors. The third
risk is load failures due to schema mismatch.
```

**After (bullets):**
```markdown
The system has three risks:
- Data loss during export
- Transformation errors
- Load failures due to schema mismatch
```

### Bullets → Paragraph
**Switch when**: Items need explanation or connection

**Before (bullets):**
```markdown
- Historical data preserves native granularity
- Daily stays daily, monthly stays monthly
- API handles multi-granularity queries
- LumenX provides recent hourly data
```

**After (paragraph):**
```markdown
Historical data preserves its native granularity: daily stays daily,
monthly stays monthly. Since the API already handles multi-granularity
queries and LumenX provides recent hourly data, we only need to backfill
historical daily/monthly aggregations.
```
↑ Shows how the points relate to each other.

### Paragraph → Table
**Switch when**: Comparing multiple things with multiple attributes

**Before (paragraph):**
```markdown
Dataflow costs $2,500 and processes at 250 GB/hr with low complexity.
Airflow costs $8,500 and processes at 200 GB/hr with high complexity.
Dataflow is recommended due to lower cost and complexity.
```

**After (table):**
```markdown
| Option | Cost | Speed | Complexity | Recommendation |
|--------|------|-------|------------|----------------|
| Dataflow | $2,500 | 250 GB/hr | Low | ✅ Recommended |
| Airflow | $8,500 | 200 GB/hr | High | Alternative |
```

### Table → Paragraph
**Switch when**: Explaining what the table means or implications

```markdown
[Table comparing options]

The comparison reveals that Dataflow provides the best balance of cost
and performance. While Airflow offers better workflow visibility, the 3.5x
cost difference and development complexity make it suitable only as a
fallback option.
```
↑ Paragraph interprets the table data.

### Bullets → Table
**Switch when**: Bullets have repeated attributes

**Before (bullets):**
```markdown
- Table A: 29.6 TB, Active, Migrate
- Table B: 2.2 TB, Active, Migrate
- Table C: 43 GB, Permanent, Migrate
```

**After (table):**
```markdown
| Table | Size | Status | Action |
|-------|------|--------|--------|
| A | 29.6 TB | Active | Migrate |
| B | 2.2 TB | Active | Migrate |
| C | 43 GB | Permanent | Migrate |
```

---

## Red Flags: Format Misuse

### ❌ Paragraph Used as List
```markdown
The components include the API gateway and the processing engine and
the storage layer and the monitoring system.
```
↑ Should be bullets - "and...and...and" pattern.

### ❌ Bullets Used for Flow
```markdown
Migration process:
- Export data
- Because the export completed, we can now transform
- The transformation depends on the export schema
- After transformation, load to BigQuery
```
↑ Should be paragraph - shows dependencies and causality.

### ❌ Table Used for Single-Column Data
```markdown
| Component |
|-----------|
| API gateway |
| Processing engine |
| Storage layer |
```
↑ Should be bullets - single dimension, no comparison needed.

### ❌ List Used for Comparison
```markdown
Dataflow:
- Cost: $2,500
- Speed: 250 GB/hr
- Complexity: Low

Airflow:
- Cost: $8,500
- Speed: 200 GB/hr
- Complexity: High
```
↑ Should be table - comparing same attributes across options.

---

## Hybrid Patterns (Common & Effective)

### Pattern 1: Paragraph + Bullets
```markdown
The migration requires careful planning to avoid production impact.
Key considerations include:

- Data Boost isolation (prevents query contention)
- Pilot validation (320 GB, 1% sample)
- Rollback strategy (staged in Cloud Storage)
- Timeline buffer (3-5 days for 32 TB)
```
↑ Paragraph provides context, bullets enumerate specifics.

### Pattern 2: Bullets + Table
```markdown
We evaluated two options:
- Dataflow: Managed service, batch processing
- Airflow: Custom orchestration, more control

| Option | Cost | Speed | Complexity |
|--------|------|-------|------------|
| Dataflow | $2,500 | 250 GB/hr | Low |
| Airflow | $8,500 | 200 GB/hr | High |
```
↑ Bullets for quick overview, table for detailed comparison.

### Pattern 3: Table + Paragraph Explanation
```markdown
| Metric | Current (BigTable) | Proposed (BigQuery) | Delta |
|--------|-------------------|---------------------|-------|
| Monthly cost | $10,000 | $450 | -$9,550 |
| Query latency | 50-200ms | 50-200ms | No change |

The cost reduction comes primarily from eliminating idle BigTable capacity.
BigQuery's serverless model means we only pay for storage ($640/month) and
queries ($350/month average), while BigTable requires provisioned nodes
regardless of usage.
```
↑ Table shows data, paragraph interprets significance.

---

## When to Move Content to Reference Documents

### The Reference Document Decision

**Core principle**: If you can't make it short enough while describing it clearly, move it to a reference doc and let accuracy drive the length.

**Ask**: "Does the main document reader need this level of detail to understand or decide?"
- **NO** → Move to reference doc (accuracy > brevity)
- **YES** → Keep in main doc (but summarize if possible)

### Characteristics of Reference Content

**Should be in reference docs:**
- Complete specifications (schemas, API endpoints, field lists)
- Exhaustive data (all 50 fields, all 30 endpoints, all 100 config params)
- Technical deep-dives (how something works internally)
- Lookup tables (find item, read details)
- Content where **accuracy requires length**

**Format for reference docs:**
- Tables can be 50-200+ rows (complete data)
- Paragraphs can be 1,000+ words (thorough explanation)
- No arbitrary length limits (accuracy drives length)

### Pattern: Main Doc → Reference Doc

**Main document** (brief, essential):
```markdown
## Architecture Components

The system has 3 main components:
- API Gateway: Routes requests (handles 10K req/sec)
- Processing Engine: Transforms data (9 MetricSets supported)
- Storage Layer: Persists results (32 TB capacity)

See [[Reference/Architecture#Components]] for complete specifications.
```

**Reference document** (complete, accurate):
```markdown
## Architecture Components

### API Gateway
[500 words explaining routing logic, authentication, rate limiting...]

| Endpoint | Method | Rate Limit | Auth Required |
|----------|--------|------------|---------------|
[50+ rows with all endpoints...]

### Processing Engine
[800 words explaining transformation pipeline...]

| MetricSet | Fields | Source | Granularity |
|-----------|--------|--------|-------------|
[9 rows with complete MetricSet specs...]
[Plus 200+ row table of all fields across MetricSets...]
```

### Format Choice for References

**In reference docs, prefer tables for:**
- Complete field listings (50-200 rows acceptable)
- API endpoint catalogs (30-100 endpoints)
- Configuration parameters (all params documented)
- Schema specifications (every column, every table)

**In reference docs, prefer paragraphs for:**
- Technical deep-dives (how algorithms work)
- Implementation details (code-level explanations)
- Edge cases and gotchas (thorough coverage)
- Historical context (why decisions were made)

**Rule**: Let **completeness and accuracy** determine length in reference docs. If documenting a 100-field schema, use 100 rows. If explaining a complex algorithm requires 1,500 words, use 1,500 words.

---

## Quick Reference

| Format | Best For | Signal Words | Avoid When |
|--------|----------|--------------|------------|
| **Paragraph** | Flow, causality, context | therefore, because, however, after, since | Listing independent items |
| **Bullets** | Independent items, enumeration | include, consist of, are, types, risks | Items are dependent/sequential |
| **Numbered List** | Sequential steps, priority | first, next, then, finally | Order doesn't matter |
| **Table** | Comparison, multiple attributes | compare, options, versus, specifications | Single attribute or narrative |
| **Reference Doc** | Complete specs, accuracy > brevity | all, complete, detailed, comprehensive | Essential for main understanding |

---

## Guidelines for AI

### When Writing, Ask:
1. **Are these ideas connected?** → Paragraph
2. **Am I listing things?** → Check next question
3. **Do they have multiple attributes to compare?** → Table
4. **Are they independent items?** → Bullets
5. **Are they sequential steps?** → Numbered list or paragraph

### Format Selection Priority:
1. **Default to paragraph** for explanations
2. **Switch to bullets** when you see a list forming
3. **Switch to table** when comparing attributes
4. **Never force a format** - if bullets feel awkward, use paragraph

### Red Flags to Self-Check:
- ❌ Paragraph with "and...and...and" → probably should be bullets
- ❌ Bullets with transition words (however, therefore) → probably should be paragraph
- ❌ Bullets repeating structure (X: value, Y: value) → probably should be table
- ❌ Table with single column → probably should be bullets
- ❌ Main doc section exceeding limits but can't be shortened → probably should move to reference

### Reference Document Decision for AI:
**When you face this choice:**
- "This needs to be shorter, but shortening sacrifices clarity/accuracy"

**Solution:**
1. Write brief summary in main doc (200-400 words)
2. Move complete version to reference doc (no length limit)
3. Link with: `See [[Reference/Doc#Section]] for complete details`

**Never sacrifice accuracy to hit word count in main docs** - that's what reference docs are for.

---

**Last Updated**: 2026-02-25
**Purpose**: Help writers (human and AI) choose the right format for their content structure
