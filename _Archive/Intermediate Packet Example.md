An **intermediate packet** is: A short, readable field guide for navigating a specific decision space.

Something you can skim in 30 seconds and feel oriented.

Its NOT, a big structured template, that builds cognitive friction.
- If an IM takes more than 5 minutes to read, it’s too long.
- If it can’t fit on one Obsidian note screen, trim it.
- If you avoid opening it, simplify it.


# 🧩 IM: Event Ingestion Choices

### What this is about

When events enter a system, you’re deciding how much ordering, durability, and latency you need — and what you’re willing to pay for it.

---

### The core [[Tension]]

More guarantees → more complexity + cost.  
Less guarantees → more downstream cleanup.

---

### The [[Shapes]] this problem takes

- Bursty traffic
- Backpressure
- Duplicate events
- Out-of-order arrival
- Schema drift

---
### [[Levers]] you can pull

- Buffering
- Idempotency
- Partitioning strategy
- Dead-letter queues
- Schema contracts
    
---

### [[Smells]] to watch for

- “We’ll just dedupe later.”
- One giant topic for everything.
- No visibility into lag.

---

### When to revisit this packet ([[Revisit Triggers]])

- Latency expectations change
- Volume increases 10x
- New consumers appear
- Costs spike

---