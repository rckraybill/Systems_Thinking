# Build Skill - Automated Skill Creation

## Purpose
Generate Claude Code skills/commands from specifications. Meta-tool for building tools.

## Instructions

### Input Format
Accept skill specifications in one of three formats:

**1. One-liner:**
```
/build-skill "PR review for unfamiliar repos - clone, explore, review"
```

**2. Structured:**
```yaml
name: review-unfamiliar-pr
purpose: Review PRs in unknown codebases
workflow:
  - Get PR URL
  - Clone repo
  - Understand architecture (15min)
  - Review with context
output: Structured findings report
type: command  # or skill
```

**3. Batch (from file):**
```
/build-skill skills-to-build.md
```

### Skill Creation Workflow

**1. Understand the Request**
- What problem does this solve?
- Who's the user? (developer, PM, architect)
- What's the input? (URL, file path, query)
- What's the output? (report, file, summary)
- How complex? (command vs skill)

**2. Determine Type**
- **Command** = Single-purpose, no external scripts, < 100 lines
- **Skill** = Multi-step, needs scripts/tools, complex workflow

**3. Research Existing Patterns**
Check for similar skills:
- Look at `.claude/commands/` for examples
- Look at `.claude/skills/` for complex examples
- Check if functionality already exists (don't duplicate)
- Identify reusable patterns

**4. Design the Workflow**
Apply Atomic Task Theory:
- Single verb per step
- Clear input→output for each step
- Dependencies explicit
- Error handling identified

**5. Generate the Skill File**
Structure based on type:

**Commands** (simple):
```markdown
# Skill Name

## Purpose
One-line description

## Instructions
1. Step by step workflow
2. Use specific tools (Bash, Glob, Grep, Read, Task)
3. Handle edge cases
4. Output format

## Usage Examples
[2-3 concrete examples]

## Tips
[Gotchas and best practices]
```

**Skills** (complex):
```markdown
---
description: "Brief description"
argument-hint: "[optional args]"
allowed-tools: ["Bash", "Task", "Read", "Glob"]
---

# Skill Name

[Full workflow with sub-agent orchestration]

## Sub-agents Used
- agent-name: purpose
- agent-name: purpose

## Output Format
[Structured template]

## Integration Notes
[How to use with other tools]
```

**6. Add Examples and Edge Cases**
- Provide 2-3 concrete usage examples
- Document common failure modes
- Include tips for effectiveness

**7. Test the Skill**
- Does it run without errors?
- Does it handle the common case?
- Are error messages clear?
- Is output useful?

**8. Document in Meta-Framework**
If building for the meta-framework:
- Add to appropriate layer in Build Tree
- Link to Problem Pattern Taxonomy
- Note which patterns it solves
- Add to Quick Reference if high-value

### Quality Checklist

**Clarity:**
- [ ] Purpose is clear from first line
- [ ] Each step is concrete (no hand-waving)
- [ ] Examples show actual usage
- [ ] Output format is specified

**Usability:**
- [ ] Input format is obvious
- [ ] Error cases are handled
- [ ] Tips cover gotchas
- [ ] Philosophy explains "why"

**Integration:**
- [ ] Uses correct Claude Code tools
- [ ] Doesn't duplicate existing functionality
- [ ] Follows project conventions (if applicable)
- [ ] Links to related skills/commands

**Completeness:**
- [ ] All workflow steps included
- [ ] Edge cases documented
- [ ] Time estimates realistic
- [ ] Limitations noted

### Batch Mode

When given a list of skills to build:
1. Parse the list (YAML, markdown, or text)
2. For each skill:
   - Generate the skill file
   - Save to appropriate location
   - Document what was created
3. Output summary:
   - What was built
   - Where files are located
   - Suggested test cases
   - Next steps

### Output Format

```markdown
## Skill Created: [Name]

**Location:** `.claude/commands/skill-name.md`
**Type:** Command | Skill
**Purpose:** [One-line description]
**Estimated Time:** [minutes/hours]
**Layer:** [0-5 if meta-framework]

### Quick Test:
`/skill-name [example input]`

### Next Steps:
1. Test with real data
2. Iterate based on feedback
3. Add to Build Tree (if meta-framework)
```

## Philosophy

**Build What You Need, When You Need It**
- Don't over-engineer
- Start simple (command), upgrade to skill if needed
- Real usage reveals missing pieces
- Iterate > perfect first try

**Reuse Over Rebuild**
- Check for existing skills first
- Compose skills rather than duplicate
- Link to related tools
- Document alternatives

**Clarity Over Cleverness**
- Explicit workflow beats implicit magic
- Simple steps > complex orchestration
- Clear output > terse output
- Examples > explanations

## Usage Examples

**Single skill:**
```bash
/build-skill "Map large system architectures - explore codebase, identify layers, generate diagram"
```

**From spec file:**
```bash
/build-skill layer1-skills.yaml
```

**Interactive mode:**
```bash
/build-skill
# Will prompt for details
```

## Tips

- Start with "what problem are we solving?"
- Look at existing skills for patterns
- Test with real data immediately
- Don't build until you've felt the pain
- Skills should save time, not create process
- One skill = one problem pattern

## Meta Note

This is a recursive tool: it can build skills, including skills that build other skills. Use wisely to avoid meta-explosion.
