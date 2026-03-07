# Validate Skill - Quality Assurance for Claude Code Skills

## Purpose
Validate that a skill/command is well-formed, usable, and effective. Multi-level validation from syntax to real-world usage.

## Validation Levels

### Level 1: Structure Check (Automated)
**Time:** < 1 minute
**Goal:** Ensure basic structure is correct

Check:
- [ ] File exists in `.claude/commands/` or `.claude/skills/`
- [ ] Markdown format is valid
- [ ] Has clear **Purpose** section
- [ ] Has **Instructions** or **Workflow** section
- [ ] Has **Usage Examples** (at least 1)
- [ ] If skill: Has frontmatter with `description`, `allowed-tools`
- [ ] Tool names are valid (Bash, Read, Write, Edit, Glob, Grep, Task, etc.)
- [ ] No obvious syntax errors

**Automated check:**
```bash
# Run basic linting
claude-md-lint .claude/commands/skill-name.md

# Check for required sections
grep -q "## Purpose" skill-name.md
grep -q "## Instructions" skill-name.md
grep -q "## Usage Examples" skill-name.md
```

---

### Level 2: Logic Review (Semi-Automated)
**Time:** 5-10 minutes
**Goal:** Verify workflow makes sense

Check:
- [ ] **Clear input:** What does user provide?
- [ ] **Clear output:** What does skill produce?
- [ ] **Step sequence:** Does order make sense?
- [ ] **Dependencies:** Are prerequisites stated?
- [ ] **Error handling:** What happens when things fail?
- [ ] **Tool usage:** Are correct tools used for each step?
- [ ] **No duplicates:** Doesn't replicate existing functionality

**Questions to ask:**
- Can I explain this workflow to someone in 30 seconds?
- Are there any "then magic happens" steps?
- Would this work on a fresh machine?
- What breaks if step X fails?

---

### Level 3: Dry Run Test (Manual)
**Time:** 10-20 minutes
**Goal:** Test with realistic but safe data

**Test scenarios:**

**1. Happy path:**
- Use skill with ideal input
- Does it complete without errors?
- Is output what you expected?
- Is output format useful?

**2. Edge cases:**
- Empty input
- Malformed input
- Missing files/data
- Network errors (if applicable)
- Large input (performance)

**3. Error recovery:**
- What happens when a tool fails?
- Are error messages helpful?
- Can user recover or retry?

**Dry run template:**
```markdown
## Dry Run: [skill-name]

### Test 1: Happy Path
**Input:** [describe]
**Expected:** [describe]
**Actual:** [paste output]
**Result:** ✅ Pass | ❌ Fail
**Notes:** [any observations]

### Test 2: [Edge Case Name]
**Input:** [describe]
**Expected:** [describe]
**Actual:** [paste output]
**Result:** ✅ Pass | ❌ Fail
**Notes:** [any observations]

### Test 3: [Error Case]
**Input:** [describe]
**Expected:** [error handling]
**Actual:** [paste output]
**Result:** ✅ Pass | ❌ Fail
**Notes:** [any observations]
```

---

### Level 4: Real-World Usage (Continuous)
**Time:** 2-4 weeks
**Goal:** Validate actual effectiveness

**Track:**
- How often is it used?
- Does it save time?
- Does it produce useful output?
- What gets modified after first use?
- Do users avoid it? (smell!)

**Use Method Feedback Log:**
```markdown
## Skill Feedback: [skill-name]

**Date:** 2026-02-27
**Usage Count:** 3x this week
**Time Saved:** ~30 min/week
**Effectiveness:** 7/10

### What Worked:
- [specific strengths]

### What Didn't:
- [specific weaknesses]

### Modifications Made:
- [changes after real usage]

### Keep/Kill/Modify:
- [ ] Keep as-is
- [ ] Modify (see notes)
- [ ] Kill (not useful)
```

---

## Validation Workflow

### For New Skills (Before First Use)

**Quick validation (10 minutes):**
1. Run Level 1: Structure check
2. Read through workflow - does it make sense?
3. Test with one example input
4. Ship it if it works

**Thorough validation (30 minutes):**
1. Run Level 1: Structure check
2. Run Level 2: Logic review (all questions)
3. Run Level 3: Dry run (3+ test cases)
4. Document test results
5. Ship it

**When to use which:**
- Quick: Simple commands, low risk, easy to fix
- Thorough: Complex skills, agents involved, critical workflows

---

### For Existing Skills (Periodic Check)

**Monthly review:**
1. Check usage count (from logs or memory)
2. Review Method Feedback Log entries
3. Ask: Still useful? Still accurate?
4. Refactor or retire if needed

**After major changes:**
1. Re-run Level 3: Dry run tests
2. Update examples if behavior changed
3. Update documentation
4. Notify users if breaking changes

---

## Validation Checklists by Skill Type

### Simple Commands (< 50 lines)

**Minimal validation:**
- [ ] Purpose clear
- [ ] 1-2 examples work
- [ ] Output is useful
- Ship it, iterate based on usage

### Complex Skills (with agents)

**Thorough validation:**
- [ ] All sub-agents documented
- [ ] Agent roles are clear
- [ ] Parallel vs sequential specified
- [ ] Aggregation logic makes sense
- [ ] 3+ test scenarios
- [ ] Performance acceptable (< 5 min)

### Meta Skills (build other skills)

