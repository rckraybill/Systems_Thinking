---
type: Theory
tags: decision_lenses, patterns, tensions, levers, smells, revisit_triggers
related: Cross_Cutting_Considerations, Problem_Pattern_Taxonomy
created: 2026-02-27
updated: 2026-03-09
---

# Decision Lenses

**Purpose:** Framework for recognizing patterns in systems and decisions.

**Five lenses:** 🟢 Patterns, 🟡 Tensions, 🔵 Levers, 🔴 Smells, 🟣 Revisit Triggers

---

## 🟢 Patterns

What recurring shapes, flows, or behaviors show up across systems or IMs?

**Prompts:** "What is repeating? What seems familiar here?"

**Use:** Identify leverage points or predictable dynamics.

---

## 🟡 Tensions

Where do forces, tradeoffs, or competing priorities clash?

**Prompts:** "What's pulling in opposite directions? Where are costs vs benefits at odds?"

**Use:** Surface tradeoffs to make deliberate choices.

**Examples:**
- Latency vs cost
- Simplicity vs flexibility
- Speed vs quality
- Centralized vs decentralized

---

## 🔵 Levers

What variables or knobs can you adjust to influence outcomes?

**Prompts:** "What can I change? What parameters affect this system?"

**Use:** Identify control points for interventions.

**Examples:**
- Batch size (throughput vs latency)
- Cache TTL (freshness vs load)
- Team size (velocity vs coordination cost)
- Retry attempts (reliability vs load)

---

## 🔴 Smells

What early warnings, anti-patterns, or signs of trouble exist?

**Prompts:** "What feels off? What might go wrong? What's a red flag?"

**Use:** Catch problems early before they escalate.

**Examples:**
- Code smells (duplicated code, long methods)
- Process smells (analysis paralysis, hero culture)
- Architecture smells (big ball of mud, vendor lock-in)
- Organizational smells (silos, knowledge hoarding)

---

## 🟣 Revisit Triggers

What conditions or events warrant re-evaluation of this decision?

**Prompts:** "When should we reconsider this? What would make this obsolete?"

**Use:** Build in checkpoints to avoid sticking with outdated decisions.

**Examples:**
- "If traffic 10x"
- "If cost exceeds $X/month"
- "If team size doubles"
- "If regulatory requirements change"
- "After 6 months"

---

## How to Use

**When documenting decisions or systems:**
1. Apply each lens systematically
2. Tag findings with emoji (🟢🟡🔵🔴🟣)
3. Document in IMs or decision records

**When analyzing problems:**
1. Scan for patterns (🟢) - what's familiar?
2. Identify tensions (🟡) - what's pulling in opposite directions?
3. Find levers (🔵) - what can we adjust?
4. Spot smells (🔴) - what's concerning?
5. Set triggers (🟣) - when should we revisit?

---

## Integration with CCCs

Decision Lenses work well with Cross-Cutting Considerations:

- **Lenses** = How to think about the decision
- **CCCs** = What dimensions to evaluate

Example: Database choice
- 🟡 **Tension**: Latency vs cost
- 🔵 **Lever**: Read replica count
- 🔴 **Smell**: N+1 query pattern
- **CCC**: Reliability, Cost, Performance

---

## Related

- Cross_Cutting_Considerations (CCCs framework)
- Problem_Pattern_Taxonomy (when to apply lenses)
- Templates (use lenses in decision templates)
