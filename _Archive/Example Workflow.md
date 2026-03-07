# Example Workflow: Using IMs, Decision Lenses, and Cross-Cutting Considerations

This workflow demonstrates how to move from **generic knowledge** to **project-specific implementation** while leveraging Decision Lenses and Cross-Cutting Considerations.

---

## 1️⃣ Build Reusable Knowledge (Generic IMs)
- Create **Intermediate Packets (IMs)** for common topics, patterns, and methods:  
  - **Decision Lens IMs:** e.g., “Common business motivations” (Patterns), “Tradeoffs: cost vs scalability” (Tensions)  
  - **Cross-Cutting IMs:** e.g., “Retry strategies” (Reliability), “Observability dashboards” (Monitoring), “Access control patterns” (Security)  
- Store these IMs in your **Lenses / CCC docs** for reuse across projects.  

---

## 2️⃣ Link IMs to Lenses and CCCs
- In your **Decision Lenses doc**, link relevant generic IMs under each lens category:  
  - **Levers 🔵 → “Partitioning Strategies” IM**  
  - **Tensions 🟡 → “Latency vs Cost” IM**  
- In **Cross-Cutting Considerations**, link IMs that provide **methods or practices** for each pillar:  
  - **Reliability → “Retry Patterns”, “Circuit Breakers”**  
  - **Security → “Access Control Patterns”**

---

## 3️⃣ Apply to a Real Project
1. Declare **actual IMs** for this system or project:  
   - e.g., “Kafka for ingestion”, “S3 for storage”  
2. Link to **generic IMs** for guidance:  
   - e.g., “Kafka for ingestion” → links “Retry Strategies” (Reliability), “Partitioning Strategies” (Levers)  
3. Annotate **Decision Lenses** for each IM card:  
   - e.g., Patterns 🟢, Tensions 🟡, Levers 🔵, Smells 🔴, Revisit Triggers 🟣  
4. Note **Cross-Cutting Considerations** affected by the IM:  
   - e.g., Reliability, Cost, Observability  

---

## 4️⃣ Iterate and Evolve
- Over time, your **generic IM library grows**, providing a richer “second brain” for future projects.  
- New patterns, tradeoffs, or practices discovered in projects can be **promoted to generic IMs** for reuse.  

---

*Result:*  
- **Local decisions** are captured and navigated via Decision Lenses.  
- **Global constraints** are monitored via Cross-Cutting Considerations.  
- **Knowledge is reusable**, lightweight, and human-friendly.
