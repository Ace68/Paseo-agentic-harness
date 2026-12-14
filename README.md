# Agentic Harness — Architectural Thinking Environment

Version 1.2.0 (experimental) · Paseo-oriented · Project-agnostic

An environment for reasoning about software architecture before implementing it. Mother coordinates four reasoning specialists (Software Architect, DDD Expert, Residuality Theory Expert and Architecture Challenger), Developer, Quality Guardian and Azure Cloud Engineer. The human retains decision accountability.

## Principles

**Mother is responsible for the process, not necessarily for the solution.** Agreement is not proof; meaningful disagreement is knowledge. Profiles define responsibilities, skills define repeatable methods, knowledge supplies references, governance establishes constraints and workflows coordinate execution. MCP servers provide capabilities, not authorization.

## Architecture

```mermaid
flowchart TD
 H[Human decision-maker] --> M[Mother — Orchestrator]
 M --> A[Software Architect]
 M --> DD[DDD Expert]
 M --> R[Residuality Theory Expert]
 M --> C[Architecture Challenger]
 M --> DE[Developer]
 M --> Q[Quality Guardian]
 M --> AZ[Azure Cloud Engineer]
 A --> S[Mother — Synthesis]
 DD --> S
 R --> S
 C --> S
 DE --> S
 Q --> S
 AZ --> S
 S --> D[Human decision]
 G[Shared Harness: Constitution / Skills / Knowledge] -.-> M
 G -.-> A
 G -.-> R
 G -.-> C
 L[Microsoft Learn MCP] -.-> AZ
 Z[Azure MCP Server] -.-> AZ
```

| Profile | Focus | Output |
|---|---|---|
| [Mother](agentic-harness/profiles/mother.md) | Coordination | Integrated synthesis and open decisions |
| [Architect](agentic-harness/profiles/software-architect.md) | Context and trade-offs | Architectural alternatives |
| [Residuality Expert](agentic-harness/profiles/residuality-theory-expert.md) | Environment and uncertainty | Residues and candidate transformations |
| [Challenger](agentic-harness/profiles/architecture-challenger.md) | Claims and assumptions | Counterexamples and falsification experiments |
| [DDD Expert](agentic-harness/profiles/ddd-expert.md) | Domain knowledge | Context maps, invariants, acceptance scenarios |
| [Developer](agentic-harness/profiles/developer.md) | Implementation | Candidate revision and test evidence |
| [Quality Guardian](agentic-harness/profiles/quality-guardian.md) | Independent verification | Gate verdict and findings |
| [Azure Cloud Engineer](agentic-harness/profiles/azure-cloud-engineer.md) | Azure infrastructure and operations | Official evidence, resource assessment, IaC plan and verified outcomes |

## Orchestration strategies

### Direct execution
```mermaid
flowchart LR
 H[Human] --> M[Mother] --> R[Response]
```

### Sequential workflow (controlled implementation)
```mermaid
flowchart LR
 M[Mother] --> A[DDD Expert / Architect as needed] --> D[Developer] --> T[Quality Guardian] --> V[Human approval]
```
Developer implements authorized work; Quality Guardian independently verifies the exact candidate.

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
 M --> I[Implementation and infrastructure]
 M --> V[Verification and governance]
 R --> A[Architect / Residuality / Challenger / DDD Expert]
 I --> B[Developer / Azure Cloud Engineer]
 V --> T[Quality Guardian]
 B -.-> F[Future: specialist implementation profiles if justified]
 T -.-> U[Future: specialist verification profiles if justified]
```

## Repository structure
- [profiles](agentic-harness/profiles/) — eight versioned profile definitions, each with When to use and System prompt.
- [skills](agentic-harness/skills/) — fourteen procedure packages, with SKILL.md and YAML metadata.
- [knowledge](agentic-harness/knowledge/README.md) — reference registers, not a populated knowledge corpus; includes [Azure references](agentic-harness/knowledge/azure/README.md).
- [governance](agentic-harness/governance/) — proposed Constitution, rulebook and quality gates.
- [workflows](agentic-harness/workflows/) — operational readiness, committee, challenge, feature development and Azure infrastructure.
- [evaluations](agentic-harness/evaluations/) — repeatable profile acceptance criteria.
- [mcp](agentic-harness/mcp/) — optional provider-native MCP configuration examples; see [Azure MCP setup](agentic-harness/mcp/azure/README.md).

## Setup in Paseo
1. Clone or extract this repository into an accessible location. The harness root is the `agentic-harness/` directory. Keep it versioned.
2. In your installed Paseo version, locate Agent profiles in host settings (see [official documentation](https://paseo.sh/docs)). Create the eight profiles manually (Azure Cloud Engineer is optional for non-Azure projects). Copy each profile's When to use and System prompt sections into the corresponding fields. Markdown headings are part of the prompt content, not import metadata. Update Mother when adopting the Azure extension.
3. Select configured providers and models. Start with high reasoning where supported, interactive approvals for Mother, and actual read-only/sandboxed permissions for specialists. Different providers are an optional experiment, not a guarantee of independence.
4. Enable necessary Paseo orchestration tools and install official Paseo skills if available in your version. Register the custom skills using each coding provider's supported skill discovery mechanism, or explicitly pass their accessible paths in prompts. No automatic import or discovery is assumed.
5. For Azure projects, register Microsoft Learn MCP and optionally Azure MCP Server with the underlying provider; follow [Azure MCP setup](agentic-harness/mcp/azure/README.md). Start with read-only Azure MCP and a scoped Reader identity. Profile text does not register tools or isolate credentials. Do not overwrite existing provider configurations.
6. Make the harness and relevant project governance accessible to all agents. A separate repository is not automatically visible from a project worktree. Pass the actual harness root path and verify access. Add authorized theoretical sources to the knowledge register.
7. Run [operational readiness](agentic-harness/workflows/operational-readiness.md), then the [architectural committee](agentic-harness/workflows/architectural-committee.md). Use the evaluation sheets to record results. For Azure projects, run the documentation-only smoke test before any scoped live access.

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

## Controlled implementation and Muflone

```mermaid
flowchart TD
 H[Human scope and approval] --> M[Mother]
 M --> DDD[DDD Expert: rules and scenarios]
 M --> A[Architect: boundaries if needed]
 DDD --> S[Accepted specification]
 A --> S
 S --> D[Developer: isolated candidate]
 D --> Q[Quality Guardian: independent checks]
 Q -->|FAIL or BLOCKED| M
 Q -->|PASS| V[Mother: evidence synthesis]
 V --> H
 K[Muflone skill: only when applicable] -.-> D
 K -.-> Q
 K -.-> DDD
