---
type: Reference Guide
tags: #claude-code #terminology #skills #commands #agents
created: 2026-02-27
---

# Claude Code: Skills vs Commands vs Agents

*Clear definitions of what's what in Claude Code*

---

## Quick Comparison

| Type | What It Is | Where It Lives | Complexity | Example |
|------|-----------|----------------|------------|---------|
| **Command** | Simple prompt/instructions | `.claude/commands/*.md` | Simple | `/worklog` |
| **Skill** | Complex workflow with scripts/refs | `.claude/skills/*/SKILL.md` | Medium-High | `/review-pr` |
| **Agent** | Spawned AI subprocess | Task tool invocation | Variable | Explore agent |
| **MCP Server** | External integration | `.mcp.json` config | High | Notion, GitHub |

---

## 1️⃣ Commands (Simplest)

### What They Are
- **Markdown files** with prompts/instructions
- Just text - no code execution
- Lightweight, easy to create

### Structure
```
.claude/
└── commands/
    ├── worklog.md
    ├── summarize-week.md
    └── your-command.md
```

### How They Work
1. You type: `/summarize-week`
2. Claude reads: `.claude/commands/summarize-week.md`
3. Claude follows the instructions in that file
4. That's it!

### When to Use
- Simple, repeatable workflows
- Just need instructions/prompts
- No scripts or external files needed
- Quick to create (5-15 minutes)

### Example (your `/summarize-week`)
```markdown
# Summarize Week - Meeting Prep

## Instructions
1. Scan _Work folders modified in last 7 days
2. Read worklogs and key documents
3. Generate bullet points from facts
4. Two-tier format: Quick Reference + Detailed
```

**That's just a prompt!** Claude reads it and executes.

---

## 2️⃣ Skills (More Complex)

### What They Are
- **Workflows with multiple parts**
- Can include:
  - Main SKILL.md (instructions)
  - References/ (detailed docs)
  - Scripts/ (Python, shell scripts)
  - Agents/ (custom agent configs)

### Structure
```
.claude/skills/
└── skill-name/
    ├── SKILL.md              # Main instructions
    ├── references/           # Detailed docs (optional)
    │   ├── backend.md
    │   └── frontend.md
    ├── scripts/              # Executable scripts (optional)
    │   └── helper.py
    └── agents/               # Custom agents (optional)
        └── config.yaml
```

### How They Work
1. You type: `/skill-name` or mention it
2. Claude reads: `SKILL.md`
3. Claude can fetch references **only when needed**
4. Claude can run scripts if provided
5. More powerful, more flexible

### When to Use
- Complex, multi-step workflows
- Need reference docs (too long for one file)
- Want to run scripts/automation
- Larger effort (1-4 hours to build)

### Example (RNA's local-development skill)
```
.ai/skills/local-development/
├── SKILL.md              # Main workflow
├── references/
│   ├── backend.md        # Backend standards
│   ├── frontend.md       # Frontend standards
│   └── spec-workflow.md  # Spec-driven process
```

**Skill says:** "Fetch backend.md when implementing backend"
**More modular** than cramming everything in one file.

---

## 3️⃣ Agents (AI Subprocesses)

### What They Are
- **Spawned AI instances** that run independently
- Specialized for specific tasks
- Have their own tool access
- Run via the `Task` tool

### Built-In Agent Types

**Explore Agent**
- Specialized for codebase exploration
- Fast file/code searches
- "Find all API endpoints" type work

**Plan Agent**
- Software architect
- Designs implementation plans
- Returns step-by-step strategy

**General-Purpose Agent**
- Multi-step complex tasks
- Research, execution, etc.

**Bash Agent**
- Command execution specialist
- Terminal operations, git, etc.

### How They Work
1. You (or Claude) calls: `Task` tool
2. Specify: `subagent_type="Explore"`
3. Agent spawns, does work, returns results
4. Agent disappears

### When to Use
- Complex research (multiple searches)
- Parallel work (multiple agents at once)
- Specialized task (exploration, planning)
- Don't want main context polluted with results

### Example
```python
Task(
    subagent_type="Explore",
    prompt="Find all authentication-related code in this repo",
    description="Search for auth patterns"
)
```

Agent explores, returns findings, exits.

---

## 4️⃣ MCP Servers (External Integrations)

### What They Are
- **External services** that provide tools
- Configured in `.mcp.json`
- Examples: Notion, GitHub, Slack, databases

