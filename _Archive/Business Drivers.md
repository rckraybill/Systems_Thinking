# IM: Business Drivers

**Purpose:** Capture the key business motivations and constraints that shape architectural decisions.

## Overview
Business drivers define *why* the system exists and what outcomes it must enable. They influence priorities, tradeoffs, and design levers.

## Decision Lenses
- **Patterns 🟢:** Common business motivations across similar systems (e.g., revenue growth, cost reduction, regulatory compliance).  
- **Tensions 🟡:** Conflicting goals (e.g., speed to market vs. scalability, cost vs. reliability).  
- **Levers 🔵:** Decisions influenced by business priorities (e.g., technology choices, automation, data granularity).  
- **Smells 🔴:** Signals that drivers are misaligned or poorly understood (e.g., vague KPIs, shifting objectives, inconsistent stakeholder feedback).  
- **Revisit Triggers 🟣:** When business goals or market conditions change, or when new KPIs are introduced.

## Cross-Cutting Considerations
- Reliability: Does the business goal tolerate failure?  
- Cost: Are there financial constraints that shape architecture?  
- Observability: How will success be measured?  
- Alignment: Are drivers consistent across teams or products?

## Notes / Quick Thoughts
- Often start with 3–5 key drivers, not a laundry list.  
- Use these to prioritize IMs in downstream architecture decisions.  
- Link to relevant stakeholder interviews, market research, or product strategy documents.
