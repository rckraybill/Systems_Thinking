# Consolidate Work - Extract Knowledge from Scattered Notes

## Purpose
Transform messy work folders into structured, searchable documentation using MECE principles. Creates intermediate packets (IMs) that are AI-searchable and human-readable.

## Instructions

### 1. Identify Source Material

**Input options:**
- List of work folders: `_Work/Project_A, _Work/Investigation_B`
- Single folder with subfolders: `_Work/`
- Documentation folder: `docs/scratch/`
- Date range: "Last 30 days of work"

**Discovery:**
```bash
# Find work folders modified in timeframe
find _Work/ -type f -name "*.md" -mtime -30

# Or scan specific folders
ls -R _Work/Project_Name/
```

### 2. Reconnaissance (10-15 minutes)

**Scan for:**
- What topics are covered?
- What problems were solved?
- What decisions were made?
- What patterns emerged?
- What knowledge is scattered?

**Initial categorization:**
- Technical learnings (how X works)
- Decisions (why we chose Y)
- Investigations (root cause of Z)
- Patterns (reusable approaches)
- Context (why this matters)

### 3. Apply MECE Decomposition

**MECE = Mutually Exclusive, Collectively Exhaustive**

**Step A: Identify Domains**
Group scattered notes by domain/area:
- System Architecture
- Data Modeling
- API Design
- Performance
- Security
- Debugging Techniques
- Team Process
- [Custom domains based on your work]

**Step B: Extract Atomic IMs**
For each domain, create IMs that are:
- **Mutually Exclusive**: No overlap between IMs
- **Collectively Exhaustive**: All important info captured
- **Atomic**: One concept per IM
- **Self-contained**: Can stand alone

**IM Structure:**
```markdown
---
type: IM
domain: [Domain Name]
tags: #specific #tags
related: [[Other_IM]], [[Theory]]
source: _Work/Project/file.md
date: 2026-02-27
---

# [IM Title - One Concept]

## Context
[Why this matters - 1-2 sentences]

## Key Insight
[The actual knowledge - 2-3 paragraphs]

## Application
[When/how to use this - bullets]

## Related
- [[Link to theory]]
- [[Link to related IM]]

## Source Material
Original notes: _Work/Project/investigation.md (lines 45-89)
```

### 4. Create Domain Documents

**For each domain, create:**

#### A. Domain Overview (Stitching Document)
```markdown
# [Domain Name] - Overview

## Purpose
[What this domain covers]

## Key Concepts
1. [[IM_Concept_A]] - [one-line summary]
2. [[IM_Concept_B]] - [one-line summary]
3. [[IM_Concept_C]] - [one-line summary]

## Relationships
[How concepts relate to each other]

```mermaid
graph TD
    A[Concept A] --> B[Concept B]
    B --> C[Concept C]
```

## Common Patterns
- **[Pattern Name]**: When to use [[IM_X]] and [[IM_Y]]
- **[Pattern Name]**: How [[IM_Z]] relates to [[Theory_Doc]]

## Resources
- [[Generic_Theory/Domain]]
- External links
```

#### B. Individual IMs (Atomic Documents)
Each IM is a separate file:
```
_Generic_Theory/
└── [Domain]/
    ├── Domain_Overview.md         (stitching doc)
    ├── IM_Concept_A.md           (atomic)
    ├── IM_Concept_B.md           (atomic)
    └── IM_Concept_C.md           (atomic)
```

Or system-specific:
```
_Systems/
└── [SystemName]/
    └── [Domain]/
        ├── Domain_Overview.md
        ├── IM_Specific_A.md
        └── IM_Specific_B.md
```

### 5. Consolidation Workflow

**Phase 1: Read & Categorize (15-30 min)**
1. Read all source work files
2. Note topics/themes
3. Group by domain (MECE)
4. Identify overlaps (to deduplicate)
5. Mark what's worth keeping (signal vs noise)

**Phase 2: Extract IMs (30-60 min)**
1. For each domain:
   - Extract atomic concepts
   - Create IM files
   - Add YAML frontmatter
   - Link to related concepts
   - Reference source material
2. Ensure MECE:
   - No duplicate information across IMs
   - All important insights captured
   - Clear boundaries between IMs

**Phase 3: Create Stitching Docs (15-30 min)**
1. For each domain:
   - Create overview document
   - List all IMs with summaries
   - Show relationships
   - Document patterns
2. Link to generic theory where applicable

**Phase 4: Validation (10 min)**
- [ ] All source material covered (nothing lost)
- [ ] No duplication across IMs (mutually exclusive)
- [ ] Clear domain boundaries (collectively exhaustive)
- [ ] IMs are atomic (one concept each)
- [ ] Searchable structure (for AI agents)
- [ ] Human readable (for you)

### 6. Make It AI-Searchable

**Structure for RAG ingestion:**

```markdown
## For AI Context

**Domain**: [name]
**Use Case**: [when this knowledge is relevant]
**Key Terms**: [searchable keywords]
**Relationships**: [what this connects to]

## Quick Summary (for RAG)
[2-3 sentence summary that captures the essence]
```

