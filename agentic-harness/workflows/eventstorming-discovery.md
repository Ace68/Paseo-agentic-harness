# EventStorming discovery workflow

Default: read-only discovery and artifact review. Actual collaborative learning requires human participants. Applies the Constitution, Rulebook and quality gates; this is a descriptive procedure, not runtime enforcement.

```mermaid
flowchart TD
 H[Human scope and participants] --> M[Mother: discovery and format selection]
 M --> E[EventStorming Expert: facilitate or review]
 E --> V[Human walkthrough and hotspot prioritization]
 V -->|Unresolved business meaning| E
 V -->|Sufficient evidence for selected question| D[DDD Expert: candidate domain model]
 D --> A[Architect or Challenger as needed]
 A --> S[Mother: synthesis, evidence and open decisions]
 D --> S
 S --> H
```

1. Mother discovers actual profiles, verifies access to authorized workshop materials and identifies the learning goal, format, perspectives, constraints and allowed output. If humans are unavailable, label the run as preparation or hypothetical exploration, not a workshop.
2. EventStorming Expert uses incremental notation at the chosen detail level, captures alternative narratives and hotspots, and returns a traceable provisional artifact. Distinguish current/desired/assumed behavior and missing evidence.
3. Human participants revisit the artifact, clarify disagreements, select priorities and decide what to investigate. Repeat only within agreed timebox; preserve open hotspots. Do not treat absence of feedback as acceptance.
4. When appropriate, DDD Expert independently examines supported boundary clues, vocabulary, invariants, consistency and alternatives. Query participants where necessary. Architect and Challenger assess design implications when material; do not let deployment choices dictate discovery.
5. Mother synthesizes the evidence, unresolved decisions and refinement log. Quality Guardian checks traceability and acceptance scenarios when relevant. Only human-accepted rules enter the controlled feature-development workflow; unresolved behavior remains explicitly blocked or out of scope.

## BrewUp ERP pilot (proposed)
Choose the transition from a production requirement to inventory availability, using the actual repository and any authorized workshop notes. Ask Mother to prepare or review a Process Modeling session, identify events, commands, actors, policies, decision information, temporal conditions and hotspots; surface competing interpretations (e.g. physical vs available quantities) without inventing domain facts. Assign EventStorming Expert then DDD Expert for candidate boundaries/scenarios. No code changes, synthetic stakeholder confirmation or decisions about event stores/microservices.
