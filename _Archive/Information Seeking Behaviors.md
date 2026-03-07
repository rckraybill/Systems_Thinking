## Information Seeking Behaviors (Rosenfeld & Morville)

### Four Modes of Finding

**1. Known-Item Seeking**
- User knows exactly what they want and what it's called
- Example: "I need the BigQuery Backend Architecture doc"
- Support with:
  - Clear, predictable naming (Analytics_API_, BigQuery_, etc.)
  - Search by exact title
  - Alphabetical browsing

**2. Exploratory Seeking**
- User has a general topic, exploring to learn
- Example: "How does VideoCloud work? What are the pieces?"
- Support with:
  - Topic-based grouping (all VideoCloud_ docs together)
  - Related links between documents
  - Tag-based browsing (#videocloud, #architecture)
  - Contextual navigation (inline links to related concepts)

**3. Exhaustive Research**
- User wants to find EVERYTHING on a topic
- Example: "Show me all documentation about LumenX"
- Support with:
  - Tag queries (search #lumenx)
  - Prefix grouping (all LumenX_ files)
  - Index pages by domain
  - Completeness indicators

**4. Re-finding**
- User has seen something before, trying to relocate it
- Example: "There was a doc about that metadata bug..."
- Support with:
  - Consistent naming conventions
  - Stable locations (don't move/rename frequently)
  - Recently modified lists
  - Memorable anchors (inline tags, unique phrases)

### Three Strategies People Use

**1. Searching**
- Query-based: Type what you're looking for
- Types:
  - **Keyword search**: "metadata aggregation"
  - **Tag search**: #pattern, #smell
  - **Full-text search**: Search document bodies
- Your docs support:
  - Obsidian global search (Cmd+Shift+F)
  - Tag search (click any #tag)
  - Filename search (Cmd+O)

**2. Browsing**
- Navigate through organizational structure
- Types:
  - **Hierarchical**: Drill down through categories
  - **Alphabetical**: Scan sorted lists
  - **Topical**: Group by subject (all BigQuery docs)
  - **By type**: Explanation vs How-To vs Reference
- Your docs support:
  - Alphabetical by subsystem (file list auto-sorts)
  - By Diátaxis type (folder structure)
  - By tag (tag pane shows all tagged docs)

**3. Asking**
- Get recommendations or guided help
- Types:
  - **AI assistant**: Ask Claude "How do I test Collector locally?"
  - **Related links**: Follow "see also" connections
  - **Index/guide**: Consult curated starting points
- Your docs support:
  - `related:` frontmatter (curated connections)
  - Inline links to related concepts
  - Index pages as guided tours

### Information Foraging Behaviors

**Berry Picking** (Marcia Bates):
- Query evolves as you learn
- Start broad, refine as you discover
- Example path:
  1. Search "VideoCloud"
  2. Find VideoCloud_API_Validation_Flow
  3. See inline tag #pattern
  4. Click #pattern to see all patterns
  5. Find Pattern_Backend_Resilience
  6. Follow link to Analytics_API_System_Architecture

**Pearl Growing**:
- Find one good example, expand outward
- Use "related" links
- Example:
  1. Find Analytics_API_Code_Navigation (good reference)
  2. Check `related:` frontmatter
  3. Explore BigQuery_Backend_Architecture
  4. Check its `related:` links
  5. Build mental map of system

**Area Scanning**:
- Look at everything in a category
- Example: Browse all files starting with "LumenX_"
- Tag-based: View all docs tagged #architecture

### How Your Inline Tags Enable Finding

**Before (frontmatter only):**
- Decision lenses buried in metadata
- Not findable while reading
- No connection to content context

**After (inline with tags):**
- **Exploratory**: Reading about validation, see #tension tag, click to find all tensions
- **Known-item**: Search #smell to find all warning signs
- **Exhaustive**: Click #pattern to see every pattern documented
- **Re-finding**: "I remember a smell about hardcoded lists" → search #smell + "hardcoded"
- **Berry picking**: Start at one #lever, explore all levers, branch to related docs
- **Contextual**: See tension right where it's relevant, not disconnected in frontmatter

### The Multi-Path Principle

Users should be able to reach content via **multiple access paths**:

1. **Browsing alphabetically**: Analytics_API_Backend_Migration_Architecture.md
2. **Browsing by type**: Explanation/ folder
3. **Searching by title**: "backend migration"
4. **Searching by tag**: #migration
5. **Searching by content**: "dual-source validation"
6. **Following links**: From Analytics_API_System_Architecture → related → this doc
7. **Tag exploration**: Click #pattern in one doc → find this doc
8. **Domain browsing**: All Analytics_API_ docs together

**Obsidian specifically enables:**
- Graph view (visual navigation)
- Backlinks (who links to this?)
- Tag pane (all tags at a glance)
- Quick switcher (fuzzy filename search)
- Local graph (related docs)

This is why inline tags beat frontmatter - they create **findability at the point of consumption**, not just at the entry point.