**Tagging strategy:**
- Domain tags: `#architecture`, `#data-modeling`
- Problem tags: `#performance`, `#debugging`
- Pattern tags: `#patterns`, `#anti-patterns`
- Project tags: `#MyProject`, `#AuthService`

### 7. Organization Systems

**Option A: Domain-Driven (Recommended for Generic Theory)**
```
_Generic_Theory/
├── Architecture/
├── Data_Modeling/
├── Performance/
└── Security/
```

**Option B: System-Driven (Recommended for System-Specific)**
```
_Systems/
├── MyProject/
│   ├── Architecture/
│   ├── Data_Flow/
│   └── Debugging/
└── AuthService/
    ├── Security/
    └── API_Design/
```

**Option C: Hybrid (Use Both)**
```
_Generic_Theory/          (reusable across systems)
└── [Domains]/

_Systems/                 (system-specific)
└── [SystemName]/
    └── [Domains]/
```

**You choose:** Flexible structure based on content.

## Usage Examples

**Consolidate recent work:**
```bash
/consolidate-work _Work/ --last-30-days
```

**Consolidate specific project:**
```bash
/consolidate-work _Work/MyProject_Investigation/
```

**Consolidate multiple folders:**
```bash
/consolidate-work "_Work/Project_A, _Work/Project_B, _Work/Investigation_C"
```

**Specify output location:**
```bash
/consolidate-work _Work/MyProject/ --output _Systems/MyProject/
```

**Interactive mode:**
```bash
/consolidate-work
# Will prompt for: source folders, domains, output location
```

## Output Format

**Summary Report:**
```markdown
# Consolidation Report

## Source Material
- Folders scanned: 3
- Files processed: 47
- Date range: 2026-01-15 to 2026-02-27

## Domains Identified
1. **Architecture**: 8 IMs created
2. **Data Modeling**: 5 IMs created
3. **Debugging**: 3 IMs created

## Output Structure
- Generic Theory: 12 IMs
- System-Specific: 4 IMs
- Stitching Docs: 3

## Coverage
- ✅ All insights captured
- ✅ MECE validated
- ✅ No duplication found

## Next Steps
1. Review IMs for quality
2. Add to RAG ingestion
3. Link to related theory
4. Archive source work folders (optional)
```

## Tips

**MECE Techniques:**
- Use visual grouping (post-its, lists)
- Ask: "Does this overlap with another IM?" (mutual exclusivity)
- Ask: "Did I miss anything?" (collective exhaustiveness)
- Use framework: Who/What/When/Where/Why/How

**Avoiding Duplication:**
- Link rather than copy
- Generic theory in `_Generic_Theory/`
- System-specific in `_Systems/`
- Reference generic theory from system docs

**Quality over Quantity:**
- 5 high-quality IMs > 50 scattered notes
- Extract signal, discard noise
- Keep only reusable knowledge
- Archive one-time context separately

**For AI Searchability:**
- Clear headers (for chunking)
- Rich metadata (YAML frontmatter)
- Explicit links (between IMs)
- Keywords in context (for semantic search)

**For Human Readability:**
- Clear titles (concept at a glance)
- Context first (why this matters)
- Examples (concrete applications)
- Visual aids (diagrams, code snippets)

## Philosophy

**Work folders are ephemeral. Knowledge is permanent.**

The goal isn't to preserve every note - it's to extract **reusable knowledge** from **messy exploration**.

**Consolidation is:**
- Distillation (essence over detail)
- Organization (structure over chaos)
- Connection (relationships over isolation)
- Permanence (reference over rediscovery)

**Consolidation is NOT:**
- Moving files around
- Creating perfect taxonomy
- Documenting everything
- Following rigid templates

**Test:** If you can't find an insight 3 months later, consolidation failed.

## Time Estimate

- Small consolidation (< 10 files): 30-45 minutes
- Medium consolidation (20-50 files): 1-2 hours
- Large consolidation (> 50 files): 2-4 hours
- Monthly consolidation (ongoing): 1 hour/month

**Tip:** Consolidate frequently (monthly) rather than letting it pile up.

## Integration

**Works well with:**
- `/summarize-week` (consolidate after weekly summary)
- `/map-system` (extract system understanding to IMs)
- RAG ingestion (make IMs searchable)
- Feedback logs (consolidate learnings)

**When to use:**
- End of project (capture learnings)
- Monthly review (prevent knowledge decay)
- Before archiving work folders
- When work feels scattered

## Process Smells

Watch for these anti-patterns:

❌ **Over-structuring**: Spending more time organizing than extracting
❌ **Template blindness**: Following structure without insight
❌ **Link explosion**: Linking everything "just in case"
❌ **Duplication creep**: Same insight in multiple places
❌ **Noise preservation**: Keeping low-value notes
❌ **Premature abstraction**: Generalizing too early

✅ **Good consolidation:**
- Extracts reusable patterns
- Clear boundaries (MECE)
- Searchable by humans and AI
- Prevents rediscovering same things
- Lightweight process
