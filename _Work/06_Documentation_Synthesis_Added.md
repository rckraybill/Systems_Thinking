# Documentation Synthesis Feature Added ✅

**Date**: 2026-03-09
**Update**: Enhanced `/start-problem` skill to integrate existing documentation

---

## What Changed

### Added Phase 3.5: Integrate Existing Documentation

**New interview question:**
"Is there existing documentation I should review to better understand the system or context?"

**What happens when user provides docs:**
1. AI reads documentation using Read tool
2. Extracts relevant context for the specific task
3. Synthesizes key points into self-contained summary
4. Includes doc references with timestamps
5. Preserves links for deep dives

---

## Why This Matters

### Problem Solved
**Before:** Prompts that referenced docs couldn't be delegated
- "See docs/architecture.md for details" → Requires access
- Prompt not self-contained
- Can't copy-paste to different AI

**After:** Prompts are autonomous and delegatable
- Key context synthesized into prompt
- Doc references included for deep dives
- Works in any AI, any context
- Snapshot of state at decision time

---

## Example Flow

### User in Interview
```
You: "I need to add caching to our API"

AI: "Is there existing documentation I should review?"

You: "Yes, check docs/architecture/overview.md and
      docs/decisions/ADR-003-performance.md"

AI: [Reads both documents]
    [Extracts: REST API, PostgreSQL, 200ms p95 latency,
     already tried query optimization, read-heavy workload]

    "Got it. I see you have a REST API with PostgreSQL,
     currently at 200ms p95 latency (target is <100ms),
     and you've already tried query optimization.
     It's a read-heavy workload. Let me ask a few more
     questions..."
```

### Generated Prompt Includes
```yaml
## What We Have

**Current Architecture:** (from docs/architecture/overview.md, read 2026-03-09)
- REST API serving 1M requests/day
- PostgreSQL database (3TB data)
- Current latency: 50ms p50, 200ms p95 (exceeds budget)
- Deployment: AWS ECS, 10 containers

**Performance Context:** (from docs/decisions/ADR-003-performance.md)
- Target: <100ms p95 latency (currently 200ms)
- Already tried: Query optimization, indexing (limited impact)
- Read-heavy: 90% reads, 10% writes
- Hot data: 20% of data = 80% of queries

**Documentation Reviewed:** (as of 2026-03-09)
- `docs/architecture/overview.md` - System architecture, deployment
- `docs/decisions/ADR-003-performance.md` - Performance requirements, past attempts

**References for Detail:**
- Full architecture: `docs/architecture/overview.md`
- Performance ADR: `docs/decisions/ADR-003-performance.md`
```

**Result:** Prompt is self-contained AND has references. Can be executed anywhere.

---

## Benefits

✅ **Autonomous prompts** - All context included, no external dependencies
✅ **Delegatable** - Works in any AI (Claude, ChatGPT, Gemini, etc.)
✅ **Reusable** - Captures state at decision time (even if docs change)
✅ **Complete** - Synthesized context + references for deep dives
✅ **Efficient** - Read docs once during interview, not during execution

---

## Updated Interview Flow

**Complete flow now:**
1. Understand the problem (free-form)
2. Route to framework (using Problem Pattern Taxonomy)
3. Interview core questions
4. **Integrate existing documentation** ← NEW
5. Generate complete prompt (with synthesized context)
6. Save to `_Work/prompts/`
7. Offer choices (execute/review/save)

---

## Documentation Types Commonly Used

- **Architecture docs** - System structure, components, dependencies
- **Decision records (ADRs)** - Past decisions and rationale
- **API specifications** - Endpoints, contracts, schemas
- **Design docs** - Technical designs, approach explanations
- **Runbooks** - Operational procedures, deployment guides
- **Requirements/PRDs** - Product requirements, user stories
- **Performance data** - Metrics, benchmarks, SLAs

---

## Format in Generated Prompts

**Standard structure for "What We Have" section:**

```markdown
## What We Have

**[Topic]:** (from [doc-path], read YYYY-MM-DD)
[Synthesized key context - self-contained summary]

**Documentation Reviewed:** (as of YYYY-MM-DD)
- `path/to/doc1.md` - [What we learned]
- `path/to/doc2.md` - [What we learned]

**References for Detail:**
- [Category]: `path/to/doc1.md`
- [Category]: `path/to/doc2.md`

[Rest of "What We Have" from interview]
```

---

## Edge Cases Handled

**No documentation exists:**
```markdown
## What We Have

**Existing Documentation:** None available

[Information from interview only]
```

**Documentation is outdated:**
```markdown
**Documentation Reviewed:** (as of 2026-03-09)
- `docs/old-architecture.md` - NOTE: May be outdated, user confirmed current state differs

**Current State:** (from user interview)
[User's description of actual current state]
```

**Documentation contradicts user:**
```markdown
**Documentation Says:** [From doc]
**User Clarifies:** [Actual current state]
**Note:** Documentation may need updating
```

---

## Success Metrics

After this update, prompts should be:
- ✅ Self-contained (can execute without external docs)
- ✅ Context-rich (includes relevant documentation insights)
- ✅ Timestamped (knows when docs were read)
- ✅ Referenced (links preserved for deep dives)
- ✅ Delegatable (works in any AI, any context)

---

## Testing Recommendation

**Test with real scenario:**
1. Run `/start-problem`
2. When asked about docs, provide 1-2 real documentation files
3. Verify AI reads and synthesizes them
4. Check generated prompt has:
   - Synthesized context section
   - Documentation reviewed list
   - Reference links
   - Self-contained enough to execute elsewhere

---

**Status**: Documentation synthesis now integrated into interview process! 🎯

Prompts are maximally autonomous and work in any context.
