# Map System - Understand System Architecture

## Purpose
Understand a system's components, functions, and interactions. Creates AI-readable + human-readable documentation that prevents re-research.

## Instructions

### 1. Identify System Input
Accept any of these:
- Repo path (local): `/path/to/repo`
- System name: `MyProject`, `Auth Service`, etc.
- GitHub URL: `https://github.com/org/repo`
- Current directory: `.` or `pwd`

If ambiguous, ask: "What system should I map?"

### 2. Reconnaissance (15-20 minutes)
Use Explore agent for deep reconnaissance:

**Phase A: System Identification**
- What type of system? (web app, CLI, library, service, data pipeline, etc.)
- What's the tech stack? (languages, frameworks, major dependencies)
- What's the architecture pattern? (monorepo, microservices, layered, event-driven)
- Entry points? (main files, endpoints, CLI commands)

**Phase B: Component Discovery**
- List major components/modules
- What does each component do? (function/purpose)
- How do components interact? (data flow, API calls, events)
- External dependencies? (databases, APIs, services)

**Phase C: Documentation Mining**
- Does README exist? (architecture notes?)
- Does CLAUDE.md exist? (project context?)
- Architecture docs? (diagrams, ADRs, design docs)
- Package manifests? (dependencies, scripts)

### 3. Structure the Map

**Output Format: Layered Documentation**

#### Layer 1: Quick Reference (1-page overview)
```markdown
# [System Name] - Quick Reference

## Type
[web app / CLI / library / service / pipeline]

## Stack
- Languages: [list]
- Frameworks: [list]
- Key Dependencies: [top 3-5]

## Components (High-Level)
1. **[Component Name]**: [one-line purpose]
2. **[Component Name]**: [one-line purpose]
3. **[Component Name]**: [one-line purpose]

## Key Interactions
[Component A] → [Component B] → [Component C]
- [Describe main data flow]

## Entry Points
- [Where to start reading code]
- [Where to start using the system]
```

#### Layer 2: Component Deep Dive
```markdown
## Component: [Name]

### Purpose
[What this component does]

### Function
[How it accomplishes its purpose]

### Interfaces
- **Input**: [what it receives]
- **Output**: [what it produces]
- **APIs/Events**: [how others interact with it]

### Dependencies
- Internal: [other components it uses]
- External: [libraries, services it depends on]

### Key Files
- [file:path] - [purpose]
- [file:path] - [purpose]
```

#### Layer 3: Interaction Map
```markdown
## System Interactions

### Data Flow
```
[Source] → [Transform A] → [Transform B] → [Destination]
```

### Component Dependencies
```
Component A
├─ depends on → Component B
│  └─ depends on → External Service X
└─ depends on → Component C
```

### External Integrations
- **[Service Name]**: [purpose] ([auth method])
- **[Database]**: [what data] ([connection details])
```

### 4. Create Visual (Optional but Recommended)

If system is complex, generate:
- Mermaid diagram (component relationships)
- Obsidian canvas (if in Obsidian vault)
- ASCII art (for simple systems)

**Mermaid Example:**
```mermaid
graph LR
    A[Frontend] --> B[API Gateway]
    B --> C[Auth Service]
    B --> D[Data Service]
    D --> E[(Database)]
```

### 5. Make It AI-Friendly

**Add these sections for AI re-use:**

```markdown
## For AI Agents

### System Context
[2-3 paragraph summary an AI can read to understand the system without exploring]

### Common Tasks
1. **Adding a feature**: [where to start, what to modify]
2. **Debugging**: [logs location, common issues, debugging approach]
3. **Testing**: [test structure, how to run tests]

### Key Patterns
- [Pattern name]: [where it's used, why]
- [Pattern name]: [where it's used, why]

### Gotchas
- [Thing that's confusing or non-obvious]
- [Thing that's confusing or non-obvious]
```

### 6. Validation

Check that map includes:
- [ ] System type and stack identified
- [ ] Major components listed with purposes
- [ ] Component interactions documented
- [ ] Entry points clear
- [ ] AI can use this to understand system without re-exploring
- [ ] Human can use this to explain system to others

## Usage Examples

**Map local repo:**
```bash
/map-system /Users/me/Code/MyProject
```

**Map GitHub repo:**
```bash
/map-system https://github.com/org/awesome-project
```

**Map current directory:**
```bash
cd ~/Code/MyProject
/map-system .
```

**Map by name (if you have a systems registry):**
```bash
/map-system MyProject
```

## Output Locations

**Default structure:**
```
_Systems/
└── [SystemName]/
    ├── System_Map.md              (Quick Reference)
    ├── Components/
    │   ├── Component_A.md         (Deep dive)
    │   └── Component_B.md
    └── System_Diagram.mmd         (Mermaid diagram)
```

Or specify output location:
```bash
/map-system . --output docs/architecture/
```

## Tips

**For large systems:**
- Start with 30,000ft view (don't get lost in details)
- Focus on major components first (< 10 components)
- Document interactions before diving deep
- Use Explore agent with "medium" thoroughness

**For unfamiliar systems:**
- Read README first (context)
- Identify entry points (where to start)
- Follow data flow (understand lifecycle)
- Note patterns (how is code organized)

**For documentation:**
- Write for someone with no context
- Explain WHY not just WHAT
- Link components explicitly
- Include examples of interactions

**For AI re-use:**
- Clear structure (easy to parse)
- Consistent format (predictable)
- Context-rich (no assumptions)
- Links to code (file:line references)

## Philosophy

**Understand the system once, reference it forever.**

This isn't about perfect documentation - it's about capturing enough understanding that:
1. You can return to this system in 6 months and remember how it works
2. Another AI agent can read this and work effectively without re-exploring
3. You can onboard someone new without explaining everything from scratch

Focus on:
- Components (what are the pieces?)
- Functions (what does each piece do?)
- Interactions (how do pieces work together?)

Skip:
- Implementation details (that's what code is for)
- Every edge case (document the 80%, not the 100%)
- Perfect diagrams (clarity > beauty)

## Time Estimate

- Small system (< 10 files): 15-20 minutes
- Medium system (50-100 files): 30-45 minutes
- Large system (500+ files): 60-90 minutes
- Very large system (5000+ files): 2-3 hours (do iteratively)

## Integration

**Works well with:**
- `/review-unfamiliar-pr` (understand system, then review PR)
- `/consolidate-work` (extract system understanding from work notes)
- RAG ingestion (make system maps searchable)

**Blocks:**
- Nothing (standalone skill)

**Unlocks:**
- Faster PR reviews
- Better architecture decisions
- Effective onboarding
- AI agent efficiency