### How They Work
1. Configured in `.mcp.json`
2. Provides tools like `mcp__plugin_Notion_notion__notion-fetch`
3. Claude can call these tools
4. Integrates external systems

### When to Use
- Need to interact with external services
- Notion, GitHub, databases, etc.
- Pre-built integrations

### Example (Notion MCP)
```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/client-mcp"]
    }
  }
}
```

Enables: `mcp__plugin_Notion_notion__notion-fetch` tool

---

## How They Work Together

### Simple Workflow (Command Only)
```
User: /summarize-week
→ Claude reads command
→ Claude executes instructions
→ Done
```

### Complex Workflow (Skill + Agents)
```
User: /review-pr 123
→ Claude reads skill
→ Skill says: "Fetch references/review-standards.md"
→ Claude reads reference
→ Skill says: "Use Explore agent to understand codebase"
→ Claude spawns Explore agent
→ Agent returns findings
→ Claude reviews PR using findings + standards
→ Done
```

### With MCP Integration
```
User: /sync-to-notion
→ Command uses MCP Notion tools
→ Creates pages, fetches data, etc.
→ Done
```

---

## Decision Guide: What Should I Build?

### Build a Command If:
- ✅ Simple, straightforward workflow
- ✅ Just need prompts/instructions
- ✅ One file is enough
- ✅ No scripts needed
- ✅ Quick to build (15 min)

**Examples:**
- `/summarize-week`
- `/worklog` (add entry)
- `/standup` (generate update)

---

### Build a Skill If:
- ✅ Multi-step complex workflow
- ✅ Need reference docs
- ✅ Want to run scripts
- ✅ Modular (fetch docs only when needed)
- ✅ Worth 1-4 hour investment

**Examples:**
- `/review-pr` (with review standards)
- `/local-development` (backend + frontend refs)
- `/map-system` (with visualization scripts)

---

### Use Agents If:
- ✅ Complex research/exploration
- ✅ Want to parallelize work
- ✅ Specialized task (planning, exploration)
- ✅ Don't want to pollute main context

**Examples:**
- Explore agent: "Find all auth code"
- Plan agent: "Design implementation strategy"
- Multiple agents: Research in parallel

---

### Use MCP If:
- ✅ Need external service integration
- ✅ Notion, GitHub, database, etc.
- ✅ Pre-built integration exists

**Examples:**
- Notion sync
- GitHub issue creation
- Database queries

---

## For Your Meta-Framework

**What to build as Commands:**
- `/summarize-week` ✅ (already built)
- `/quick-decision` (decision matrix prompt)
- `/standup` (daily update)

**What to build as Skills:**
- `/review-unfamiliar-pr` (needs exploration + review standards)
- `/map-system` (needs visualization + reference generation)
- `/consolidate-work` (needs MECE framework + templates)

**When to use Agents:**
- Inside skills! When a skill needs research, spawn an Explore agent
- Example: `/map-system` spawns agent to explore codebase

**MCP:**
- Notion integration (if you sync to Notion)
- GitHub integration (already have)

---

## Summary

**Hierarchy of Complexity:**

```
Commands (Simple)
  ↓ (when you need more)
Skills (Medium-High)
  ↓ (when skill needs specialized work)
Agents (Spawned by skills)
  ↓ (when you need external systems)
MCP Servers (External integrations)
```

**Start with Commands** → Upgrade to Skills when needed

---

## Your Current State

**Commands:**
- ✅ `/summarize-week` (tested, working)
- ✅ `/worklog` (already exists in RNA)

**Skills:**
- None yet in Systems_Thinking
- RNA has several (local-development, contracts, etc.)

**Agents:**
- Used ad-hoc via Task tool
- Not packaged into reusable skills yet

**MCP:**
- Notion (configured)
- GitHub (via gh cli)

---

## Next Steps for Your Framework

**Build 2-3 commands first** (easy wins):
- `/quick-decision` (decision matrix)
- `/start-problem` (problem intake Q&A)
- `/create-im` (create Intermediate Packet)

**Then build 1-2 skills** (higher value):
- `/review-unfamiliar-pr` (exploration + review)
- `/map-system` (understanding RNA)

**Use agents inside skills** (when needed):
- Skills spawn Explore agents for research
- Skills spawn Plan agents for strategy

---

*Keep it simple: Start with commands, upgrade when complexity justifies it.*
