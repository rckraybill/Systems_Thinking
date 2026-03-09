---
type: Theory
tags: ccc, cross_cutting, system_factors
related: Decision_Lenses, Problem_Pattern_Taxonomy
created: 2026-02-27
updated: 2026-03-09
---

# Cross-Cutting Considerations (CCCs)

*High-level factors that influence multiple IMs or areas of the system. Use as a checklist or link targets from IMs.*

- **Reliability / Fault Tolerance** – How will failures propagate? Are there backup, retry, or fallback mechanisms?  
- **Security / Compliance** – Any sensitive data, regulatory requirements, or access controls that impact design?  
- **Observability / Monitoring** – Can we detect issues early? Metrics, logging, dashboards?  
- **Cost / Efficiency** – What are the financial or resource implications? Does scaling increase cost disproportionately?  
- **Maintainability / Operability** – How easy is it to update, debug, or run the system long-term?  
- **Alignment / Standards** – Does the design align with org guidelines, architecture principles, or team expectations?

*Usage:*  
- When reviewing an IM or decision, ask: “Does this touch any cross-cutting considerations?”  
- Link or note the relevant CCC in this section for quick high-level visibility.  
- Keep it light — only include the CCCs actually triggered by decisions in this project.
