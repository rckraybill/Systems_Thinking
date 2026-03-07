# Context: Capturing

**Where you are:** Extracting and sharing knowledge from completed work

**This is not a phase** - you can start here or return here at any time

---

## 🎯 When You're in This Context

You're capturing when:

- ✅ Work is **complete** (or complete enough to share)
- ✅ You need to **capture what you learned**
- ✅ You need to **share results** with others (or future you)
- ✅ You're asking "How do I communicate this?"
- ✅ You're **consolidating scattered notes** into coherent artifacts
- ✅ You're creating intermediate packets (IMs) for reuse
- ✅ You're **organizing information** (synthetic thinking)

**Non-sequential entry points:**
- Boss asks "can you document the existing system?" → Start here
- Onboarding new team member → Start here (capture tribal knowledge)
- Just finished work → Natural entry from Building
- Found undocumented decision → Return here anytime
- Learning something new → Capture incrementally as you explore

---

## 🧭 What You're Trying to Answer

In capturing, you're answering:

**Audience & purpose:**
- Who needs to know this?
- What will they do with it? (Action, reference, understanding)
- What questions are they asking?

**Format selection (synthetic thinking):**
- What format fits best? (README, RFC, ADR, IM, tutorial, etc.)
- Tutorial? Reference? Explanation? Decision record?

**Content:**
- What should I capture? (Context, decisions, tradeoffs, patterns)
- What's the "why" not just the "what"?

**Organization (analytical → synthetic):**
- How do I structure this? (MECE, Diátaxis, SCQA)
- How do I make it findable? (Tags, links, metadata)

---

## 🛠 Tools You'll Use

### Format Selection & Templates ⭐

**[Format Methods](../Method_Categories/Format_Methods.md)**
- *Thinking type:* Synthetic (building up coherent whole)
- *When:* Choosing documentation structure
- *Examples:* Diátaxis (Tutorial/How-To/Reference/Explanation), MECE, SCQA, ADR, RFC, IM

**Documentation formats by purpose:**

| Purpose | Format | Example |
|---------|--------|---------|
| **Teach how to do something** | Tutorial | Step-by-step guide |
| **Solve specific problem** | How-To | "How to configure X" |
| **Lookup information** | Reference | API docs, command list |
| **Understand concepts** | Explanation | Architecture overview |
| **Document decision** | ADR | "Why we chose X over Y" |
| **Propose change** | RFC | Design proposal |
| **Capture reusable knowledge** | IM | Pattern, smell, technique |

---

### Information Organization

**[Structuring Methods](../Method_Categories/Structuring_Methods.md)**
- *Thinking type:* Analytical (breaking down), Synthetic (building up)
- *When:* Organizing scattered information
- *Examples:* MECE organization, hierarchical structuring, categorization/tagging, information architecture

---

### Information Gathering for Documentation

**[Research Methods](../Method_Categories/Research_Methods.md)**
- *Thinking type:* Inductive (finding patterns in examples)
- *When:* Gathering information from work artifacts
- *Examples:* Review work logs, extract patterns from code, interview stakeholders, consolidate notes

---

## 🔄 Typical Subflow (Optional, Not Mandatory)

Many people flow through capturing like this:

```
1. CONSOLIDATE (Research Methods - Inductive)
   └─ What did we actually do?
   └─ What did we learn?
   └─ What decisions did we make?
   └─ Extract patterns from examples

2. IDENTIFY AUDIENCE & PURPOSE
   └─ Who needs this?
   └─ What will they do with it?
   └─ What questions are they asking?

3. CHOOSE FORMAT (Format Methods - Synthetic)
   └─ Tutorial? Reference? Explanation?
   └─ RFC? ADR? IM?
   └─ Select documentation template

4. STRUCTURE (Structuring Methods)
   └─ Break down: What's the outline? (Analytical)
   └─ Build up: What's the logical flow? (Synthetic)
   └─ Is it MECE? (complete, non-overlapping)

5. WRITE
   └─ Draft content
   └─ Add context and rationale (the "why")
   └─ Include tradeoffs and decisions

6. TAG & LINK (Metadata for RAG)
   └─ Add YAML frontmatter
   └─ Link to related docs
   └─ Tag with decision lenses, CCCs
```

**But you might:**
- Start with format (context is clear)
- Start with consolidation (scattered notes)
- Document incrementally (capture as you go)
- Skip formal documentation (obvious changes)
- Capture only decisions (lightweight ADRs)

**See [Thinking Modes](../_Reference/Thinking_Modes.md) for details on analytical/synthetic and inductive thinking.**

---

## ✅ When You're Done Capturing

You're done when:

- ✅ Target audience can find and understand the information
- ✅ Key decisions and context are captured
- ✅ Documentation is in right format for purpose
- ✅ Metadata and links in place (for RAG retrieval)
- ✅ Future you (or others) won't be confused

**Where you might go next:**
- **[Exploring](Exploring.md)** - Documentation sparked new questions
- **[Building](Building.md)** - Need to implement something discovered while documenting
- **More capturing** - More knowledge to extract

**Red flags you're not done:**
- ❌ "Everyone knows this" (but not written down)
- ❌ Documentation scattered across 10 places
- ❌ Missing critical context (why we made this decision)
- ❌ No tags, no links, no findability
- ❌ Wrong format (tutorial when people need reference)

