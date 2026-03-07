---
type: IM 
lenses: Smells, Revisit_Triggers
tags: #process #rag #knowledge-management
links: [[Decision_Lenses]], [[IM_Cross_Cutting_Considerations]], [[IM_System_IM_Guidelines]]
---

## IM_Process_Smells_RAG_System

This IM captures process-level failure modes when operating a layered IM + RAG + PARA-style system. These are signals that the system is becoming counterproductive rather than cognitively offloading.

---

### 🔴 Smells

**1. Structural Overhead > Insight Value**  
If maintaining folders, metadata, and links takes more effort than capturing useful insights, the system is too heavy.

**2. Metadata Fatigue**  
Inconsistent YAML, tags, or lens labeling. You start skipping structure because it feels burdensome.

**3. Link Explosion**  
IMs link to everything “just in case.” Retrieval becomes noisy and navigation becomes cluttered.

**4. Theory Duplication in System IMs**  
Generic theory is copied into system-specific IMs instead of linked. Leads to drift and redundancy.

**5. Template Blindness**  
IMs follow the template mechanically but lose clarity, narrative, or real-world grounding.

**6. RAG Noise Creep**  
Draft work or low-quality notes make it into ingestion, reducing retrieval precision.

**7. LLM Over-Authority**  
Claude-generated IMs are accepted without sufficient human validation. The system drifts from reality.

**8. Unbounded Growth**  
IM count increases rapidly without pruning, consolidation, or archive strategy.

---

### 🟣 Revisit Triggers

- You avoid writing IMs because the structure feels heavy.
- Claude retrieval becomes less relevant or increasingly verbose.
- You frequently search manually instead of trusting your RAG.
- Multiple IMs appear to describe the same concept.
- You feel unsure which layer (Generic / System / Work) something belongs in.

---

### 🛠 Guardrails

- Maintain a strict QC step before ingestion.
- Favor linking over duplication.
- Keep IMs short (1–2 paragraphs per header).
- Periodically consolidate overlapping IMs.
- Allow lightweight notes in `_Work/` without immediate structural pressure.
