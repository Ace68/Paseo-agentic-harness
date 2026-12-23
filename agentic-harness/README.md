# Agentic Harness — Architectural Thinking Environment

Version 1.3.0 (experimental candidate; 003B pending) · Paseo-oriented · Project-agnostic

An environment for reasoning about software architecture before implementing it. Mother coordinates four reasoning specialists (Software Architect, DDD Expert, Residuality Theory Expert and Architecture Challenger), Developer, Quality Guardian and Azure Cloud Engineer. The human retains decision accountability.

## Principles

**Mother is responsible for the process, not necessarily for the solution.** Agreement is not proof; meaningful disagreement is knowledge. Profiles define responsibilities, skills define repeatable methods, knowledge supplies references, governance establishes constraints and workflows coordinate execution. MCP servers provide capabilities, not authorization.

## v1.3.0 — Competency-driven orchestration (experimental candidate)

The only active profile changed for the next controlled experiment is Mother. The new [Mother profile](profiles/mother.md) is based on the actual installed prompt supplied by the experiment owner, not the shorter v1.2.0 repository definition. It adds a mandatory discovery gate for significant tasks, a technology-neutral competency match, a recorded strategy and an evidence-based reason for direct execution. Simple tasks may still be handled directly. Skills, MCP discovery and generic repository-search subagents do not substitute for agent-profile discovery. Specialist delegation is preferred where it adds material value, not required for every question.

```mermaid
flowchart TD
 T[Task] --> G{{Significant task?}}
 G -->|No| D[Direct execution]
 G -->|Yes| C[Identify required competencies]
 C --> P[Discover actual profiles]
 P --> E[Evaluate competencies and choose strategy]
 E -->|Justified direct execution| D
 E -->|Specialist adds value| S[Delegate scoped work]
 E -->|Discovery unavailable| B[Report blocker or authorized fallback]
 D --> R[Result and evidence]
 S --> R
 B --> R
```

**Configuration does not imply capability readiness. Capabilities do not imply authority.** Workspace trust, provider configuration, actual native tool invocation, one-time approval, runtime reliability and observability are separate concerns. Persistent, authorized evidence artifacts support context recovery; a successful run does not establish reliability across sessions. A recorded launch prompt does not prove the provider's effective instructions.

The [experiment register](experiments/README.md) documents Experiments 001–003A, including failed and blocked runs, the original prompt snapshot and the planned 003B comparison. The new routing prompt is **not yet validated**. Keep the other profiles, provider/model, source revision, permissions and MCP configuration constant for 003B; do not run a discovery rehearsal in the same session before the original request. A named delegation alone does not establish specialist value.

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
 M --> ES[EventStorming Expert]
 M --> CP[Container Platform Engineer]
 A --> S[Mother — Synthesis]
 DD --> S
 R --> S
 C --> S
 DE --> S
 Q --> S
 AZ --> S
 ES --> S
 CP --> S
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
| [Mother](profiles/mother.md) | Coordination | Integrated synthesis and open decisions |
| [Architect](profiles/software-architect.md) | Context and trade-offs | Architectural alternatives |
| [Residuality Expert](profiles/residuality-theory-expert.md) | Environment and uncertainty | Residues and candidate transformations |
| [Challenger](profiles/architecture-challenger.md) | Claims and assumptions | Counterexamples and falsification experiments |
| [DDD Expert](profiles/ddd-expert.md) | Domain knowledge | Context maps, invariants, acceptance scenarios |
| [Developer](profiles/developer.md) | Implementation | Candidate revision and test evidence |
| [Quality Guardian](profiles/quality-guardian.md) | Independent verification | Gate verdict and findings |
| [Azure Cloud Engineer](profiles/azure-cloud-engineer.md) | Azure infrastructure and operations | Official evidence, resource assessment, IaC plan and verified outcomes |
| [EventStorming Expert](profiles/eventstorming-expert.md) | Collaborative domain discovery | Provisional narratives, hotspots and evidence-linked handoff |
| [Container Platform Engineer](profiles/container-platform-engineer.md) | Container delivery and operations, independent of provider | Deployment topology, artifact plan, recovery and verification evidence |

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
 R --> A[Architect / Residuality / Challenger / DDD Expert / EventStorming Expert]
 I --> B[Developer / Azure Cloud Engineer / Container Platform Engineer]
 V --> T[Quality Guardian]
 B -.-> F[Future: specialist implementation profiles if justified]
 T -.-> U[Future: specialist verification profiles if justified]
