# PR Review - Method Selection

## Three Options Available

### 1. `/review-unfamiliar-pr` ⭐ NEW
**Use when:** Reviewing PRs in codebases you've never seen before

**Workflow:**
1. Takes PR URL
2. Clones repo if needed
3. **Spends 15-20min understanding the system first**
4. Reviews PR with architectural context
5. Focuses on: fit with existing patterns, correctness, security

**Strengths:**
- Context-first approach
- Works with any GitHub repo
- Helps you learn the codebase
- Catches "doesn't fit the system" issues

**Time:** 30-45 minutes (includes system understanding)

**Location:** `.claude/commands/review-unfamiliar-pr.md`

---

### 2. `/review-pr` (Simple Checklist)
**Use when:** Quick, systematic review of familiar code

**Workflow:**
1. Context gathering (PR description, issues)
2. Code quality checklist (architecture, correctness, security, performance, testing)
3. Documentation check
4. Structured findings report

**Strengths:**
- Fast and focused
- Clear checklist format
- Good for day-to-day PR reviews
- Single-agent, direct

**Time:** 10-20 minutes

**Location:** `.claude/commands/review-pr.md`

---

### 3. `/pr-review-toolkit:review-pr` (Advanced Multi-Agent)
**Use when:** Deep, comprehensive review with specialized analysis

**Workflow:**
1. Launches multiple specialized agents:
   - `comment-analyzer` - comment accuracy
   - `pr-test-analyzer` - test coverage quality
   - `silent-failure-hunter` - error handling
   - `type-design-analyzer` - type system design
   - `code-reviewer` - CLAUDE.md compliance
   - `code-simplifier` - clarity improvements
2. Aggregates findings by severity
3. Provides action plan

**Strengths:**
- Most thorough analysis
- Parallel agent execution
- Specialized deep dives
- Catches subtle issues

**Time:** 20-40 minutes (parallel mode faster)

**Location:** `.claude/plugins/.../pr-review-toolkit/commands/review-pr.md`

---

## Decision Matrix

| Situation | Tool | Why |
|-----------|------|-----|
| First time seeing this codebase | `/review-unfamiliar-pr` | Need system context first |
| External repo, one-time review | `/review-unfamiliar-pr` | Won't remember patterns later |
| Daily team PR review | `/review-pr` | Fast, systematic checklist |
| Complex PR with many changes | `/pr-review-toolkit:review-pr` | Need specialized analysis |
| Pre-merge, critical code | `/pr-review-toolkit:review-pr` | Want comprehensive coverage |
| Quick sanity check | `/review-pr` | Simple and direct |

---

## Workflow Examples

### Scenario 1: Open Source Contribution Review
**Context:** Someone submitted PR to your open source project, you've never seen their work before

**Approach:**
```bash
# If unfamiliar with their coding style/approach
/review-unfamiliar-pr https://github.com/yourproject/repo/pull/123

# If familiar repo, want quick review
/review-pr
```

---

### Scenario 2: Reviewing Coworker's PR (Familiar Codebase)
**Context:** Daily work, know the system well

**Approach:**
```bash
# Quick review
/review-pr

# If complex/critical
/pr-review-toolkit:review-pr tests errors code
```

---

### Scenario 3: Evaluating External Library PR
**Context:** Considering adopting an open source library, want to assess code quality

**Approach:**
```bash
# Always start here for unfamiliar code
/review-unfamiliar-pr https://github.com/external/library/pull/456

# Then if you want deeper analysis
/pr-review-toolkit:review-pr types code
```

---

## Combining Tools

You can use multiple tools sequentially:

**Pattern: Context → Breadth → Depth**
```bash
1. /review-unfamiliar-pr          # Understand system + broad review
2. /pr-review-toolkit:review-pr   # Deep dive on specific aspects
```

**Pattern: Quick → Comprehensive**
```bash
1. /review-pr                     # Fast initial pass
2. /pr-review-toolkit:review-pr   # Deeper analysis if issues found
```

---

## Key Differences

| Feature | Unfamiliar PR | Simple Checklist | Advanced Toolkit |
|---------|---------------|------------------|------------------|
| System understanding | ✅ Built-in (15-20min) | ❌ Assumes familiarity | ❌ Assumes familiarity |
| Repo cloning | ✅ Automatic | ❌ Manual | ❌ Manual |
| Architecture context | ✅ Explores first | ⚠️ Optional | ⚠️ Optional |
| Multi-agent analysis | ❌ Single agent | ❌ Single agent | ✅ Multiple specialists |
| Speed | Medium (30-45min) | Fast (10-20min) | Slower (20-40min) |
| Best for | Unknown codebases | Daily reviews | Critical reviews |

---

## Tips

**For `/review-unfamiliar-pr`:**
- Let it spend time understanding the system (don't rush)
- Check for CLAUDE.md first
- Compare PR changes to existing similar code
- Focus on "fit with system" over nitpicks

**For `/review-pr`:**
- Use for routine, familiar PR reviews
- Great for quick sanity checks
- Structured output is easy to share

**For `/pr-review-toolkit:review-pr`:**
- Specify aspects: `tests errors` for focused review
- Use `parallel` for speed
- Best before merging critical changes
- Re-run specific agents after fixes

---

## When to Build Custom

If none of these fit, consider building a custom command for:
- Domain-specific checks (compliance, accessibility)
- Team-specific patterns
- Integration with internal tools
- Custom reporting formats

See `Method Alternatives.md` for how to structure custom commands.
