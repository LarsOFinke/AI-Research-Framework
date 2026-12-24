# Conceptual architecture

Version 4.0. Operational instructions and detailed handbook form the methodology layer. P0–P3 resolve conflicts, not temporal order. Source verification and bias control accompany all steps.

```mermaid
flowchart TD
 A[Question] --> B[Semantic alignment]
 B --> C[Symmetric research]
 C --> D[Source and evidence verification]
 D --> E{Quality gate}
 E -->|Rework| C
 E -->|Sufficient| F[Assessment and sensitivity]
 F --> G{Relevant further epistemic gain?}
 G -->|Yes| C
 G -->|No| H[Conclusion and limitations]
 H --> I[Communication and reflection]
 I -.->|New evidence| B
```

Assessment: minimum requirements first, evidence quality separately, MCDA only with suitable scales and justified compensability. Outcomes: robust, conditional, trade-off or open. Development log records changes; evaluation tests their effects separately. Not an automated pipeline.