```

## Repository structure
- [profiles](profiles/) — ten versioned profile definitions (eight original plus two draft extensions), each with When to use and System prompt.
- [skills](skills/) — sixteen procedure packages, with SKILL.md and YAML metadata.
- [knowledge](knowledge/README.md) — reference registers, not a populated knowledge corpus; includes [Azure references](knowledge/azure/README.md), [EventStorming references](knowledge/eventstorming/README.md) and [container platform references](knowledge/container-platform/README.md).
- [governance](governance/) — proposed Constitution, rulebook and quality gates.
- [workflows](workflows/) — operational readiness, committee, challenge, feature development, Azure infrastructure, EventStorming discovery and container infrastructure.
- [evaluations](evaluations/) — repeatable profile acceptance criteria.
- [mcp](mcp/) — optional provider-native MCP configuration examples; see [Azure MCP setup](mcp/azure/README.md).

- [experiments](experiments/README.md) — reported evidence, negative results, baselines and next acceptance test.

## Setup in Paseo
1. Clone or extract this repository into an accessible location. The harness root is the `agentic-harness/` directory. Keep it versioned.
2. In your installed Paseo version, locate Agent profiles in host settings (see [official documentation](https://paseo.sh/docs)). Create applicable profiles manually (ten available; Azure Cloud Engineer is optional for non-Azure projects). The new EventStorming Expert and Container Platform Engineer are draft extension candidates. Copy each profile's When to use and System prompt sections into the corresponding fields. Markdown headings are part of the prompt content, not import metadata. For v1.3.0, update Mother only; copy the full content after its System prompt heading without paraphrasing. Keep the original installed specialist profiles and Mother unchanged for historical controlled trials; evaluate the extensions in separate new sessions.
3. Select configured providers and models. Start with high reasoning where supported, interactive approvals for Mother, and actual read-only/sandboxed permissions for specialists. Different providers are an optional experiment, not a guarantee of independence.
4. Enable necessary Paseo orchestration tools and install official Paseo skills if available in your version. Register the custom skills using each coding provider's supported skill discovery mechanism, or explicitly pass their accessible paths in prompts. No automatic import or discovery is assumed.
5. For Azure projects, register Microsoft Learn MCP and optionally Azure MCP Server with the underlying provider; follow [Azure MCP setup](mcp/azure/README.md). Start with read-only Azure MCP and a scoped Reader identity. Profile text does not register tools or isolate credentials. Do not overwrite existing provider configurations.
6. Make the harness and relevant project governance accessible to all agents. A separate repository is not automatically visible from a project worktree. Pass the actual harness root path and verify access. Add authorized theoretical sources to the knowledge register.
7. Run [operational readiness](workflows/operational-readiness.md), then the [architectural committee](workflows/architectural-committee.md). Use the evaluation sheets to record results. For Azure projects, run the documentation-only smoke test before any scoped live access.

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

Profiles: [DDD Expert](profiles/ddd-expert.md), [Developer](profiles/developer.md), [Quality Guardian](profiles/quality-guardian.md). See [feature development](workflows/feature-development.md) and [Muflone skill](skills/muflone/SKILL.md), covering the 18 library repositories discovered through GitHub plus workshop references. The skill is optional and project-independent; exact installed versions govern API selection. The register is README-level evidence, not exhaustive source audit or compilation.

### BrewUp ERP implementation trial
After operational readiness, ask Mother to identify one existing bounded-context behavior, establish the baseline and acceptance scenarios with DDD Expert, verify actual Muflone dependencies, and propose a small change for human approval. Only then authorize Developer to implement it in a worktree and Quality Guardian to verify the exact candidate. No automatic merge. See the feature-development workflow.

## Azure infrastructure and MCP

The [Azure Cloud Engineer](profiles/azure-cloud-engineer.md) translates architectural decisions into secure, reliable, cost-aware Azure infrastructure. It does not own domain boundaries or replace Software Architect. Azure integration is optional; the harness remains project-agnostic.

| MCP server | Responsibility | Default access |
|---|---|---|
| [Microsoft Learn MCP](https://learn.microsoft.com/it-it/training/support/mcp-get-started) | Official documentation, examples, current service capabilities | Public documentation; no Azure credentials |
| [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/overview) | Supported live resource inspection and operations | Read-only, explicitly scoped identity |

See the [provider configuration and smoke tests](mcp/azure/README.md), including [Claude Code JSON](mcp/azure/mcp.claude.readonly.json) and [Codex TOML](mcp/azure/mcp.codex.readonly.toml) examples. Merge configurations into the actual provider settings on the Paseo host. Pin reviewed package versions before sustained use. Never commit credentials.

### Register Microsoft MCP servers (quick start)

Run these commands **on the Paseo daemon host**, under the OS account and provider configuration used by Azure Cloud Engineer. Choose one provider; inspect existing registrations first and do not add duplicates. Microsoft Learn MCP is a public HTTP documentation server; Azure MCP Server is a local stdio server for Azure operations. The latter is optional for documentation-only tasks.

**GitHub Copilot CLI** (user scope recommended for Microsoft Learn):

```powershell
copilot
```

In the interactive session use `/mcp add` to register `microsoft-learn` (HTTP, `https://learn.microsoft.com/api/mcp`). Alternatively merge the [Learn-only JSON example](mcp/azure/mcp.copilot.learn.json) into `~/.copilot/mcp-config.json`. For optional live Azure inspection, see the [read-only Azure configuration](mcp/azure/mcp.copilot.readonly.json); use a scoped identity and an isolated configuration where appropriate. From the actual Paseo worktree verify `copilot mcp list` and `copilot mcp get microsoft-learn`, then start a fresh agent. For project registration, use `.mcp.json` or `.github/mcp.json` and verify folder trust; do not duplicate definitions or enable Allow All. The [detailed setup](mcp/azure/README.md) includes troubleshooting and native readiness tests.