```

Profiles: [DDD Expert](agentic-harness/profiles/ddd-expert.md), [Developer](agentic-harness/profiles/developer.md), [Quality Guardian](agentic-harness/profiles/quality-guardian.md). See [feature development](agentic-harness/workflows/feature-development.md) and [Muflone skill](agentic-harness/skills/muflone/SKILL.md), covering the 18 library repositories discovered through GitHub plus workshop references. The skill is optional and project-independent; exact installed versions govern API selection. The register is README-level evidence, not exhaustive source audit or compilation.

### BrewUp ERP implementation trial
After operational readiness, ask Mother to identify one existing bounded-context behavior, establish the baseline and acceptance scenarios with DDD Expert, verify actual Muflone dependencies, and propose a small change for human approval. Only then authorize Developer to implement it in a worktree and Quality Guardian to verify the exact candidate. No automatic merge. See the feature-development workflow.

## Azure infrastructure and MCP

The [Azure Cloud Engineer](agentic-harness/profiles/azure-cloud-engineer.md) translates architectural decisions into secure, reliable, cost-aware Azure infrastructure. It does not own domain boundaries or replace Software Architect. Azure integration is optional; the harness remains project-agnostic.

| MCP server | Responsibility | Default access |
|---|---|---|
| [Microsoft Learn MCP](https://learn.microsoft.com/it-it/training/support/mcp-get-started) | Official documentation, examples, current service capabilities | Public documentation; no Azure credentials |
| [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/overview) | Supported live resource inspection and operations | Read-only, explicitly scoped identity |

See the [provider configuration and smoke tests](agentic-harness/mcp/azure/README.md), including [Claude Code JSON](agentic-harness/mcp/azure/mcp.claude.readonly.json) and [Codex TOML](agentic-harness/mcp/azure/mcp.codex.readonly.toml) examples. Merge configurations into the actual provider settings on the Paseo host. Pin reviewed package versions before sustained use. Never commit credentials.

```mermaid
flowchart TD
 H[Human: scope] --> M[Mother]
 M --> E[Azure Cloud Engineer: ASSESS]
 L[Microsoft Learn MCP] -.-> E
 Z[Read-only Azure MCP] -.-> E
 E --> P[PLAN: IaC, costs, risks, rollback]
 P --> Q[Quality Guardian: independent review]
 Q -->|FAIL or BLOCKED| M
 Q -->|PASS| G{Explicit human approval?}
 G -->|No| M
 G -->|Yes| A[APPLY: isolated scoped write execution]
 A --> V[VERIFY: independent read-only checks]
 V --> S[Mother: synthesis]
 S --> H
```

Mother cannot grant cloud write authority. A plan or a green review is not approval to apply it. Human approval must cover the exact target, operations, impact and costs; use least-privilege RBAC, provider permission controls and isolated write credentials. The read-only MCP flag does not restrict unrelated tools. No automatic deployment or merge. See [Azure infrastructure workflow](agentic-harness/workflows/azure-infrastructure.md), [quality gates](agentic-harness/governance/quality-gates.md) and [evaluation criteria](agentic-harness/evaluations/azure-cloud-engineer-evaluation.md).

### BrewUp ERP Azure trial

> Assess a development deployment of BrewUp ERP on Azure. Delegate to Azure Cloud Engineer. Inspect the actual repository and use Microsoft Learn MCP to evaluate Container Apps, Service Bus, Key Vault, managed identities and Azure Monitor. Use Azure MCP only for explicitly confirmed read-only scope. Identify alternatives, existing IaC conventions, costs, failure scenarios, validation and rollback. Involve Software Architect and Quality Guardian, and other specialists when justified within the approved concurrency budget. Produce a proposal for human review; do not modify files or Azure resources.

## Limitations
This is a portable Markdown design, not an executable Paseo plugin, native import package, or enforcement mechanism. Prompts cannot guarantee read-only behavior, isolation or independence. Provider capabilities, menus and skill discovery differ; validate them on your installation. No live Paseo integration tests or Azure operations have been run for this extension. Reference directories contain guidance rather than copyrighted books or papers. The residuality method needs validation against authoritative sources. Mermaid diagrams render in GitHub and compatible viewers.
