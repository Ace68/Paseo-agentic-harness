# Agentic Harness — Architectural Thinking Environment

Version 1.0.0 (experimental) · Paseo-oriented · Project-agnostic

An environment for reasoning about software architecture before implementing it. Mother coordinates three independent specialists: Software Architect, Residuality Theory Expert and Architecture Challenger. The human retains decision accountability.

## Principles

**Mother is responsible for the process, not necessarily for the solution.** Agreement is not proof; meaningful disagreement is knowledge. Profiles define responsibilities, skills define repeatable methods, knowledge supplies references, governance establishes constraints and workflows coordinate execution.

## Architecture

```mermaid
flowchart TD
 H[Human decision-maker] --> M[Mother — Orchestrator]
 M --> A[Software Architect]
 M --> R[Residuality Theory Expert]
 M --> C[Architecture Challenger]
 A --> S[Mother — Synthesis]
 R --> S
 C --> S
 S --> D[Human decision]
 G[Shared Harness: Constitution / Skills / Knowledge] -.-> M
 G -.-> A
 G -.-> R
 G -.-> C
```

| Profile | Focus | Output |
|---|---|---|
| Mother | Coordination | Integrated synthesis and open decisions |
| Architect | Context and trade-offs | Architectural alternatives |
| Residuality Expert | Environment and uncertainty | Residues and candidate transformations |
| Challenger | Claims and assumptions | Counterexamples and falsification experiments |

## Orchestration strategies

### Direct execution
```mermaid
flowchart LR
 H[Human] --> M[Mother] --> R[Response]
```

### Sequential workflow (future implementation example)
```mermaid
flowchart LR
 M[Mother] --> A[Architect] --> D[Developer] --> T[Tester] --> V[Validated result]
```
Developer and Tester are future profiles, not included in this release.

### Independent committee
```mermaid
flowchart TD
 M[Mother: shared baseline] --> A[Architect: alternatives]
 M --> R[Residuality: stressors and residues]
 M --> C[Challenger: claims and counterexamples]
 A --> S[Synthesis: evidence and disagreements]
 R --> S
 C --> S
 S --> H[Human decision]
```

### Adversarial verification
```mermaid
flowchart LR
 A[Architect: hypothesis] --> C[Challenger: falsification attempt]
 C --> E[Evidence and limitations] --> M[Mother: synthesis] --> H[Human decision]
```

### Project independence
```mermaid
flowchart TD
 M[Mother: project-agnostic orchestration] --> S[Reusable specialist profiles and skills]
 S --> B[BrewUp ERP]
 S --> N[Other software projects]
 B --> BG[Project Constitution / Specs / ADRs / Fitness functions]
 N --> NG[Project Constitution / Specs / ADRs / Fitness functions]
```

### Future expansion
```mermaid
flowchart TD
 M[Mother] --> R[Reasoning and exploration]
 M --> I[Implementation — future]
 M --> V[Verification and governance — future]
 R --> A[Architect / Residuality / Challenger]
 R --> D[DDD Expert — future]
 I --> B[Backend / Frontend / DevOps]
 V --> T[Tester / Guardian / Reviewer / Security]
```

## Repository structure
- [profiles](profiles/) — four versioned profile definitions, each with When to use and System prompt.
- [skills](skills/) — eight procedure packages, each with SKILL.md and YAML metadata.
- [knowledge](knowledge/README.md) — reference registers, not a populated knowledge corpus.
- [governance](governance/) — proposed Constitution, rulebook and quality gates.
- [workflows](workflows/) — operational readiness, committee, challenge.
- [evaluations](evaluations/) — repeatable profile acceptance criteria.

## Setup in Paseo
1. Clone or extract this repository into an accessible location. Keep it versioned.
2. In your installed Paseo version, locate Agent profiles in host settings (see [official documentation](https://paseo.sh/docs)). Create the four profiles manually. Copy each profile's When to use and System prompt sections into the corresponding fields. Markdown headings are part of the prompt content, not import metadata.
3. Select configured providers and models. Start with high reasoning where supported, interactive approvals for Mother, and actual read-only/sandboxed permissions for specialists. Different providers are an optional experiment, not a guarantee of independence.
4. Enable necessary Paseo orchestration tools and install official Paseo skills if available in your version. Register the custom skills using each coding provider's supported skill discovery mechanism, or explicitly pass their accessible paths in prompts. No automatic import or discovery is assumed.
5. Make the harness and relevant project governance accessible to all agents. A separate repository is not automatically visible from a project worktree. Pass the actual harness root path and verify access. Add authorized theoretical sources to the knowledge register.
6. Run [operational readiness](workflows/operational-readiness.md), then the [architectural committee](workflows/architectural-committee.md). Use the evaluation sheets to record results.

## Example: BrewUp ERP

[BrewUp ERP](https://github.com/BrewUp/BrewUpErp) is the open-source reference project for experimenting with this harness.

### Architectural question

Under what conditions should a brewery ERP evolve from a modular monolith toward independently deployed services, while preserving domain boundaries, business invariants and reliable event-driven communication?

Use the checked-out repository and its actual documentation as the baseline. Verify the current implementation rather than assuming that a proposed architectural pattern is already in place.

| Agent | Investigation |
|---|---|
| Software Architect | Evaluate bounded contexts, module ownership, consistency boundaries, deployment alternatives and the operational trade-offs of service extraction. |
| Residuality Theory Expert | Explore stressors such as supplier disruption, sudden demand changes, brewery acquisitions and unavailable external systems; investigate resulting residues and candidate architectural transformations. |
| Architecture Challenger | Challenge claims about independent deployment, reduced coupling and event-driven autonomy; identify counterexamples and propose measurable falsification experiments. |
| Mother | Coordinate independent investigations, synthesize evidence and disagreements, and present recommendations for human evaluation. |

```mermaid
flowchart TD
 B[BrewUp ERP repository] --> M[Mother: shared baseline]
 M --> A[Architect: modularity and trade-offs]
 M --> R[Residuality Expert: stressors and residues]
 M --> C[Challenger: claims and counterexamples]
 A --> S[Mother: evidence and synthesis]
 R --> S
 C --> S
 S --> H[Human decision]
```

### Try it in Paseo

Open the BrewUp ERP workspace, select Mother and submit:

> Organize an independent architectural committee to evaluate the conditions under which BrewUp ERP should retain its modular monolith or extract independently deployed services. Use the actual repository as evidence. Delegate to Software Architect, Residuality Theory Expert and Architecture Challenger. Keep their initial analyses independent. Distinguish facts, assumptions and hypotheses, preserve disagreements, and propose validation experiments. Do not modify the repository. Present the synthesis for human evaluation.

This is a proposed experiment, not a completed repository analysis or a claim about its current implementation.

## Limitations
This is a portable Markdown design, not an executable Paseo plugin, native import package, or enforcement mechanism. Prompts cannot guarantee read-only behavior, isolation or independence. Provider capabilities, menus and skill discovery differ; validate them on your installation. No live Paseo integration tests have been run. Reference directories contain guidance rather than copyrighted books or papers. The residuality method needs validation against authoritative sources. Mermaid diagrams render in GitHub and compatible viewers.