**Codex** (user configuration):

```powershell
codex mcp list
codex mcp add microsoft-learn --url https://learn.microsoft.com/api/mcp
codex mcp add azure-mcp -- npx -y @azure/mcp@latest server start --read-only
codex mcp list
```

**Claude Code** (user scope, convenient across workspaces on the same host):

```powershell
claude mcp list
claude mcp add --scope user --transport http microsoft-learn https://learn.microsoft.com/api/mcp
claude mcp add --scope user --transport stdio azure-mcp -- npx -y @azure/mcp@latest server start --read-only
claude mcp list
```

For Claude project scope, use `--scope project` from the target project instead, with its `.mcp.json` available and trusted in the actual worktree. Azure MCP requires Node.js/npm/npx and an appropriate Azure identity; the Microsoft Learn server does not require Azure login. For live Azure inspection, configure a dedicated, least-privilege identity (start with resource-group Reader) and verify tenant and subscription before any query. See the [detailed configuration guide](mcp/azure/README.md) for authentication, Windows spawning troubleshooting and configuration file examples. The `@latest` example is for initial testing; pin a reviewed version for repeatable use. Keep the read-only flag and approval controls enabled.

**Native capability readiness:** start a new Azure Cloud Engineer session in Paseo, without Mother. Discover the native tools from Microsoft Learn MCP, call `microsoft_docs_search` and then `microsoft_docs_fetch`, and inspect the actual tool-call evidence. If native tools are missing, report BLOCKED; if the calls fail, report FAIL. Do not substitute PowerShell, curl, a custom MCP client or generic web search. CLI registration, endpoint reachability and citations alone are not proof that the tools are exposed in Paseo. After PASS, repeat with Mother to verify delegation. The [smoke-test prompt](mcp/azure/README.md#3-smoke-tests-in-a-new-paseo-agent) is ready to copy.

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

Mother cannot grant cloud write authority. A plan or a green review is not approval to apply it. Human approval must cover the exact target, operations, impact and costs; use least-privilege RBAC, provider permission controls and isolated write credentials. The read-only MCP flag does not restrict unrelated tools. No automatic deployment or merge. See [Azure infrastructure workflow](workflows/azure-infrastructure.md), [quality gates](governance/quality-gates.md) and [evaluation criteria](evaluations/azure-cloud-engineer-evaluation.md).

### BrewUp ERP Azure trial

> Assess a development deployment of BrewUp ERP on Azure. Delegate to Azure Cloud Engineer. Inspect the actual repository and use Microsoft Learn MCP to evaluate Container Apps, Service Bus, Key Vault, managed identities and Azure Monitor. Use Azure MCP only for explicitly confirmed read-only scope. Identify alternatives, existing IaC conventions, costs, failure scenarios, validation and rollback. Involve Software Architect and Quality Guardian, and other specialists when justified within the approved concurrency budget. Produce a proposal for human review; do not modify files or Azure resources.

## EventStorming and provider-neutral container delivery (draft extensions)

Two optional specialist profiles extend the existing competency model without changing Mother's system prompt or the original eight profiles. Native profile discovery must distinguish installed profiles from definitions merely available in this repository. Historical evaluation results are unchanged.

- [EventStorming Expert](profiles/eventstorming-expert.md) facilitates Big Picture, Process Modeling or Design-Level discovery; it does not replace stakeholders or DDD Expert. Use the [skill](skills/eventstorming/SKILL.md), [knowledge register](knowledge/eventstorming/README.md), [workflow](workflows/eventstorming-discovery.md) and [evaluation](evaluations/eventstorming-expert-evaluation.md). Keep licensed references accessible outside the public repository. Where no humans participate, report preparation or hypothetical modeling.
- [Container Platform Engineer](profiles/container-platform-engineer.md) assesses OCI container delivery using the actual runtime/orchestrator and workload constraints. Use the [skill](skills/container-platform-engineering/SKILL.md), [knowledge register](knowledge/container-platform/README.md), [workflow](workflows/container-infrastructure.md) and [evaluation](evaluations/container-platform-engineer-evaluation.md). It is not a replacement for Azure-specific expertise. No new MCP is required; confirm actual capabilities and isolate privileges before live inspection.

First test each profile in a new direct session, then in separate Mother-mediated tasks. Run the proposed BrewUp and NuMes pilots read-only; capture actual profile discovery, delegation, tool calls, output quality, cost/latency and limitations. Do not equate profile installation or a clean plan with validated runtime behavior. Record results in a new experiment rather than retroactively changing the Azure campaign.

## Limitations
This is a portable Markdown design, not an executable Paseo plugin, native import package, or enforcement mechanism. Prompts cannot guarantee read-only behavior, isolation or independence. Provider capabilities, menus and skill discovery differ; validate them on your installation. User-reported Paseo experiments have exercised direct and delegated native Microsoft Learn calls and approvals, with intermittent failures. See the experiment register; full traces and effective prompts are not independently observable. No Azure deployment or live resource verification has been established by these experiments. Reference directories contain guidance rather than copyrighted books or papers. The residuality method needs validation against authoritative sources. Mermaid diagrams render in GitHub and compatible viewers.