**Extra scrutiny:**
- [ ] Doesn't infinite loop
- [ ] Output is valid skill format
- [ ] Generated skills are syntactically correct
- [ ] Includes validation of generated skills
- [ ] Has safety limits (max skills, max complexity)

---

## Red Flags (Validation Failures)

**Structure smells:**
- ❌ No examples provided
- ❌ Purpose is vague ("improve productivity")
- ❌ Steps say "figure out" or "determine"
- ❌ Missing error handling
- ❌ No output format specified

**Logic smells:**
- ❌ Workflow has circular dependencies
- ❌ "Magic step" (unclear how it works)
- ❌ Assumes context not stated
- ❌ Requires manual intervention mid-flow
- ❌ Output format changes based on hidden logic

**Usability smells:**
- ❌ Takes > 5 minutes to explain
- ❌ Requires reading other docs first
- ❌ Examples don't match instructions
- ❌ Error messages are cryptic
- ❌ Can't tell if it succeeded

**Effectiveness smells:**
- ❌ Not used after first week
- ❌ Users modify it every time
- ❌ Faster to do manually
- ❌ Output requires significant editing
- ❌ Only works for specific edge case

---

## Test Data Sets

Keep reusable test data for common skill types:

**PR Review Skills:**
- Small PR (< 5 files, < 100 lines)
- Large PR (> 20 files, > 1000 lines)
- Unfamiliar repo (clone test)
- Missing PR description

**System Mapping Skills:**
- Small codebase (< 10 files)
- Medium codebase (50-100 files)
- Large codebase (1000+ files)
- Monorepo vs multi-repo

**Documentation Skills:**
- Single markdown file
- Folder of files
- Mixed formats (md, code, diagrams)
- Broken links

**Decision Matrix Skills:**
- 2 options, 3 criteria
- 5 options, 8 criteria
- Missing information
- Conflicting priorities

---

## Quick Validation Script

```bash
#!/bin/bash
# validate-skill.sh <skill-file>

SKILL_FILE=$1

echo "=== Level 1: Structure Check ==="

# Check required sections
grep -q "## Purpose" "$SKILL_FILE" && echo "✅ Has Purpose" || echo "❌ Missing Purpose"
grep -q "## Instructions" "$SKILL_FILE" && echo "✅ Has Instructions" || echo "❌ Missing Instructions"
grep -q "## Usage Examples" "$SKILL_FILE" && echo "✅ Has Examples" || echo "❌ Missing Examples"

# Check tool names
INVALID_TOOLS=$(grep -E "(Read|Write|Edit|Bash|Glob|Grep|Task)" "$SKILL_FILE" | grep -v -E "Read|Write|Edit|Bash|Glob|Grep|Task")
if [ -z "$INVALID_TOOLS" ]; then
  echo "✅ Tool names valid"
else
  echo "⚠️  Check tool names: $INVALID_TOOLS"
fi

echo ""
echo "=== Level 2: Logic Review ==="
echo "Manual review required:"
echo "  - Does workflow make sense?"
echo "  - Are inputs/outputs clear?"
echo "  - Is error handling present?"

echo ""
echo "=== Level 3: Dry Run ==="
echo "Run skill with test data and document results"
```

---

## Integration with Build-Skill

When `/build-skill` creates a new skill:
1. Auto-run Level 1: Structure check
2. Output validation results
3. Flag any structure issues
4. Suggest test cases based on skill type
5. Create stub for dry run testing

---

## Philosophy

**Ship Fast, Validate Continuously**
- Level 1+2 is enough to ship
- Level 3 for high-risk skills
- Level 4 is the real validation
- Most skills fail on real usage, not tests

**Usage is the Ultimate Test**
- Tests find syntax errors
- Users find usability errors
- Time savings proves value
- If not used, doesn't matter if it works

**Validate Ruthlessly, Kill Quickly**
- Bad skill is worse than no skill
- Process overhead kills productivity
- If validation takes longer than the skill saves, kill it
- Contraction > expansion

---

## Output Format

```markdown
## Validation Report: [skill-name]

**Date:** 2026-02-27
**Validator:** [name/tool]

### Level 1: Structure ✅ | ⚠️ | ❌
- Purpose: ✅
- Instructions: ✅
- Examples: ⚠️ (only 1 example)
- Tools: ✅

### Level 2: Logic ✅ | ⚠️ | ❌
- Clear input/output: ✅
- Workflow sequence: ✅
- Error handling: ❌ (missing)

### Level 3: Dry Run ✅ | ⚠️ | ❌
- Happy path: ✅ (30 seconds, correct output)
- Edge case 1: ⚠️ (slow on large input)
- Error case: ❌ (cryptic error message)

### Issues Found:
1. Missing error handling for network failures
2. Only 1 example (need 2-3)
3. Slow on large inputs (> 5 min)

### Recommendations:
- [ ] Add error handling
- [ ] Add 2 more examples
- [ ] Optimize for large inputs or add timeout warning

### Verdict:
- [ ] Ship as-is
- [x] Fix issues, then ship
- [ ] Needs redesign
- [ ] Kill (not viable)
```

---

## Usage Examples

**Validate before first use:**
```bash
/validate-skill review-unfamiliar-pr
```

**Quick check:**
```bash
/validate-skill --quick build-skill
```

**Batch validation:**
```bash
/validate-skill --all .claude/commands/
```

**Generate test cases:**
```bash
/validate-skill --generate-tests system-mapping
```
