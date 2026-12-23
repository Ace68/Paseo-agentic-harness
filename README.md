# Paseo Agentic Harness

**An architectural thinking environment for agentic software engineering.**

Version 1.3.0 · Experimental baseline · Assessment campaign concluded on 16 December 2026

> Prompt the reasoning. Architect the constraints. Verify the behavior.

This open-source harness organizes specialist AI agents around explicit responsibilities, shared engineering practices and evidence-based architectural decisions. It was designed for [Paseo](https://paseo.sh/) and explored using GitHub Copilot and [BrewUp ERP](https://github.com/BrewUp/BrewUpErp), a real domain-driven, event-driven software system.

The goal is not to maximize the number of agents or automate every decision. It is to make the reasoning process observable, open to challenge and accountable to a human decision-maker.

## Start here

| Resource | Purpose |
| --- | --- |
| [Experimental report — English (PDF)](Paseo_Agentic_Harness_Final_Report_EN.pdf) | From Prompts to Staged Orchestration: the complete case study, including failures and limitations. |
| [Report sperimentale — Italiano (PDF)](Paseo_Agentic_Harness_Final_Report_IT.pdf) | Italian edition of the same study. |
| [Experiment register](agentic-harness/experiments/README.md) | Chronology, evidence, outcomes and unresolved questions. |
| [Staged orchestration workflow](agentic-harness/workflows/staged-orchestration.md) | Reusable procedure for significant engineering decisions. |
| [Technical guide](agentic-harness/README.md) | Profiles, skills, installation, MCP setup and other workflows. |

## Why this harness exists

A capable agent can produce a convincing answer without following the intended engineering process. An agent may call a tool without integrating its evidence; specialists may agree without testing their assumptions. Natural-language instructions are useful, but they are not deterministic architectural constraints.

The harness separates **responsibilities** (profiles), **methods** (skills), **references** (knowledge), **capabilities** (MCP), **coordination** (workflows) and **authority** (governance and runtime permissions).

Mother coordinates the process. Specialists contribute evidence and independent perspectives. The human owns the decision and the acceptance of residual risk.

## Staged orchestration

For significant architectural work, plan the orchestration before executing it. For simple tasks, direct execution remains a design option; its proportionality was not tested in this campaign.

```mermaid
flowchart TD
 H[Human objective] --> P[Mother: preflight and competency selection]
 P --> G{Approve assessment plan?}
 G -->|Revise| P
 G -->|Approve| A[Software Architect]
 G -->|Approve| C[Azure Cloud Engineer or other relevant specialist]
 A --> S[Mother: attributed synthesis]
 C --> S
 S --> X[Independent Architecture Challenger]
 X --> R[Design reconciliation]
 R --> D{Human design acceptance}
 D -->|Revise| R
 D -->|Authorize implementation| I[Developer: isolated candidate]
 I --> Q[Quality Guardian: independent verification]
 Q --> V[Human acceptance or further work]
```

The diagram illustrates the BrewUp assessment pattern, not a fixed specialist roster. The assessment stages were exercised; implementation and final candidate verification were not. The approval boundaries are procedural unless separately enforced by the execution environment.

## Specialist profiles

| Profile | Responsibility |
| --- | --- |
| [Mother](agentic-harness/profiles/mother.md) | Competency selection, delegation, synthesis and coordination of decisions. |
| [Software Architect](agentic-harness/profiles/software-architect.md) | Architectural alternatives, boundaries and trade-offs. |
| [Architecture Challenger](agentic-harness/profiles/architecture-challenger.md) | Hidden assumptions, counterexamples and falsification tests. |
| [DDD Expert](agentic-harness/profiles/ddd-expert.md) | Domain knowledge, invariants and Ubiquitous Language. |
| [Residuality Theory Expert](agentic-harness/profiles/residuality-theory-expert.md) | Stressors, uncertainty and candidate architectural transformations. |
| [Azure Cloud Engineer](agentic-harness/profiles/azure-cloud-engineer.md) | Cloud feasibility, infrastructure, security and operations. |
| [EventStorming Expert](agentic-harness/profiles/eventstorming-expert.md) | Facilitation, collaborative learning, hotspots and evidence-backed model discovery (draft). |
| [Container Platform Engineer](agentic-harness/profiles/container-platform-engineer.md) | Provider-neutral container delivery, orchestration, security and operations (draft). |
| [Developer](agentic-harness/profiles/developer.md) | Implementation of approved specifications in an isolated candidate. |
| [Quality Guardian](agentic-harness/profiles/quality-guardian.md) | Independent verification of the exact candidate against acceptance criteria. |

These roles are reusable across projects. Azure expertise and MCP integrations are optional. The two new profiles are extension candidates, not part of the concluded experimental baseline. See the [EventStorming discovery workflow](agentic-harness/workflows/eventstorming-discovery.md) and [container infrastructure workflow](agentic-harness/workflows/container-infrastructure.md). A profile declares responsibilities; it does not automatically grant skills, credentials or runtime access.

## What the experiments established

The original task was an Azure deployment proposal for BrewUp ERP's existing Chat, Knowledge ingestion and context-owned MCP services. The assessment campaign explored whether the harness could produce not only a technical answer, but a traceable, independently challenged design.

| Experiments | Result |
| --- | --- |
| 001–002D | Direct and delegated native Microsoft Learn MCP calls eventually succeeded. Earlier retrieval errors and an ACP termination remain unexplained. |
| 003A–003B | Autonomous specialist discovery was omitted in both audited runs, despite a recorded Mandatory Discovery Gate in 003B. Effective prompt delivery was not fully observable. |
| 004A | Explicit preflight discovered eight profiles and produced a justified competency-based plan. |
| 004B | Two specialist assessments ran concurrently and produced distinct, attributed contributions. |
| 004C | Independent review evaluated 15 architectural claims: 5 supported, 4 challenged, 5 unverified and 1 blocked. No runtime falsification tests were executed. |
| 004D | The reconciliation artifact revised 8 decisions, accepted 3, deferred 2, rejected 1 and required evidence for 1. Author-role attribution remains unresolved; the ADR awaits human approval. |
| 005A–005B | Permission diagnostics exposed differences between saved and live state and incomplete approval traceability. The owner confirmed manual approval in the successful 005B fetch. The intended isolation comparison was not established. |

A successful assessment is not a verified deployment. The exercised profiles demonstrated useful contributions within the tested scope; this does not establish universal reliability or validate all eight profiles. Developer implementation, final Quality Guardian verification, simple-task proportionality and live Azure deployment were not executed.

## Engineering principles

- A good answer is not evidence of good orchestration.
- A recorded gate is not an enforced gate.
- Delegation is not evidence of contribution.
- A tool call is not evidence of knowledge integration.
- Consensus is not architectural evidence.
- Plan orchestration before orchestrating execution.

Use independent review to expose assumptions, not merely to obtain agreement. Treat proposed fitness functions as specifications until implemented and verified. Preserve evidence, uncertainty and disagreements; do not allow workflow completion to imply correctness.

## Getting started

1. Clone this repository and make `agentic-harness/` accessible to the agents in your project workspace.
2. Follow the [technical guide](agentic-harness/README.md) to create profiles in Paseo and register the applicable skills. This repository is a portable Markdown harness, not an automatically installed plugin.
3. Run the [operational readiness workflow](agentic-harness/workflows/operational-readiness.md). Verify real capabilities, workspace isolation and effective permissions, rather than relying on saved settings.
4. For Azure work, follow the [Microsoft MCP setup and smoke tests](agentic-harness/mcp/azure/README.md). Start with documentation-only access and scoped read-only identities where needed.
5. Use the [staged orchestration workflow](agentic-harness/workflows/staged-orchestration.md) for a bounded, significant task. Approve the plan and scope each subsequent stage explicitly. Start with read-only assessment.

## Repository map

- [Profiles](agentic-harness/profiles/) — versioned role and system-prompt definitions.
- [Skills](agentic-harness/skills/) — repeatable engineering methods, including Muflone-specific guidance.
- [Knowledge](agentic-harness/knowledge/README.md) — reference registers and guidance.
- [Governance](agentic-harness/governance/) — constitution, rulebook and quality gates.
- [Workflows](agentic-harness/workflows/) — reusable interaction procedures.
- [Evaluations](agentic-harness/evaluations/) — profile acceptance criteria.
- [MCP configurations](agentic-harness/mcp/) — provider-native configuration examples.
- [Experiments](agentic-harness/experiments/README.md) — historical baselines and observed results.

## Scope and limitations

The harness is project-agnostic and Paseo-oriented; the recorded campaign used GitHub Copilot through Paseo. Provider independence, exact effective prompt fidelity, continuous permission integrity and runtime enforcement remain unverified. Shared workspaces do not prove filesystem isolation, and model instructions cannot grant or restrict external authority by themselves.

Use actual sandboxing, least-privilege credentials, explicit human authorization and independent checks for consequential operations. Do not equate approval of an architectural proposal with permission to implement or deploy it. The reports reconstruct owner-supplied evidence; they do not constitute independent certification of the provider, runtime, application or Azure environment.

## About and license

Created by [Alberto Acerbis](https://github.com/Ace68). The reference application is [BrewUp ERP](https://github.com/BrewUp/BrewUpErp). Feedback, reproducible counterexamples and improvements to the method are welcome.

See [LICENSE](LICENSE).
