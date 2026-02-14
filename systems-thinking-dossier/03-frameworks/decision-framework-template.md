# Decision Framework Template

Use this template to reason through complex architecture or product decisions.


Problem:
Context:
Stakeholders:
Non-Negotiables:
Options Considered:
Tradeoffs:
Decision:
Reasoning:
Fallback Plan:
Review Date:

**Example Use:**

- **Problem:** Event duplication in ingestion pipeline  
- **Decision:** Introduce idempotent writes + deduplication job  
- **Reasoning:** Minimizes risk, fits existing architecture, easy to rollback
