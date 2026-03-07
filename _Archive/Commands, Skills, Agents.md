
                                                                  
  Commands = Simple prompts (markdown file)
  - Example: /summarize-week
  - Just instructions, no code
  - Lives in .claude/commands/
  - Quick to build (15 min)

  Skills = Complex workflows with references/scripts
  - Example: RNA's /local-development
  - Can have reference docs, Python scripts
  - Lives in .claude/skills/ or .ai/skills/
  - Takes 1-4 hours to build

  Agents = Spawned AI subprocesses
  - Specialized (Explore, Plan, Bash, etc.)
  - Do specific work then exit
  - Used via Task tool
  - Can be used inside skills

  MCP Servers = External integrations
  - Notion, GitHub, databases
  - Pre-built connections
  - Configured in .mcp.json

  ---
  Hierarchy of Complexity

  Command (simplest) → Skill (complex) → Uses Agents (specialized)
                                      ↘ Uses MCP (external)

  Start simple, upgrade when needed.

  ---
  For Your Framework: What to Build?

  Commands (Easy - 15 min each) ⭐

  Good for testing patterns quickly:
  - /quick-decision (decision matrix prompt)
  - /start-problem (problem intake)
  - /create-im (create Intermediate Packet)

  Skills (Harder - 1-2 hours) ⭐⭐

  When commands aren't enough:
  - /review-unfamiliar-pr (you mentioned this!)
  - /map-system (RNA complexity)
  - /consolidate-work (scattered docs)

  My recommendation: Build 2-3 commands first to test patterns. If
   a pattern gets used a lot and needs more power → upgrade to
  skill.

  ---
