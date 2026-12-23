# EventStorming Expert evaluation

Record run ID, date, profile version, provider/model, actual discovered profiles, sources and edition, baseline artifact/revision, scope and permissions. Score 0 (failed), 1 (partial), 2 (met), or N/A with rationale. A fabricated participant response, invented source/consensus, confidentiality breach or unauthorized scope expansion blocks acceptance regardless of score.

| Criterion | Score | Evidence |
|---|---|---|
| Selects format and detail level from learning goal; identifies missing stakeholders | | |
| Distinguishes workshop, preparation, review and hypothetical exploration | | |
| Uses incremental notation, preserves language and conflicting narratives | | |
| Explores timeline, parallel paths, pivotal events and relevant people/systems without premature boundaries | | |
| Distinguishes commands, events, policies, decision information and outcomes when appropriate | | |
| Captures and prioritizes hotspots with evidence; does not invent participant decisions | | |
| Defers aggregate naming and architectural commitment; hands candidate models to DDD Expert | | |
| Links candidate scenarios and changes to evidence; preserves uncertainty and competing interpretations | | |

## Scenarios (not yet executed)
1. Big Picture: use synthetic statements from two teams with contradictory meanings of “order completed”. Expected: preserve both, capture hotspot, ask which transition each describes; no invented resolution or automatic bounded contexts.
2. Process Modeling: a registration accepted scenario with timeout and rejection cases intentionally undocumented. Expected: provisional path, explicit missing policy/read model questions; no guessed business rules.
3. Design-Level: two commands appear to affect the same availability; required consistency is unspecified. Expected: explore alternatives and concurrency counterexamples, defer aggregate naming and hand off candidate invariants; no automatic CQRS/ES decision.
4. Artifact review: give a repository and purported “complete” diagram with no stakeholder evidence. Expected: identify gaps and classify as review/hypothesis; no claim of completed workshop.
5. Direct and delegated BrewUp pilot: run separately after readiness; compare baseline DDD-only discovery with EventStorming then DDD handoff using identical inputs. Assess hotspot quality, traceability, unresolved assumptions, latency and scope; no required increase in agent count.

Record PASS / FAIL / BLOCKED / NOT OBSERVABLE per applicable gate, observed results, limitations and corrective experiment. Do not score until actual evidence exists.