---

## 🧠 Decision Lenses for Capturing

### 🟢 Patterns
- Recurring structures (problem → solution → tradeoffs)
- Common information needs (what people always ask)
- Reusable explanations (concepts that apply broadly)

### 🟡 Tensions
- Detail vs Brevity (comprehensive vs concise)
- Precision vs Accessibility (technical depth vs readability)
- Now vs Later (document immediately vs wait for clarity)
- Effort vs Value (how much documentation is worth it?)

### 🔵 Levers
- Documentation format (tutorial, reference, explanation, ADR)
- Level of detail (high-level overview vs step-by-step)
- Metadata richness (tags, links, decision lenses)
- Update frequency (static vs living document)

### 🔴 Smells
- Stale documentation (out of sync with reality)
- Over-documentation (more writing than needed)
- Under-documentation (missing critical context)
- Wrong format (reference when people need tutorial)
- No metadata (hard to find or retrieve)
- Duplicate knowledge (same thing documented multiple times)

### 🟣 Revisit Triggers
- Documentation is wrong (needs update)
- Missing information (gaps discovered)
- Usage patterns change (different audience needs)
- Better format discovered (should restructure)

---

## 📋 Key Concepts

### Intermediate Packets (IMs)

**Atomic, reusable units of knowledge** that can be:
- Retrieved via RAG (Retrieval Augmented Generation)
- Linked and referenced across projects
- Tagged with metadata (Decision Lenses, CCCs)

**IM Structure:**
```yaml
---
type: IM
lenses: Patterns, Tensions, Levers, Smells, Revisit_Triggers
CCC: Reliability, Cost, Observability
tags: #domain #specific #tags
links: [[Related_IM]], [[Theory_Doc]]
---

# IM Title

## Context
What problem does this address?

## Content
The actual knowledge (1-2 paragraphs per section)

## Decision Lenses
🟢 Patterns: ...
🟡 Tensions: ...
🔵 Levers: ...
🔴 Smells: ...
🟣 Revisit Triggers: ...
```

See [CLAUDE.md](../CLAUDE.md) for full IM specifications.

---

## 📋 Templates & Skills

**Templates:**
- [05_Technical_Writing.md](../Templates/05_Technical_Writing.md) - General technical writing
- See [Templates/](../Templates/) for domain-specific templates

**Skills:**
- `/consolidate-work` - Extract knowledge from scattered notes ⭐
- `/create-pr` - Document code changes in PR
- `/review-pr` - Document review feedback

**Reference:**
- [Documentation Guidelines](../Documentation_Guidelines/) - Execution standards ⭐
- [Format Methods](../Method_Categories/Format_Methods.md) - When to use each format

---

## 💡 Tips

**When documentation feels overwhelming:**
1. **Start with bullet points** - Structure first, prose later
2. **Use a template** - Don't start from blank page
3. **Document incrementally** - Capture as you go, not all at end
4. **Focus on "why"** - Context and decisions, not just "what"
5. **Link, don't duplicate** - Reference existing docs
6. **Recognize thinking mode** - Am I analyzing (breaking down) or synthesizing (building up)?

**Choosing the right format:**
- **Action-oriented audience** → Tutorial or How-To
- **Information lookup** → Reference
- **Understanding-oriented** → Explanation
- **Decision documentation** → ADR or RFC
- **Reusable knowledge** → IM (Intermediate Packet)

**Documentation workflow tips:**
- **Capture early** - Log decisions during work phase
- **Work logs → docs** - Consolidate work logs into formal docs
- **Tag liberally** - Over-tag rather than under-tag (aids retrieval)
- **Link generously** - Connect related knowledge
- **Review periodically** - Keep docs current

**You can skip formal capturing if:**
- Temporary, throwaway work
- Obvious, self-explanatory changes
- Over-documented domain (would add noise)

But **default to documenting** - future you will thank you.

---

## 🔄 Documentation Evolution

Documentation should evolve:

- **Initial capture** → Quick notes, bullet points, work logs
- **Structure pass** → Organize into coherent format (synthetic)
- **Polish pass** → Clear prose, complete context
- **Maintenance** → Update as things change

Don't aim for perfect on first pass. **Iterate.**

---

## 📚 RAG Integration

This repository is designed for RAG (Retrieval Augmented Generation):

**For IMs:**
- Add YAML frontmatter (type, lenses, CCCs, tags, links)
- Chunk by headers (1-2 paragraphs per section)
- Use clear, semantic section titles
- Include metadata for filtering

**For retrieval:**
- Store IMs in `_Reference/` (generic theory) or `_Systems/` (system-specific)
- Exclude `_Work/` from ingestion (ephemeral, not QC'd)
- Use sentence-transformers or similar for embeddings
- Filter by metadata (type, lenses, CCCs, tags)

See [CLAUDE.md](../CLAUDE.md) for full RAG integration details.

---

## 🔗 Related Contexts

- **[Exploring](Exploring.md)** - Documentation sparked new questions
- **[Designing](Designing.md)** - Need to plan based on captured knowledge
- **[Building](Building.md)** - Need to implement something

**This is a CONTEXT, not a step. You can return here anytime.**

**Note:** Captured knowledge often feeds back into future Exploring or Designing contexts, creating a continuous learning cycle.
