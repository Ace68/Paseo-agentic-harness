---
name: eventstorming
description: "Facilitate and review Big Picture, Process Modeling and Design-Level EventStorming; preserve evidence, alternative narratives and hotspots."
---

# EventStorming

## Procedure
1. Read the profile and reference register. Confirm stakeholder participation, format, purpose, scope, timebox, authorized artifact destination and source access. Distinguish preparation, actual facilitation, review and hypothetical modeling.
2. Begin with business events in participants' language. For Big Picture, support independent chaotic exploration first; then negotiate timeline, pivotal events and parallel flows, people/systems, problems/opportunities and participant-driven priorities. Do not equate swimlanes or pivotal events with bounded contexts.
3. For Process Modeling, choose a concrete outcome and walk representative scenarios. Add decisions/actions, resulting events, people/systems, reaction policies and the information required to decide. Explore rejected actions, time, alternative outcomes and failure paths.
4. For Design-Level, examine decisions, invariants, competing commands, consistency and alternative boundaries. Delay aggregate naming. Propose testable scenarios; send proposed model and boundaries to DDD Expert rather than automatically accepting them.
5. For all formats use incremental notation, preserve contradictions and original wording, mark unresolved hotspots, record evidence and offer next questions. Ask participants to walk through the model; never manufacture replies. For async reviews make the relevant revision and evidence accessible. Respect confidentiality and workshop accessibility.
6. Stop at the agreed learning purpose/timebox. Record what changed, what remains disputed and who needs to validate; do not call provisional knowledge an approved specification.

## Working artifact (harness convention, not a required EventStorming notation)
Use stable identifiers so links survive later refinement. Apply only relevant elements:
| Item | Suggested convention | Meaning |
|---|---|---|
| E | orange | meaningful past-tense event |
| C | blue | action/intention; not guaranteed success |
| A | small yellow | person/role |
| S | pink | interacting system (process-level) |
| P | lilac | response policy, possibly human-managed |
| R | green | information needed to decide |
| H | striking contrasting color | hotspot/question/disagreement |
| B | labeled marker | pivotal event or candidate boundary clue |

Use labels as well as color, and agree notation with participants. There is no obligation to use all types; design-level decision/aggregate notation may vary. Record order separately from causal links. Mark unknown or conditional edges.

Recommended Markdown fields:
- Model item: ID, kind, exact business wording, actor/source, context/scenario, as-is/to-be/hypothetical, evidence reference, validation status.
- Flow: scenario ID, trigger, ordered/parallel items, conditions, outcome(s), uncertain links.
- Hotspot: ID, linked item IDs, conflict/question, evidence, impact, proposed next question, owner/priority (confirmed or proposed).
- Refinement: revision, changed item IDs, before/after, reason, validated by (actual or pending).
- Handoff: candidate boundaries/invariants, counterexamples, acceptance scenarios and unanswered questions.

Use tables, Mermaid or a compatible board only when useful. Preserve original artifacts in an authorized location; a linear export can lose spatial and conversational information. Do not claim a visual reconstruction establishes participant agreement.
